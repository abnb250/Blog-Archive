# 03 进程与线程：CPU 到底在调度谁

> 所属阶段：第一阶段 · 先打主干 ｜ 优先级：S ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

<br>

## 场景问题

***

你在 WSL 里写了一个“4 线程”的程序，`ps -Lf` 一看却冒出 5 行相同的 PID，`top -H` 里 CPU 占用也分散在几行上；`ls /proc/<pid>/task` 里还有好几个目录。可你 `fork` 出来的子进程，在 `ps` 里却是一个新的 PID。于是那句背得滚瓜烂熟的话又浮上来：**“进程是资源分配的单位，线程是 CPU 调度的单位。”**

可 CPU 到底在调度谁？线程共享了什么、又各自独占了什么？为什么说线程切换比进程切换快，快在哪里？协程和线程又是什么关系？为什么线程开得越多不一定越快？这一篇就把“执行流”这层窗户纸捅破：用 pthread 在 WSL 上看到 threads，用 `top -H`、`ps -Lf`、`/proc` 验证，再对比 `fork` 出来的多进程。

<br>

## 核心概念

***

### 进程与线程：容器与执行流

**进程是资源分配与保护的单位**：它拥有独立的虚拟地址空间、文件描述符表、当前目录、信号处理方式等。线程是**调度与执行的单位**：每个线程有自己的线程 ID（TID）、寄存器上下文（PC、SP 等）、用户栈和内核栈、线程局部存储（TLS）、调度状态与优先级；它执行的代码和数据则来自所属进程的地址空间。

Linux 内核里两者都由 `task_struct` 表示，差别在 `clone()` 的标志：`fork()` 不共享地址空间；`pthread_create()` 通过 `clone` 共享虚拟内存（`CLONE_VM`）、文件表（`CLONE_FILES`）、信号处理（`CLONE_SIGHAND`）等。**调度器按 task 挑选，不是按整个进程挑**；线程可同时跑在多个核上，不存在“整个进程共享一个时间片”。

### 线程共享什么，独占什么

| 资源 | 同进程内的线程 |
| --- | --- |
| 虚拟地址空间（代码、全局变量、堆、`mmap`） | 共享 |
| 文件描述符表与打开的文件 | 共享，一个线程 `close` 会影响所有线程 |
| 当前工作目录、umask、信号处理方式 | 共享 |
| 寄存器、PC、SP、调用栈 | 每线程独立 |
| TID、调度状态与优先级、TLS（含 `errno`） | 每线程独立 |
| 信号屏蔽字、pending 信号 | 通常每线程独立 |

几个容易答错的点：**堆是共享的**（不是“每个线程自己的堆”），只是 `malloc` 内部会加锁/分 arena；**栈是每线程独立的**，但地址空间共享，所以一个线程拿到另一个线程栈变量的指针照样能改，只是这种写法极易出错；**`errno` 是线程局部的**；`exit()` 会终止整个进程，`pthread_exit()` 只结束当前线程；默认情况下任一行为线程收到 `SIGSEGV` 会把整个进程带走。多线程共享带来方便，也意味着任何线程踩坏内存，所有人都要陪葬。

### 上下文切换：省下的到底是什么

**上下文**是换下时保存、换上时恢复的现场：寄存器、PC、SP、调度信息、内核栈等。切换过程：中断/系统调用/阻塞 → 进内核保存现场 → 调度器选下一个 → 换地址空间（若换进程）→ 恢复现场。

线程切换仍在同一地址空间，不换页表、不刷 TLB，缓存更友好，但仍要进内核、走调度器，**不是免费**；进程切换多了 `mm_struct`/页表根切换和 TLB 刷新（或 ASID 处理），cache/TLB 污染等间接开销往往更大。协程由运行时在用户态切换寄存器和栈，不进内核，因此更便宜，但必须主动让出。

所以别只说“线程切换不用换页表”，要补“仍有内核成本，具体数值依赖 CPU、内核配置和负载”。`/proc/<pid>/status` 的 `voluntary_ctxt_switches` 是主动让出（睡眠、等待锁、`usleep`）的次数，`nonvoluntary_ctxt_switches` 是被抢占的次数。

### 用户线程、内核线程与协程

- **内核线程**：内核自己创建、只执行内核代码、没有用户地址空间，`ps` 中常以方括号显示（如 `kthreadd`）。
- **用户态线程**：运行在用户空间、由内核调度的线程；**Linux 的 pthread（NPTL）默认 1:1**，每个 pthread 对应一个内核调度任务（LWP）。N:1 的“用户级/绿色线程”由用户态库切换、内核看不见，现代通用 Linux 不默认使用。
- **协程**：语言/运行时的挂起恢复机制，内核只看到普通线程。C 没有标准协程；C++20 协程需要运行时；Go 的 goroutine 把大量协程复用到少量 OS 线程（M:N）。协程适合大量 I/O 等待，但仍要关心它所在线程是否被阻塞、运行时开了几个线程。

### 线程栈与堆：大小和归属

主线程栈由 `ulimit -s` 决定（glibc 下常见 8MB）；pthread 线程默认也按这个上限分配自己的栈（通常 `mmap` 出来），可用 `pthread_attr_setstacksize()` 改小，但不能低于 `PTHREAD_STACK_MIN`。这 8MB 是**虚拟地址预留**，没写的页通常不占物理内存，所以“100 线程 = 800MB 物理内存”是错误算法；但每个线程的内核任务结构、内核栈、TLS、页表仍要开销。

栈上大局部数组、深递归、`alloca`、变长数组都可能溢出：Linux 有 guard page，通常 SIGSEGV；嵌入式 RTOS 任务栈常只有几 KB，溢出可能静默踩坏别的内存。堆是共享的 `malloc/free` 区域，分配器保证线程安全，但有锁竞争和碎片开销。嵌入式常把线程栈设小、大缓冲区放静态区或堆上，并测量栈使用高水位。

### 线程越多越好吗

- **CPU 密集**：可运行线程数接近核数即可（`nproc`），再多只增加切换和缓存压力。
- **I/O 密集的阻塞模型**：线程多数时间在等，可以更多，常见估算 `线程数 ≈ 核数 × (1 + W/C)`（W 等待、C 计算）。
- **事件驱动**：epoll + 少量线程就能承载大量连接，不需要“一连接一线程”。

线程更多 ≠ 吞吐更高：创建/销毁、切换污染 cache、锁竞争、内存都要成本。工程上用**固定线程池 + 有界队列**，不要按请求无限创建。面试先问 CPU 密集还是 I/O 密集，再给公式和“需要压测校准”。

### 多进程还是多线程

| 对比 | 多进程（`fork`） | 多线程（pthread） |
| --- | --- | --- |
| 地址空间 | 各自独立；`fork` 先 COW 共享只读页 | 同一份 |
| 创建开销 | 较大（页表、`mm_struct` 等） | 较小（同一地址空间内建栈和任务） |
| 通信 | 需要 IPC（管道、共享内存等） | 直接读写共享变量，但要同步 |
| 故障隔离 | 一个进程崩溃通常不影响其他 | 一个线程崩了，整个进程都没了 |
| 文件描述符 | 子进程继承一份副本，各自独立偏移共享 | 同一个 fd 表，互相影响 |
| 典型场景 | 强隔离、独立服务、fork+exec | 共享数据、追求轻量和低延迟 |

高频坑：**多线程进程调用 `fork()`，子进程只复制调用 fork 的那个线程**；若 fork 时其他线程正持有某把锁，子进程再拿同一把锁就可能永久死锁。因此多线程程序通常避免 fork 后做复杂操作，优先 `posix_spawn` 或 fork 后立即 `exec`。`fork` 借助写时复制，“快”是相对的，不是零成本。

<br>

## 动手实验（WSL）

***

### 目标与环境

在 WSL2 Ubuntu 22.04/24.04 上写一个 pthread 程序，用 `ps -Lf`、`top -H`、`/proc/<pid>/task`、`/proc/<pid>/status` 观察线程；再写一个 `fork` 多进程程序，对比 PID/TGID/LWP 和共享关系。环境：

```bash
sudo apt update
sudo apt install -y build-essential procps   # gcc、make、ps/top
nproc                                        # 可用 CPU 核数，因机器而异
```

以下均为**预期输出示例（因环境而异）**，PID、TID、地址、CPU 占用和上下文切换计数每次都会不同。

### 实验一：pthread 线程的可见证据

```c
/* threads_hello.c */
#define _GNU_SOURCE
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>
#include <stdlib.h>
#include <sys/syscall.h>
#include <unistd.h>

static atomic_int shared = 0;

static void *worker(void *arg)
{
    long id = (long)arg;
    int local_slot = (int)id;              /* 每个线程自己的栈变量 */
    atomic_fetch_add(&shared, 1);
    printf("worker %ld: tid=%ld local=%p shared=%p\n",
           id, (long)syscall(SYS_gettid), (void *)&local_slot, (void *)&shared);
    for (int i = 0; i < 600; ++i) usleep(100000);   /* 约 60 秒，便于观察 */
    return NULL;
}

int main(int argc, char **argv)
{
    int n = argc > 1 ? atoi(argv[1]) : 3;
    pthread_t th[8];
    if (n > 8) n = 8;
    printf("main: pid=%d tid=%ld\n", (int)getpid(), (long)syscall(SYS_gettid));
    for (long i = 0; i < n; ++i)
        if (pthread_create(&th[i], NULL, worker, (void *)i) != 0) { perror("pthread_create"); return 1; }
    sleep(60);
    for (int i = 0; i < n; ++i) pthread_join(th[i], NULL);
    return 0;
}
```

```bash
gcc -O2 -Wall -Wextra -pthread threads_hello.c -o threads_hello
./threads_hello 3 &
pid=$!
sleep 1
ps -Lf -p "$pid"
top -H -b -n 1 -p "$pid" | head -20
ls /proc/"$pid"/task
grep -E '^(Pid|Tgid|voluntary_ctxt_switches|nonvoluntary_ctxt_switches):' \
     /proc/"$pid"/task/*/status
```

预期输出示例：

```text
main: pid=12345 tid=12345
worker 0: tid=12346 local=0x7f... shared=0x55...
worker 1: tid=12347 local=0x7f... shared=0x55...
worker 2: tid=12348 local=0x7f... shared=0x55...
UID  PID   PPID  LWP   C NLWP STIME TTY TIME CMD
me   12345 6789  12345 0 4    ...   pts/0 00:00:00 ./threads_hello 3
me   12345 6789  12346 0 4    ...   pts/0 00:00:00 ./threads_hello 3
...（共 4 行，PID 都是 12345，LWP 各不相同）
```

`top -H` 的 `PID` 列同样显示 4 个不同的 TID；`ls /proc/12345/task` 出现 `12345 12346 12347 12348`；`status` 中每个目录的 `Pid` 是 TID，`Tgid` 都是 12345，主线程里 `Threads: 4`。`voluntary_ctxt_switches` 会随着 `usleep` 反复增加（等待时主动让出），`nonvoluntary_ctxt_switches` 则取决于唤醒后是否被抢占，各线程不同。

**看到什么说明什么**：`ps -Lf` 的每一行是一个 LWP（轻量级进程，也就是线程），`PID` 列是线程组 ID（TGID），`LWP` 列才是 TID；`/proc/<pid>/task/<tid>/` 是每个线程的视图。打印出的 `local` 地址各不相同，说明每个线程有独立的栈；`shared` 地址相同，说明它们共享全局变量和地址空间。`tid` 与 `LWP` 对得上，正是“内核在调度每一个线程”的直接证据。

**清理**：`kill "$pid"`，或在原终端按 `Ctrl-C`。

### 实验二：`fork` 多进程，结构哪里不同

```c
/* fork_demo.c */
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/wait.h>

int main(int argc, char **argv)
{
    int n = argc > 1 ? atoi(argv[1]) : 2;
    setvbuf(stdout, NULL, _IONBF, 0);          /* 避免 fork 后重复输出缓冲内容 */
    printf("parent pid=%d\n", (int)getpid());
    for (int i = 0; i < n; ++i) {
        pid_t pid = fork();
        if (pid < 0) { perror("fork"); return 1; }
        if (pid == 0) {
            printf("child %d: pid=%d ppid=%d\n", i, (int)getpid(), (int)getppid());
            sleep(30);
            _exit(0);                           /* 子进程用 _exit，避免再刷一次 stdio 缓冲 */
        }
    }
    for (int i = 0; i < n; ++i) wait(NULL);
    return 0;
}
```

```bash
gcc -O2 -Wall -Wextra fork_demo.c -o fork_demo
./fork_demo 2 &
fpid=$!
sleep 1
ps -o pid,ppid,tgid,nlwp,stat,comm -p "$fpid" --ppid "$fpid"
```

预期输出示例：

```text
parent pid=20000
child 0: pid=20001 ppid=20000
child 1: pid=20002 ppid=20000
  PID   PPID  TGID NLWP STAT COMMAND
20000  6789 20000    1 S    fork_demo
20001 20000 20001    1 S    fork_demo
20002 20000 20002    1 S    fork_demo
```

**看到什么说明什么**：三个进程的 `PID` 各不相同，并且各自的 `TGID` 等于自己的 `PID`、`NLWP` 都是 1；它们之间是父子关系（`PPID`），而不是同一线程组。对比实验一：线程“同一个 PID/TGID、多个 TID（LWP）”；进程“多个 PID/TGID、每个至少一个 LWP”。子进程若修改全局变量，父进程看不到（地址空间独立、COW），这正是共享与独占的差别。**不测精确耗时**：创建开销、调度延迟在 WSL2 里受宿主机和负载影响，观察结构即可。

**清理**：`pkill -P "$fpid"; kill "$fpid"`，否则子进程还会睡 30 秒。

### 常见失败原因

1. `undefined reference to pthread_create`：编译没加 `-pthread`；`threads_hello` 链接时必须有它。
2. `ps` 或 `top -p` 说进程不存在：后台进程已退出；重新运行并确认 `pid=$!` 是后台程序的 PID。
3. `top -H -b -n 1 -p "$pid"` 没输出线程：确认安装的是 `procps` 的 top，并且 `-H` 与 `-p` 一起使用；也可以退回 `ps -Lf -p "$pid"` 和 `/proc/<pid>/task`。
4. 子进程打印的父进程输出重复：说明 fork 前 stdio 缓冲区没刷；代码里用 `setvbuf(_IONBF)` 或 fork 前 `fflush(stdout)` 即可。

<br>

## 开发启示

***

### 启示一：线程不是越多越快——CPU 到底在忙什么

**现象**：4 核机器上开了 100 个计算线程，吞吐没上去，`top` 里 `%CPU` 摊开、上下文切换增加；改成线程池后反而稳定。

**底层原因**：CPU 密集时线程再多也只能分到有限核时；每次切换要进内核保存/恢复上下文，还会让缓存变冷。I/O 密集时线程多些可以让 CPU 在等待时不空转，但也要受内存、锁竞争和调度开销约束；协程把用户态切换做便宜，却不会让阻塞系统调用变成非阻塞。

**可操作动作与面试答法**：先看 `nproc` 和负载形态；CPU 密集用“核数级”线程池，I/O 密集可用 `线程数 ≈ 核数 × (1 + W/C)` 估算再压测；高并发 I/O 考虑 epoll + 少量线程；用固定线程池和有界队列，不按请求无限创建线程。面试答：**CPU 密集接近核数，I/O 密集可更多，最终靠测量；线程多会带来切换、缓存、锁和内存开销。**

### 启示二：“线程切换比进程快”快在哪，协程又省了什么

**现象**：同样是一次阻塞唤醒，线程切换往往比进程切换便宜；协程切换看起来更便宜，但大量协程里一旦有人调用阻塞接口，整个线程都卡住。

**底层原因**：线程共享地址空间，切换时不用换页表、不需要因地址空间变化刷 TLB，缓存局部性更好；但它仍要进内核、走调度器。进程切换多了地址空间切换以及 cache/TLB 的间接影响。协程由运行时在用户态保存寄存器、切换栈，不进入内核，所以更快，但必须协作式让出；阻塞系统调用会阻塞它所在的 OS 线程。

**可操作动作与面试答法**：CPU 密集、需要并行用多线程/多进程；大量 I/O 等待可用事件循环或协程，但阻塞调用要换成非阻塞/异步接口或放到线程池。面试答：**线程切换快是因为同一地址空间、不换页表、缓存更友好，但仍需内核调度；协程是用户态协作切换，省掉内核路径，代价是不能抢占、阻塞调用会影响整个线程。**

<br>

## 小结与下一篇预告

***

回到开头：`ps -Lf` 里多行相同的 PID 是不同线程（LWP），同一线程组（TGID），共享地址空间和 fd 表，各有自己的 TID、寄存器和栈；`fork` 的子进程有独立 PID/TGID，是另一个资源容器。**CPU 调度的是任务（线程），进程是任务共享的资源容器。** 线程切换省掉地址空间/页表切换，但不免费；协程是用户态协作切换的抽象。线程数不是越多越好，先看 CPU 密集还是 I/O 密集。

下一篇 **04 线程同步与互斥：锁、条件变量与 CAS**，接着讲多个线程共享同一份数据时如何不把彼此写坏：竞态、互斥锁与自旋锁、条件变量为什么必须配锁、读写锁何时更慢，以及 CAS 与 ABA。

自测问题：

1）同一进程的两个线程，一个执行 `close(fd)`，另一个原本还能用这个 `fd` 读写吗？为什么？

<details>
<summary>点击查看问题 1 答案</summary>

通常不能。同一进程的线程共享文件描述符表，`close(fd)` 会移除表里的条目；另一个线程再用同一数值就会得到 `EBADF`（或该 fd 已被复用给新文件，后果更隐蔽）。需要独立开关时应各自 `open`/`dup`，或约定谁负责关闭。

</details>

<br>

2）为什么线程切换通常比进程切换快？协程切换更快，但它放弃了什么？

<details>
<summary>点击查看问题 2 答案</summary>

线程在同一地址空间内切换，不用切换 `mm_struct`/页表，也不因地址空间改变而刷新 TLB，缓存更友好；进程切换有额外的地址空间和 TLB 开销。但线程切换仍要进内核、走调度器，不是零成本。协程在用户态保存少量寄存器并切换栈，省掉内核路径，因此更快；代价是协作式、不能抢占，且阻塞系统调用会阻塞整个 OS 线程。

</details>

<br>

3）机器有 4 个可用 CPU，服务是阻塞式 I/O，线程数应该设成 4 吗？`fork` 多进程和 pthread 多线程各适合什么场景？

<details>
<summary>点击查看问题 3 答案</summary>

不一定。CPU 密集时接近 4 核即可；阻塞式 I/O 线程多在等，可多于 4，用 `线程数 ≈ 核数 × (1 + W/C)` 估算再压测。多进程适合强隔离、独立服务，通信走 IPC；多线程适合共享数据、低开销并发，但要处理同步和一崩俱崩的风险。多线程程序中 `fork` 要注意子进程只保留调用 fork 的线程，易因锁死锁，通常尽快 `exec` 或改用 `posix_spawn`。

</details>
