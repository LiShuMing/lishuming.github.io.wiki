
### 原子性
memory_order_acquire操作: 保证调用之后的读写操作不会重排到前面来
memory_order_release操作: 阻止这个调用之前的读写操作被重排到后面去

memory_order_consume操作：防止在其后对原子变量有依赖的操作被重排到前面去
memory_order_acq_rel操作：作在内存序中的作用想象为将release操作和acquire操作捆在一起，因此任何读写操作的重拍都不能跨越这个调用
memory_order_seq_cst操作：


atomic提供了常见且容易理解的方法：
- store
- load
- exchange
- compare_exchange_weak
- compare_exchange_strong

weak版本的CAS允许偶然出乎意料的返回（比如在字段值和期待值一样的时候却返回了false）;

### decltype

decltype推导三规则:
1.如果e是一个没有带括号的标记符表达式或者类成员访问表达式，那么的decltype(e)就是e所代表的实体的类型。如果没有这种类型或者e是一个被重载的函数，则会导致编译错误。
2.如果e是一个函数调用或者一个重载操作符调用，那么decltype(e)就是该函数的返回类型）。
3.如果e不属于以上所述的情况，则假设e的类型是T：当e是一个左值时，decltype(e)就是T&；否则（e是一个右值），decltype(e)是T。

