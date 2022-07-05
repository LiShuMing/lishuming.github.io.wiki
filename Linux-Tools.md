

### 常用工具

```
man proc

dd if=/boot/vmlinuz skip=$(grep -a -b -o -m 1 -e $'\x1f\x8b\x08\x00' /boot/vmlinuz | cut -d: -f 1) bs=1 | zcat > vmlinuzu

# -M att表示按AT&T汇编语法进行反汇编。
objdump -D -M att vmlinuzu > vmlinuzu_D.dis

# 查看完整的命令行
cat  /proc/17697/cmdline

关闭所有的jobs:
kill -9 $(jobs -p)

CC=/usr/bin/gcc CXX=/usr/bin/g++ cmake ..

```

### 评测工具
```
sysbench
speccpu
fio
iometer
netperf
TPC-X
lmbench
```

### 火焰图
```
git clone https://github.com/brendangregg/FlameGraph.git

sudo perf record -F 99  -g -p 188095 -- sleep 30 
perf record --call-graph lbr -F 100 -t ${线程 ID} # -F 100 意味着1s进行100次采样, 100这个值实测对线上几乎没有影响.
perf script > out.perf
stackcollapse-perf.pl out.perf > out.folded && flamegraph.pl out.folded > kernel.svg
```

### Top
```
top -p `pidof 进程名称`  # 按H展开
```

### Perf
```
top -H -p 28923
perf top -g  -p 28976
vtune -collect hotspots -call-stack-mode all -no-summary  -d 120  -target-pid=28923
sudo perf stat -e cs -t tid_of_service_0 sleep 10

apt-get install python3 graphviz
或者
yum install python3 graphviz
pip install gprof2dot

perf record -F 99 -p 进程号 -g -- sleep 60
perf script | c++filt | gprof2dot -f perf | dot -Tpng -o output.png
```

### 网络相关
```
https://man7.org/linux/man-pages/man8/ss.8.html
```

### Vtune

$cat /proc/131914/status |grep NSpid
NSpid:  52309   7

$sudo nsenter -t 39175 -m -p
```
vtune -collect hotspots -call-stack-mode all -no-summary -d 180 -target-pid=10695
vtune -collect hotspots -d 60 -r r000hs -target-pid 15

p (*(*(niagara::query::SimpleRecordBatch*)(pending_record_batches_._M_impl._M_start[0]._M_ptr)).columns_._M_impl._M_start[0]._M_ptr).type_._M_ptr

```

### GDB

```
set logging file core_gdb_info.log
set logging on

# 不要分页，一次性把东西打完
set pagination off

# 把显示的信息同时写到日志文件里
set logging file core_gdb_info.log
set logging on

# 不要分页，一次性把东西打完
set pagination off
```

### pigz
```
tar -cvf - ./TPCH/ |pigz -k > /tmp/pp1.gz
```

### systemtap

---

## 1.工具概览

图源：http://www.brendangregg.com/linuxperf.html
![IMAGE](quiver-image-url/DE832C5F6D707F5D445523F7521BBFE0.jpg =1100x844)

## 2.网络
一个网络包的旅程：https://102.alibaba.com/detail/?id=166

### 2.1 网络连通性

```
#### 检查网络连通性(通过ping网关/对端网关/对端进行分段测试，通过tcpdump确认是否收到包)

netstat -rn #查看网关，以0.0.0.0开始的行的gateway是默认网关
ping 127.0.0.1 -s 64000 #指定packet size进行ping，一般应小于1ms
sudo tcpdump -i eth2 icmp #抓ping的包

#### 检查网卡状态

ip addr show #state是否是UP
ip link set eth0 up #启用被禁用的网卡
ip route show
ifconfig

route -n #查看路由表
ip route get 127.0.0.1 //返回目标ip最终实际所选用的路由

####检查iptables配置
sudo iptables --list-rules

####检查tc配置
sudo tc qdisc show dev eth2

####telent检查端口连通性
telnet 127.0.0.1 2376
```

### 2.2 网络连接数
```
netstat -n | awk '/^tcp/ {++S[$NF]} END {for(a in S) print a, S[a]}'
###2.3 网络流量
sar -n DEV 1 #查看网卡流量，排查本地网卡是否有问题

tsar –traffic #查看网络出入流量
```

### 2.4 丢包重传
```
tsar --tcp #查看retran，按照经验值健康网络应该在0 ~ 0.x
ip -s link #显示所有网络接口统计数据
ip -s -s link ls eth2 #显示特定网络接口统计数据

ip命令详解：https://www.jellythink.com/archives/469
tsar：https://github.com/alibaba/tsar
```

### 2.5 端口占用
```
####查看当前机器上进程监听的tcp端口，还会显示进程：users:(("downloader",pid=16201,fd=9))
sudo ss -pl -t -s 
####查找打开某端口的进程
sudo ss -lp | grep 22
sudo lsof -i :port #列出使用某个端口的进程
###列举出处于 FIN-WAIT-1状态的源端口为 80或者 443，目标网络为 193.233.7/24所有 tcp套接字
ss -o state FIN-WAIT-1 src :80 src :443 dst 192.168.25.100/24

ss命令详解：https://www.cnblogs.com/ftl1012/p/ss.html
```

## 3. 磁盘IO

一次磁盘io的旅程：https://blog.51cto.com/alanwu/1286553

### 3.1 空间
```
####1.磁盘整体使用

df   #空间情况
df -i #inode是否满

####2.寻找最大目录
sudo du -sh --time /*
sudo du -sh --time /home/*
......

####3.2查看磁盘是否为ssd
cat /sys/block/sda/queue/rotational #进行查看，返回值0即为SSD；返回1即为HDD
lsscsi

4.有时候df看到的磁盘空间使用率，和sudo du -sh 看到的不一致。
原因一般是因为存在大量被删除的问题，但是还处于open状态。可以通过如下命令找到这些被删除但是还没某些进程open的文件：

sudo lsof -P -n | grep deleted 
https://unix.stackexchange.com/questions/305049/linux-server-capacity-indicates-100-used-even-after-log-files-have-been-emptied
```

3.2 util

```
tsar --io -s util  -I sda #最近一天磁盘使用率
tsar --io -s util -i 1 -l -I sdb #实时磁盘使用率

磁盘util很高时，如何找到占用IO资源最多的进程
iotop -o -P

pidstat -d

iodump

blktrace
```

3.2.1 iostat

```
iostat -m -x 1 #以MB为单位每秒刷新一次

iostat详解：https://chuansongme.com/n/1151503748524
```

3.2.2 blktrace
```
sudo blktrace -d /dev/sda6 -o - | blkparse -i - #实现块请求追踪

### 追踪并进行分析
sudo blktrace -d /dev/sda6 #会在当前目录存储trace数据,为避免占用磁盘和IO需要提前确定好执行目录
sudo blkparse -i sda6
sudo blkparse -i sda6 -d sda6.blktrace.bin
sudo btt -i sda6.blktrace.bin  #可以查看不同进程的io情况

### 对设备/dev/sda的io监控120秒，每2秒显示一次
blktrace /dev/sda -a issue -a complete -w 120 -o - | blkiomon  -I 2 -h -

 
WR：R表示是read操作，W表示write操作，B是barrier operation，S是synchronous operation

blktrace详解：

http://www.178pt.com/254.html

https://www.sohu.com/a/157462582_314773

http://blog.chinaunix.net/uid-24774106-id-4096470.html
```


3.2.3 debugfs
```
3.2.3.1查找blktrace中的io请求对应的文件
1.首先根据blktrace可以找到io对应的扇区

sudo blktrace -d /dev/sda6 -o - |blkparse -i - |grep A >/tmp/t
#
8,0    9        1 1266874889.709080680  1495  A  WS 392236696 + 8 <- (8,6) 76279448
如上：76279448就是扇区号。

2.根据扇区通过debugfs找到对应文件

查看设备block大小：

sudo tune2fs -l /dev/sda6|grep "Block size" #查看块大小
sudo debugfs -R "stats" /dev/sda6|grep "Block size" #查看块大小
sudo fdisk -l /dev/sda6 #可以查看sector size
扇区转换为block号(扇区*SectorSize/BlockSize)：

$ echo 76279448*512/4096 | bc
9534931
3.block号转换为inode

$ sudo debugfs -R "icheck 9534931" /dev/sda6
debugfs 1.42.9 (28-Dec-2013)
Block Inode number
9534931 8
4.inode转换为文件名

$ sudo debugfs -R "ncheck 8" /dev/sda6
debugfs 1.42.9 (28-Dec-2013)
Inode Pathname
注：inode number是8，无法找到对应的文件名。这是因为8是ext3/4文件系统中的日志文件的inode，它是隐藏文件，所以无法找到。

5.使用lsof查找打开文件的进程

sudo lsof /home/test_bin
使用blktrace统计磁盘块I/O访问频率：

http://blog.chinaunix.net/uid-24774106-id-4096470.html

扇区与文件系统转换关系：

https://www.bbsmax.com/A/Vx5MYABm5N/

3.2.3.2 查找文件对应的block
debugfs -R "stat /path/to/file" /dev/<partition>
hdparm --fibmap /path/to/filename

Linux下的IO监控与分析：https://www.cnblogs.com/quixotic/p/3258730.html
iodump：https://github.com/true/aspersa-mirror/blob/master/iodump
3.2.4 lsof(打开文件的进程|进程打开的文件)
lsof  /filepath/file #查看谁在使用某个文件
lsof +D /filepath/filepath2/ #递归查看某个目录下的文件信息
lsof -c mysql #列出某个binary打开的文件信息
lsof -p 123,456,789 #显示多个进程打开的文件信息
lsof -i #列出所有网络连接
lsof -i :port #列出使用某个端口的进程
lsof -d descrip #列出文件描述符对应的文件信息
lsof -d fd1-fd2 #根据文件描述符范围列出对应文件信息
3.2.5 fdisk
sudo fdisk -l /dev/sda
```

3.3 ext4
```
查看文件系统是否4k对齐:

sudo dumpe2fs /dev/loop1 |grep "Block size"
extent：https://ext4.wiki.kernel.org/index.php/Ext4_Design

extent tree：https://www.cnblogs.com/youngerchina/p/5624478.html

debugfs：https://linux.die.net/man/8/debugfs

debugfs: stat 1.log

debugfs: ex -l 1.log
```

## 4.CPU
```
查看cpu信息

cat /proc/cpuinfo
lscpu
top # P(根据cpu排序) M(根据内存排序) R(反向排序) H(显示线程)
top -p PID #显示某个进程
top -H -p pid #显示某个进程所有活跃线程开销情况

uptime

pstack PID

#内核stack
cat /proc/237332/task/*/stack | grep -v poll| grep -v futex  | grep -v fastpath  | grep -v sleep | grep -v ffff
load高，查看处于D和R状态的进程

ps -e -L h o state,pid,wchan:32,cmd | awk '{if($1=="R"||$1=="D"){print $0}}'
top -p $cspid -H -b -n2 | grep " D " #看看有没有线程D住
查看所有进程的cpu使用

pidstat -u -p ALL #查看所有进程cpu使用
```

## 5.内存
```
5.1 内存占用
free -g
cat /proc/19312/smaps #查看虚拟内存地址空间
pmap -d $PID #查看内存空间
cgroup配置

sudo lssubsys -am
5.2 内存泄漏
gperftools

5.3 内存越界
AddressSanitizer&ThreadSanitizer原理与应用
```

## 6. 进程
```
6.1 进程状态异常
1.pstack

2.strace(系统调用/进程异常退出/共享内存/性能)

sudo strace -tt -T -p PID #查看进程系统调用及耗费时间
#查看进程运行中访问的文件
strace -tt -e trace=file -f ./test_exit #trace=process|file|network|signal|desc|ipc

strace详解：https://www.linuxidc.com/Linux/2018-01/150654.htm
6.2 进程资源占用
6.2.1 pidstat
pidstat -u -p ALL #查看所有进程cpu使用
pidstat -r #查看所有进程内存使用
pidstat -d #查看所有进程IO使用
pidstat -w #查看所有进程上下文切换情况
6.2.2 ps
ps -C command_name #某个command对应的所有进程
ps --ppid 766 #显示进程776的所有子进程
ps u -p 776 -L #显示进程776的所有线程
ps -e --forest #进程树形结构
ps -f --forest -C sshd #打印某个进程的树形结构
ps -eo pid,ppid,fgroup,ni,lstart,etime #打印父进程、进程启动时间等

ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem|head #根据内存占用排序
ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%cpu|head #根据cpu排序
ps -eo euser,ruser,suser,fuser,f,comm,label #用户信息
watch -n 1 'ps -eo pid,ppid,cmd,%mem,%cpu --sort=-%mem | head' #查看ps实时执行结果
6.2.3 top
top # P(根据cpu排序) M(根据内存排序) R(反向排序) H(显示线程)
6.3 父子进程管理
父进程退出确保子进程也退出
python：http://evans.io/legacy/posts/killing-child-processes-on-parent-exit-prctl/

c：https://www.cnblogs.com/beixiaobei/p/9064815.html
```

## 7.性能profile

- perf ：http://www.brendangregg.com/perf.html
- gperftools：https://github.com/gperftools/gperftools
- https://perf.wiki.kernel.org/index.php/Main_Page
- http://www.brendangregg.com/perf.html 系统级性能分析工具perf的介绍与使用
- https://github.com/torvalds/linux/tree/master/tools/perf/

采集事项：
- statistics/count: increment an integer counter on events
- sample: collect details (eg, instruction pointer or stack) from a subset of events (once every …)
- trace: collect details from every event
![IMAGE](quiver-image-url/5D744B6F2CD77370064CA51982EBD177.jpg =1500x1050)

对事件进行：计数(stat)；实时分析(top)；采样(record)；文本分析(script)；内置分析(report)；汇编级分析(annotate)


```
##1.性能profile
perf record进行采样，结果存入当前目录下的perf.data文件，二进制格式

perf script得到文本形式

perf report对perf.data进行分析，产生分析报告

perf diff可以对perf.data.old和perf.data的两个文件数据进行比较，找到每个函数的差异点

perf record -a --call-graph dwarf -p 29052
perf report --call-graph
perf script | ./FlameGraph/stackcollapse-perf.pl | ./FlameGraph/flamegraph.pl > perf.svg
火焰图生成源码：

https://github.com/brendangregg/FlameGraph

火焰图：

https://cacm.acm.org/magazines/2016/6/202665-the-flame-graph/fulltext

https://nicedoc.io/brendangregg/FlameGraph

1.1 record
记录事件采样数据到文件中。包含如下信息：

comm, tid, pid, time, cpu, event, trace, ip, sym, dso, addr, symoff, srcline, period

1.2 report
可以根据不同的维度进行聚合：–sort可以指定聚合的维度

可以根据不同的条件进行过滤：-c –pid= –tid=

report输出解读：

https://zh-blog.logan.tw/2019/10/06/intro-to-perf-events-and-call-graph/

https://www.man7.org/linux/man-pages/man1/perf-report.1.html

       The overhead can be shown in two columns as Children and Self when
       perf collects callchains. The self overhead is simply calculated by
       adding all period values of the entry - usually a function (symbol).
       This is the value that perf shows traditionally and sum of all the
       self overhead values should be 100%.

       The children overhead is calculated by adding all period values of
       the child functions so that it can show the total overhead of the
       higher level functions even if they don’t directly execute much.
       Children here means functions that are called from another (parent)
       function.
是否包含子函数：默认是–children，结果会按照包含了子函数开销后的开销进行排序。

如果忽略子函数开销，只关注自己本身的开销，可以通过指定–no-children

sudo perf report --no-children
caller-based-graph vs callee-base-graph：

默认是callee-based，通过指定-G指定为caller-based。callee-based是以被调用者视角看，可以看到调用它的函数分别是哪些，每个占用的%。caller-based是调用者视图，可以看到它调用了哪些函数。

由于bug的原因，perf -G可能无法正确执行：Inverted call-graph broken?

但是可以通过flumegraph生成caller-based的图：

./FlameGraph/flamegraph.pl --inverted --reverse
1.3 script
除了可以输出文本格式，自己编写程序处理外。目前perf也提供了一些默认的script实现。

sudo perf script -l #查看当前支持的内置脚本
源代码目录：https://github.com/torvalds/linux/blob/master/tools/perf/scripts/

比如下面是采用内置脚本生成火焰图的方法(通过-l检查当前perf版本是否支持)：

perf record -a -g -F 99 sleep 60
perf script report flamegraph
2.stat
统计各种事件的个数。不会记录具体事件，只是会生成一些counter，产生的开销要比record低。

sudo perf stat -d perf_test
sudo perf list #可以查看支持的event列表 block/ext4/syscalls/net/sched/kmem/task
sudo perf stat -e 'syscalls:sys_enter_*'  command #查看执行的系统调用
sudo perf stat -e 'sched:*' -p PID #查看某个进程的调度事件
3.top
-e：指定性能事件
-a：显示在所有CPU上的性能统计信息
-C：显示在指定CPU上的性能统计信息
-p：指定进程PID
-t：指定线程TID
-K：隐藏内核统计信息
-U：隐藏用户空间的统计信息
4.pstack
对某个进程的stack进行采样

# Sample CPU stack traces for the PID, using dwarf (dbg info) to unwind stacks, 
# at 99 Hertz, for 10 seconds:
perf record -F 99 -p PID --call-graph dwarf sleep 10
perf script
5. off-cpu
http://www.brendangregg.com/blog/2015-02-26/linux-perf-off-cpu-flame-graph.html

sudo perf record -e sched:sched_stat_sleep -e sched:sched_switch \
    -e sched:sched_process_exit -a -g -o perf.data.raw sleep 1
sudo perf inject -v -s -i perf.data.raw -o perf.data
sudo perf script -f comm,pid,tid,cpu,time,period,event,ip,sym,dso,trace | awk '
    NF > 4 { exec = $1; period_ms = int($5 / 1000000) }
    NF > 1 && NF <= 4 && period_ms > 0 { print $2 }
    NF < 2 && period_ms > 0 { printf "%s\n%d\n\n", exec, period_ms }' | \
    ./stackcollapse.pl | \
    ./flamegraph.pl --countname=ms --title="Off-CPU Time Flame Graph" --colors=io > offcpu.svg
6.probe
探针：This command defines dynamic tracepoint events, by symbol and registers without debuginfo, or by C expressions (C line numbers, C function names, and C local variables) with debuginfo.

原理：Linux tracing – kprobe, uprobe and tracepoint

指定ELF的addr，配置/sys/kernel/debug/tracing/events/uprobes，然后程序加载时会修改该地址确保执行probe记录代码。

使用：

Uprobe-tracer: Uprobe-based Event Tracing

ftrace uprobe使用填坑历程

6.1 内核探针
sudo perf probe --add tcp_sendmsg #--add是可选参数，默认值
sudo perf probe -l #查看当前增加的tracepoints
sudo perf probe -d tcp_sendmsg #删除tracepoint

sudo perf probe -V tcp_sendmsg --externs #查看tcp_sendmsg的可用参数
sudo perf probe -L tcp_sendmsg #查看可供probe代码行

sudo perf probe 'tcp_sendmsg %ax %dx %cx' #增加一个tracepoint 并记录寄存器值
sudo perf probe 'tcp_sendmsg size sk->__sk_common.skc_state' #记录当时可用参数值
sudo perf probe 'tcp_sendmsg%return $retval' #返回时的tracepoint，记录返回值

sudo perf record -e probe:tcp_sendmsg --filter 'size > 0 && skc_state != 1' -a
6.2 用户态探针
6.2.1 c语言
# Add a tracepoint for the user-level malloc() function from libc:
perf probe -x /lib64/libc.so.6 malloc

# Add a tracepoint for this user-level static probe (USDT, aka SDT event):
perf probe -x /usr/lib64/libpthread-2.24.so %sdt_libpthread:mutex_entry
[admin@i32f09086.sqa.eu95 /home/admin]
$sudo perf probe -x binary_path -V tc_new
Available variables at tc_new
        @<tc_new+0>
                size_t  size
[admin@i32f09086.sqa.eu95 /home/admin]
$sudo perf probe -x binary_path  --add tc_delete -v
Open Debuginfo file:binary_path
Try to find probe point from debuginfo.
Probe point found: tc_delete+0
Found 1 probe_trace_events.
Opening /sys/kernel/debug/tracing/uprobe_events write=1
Added new event:
Writing event: p:probe_pangu/tc_delete binary_path:0x240f910
Failed to write event: Invalid argument
  Error: Failed to add events. Reason: Invalid argument (Code: -22)
对应源代码：

https://github.com/torvalds/linux/blob/master/tools/perf/util/probe-file.c

将binary拷贝到当前目录下，问题解决。

$sudo perf probe -x binary_path   --add "tc_new size"
Added new event:
  probe_pangu:tc_new   (on tc_new in binary_path with size)

You can now use it in all perf tools, such as:

  perf record -e probe_pangu:tc_new -aR sleep 1

$sudo perf probe -l
  probe_pangu:tc_new   (on tc_new@src/tcmalloc.cc in binarypath with size)

$sudo perf record -e probe_pangu:tc_new -aR sleep 1
6.2.2 c++支持
http://notes.secretsauce.net/notes/2019/12/16_c-probes-with-perf.html

https://stackoverflow.com/questions/20172446/cant-add-perf-probe-for-c-methods

方法使用没有经过demangle的函数名称

sudo perf probe -x \
binary_path --funcs \
--no-demangle --filter '*' >rg_funcs  #列出所有函数
以没有经过demangle的函数名称设置probe点

6.3 语法说明
sudo perf probe –help

PROBE SYNTAX
       Probe points are defined by following syntax.

           1) Define event based on function name
            [EVENT=]FUNC[@SRC][:RLN|+OFFS|%return|;PTN] [ARG ...]

           2) Define event based on source file with line number
            [EVENT=]SRC:ALN [ARG ...]

           3) Define event based on source file with lazy pattern
            [EVENT=]SRC;PTN [ARG ...]

       EVENT specifies the name of new event, if omitted, it will be set the name of the probed function. Currently, event group name is set as probe. FUNC specifies
       a probed function name, and it may have one of the following options; +OFFS is the offset from function entry address in bytes, :RLN is the relative-line
       number from function entry line, and %return means that it probes function return. And ;PTN means lazy matching pattern (see LAZY MATCHING). Note that ;PTN
       must be the end of the probe point definition. In addition, @SRC specifies a source file which has that function. It is also possible to specify a probe point
       by the source line number or lazy matching by using SRC:ALN or SRC;PTN syntax, where SRC is the source file path, :ALN is the line number and ;PTN is the lazy
       matching pattern. ARG specifies the arguments of this probe point, (see PROBE ARGUMENT).
       
PROBE ARGUMENT
       Each probe argument follows below syntax.

           [NAME=]LOCALVAR|$retval|%REG|@SYMBOL[:TYPE]

       NAME specifies the name of this argument (optional). You can use the name of local variable, local data structure member (e.g. var→field, var.field2), local
       array with fixed index (e.g. array[1], var→array[0], var→pointer[2]), or kprobe-tracer argument format (e.g. $retval, %ax, etc). Note that the name of this
       argument will be set as the last member name if you specify a local data structure member (e.g. field2 for var→field1.field2.) $vars special argument is also
       available for NAME, it is expanded to the local variables which can access at given probe point. TYPE casts the type of this argument (optional). If omitted,
       perf probe automatically set the type based on debuginfo. You can specify string type only for the local variable or structure member which is an array of or a
       pointer to char or unsigned char type.

       On x86 systems %REG is always the short form of the register: for example %AX. %RAX or %EAX is not valid.
       
FILTER PATTERN
           The filter pattern is a glob matching pattern(s) to filter variables.
           In addition, you can use "!" for specifying filter-out rule. You also can give several rules combined with "&" or "|", and fold those rules as one rule by using "(" ")".

       e.g. With --filter "foo* | bar*", perf probe -V shows variables which start with "foo" or "bar". With --filter "!foo* & *bar", perf probe -V shows variables
       which don’t start with "foo" and end with "bar", like "fizzbar". But "foobar" is filtered out.

strace + tcpdump + blktrace + cpu profile + dynamic tracing
```

## 8.系统日志
```
8.1 dmesg
dmesg -T #显示友好时间
sudo vim /var/log/messages

/var/clone/cloneinfo
dmesg相对时间手动转换方法(xxx代表dmesg中的相对时间戳)：

MY_TIME=xxx 
date -d "1970-01-01 UTC `echo "$(date +%s)-$(cat /proc/uptime|cut -f 1 -d' ')+$MY_TIME"|bc ` seconds" +'%Y-%m-%d %H:%M:%S'
dmesg | grep -i memory #内存相关
dmesg | grep -i dma #磁盘相关
dmesg | grep -i usb #usb
dmesg | grep -i tty #串口相关
dmesg --facility=daemon --level=err,warn #指定要打印的日志类型和日志级别,详情查看dmesg -h
dmesg -L #带颜色显示
dmesg |grep -E "net|eth|bond|link" #网络相关
dmesg |grep -i "cpu" #网络相关
8.2 其他系统日志
/var/log/kern

var/log目录日志详解：https://www.plesk.com/blog/featured/linux-logs-explained/
```

## 9.辅助工具
```
9.1 awk
1.统计log文件里面的各个操作的个数，并按照多少排序

awk ‘{++opMap[$1]} END {for(key in opMap) print key,”\t”,opMap[key]}’|sort -n -k 2

2.计算key/value最大value值

awk ‘{if($2>opMap[$1]){opMap[$1]=$2}} END {for(key in opMap) print key,”\t”,opMap[key]}’|sort -n -k 2

3.条件表达式

awk -F “::” ‘$5 >= 3 && $6 >=3 {print $0}’

awk的条件表达式：(https://likegeeks.com/awk-command/)

9.2 代码查看工具
codeviz egypt ncc

9.3 gdb
9.3.1 基本使用
http://www.brendangregg.com/blog/2016-08-09/gdb-example-ncurses.html

watch var #变量值变化时会停住

set follow-fork-mode child #在fork子进程时，gdb跟踪进子进程

x/nfu #help x查看具体用法
list *addr #查看addr处指令对应的代码片段
info symbol 0x400a46 #查看某地址对应的符号表信息
info line *0x400a46 #查看某地址对应的代码行，类似addr2line

9.3.2 非交互式获取所有线程bt
gdb -q --batch --ex "set height 0" -ex "thread apply all bt full" [可执行文件] [core文件]
除了通过-ex直接指定要运行的命令，还可以通过 -x gdb_cmd_file指定命令文件。

此外还可以在交互式模式下，设置logging，将输出结果存到文件中

set logging file output.filename
set logging on
xxx #gdb命令
set logging off
9.3.3 查看stl容器对象
http://www.yolinux.com/TUTORIALS/src/dbinit_stl_views-1.03.txt

下载上述文件，打开gdb在里面执行：source dbinit_stl_views-1.03.txt

之后即可使用pmap pset等命令查看map set的内容。

9.3.4 汇编
汇编基础：

深入浅出GNU X86-64 汇编：https://blog.csdn.net/pro_technician/article/details/78173777

C/C++中手动获取调用堆栈：https://blog.csdn.net/qq_44906504/article/details/89246475

9.4 coredump
https://averageradical.github.io/Linux_Core_Dumps.pdf

9.4.1 core文件产生
ulimit -c -f #查看core文件大小限制
sysctl kernel.core_pattern #查看core文件保存路径
gcore $PID #产生core文件
readelf -a core.14391 #查看core文件信息

9.4.2 core文件分析
(gdb) thread apply all bt #查看所有线程堆栈
(gdb) dump binary memory dump.bin 0x00007f3498000000 0x00007f34a0000000 #dump内存数据到文件
(gdb) maint print msymbols var.syms #print符号表内容到文件var.syms
https://sourceware.org/gdb/onlinedocs/gdb/Searching-Memory.html

(gdb) find [/sn] start_addr, +len, val1 [, val2, …] 
(gdb) find [/sn] start_addr, end_addr, val1 [, val2, …]
core_analyzer：http://core-analyzer.sourceforge.net/index.html

9.5 编译链接
gcc -E search.c #宏展开
ldd 
c++filt 
addr2line
nm
编译链接加载：https://blog.csdn.net/farmwang/article/details/72934821

9.6 shell快捷键
9.7 shell常用命令
````

- https://github.com/torvalds/linux/blob/master/tools/perf/design.txt
- Debug with GDB: https://developer.apple.com/library/archive/documentation/DeveloperTools/gdb/gdb/gdb_toc.html
- https://developer.apple.com/library/archive/documentation/DeveloperTools/gdb/gdb/gdb_9.html
- visualgdb: https://visualgdb.com/gdbreference/commands/x
- https://man7.org/linux/man-pages/man5/proc.5.html
