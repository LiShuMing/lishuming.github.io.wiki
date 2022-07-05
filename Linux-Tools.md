
- https://github.com/torvalds/linux/blob/master/tools/perf/design.txt
- Debug with GDB: https://developer.apple.com/library/archive/documentation/DeveloperTools/gdb/gdb/gdb_toc.html
- https://developer.apple.com/library/archive/documentation/DeveloperTools/gdb/gdb/gdb_9.html
- visualgdb: https://visualgdb.com/gdbreference/commands/x


### 常用工具
关闭所有的jobs:
kill -9 $(jobs -p)

CC=/usr/bin/gcc CXX=/usr/bin/g++ cmake ..


### 评测工具
sysbench
speccpu
fio
iometer
netperf
TPC-X
lmbench


### 常用Linux命令收集
```
# 查看完整的命令行
cat  /proc/17697/cmdline
```
### 火焰图
```
git clone https://github.com/brendangregg/FlameGraph.git

sudo perf record -F 99  -g -p 188095 -- sleep 30 
perf record --call-graph lbr -F 100 -t ${线程 ID} # -F 100 意味着1s进行100次采样, 100这个值实测对线上几乎没有影响.
perf script > out.perf
stackcollapse-perf.pl out.perf > out.folded && flamegraph.pl out.folded > kernel.svg
```


### TSAR
- 参考： https://topic.atatech.org/articles/183117?spm=ata.21736010.0.0.6a1352b74bmXaD

```
man proc

dd if=/boot/vmlinuz skip=$(grep -a -b -o -m 1 -e $'\x1f\x8b\x08\x00' /boot/vmlinuz | cut -d: -f 1) bs=1 | zcat > vmlinuzu

# -M att表示按AT&T汇编语法进行反汇编。
objdump -D -M att vmlinuzu > vmlinuzu_D.dis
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

### TSAR
- https://man7.org/linux/man-pages/man5/proc.5.html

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
