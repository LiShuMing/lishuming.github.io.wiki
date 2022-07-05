
测试环境构建：
yum -y install sysstat

- https://yuque.antfin-inc.com/hologres_internal/neqfiz/qnywky
- https://yuque.antfin-inc.com/hologres_internal/neqfiz/hil5ah

### ChunksSorter
- 列数量<= 3：基于列排序
- 否则：基于行排序

### IOTime

MergeIterator

Segment： 内存形态、不可变；应用于TabletSchema；基于RowwiseIterator去读取；

new_lru_cache
- FileCache
- StoragePageCache
- LoadChannelMgr
- _index_stream_lru_cache
- 

OlapScanNode
OlapScanner::init
tatus Reader::_init_collector

OlapChunkSource::prepar
OlapChunkSource::_init_olap_reader


Reader
- ColumnReader： page/ordinalPageIndex
  - ZoneMapIndexReader
  - OrdinalIndexReader
    - 类似于clustering key排序（?），基于IndexPage实现，保存index key + file pointer；
  - BitmapIndexReader
  - BloomFilterIndexReader

- ColumnChunkReader
- IndexedColumnReader
  - IndexPageReader 
- IndexedColumnWriter

- IndexPageBuilder： All keys are treated as binary string and compared with memcpy. Keys of other data type are encoded first by  KeyCoder, e.g., ordinal index's original key type is uint64_t but is encoded to binary string.

```
}

Status IndexedColumnWriter::_finish_current_data_page() {
    auto num_values_in_page = _data_page_builder->count();
    if (num_values_in_page == 0) {
        return Status::OK();
    }
    ordinal_t first_ordinal = _num_values - num_values_in_page;

    // IndexedColumn doesn't have NULLs, thus data page body only contains encoded values
    faststring* page_body = _data_page_builder->finish();

    PageFooterPB footer;
    footer.set_type(DATA_PAGE);
    footer.set_uncompressed_size(page_body->size());
    footer.mutable_data_page_footer()->set_first_ordinal(first_ordinal);
    footer.mutable_data_page_footer()->set_num_values(num_values_in_page);
    footer.mutable_data_page_footer()->set_nullmap_size(0);

    RETURN_IF_ERROR(PageIO::compress_and_write_page(_compress_codec, _options.compression_min_space_saving, _wblock,
                                                    {*page_body}, footer, &_last_data_page));
    _num_data_pages++;

    if (_options.write_ordinal_index) {
        std::string key;
        KeyCoderTraits<OLAP_FIELD_TYPE_UNSIGNED_BIGINT>::full_encode_ascending(&first_ordinal, &key);
        _ordinal_index_builder->add(key, _last_data_page);
    }

    if (_options.write_value_index) {
        std::string key;
        _validx_key_coder->full_encode_ascending(_first_value.data(), &key);
        // TODO short separate key optimize
        _value_index_builder->add(key, _last_data_page);
        // TODO record last key in short separate key optimize
    }
    _data_page_builder->reset();
    return Status::OK();
}
```
- read_and_decompress_page
  -  从源码上看，pagecache这层保存的是decopress后的结果；
```
Status PageIO::read_and_decompress_page(const PageReadOptions& opts, PageHandle* handle, Slice* body,
                                        PageFooterPB* footer) {
    opts.sanity_check();
    opts.stats->total_pages_num++;

    auto cache = StoragePageCache::instance();
    PageCacheHandle cache_handle;
    StoragePageCache::CacheKey cache_key(opts.rblock->path(), opts.page_pointer.offset);
    if (opts.use_page_cache && cache->lookup(cache_key, &cache_handle)) {
        // we find page in cache, use it
        *handle = PageHandle(std::move(cache_handle));
        opts.stats->cached_pages_num++;
        // parse body and footer
        Slice page_slice = handle->data();
        uint32_t footer_size = decode_fixed32_le((uint8_t*)page_slice.data + page_slice.size - 4);
        std::string footer_buf(page_slice.data + page_slice.size - 4 - footer_size, footer_size);
        if (!footer->ParseFromString(footer_buf)) {
            return Status::Corruption("Bad page: invalid footer");
        }
        *body = Slice(page_slice.data, page_slice.size - 4 - footer_size);
        return Status::OK();
    }

    // every page contains 4 bytes footer length and 4 bytes checksum
    const uint32_t page_size = opts.page_pointer.size;
    if (page_size < 8) {
        return Status::Corruption(strings::Substitute("Bad page: too small size ($0)", page_size));
    }

    // hold compressed page at first, reset to decompressed page later
    // Allocate APPEND_OVERFLOW_MAX_SIZE more bytes to make append_strings_overflow work
    std::unique_ptr<char[]> page(new char[page_size + vectorized::Column::APPEND_OVERFLOW_MAX_SIZE]);
    Slice page_slice(page.get(), page_size);
    {
        SCOPED_RAW_TIMER(&opts.stats->io_ns);
        RETURN_IF_ERROR(opts.rblock->read(opts.page_pointer.offset, page_slice));
        opts.stats->compressed_bytes_read += page_size;
    }

    if (opts.verify_checksum) {
        uint32_t expect = decode_fixed32_le((uint8_t*)page_slice.data + page_slice.size - 4);
        uint32_t actual = crc32c::Value(page_slice.data, page_slice.size - 4);
        if (expect != actual) {
            return Status::Corruption(
                    strings::Substitute("Bad page: checksum mismatch (actual=$0 vs expect=$1)", actual, expect));
        }
    }

    // remove checksum suffix
    page_slice.size -= 4;
    // parse and set footer
    uint32_t footer_size = decode_fixed32_le((uint8_t*)page_slice.data + page_slice.size - 4);
    if (!footer->ParseFromArray(page_slice.data + page_slice.size - 4 - footer_size, footer_size)) {
        return Status::Corruption("Bad page: invalid footer");
    }

    uint32_t body_size = page_slice.size - 4 - footer_size;
    if (body_size != footer->uncompressed_size()) { // need decompress body
        if (opts.codec == nullptr) {
            return Status::Corruption("Bad page: page is compressed but codec is NO_COMPRESSION");
        }
        SCOPED_RAW_TIMER(&opts.stats->decompress_ns);
        // Allocate APPEND_OVERFLOW_MAX_SIZE more bytes to make append_strings_overflow work
        std::unique_ptr<char[]> decompressed_page(
                new char[footer->uncompressed_size() + footer_size + 4 + vectorized::Column::APPEND_OVERFLOW_MAX_SIZE]);

        // decompress page body
        Slice compressed_body(page_slice.data, body_size);
        Slice decompressed_body(decompressed_page.get(), footer->uncompressed_size());
        RETURN_IF_ERROR(opts.codec->decompress(compressed_body, &decompressed_body));
        if (decompressed_body.size != footer->uncompressed_size()) {
            return Status::Corruption(
                    strings::Substitute("Bad page: record uncompressed size=$0 vs real decompressed size=$1",
                                        footer->uncompressed_size(), decompressed_body.size));
        }
        // append footer and footer size
        memcpy(decompressed_body.data + decompressed_body.size, page_slice.data + body_size, footer_size + 4);
        // free memory of compressed page
        page = std::move(decompressed_page);
        page_slice = Slice(page.get(), footer->uncompressed_size() + footer_size + 4);
        opts.stats->uncompressed_bytes_read += page_slice.size;
    } else {
        opts.stats->uncompressed_bytes_read += body_size;
    }

    *body = Slice(page_slice.data, page_slice.size - 4 - footer_size);
    if (opts.use_page_cache) {
        // insert this page into cache and return the cache handle
        cache->insert(cache_key, page_slice, &cache_handle, opts.kept_in_memory);
        *handle = PageHandle(std::move(cache_handle));
    } else {
        *handle = PageHandle(page_slice);
    }
    page.release(); // memory now managed by handle
    return Status::OK();
}
```

- PageCache
  - insert
  - lookup
```
bool StoragePageCache::lookup(const CacheKey& key, PageCacheHandle* handle) {
    auto* lru_handle = _cache->lookup(key.encode());
    if (lru_handle == nullptr) {
        return false;
    }
    *handle = PageCacheHandle(_cache.get(), lru_handle);
    return true;
}

void StoragePageCache::insert(const CacheKey& key, const Slice& data, PageCacheHandle* handle, bool in_memory) {
    auto deleter = [](const starrocks::CacheKey& key, void* value) { delete[](uint8_t*) value; };

    CachePriority priority = CachePriority::NORMAL;
    if (in_memory) {
        priority = CachePriority::DURABLE;
    }

    auto* lru_handle = _cache->insert(key.encode(), data.data, data.size, deleter, priority);
    *handle = PageCacheHandle(_cache.get(), lru_handle);
}

```

### RuntimeFilter
RuntimeFilterWorker

- HashJoiner::build_ht
- HashJoinNode::_push_down_in_filter(


RuntimeFilterProbeCollector
-  _runtime_join_filter_pushdown_limit默认就是1024000

能够下推的逻辑判断：
- 如果左右孩子为exchange node，不可以下推；
- 如果hash表的大小大于limit，不可以下推；



```
    if (_is_push_down) {
        if (_children[0]->type() == TPlanNodeType::EXCHANGE_NODE &&
            _children[1]->type() == TPlanNodeType::EXCHANGE_NODE) {
            _is_push_down = false;
        } else if (_ht.get_row_count() > _runtime_join_filter_pushdown_limit) {
            _is_push_down = false;
        }

        if (_is_push_down || !child(1)->conjunct_ctxs().empty()) {
            // In filter could be used to fast compute segment row range in storage engine
            RETURN_IF_ERROR(_push_down_in_filter(state));
            RETURN_IF_ERROR(_create_implicit_local_join_runtime_filters(state));
        }
    }

```

_create_implicit_local_join_runtime_filters
- build publish测
- build consume测
- 对于probe side，再下推runtime filter: child(0)->push_down_join_runtime_filter(state, &(child(0)->runtime_filter_collector()));

eval_runtime_bloom_filters

写入runtime filter逻辑：
- HashJoinNode::open
- _push_down_in_filter
  - 如果hash table的大小超过1024个，跳过； 
- RuntimeFilterHelper::fill_runtime_in_filter



#### 存储



```
// LoadChannelMgr -> LoadChannel -> TabletsChannel -> DeltaWriter
// All dispatched load data for this backend is routed from this classc
```
- LoadChannelMgr
- LoadStreamMgr
  - StreamLoadPipe

RoutineLoadTaskExecutor
StreamLoadExecutor

TabletsChannel



MemTableFlushExecutor
- 

DeltaWriter::flush_memtable_and_wait

MemTable::flush

DynamicCache


UpdateManager
DelVector

create_hash_index
HashIndex


SnapshotManager
TabletUpdates
Compaction
PushHandler
DeltaWriter
SchemaChangeWithSorting

create_rowset_writer
- RowsetWriterAdapter
- BetaRowsetWriter  
  - _flush_segment_writer


stream_load.cpp
commit_txn

DeltaWriter


```
    TabletManager* tablet_manager() { return _tablet_manager.get(); }
    TxnManager* txn_manager() { return _txn_manager.get(); }
    MemTableFlushExecutor* memtable_flush_executor() { return _memtable_flush_executor.get(); }
    fs::BlockManager* block_manager() { return _block_manager.get(); }
    UpdateManager* update_manager() { return _update_manager.get(); }
```

### update链路review


_check_and_resolve_conflict

---

- parallel_fragment_exec_instance_num

- InternalService.thrift
runtime_join_filter_pushdown_limit
runtime_filter_wait_timeout_ms
runtime_filter_send_timeout_ms


- StarRocks采用Hash算法作为分桶算法，同一分区内, 分桶键的哈希值相同的数据形成(Tablet)子表, 子表多副本冗余存储, 子表副本在物理上由一个单独的本地存储引擎管理, 数据导入和查询最终都下沉到所涉及的子表副本上, 同时子表也是数据均衡和恢复的基本单位。



- Coordinator

### FE进程执行主线
- StarRocksFE:main函数
- QeService: 提供Mysql服务
  - MysqlServer：调用ConnectScheduler实现调度
    - ConnectScheduler：在ExecutorService线性迟中提交ConnectProcessor任务
      - ConnectProcessor
      - processOnce
        - dispatch：针对不同的SQL类型处理
          - handleInitDb
          - handleFieldList：获取表的columns信息
          - handleChangeUser
          - handleResetConnnection
          - handlePing
          - handleQuery： COM_QUERY类型进行处理
            - 解析mysql协议
            - 调用StmtExecutor进行真正的执行
        - finalizeCommand
- FeServer： 提供thrift服务
  - MasterImpl
- HttpServer： 提供http服务
- FrontendServiceImpl


- StmtExecutor：处理COM_QUERY类型的Query
- execute: 真实的执行逻辑
    - Query和Insert可以路由到NewPlanner
    - 调用StatementPlanner生成Plan
- StatisticExecutor：处理Stats相关的Query

- DdlStmt
- SelectStmt
- InsertStmt

### QO生成Plan: StatementPlanner
目前只支持两种plan：SelectStmt和InsertStmt：
- Analyzer.analyze（见下）
- 如果是SelectStmt：createQueryPlan 
- 如果是InsertStmt: createInsertPlan

createQueryPlan实现：
- 调用RelationTransformer.transform生成logical plan
- 调用Optimizer生成physical plan
- 构建fragment exec plan


Scope：代表已Resolved的fileds的namespace；

#### Analyzer
Analyzer的analyze的实现，当前只支持如下几种：
- QueryStmt
  - QueryAnalyzer 
    - transformQueryStmt
      - analyzeOutfile
      - analyzeCTE
        - 遍历cte的views，顺序调用transformQueryStmt，生成QueryRelation
        - 每一个view最终会生成一个CTERelation
      - 如果是SelectStmt
        - 如果value list不为空
          - 遍历所有的value list，调用analyzeExpression，其调用ExpressionAnalyzer.analyzeExpression实现逻辑，ExpressionAnalyzer：
            - bottomUpAnalyze
              - visitSlot
              - visitFieldReference
              - visitArrayExpr
              - visitArrayElementExpr
              - visitCompoundPredicate
              - visitBetweenPredicate
              - visitBinaryPredicate
              - visitArithmeticExpr
              - visitTimestampArithmeticExpr
              - visitExistsPredicate
              - visitInPredicate
              - visitLiteral
              - visitIsNullPredicate
              - visitLikePredicate
              - visitCastExpr
              - visitFunctionCall
                - buildin支持的Function参考FunctionSet集合
                - 同时支持udf；
              - visitGroupingFunctionCall
              - visitCaseWhenExpr
              - visitSubquery
              - visitAnalyticExpr
              - visitInformationFunction
              - visitSysVariableDesc
              - visitDefaultValueExpr
          - 最后生成ValuesRelation
        - 如果表的table refs不为空：
          - 遍历所有的select list，并调用analyzeExpression
          - 最后生成ValuesRelation
        - 否则调用transformSelectStmt，执行如下逻辑：
          - analyzeWhere 
          - analyzeSelect
          - analyzeGroupBy
          - analyzeHaving
          - analyzeOrderBy
          - analyzeGroupingOperations
          - analyzeAggregations
          - analyzeWindowFunctions
          - analyzeState.setLimit
      - 如果是SetOperationStmt
        - transformSetOperationStmt 
- InsertStmt
  - InsertAnalyzer 
- AnalyzeStmt
  - analyzeAnalyzeStmt 
- CreateAnalyzeJobStmt
  - analyzeCreateAnalyzeStmt

#### RelationTransformer
- 如果开启cbo
  - buildCTEAnchorAndProducer实现cte复用 
  - 调用visit函数，针对不同的Node生成相应的Logical plan
- 否则直接调用visit函数，针对不同的Node生成相应的Logical plan

- visitCTE
- visitSelect
- visitUnion
  - LogicalUnionOperator
  - unoin算子会通过添加logical aggregate实现； 
- visitExcept
  - LogicalExceptOperator
- visitIntersect
  - LogicalIntersectOperator
- visitValues
  - ValuesTransformer
- visitTable
  - OLAP：
    - LogicalMetaScanOperator
    - LogicalOlapScanOperator
  - HIVE：
    - LogicalHiveScanOperator
  - SCHEMA
    - LogicalSchemaScanOperator
  - MYSQL
    - LogicalMysqlScanOperator
  - ELASTICSEARCH
    -  LogicalEsScanOperator
  - 最终生成LogicalProjectOperator
- visitSubquery
  - ExpressionMapping 
- visitJoin
  - LogicalJoinOperator 
- visitTableFunction
  - LogicalTableFunctionOperator

#### Optimizer
#### PlanFragmentBuilder
HashJoinNode:

hash_join_build_operator.cpp

HashJoinBuildOperator
- 如果_is_push_down:
  - 默认runtime_join_filter_pushdown_limit=1024k；
  - 创建runtime的bloom filter: _create_runtime_bloom_filters
