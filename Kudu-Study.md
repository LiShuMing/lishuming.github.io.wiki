
### Tablet
- ApplyRowOperations
  - BulkCheckPresence
    - CheckRowPresent 
  - ApplyRowOperation
    - FindRowSetsToCheck
    - CheckRowPresent
    - 开始写入
      - InsertOrUpsertUnlocked
        - MemRowSet::MutateRow
        - MemRowSet::Insert
      - MutateRowUnlocked
      - 
Compaction::ApplyMutationsAndGenerateUndos


### WAL
- AsyncAppendCommit
- Log::AppendThread::HandleBatches
Log::GC

文件系统

- Tablet::FlushUnlocked
- Tablet::DoMergeCompactionOrFlush
-  DiskRowSetWriter::Open
  -  MultiColumnWriter
- DeltaFileWriter  

- FsManager::Open
- FsManager::CreateNewBlock


### Cache
LogCache::AppendOperations

LocalTabletWriter(test)


### Raft

TabletServiceImpl::Write
TabletReplica::SubmitWrite
OpDriver::ApplyTask

OpState 
WriteOp::Prepare
- Tablet::AcquireRowLocks
- WriteOpState::AcquireRowLocks

WriteOp::Apply

Log::AsyncAppendCommit

ApplyRowOperations
Tablet::ApplyRowOperations

RaftConsensus::NonTxRoundReplicationFinished


- RaftConsensus
- RaftConsensus::Replicate

### MVCC
MvccSnapshot
MemRowSet: 每行需维护带有时间戳的链表；
DiskRowSet: 

---


RowSet:
- MemRowSet
  - MemRowSet在内存中是一颗B+ Tree的结构，叶子节点负责存储key和相应的数据value，每个叶子节点间由next指针进行连接。
  - 数据在叶子节点中是key排序的，每一个key对应的value中负责存储对应的数据以及修改。
  - 对同一个key的数据的修改会通过mutation的next指针进行连接，即类似于append的模式，记录时会打上相应时戳，可以方便Mvcc的版本管理。
  - 当MemRowSet数据刷入磁盘时会对同一个Key的value进行修改的apply并且生成对应的UNDO 记录。

- DeltaMemRowSet
  - 当发生对DiskRowSet中数据的修改时，不能添加到MemRowSet上，而是添加到DeltaMemStore上;
  - DeltaMemStore和MemRowSet结构类似，只是两者负责的主键范围不一致，DeltaMemStore负责的主键范围已经固定为DiskRowSet的Base data中的主键，所以其不会有插入(Insert)的操作，但会有Update操作。而MemRowSet中负责的主键范围是随着新插入的数据而改变的。
  - DeltaMemStore同样是一颗B+ Tree，叶子节点存储的key不是table的主键，而是由对应的table的主键在DiskRowSet的行号rowid和修改操作的时戳timestamp共同组成，value存储的是这次修改信息。DeltaMemStore与MemRowSet一样也会在后台刷入磁盘，其形成REDO Delta文件。

- DiskRowSet
  - CFleSet
    - BaseData
      - 每列数据对应一个CFile
    - BloomFile
      - 对应一个CFile
    - AdhocIndex
      - 仅针对复合主键，对应一个CFile
  - Delta Files
    - UndoFile
      - 负责存储对Base data的历史应用修改，用于回滚操作;
      - （也可以对应多个）对应一个CFile；
    - RedoFile
      - 负责存储对Base data未应用修改，用于获取新数据;
      - 可以由多个，每个对应一个CFile；
        - 其内部是行式存储，每一行数据为key和对应的修改信息(同样适用有UndoFile);
        - 除了主要的修改操作的数据外，UNDO/REDO Delta还存储了对于此部分修改的一个描述数据，其主要记录了此部分修改中的最大最小时戳，删除操作个数，发生update的列的id等;
        - 这部分描述数据可以加快对DiskRowSet的扫描，例如在DiskRowSet的Base data中找到某个主键后，需要判断该主键的行是否被删除，需要遍历该DiskRowSet的所有REDO Delta，此时可以通过每个REDO Delta的DeltaStats数据中的delete_count快速判断该REDO Delta需不需要被扫描。

TabletMetadata

#### 同BigTable(HBase)的比较

> 1. 一个指定key只会在出现在tablet的一个RowSet中；
> 2. 磁盘数据的突变是基于数字格式的row_ids，而不是任意的key;
> 3. 时间戳字段不是data 模型的一部分；

# Raft协议

# 读写流程梳理

# CFile文件格式

# MVCC实现

# 参考：
- Kudu基于Clion的构建：https://kudu.apache.org/docs/installation.html
- Kudu已知的缺陷问题：https://kudu.apache.org/docs/known_issues.html
- Kudu整体了解：https://kudu.apache.org/docs/schema_design.html
- http://vertica-forums.com/viewtopic.php?f=48&t=345&start=10
- http://vldb.org/pvldb/vol5/p1790_andrewlamb_vldb2012.pdf
- http://www.packtpub.com/article/transaction-model-of-postgresql

# Kudu Range Partition 实现分析

# Kudu Master
Master::StartAsync中注册的服务有：

- MasterServiceImpl
- ConsensusServiceImpl
- TabletCopyServiceImpl

同时，还有：

- maintenance_manager_

## CatalogManager

CatalogManger主要保存Kudu保存的表/tablets信息。Kudu中所有的表信息，在内存中保存在TableInfo和TabletInfo中，在磁盘中相对应地保存在"sys-catalog"中。当master启动时，sys-catlog会被加载至内存中。

在CatalogManager中保存了一下信息：

- table id -> TableInfo
- table name -> TableInfo
- tablelet id -> TableletInfo

代码如下：
```
  typedef std::unordered_map<std::string, scoped_refptr<TableInfo>> TableInfoMap;
  typedef std::unordered_map<std::string, scoped_refptr<TabletInfo>> TabletInfoMap;
  
  // Table maps: table-id -> TableInfo and table-name -> TableInfo
  TableInfoMap table_ids_map_;
  TableInfoMap table_names_map_;

  // Tablet maps: tablet-id -> TabletInfo
  TabletInfoMap tablet_map_;
```


#### 创建表流程

1. Client->Master请求： 创建表请求CreateTableRequestPB（包含schema、分区信息）；
2. Master: CatalogManager::CreateTable()
- a. 校验用户请求(schema是否合法)；
- b. 设置默认信息：如果没有分区信息，默认基于primary key添加range partition，但不会添加hash partition;设置默认replica副本数；
- c. 校验表名是否存在（针对已经被删除的表？）；
- d. 在内存中添加TableInfo和TabletInfo信息，现在用户依然不可见；
- e. 将tablet和table信息写入sys-catalog;
- f. 在内存中commit()，用户可见；

3. Master->Client： master返回table->id()；

#### 删除表流程

1. （在内存中）查找该table，并锁定，标记该表为removed状态；
2. （在内存中）查找该表下的tablets，锁定，并标记为removed状态；
3. 更新将对应的table和tablet在sys-catalog更新为removed状态；
4. 将table名字从by-name map中删除；
5. commit tablet状态；
6. commit table状态；
7. 终端该表中正在运行的tasks;
8. 向tablet所在所有副本发送DeleteTablet()请求;

#### 变更表流程

#### 处理Tablet报告

#### 心跳

心跳为Tablet发送给Master的，跟进master.proto，心跳包含：

- Tablet server节点示例信息：示例uuid，节点sequence number；
- 注册信息：当tablet server节点 启动或者master主动需要重新注册时汇报的信息
- tablet 报告： 当tablet server变更时汇报的信息；

Master处理心跳信息流程：

1. 校验是否为注册信息，如果是：注册该ts示例到TSManager；
2. 从TSManager返回TSDescriptor， 如果TSDescriptor没有收到，向ts返回“重新注册”；
3. 更新心跳时间（？）；
4. 如果心跳信息中包含tablet报告，CatalogManager会处理该报告并更新SystemTable中的cache信息；如果么有，master向ts返回“全部tablet报告”；
5. 向ts返回成功；

```
message NodeInstancePB {
  // tablet启动时创建的唯一id，持久化于磁盘
  required bytes permanent_uuid = 1;

  // 每次启动+1，确定启动、变更信息
  required int64 instance_seqno = 2;
}

message TSToMasterCommonPB {
  required NodeInstancePB ts_instance = 1;
}

message TabletReportPB {
  // 如果是false， 不是增量信息，为全量信息，之前的信息作废
  required bool is_incremental = 1;
  // 变更信息
  repeated ReportedTabletPB updated_tablets = 2;
  // 被删除的tablet ids
  repeated bytes removed_tablet_ids = 3;
  // tablet生成的report的seq数
  required int32 sequence_number = 4;
}

// tablet汇报给master的信息
message TSHeartbeatRequestPB {
   // tablet基本信息
  required TSToMasterCommonPB common = 1;
  // 当tablet启动向master注册时带的信息，包含tablet host、端口及版本等.
  optional ServerRegistrationPB registration = 2;
  // 当tablet变更时向master带的信息
  optional TabletReportPB tablet_report = 3;
  // TODO; add a heartbeat sequence number?
  // TODO: perhaps add some very basic metrics reporting here, like
  // free space, reqs/sec, etc?
  // tablet数量
  optional int32 num_live_tablets = 4;
  // 签名信息
  optional bytes csr_der = 5;
  // 最新的tsk序列号
  optional int64 latest_tsk_seq_num = 6;
}
### TSManager

TSManager主要存储ts向master汇报的信息，该信息存储在TSDescriptorMap中，其中key为ts的uuid，value为TSDescriptor（指针）；
```
typedef std::unordered_map<
    std::string, std::shared_ptr<TSDescriptor> > TSDescriptorMap;
TSDescriptorMap servers_by_id_;

# Kudu TServer

TabletServer::Start中注册的服务有：
- TabletServiceImpl
- TabletServiceAdminImpl
- ConsensusServiceImpl
- TabletCopyServiceImpl

同时，还有：
- fs_manager_
- heartbeater_
  - Heartbeater::Thread::RunThread
- maintenance_manager_
  - TabletOpBase
    - CompactRowSetsOp
    - MinorDeltaCompactionOp
    - MajorDeltaCompactionOp
    - UndoDeltaBlockGCOp
  - TabletReplicaOpBase
    - FlushDeltaMemStoresOp
    - LogGCOp


## Kudu Tablet Server 组件剖析

### FsManager
```
const char *FsManager::kWalDirName = "wals";
const char *FsManager::kWalFileNamePrefix = "wal";
const char *FsManager::kWalsRecoveryDirSuffix = ".recovery";
const char *FsManager::kTabletMetadataDirName = "tablet-meta";
const char *FsManager::kDataDirName = "data";
const char *FsManager::kCorruptedSuffix = ".corrupted";
const char *FsManager::kInstanceMetadataFileName = "instance";
const char *FsManager::kConsensusMetadataDirName = "consensus-meta";
```

## Tablet 存储结构
概念介绍：
- Block: Kudu中最小的数据单元，用于管理文件/日志，int64代表唯一的文件路径;
  - Block是顺序写的，不可变的，支持多线程安全访问，写入不支持多线程；
  - BlockManager提供了两种实现方式：
    - FileBlockManager
    - LogBlockManager
- TabletMetadata: tablet的元信息管理，包含了该tablet的所有元信息；
  - 初始化时会通过`TSTabletManager`从tablet文件中load；

DeltaStore
- DeltaMemStore
- DeltaFileReader

Tablet的创建/加载流程：
- TSTabletManager::CreateNewTablet
  - TabletMetadata::CreateNew
  - ConsensusMetadataManager::Create
  - CreateAndRegisterTabletReplica
  - TSTabletManager::OpenTablet
- TSTabletManager::OpenTabletMeta
  - TabletMetadata::Load

TabletMetadata中的主要数据结构：
```
  // The min and max keys of the rowset.
  boost::optional<std::string> min_encoded_key_;
  boost::optional<std::string> max_encoded_key_;

  BlockId bloom_block_;
  BlockId adhoc_index_block_;

  // Map of column ID to block ID.
  ColumnIdToBlockIdMap blocks_by_col_id_;
  std::vector<BlockId> redo_delta_blocks_;
  std::vector<BlockId> undo_delta_blocks_;

  int64_t last_durable_redo_dms_id_;

  // Number of live rows on disk, excluding those in [MRS/DMS].
  int64_t live_row_count_;
```