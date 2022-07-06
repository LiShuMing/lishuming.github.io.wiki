
## Query Executioin

#### BlockingJoinNode




BlockingJoinNode
-  an integrated join build, where the JoinBuilder is owned by the BlockingJoinNode
- a separate join build, where the JoinBuilder is owned by a separate build fragment co-located in the same Impala daemon, and the join node synchronizes with the builder to access build-side data structures

- Open阶段
- ProcessBuildInputAndOpenProbe
- 对左孩子（inner side）进行
- ProcessBuildInputAsync
  - SendBuildInputToSink
    - 一直调用hild(1)->GetNext直到eos：将输出的record_batch，调用JoinBuilder->Send方法
    - 结束的时候调用JoinBuilder->FlushFinal
JoinBuilder


hash-table
- a vector of buckets
	- index: hash mod
	- value: 
		- 指向slot（tuple-stream）的指针
		- linked list的
## Release Note
### 4.1
- https://impala.apache.org/docs/release-notes-4.1.html