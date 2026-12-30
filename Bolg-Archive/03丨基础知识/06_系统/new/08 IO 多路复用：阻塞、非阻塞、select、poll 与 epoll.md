# 08 IO 多路复用：阻塞、非阻塞、select、poll 与 epoll

> 所属阶段：第一阶段 · 先打主干 ｜ 优先级：S ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

***

## 场景问题

你在 WSL 上写了个 TCP echo 服务：`accept()` 后直接 `read()` 一个连接、写回去。第一个客户端正常，第二个连上后却一直等不到回声——线程还阻塞在第一个连接的 `read` 上。改成“每连接一个线程”？几十个还行，到几百个就开始心疼栈内存和调度开销。

同事说：“用 epoll 啊，异步的，快。” 你又搜到：select 有 1024 限制、poll 没有、epoll 分 LT/ET、ET 必须配非阻塞、要循环读到 `EAGAIN`……**为什么一个线程能等很多个连接？“可读”是谁告诉你的？epoll 真是异步 I/O 吗？ET 为什么必须非阻塞？** 这篇把这些问题放回同一张图，并在 WSL 里写一个能编译运行的 epoll echo 服务。

***

## 核心概念

### 五种 I/O 模型：先分清“等数据”和“拷数据”

一次网络读有两幕：**① 等数据到达内核接收缓冲；② 把数据从内核拷到用户缓冲区。** 五种模型（Stevens 的经典分类）的差别就在谁在等：

```text
阻塞 I/O      [等数据：睡眠]                  → [拷贝：睡眠]
非阻塞 I/O    [反复问：EAGAIN，不睡]           → [拷贝：睡眠]
多路复用      [select/poll/epoll 等一批 fd]     → [拷贝：睡眠]
信号驱动      [等 SIGIO 通知]                  → [拷贝：睡眠]
异步 I/O      [等待 + 拷贝都由内核完成，完成后通知]
```

- **阻塞**：`read` 没数据就睡，直到数据来了再拷贝返回；一个线程被一个 fd 拴住。
- **非阻塞**：`read` 立刻返回，没数据是 `-1/EAGAIN`；有数据仍要拷完才返回。单独用就是空转，费 CPU。
- **多路复用**：让内核监视一批 fd，`select`/`poll`/`epoll_wait` 睡到至少一个就绪，再对就绪的 fd 调用 `read`/`write`。**就绪不等于数据到你手里，拷贝仍会阻塞。**
- **信号驱动**：`O_ASYNC` + `F_SETOWN`，数据到达时内核发 `SIGIO`，你在信号处理或后续 `read` 里取。麻烦，少用。
- **异步 I/O**：你发起读，内核完成等待与拷贝后再通知（POSIX AIO、io_uring）。**前四种都是同步 I/O。**

**常见误区**：“非阻塞”不等于“异步”。非阻塞说的是这次调用会不会马上返回；同步/异步说的是 I/O 的完成由谁负责、怎么通知。`epoll` 是同步 I/O 的多路复用：它只说“可读了”，`read` 仍是你自己调用、自己拷贝。

### select、poll、epoll：都在等就绪，代价不同

| | select | poll | epoll |
|---|---|---|---|
| 事件集合 | `fd_set` 位图 | `struct pollfd` 数组 | 内核红黑树 + 就绪链表 |
| 每次调用 | 重建集合并整份拷入、拷出 | 整份数组拷入、拷出 | 只拷回就绪事件 |
| fd 数量 | `FD_SETSIZE` 默认 1024（用户态常量，不是内核绝对限制） | 无固定上限，受 `RLIMIT_NOFILE` 约束 | 无固定上限，受 `RLIMIT_NOFILE`、`max_user_watches` 约束 |
| 单次等待 | O(n) 扫描全部 fd | O(n) 扫描全部 fd | O(就绪事件数) |
| 触发方式 | 只能 LT | 只能 LT | LT / ET / ONESHOT |
| 平台 | POSIX | POSIX | Linux 特有 |

`select` 用法是 `FD_ZERO` → `FD_SET` → `select(maxfd+1, &rfds, ...)` → 再用 `FD_ISSET` 逐个查，它还会改 `timeout`。`poll` 用 `events`/`revents`，没有 1024 限制，但每次仍要传整个数组、内核逐个检查。**“select 只能 1024”准确说是 glibc 的 `fd_set` 默认大小**；内核接口能接受更大的位图，只是没人这么写。

### epoll 的三个系统调用与内部直觉

```c
int epoll_create1(int flags);                                    /* flags 常传 EPOLL_CLOEXEC */
int epoll_ctl(int epfd, int op, int fd, struct epoll_event *ev); /* ADD / MOD / DEL，登记一次 */
int epoll_wait(int epfd, struct epoll_event *events, int maxevents, int timeout);
```

```c
struct epoll_event ev = {0};
ev.events = EPOLLIN;   /* 还有 EPOLLOUT、EPOLLET、EPOLLONESHOT、EPOLLRDHUP 等 */
ev.data.fd = fd;        /* 也可以放指针；epoll_wait 时原样还给你 */
epoll_ctl(epfd, EPOLL_CTL_ADD, fd, &ev);
```

内核的直觉：每个被监视的 fd 对应一个 `epitem`，挂在**红黑树**（兴趣列表，便于查找、修改、删除）上；协议层发现可读/可写时，把对应 `epitem` 挂进**就绪链表**。`epoll_wait` 只从就绪链表取事件拷给用户，不用每次扫描全部登记项。**epoll 省的是“每次等待都 O(n) 拷入拷出 + 扫描”，不是省掉 `read` 的拷贝，也不是永远比 select 快**——fd 少或几乎全部活跃时优势不明显，代码却更复杂。

`epoll_ctl` 的 `op` 是 `ADD`/`MOD`/`DEL`；`epoll_wait` 的 `timeout` 以毫秒计，`-1` 永久等、`0` 立即返回。fd 被 `close` 时通常会从 epoll 自动摘除，但显式 `DEL` 再 close 更稳妥，也能避免 fd 号复用后 `data.fd` 指错。

### LT 与 ET：水平触发和边沿触发

- **LT（level-triggered，默认）**：只要 fd 还可读，每次 `epoll_wait` 都报它；没读完下次再报。
- **ET（edge-triggered）**：只在状态**变化**时提醒一次。你只读走一半，剩下的一半不会凭空再触发事件，除非新数据又把状态推动一次。

于是 ET 的铁律：

1. **一直读到 `EAGAIN`**。监听 socket 就 `accept` 到 `EAGAIN`，连接就 `read` 到 `EAGAIN`；否则残留数据可能永远等不到下一次通知，连接看起来“卡死”。
2. **fd 必须非阻塞**。你要靠“读到最后返回 `-1/EAGAIN`”判断读干净了；若 fd 阻塞，读空之后再 `read` 就会睡在 `read` 里，整个事件循环被卡住。ET 不会帮你改非阻塞，它只是要求你这么做。
3. **写也要处理部分写**。非阻塞 `write` 可能只写一部分或 `EAGAIN`。有剩余就存进发送缓冲、按需注册 `EPOLLOUT`；没东西可写时不要长期挂着它（可写事件会频繁到来）。

LT 也建议用非阻塞 fd：若固定读 4096 字节而只到了 100 字节，阻塞 read 一样会睡。**非阻塞 + 循环读是两者共同要求，只是 ET 更“致命”。**

### Reactor：谁在等、谁在干活

```text
epoll_wait 返回就绪列表
   ├─ 监听 fd 可读 → accept 循环（到 EAGAIN）→ 新连接设非阻塞 → epoll_ctl ADD
   ├─ 连接 fd EPOLLIN → read 循环（到 EAGAIN）→ 回显 / 放入该连接发送缓冲
   ├─ 连接 fd EPOLLOUT → 继续写缓冲；写完就取消对 EPOLLOUT 的关注
   └─ EPOLLERR / EPOLLHUP → 清理缓冲、epoll_ctl DEL、close
```

“一个事件循环 + 非阻塞 I/O + 就绪回调”就是 **Reactor**：多路复用器负责等，分发器把事件交给 handler，handler 在同一个线程里完成拷贝和业务。它对应同步 I/O，不是 Proactor（完成后回调）。嵌入式 Linux 的网关、采集上报很常用；慢业务（长计算、同步磁盘写）别塞进回调，会堵住所有连接，可交给工作线程池。

***

## 动手实验（WSL）

**目标**：写一个非阻塞 TCP echo 服务，用 epoll 的 LT 和 ET 各跑一次；用 `strace` 看 `epoll_wait`、`accept` 和“读到 EAGAIN”；用 `/proc/<pid>/fd` 看 epoll fd。**环境**：WSL2 Ubuntu，`gcc`、`strace`；bash 自带 `/dev/tcp` 当客户端，不必装压测工具。

```bash
sudo apt install -y gcc strace
mkdir -p ~/oslab && cd ~/oslab
```

> 以下输出均为**预期输出示例（因环境而异）**，fd 编号、事件顺序以你的终端为准。

### 实验一：epoll echo 服务（LT / ET 可切换）

```c
/* echo_epoll.c：gcc -O2 -Wall -Wextra -o echo_epoll echo_epoll.c */
#define _GNU_SOURCE
#include <arpa/inet.h>
#include <errno.h>
#include <fcntl.h>
#include <stdio.h>
#include <string.h>
#include <sys/epoll.h>
#include <sys/socket.h>
#include <unistd.h>

#define MAXEV 64

static void nonblock(int fd) {
    fcntl(fd, F_SETFL, fcntl(fd, F_GETFL, 0) | O_NONBLOCK);
}

static void drop(int ep, int fd) {
    epoll_ctl(ep, EPOLL_CTL_DEL, fd, NULL);
    close(fd);
}

/* 把连接里能读到的数据都读出来并回显；返回 0 保留连接，-1 已关闭 */
static int echo(int ep, int fd) {
    char buf[4096];
    for (;;) {
        ssize_t n = read(fd, buf, sizeof buf);
        if (n == 0) { drop(ep, fd); return -1; }          /* 对端关闭 */
        if (n < 0) {
            if (errno == EINTR) continue;
            if (errno == EAGAIN || errno == EWOULDBLOCK) return 0;  /* 读干净了 */
            drop(ep, fd); return -1;
        }
        ssize_t off = 0;
        while (off < n) {                                /* write 也可能只写一部分 */
            ssize_t w = write(fd, buf + off, (size_t)(n - off));
            if (w > 0) { off += w; continue; }
            if (w < 0 && errno == EINTR) continue;
            drop(ep, fd); return -1;      /* 演示从简：发送缓冲满就断开 */
        }
    }
}

int main(int argc, char **argv) {
    int et = argc > 1 && strcmp(argv[1], "et") == 0;
    int ep = epoll_create1(EPOLL_CLOEXEC);
    int ls = socket(AF_INET, SOCK_STREAM, 0);
    int on = 1;
    setsockopt(ls, SOL_SOCKET, SO_REUSEADDR, &on, sizeof on);
    struct sockaddr_in a = {0};
    a.sin_family = AF_INET;
    a.sin_addr.s_addr = htonl(INADDR_LOOPBACK);        /* 只监听 127.0.0.1 */
    a.sin_port = htons(9000);
    if (ep < 0 || ls < 0 || bind(ls, (struct sockaddr *)&a, sizeof a) < 0
        || listen(ls, 128) < 0) { perror("init"); return 1; }
    nonblock(ls);

    struct epoll_event ev = {0};
    ev.events = EPOLLIN | (et ? EPOLLET : 0);
    ev.data.fd = ls;
    if (epoll_ctl(ep, EPOLL_CTL_ADD, ls, &ev) < 0) { perror("epoll_ctl"); return 1; }
    printf("epoll echo 127.0.0.1:9000, mode=%s\n", et ? "ET" : "LT");
    fflush(stdout);

    struct epoll_event es[MAXEV];
    for (;;) {
        int n = epoll_wait(ep, es, MAXEV, -1);
        if (n < 0) { if (errno == EINTR) continue; perror("epoll_wait"); break; }
        for (int i = 0; i < n; i++) {
            int fd = es[i].data.fd;
            if (fd == ls) {
                for (;;) {                               /* accept 也要到 EAGAIN */
                    int c = accept(ls, NULL, NULL);
                    if (c < 0) break;
                    nonblock(c);
                    struct epoll_event ce = {0};
                    ce.events = EPOLLIN | (et ? EPOLLET : 0);
                    ce.data.fd = c;
                    if (epoll_ctl(ep, EPOLL_CTL_ADD, c, &ce) < 0) close(c);
                }
            } else if (es[i].events & EPOLLIN) {
                echo(ep, fd);
            } else if (es[i].events & (EPOLLERR | EPOLLHUP)) {
                drop(ep, fd);
            }
        }
    }
    return 0;
}
```

```bash
gcc -O2 -Wall -Wextra -o echo_epoll echo_epoll.c
./echo_epoll          # LT 模式；ET 用 ./echo_epoll et
```

终端 B 用 bash 内置的 `/dev/tcp` 当客户端：

```bash
exec 3<>/dev/tcp/127.0.0.1/9000
printf 'hello\n' >&3
head -c 6 <&3; echo
exec 3>&-
```

预期终端 A 打印 `mode=LT`（或 `ET`），终端 B 回显 `hello`。**看到什么说明什么**：`epoll_wait` 报 `EPOLLIN` 后，`read` 拿 6 字节、`write` 写回，客户端才看到回声；小流量下 LT/ET 行为一样，差别在“读不干净时还报不报”。

### 实验二：strace 里看 ET 的“读到 EAGAIN”

终端 A：

```bash
strace -e trace=accept4,epoll_wait,read,write ./echo_epoll et
```

终端 B 重复客户端操作。终端 A 预期出现（节选）：

```text
epoll_wait(3, [{events=EPOLLIN, data={fd=4}}], 64, -1) = 1
accept4(4, NULL, NULL, ...) = 5
accept4(4, NULL, NULL, ...) = -1 EAGAIN (Resource temporarily unavailable)
epoll_wait(3, [{events=EPOLLIN, data={fd=5}}], 64, -1) = 1
read(5, "hello\n", 4096) = 6
write(5, "hello\n", 6) = 6
read(5, "", 4096) = -1 EAGAIN (Resource temporarily unavailable)
```

**看到什么说明什么**：监听 fd 4 可读后循环 `accept4` 到 `EAGAIN`；连接 fd 5 可读后循环 `read` 到 `EAGAIN` 才回到 `epoll_wait`。最后的 `EAGAIN` 不是错误，是“这一轮读完了”的收尾（glibc 可能显示为 `accept4`）。

**故意改坏来对照**：把 `echo()` 的 `for (;;)` 临时改成只读一次（如 `for (int once = 0; once < 1; once++)`），重新编译并以 `et` 运行，再一次性发 20KB——只回显前一部分，剩下的数据不会让 ET 再触发，也不报错；同样改法在 LT 下通常会被下一次 `epoll_wait` 补报。看完改回循环。

### 实验三：/proc/<pid>/fd 里看 epoll 与连接

```bash
./echo_epoll &
pid=$!
ls -l /proc/$pid/fd
```

预期（节选）：

```text
lrwx------ ... 3 -> anon_inode:[eventpoll]
lrwx------ ... 4 -> socket:[123456]
```

**看到什么说明什么**：fd 3 是 `epoll_create1` 返回的 epfd，它本身也占一个 fd；fd 4 是监听 socket；终端 B 连上后会再多一个 `socket:[...]`。**epoll 不减少 fd 数，每个连接照样占一个 fd**，省的是每次等待时扫描、拷贝全部 fd 的开销。`ulimit -n` 和 `grep 'open files' /proc/$pid/limits` 能看上限，epoll 同样受它约束。最后 `kill $pid`。

**常见失败原因**：`bind: Address already in use` → 旧进程没退，`ss -ltnp | grep 9000` 找到并结束；连接被拒 → 服务没起，或只监听了 127.0.0.1（本文只测本机回环）；ET 把 fd 设成阻塞 → 最后一次 read 睡死，strace 看不到 EAGAIN；只读一次 → 大包卡住；`Too many open files` → fd 上限或泄漏；`epoll_wait` 被信号打断返回 `EINTR` → 要 `continue`。

***

## 开发启示

### 启示一：单线程事件循环，把“等”交给内核，把“拷贝和业务”留给自己

**现象**：阻塞版服务只能服务一个连接；每连接一个线程，连接数一多就被线程栈、上下文切换压垮。

**底层原因**：阻塞 `read` 让线程与一个 fd 绑定，内核没法替你在多个 fd 之间做选择；epoll 把“等一批 fd 中谁就绪”变成一次系统调用，线程只在有事件时才工作，数据拷贝仍是同步的。

**可操作动作与面试答法**：连接 fd 全部设非阻塞，用 Reactor 单线程收发，维护每连接的读/写缓冲，慢业务交给工作线程池；`SIGPIPE` 要忽略或用 `MSG_NOSIGNAL`，否则对端关闭后 `write` 可能直接把进程干掉。面试答法：**“多路复用解决等待问题，不解决拷贝问题；epoll 是同步就绪通知，不是异步 I/O；连接多、活跃少时它省等待成本。”**

### 启示二：ET 不是“更快的开关”，LT 才是更安全的默认

**现象**：ET 模式小包测试一切正常，压一段大数据后连接“不回显了”，也没有报错。

**底层原因**：ET 只在状态变化时通知。一次事件里没把数据读到 `EAGAIN`，剩下的数据不会再触发事件；如果 fd 还是阻塞的，读到没有数据时又会睡在 `read` 里，事件循环就卡死。

**可操作动作与面试答法**：用 ET 就强制：fd 非阻塞；读循环、accept 循环都到 `EAGAIN`；写处理部分写，剩余数据缓存并按需挂 `EPOLLOUT`；多线程共享 epfd 时可考虑 `EPOLLONESHOT`，处理完用 `MOD` 重新启用。面试答法：**“LT 是只要就绪就报，ET 是变化才报、必须读到 EAGAIN；ET 必须非阻塞，是因为要靠 EAGAIN 判断读干净，否则会阻塞在最后一次 read 上。”** 也别忘了：epoll 不是异步、不是零拷贝，`read` 的拷贝仍由调用线程完成。

***

## 小结与下一篇预告

回到开头：阻塞版一个线程只能等一个 fd；epoll 让内核一次监视一批 fd，谁就绪就返回谁，所以一个线程能服务很多连接。但拷贝仍是同步的，**epoll 不是异步 I/O**；它省的是每次等待“全部 fd 拷入拷出 + 扫描”的 O(n) 开销。LT 只要就绪就报，ET 只在变化时报，所以 ET 必须用非阻塞 fd 并一直读到 `EAGAIN`，否则残留数据会让连接卡死。select 的 1024 来自用户态 `FD_SETSIZE`，poll/epoll 主要受 `RLIMIT_NOFILE` 约束。

下一篇 `09 虚拟内存`：每个进程都以为自己独占一大片地址空间。`fork()` 后父子变量地址相同、值却互不影响，`malloc` 一块大内存 RSS 却不涨，这是怎么回事？我们用 `/proc/<pid>/maps`、`smaps` 和 `mmap` 文件映射，把虚拟内存、按需加载和写时复制看清楚。

自测问题：

1）select、poll、epoll 的 fd 上限各由什么决定？为什么“select 最多 1024”不够准确？

<details>
<summary>点击查看问题 1 答案</summary>

select 用 `fd_set` 位图，glibc 的 `FD_SETSIZE` 默认 1024，按常规用法最多盯 1024 个 fd，且 fd 值要小于它；这是用户态数据结构大小，不是内核硬限制（内核接口能接受更大位图，只是极少用）。poll 没有固定数量上限，数组自己分配，受 `RLIMIT_NOFILE` 等约束，代价是每次扫描整个数组。epoll 受 `RLIMIT_NOFILE` 和 `fs.epoll.max_user_watches` 等约束，没有 1024 限制。

</details>

2）epoll 为什么快？它是异步 I/O 吗？

<details>
<summary>点击查看问题 2 答案</summary>

**快在等待阶段**：`epoll_ctl` 把 fd 登记进红黑树，数据到达时协议层把对应项挂到就绪链表；`epoll_wait` 只拷出就绪事件，不用每次拷入全部 fd 集合再 O(n) 扫描。

**不是异步 I/O**：epoll 只是就绪通知。得到 `EPOLLIN` 后，程序还要调用 `read`/`recv`，数据从内核缓冲区拷到用户缓冲区这一刻仍是同步的。异步 I/O 是内核完成等待和拷贝后再通知（如 io_uring）。

</details>

3）ET 模式下为什么必须用非阻塞 fd，并循环读到 `EAGAIN`？

<details>
<summary>点击查看问题 3 答案</summary>

ET 只在状态变化时通知。一次事件里没把数据读完，剩余数据不会自动再触发事件，连接会静止。非阻塞是为了能判断“读干净了”：循环 `read` 到返回 `-1/EAGAIN` 才能安心回到 `epoll_wait`。若 fd 阻塞，读空之后再 `read` 就会睡眠，整个事件循环卡在这个连接上。监听 socket 的 `accept` 同理要循环到 `EAGAIN`。LT 下没读完下次还会报，但阻塞 fd 仍可能卡在半包上，所以也建议非阻塞。

</details>

4）什么时候该关注 `EPOLLOUT`？多线程同时用 epoll 要注意什么？

<details>
<summary>点击查看问题 4 答案</summary>

非阻塞 `write` 可能只写一部分：把剩余数据存进该连接的发送缓冲、注册 `EPOLLOUT`，可写事件来了继续写，全部写完后**取消** `EPOLLOUT`；无数据可写时一直挂着它，几乎每次都会触发，白耗 CPU。

多线程共享同一个 epfd 时，同一个 fd 的事件可能被多个线程拿到。可用 `EPOLLONESHOT`，处理期间内核禁用该 fd，处理完用 `epoll_ctl(MOD)` 重新武装；也可每线程一个 epfd 并用 `EPOLLEXCLUSIVE` 分流。无论哪种，同一连接同一时刻只能有一个线程在读写。

</details>
