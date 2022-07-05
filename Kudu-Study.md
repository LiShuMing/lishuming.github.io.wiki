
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


# Raft协议

## Raft论文学习
[RAFT: In Search of an Understandable Consensus Algorithm (Extended Version). Ongaro & Ousterhout.](http://ramcloud.stanford.edu/raft.pdf)

Server上持久化的状态信息：
- 在响应RPC请求前在稳定存储上(stable storage)更新的信息：
  - currentTerm: server上最新的term(在每台机器上初始化时为0，单调递增)
  - votedFor: 在当前term下获取到的投票candidateId(如果没有，则为null)
  - log[]: 日志信息(wal)，每条日志包含状态机的命令信息+leader收到命令时的term；
- 在所有servers上的易变状态(volatile state):
  - commitIndex: commit的log entry的最大索引(初始化为0，单调递增)
  - lastApplied: 应用到状态机时的log entry的最大索引(初始化为0， 单调递增)
- 在leader上的易变状态(volatile state): 
  - nextIndex[]: 针对每台server，需要更新的下一个log entry的索引信息(在leader中初始化的Index + 1)
  - matchIndex[]: 针对每台server，将要同步到server的最大log entries索引(初始化为0，单调递增)

AppendEntries RPC
- 使用场景： Leader同步log entries时触发/心跳时
  - 输入参数：
    - term: leader的term
    - leaderId: follower用于重定向到leader
    - prevLogIndex: 在当前处理的log entry前的索引
    - prevLogTerm: prevLogIndex对应的term
    - entries[]: 需要保存的log信息(心跳时为空；效率期间可以一次发送多个)
    - leaderCommit: leader的commitIndex
  - 输出结果：
    - term: 当前的term，用于leader更新自己
    - success: 当follower包含prevLogIndex和prevLogTerm时返回true
- 接受者实现逻辑：
  - 如果term < currentTerm，返回false
  - 如果log中不包含prevLogIndex/prevLogTerm， 返回false
  - 如果log entry同已有log冲突(相同的log index但是不同的term)，删除已有的log entry以及后续的；
  - 追加log中不包含的所有新的log entry;
  - 如果leaderCommit > commitIndex, 设置commitIndex=min(leaderCommit, 最新log的index)


RequestVote RPC
- 使用场景： 候选者进行投票时
  - 参数：
    - term: 候选者的term
    - candidateId: 候选者的请求vote
    - lastLogIndex: 候选者最新的log索引
    - lastLogTerm: 候选者log的最新term
  - 结果：
    - term: currentTerm，用于候选者更新自己
    - voteGranted: 如果候选者获取到投票，则为true
- 接受者实现逻辑：
  - 如果term < currentTerm，返回false
  - 如果votedFor为null/candidateId，并且候选者的log至少是接受者的log(候选者的信息全)，则投票；

适合所有Sever的规则
- 针对所有的规则
  - 如果commitIndex > lastApplied，增加lastApplied，引用log[lastApplied]到状态机；
  - 如果请求/响应中term > currentTerm，设置currentTerm = term，并将该server切换为follower
- Followers
  - 只响应candidates和leader的请求
  - 当选举超时(没有从当前leader中收到AppendEntries命令或者向候选者选举超时)，该follower转换为candidate
- Candidates
  - 一旦转换为candidate，则开始进行选举：
    - 增加currentTerm
    - 给自己投票
    - 重置选举计时器
    - 向其他各个server发送RequestVote请求
  - 如果收到集群中的大多数机器的投票：成为leader
  - 如果从新leader中收到AppendEntries请求，转换为follower
  - 如果选举超时，重新开启选举
- Leaders
  - 刚选举成功，发送AppendEntries（空数据，类似心跳）到其他server，在空闲周期内重复进行，以避免选举超时；
  - 如果收到client的“追加log entry到本地log”的命令， 发送该log entry之后的entry到状态机
  - 如果last log index >= follower的 nextIndex，则发送该follower从该nextIndex起之后的log entry:
    - 如果成功，更新follower的nextIndex和matchIndex；
    - 如果失败，因为log的不一致性，nextIndex递减并重试；
  - 如果存在N >= commitIndex， 同时大多数机器matchIndex[i] >= N 并且log[N].term = currentTerm， 则设置commintIndex=N

## Raft在Kudu中的实现
名词解释
- TabletReplica: tablet在raft协议中的一个副本；
- TabletMetadata: 可以用来描述一个tablet的`block tracking`元信息；
- ConsensusMetadata: 提供read/write和持久化raft协议相关的元信息方法；
- TabletBootstrap: tablet初始化、启动相关方法类，同时调用raft协议相关方法；
- TransactionState: 事务状态
    - WriteTransactionState: 应用于insert/mutate的事务状态，该类包含事务中相关的变量：
        - 解码后的数据；
        - 行锁引用；
        - 该operation执行完毕后的结果引用；
- TransactionDriver: 在raft协议中充当leader的角色的，事务驱动者；
- RaftConsensus: 一次raft协议交互
- Peer

在Kudu中，Raft协议的使用有两处：
- master之间
- tablet之间
    - 在`TSTabletManager::Init`初始化时，会初始化`InitLocalRaftPeerPB`

tablet_service(TabletServerService协议)
- TabletServiceImpl::Write:
    - 基于tablet_manager查询该tablet_id所在的replica
    - 根据请求token判断是否有insert/update/delete的权限；
    - 写入前校验memory的软限，进行熔断策略；
    - 构造`WriteTransactionState`写入状态, 并调用`TabletReplica::SubmitWrite`方法提交状态；
        - 生成`TransactionDriver`，并调用`TransactionDriver::ExecuteAsync`方法执行写入任务；
        - (Prepare阶段)TransactionDriver::Prepare
        - RaftConsensus::Replicate
            - leader先通过双队列写入log中，堆栈信息：
                - RaftConsensus::AppendNewRoundToQueueUnlocked
                - PeerMessageQueue::AppendOperations
                - LogCache::AppendOperations
                - Log::AsyncAppendReplicate
                - Log::AsyncAppend
                - Log::AppendThread::Wake
            - 调用`PeerManager::SignalRequest`通知follower
                - PeerManager::SignalRequest: 遍历所有的peer，逐一调用`Peer::SignalRequest`
                - Peer::SendNextRequest
                - Peer::ProcessResponse
                - Peer::DoProcessResponse
                - PeerMessageQueue::ResponseFromPeer:处理peer返回的结果；
        - (Apply阶段)TransactionDriver::ApplyAsync
            - TransactionDriver::ApplyTask
            - Tablet::ApplyRowOperations
            - Tablet::ApplyRowOperation
- TabletServiceImpl::Scan:

    - 

ConsensusBootstrapInfo
- TSTabletManager::OpenTablet
    - BootstrapTablet：初始化Tablet
        - TabletBootstrap::Bootstrap
        - TabletBootstrap::OpenTablet:启动tablet
        - TabletBootstrap::RunBootstrap: 初始化`last_id` 和 `last_committed_id`，
    - `replica->Start`: tablet开始运行
        - consensus_->Start: 开始执行raft协议
        - RaftConsensus::Start
            - PeerMessageQueue
                - QueueState: queue_state_
                    - next_index: 下一个发送给peer的index
                    - last_received：
                    - last_known_committed_index
                    - last_exchange_status
                    - peer_pb
                    - active_config: raft peer配置信息
            - PeerManager
                - tablet_id_: tablet id
                - peers_:  管理着相关联的多个peers
                - log_: wal日志
                - queue_: PeerMessageQueue队列
            - ReportFailureDetected 
                - RaftConsensus::StartElection
                - RaftConsensus::ElectionCallback
                - RaftConsensus::DoElectionCallback


Peer::SendNextRequest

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