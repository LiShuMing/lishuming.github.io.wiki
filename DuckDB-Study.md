DuckDB is implemented in C++ 11, should compile with GCC and clang, uses CMake to build and [Catch2](https://github.com/catchorg/Catch2) for testing. In addition, we use [Jenkins](https://jenkins.io/) as a CI platform. DuckDB uses some components from various Open-Source databases and draws inspiration from scientific publications. 

Here is an overview:
- Parser: We use the PostgreSQL parser that was [repackaged as a stand-alone library](https://github.com/lfittl/libpg_query). The translation to our own parse tree is inspired by [Peloton](https://pelotondb.io/).
- Shell: We have adapted the [SQLite shell](https://sqlite.org/cli.html) to work with DuckDB.
- Tests: We use the [SQL Logic Tests from SQLite](https://www.sqlite.org/sqllogictest/doc/trunk/about.wiki) to test DuckDB.
- Query fuzzing: We use [SQLsmith](https://github.com/anse1/sqlsmith) to generate random queries for additional testing.
- Date Math: We use the date math component from [MonetDB](https://www.monetdb.org/).
- SQL Window Functions: DuckDB's window functions implementation uses Segment Tree Aggregation as described in the paper "Efficient Processing of Window Functions in Analytical SQL Queries" by Viktor Leis, Kan Kundhikanjana, Alfons Kemper and Thomas Neumann.
- Execution engine: The vectorized execution engine is inspired by the paper "MonetDB/X100: Hyper-Pipelining Query Execution" by Peter Boncz, Marcin Zukowski and Niels Nes.
- Optimizer: DuckDB's optimizer draws inspiration from the papers "Dynamic programming strikes back" by Guido Moerkotte and Thomas Neumman as well as "Unnesting Arbitrary Queries" by Thomas Neumann and Alfons Kemper.
- Concurrency control: Our MVCC implementation is inspired by the paper "Fast Serializable Multi-Version Concurrency Control for Main-Memory Database Systems" by Thomas Neumann, Tobias Mühlbauer and Alfons Kemper.
- Storage: DuckDB uses DataBlocks for persistent storage as described in the paper "Data Blocks: Hybrid OLTP and OLAP on Compressed Storage using both Vectorization and Compilation" by Harald Lang, Tobias Mühlbauer, Florian Funke, Peter Boncz, Thomas Neumann and Alfons Kemper
- Regular Expression: DuckDB uses Google's [RE2](https://github.com/google/re2) regular expression engine.

---

## Optimizer

- ConstantFoldingRule

Optimize:
- RunOptimizer： 利用ExpressionRewriter 执行expression重写:  不改变plan的逻辑结构，只是simplify expression tree；
- RunOptimizer：执行filter_rollup
- RunOptimizer： 执行filter_pushdown
- REGEX_RANGE
- IN_CLAUSE
- JOIN_ORDER
  - 执行join reordering，同时Rewrite cross join + filters=>joins + filter pushdown
- DELIMINATOR

## Query Engine
### Sort
- 基于morsel-driver并行逻辑，首先每个线程基于radix sort进行内部排序；
- 然后基于多路归并算法合并每个线程；

- K-Way: 多路归并，适合于外排；
- Cascasde Merge：适合于内存排序，合并两个list直到只剩下一个list；
- DuckDB主要是内存排序，所以选择了CascaseMerge。真实实现是基于MergePath[https://arxiv.org/pdf/1406.2628.pdf]
- 因为列式会造成reorder的而是会随机读，最后选择了基于Row处理；
-  It uses a least-recently-used queue to decide which blocks to write. More on how to properly use this queue in the appendix.

## 参考
- https://duckdb.org/2021/08/27/external-sorting.html



