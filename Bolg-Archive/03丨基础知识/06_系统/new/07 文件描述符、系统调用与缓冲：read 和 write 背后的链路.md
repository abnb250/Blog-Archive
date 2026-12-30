# 07 文件描述符、系统调用与缓冲：read 和 write 背后的链路

> 所属阶段：第一阶段 · 先打主干 ｜ 优先级：S ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

***

## 场景问题

你在 WSL 里写了个采集程序，每个数据点 `printf` 一行日志。程序被 `kill -9` 那晚，最后几十行不见了；改成 `write` 后好一点，可设备断电，连“早已写入”的末尾一截也没了。另一个现场：服务跑两天，`accept()` 开始返回 `Too many open files`，内存、线程、CPU 都正常，`lsof -p` 却拉出几千个 socket。

所以：`write` 的返回值承诺了什么？fd 是什么，`0/1/2` 谁定的？`dup2(fd, 1)` 为什么能让 `printf` 进文件？答案在三层表和页缓存里。

***

## 核心概念

### 系统调用：从用户态进内核

`write()` 通常是 glibc 的包装函数，真正执行的是内核。CPU 有特权级：内核态能执行特权指令、访问全部内存和硬件；用户态通过**系统调用**进入内核。x86-64 上 glibc 把调用号放进 `rax`、参数放进约定寄存器，执行 `syscall` 指令，内核按号分发到 `sys_write`。**一次系统调用是一次特权级切换，比普通函数调用贵得多。**

内核不信任用户指针：`write` 用 `copy_from_user` 把数据从用户缓冲区拷进内核，`read` 用 `copy_to_user` 拷回来，指针非法就返回 `-1`、`errno=EFAULT`。文件、管道、Socket 都是 `read`/`write`/`close`，背后是各自的 `file_operations`。

### 返回值：read 会短读，write 也会短写

```c
ssize_t read(int fd, void *buf, size_t count);
ssize_t write(int fd, const void *buf, size_t count);
```

返回 `-1` 表示失败，原因在 `errno`。`read` 返回 `>0` 是实际读到的字节数，**可能少于 `count`**（管道、终端、Socket 只给“当前有的”）；返回 `0` 是 EOF（文件末尾，或管道写端全关）；`-1` 常见 `EINTR`（信号打断，可重试）、`EAGAIN`（非阻塞且暂无数据，应等事件循环）、`EBADF`。`write` 同理：返回的是内核已接受的字节数，管道空间不足、非阻塞 Socket 发送缓冲满、写到一半出错都可能短写，**别假设一次 write 写完**。

实战中把写操作包成循环：遇到 `EINTR` 重试，累计已写字节数；非阻塞 fd 的 `EAGAIN` 要交还事件循环等可写，而不是原地空转。

### fd 是什么：fd 表的下标

**fd 是当前进程的文件描述符表的下标，一个非负整数。** `open()` 找最小可用下标放进去并返回；`read(fd, ...)` 用它找到内核里的打开文件描述。fd 只在进程内有效，进程退出时内核关闭其全部 fd。**`0/1/2` 是 shell/POSIX 约定**（标准输入、输出、错误），不是内核强制：`close(0)` 后下一次 `open` 很可能返回 0；`dup2` 可以把 1 改成指向文件；子进程继承父进程的 fd 表，`exec` 默认保留（除非 `O_CLOEXEC`/`FD_CLOEXEC`）——这正是重定向能带进新程序的原因。`FD_CLOEXEC` 属于 fd 表项，`O_APPEND`/`O_NONBLOCK` 属于打开文件描述，别混。

### 三层关系：fd 表 → 打开文件描述 → inode

- **fd 表**（每进程一份）：fd 下标 → 一份打开文件描述；表项还存 `FD_CLOEXEC`。
- **打开文件描述**（`struct file`，**每次 `open()` 一份**）：当前偏移 `offset`、文件状态标志、引用计数、`f_op`、指向 inode 的指针。所谓“打开文件表”就是这些对象，内核里并没有另一张全局大表。
- **inode**（每个文件一份）：权限、大小、时间戳、数据块/页缓存位置。目录项把文件名解析到 inode；删文件名只删目录项，最后一个引用释放才回收数据。

```text
fd 表（每进程一份）              打开文件描述（每次 open 一份，struct file）                 inode
  fd 0 ──────────────────────> tty 的描述（0/1/2 常共用；offset、状态标志、f_op）───────> tty 的 inode
  fd 1 ──────────────────────>
  fd 2 ──────────────────────>
  fd 3 ──────┐
  fd 4 ──────┴───────────────> demo.bin 的描述（dup 而来，共享 offset）────────────────> demo.bin 的 inode
```

| 操作 | 打开文件描述 | offset / 状态标志 |
|---|---|---|
| 两次 `open` 同一文件 | 各一份 | **独立** |
| `dup(fd)` / `dup2` | 与 fd 同一份 | **共享**（lseek 一个，另一个也变） |
| `fork()` | 继承，仍指向原描述 | **父子共享** |

### 缓冲：stdio → Page Cache → 设备

```text
代码 → stdio 用户态缓冲 → write() → 内核 Page Cache（脏页）→ 回写 → 设备 → 设备缓存
             ↑ fflush/exit/缓冲满       ↑ 拷进内核就返回       ↑ fsync 在这里等
```

**stdio 缓冲**：`printf` 先格式化进 `FILE *` 的缓冲区，等缓冲满、`fflush()`、`exit()`，或行缓冲遇到 `\n` 才调用 `write`。默认连终端行缓冲、重定向到文件/管道全缓冲（常见 4KB/8KB），`stderr` 无缓冲。所以 **`printf` 之后被 `kill -9`，最后一行可能根本没调用过 `write`；`exit()` 会 flush，`_exit()` 不会。**

**Page Cache**：对普通文件，`write()` 把数据拷进页缓存、标脏，然后返回——数据没到磁盘。后台回写线程按脏页比例、老化时间找时机写回（`vm.dirty_*` sysctl），内存压力下也会提前写。**这是 write 成功却可能丢数据的根源。**

**设备层**：`fsync(fd)` 等数据和元数据提交，并向设备发 flush 等确认；`fdatasync` 只保数据；`sync()` 同步全部；`O_SYNC` 每次写都同步。用于管道、Socket、终端时 `fsync` 返回 `EINVAL`。

几个边界：**write 成功 + 进程崩溃/kill -9 不丢**（脏页还在内核，其他进程立即可读）；**write 成功 + 断电/内核崩溃可能丢**；**fsync 返回 0 后掉电，按语义不丢**，除非设备谎报缓存。**WSL2 的 ext4 放在 VHDX 里由 Windows 宿主承载，fsync 只到虚拟磁盘一层；宿主缓存、异常关机仍可能丢数据，`/mnt/c` 共享挂载语义又不同——WSL 能演示机制，不能证明裸机断电持久性。**

### 重定向：shell 改了 fd 表的一格

`cmd > out.txt`：shell `fork` → `open("out.txt")` → `dup2(fd, 1)` → `close(fd)` → `execve(cmd)`。新程序仍写 fd 1，只是那一格已指向文件。`dup2(old, new)` 会先关掉已打开的 new，再让两者共享同一打开文件描述。`2>&1` 是“让 2 复制 1 **此刻**的目标”，从左到右生效：`cmd > out 2>&1` 都进文件，`cmd 2>&1 > out` 错误还在终端。**程序内 dup2 前要 `fflush(stdout)`**，否则缓冲里的旧内容会在之后 flush 到新文件。

### fd 泄漏：忘了一个 close

每次 `open`/`accept`/`pipe` 都占一个 fd 表项，数量受 `RLIMIT_NOFILE` 限制；耗尽后 `open`/`accept` 失败，`errno=EMFILE`（“Too many open files”），进程还活着、CPU 内存正常，服务却不再接新连接。常见来源：错误分支漏 close、fork 后继承不需要的 fd、异常路径没关。排查三件套：`/proc/<pid>/fd`（真实 fd，可能显示 `socket:[inode]`、`anon_inode:[eventpoll]`）、`lsof -p <pid>`（有类型有名字，但还列 cwd/txt/mem，数量对不上）、`/proc/<pid>/limits` 或 `ulimit -n`。修复靠每条路径 close 和 `O_CLOEXEC`，而不是只调大上限。

***

## 动手实验（WSL）

**目标**：用 `strace` 看到 `write` 与 `fsync` 是两个独立系统调用；用 `/proc/<pid>/fd` 和 `lsof -p` 看 fd 表；用 `dup2` 实现重定向。**环境**：WSL2 Ubuntu，普通用户即可，装工具要 sudo。实验目录放在 Linux 文件系统（如 `~/oslab`），不要放 `/mnt/c`。

```bash
sudo apt update
sudo apt install -y gcc strace lsof
mkdir -p ~/oslab && cd ~/oslab
```

> 以下输出均为**预期输出示例（因环境而异）**，路径、PID、耗时以你的终端为准；这里不声称命令在你机器上实际执行过。

### 实验一：strace 看 write 与 fsync

```c
/* write_demo.c：gcc -O2 -Wall -Wextra -o write_demo write_demo.c */
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <unistd.h>

#define BLOCK 4096
#define ROUNDS 16

int main(int argc, char **argv) {
    if (argc < 2) { fprintf(stderr, "usage: %s FILE [fsync]\n", argv[0]); return 1; }
    int sync_each = (argc > 2);
    int fd = open(argv[1], O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) { perror("open"); return 1; }
    char buf[BLOCK];
    memset(buf, 'A', sizeof buf);
    for (int i = 0; i < ROUNDS; i++) {
        ssize_t n = write(fd, buf, sizeof buf);
        if (n != (ssize_t)sizeof buf) { perror("write"); return 1; }  /* 演示从简 */
        if (sync_each && fsync(fd) < 0) { perror("fsync"); return 1; }
    }
    printf("fd=%d, rounds=%d, fsync=%s\n", fd, ROUNDS, sync_each ? "on" : "off");
    close(fd);
    return 0;
}
```

```bash
gcc -O2 -Wall -Wextra -o write_demo write_demo.c
strace -yy -e trace=write,fsync ./write_demo nofsync.bin
strace -yy -e trace=write,fsync ./write_demo withsync.bin fsync
```

预期（节选，字节数等因环境而异）：

```text
write(3</home/you/oslab/nofsync.bin>, "AAAA...", 4096) = 4096
...（共 16 次 write，没有 fsync）
write(1</dev/pts/0>, "fd=3, rounds=16, fsync=off\n", 27) = 27
# 第二遍带 fsync：
write(3</home/you/oslab/withsync.bin>, "AAAA...", 4096) = 4096
fsync(3</home/you/oslab/withsync.bin>) = 0
...（write 与 fsync 各 16 次）
```

**看到什么说明什么**：不带 `fsync` 时 16 次 `write` 后直接退出，没有任何 `fsync`；带上之后每块后面跟一次 `fsync`，`= 0` 表示它等到了设备确认（`-yy` 把裸 fd 解码成路径）。用 `time` 跑两版通常能看到带 `fsync` 更慢，但 WSL 上差距可能很小——持久化代价取决于存储层。

### 实验二：/proc/<pid>/fd 与 lsof -p

```bash
sleep 300 &
pid=$!
ls -l /proc/$pid/fd
lsof -p $pid
kill $pid
```

预期（节选）：

```text
0 -> /dev/pts/0      1 -> /dev/pts/0      2 -> /dev/pts/0
COMMAND  PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
sleep   1234 you  cwd    DIR   ...               /home/you/oslab
sleep   1234 you  txt    REG   ...               /usr/bin/sleep
sleep   1234 you    0u   CHR  136,0      0t0    0 /dev/pts/0
```

**看到什么说明什么**：`/proc/<pid>/fd` 是真实 fd 列表，条目是指向目标的符号链接，0/1/2 都指向继承来的终端。`lsof` 多出的 `cwd`、`txt`、`mem` 不是 fd，所以 `lsof -p | wc -l` 会比 fd 数大——**数 fd 用 `/proc/<pid>/fd`，查“这是什么”用 `lsof`**。在 shell 里 `exec 9> demo.txt` 后看 `/proc/$$/fd`，还能看到新加的 `9`（交互式 shell 本来的 255 等额外项不必奇怪）。

### 实验三：dup2 重定向 stdout

```c
/* dup_redirect.c：gcc -O2 -Wall -Wextra -o dup_redirect dup_redirect.c */
#include <fcntl.h>
#include <stdio.h>
#include <unistd.h>

int main(void) {
    int fd = open("stdout.log", O_WRONLY | O_CREAT | O_TRUNC, 0644);
    if (fd < 0) { perror("open"); return 1; }

    printf("[1] before dup2: terminal\n");
    fflush(stdout);                 /* 先把 stdio 缓冲倒到旧的 fd 1 */

    if (dup2(fd, STDOUT_FILENO) < 0) { perror("dup2"); return 1; }
    close(fd);                      /* fd 1 已指向同一描述，多余的 fd 可以关 */

    printf("[2] after dup2: stdout.log\n");
    printf("[3] exit() flushes this too\n");
    return 0;                       /* 正常退出，flush stdio 缓冲 */
}
```

```bash
gcc -O2 -Wall -Wextra -o dup_redirect dup_redirect.c
strace -e trace=openat,dup2,close,write ./dup_redirect
cat stdout.log
```

预期：终端上看到 `[1] ...`，`stdout.log` 里是 `[2]`、`[3]`；strace 里有这样的片段：

```text
openat(AT_FDCWD, "stdout.log", O_WRONLY|O_CREAT|O_TRUNC, 0644) = 3
write(1, "[1] before dup2: terminal\n", 28) = 28
dup2(3, 1) = 1
close(3) = 0
write(1, "[2] after dup2: stdout.log\n", 29) = 29
...
```

**看到什么说明什么**：`dup2(3, 1)` 把 fd 1 这一格改指向 `stdout.log`；`close(3)` 只关掉多余的那一格，fd 1 仍持有同一份打开文件描述。之后 `printf` 仍写 fd 1，只是 fd 1 已经代表文件。删掉 `fflush` 再试：如果 shell 把 stdout 重定向到了文件或管道（全缓冲），`[1]` 可能跟着 `[2]`、`[3]` 一起进 `stdout.log`。

**常见失败原因**：`strace`/`lsof` 找不到 → `apt install`；看不到 `printf` 的 `write` → stdio 到退出才 flush，可加 `fflush`；`fsync` 返回 `EINVAL` → fd 不是普通文件；`/proc/<pid>/fd` 打不开 → PID 写错或进程已退出；`/mnt/c` 下 `fsync` 异常或很慢 → 换到 `~/oslab`；dup 后第一行也进文件 → dup2 前没 `fflush(stdout)`。

***

## 开发启示

### 启示一：日志先丢在 stdio，再丢在 Page Cache

**现象**：进程 `kill -9` 后日志末尾少几行；改成 `write` 后，设备断电又会丢最后一批“写入成功”的记录。

**底层原因**：`printf` 进用户态 stdio 缓冲；重定向到文件时全缓冲，要等缓冲满或 `fflush`/`exit` 才调用 `write`，`kill -9` 不清理它。`write` 返回只表示数据已拷进内核 Page Cache 并标脏，回写由内核异步决定，之后的 I/O 错误也报告不了。两层缓冲，丢数据的位置不同。

**可操作动作与面试答法**：关键日志每行 `fflush`，或直接用 `write(2)`/`dprintf`；`fork()` 前 `fflush(NULL)`。在事务边界、确认应答前调用 `fsync`/`fdatasync` 并**检查返回值**；覆盖旧文件的可靠套路是“写临时文件 → fsync → rename → fsync 目录”，普通日志别盲目 `O_SYNC`。面试答法：**“write 成功不等于落盘，fsync 才是持久化屏障；进程崩溃不丢（脏页还在内核），断电或内核崩溃才可能丢；WSL 的 fsync 只到虚拟磁盘。”**

### 启示二：fd 泄漏要靠“数量 + 类型”定位，不要只会 `ulimit -n`

**现象**：服务运行数天后 `accept`/`open` 报 `Too many open files`，CPU、内存都正常，重启即好、过几天又犯。

**底层原因**：每个打开的 fd 占 fd 表一项，上限由 `RLIMIT_NOFILE` 决定。某条路径漏了 `close`（错误分支、fork 后继承、每请求新建连接），fd 单调增长，最终所有需要新 fd 的系统调用一起失败。

**可操作动作与面试答法**：先用 `cat /proc/<pid>/limits`、`ls -l /proc/<pid>/fd | wc -l`、`lsof -p <pid>` 看上限、总量和对象类型；隔一会儿再采一次找增长最快的类别，结合 `ss -tanp` 和代码的打开/关闭路径。修复优先于调参：所有分支 `close`，资源带 `O_CLOEXEC`。面试答法：**“泄漏查 `/proc/<pid>/fd` 与 `lsof -p`，最终回到代码补 close 和 CLOEXEC。”**

***

## 小结与下一篇预告

回到开头：`kill -9` 丢的最后几行，是还没离开 **stdio 缓冲**；`write` 成功后断电仍丢，是因为数据只在 **Page Cache**，要 `fsync` 才等到持久化确认（WSL 的 fsync 也只到虚拟磁盘）。fd 是进程 fd 表的下标，`0/1/2` 是 shell 约定；`dup2` 改了 fd 表一格，让两个 fd 共享打开文件描述；fd 泄漏用 `/proc/<pid>/fd` 与 `lsof -p` 查，根上是漏了 close。

下一篇 `08 IO 多路复用`：一个 `read` 能等到数据来，可一个进程手里有几百个 Socket 时该等哪一个？我们用 WSL 上的 TCP echo 服务，把阻塞、非阻塞、select、poll、epoll 放到一起，并弄明白 ET 为什么必须配非阻塞。

自测问题：

1）`read` 返回 0、`-1/EAGAIN`、以及读到的字节数小于请求数，分别意味着什么？

<details>
<summary>点击查看问题 1 答案</summary>

- **返回 0**：EOF（文件末尾，或管道写端全关），不是“暂时没数据”。
- **-1，errno 为 EAGAIN/EWOULDBLOCK**：非阻塞 fd 暂无数据，应交给事件循环；`EINTR` 可重试。
- **少于请求数**：正常短读；凑固定长度要循环读，并区分 EOF 和错误。

</details>

2）`write` 返回 4096 之后立刻 `kill -9` 进程，数据会丢吗？设备断电呢？

<details>
<summary>点击查看问题 2 答案</summary>

- **kill -9 不会丢**：数据已在内核 Page Cache（或 Socket 缓冲）并标脏，进程死亡不会带走脏页。
- **断电/内核崩溃可能丢**：脏页未回写就随内存丢失。关键点要 `fsync`/`fdatasync` 并检查返回值；成功后按语义已到设备（WSL 宿主缓存、设备谎报除外）。
- 数据若还停在 stdio 缓冲（没 flush），`kill -9` 就丢——那还没进内核。

</details>

3）`dup2(fd, 1)` 之后 `close(fd)`，`printf` 还能写进文件吗？两个 fd 共享什么、不共享什么？

<details>
<summary>点击查看问题 3 答案</summary>

**还能写。** fd 1 仍引用同一打开文件描述（引用计数不为 0），`close(fd)` 只去掉多余的一格。

共享：描述里的**偏移**和**文件状态标志**（`O_APPEND`、`O_NONBLOCK`）；不共享：每格自己的**描述符标志**（`FD_CLOEXEC`）。共享偏移，所以 `lseek` 会影响 fd 1。

</details>

4）`accept()` 突然报 `Too many open files`，内存和 CPU 都正常，你的排查顺序是什么？

<details>
<summary>点击查看问题 4 答案</summary>

1. `cat /proc/<pid>/limits` 或 `ulimit -n` 看上限。
2. `ls /proc/<pid>/fd | wc -l` 数总量；`lsof -p <pid>` 看哪类最多（大量 socket 通常没关）。
3. 连续采样看是否增长，对照线程数、连接池、最近改动。
4. `strace -p <pid>` 辅助定位漏 `close` 的地方；修错误分支、加 `O_CLOEXEC`。调大 limit 只续命。

</details>
