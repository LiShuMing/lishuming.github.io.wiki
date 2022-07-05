## Issues
- https://issues.apache.org/jira/browse/SPARK-27764
- https://issues.apache.org/jira/browse/SPARK-27396
- https://docs.google.com/document/d/1CSwFmZZKBsjiw8jemZXy2H783PSWXFvnXmepVYxTNa4

## Documents
https://www.slidestalk.com/bdp/Apache_Spark_BDP

## AQE

### 实现原理（不考虑BroadCastJoin）

#### DynamicPruningSubquery表达式的构建
最关键的步骤是构造出包含`DynamicPruningSubquery`的`Filter`条件，生成条件如下：
- 迭代Join条件，当join条件中存在EqualTo等值条件且等值条件相互依赖对侧的列时，针对每个EqualTo条件生成包含`DynamicPruningSubquery`的`Filter`条件；
- 针对inner/left semi/right outer join，可以利用join右侧的过滤条件裁剪join左侧：
  - pruningKey: l，join条件中的属于left测的列表达式
  - pruningPlan: newLeft，join的left执行计划
  - filteringKey: r，join条件中的属于right测的列表达式
  - filteringPlan: right，join的right执行计划
  - joinKeys: rightKeys，用于判断该`EqualTo`过滤条件中的filterKey在所有joinKeys中的位置；
- 否则，针对right semi/left outer join，可以利用join左侧的过滤条件裁剪join右侧：
  - pruningKey: r，join条件中的属于right测的列表达式
  - pruningPlan: right，join的right执行计划
  - filteringKey: l，join条件中的属于left测的列表达式
  - filteringPlan: newLeft，join的left执行计划
  - joinKeys: leftKeys，用于判断该`EqualTo`过滤条件中的filterKey在所有joinKeys中的位置； 

构造出包含`DynamicPruningSubquery`的`Filter`条件代码如下：
```
  private def insertPredicate(
      pruningKey: Expression,
      pruningPlan: LogicalPlan,
      filteringKey: Expression,
      filteringPlan: LogicalPlan,
      joinKeys: Seq[Expression],
      hasBenefit: Boolean): LogicalPlan = {
    val reuseEnabled = SQLConf.get.dynamicPartitionPruningReuseBroadcast
    val index = joinKeys.indexOf(filteringKey)
    if (hasBenefit || reuseEnabled) {
      // insert a DynamicPruning wrapper to identify the subquery during query planning
      
      Filter(
        DynamicPruningSubquery(
          pruningKey,
          filteringPlan,
          joinKeys,
          index,
          !hasBenefit),
        pruningPlan)
    } else {
      // abort dynamic partition pruning
      pruningPlan
    }
  }
```
#### DynamicPruningSubquery表达式的执行
`DynamicPruningSubquery`表达式的执行，则是通过`PlanDynamicPruningFilters`实现的：
- 在没有考虑broadcast join的场景下，其执行逻辑如下:
  - 通过`Aggregate`表达式去重；
  - 让`DynamicPruningExpression`中的`pruningKey`参数包含在`Aggregate`去重表达式List中；
```
        // we need to apply an aggregate on the buildPlan in order to be column pruned
          val alias = Alias(buildKeys(broadcastKeyIndex), buildKeys(broadcastKeyIndex).toString)()
          val aggregate = Aggregate(Seq(alias), Seq(alias), buildPlan)
          DynamicPruningExpression(expressions.InSubquery(
            Seq(value), ListQuery(aggregate, childOutputs = aggregate.output)))
```

### 具体示例
```sql
SELECT f.date_id, f.product_id, f.units_sold, f.store_id FROM fact_stats f
JOIN dim_stats s
ON f.store_id = s.store_id WHERE s.country = 'DE'
```

- 该join为inner join，且join条件中包含一个`EqualTo`提交，且该`EqualTo`条件依赖左右表列。
- 满足上述的优化条件，会将右表`dim_stats`的过滤条件，构造`dynamicpruning`过滤条件，添加到left执行计划中；

经过该优化规则之后的plan如下：
```
Project [date_id#2702, product_id#2703, units_sold#2704, store_id#2705]
+- Join Inner, (store_id#2705 = store_id#2706)
   :- Filter (isnotnull(store_id#2705) AND dynamicpruning#2713 [store_id#2705])
   :  :  +- Project [store_id#2706]
   :  :     +- Filter ((isnotnull(country#2708) AND (country#2708 = DE)) AND isnotnull(store_id#2706))
   :  :        +- Relation[store_id#2706,state_province#2707,country#2708] parquet
   :  +- Relation[date_id#2702,product_id#2703,units_sold#2704,store_id#2705] parquet
   +- Project [store_id#2706]
      +- Filter ((isnotnull(country#2708) AND (country#2708 = DE)) AND isnotnull(store_id#2706))
         +- Relation[store_id#2706,state_province#2707,country#2708] parquet
```

经过`PlanDynamicPruningFilters`优化后，真正的执行计划如下：
```

== Physical Plan ==
*(2) Project [date_id#2702, product_id#2703, units_sold#2704, store_id#2705]
+- *(2) BroadcastHashJoin [store_id#2705], [store_id#2706], Inner, BuildRight
   :- *(2) ColumnarToRow
   :  +- FileScan parquet default.fact_stats[date_id#2702,product_id#2703,units_sold#2704,store_id#2705] Batched: true, DataFilters: [], Format: Parquet, Location: PrunedInMemoryFileIndex[file:/Users/lishuming/opensources/spark/sql/core/spark-warehouse/org.apac..., PartitionFilters: [isnotnull(store_id#2705), dynamicpruningexpression(store_id#2705 IN subquery#2715)], PushedFilters: [], ReadSchema: struct<date_id:int,product_id:int,units_sold:int>
   :        +- Subquery subquery#2715, [id=#232]
   :           +- *(2) HashAggregate(keys=[store_id#2706], functions=[], output=[store_id#2706#2714])
   :              +- Exchange hashpartitioning(store_id#2706, 5), true, [id=#228]
   :                 +- *(1) HashAggregate(keys=[store_id#2706], functions=[], output=[store_id#2706])
   :                    +- *(1) Project [store_id#2706]
   :                       +- *(1) Filter ((isnotnull(country#2708) AND (country#2708 = DE)) AND isnotnull(store_id#2706))
   :                          +- *(1) ColumnarToRow
   :                             +- FileScan parquet default.dim_stats[store_id#2706,country#2708] Batched: true, DataFilters: [isnotnull(country#2708), (country#2708 = DE), isnotnull(store_id#2706)], Format: Parquet, Location: InMemoryFileIndex[file:/Users/lishuming/opensources/spark/sql/core/spark-warehouse/org.apache.spa..., PartitionFilters: [], PushedFilters: [IsNotNull(country), EqualTo(country,DE), IsNotNull(store_id)], ReadSchema: struct<store_id:int,country:string>
   +- BroadcastExchange HashedRelationBroadcastMode(List(cast(input[0, int, true] as bigint))), [id=#253]
      +- *(1) Project [store_id#2706]
         +- *(1) Filter ((isnotnull(country#2708) AND (country#2708 = DE)) AND isnotnull(store_id#2706))
            +- *(1) ColumnarToRow
               +- FileScan parquet default.dim_stats[store_id#2706,country#2708] Batched: true, DataFilters: [isnotnull(country#2708), (country#2708 = DE), isnotnull(store_id#2706)], Format: Parquet, Location: InMemoryFileIndex[file:/Users/lishuming/opensources/spark/sql/core/spark-warehouse/org.apache.spa..., PartitionFilters: [], PushedFilters: [IsNotNull(country), EqualTo(country,DE), IsNotNull(store_id)], ReadSchema: struct<store_id:int,country:string>
```

### 实现原理（考虑BroadCastJoin）
### 统计信息的使用
### 局限性
- 不支持IN算子中带有Join
- 
### 相关配置
- spark.sql.optimizer.dynamicPartitionPruning.enabled
    - 默认开启；
    - 当该配置开启时，分区列作为join key时，会为分区列生成过滤；
- spark.sql.optimizer.dynamicPartitionPruning.useStat
    - 默认开启；
- spark.sql.optimizer.dynamicPartitionPruning.fallbackFilterRatio
    - 默认值为0.5；
- spark.sql.optimizer.dynamicPartitionPruning.reuseBroadcast
    - 默认开启；


# Sorter

- TimSort
    - ExternalAppendOnlyMap
    - UnsafeInMemorySorter
- RadixSort
    - UnsafeInMemorySorter

# Map

> 底层还是基于Sorter，默认都是TimSort。

- ExternalAppendOnlyMap: 
    - This map takes two passes over the data:
        - (1) Values are merged into combiners, which are sorted and spilled to disk as necessary
        - (2) Combiners are read from disk and merged together
    - CoGroupedRDD
    - Aggregator
- PartitionedAppendOnlyMap
    - 使用场景：ExternalSorter

# RowSorter
- ExternalSorter
    - SortShuffleWriter
    - 部分BypassMergeSortShuffleWriter
- UnsafeExternalSorter
    - 内部Inmemory排序：UnsafeInMemorySorter
    - 使用场景：
        - SortExec
        - ShuffleExchangeExcec
- ShuffleExternalSorter
    - ShuffleInMemorySorter

# ShuffleWriter(SortShuffleManager)
- BypassMergeSortShuffleWriter: 最简单的writer，使用场景：
    - map-side没有combine？；
    - groupByKey默认mapSideCombine=false
    - reduceByKey默认mapSideCombine=true;
    - 特点：
        - 没有spill操作，单个map-task会写入一个file，最终会顺序地concate合并多个map-task文件到一个文件中；

- UnsafeShuffleWriter
    - Serialized Sorting
    - 序列化排序的条件，只要满足如下三种：
    - ShuffleDependency在map-side没有combine;
    - Shuffle serializer支持serialized values的重定位(relocation)，比如说KryoSerializer；
    - Shuffle产生少于或等于1677216个partitions；
    - 序列化排序的优化：
        - 基于序列化的binary，而非java object，提升内存使用及gc；
        - 使用cache-efficient的sorter(ShuffleExternalSorter)：基于partition-id和压缩的records数组进行排序，仅仅使用每个record的8bytes空间，提升性能；
        - 在spill merging时不需要反序列records；
        - 当spill 压缩编码支持压缩数据直接merge时，spill阶段直接合并序列化的、压缩的数据；
    - 实现：
        - SerializedShuffleHandle
        - UnsafeShuffleWriter
- SortShuffleWriter： Deserialized Sorting
    - 默认的Shuffle模式；
    - BaseShuffleHandle
    - SortShuffleWriter
    - 底层使用的是:ExternalSorter排序
        - 在内存buffer中，如果需要combile by key，使用PartitionedAppendOnlyMap，否则使用PartitionedPairBuffer保存数据，在buffer中，基于partitionId和key进行排序，为了避免多次从partitioner中获取paritionId，将partition id保存在record中；
        - 当buffer写满了，spill到一个文件中。针对每一个文件，记录在每一个partition中有多少个Objects，这样的不用每次写入时都写入partition id；
        - 当用户读取时，spilled files会被merged，同时也包含in-memory的数据。

# HashAggregateExec


## 开启`spark.sql.codegen.aggregate.map.vectorized.enable`
- 当前该配置，提示说只使用于testing/benchmark;
- `VectorizedHashMapGenerator`不支持nullable的key；


