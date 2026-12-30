# 17 Linux 性能排查：WSL 可用的工具箱

> 所属阶段：第二阶段 · 快速补漏 ｜ 优先级：A ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

## 场景问题

服务偶发超时，你第一次认真看 `top`：一个进程 CPU 接近 100%，但 `uptime` 的 load average 高得吓人；有同事说“Load 高就是 CPU 不够”，可 `vmstat` 里 CPU 空闲不少，倒有不少任务处于 D 状态。另一个进程的 RSS 从 40MB 涨到 300MB，你怀疑泄漏，可有人说明明是 Page Cache 在“占内存”。

你开始查命令：`top`、`vmstat`、`pidstat`、`free`，每个都有一屏数字，却不知道该先信谁。**性能排查的难点通常不是命令不会敲，而是没先定义“哪种资源、发生饱和还是等待”。** 本篇用 USE 方法把工具串起来，所有小程序都限时、限量，跑完会自己退出；同时明确 WSL 的限制——它给你一个真实的 Linux 内核视图，但那是虚拟机的视图，不是整机硬件。

## 核心概念

### USE：先看资源，再看进程

USE（Utilization、Saturation、Errors）分别问利用率、饱和和错误；先扫资源再深挖进程。**CPU 使用率不高不等于没有竞争，也不等于任务没被调度器卡住。**

| 资源 | 利用率 Utilization | 饱和 Saturation | 错误 Errors |
|---|---|---|---|
| CPU | `top` 的 us/sy、运行队列 | load、`vmstat` 的 r、调度等待 | 少见；看限流、调度延迟 |
| 内存 | `free` 的 available、进程 RSS | 回收、换页、分配变慢 | 分配失败、OOM |
| 存储 I/O | 设备忙闲、吞吐 | 队列、`await`、进程 I/O 延迟 | I/O 错误、应用读写失败 |

load average 不是 CPU 利用率；CPU 100% 还要看是单核被一个线程打满，还是所有核都满载。

### 八个工具，各看一层

| 工具 | 看什么 | 关键提醒 |
|---|---|---|
| `top` | 进程/线程及 `us` 用户态、`sy` 内核态、`wa` I/O 等待、`st` 被虚拟化层拿走、`id` 空闲 | 看连续采样；`-H` 看线程，`%CPU` 通常按单核归一 |
| `vmstat 1 5` | `r` 可运行、`b` 不可中断、`free/cache`、`si/so` 换页、`bi/bo` 块 I/O、`cs` 切换、`in` 中断及 CPU 各项 | 首行常是开机以来平均，后几条才是实时；看趋势及 `r/b`、`wa` 组合 |
| `pidstat` | 区间内的 CPU（`-u`）、内存缺页（`-r`）、磁盘（`-d`）、上下文切换（`-w`） | sysstat 包；`-t` 到线程，`-p PID` 锁定进程，比 `ps` 的生命周期平均可靠 |
| `ps` | `R/S/D/Z/T` 快照、`wchan` 等待点、RSS；默认 `%CPU` 是生命周期平均 | `D` 状态不响应普通信号；短时突发会被平均掉 |
| `free` | `available` 才近似“还能给新应用用的量”，`buff/cache` 包含可回收缓存 | `used` 高但 `available` 充足不必紧张；这是 guest 内存视图 |
| `df` / `du` | `df` 看容量和 inode（`-i`），`du` 看目录占用；差异常来自已删除仍打开的文件、稀疏文件、硬链接或挂载边界 | 两者不能直接相减判断泄漏 |
| `strace` | 系统调用名、参数、返回、耗时；`-c` 汇总、`-T`、`-f` 跟子进程、`-p` 附加 | 改变时序并拖慢程序；附加可能被 ptrace 权限拒绝，先跟踪自己启动的程序 |
| `lsof` | 进程打开的普通文件、目录、映射、管道和 socket；`-p PID` | 查 `(deleted)` 文件、fd 泄漏、谁持有文件；全扫目录可能很慢且受权限限制 |

### CPU 高、Load 高、内存涨、I/O 等待：判断顺序

**CPU 高**：先看 `nproc` 和 `top` 的 `us/sy/wa/st/id`。`us` 高抓用户态热点；`sy` 高看系统调用风暴、锁竞争或内核路径；`wa` 高是在等 I/O，不是 CPU 在算；`st` 高是虚拟化线索，但 WSL 的呈现不能直接套物理机。用 `pidstat -u 1` 找进程、`-ut` 找线程；短命进程要靠区间采样。

**Load 高而 CPU 低**：load 还计入不可中断睡眠任务，不是百分比。看 `vmstat 1` 的 `r/b`：`r` 高是可运行任务在等 CPU；`b` 高且有 D 状态，多半卡在不可中断等待。用 `ps -eo pid,stat,wchan:24,comm` 找 D 任务，再以 `pidstat -d`、`lsof -p`、`strace -p` 定位等待点。僵尸 `Z` 不运行、通常也不贡献 load。

**内存一直涨**：先分“进程占的”和“内核做缓存的”。看 `free -m` 的 `available`、`pidstat -r -p PID 1` 的 RSS 趋势、`/proc/PID/status` 的 `VmRSS/VmSize` 或 `/proc/PID/smaps_rollup`。负载结束 RSS 回落可能是缓存或 allocator 保留；重复负载逐轮上台阶、释放后仍不回落，才更像泄漏。**Page Cache 增长不是泄漏**，它通常可回收。不要用 OOM 压测；怀疑泄漏时用温和重复负载加采样，或在独立测试里用 ASan/Valgrind。

**I/O 等待高**：看 `vmstat` 的 `wa/b/bi/bo`、`pidstat -d 1` 的读写和延迟、`strace -T` 里慢的 `read/write/fsync`。`%wa` 在很快的设备上可能很低，但仍有等待；`wa` 高也可能夹着别的问题。WSL 里别把 `/mnt/c` 的构建速度当 guest 块设备性能。

### 上下文切换：voluntary 与 nonvoluntary

`/proc/<pid>/status` 里有两个累计计数：

- **voluntary_ctxt_switches**：主动阻塞让出，如等待 `read`、`futex`、`nanosleep`；在睡眠，不一定有问题。
- **nonvoluntary_ctxt_switches**：没干完就被调度走，如时间片用完、被更高优先级抢占；升高更值得怀疑 CPU 竞争。

`grep ctxt_switches /proc/$P/status` 是累计值；**间隔采样做差才是区间速率**。`pidstat -w -p $P 1` 给区间速率，`-wt` 到线程。`/proc/PID/status` 不是线程组自动汇总，多线程读 `/proc/PID/task/TID/status`。切换多本身不是 bug：正常阻塞式服务可能大量自愿切换，CPU 死循环反而可能很少。

### WSL 能看什么，不能看什么

WSL2 的内核和用户态在轻量 VM 里，进程、fd、调度器都是真的；但 **`top/vmstat/free` 是 guest 统计，不是 Windows 整机统计**。`free` 的 total 可能是配置上限，load 也不等于宿主机 load；`st` 只是线索。

**`perf` 的硬件性能计数器在 WSL 中常不可用或不可靠**：cycle、instructions、cache miss、IPC 依赖 PMU 透传，支持和权限因环境而异。不要由“perf 测不到”推出“没有缓存问题”，也别把不稳定的数当面试结论；一些软件事件、`/proc` 和系统调用追踪可能可用。**WSL 更不能用来证明实时延迟指标。**

`/mnt/c` 访问经过 guest 文件系统和 Windows 互操作层，小文件、元数据、频繁同步可能比 ext4 慢很多，Windows 缓存和虚拟磁盘又叠在上面。源码、编译目录、性能样本放 `~/`；`df` 在 `/mnt/c` 显示 Windows 卷，VHDX 大小也不等于 guest 里 `du` 的用量。

## 动手实验（WSL）

**目标**：用短时受控负载，从资源现象定位到进程和行为。**环境**：WSL2 Ubuntu；`sudo apt update && sudo apt install -y build-essential sysstat strace lsof procps`。以下均为**预期示例，数值因核数、内存、WSL 版本和宿主机负载而异**。先记基线：

```bash
mkdir -p ~/oslab/perf && cd ~/oslab/perf
nproc; uptime; free -m
vmstat 1 3
ps -eo pid,stat,pcpu,rss,comm --sort=-rss | head
```

`vmstat 1 3` 首行多为开机以来平均，后两条才是实时；`ps` 的 `%CPU` 是累计平均，不能给短时诊断定案。

### 实验一：一个线程把单核打满

`cpu_burn.c` 按单调时钟自行限时退出，`timeout` 只是保险：

```c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

static long ns_since(const struct timespec *a, const struct timespec *b) {
    return (long)(b->tv_sec - a->tv_sec) * 1000000000L + (b->tv_nsec - a->tv_nsec);
}

int main(int argc, char **argv) {
    if (argc != 2) return 2;
    int seconds = atoi(argv[1]);
    if (seconds < 1 || seconds > 15) return 2;
    struct timespec a, b;
    clock_gettime(CLOCK_MONOTONIC, &a);
    volatile unsigned long long x = 1;
    do {
        for (unsigned long i = 0; i < 1000000UL; i++)
            x = x * 1664525ULL + 1013904223ULL;
        clock_gettime(CLOCK_MONOTONIC, &b);
    } while (ns_since(&a, &b) < (long)seconds * 1000000000L);
    printf("cpu_burn done x=%llu\n", x);
    return 0;
}
```

```bash
gcc -std=gnu11 -O2 -Wall -Wextra cpu_burn.c -o cpu_burn
./cpu_burn 15 > burn.log 2>&1 & P=$!
sleep 0.3
top -b -n 2 -d 1 -p "$P" > top-burn.txt
grep -E 'Cpu\(s\)|cpu_burn' top-burn.txt | tail -n 4
pidstat -u -p "$P" 1 3
grep ctxt_switches /proc/"$P"/status
sleep 2
grep ctxt_switches /proc/"$P"/status
wait "$P"; cat burn.log
```

预期 `cpu_burn` 的 `%CPU` 约 100，`us` 为主、RSS 小而稳定；`top` 的总 CPU 不高，因为只烧一个核。**单进程约一核、用户态为主，即可锁定为用户态计算。** `pidstat -ut` 可确认线程；两个 `/proc` 计数是累计值，空闲 VM 里 nonvoluntary 可能不涨，有竞争时才会增加。

### 实验二：内存持续增长，但进程自己会退出

`mem_grow.c` 最多申请 128MB，触摸每页让 RSS 真正增长，最后释放并退出：

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>

int main(int argc, char **argv) {
    if (argc != 4) return 2;
    unsigned long mb = strtoul(argv[1], NULL, 10);
    unsigned long step_ms = strtoul(argv[2], NULL, 10);
    unsigned int hold = (unsigned int)strtoul(argv[3], NULL, 10);
    if (mb < 1 || mb > 128 || hold > 30) return 2;
    setvbuf(stdout, NULL, _IONBF, 0);
    char **p = calloc(mb, sizeof *p);
    if (!p) { perror("calloc"); return 1; }
    size_t got = 0;
    for (size_t i = 0; i < mb; i++) {
        p[i] = malloc(1UL << 20);
        if (!p[i]) { perror("malloc"); break; }
        memset(p[i], 0x5a, 1UL << 20);   /* 触碰页面，RSS 才增长 */
        got++;
        printf("allocated %zu MiB\n", got);
        usleep(step_ms * 1000);
    }
    printf("holding %zu MiB for %u s\n", got, hold);
    sleep(hold);
    for (size_t i = 0; i < got; i++) free(p[i]);
    free(p);
    printf("freed\n");
    return 0;
}
```

```bash
gcc -std=gnu11 -O2 -Wall -Wextra mem_grow.c -o mem_grow
free -m | head -n 2
./mem_grow 64 100 8 > mem.log 2>&1 & P=$!
sleep 1
pidstat -r -p "$P" 1 4
ps -o pid,stat,pcpu,rss,vsz,comm -p "$P"
grep -E 'Vm(Size|RSS)|RssAnon' /proc/"$P"/status
free -m | head -n 2
wait "$P"; tail -n 3 mem.log; free -m | head -n 2
```

预期 RSS 约 6 秒内升到几十 MB，增长期 `minflt/s` 高（首次触碰匿名页），`VSZ` 也可能提前变大。**RSS 与已分配量大体同步，说明增长来自它自己的匿名内存，不是 Page Cache。** 这不是泄漏证明：程序退出即释放；真实泄漏要看重复负载后 RSS 是否逐轮抬高。`available` 不一定正好少 64MiB；`minflt` 是次要缺页，不代表磁盘 I/O 慢。

### 实验三：频繁 write，是 CPU 忙还是 I/O 忙

`syscall_storm.c` 对 `/dev/null` 做大量小 `write`，不产生真实磁盘写，最多运行 15 秒：

```c
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <time.h>
#include <unistd.h>

static long ns_since(const struct timespec *a, const struct timespec *b) {
    return (long)(b->tv_sec - a->tv_sec) * 1000000000L + (b->tv_nsec - a->tv_nsec);
}

int main(int argc, char **argv) {
    if (argc != 2) return 2;
    int seconds = atoi(argv[1]);
    if (seconds < 1 || seconds > 15) return 2;
    int fd = open("/dev/null", O_WRONLY);
    if (fd < 0) { perror("open /dev/null"); return 1; }
    char b[64]; memset(b, 'x', sizeof b);
    struct timespec a, c;
    clock_gettime(CLOCK_MONOTONIC, &a);
    unsigned long long calls = 0;
    do {
        for (int i = 0; i < 10000; i++) {
            if (write(fd, b, sizeof b) != (ssize_t)sizeof b) { perror("write"); return 1; }
            calls++;
        }
        clock_gettime(CLOCK_MONOTONIC, &c);
    } while (ns_since(&a, &c) < (long)seconds * 1000000000L);
    printf("writes=%llu\n", calls);
    close(fd);
    return 0;
}
```

```bash
gcc -std=gnu11 -O2 -Wall -Wextra syscall_storm.c -o syscall_storm
./syscall_storm 10 > storm.log 2>&1 & P=$!
sleep 0.5
pidstat -u -p "$P" 1 3
pidstat -w -p "$P" 1 2
grep ctxt_switches /proc/"$P"/status
wait "$P"; cat storm.log
timeout 15 strace -c -e trace=write -o strace-write.txt ./syscall_storm 2
cat strace-write.txt
```

预期 `%sys` 远高于 `%usr`、RSS 小且稳定，`strace` 汇总的 `write` 达百万级。**这定位的是系统调用/内核路径开销，不是“磁盘慢”**：`/dev/null` 丢弃数据，没有真实存储负载；`strace` 放大耗时和切换，只看调用类型与计数，不拿绝对时间当基准。写 `/dev/null` 通常无需等待，自愿切换可能不高，nonvoluntary 取决于竞争。

**失败与收尾**：`pidstat: command not found` 是没装 `sysstat`；看不到进程先确认 PID 还活着、时长是否正确。正常用 `wait` 收尾，Ctrl-C 后用 `jobs`/`kill` 清理自己启动的作业，别把 `kill -9` 当常规手段。不要并行重负载；所有程序自行限时限量，**不做 OOM 压测，也不测实时延迟**。

## 开发启示

### 启示一：CPU 100% 先拆 us/sy，再落到线程和系统调用

**现象**：进程长期接近 100%，机器却还有空闲核。

**底层原因**：`%CPU` 通常按单核归一，一个线程打满一核只是单核容量；`us/sy` 分别是用户态和内核执行，`wa/st` 是等待或被虚拟化层拿走的时间，长时平均还会掩盖突发。

**可操作动作与面试答法**：先 `nproc`、`top` 看 `us/sy/wa/st`，再用 `pidstat -u 1` 找进程、`-ut` 找线程；`sy` 高就 `strace -c` 看调用分布，`us` 高就查循环、算法或热点函数。面试可答：**“先判断是用户态算、内核态执行还是 I/O 等待，再定位线程；单核 100% 不等于整机满载，Load 也不等于 CPU 利用率。”**

### 启示二：Load 高但 CPU 低，先找 D 状态和等待点

**现象**：load average 持续上涨，`top` 的 `us/sy` 却不高，应用延迟变大。

**底层原因**：Linux 的 load 也计入不可中断睡眠任务；它们可能卡在存储、文件系统、驱动或虚拟化 I/O 的等待中，既不算 CPU，也不会及时响应普通信号。WSL 的 guest 视图还受宿主机和虚拟磁盘影响。

**可操作动作与面试答法**：用 `vmstat 1` 看 `r` 与 `b` 分叉，`ps -eo pid,stat,wchan:24,comm` 找 `D` 及等待函数，再用 `pidstat -d`、`lsof -p` 或 `strace -p` 确认在等哪个调用；看是否大量文件在 `/mnt/c`。面试可答：**“Load 包含可运行和不可中断等待的任务；CPU 低而 Load 高，先查 D 状态任务和 I/O 等待，不能只说 CPU 不够或盲目加核。”**

### 启示三：内存涨不一定是泄漏，WSL 的数字也不等于整机

**现象**：`free` 的 `used` 越来越多但服务正常；RSS 增长后回落；或把 WSL `perf` 的失败当成没有缓存瓶颈。

**底层原因**：Linux 会用空闲内存做 Page Cache，紧张时可回收；进程 RSS 受页缓存、匿名页、分配器缓存和首次触碰影响。WSL 是 VM，guest 统计受虚拟化层和 Windows 宿主影响，硬件 PMU 往往没有稳定透传。

**可操作动作与面试答法**：观察 `available` 和带区间的 `pidstat -r`，用 `smaps_rollup` 看进程段，再以“负载结束后是否回落、重复负载是否逐轮上涨”区分缓存和泄漏；性能样本放 `~/`，别在 `/mnt/c` 比较块设备性能。面试可答：**“先分清进程匿名页和可回收缓存；WSL 指标只是 guest 视角，perf 硬件计数器不可靠，我会用 /proc、pidstat、strace 的交叉证据。”**

## 小结与下一篇预告

开头的问题按顺序回答：CPU 100% 先看核数和 `us/sy/wa/st`，再定位进程或线程；Load 高而 CPU 低，优先找 D 状态和 I/O 等待；RSS 上涨不等于泄漏，分清匿名页和 Page Cache，并看趋势与回落。**排查顺序是“资源类型 → 利用/饱和/错误 → 进程 → 调用”；WSL 给的是 guest 视图，PMU 指标不可靠。**

下一篇不再新增负载，而是串起整条链路：**18 全链路串讲：一次 read 从用户态到磁盘再返回**，把缓存命中与缺页等待接回系统调用、中断、调度。

自测问题：

1）Load average 很高但 CPU 使用率不高，最先怀疑什么？用哪三个命令验证？

<details>
<summary>点击查看问题 1 答案</summary>

先怀疑大量任务处于不可中断睡眠（D 状态），例如等 I/O、文件系统或驱动；也可能是可运行任务在等 CPU，或 WSL 虚拟化影响。可用 `vmstat 1` 看 `r/b`，`ps -eo pid,stat,wchan:24,comm` 找 D 和等待点，再用 `pidstat -d` 或 `strace` 定位。Load 不是 CPU 利用率。

</details>

2）`voluntary_ctxt_switches` 比另一个进程高很多，说明它有 bug 吗？

<details>
<summary>点击查看问题 2 答案</summary>

不能直接说明。自愿切换通常表示任务主动阻塞等待 I/O、锁、定时器等，正常服务完全可能很高；要看是否伴随 CPU 高、延迟高或其他饱和。非自愿切换才更直接指向被抢占和 CPU 竞争。两个计数器是累计值，必须间隔采样做差；多线程还要看每个任务或 `pidstat -wt`。

</details>

3）为什么“把全部内存都读进 Page Cache”通常不被当作内存泄漏？在 WSL 里判断时还要注意什么？

<details>
<summary>点击查看问题 3 答案</summary>

Page Cache 是内核利用空闲内存缓存文件页，可以回收，内存紧张时不一定保留，所以 `free` 的 used 高不等于泄漏。泄漏更看进程匿名内存的 RSS 是否在重复负载后持续上台阶、释放后是否回落。WSL 中看到的是 guest 统计，可能受 VM 内存上限和虚拟化影响；可结合 `pidstat -r`、`smaps_rollup` 与 `available`，不要用 OOM 压测或不可靠的 PMU 指标证明结论。

</details>
