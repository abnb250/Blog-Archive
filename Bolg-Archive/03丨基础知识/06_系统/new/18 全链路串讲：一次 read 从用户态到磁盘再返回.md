# 18 全链路串讲：一次 read 从用户态到磁盘再返回

> 所属阶段：第三阶段 · 最后复盘 ｜ 优先级：A ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

## 场景问题

你用 `strace` 跟踪读文件：`read(fd, buf, 16384) = 16384` 很快返回，`/proc/<pid>/io` 的 `rchar` 增加 16384，`read_bytes` 却可能是 0；再读同一文件仍是 0，换新文件才上涨。你开始困惑：**这次 read 到底去没去磁盘？如果去了，在哪一步睡、哪一步收到中断、谁把它叫醒？**

面试官通常会沿着一条链追问：“从 `read` 到磁盘再回来经过什么？”——只背“VFS、Page Cache、驱动”不够，你得把 **fd、inode、缺页/异常、DMA、中断、调度、上下文切换**放到各自的位置。本篇假设 `fd` 已经打开、读的是普通文件、使用带缓冲的阻塞式 `read`，以 WSL2 上的 x86_64 为主线；ARM64 的系统调用指令不同，但分层相同。

## 核心概念

### 先看整条链：命中是短路，miss 才接上磁盘

```text
用户态
  app: read(fd, buf, 16384)
    │ libc 封装：准备参数字节，执行 syscall（ARM64 为 svc）
    ▼
════════ 特权级切换：进入内核，不是切换到另一个进程 ════════
内核态
  sys_read → 当前进程 fd 表 → struct file → dentry/inode → VFS read_iter
                                      │
                      Page Cache 是否已有可用页？
                 ┌── 是（hit）──────────┴────────── 否（miss）──┐
                 ▼                                              ▼
          页面 uptodate                              锁页/分配页，必要时预读
                 │                         文件逻辑块→bio→块层→块设备驱动
                 │                                            │
                 │                                 DMA：设备写入内核页缓存
                 │                                            │
                 │                           完成中断→bio 结束→解锁/标为最新
                 │                                            │
                 │                                     唤醒等待的 read 线程
                 └───────────────────┬────────────────────────┘
                                     ▼
                      copy_to_user：页缓存页 → 用户 buf
                      （buf 所在页不在内存时，还会发生用户态缺页）
                                     │
════════════ syscall 返回：回到用户态，libc 返回 ssize_t ════════════
```

**命中时，read 只把内核页复制到用户 buffer，不会为数据去磁盘；** miss 时线程在等待页面或 I/O 处睡眠，完成中断唤醒它，但可运行不等于立刻上 CPU。

### 用户态到内核：系统调用不是进程切换

`read()` 的 libc 封装把调用号和参数放进寄存器，执行 `syscall`（ARM64 用 `svc`）；内核入口按调用号查系统调用表执行 `ksys_read`，返回时恢复现场并回到用户态。**这是同一线程的特权级切换，没有切换到另一个进程，也不因此产生进程上下文切换。** 系统调用、缺页是同步陷入；中断是异步事件，不能混称。

`fd` 是当前进程 fd 表的索引，指向打开文件描述 `struct file`（访问模式、当前偏移、`f_op`、关联路径）。路径在 `open` 时已解析成 dentry/inode，`read` 不再遍历目录树；`file` 再指向 inode（元数据与文件系统信息）和 superblock。`lseek` 改的是打开文件描述里的偏移，所以 `fork`/`dup` 后共享。VFS 按 `f_op` 分派，ext4 等具体文件系统实现块映射和读写。

### Page Cache 命中与未命中：同一接口，两条路

**命中**：文件页已在缓存且可用，内核锁定/取引用，`copy_to_user` 复制到你的 buffer，更新偏移后返回。仍要系统调用、查表、拷贝和可能的用户页缺页，只是没有为数据读块设备。**未命中**：页不在或不可用，文件系统把偏移映射成设备块、构造 bio 交给块层；块层合并/调度后交驱动，驱动用 DMA 把设备数据写进内核页；完成中断后，块层回调解锁、标为最新并唤醒等待者。读路径常预读相邻页，所以 `read_bytes` 可大于返回字节数。

`rchar` 是系统调用层面返回的字节量，`read_bytes` 是向存储层取数的字节量（常含预读）。**命中通常前者涨、后者不涨；未命中才可能有后者增量，且不等于返回字节数。** WSL 的 guest 块设备是虚拟设备，数据最终可能来自 Windows 缓存或物理盘；guest 的 `read_bytes` 不能证明物理盘发生了 I/O。

### 睡眠、唤醒与中断：把时点放回图里

可能导致睡眠的不只等磁盘：内存回收、等被锁的页、inode/文件系统锁或块层资源也会；为磁盘等 I/O 期间通常不可中断睡眠，具体随内核路径变化。**命中也可能不睡，但用户 buffer 页未驻留时，`copy_to_user` 前会发生用户态缺页；换入或分配该页仍可能睡眠。** 命中或阻塞期间都可能被时间片抢占，产生非自愿切换。

磁盘完成中断打断当前 CPU 上正在运行的任务，驱动上半部清状态并安排后续处理（tasklet、softirq 或线程化中断）；块层结束 bio、解锁页并唤醒等待者。**中断不会直接“跳进”你的 read 返回值**：被唤醒线程先变成可运行，等调度器选中才从原路径继续 `copy_to_user`。“等 I/O”常对应自愿切换，“Run 队列竞争”对应非自愿切换。

### 虚拟内存与零拷贝：别把两次复制说漏

磁盘用 DMA 把数据写进页缓存的内核页，CPU 再把页缓存复制到用户虚拟地址，这是常规 `read` 的用户态拷贝。**`mmap` 将用户页表映射到页缓存页，省掉这次复制，访问时仍可能缺页并读文件；`sendfile/splice` 让页缓存的页引用直接在文件和 socket 间传递，避免用户缓冲区，但 DMA、协议头和必要复制仍在。** `O_DIRECT` 可让普通文件尽量绕过 Page Cache，但对齐要求更严，不等于绕过设备缓存。

DMA 用物理/总线地址，CPU 指令用虚拟地址；页缓存只有被 mmap 时才与用户地址空间共享同一物理页。用户 buffer 是匿名页，实验先 `memset` 让它驻留，避免其缺页干扰观察。

## 动手实验（WSL）

**目标**：不改内核、不依赖 `drop_caches`，用 `strace`、`/proc/PID/io`、`/proc/PID/status` 和可选 `smaps`，对比热读与“尽力驱逐后的读”。**环境**：WSL2 Ubuntu，`sudo apt install -y strace build-essential`；放在 ext4 家目录，别在 `/mnt/c` 做计时。输出为**预期示例，驱逐是否成功、I/O 次数和耗时因环境而异**。

准备 64KiB 文件。`sync` 只写回，不保证驱逐。`posix_fadvise(POSIX_FADV_DONTNEED)` 是对该文件范围的**尽力建议**，非强制清空，不需 root：

```bash
mkdir -p ~/oslab/read && cd ~/oslab/read
head -c 65536 /dev/urandom > read-demo.bin
sync read-demo.bin
ls -l read-demo.bin
```

保存为 `read_watch.c`。它先等 3 秒供采样，可选驱逐、读 16384 字节并计时、可选 mmap 逐页触碰，最后等 10 秒退出；不是性能基准。

```c
#define _DEFAULT_SOURCE
#include <fcntl.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <sys/stat.h>
#include <time.h>
#include <unistd.h>

int main(int argc, char **argv) {
    if (argc < 2) { fprintf(stderr, "usage: %s FILE [evict] [map]\n", argv[0]); return 2; }
    int evict = 0, do_map = 0;
    for (int i = 2; i < argc; i++) {
        if (!strcmp(argv[i], "evict")) evict = 1;
        if (!strcmp(argv[i], "map")) do_map = 1;
    }
    struct stat st;
    int fd = open(argv[1], O_RDONLY);
    if (fd < 0 || fstat(fd, &st) < 0) { perror("open/fstat"); return 1; }
    setvbuf(stdout, NULL, _IONBF, 0);
    printf("pid=%d, wait 3s\n", getpid());
    sleep(3);
    if (evict) {
        int rc = posix_fadvise(fd, 0, st.st_size, POSIX_FADV_DONTNEED);
        printf("fadvise rc=%d\n", rc);       /* 0 只表示请求被接受 */
        sleep(1);
    }
    char *buf = malloc(16384);
    if (!buf) { perror("malloc"); return 1; }
    memset(buf, 0, 16384);                    /* 先让用户 buffer 的页驻留 */
    struct timespec a, b;
    clock_gettime(CLOCK_MONOTONIC, &a);
    ssize_t n = read(fd, buf, 16384);
    clock_gettime(CLOCK_MONOTONIC, &b);
    long ns = (long)(b.tv_sec - a.tv_sec) * 1000000000L + (b.tv_nsec - a.tv_nsec);
    printf("read n=%zd ns=%ld first=%02x\n", n, ns, (unsigned char)buf[0]);
    if (do_map) {
        void *m = mmap(NULL, st.st_size, PROT_READ, MAP_SHARED, fd, 0);
        if (m != MAP_FAILED) {
            volatile unsigned char sink = 0;
            for (off_t i = 0; i < st.st_size; i += 4096) sink += ((unsigned char *)m)[i];
            printf("mmap touched, sink=%u\n", (unsigned)sink);
        } else perror("mmap");
    }
    printf("sleep 10s for sampling\n");
    sleep(10);
    return 0;
}
```

```bash
gcc -std=gnu11 -O2 -Wall -Wextra read_watch.c -o read_watch
```

先做“冷”尝试：读在启动约 3 秒后（带 evict 约 4 秒后），快照取在之前和之后。`rchar/read_bytes`、切换计数都是累计值，要前后相减：

```bash
./read_watch read-demo.bin evict map > cold.log 2>&1 & P=$!
sleep 1
grep -E 'rchar|read_bytes' /proc/"$P"/io > cold.io.before
grep ctxt_switches /proc/"$P"/status > cold.ctxt.before
sleep 4
grep -E 'rchar|read_bytes' /proc/"$P"/io > cold.io.after
grep ctxt_switches /proc/"$P"/status > cold.ctxt.after
cat cold.log
sleep 1
grep -A 12 'read-demo.bin' /proc/"$P"/smaps > cold.smaps || true
wait "$P"; cat cold.log
```

紧接热尝试（不加 evict）：若上一轮读进了 guest Page Cache，这一轮应命中。

```bash
./read_watch read-demo.bin map > hot.log 2>&1 & P=$!
sleep 1
grep -E 'rchar|read_bytes' /proc/"$P"/io > hot.io.before
grep ctxt_switches /proc/"$P"/status > hot.ctxt.before
sleep 4
grep -E 'rchar|read_bytes' /proc/"$P"/io > hot.io.after
grep ctxt_switches /proc/"$P"/status > hot.ctxt.after
wait "$P"; cat hot.log
```

**看到什么说明什么**：两轮 `read n=16384` 都应让 `rchar` 增加 16384；热读 `read_bytes` 增量通常为 0，冷尝试若驱逐成功可能为正，也不一定为 16384（预读、元数据、页对齐）。切换差值含程序自己的 sleep 与启动，不是这次 read 的切换次数，只能比较冷热差异。若 `fadvise rc=0` 而 `read_bytes` 仍为 0，可能页未驱逐、文件还热或 readahead 已满足；**一次为 0 不能证明没走磁盘，也不能证明 WSL 后端没访问磁盘**。

用 `strace` 看一次系统调用边界。`-yy` 把 fd 解码成路径，`-T` 显示系统调用内耗时，`-e trace=openat,read` 只看这两类：

```bash
strace -yy -T -e trace=openat,read -o trace-cold.txt ./read_watch read-demo.bin evict > /dev/null
grep -E 'read-demo.bin|read\(.*16384' trace-cold.txt | tail -n 8
```

预期可见 `openat(AT_FDCWD, "read-demo.bin", O_RDONLY) = 3` 和 `read(3</.../read-demo.bin>, ..., 16384) = 16384 <...>`；`openat` 的耗时不能算给 `read`。冷读可能比热读慢，但 `strace` 改变时序，虚拟盘和宿主缓存又叠一层，耗时只是线索。**strace 只证明调用发生及用户态返回多久，不能证明物理 I/O 次数。**

可选的 `smaps` 对照：`read` 的页缓存页属于内核，不会仅因文件被读就出现在进程的文件映射里；只有 `mmap` 分支映射并逐页触碰后，`cold.smaps` 才可能出现文件 VMA 的 `Rss`、`Shared_Clean`。`malloc` 用户 buffer 是匿名页，和文件页缓存分开计。**`smaps` 有助理解“映射共享页缓存”，但不是判断普通 `read` 是否命中的工具。** 若无匹配行，检查路径、`mmap` 是否失败和进程是否还活着；Ctrl-C 后清理 `$P`。本实验不依赖 `drop_caches`，不需 root。

## 开发启示

### 启示一：`read` 返回了字节，不等于数据来自磁盘

**现象**：接口压测时 read 很快，但首次访问某个大文件突然变慢；`rchar` 很大而 `read_bytes` 很小。

**底层原因**：read 先取 Page Cache，命中只把内核页复制到用户 buffer；`rchar` 统计返回字节，`read_bytes` 才观察向存储层取数的量，且有预读，二者不必相等。WSL 的 guest 块统计不能证明宿主机物理盘访问。

**可操作动作与面试答法**：对比冷热多次读取，用 `strace -T`、`/proc/PID/io`、`pidstat -d`，别用单次耗时给 I/O 定性；不把 `read_bytes=0` 当“一定没读盘”。面试答：**“read 可能只命中 Page Cache 并做内存拷贝；是否取盘要看缺失页面、文件和块层路径，rchar 与 read_bytes 语义不同，WSL 还隔着虚拟化。”**

### 启示二：缺页等 I/O 会睡眠，中断负责唤醒，但唤醒 ≠ 立刻继续 read

**现象**：读线程卡住，CPU 却在跑别的线程；把“中断处理程序直接恢复 read”当事实是常见误解。

**底层原因**：线程在页锁或 I/O 等待上睡眠，调度器切到别的任务；完成中断、驱动/块层回调把页标为最新并唤醒等待者，线程先进入可运行队列，被调度后才从原路径恢复。系统调用进入内核是特权切换，不是进程切换；中断异步，缺页同步；抢占可能在任何一步发生。

**可操作动作与面试答法**：用等待点、D 状态、块 I/O、自愿切换判断是否在等 I/O；不要把 `voluntary_ctxt_switches` 高直接归罪为 bug。面试答：**“命中可能不睡；miss 时线程可睡在页/块 I/O 上，完成中断唤醒它，再被调度回来完成拷贝和返回；系统调用入口不是上下文切换，中断和缺页也不是一回事。”**

### 启示三：解释 read 慢，先分清冷启动、I/O 形态和拷贝成本

**现象**：同样 64KiB 文件，冷读比热读慢；或文件在缓存里，read 吞吐仍不理想；换到 `/mnt/c`，数字完全变样。

**底层原因**：冷读多了块设备取数、调度和等待；命中省掉磁盘，但仍有系统调用、拷贝、用户页缺页和调度开销。随机小读可能读放大或预读无效；`mmap/sendfile` 省掉某些拷贝，却不消灭页表或协议处理。WSL 的虚拟磁盘、宿主缓存和 `/mnt/c` 互操作层都会扭曲数字。

**可操作动作与面试答法**：先问“冷还是热、顺序还是随机、延迟还是吞吐”；用 `strace -T` 看时间在哪个调用，用 io 计数和 `pidstat -d` 看是否真的取盘，再用微基准验证缓冲区、预读和拷贝路径。面试答：**“先排除冷热和实际块 I/O，再看系统调用与拷贝；零拷贝只是减少某一段复制，并非所有复制都消失。定位用证据，不用一次 strace 耗时代替物理 I/O 事实。”**

## 小结与下一篇预告

回到开头：`read_bytes=0` 时，read 往往命中 Page Cache，只完成内核页到用户 buffer 的拷贝，可能根本没为数据访问磁盘；非零说明发生了存储层取数（可能含预读），但 WSL 里仍不能据此推断宿主物理盘。**全链路是“libc → syscall → VFS/fd/inode/file → Page Cache；miss 才进入文件块映射、bio、块层、驱动、DMA、完成中断与唤醒 → copy_to_user → 返回”。** 中断、缺页、系统调用各司其职，睡眠与调度把“等 I/O”和“被抢占”连在一起。

下一篇进入实战：**19 综合小项目：WSL 版虚拟传感器节点**。把 PTY 数据源、环形缓冲区、条件变量、日志、TCP 上报和信号退出串成能讲清数据流与线程模型的小项目。

自测问题：

1）一次成功的 16KB read 返回 16384，`rchar` 增加 16384，`read_bytes` 没变，能说它“没读盘”吗？

<details>
<summary>点击查看问题 1 答案</summary>

通常说明这次 16KB 来自 Page Cache，没有再向 guest 块存储取这 16KB；`rchar` 是系统调用返回字节，`read_bytes` 才计存储取数。不能断言“没有任何存储活动”：可能有其他线程/后台预读、元数据或统计差异；WSL guest 计数也不能证明宿主机物理盘没访问。要结合冷热、strace、pidstat 交叉判断。

</details>

2）Page Cache 命中时，`read` 一定不会发生上下文切换吗？

<details>
<summary>点击查看问题 2 答案</summary>

不一定。命中只说明不需要为文件数据等磁盘；仍可能被时间片抢占，或访问用户 buffer、分配内存时缺页或被回收，也可能被更高优先级任务打断。反过来，切到别的进程不等于 read 在等磁盘。要区分自愿/非自愿切换和等待点。

</details>

3）按顺序说：页缓存 miss 后，谁把数据送到内存，谁把数据交给用户，中断在哪里？

<details>
<summary>点击查看问题 3 答案</summary>

页不在缓存时，文件系统把偏移映射为块，bio 经块层交给驱动；驱动配置 DMA，设备把数据写入内核页，完成后发中断；中断处理结束 bio、解锁页并唤醒等待线程。线程被调度回来后，`copy_to_user` 复制到用户 buffer，syscall 返回。中断不会直接执行用户态下一条指令。

</details>

4）`mmap` 和 `read` 的关键区别是什么？`mmap` 算零拷贝吗？

<details>
<summary>点击查看问题 4 答案</summary>

`read` 通常把页缓存复制到用户 buffer 后返回；`mmap` 把文件页映射进用户页表，访问时按页缺页，可直接读写共享的页缓存页，省掉到用户 buffer 的复制。它不是“什么都不复制”：仍可能从磁盘/DMA 载入页，有页表和 TLB、缺页；`MAP_PRIVATE` 写时还会 COW。零拷贝指省去特定次数的复制，要说明是哪段路径。

</details>
