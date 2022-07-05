
## Storage Engine
- HDFSBrokerServiceImpl
start_broker.sh

```
cumulative_compaction_num_threads_per_disk = 4
base_compaction_num_threads_per_disk = 2
cumulative_compaction_check_interval_seconds = 2
```


### 写入流程
AppendRedoDeltas
CheckRowDeleted
BulkCheckPresence


- Routine Load 是一种例行导入方式，DorisDB通过这种方式支持从Kafka持续不断的导入数据，并且支持通过SQL控制导入任务的暂停、重启、停止。
- Broker Load: 用户在提交导入任务后，FE 会生成对应的 Plan 并根据目前 BE 的个数和文件的大小，将 Plan 分给多个 BE 执行，每个 BE 执行一部分导入任务。BE 在执行过程中会通过 Broker 拉取数据，在对数据预处理之后将数据导入系统。所有 BE 均完成导入后，由 FE 最终判断导入是否成功。

参考：
- http://doc.dorisdb.com/2146003
- https://doris.apache.org/master/zh-CN/internal/doris_storage_optimization.html#%E8%AF%BB%E5%86%99%E9%80%BB%E8%BE%91
- https://github.com/apache/incubator-doris
- https://blog.bcmeng.com/post/doris-bitmap.html
- https://yuque.antfin.com/hologram/gh89lx/gi6z6d

