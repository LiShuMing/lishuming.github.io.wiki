### Blog Wiki

- SUSE: https://documentation.suse.com/sles/12-SP4/html/SLES-all/book-sle-tuning.html
- http://spec.org/
- http://spcresults.org/
- https://www.vmware.com/products/vmmark.html
- https://www.1024cores.net/home/lock-free-algorithms/queues
- https://www.jianshu.com/p/120e8dfa89d3
- http://sigmod.github.io/
- https://webkit.org/blog/6161/locking-in-webkit/


- SQLServer Query Process: 
	- https://docs.microsoft.com/en-us/sql/relational-databases/query-processing-architecture-guide?view=sql-server-ver15#query-processing-enhancements-on-partitioned-tables-and-indexes
	- https://docs.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide?view=sql-server-ver15
        - https://docs.microsoft.com/en-us/previous-versions/sql/sql-server-2008-r2/ms177484(v=sql.105)
        - https://docs.microsoft.com/en-us/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described?view=sql-server-2017
        - https://docs.microsoft.com/en-us/sql/relational-databases/system-catalog-views/sys-indexes-transact-sql?view=sql-server-2017

- Snowflake :
	- https://docs.snowflake.com/en/user-guide/tables-clustering-keys.html

- Balancing vectorized query execution with bandwidth-optimized storage
	- https://dare.uva.nl/search?identifier=5ccbb60a-38b8-4eeb-858a-e7735dd37487

- Cockcroack
	- https://www.cockroachlabs.com/docs/v21.1/architecture/sql-layer#sql-parser-planner-executor

- VLDB:
	- http://vldb.org/pvldb/vol14-volume-info/

- MySQL Doc: https://dev.mysql.com/doc/refman/8.0/en/window-functions-frames.html
- Doris Doc: http://doc.dorisdb.com/2146004
- Linux Kernal index: https://lwn.net/Kernel/Index/

---
Github有趣的项目
* You-get: https://github.com/soimort/you-get
* 任正非思想：https://github.com/ttpianobirds/RenZhengfei
* 买房： https://github.com/houshanren/hangzhou_house_knowledge
* 面试： https://github.com/0voice/interview_internal_reference
* Java技术栈： https://github.com/Snailclimb/JavaGuide
* 程序员技能：https://github.com/TeamStuQ/skill-map
* 计算机笔记： https://github.com/CyC2018/CS-Notes
* Public speaking: https://github.com/vmbrasseur/Public_Speaking
* 后端架构：https://github.com/xingshaocheng/architect-awesome
* 系统设计：https://github.com/donnemartin/system-design-primer
* Streaming 论文：https://github.com/lw-lin/streaming-readings
* 好文翻译：https://github.com/oldratlee/translations
* 分布式学习：https://github.com/binhnguyennus/awesome-scalability
* 事务学习：https://github.com/ept/hermitage
* Java版本算法实现：https://github.com/TheAlgorithms/Java
* 国内互联网架构：https://github.com/davideuler/architecture.of.internet-product
* 何登成文章：https://github.com/hedengcheng/tech
* Raft论文分享：https://github.com/maemual/raft-zh_cn
* leetcode实现：https://github.com/haoel/leetcode
* 编程之法：https://github.com/julycoding/The-Art-Of-Programming-By-July
* 免费编程书籍：https://github.com/justjavac/free-programming-books-zh_CN
* what happen when: https://github.com/skyline75489/what-happens-when-zh_CN



* 《Efficient Locking for Concurrent Operations on B-Trees》
* 《A Symmetric Concurrent B-Tree Algorithm》

---


gdb 打开一次 info proc all 找到 binary 全路径。然后退出加到 gdb 命令行里再重新打开。
有个哥们整理了一些GDB的小技巧，其中有几条我准备试试，hxxps://github.com/basinilya/wisdom/blob/master/prog/gdb/gdb-faq.txt。 ​​​
- https://ata.alibaba-inc.com/articles/204347



- https://dare.uva.nl/search?identifier=5ccbb60a-38b8-4eeb-858a-e7735dd37487
https://docs.starburst.io/355-e/admin/properties-optimizer.html

---

Planner framework
* 1979, Access Path Selection in a Relational Database Management System, SIGMOD  解读 
* 1979, Query Processing in Main Memory Database Management Systems, VLDB   
* 1988, Grammar-like Functional Rules for Representing Query Optimization Alternatives, SIGMOD 
* 1993, The Volcano Optimizer Generator- Extensibility and Efficient Search, ICDE 解读 
* 1995, The Cascades Framework for Query Optimization, IEEE Data engineering Bulltin 解读 
* 1998, An Overview of Query Optimization in Relational Systems, PODS 
* 2014, Orca: A Modular Query Optimizer Architecture for Big Data, SIGMOD  解读 
* 2016, The MemSQL Query Optimizer: A modern optimizer for real-time analytics in a distributed database, VLDB  解读 
* 2012, Testing the Accuracy of Query Optimizers, DBTest  解读 

Transformation
* 1995, Eager Aggregation and Lazy Aggregation, VLDB 
* 2000, Parameterized Queries and Nesting Equivalences, Microsoft Research 
* 2001, Orthogonal Optimization of Subqueries and Aggregation, SIGMOD 
* 2003, WinMagic : Subquery Elimination Using Window Aggregation, SIGMOD  解读 
* 2006, Cost-based query transformation in Oracle, VLDB  解读 
* 2009, Enhanced subquery optimizations in Oracle, VLDB  解读 
* 2015, Unnesting Arbitrary Queries, BTW 
* 2017, The Complete Story of Joins, BTW 

Join Order Optimization
* 2006, Analysis of Two Existing and One New Dynamic Programming Algorithm for the Generation of Optimal Bushy Join Trees without Cross Products, VLDB  解读 
* 2008, Dynamic Programming Strikes Back, SIGMOD  解读 
* 2013, On the Correct and Complete Enumeration of the Core Search Space, SIGMOD  解读 
* 2018, Adaptive Optimization of Very Large Join Queries, SIGMOD  解读 
* 2018, Improving Join Reorderability with Compensation Operators, SIGMOD 

Functional Dependency & Physical Properties
* 1996, Fundamental Techniques for Order Optimization, SIGMOD  解读 
* 2004, An Efficient Framework for Order Optimization, ICDE 
* 2010, Incorporating Partitioning and Parallel Plans into the SCOPE Optimizer, ICDE   解读 
* 2011, Accelerating Queries with GroupBy and Join by Group join, VLDB   解读 

Cost Model
* 1996, Modelling Costs for a MM-DBMS, in Real-Time Databases 
* 1996, SEEKing the truth about ad hoc join costs, IBM Almaden Research Center 
* 2014, Approximation Schemes for Many-Objective Query Optimization, SIGMOD 

Statistics
Histogram
* 1984, Accurate Estimation of the Number of Tuples Satisfying a Condition, SIGMOD 
* 1993, Optimal Histograms for Limiting Worst-Case Error Propagation in the Size of Join Results, ACM Trans. on Database Systems 
* 1993, Universality of Serial Histograms, VLDB 
* 1995, Balancing Histogram Optimality and Practicality for Query Result Size Estimation, SIGMOD 
* 1996, Improved Histograms for Selectivity Estimation of Range Predicates, SIGMOD 
* 1997, SEEKing the truth about ad hoc join costs, VLDB 
* 2003, The History of Histograms, VLDB 
* 2009, Preventing Bad Plans by Bounding the Impact of Cardinality Estimation Errors, VLDB 
* 2010, Histograms Reloaded: The Merits of Bucket Diversity, SIGMOD 
* 2014, Exploiting Ordered Dictionaries to Efficiently Construct Histograms with Q-Error Guarantees in SAP HANA, SIGMOD 
* 2015, How Good Are Query Optimizers, Really?, VLDB 

Probabilistic Counting
* 2000, Towards Estimation Error Guarantees for Distinct Values, SIGMOD/PODS 
* 2001, Distinct Sampling for Highly-Accurate Answers to Distinct Values Queries and Event Reports, VLDB 
* 2005, An Improved Data Stream Summary:The Count-Min Sketch and its ApplicationsJournal of Algorithms 
* 2007, New Estimation Algorithms for Streaming Data: Count-min Can Do More 
* 2013, HyperLogLog in Practice: Algorithmic Engineering of a State of The Art Cardinality Estimation Algorithm, ACM 

Others
* 2002, Exploiting Statistics on Query Expressions for Optimization, ACM 
* 2017, Adaptive Statistics in Oracle 12c, VLDB 
* 2017, Statisticum: Data Statistics Management in SAP HANA, VLDB 
* 2019, Pessimistic Cardinality Estimation: Tighter Upper Bounds for Intermediate Join Cardinalities, SIGMOD 
* 2019, Deep Unsupervised Cardinality Estimation, VLDB 
* 2020, NeuroCard: One Cardinality Estimator for All Tables, VLDB 

Query feedback loop
* 2001, LEO – DB2’s LEarning Optimizer, VLDB 
* 2004, Robust Query Processing through Progressive Optimization, SIGMOD 
* 2004, Automated Statistics Collection in DB2 UDB, VLDB 
* 2008, Optimizer plan change management: improved stability and performance in Oracle 11g, VLDB 
* 2015, Adaptive Query Processing in the Looking Glass, CIDR 

MPP optimization
* 1995, DB2 Parallel Edition, IBM System Journal 
* 2004, Parallel SQL execution in Oracle 10g, SIGMOD 解读 
* 2012, Query Optimization in Microsoft SQL Server PDW, ACM   解读 
* 2013, Adaptive and big data scale parallel execution in Oracle, VLDB 解读 
* 2014, Optimizing Queries over Partitioned Tables in MPP Systems, SIGMOD  解读 

Benchmark
2013, TPC-H Analyzed: Hidden Messages and Lessons Learned from an Influential Benchmark, tpc.org  解读
2020, Quantifying TPCH Choke Points and Their Optimizations, VLDB  解读
