# 19 综合小项目：WSL 版虚拟传感器节点

> 所属阶段：第三阶段 · 最后复盘 ｜ 优先级：A（简历缺项目则升 S） ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

<br>

## 场景问题

***

校招面试里，面试官问：“你有没有做过 Linux 下的系统编程项目？”很多同学只能回答“课程设计写过一个学生管理系统”或者“跟着教程敲过一个 TCP echo server”。知识点你都会，但没有一个能讲清楚**线程、锁、环形缓冲区、文件 I/O、网络、信号退出**如何在一个程序里协作的载体。

更现实的是，你手上只有 WSL，没有开发板。能不能做一个**有嵌入式味道、但完全在 WSL 里跑通**的项目？

这一篇做一个“虚拟传感器节点”：一个线程每 100ms 模拟采集一次温度，把样本写入固定大小的环形缓冲区；主线程作为消费者，从缓冲区取出样本、做合法性校验、写本地日志，再通过 TCP 把合法的 JSON 行上报给本地接收端；按下 Ctrl-C 或收到 SIGTERM 时，程序能停止采集、排空队列、关闭文件与连接、回收线程后退出。

它没有真实传感器，但**数据采集、缓冲、消费、上报、退出这一整套用户态系统编程骨架是真的**。以后上真实开发板，只需要把“模拟采集线程”换成串口或 I2C 的读取函数，其余线程模型、环形缓冲、日志、上报、退出逻辑都可以保留——这就是它值得写进简历的原因。

<br>

## 核心概念

***

### 需求边界：先做小，再做对

| 模块 | 本项目做法 | 明确不做 |
| --- | --- | --- |
| 数据源 | 独立线程按 100ms 周期生成温度，`seq` 递增，每 31 个样本注入一个越界值 | 不接真实传感器、不读 `/dev/ttyUSB*` |
| 缓冲区 | 固定 64 个槽位的环形队列，互斥锁 + 条件变量，单生产者单消费者 | 不做无锁队列 |
| 消费与校验 | 主线程出队；温度超出 -40°C～125°C 判为 BAD，只记日志不上报 | 不做滤波算法 |
| 本地日志 | 写入 `sensor.log`，行缓冲/无缓冲写出 | 不要求掉电不丢日志（那要 `fsync`） |
| 上报 | 连 `127.0.0.1:19000`，按行发送 JSON；连不上就跳过上报并定时重连 | 不用 MQTT、不依赖第三方库 |
| 退出 | SIGINT/SIGTERM 置标志；生产者退出后标记完成；消费者排空队列、join 线程、资源回收 | 不处理 SIGKILL（不可捕获） |

项目只要一个 C 文件和几十行 Python 接收端，不引第三方 C 库；依赖只有 `gcc`、`pthread`、POSIX socket 和 `python3`，WSL2 默认就能开始。

### 整体架构

```text
                 +-------------------------------+
                 |       sensor_node 进程         |
                 |                               |
  [模拟采集线程]  |  sleep 100ms → 生成 sample     |
     每 100ms --->  lock → 入环形缓冲区 → signal |
                 |            │                  |
                 |            │ not_empty        |
                 |            v                  |
                 |  [主线程：消费者]               |
                 |   lock → 出队 → unlock          |
                 |        │                        |
                 |        ├─ 校验：越界 → 只写日志   |
                 |        ├─ 写 sensor.log (stdio) |
                 |        └─ send JSON 行 → TCP     |
                 +-------------------------------+
                                        │ 127.0.0.1:19000
                                        v
                              [recv_server.py 接收端]
```

**谁在什么时候持锁**：只在访问环形队列的 `head/tail/count` 时持锁；写文件、格式化 JSON、socket `send` 都在锁外做。如果把网络发送放在锁内，接收端一慢，采集线程就会被锁拖住，采样周期抖动甚至丢数据。

选主线程当消费者还有一个好处：信号处理最简单。信号“置停止标志”后，主线程总会在一次 `pthread_cond_timedwait` 超时（本实现最多 100ms）后醒来检查标志，不像阻塞在 `accept`/`read` 里的线程那样需要复杂的唤醒机制。

### 为什么用环形缓冲区，而不是 `malloc` 一个链表

- **固定内存、无热路径分配**：`struct ring` 里就 64 个样本的数组，程序启动时一次性确定，不在采集循环里 `malloc/free`，没有分配失败、碎片和不确定延迟的问题。这正是嵌入式最在意的“可预测性”。
- **天然 FIFO**：`head` 指向消费者要取的槽位，`tail` 指向生产者要写的槽位，取模回绕，`count` 记录当前元素个数；`count == 0` 是空，`count == CAP` 是满。
- **背压（backpressure）**：队列满时生产者不丢数据，而是等待 `not_full` 条件变量；消费者取走一个就 `signal` 一次。如果消费者长期不消费，缓冲区满本身就是在告诉生产者“下游跟不上”，这比无限分配更安全。若业务要求“绝不阻塞采集”，则要在满时选择丢最旧或丢最新并计数，这是另一种取舍，面试时能说出来很加分。
- **单生产者单消费者（SPSC）**：只有采集线程写 `tail`，只有主线程动 `head`，配合一把互斥锁就足够；不需要复杂的读写锁。真正的高性能场景可以进一步做成无锁 SPSC 环形缓冲区（原子下标 + 内存序），但本项目先用锁把正确性做对，不要一上来就追求无锁。

### 线程同步：两个条件变量，四个 while

环形缓冲区用两个条件变量分工：

- `not_empty`：消费者等它。条件 `count == 0 && !producer_done`。
- `not_full`：生产者等它。条件 `count == CAP && !g_stop`。

三个容易写错的点：

1. **条件变量必须配合互斥锁使用**，并且在 `while` 循环里判断条件，不能写成 `if`——被唤醒不代表条件一定满足，可能有虚假唤醒或其他抢占者。
2. **先改状态，再发信号**：生产者先完成入队、`count++`，再 `pthread_cond_signal(&not_empty)`；条件变量没有记忆，信号发给当前没有等待的线程不算累计。
3. **结束也要广播**：生产者退出前把 `producer_done` 设为 true 并 `pthread_cond_broadcast(&not_empty)`，否则消费者可能在队列空时永远等不到新数据。

这里生产者 `pthread_cond_timedwait` 的超时设成 100ms，不是靠超时来保证正确性，而是为了定期检查 `g_stop`：信号处理函数里不能安全地拿锁、不能调用 `pthread_cond_broadcast`，所以用“小超时 + 循环检查标志”实现简单可靠的退出。

### 为什么信号处理函数只能“置标志”

POSIX 只保证极少数函数是 async-signal-safe；`printf`、`malloc`、`pthread_mutex_lock`、`fopen` 等都不在其中。信号可能打断主线程正在执行的 `malloc` 或 `fprintf`，在 handler 里再调用它们可能死锁或破坏堆状态。

所以我们的 `on_signal` 只做一件事：

```c
static volatile sig_atomic_t g_stop = 0;
static void on_signal(int signo) { (void)signo; g_stop = 1; }
```

`volatile sig_atomic_t` 保证异步信号访问的可见性；它不能替代原子操作和锁，这里只有一个写者和有意的轮询读取，够用。更工程化的做法还有 `signalfd`、`sigwait` 专用信号线程或 self-pipe，把信号变成普通事件，本项目不展开。

### 日志与 Page Cache：`fflush` 不等于掉电不丢

`setvbuf(logf, NULL, _IONBF, 0)` 让 `fprintf` 不带用户态缓冲，每次调用直接走 `write` 进入内核的页缓存。它比 `_IOFBF` 更容易及时看到，但**仍然不等于写到了闪存/磁盘**；要保证掉电持久必须调用 `fsync(fileno(logf))`。嵌入式里频繁 `fsync` 会磨 Flash 且延迟抖动大，通常采用批量刷盘、环形日志、日志系统接管等策略。面试问“日志丢数据怎么办”时，要能区分用户缓冲、内核页缓存和真正落盘三层。

<br>

## 动手实验（WSL）

***

### 实验目标与目录

- 目标：跑通“采集 → 环形缓冲 → 校验 → 日志 → TCP 上报 → 优雅退出”，并做断线重连、异常样本过滤、ASan/valgrind/gdb 检查与一次短时拷机。
- 目录：

```bash
mkdir -p ~/sensor-node
cd ~/sensor-node
python3 --version
gcc --version | head -1
```

全部命令在 WSL2 Ubuntu 的 ext4 主目录（`~/`）下执行，不要在 `/mnt/c` 下编译运行。

### 步骤一：写接收端并启动

`recv_server.py`（纯标准库，只需 `python3`）：

```python
#!/usr/bin/env python3
import json
import socket

HOST, PORT = "127.0.0.1", 19000

srv = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
srv.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
srv.bind((HOST, PORT))
srv.listen(1)
print(f"[receiver] listening on {HOST}:{PORT}", flush=True)

while True:
    conn, addr = srv.accept()
    print(f"[receiver] connected {addr}", flush=True)
    buf = b""
    try:
        while True:
            chunk = conn.recv(4096)
            if not chunk:
                break
            buf += chunk
            while b"\n" in buf:
                line, buf = buf.split(b"\n", 1)
                if not line:
                    continue
                msg = json.loads(line)
                print(f"seq={msg['seq']:4d} temp={msg['temp_mc'] / 1000:.2f} C", flush=True)
    except (ConnectionResetError, BrokenPipeError, json.JSONDecodeError) as e:
        print(f"[receiver] connection error: {e}", flush=True)
    finally:
        conn.close()
        print("[receiver] client disconnected, waiting for reconnect...", flush=True)
```

终端 A 运行：

```bash
cd ~/sensor-node
python3 recv_server.py
```

预期看到 `[receiver] listening on 127.0.0.1:19000`，然后等节点连接。

### 步骤二：写节点 `sensor_node.c`

把下面完整代码保存为 `~/sensor-node/sensor_node.c`：

```c
#define _GNU_SOURCE
#include <arpa/inet.h>
#include <errno.h>
#include <netdb.h>
#include <pthread.h>
#include <signal.h>
#include <stdbool.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/socket.h>
#include <sys/types.h>
#include <time.h>
#include <unistd.h>

#define RING_CAP 64
#define SAMPLE_PERIOD_MS 100
#define TEMP_MIN_MC (-40000)     /* -40.000 C */
#define TEMP_MAX_MC 125000       /* 125.000 C */

struct sample {
    uint32_t seq;
    int32_t temp_mc;             /* 毫摄氏度 */
};

struct ring {
    struct sample buf[RING_CAP];
    size_t head, tail, count;
    bool producer_done;
    pthread_mutex_t mu;
    pthread_cond_t not_empty;
    pthread_cond_t not_full;
};

static volatile sig_atomic_t g_stop = 0;

static void on_signal(int signo)
{
    (void)signo;
    g_stop = 1;
}

static void deadline_in_ms(struct timespec *ts, long ms)
{
    clock_gettime(CLOCK_REALTIME, ts);
    ts->tv_sec += ms / 1000;
    ts->tv_nsec += (ms % 1000) * 1000000L;
    if (ts->tv_nsec >= 1000000000L) {
        ts->tv_sec++;
        ts->tv_nsec -= 1000000000L;
    }
}

static int ring_init(struct ring *r)
{
    memset(r, 0, sizeof(*r));
    if (pthread_mutex_init(&r->mu, NULL) != 0)
        return -1;
    if (pthread_cond_init(&r->not_empty, NULL) != 0)
        return -1;
    if (pthread_cond_init(&r->not_full, NULL) != 0)
        return -1;
    return 0;
}

static void *sensor_thread(void *arg)
{
    struct ring *r = arg;
    uint32_t seq = 1;

    while (!g_stop) {
        /* 用纳秒级睡眠模拟 100ms 采样周期；被信号打断时检查 g_stop */
        struct timespec req = { .tv_sec = 0,
                                .tv_nsec = SAMPLE_PERIOD_MS * 1000000L };
        while (nanosleep(&req, &req) == -1 && errno == EINTR && !g_stop) {
            /* 继续剩余时间；若 g_stop 置位则外层循环退出 */
        }
        if (g_stop)
            break;

        struct sample s;
        s.seq = seq;
        /* 10.00 C 到 39.75 C 的三角波，方便在日志里看懂 */
        s.temp_mc = 25000 + ((int32_t)(seq % 120) - 60) * 250;
        if (seq % 31 == 0)
            s.temp_mc = 200000;       /* 故意注入越界样本，验证过滤 */
        seq++;

        pthread_mutex_lock(&r->mu);
        while (r->count == RING_CAP && !g_stop) {
            struct timespec dl;
            deadline_in_ms(&dl, 100);
            pthread_cond_timedwait(&r->not_full, &r->mu, &dl);
        }
        if (g_stop) {
            pthread_mutex_unlock(&r->mu);
            break;
        }
        r->buf[r->tail] = s;
        r->tail = (r->tail + 1) % RING_CAP;
        r->count++;
        pthread_cond_signal(&r->not_empty);
        pthread_mutex_unlock(&r->mu);
    }

    pthread_mutex_lock(&r->mu);
    r->producer_done = true;
    pthread_cond_broadcast(&r->not_empty);
    pthread_mutex_unlock(&r->mu);
    return NULL;
}

static int try_connect(const char *host, const char *port)
{
    struct addrinfo hints, *res = NULL, *ai;
    memset(&hints, 0, sizeof(hints));
    hints.ai_family = AF_UNSPEC;
    hints.ai_socktype = SOCK_STREAM;

    if (getaddrinfo(host, port, &hints, &res) != 0)
        return -1;

    int fd = -1;
    for (ai = res; ai != NULL; ai = ai->ai_next) {
        fd = socket(ai->ai_family, ai->ai_socktype, ai->ai_protocol);
        if (fd < 0)
            continue;
        if (connect(fd, ai->ai_addr, ai->ai_addrlen) == 0)
            break;
        close(fd);
        fd = -1;
    }
    freeaddrinfo(res);
    return fd;
}

static int send_all(int fd, const char *buf, size_t len)
{
    while (len > 0) {
        ssize_t n = send(fd, buf, len, MSG_NOSIGNAL);
        if (n < 0) {
            if (errno == EINTR) {
                if (g_stop)
                    return -1;
                continue;
            }
            return -1;
        }
        if (n == 0)
            return -1;
        buf += n;
        len -= (size_t)n;
    }
    return 0;
}

int main(int argc, char **argv)
{
    const char *host = (argc > 1) ? argv[1] : "127.0.0.1";
    const char *port = (argc > 2) ? argv[2] : "19000";

    struct sigaction sa;
    memset(&sa, 0, sizeof(sa));
    sa.sa_handler = on_signal;
    sigemptyset(&sa.sa_mask);
    sigaction(SIGINT, &sa, NULL);
    sigaction(SIGTERM, &sa, NULL);
    signal(SIGPIPE, SIG_IGN);

    struct ring r;
    if (ring_init(&r) != 0) {
        fprintf(stderr, "ring_init failed\n");
        return 1;
    }

    FILE *logf = fopen("sensor.log", "w");
    if (!logf) {
        perror("fopen sensor.log");
        return 1;
    }
    setvbuf(logf, NULL, _IONBF, 0);

    pthread_t th;
    if (pthread_create(&th, NULL, sensor_thread, &r) != 0) {
        fprintf(stderr, "pthread_create failed\n");
        fclose(logf);
        return 1;
    }

    int fd = -1;
    time_t next_retry = 0;
    unsigned long valid = 0, invalid = 0, sent = 0;

    for (;;) {
        pthread_mutex_lock(&r.mu);
        while (r.count == 0 && !r.producer_done) {
            struct timespec dl;
            deadline_in_ms(&dl, 100);
            pthread_cond_timedwait(&r.not_empty, &r.mu, &dl);
        }
        if (r.count == 0 && r.producer_done) {
            pthread_mutex_unlock(&r.mu);
            break;
        }
        struct sample s = r.buf[r.head];
        r.head = (r.head + 1) % RING_CAP;
        r.count--;
        pthread_cond_signal(&r.not_full);
        pthread_mutex_unlock(&r.mu);

        bool ok = (s.temp_mc >= TEMP_MIN_MC && s.temp_mc <= TEMP_MAX_MC);
        fprintf(logf, "ts=%ld seq=%u temp_mc=%d %s\n",
                (long)time(NULL), s.seq, s.temp_mc, ok ? "OK" : "BAD");
        if (!ok) {
            invalid++;
            continue;
        }
        valid++;

        if (fd < 0) {
            time_t now = time(NULL);
            if (now >= next_retry) {
                fd = try_connect(host, port);
                if (fd < 0)
                    next_retry = now + 1;
                else
                    fprintf(stderr, "[node] connected %s:%s\n", host, port);
            }
        }
        if (fd >= 0) {
            char msg[128];
            int n = snprintf(msg, sizeof(msg),
                             "{\"seq\":%u,\"temp_mc\":%d}\n",
                             s.seq, s.temp_mc);
            if (n < 0 || n >= (int)sizeof(msg) ||
                send_all(fd, msg, (size_t)n) != 0) {
                fprintf(stderr, "[node] send failed, will reconnect\n");
                close(fd);
                fd = -1;
                next_retry = time(NULL) + 1;
            } else {
                sent++;
            }
        }
    }

    pthread_join(th, NULL);
    if (fd >= 0)
        close(fd);
    fclose(logf);
    pthread_cond_destroy(&r.not_empty);
    pthread_cond_destroy(&r.not_full);
    pthread_mutex_destroy(&r.mu);

    fprintf(stderr,
            "[node] stopped: valid=%lu invalid=%lu sent=%lu log=sensor.log\n",
            valid, invalid, sent);
    return 0;
}
```

### 步骤三：编译、运行、优雅退出

```bash
cd ~/sensor-node
gcc -O2 -g -Wall -Wextra -pthread sensor_node.c -o sensor_node
./sensor_node 127.0.0.1 19000
```

**预期现象**：终端 B 打印 `[node] connected 127.0.0.1:19000`；终端 A 每 100ms 出现一行，类似：

```text
seq=   1 temp=10.25 C
seq=   2 temp=10.50 C
...
seq=  30 temp=17.50 C
seq=  32 temp=18.00 C
```

第 31 个样本被注入为 `200000`（200°C），超出 `[TEMP_MIN_MC, TEMP_MAX_MC]`，不会出现在接收端，只会在日志里看到 `BAD`。终端 B 按 `Ctrl-C`（发 SIGINT），预期：

```text
^C[node] stopped: valid=... invalid=... sent=... log=sensor.log
```

此时 A 端显示 `client disconnected, waiting for reconnect...`。检查日志：

```bash
wc -l sensor.log
head -3 sensor.log
grep -c ' BAD$' sensor.log
tail -3 sensor.log
```

**看到什么说明什么**：接收端样本的 `seq` 在 31、62……处跳号，是因为坏样本在消费者侧被过滤并且没有上报；日志里仍保留 BAD 行，便于事后排查。退出时 `stopped` 汇总行说明生产者已经停止并被 `join`，`sent` 与接收端收到的行数应大致对应（受断线影响可能略少）。

**常见失败原因**：

1. `undefined reference to pthread_create`：编译漏了 `-pthread`。
2. `bind` 报 `Address already in use`：上一次接收端没关；`ss -ltnp | grep 19000` 找到进程结束，或换端口并同步改节点参数和接收端常量。
3. 改了端口只改了一边 → 节点一直重连不上，接收端一直 `listening`。
4. `sensor.log` 权限不足：确认当前目录可写、不是误在只读目录。
5. 退出不干净：确认是 `Ctrl-C` 给前台节点，不是关掉整个 WSL 终端。

### 步骤四：断线重连与异常过滤

1. 在节点运行时，到终端 A 按 `Ctrl-C` 结束接收端，等 2～3 秒再运行 `python3 recv_server.py`。节点会在发送失败后关闭旧连接，每秒尝试重连，恢复后继续上报；期间采集不停止，日志继续写。
2. 用 `grep ' BAD$' sensor.log | head` 验证越界样本被记录但没有出现在接收端输出。
3. 可用 `timeout -s INT 12 ./sensor_node 127.0.0.1 19000` 做一个 12 秒的自动化运行，避免忘记 `Ctrl-C`。`timeout` 发送的正是 SIGINT，程序应打印汇总并退出。

### 步骤五：用工具查一次问题，再做长稳

**ASan/UBSan**（内存越界、未定义行为）：

```bash
gcc -O1 -g -fsanitize=address,undefined -fno-omit-frame-pointer \
    -Wall -Wextra -pthread sensor_node.c -o sensor_node_asan
timeout -s INT 12 ./sensor_node_asan 127.0.0.1 19000
```

没有 `ERROR: AddressSanitizer` 或 `runtime error:` 输出为正常；看不懂报告时先看第一行错误类型和最靠近你的业务代码的栈帧。

**valgrind**（如果未安装：`sudo apt install -y valgrind`）：

```bash
timeout -s INT 12 valgrind --leak-check=full --error-exitcode=1 \
    ./sensor_node 127.0.0.1 19000
echo "exit=$?"
```

注意 `timeout` 的退出码和 valgrind 的 `--error-exitcode` 可能叠加，别只看 `echo`；重点看结尾的 `definitely lost`、`indirectly lost`、`ERROR SUMMARY`。这个项目的主线程在正常退出路径做了 `fclose`、关闭 socket、`pthread_join` 和 destroy，预期退出时没有明显的 definitely lost。若被 SIGKILL 杀掉，任何清理代码都没机会运行，不能据此判泄漏。

**gdb 观察线程**：

```bash
gdb -q ./sensor_node
(gdb) run 127.0.0.1 19000
# 等几秒后按 Ctrl-C 让 gdb 暂停程序
(gdb) info threads
(gdb) thread apply all bt
(gdb) quit
```

`info threads` 能看到采集线程和主线程；`thread apply all bt` 能看出主线程停在 `pthread_cond_timedwait`/`send`，采集线程停在 `nanosleep` 或条件等待。这就是面试被问“gdb 怎么调多线程”的具体回答。

**短稳测试**：接收端输出重定向到文件，节点运行 5 分钟：

```bash
# 终端 A
python3 recv_server.py > recv.out 2>&1

# 终端 B
timeout -s INT 300 ./sensor_node 127.0.0.1 19000
```

结束后可统计 `grep -c '^seq=' recv.out`、`wc -l sensor.log`，再检查 `stopped: valid=... invalid=... sent=...` 是否前后一致；也可以另开终端观察 `ps -o pid,rss,vsz,cmd -C sensor_node` 的 RSS 是否稳定。

<br>

## 开发启示

***

### 启示一：面试讲项目用“问题—设计—取舍—验证”四步，不要背代码

**现象**：项目做了，面试时三句话说完“我写了多线程和 socket 就没了”，面试官只能问“用了什么锁”。

**底层原因**：面试官想听的是你怎样拆分问题、为什么做工程选型、遇到问题如何验证，而不是函数列表。

**可操作动作 / 面试答法**：先给 20 秒简介，再按四步展开：

1. **问题与约束**：只有 WSL、无板卡；模拟一个周期采样的传感器节点；要求采集不被网络阻塞、固定内存、可优雅退出。
2. **设计与数据流**：采集线程 → 固定 64 槽环形缓冲区 → 主线程校验/写日志/TCP 上报；锁只保护队列下标。
3. **取舍**：有界队列会反压，适合“采样不能丢”的场合；若要求实时性可改丢旧策略；单生产者单消费者，锁实现优先保证正确；日志 `_IONBF` 但不保证掉电不丢。
4. **验证**：注入越界样本验证过滤；干掉接收端验证重连；ASan/valgrind/gdb 检查；短稳运行后对比收发统计。最后说上板后的替换点：`sensor_thread` 换成串口/I2C 采集，其他不变。

### 启示二：异常路径和退出路径，比“功能跑通”更能体现系统功底

**现象**：程序一开始正常，但按 Ctrl-C 偶尔卡住、接收端断开后还在疯狂打印发送失败，甚至要 `kill -9`；面试官追问“怎么优雅退出”时答不出。

**底层原因**：信号可能打断任意系统调用；只靠 `signal` 设置标志后，阻塞等待的线程不会自动醒来；关闭 fd 时还要考虑其他线程或阻塞的 `send`；SIGPIPE 默认会杀掉进程。

**可操作动作 / 面试答法**：本项目的退出协议是 `g_stop → 生产者结束并置 producer_done → 唤醒消费者 → 排空队列 → join → 关 fd/日志/销毁同步对象`；等待用带超时的条件变量定期检查标志，信号处理里只赋值；发送用 `MSG_NOSIGNAL` 并忽略 SIGPIPE；KILL 不可捕获所以不能作为优雅退出手段。面试时可以补一句：工程中更规范的是 `signalfd`/`sigwait` 或事件循环统一处理，本项目的轮询超时是为简洁可控做的折中。

### 启示三：能用工具证明问题，而不是“我觉得没问题”

**现象**：程序运行几十秒没崩，就认为内存管理没问题；结果压测后 RSS 一直涨，或线程竞争导致偶发数据错乱。

**底层原因**：内存泄漏、越界写、竞态不会在短时间必现；`printf` 调试破坏时序、改变并发行为。ASan/valgrind 能看到非法读写与泄漏；TSan 能发现部分数据竞争；日志与计数能在长时间运行中暴露不一致。

**可操作动作 / 面试答法**：先写可复现的测试（注入坏样本、断网、Ctrl-C），再用 ASan/UBSan 快速验证内存，用 valgrind 查泄漏，用 gdb 查看线程阻塞点，对比退出时的 `valid/invalid/sent` 与日志/接收端行数。面试答“怎么保证多线程程序正确”时，用 `-fsanitize=thread`（TSan）检查竞争或锁顺序设计，比只说“我加了 mutex”更有说服力。

### 面试追问陷阱：有界队列满了怎么办？可以用无锁吗？

**答法**：先问业务取舍——采样要求不丢就阻塞或降速，允许丢就覆盖最旧并计数，不能一声不吭地 `malloc` 扩张；阻塞生产者会让采样周期抖动，需要评估最大延迟和队列容量。无锁 SPSC 队列在高性能场景确实可行，但需要原子操作、正确的内存序和缓存行对齐，也仍然要处理满/空策略；校招项目里用互斥锁 + 条件变量保证正确性并解释瓶颈，比堆一个自己没把握的无锁队列更可信。后续优化方向是把网络发送改成 `epoll` 事件循环或独立上报线程，避免消费者被 TCP 阻塞。

<br>

## 小结与下一篇预告

***

开头的问题有了答案：这个项目不需要真板，靠 WSL 就能完整跑通“模拟采集线程 → 固定环形缓冲 → 主线程校验/日志/TCP 上报 → 信号优雅退出”；它把线程同步、条件变量、生产者-消费者、文件描述符、信号、socket 和调试工具放进了一个可讲 15 分钟的真实载体。面试时不要只背代码，用“问题—设计—取舍—验证”结构讲，把断线重连、坏样本过滤和优雅退出当作你的亮点。

下一篇是最后一篇：[20 高频追问与自测：知识地图与查漏清单](<20 高频追问与自测：知识地图与查漏清单.md>)。学完这篇，你可以用项目里的问题当作模拟面试来练：为什么用环形缓冲、什么时候满、信号里为什么只置标志、怎么用工具查内存问题。

自测问题：

1）为什么让采集线程只往环形缓冲区写，而把 TCP 发送放在主线程？如果网络发送很慢会发生什么？

<details>
<summary>点击查看问题 1 答案</summary>

为了让采样周期与网络抖动解耦。采集线程只做固定时间预算的本地操作（生成、加锁、入队），不会被 `connect/send` 阻塞；慢网络时消费者发送耗时增加，队列逐渐变满，生产者会在 `not_full` 上等待，形成背压，采样周期抖动甚至暂停。若业务不能接受，就增大缓冲、异步发送或采用有界丢弃策略并统计丢弃数，不能无界扩容。

</details>

<br>

2）信号处理函数为什么只设置 `g_stop`，不直接 `pthread_cond_broadcast` 或 `printf`？

<details>
<summary>点击查看问题 2 答案</summary>

POSIX 只保证极少数函数 async-signal-safe，`printf`、`malloc`、`pthread_mutex_lock`、`pthread_cond_broadcast` 都不保证可重入/信号安全。信号可能打断主线程正在执行的这些函数，导致死锁或堆损坏。所以 handler 只做异步信号安全的 `volatile sig_atomic_t` 赋值；工作线程通过带超时的等待定期检查标志，走正常的退出流程。工程上亦可用 `signalfd`/`sigwait`/self-pipe 把信号当普通事件处理。

</details>

<br>

3）日志用了 `_IONBF` 或 `fflush`，断电后日志就一定还在吗？

<details>
<summary>点击查看问题 3 答案</summary>

不一定。`_IONBF`/`fflush` 只把用户态 stdio 缓冲交给内核，数据进入内核页缓存；真正落盘需要文件系统按策略回写或调用 `fsync(fdatasync)`。`fsync` 能提高持久性保证但开销大且增加延迟，在 Flash 上还会带来磨损。需要掉电关键日志时，要设计批量同步和可恢复日志格式，并接受性能成本。

</details>

<br>

4）如果把你这个项目迁移到真实嵌入式 Linux 板上，需要改哪些地方？

<details>
<summary>点击查看问题 4 答案</summary>

WSL 上的代码大部分保持不变：线程、环形缓冲区、校验、日志、signal/socket 都是 POSIX 接口。把 `sensor_thread` 中的模拟温度生成替换为串口/I2C/ADC 读取（如打开设备/设置 termios、`poll`、`read`，读取失败要重试）；网络地址/端口改成配置；用合适的交叉工具链编译，处理板端动态库与 rootfs；把日志落盘、`fsync` 策略、看门狗、电源与存储寿命纳入设计。无板时先在 WSL 保留这套模拟数据源做逻辑回归，硬件只替换数据源和平台配置。

</details>

<br>
