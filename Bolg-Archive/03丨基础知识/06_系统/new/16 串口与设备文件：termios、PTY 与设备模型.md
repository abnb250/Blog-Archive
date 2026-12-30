# 16 串口与设备文件：termios、PTY 与设备模型

> 所属阶段：第二阶段 · 快速补漏 ｜ 优先级：A ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

## 场景问题

你写了一个 UART 传感器解析程序：第一字节是帧头，后面是长度、命令和校验。板子不在手边，你在 WSL 里用 `socat` 建了一对 PTY，让“对端”接进来。代码照着网上抄：打开设备，`read`，解析。

结果很诡异：`read` 迟迟不返回；返回了又要等到换行，帧头 `0xAA` 还可能被当控制字符吃掉；改成 `O_NONBLOCK` 又立刻得到 `-1/EAGAIN`。**这不是串口“不稳定”，是 tty 行规程和 termios 在起作用。** WSL 没有物理 UART，但 **PTY 经过同一套 tty/termios 软件栈**；GPIO、I2C、SPI 只做面试速记。

## 核心概念

### “一切皆文件”，不等于“都走磁盘”

`open` 得到 fd，后续操作通过 VFS 找到 `struct file` 和操作表。**设备可以是文件，却没有普通文件“一段数据块”的语义**：串口 `read` 从接收队列取字节，`ioctl` 是配置或查询。

| 类型 | 典型例子 | 访问方式与关键区别 |
|---|---|---|
| 字符设备 `c` | `/dev/ttyS0`、`/dev/pts/N`、`/dev/null` | 走驱动的字符操作，可能是流或消息；**不经过块层和 Page Cache 整块缓冲，但可以有队列和缓存** |
| 块设备 `b` | 磁盘、分区等 | 固定大小的块，经块层和 Page Cache，供文件系统随机寻址、合并和调度 |

`/dev/null` 是字符设备却不存数据，`/dev/ttyS0` 也不等于“确实连着真串口”。**字符/块按内核访问模型划分，不按快慢或硬件形态划分。**

### 设备号、devtmpfs、/sys 与 /proc

`ls -l /dev/tty /dev/ptmx` 中权限后的 `5, 0`、`136, 0` 是主、次设备号。**major 选“哪类驱动”，minor 选“这类里的哪个实例”**；号段看 `/proc/devices`，不必背数字。驱动注册设备后，devtmpfs 配合 udev 创建节点；容器或精简系统的 `/dev` 可能靠 `mknod` 或只读挂载，**“驱动在”与“节点在”是两回事**，创节点通常还需权限。

| 位置 | 能看到什么 | 用来查什么 |
|---|---|---|
| `/dev` | 供应用 open 的设备节点 | 类型、权限、主次设备号；`/dev/pts/N` 是 tty 从端 |
| `/sys` | 内核对象模型：设备/驱动的属性和拓扑，常一文件一值 | `/sys/class/tty/...` 看设备归属，读属性做查询或开关 |
| `/proc` | 进程信息与内核运行状态 | 看 `/proc/devices`、`/proc/tty/drivers`、`/proc/interrupts` |

**它们都是内核按需生成的伪文件系统，不是普通磁盘目录。** `/sys` 的属性并非都能写，先看权限和文档。

### 驱动边界：用户态不能直接碰寄存器

一次串口读的大致路径：

```text
应用 read / ioctl / poll
  → 系统调用进入内核 → VFS 找到 file->f_op
  → tty 核心与行规程：canonical、回显、信号、接收队列、唤醒条件
  → UART 驱动：控制器寄存器、FIFO、中断、DMA、超时
  → tty 按规则交付数据，最终 copy_to_user 到你的缓冲区
```

驱动初始化硬件、读写寄存器、注册中断、做 DMA 映射、处理并发和错误，并对接上层。用户态的门只有系统调用：`read/write`、`ioctl`、`poll/epoll`、sysfs 属性。**`ioctl` 不是“从用户态直接执行内核代码”**：请求码由驱动检查，用户指针经 `copy_from_user/copy_to_user` 搬运，结构体布局与命令号属于 ABI；`tcgetattr/tcsetattr` 通常就是 `TCGETS/TCSETS` 这类 ioctl。

### termios：终端不是“透明的字节管”

`struct termios` 按职责记：`c_iflag` 管输入（`ICRNL`、`ISTRIP`、`IXON`），`c_oflag` 管输出（`OPOST/ONLCR` 等转换），`c_lflag` 管本地行为（`ICANON`、`ECHO`、`ISIG`），`c_cflag` 管数据位、校验、停止位、波特率、硬件流控，`c_cc` 放控制字符和 `VMIN/VTIME`。

默认规范模式缓冲一行，收到换行或 EOF 字符才让 `read` 返回，退格由行规程处理。**不是程序写错，是行规程按“人在敲终端”的规则办事。** raw 用 `cfmakeraw` 设置：清除 `ICANON/ECHO/ISIG/IEXTEN`、输入转换和 `OPOST`，统一 8 位并关校验；它**不负责波特率、`VMIN/VTIME`、流控**。真实串口常还要 `cfsetispeed/cfsetospeed`、`CS8`、`CLOCAL|CREAD`、关闭 `CRTSCTS`，并检查 `tcsetattr` 返回值。

### 阻塞、非阻塞、VMIN/VTIME 与 poll

阻塞 `read` 在无数据时让进程睡眠，满足条件后被唤醒；非阻塞 `read` 没数据就返回 `-1/EAGAIN`。`O_NONBLOCK` 是打开文件描述的状态标志，会影响之后的读写，不是只对一次调用生效的开关。

| 非规范模式设置 | 何时返回 |
|---|---|
| `VMIN>0, VTIME=0` | 至少等到 `VMIN` 个字节；可能一直等，**这不是超时** |
| `VMIN=0, VTIME>0` | 无数据时最多等 `VTIME×0.1s`；超时返回 0 |
| `VMIN>0, VTIME>0` | 第一个字节到达后启动计时，在凑够 `VMIN` 和超时之间取先满足者；可能短读 |
| `VMIN=0, VTIME=0` | 无数据立即返回，不是“一直等” |

串口阻塞读要超时，可在 raw 后设 `VMIN=0, VTIME=5`；也可用 `O_NONBLOCK` 加 `poll`，超时自己管；后者更常见，因为循环还要处理定时器和其他 fd。**tty 上 `read` 返回 0 不必然是 EOF**，可能是本轮超时；普通文件返回 0 才通常是末尾。`poll` 可读不保证已拿到完整一帧，仍要处理 `EINTR`、短读、粘包、`POLLHUP/POLLERR`；`VMIN/VTIME` 是读条件，不是硬实时定时器。

### 速记：GPIO、UART、I2C、SPI 与轮询/中断

| 接口 | 信号与特点 | 典型用途 |
|---|---|---|
| GPIO | 一根脚一个电平/中断，方向可配 | 点灯、按键、复位、片选/中断脚，不适合高速批量 |
| UART | TX、RX（可选 RTS/CTS）；异步、点对点、全双工 | 调试口、GPS、模组 AT；靠起始/停止位与波特率定帧，TTL 电平与 RS-232/485 电气层不同 |
| I2C | SDA、SCL，开漏需上拉；地址、半双工、有 ACK | 传感器、EEPROM 的“寄存器地图”访问，通常比 SPI 慢 |
| SPI | SCLK、MOSI、MISO，每从机一根 CS；同步、全双工 | 无地址/应答，靠片选与 CPOL/CPHA；Flash、屏幕、ADC，速度高 |

**轮询**是 CPU 反复查状态，简单但费 CPU，事件极少时浪费；**中断**是外设来事件才通知 CPU，响应快但 ISR 要短，耗时工作放到下半部或线程。用户态 `poll()` 是睡眠等通知，不是忙轮询；唤醒通常靠驱动中断或协议栈的等待队列。

## 动手实验（WSL）

**目标**：用一对 PTY 验证规范模式与 raw，观察超时、非阻塞和 `poll`。**环境**：WSL2 Ubuntu、bash、`gcc`、`socat`；缺工具时执行 `sudo apt update && sudo apt install -y socat build-essential`。以下均为**预期输出示例，编号、权限和行内容因环境而异**。

### 步骤一：建 PTY 对，查节点和分属

```bash
mkdir -p ~/oslab/tty && cd ~/oslab/tty
socat -d -d pty,raw,echo=0 pty,raw,echo=0 2> socat.log &
SOCAT_PID=$!
sleep 1
A=$(grep -oE '/dev/pts/[0-9]+' socat.log | sed -n 1p)
B=$(grep -oE '/dev/pts/[0-9]+' socat.log | sed -n 2p)
printf 'A=%s B=%s\n' "$A" "$B"
```

预期日志出现两行 `PTY is /dev/pts/...`，例如 `A=/dev/pts/3 B=/dev/pts/4`。两个 `pty,raw,echo=0` 已设好 raw、关闭回显，**之后看到 raw 不全是你的程序改的**。程序打开 `B`，从 `A` 喂数据：

```text
写入 A（从端）→ A 的主端 → socat 转发 → B 的主端 → B 的行规程 → read(B)
```

**是 `B` 的 termios 决定 `read(B)` 何时返回**；主端由 socat 持有，不要打开 `/dev/ptmx` 抢它。再查设备模型：

```bash
ls -l "$A" "$B" /dev/tty /dev/ptmx
grep -w pts /proc/devices
grep -w pty /proc/tty/drivers || true
ls -l /sys/class/tty | head
```

预期 `$A/$B` 以 `c` 开头，是字符设备；`/proc/devices` 可能出现 `136 pts`，`/proc/tty/drivers` 可见 `pts  /dev/pts  136 ... pty:slave`。**节点和驱动条目不能说明它是物理 UART。**

### 步骤二：编译 tty 小工具

将代码保存为 `~/oslab/tty/tty_lab.c`。`O_NOCTTY` 防止把测试终端变成控制终端；`raw` 调 `cfmakeraw`，`vtime` 设 `VMIN=0, VTIME=5`，`nonblock` 打开非阻塞，`poll` 等 1500 毫秒。

```c
#define _DEFAULT_SOURCE
#include <errno.h>
#include <fcntl.h>
#include <poll.h>
#include <stdio.h>
#include <string.h>
#include <termios.h>
#include <unistd.h>

static void show(const char *tag, int fd) {
    struct termios t;
    if (tcgetattr(fd, &t) < 0) { perror("tcgetattr"); _exit(1); }
    printf("[%s] ICANON=%d ECHO=%d ISIG=%d OPOST=%d VMIN=%d VTIME=%d\n",
        tag, !!(t.c_lflag & ICANON), !!(t.c_lflag & ECHO),
        !!(t.c_lflag & ISIG), !!(t.c_oflag & OPOST),
        t.c_cc[VMIN], t.c_cc[VTIME]);
}

int main(int argc, char **argv) {
    if (argc != 3) {
        fprintf(stderr, "usage: %s DEV show|raw|vtime|nonblock|poll\n", argv[0]);
        return 2;
    }
    const char *mode = argv[2];
    int fl = O_RDWR | O_NOCTTY;
    if (!strcmp(mode, "nonblock") || !strcmp(mode, "poll")) fl |= O_NONBLOCK;
    int fd = open(argv[1], fl);
    if (fd < 0) { perror("open"); return 1; }
    show("before", fd);
    if (!strcmp(mode, "show")) return 0;

    struct termios t;
    if (tcgetattr(fd, &t) < 0) { perror("tcgetattr"); return 1; }
    cfmakeraw(&t);                 /* 只改标志位，不负责波特率 */
    t.c_cc[VMIN] = 1; t.c_cc[VTIME] = 0;
    if (!strcmp(mode, "vtime")) { t.c_cc[VMIN] = 0; t.c_cc[VTIME] = 5; }
    if (tcsetattr(fd, TCSANOW, &t) < 0) { perror("tcsetattr"); return 1; }
    show(mode, fd);

    if (!strcmp(mode, "nonblock")) {
        char b[32]; errno = 0;
        ssize_t n = read(fd, b, sizeof b);
        printf("read=%zd errno=%d (%s)\n", n, errno, strerror(errno));
        return 0;
    }
    if (!strcmp(mode, "poll")) {
        struct pollfd p = { .fd = fd, .events = POLLIN };
        int r = poll(&p, 1, 1500);
        printf("poll=%d revents=0x%x\n", r, p.revents);
        if (r > 0 && (p.revents & POLLIN)) {
            char b[32];
            printf("read after poll=%zd\n", read(fd, b, sizeof b));
        }
        return 0;
    }
    char b[64];
    int loops = !strcmp(mode, "vtime") ? 3 : 1;
    while (loops--) {
        errno = 0;
        ssize_t n = read(fd, b, sizeof b);
        printf("read=%zd errno=%d", n, errno);
        if (n > 0) for (ssize_t i = 0; i < n; i++)
            printf(" %02x", (unsigned char)b[i]);
        putchar('\n');
    }
    return 0;
}
```

```bash
gcc -std=gnu11 -O2 -Wall -Wextra tty_lab.c -o tty_lab
stty -F "$B" icanon echo isig
./tty_lab "$B" show
```

预期 `[before] ICANON=1 ECHO=1 ISIG=1 ...`，`B` 已恢复规范、回显模式。用 `head` 从 `B` 读，先发三个字节再补换行：

```bash
head -c 4 "$B" > canon.out 2>&1 &
P=$!
sleep 0.3
printf 'abc' > "$A"
sleep 0.5
kill -0 "$P" 2>/dev/null && echo '仍在阻塞：还没收到换行'
printf '\n' > "$A"
wait "$P"
od -An -t x1 canon.out
```

预期先打印“仍在阻塞”，补换行后才退出，`od` 输出 `61 62 63 0a`。**不补换行不返回，说明 `ICANON` 生效；读到换行符本身，说明行规程按行交付。** 一直阻塞就检查写入端和换行；提前退出就检查 `stty` 是否作用于 `B`。

### 步骤三：raw、超时与非阻塞

```bash
./tty_lab "$B" raw > raw.out 2>&1 &
P=$!
sleep 0.3
printf 'abc' > "$A"
wait "$P"; cat raw.out
```

预期 `[raw] ICANON=0 ECHO=0 ISIG=0 OPOST=0 VMIN=1 VTIME=0`，随后 `read=3 errno=0 61 62 63`。**没有换行也返回，说明不再走行缓冲；`VMIN=1` 只需等一个字节，回显关闭后输入不会弹回来。** 看到 `0a` 是输入带了换行，不是 raw 失效。

```bash
time ./tty_lab "$B" vtime
```

预期 `[vtime] ... VMIN=0 VTIME=5`、三行 `read=0 errno=0`，耗时约 1.5 秒。**这里的 0 是读超时，不是 EOF，也不是对端关闭。** 若一直不返回，检查设置是否生效；`VTIME` 单位 0.1 秒，50 不是 5 秒。

```bash
./tty_lab "$B" nonblock
```

预期 `read=-1 errno=11 (Resource temporarily unavailable)`。**`EAGAIN` 只表示现在没准备好，不是设备坏了或丢数据**；应回到事件循环，而不是把 `-1` 当 EOF 退出。

### 步骤四：poll 等事件，而不是空转

再验证有数据会唤醒：

```bash
./tty_lab "$B" poll > poll.out 2>&1 &
P=$!
sleep 0.3
printf 'x' > "$A"
wait "$P"; cat poll.out
```

预期 `poll=1 revents=0x1`、`read after poll=1`。**可读事件只说明现在可以读，返回值仍要检查；** 读到 1 字节是因为 raw 去掉了等换行的限制。若出现 `POLLHUP` 或读到 `EIO`，先确认 socat 还活着。

```bash
kill "$SOCAT_PID"
wait "$SOCAT_PID" 2>/dev/null || true
```

**常见失败**：`socat.log` 没有两个路径，先看 socat 是否已退出；`Device or resource busy` 多因旧 socat 或其他终端占用，重开即可；不要用 `sudo` 跑测试程序，PTY 属主通常就是启动 socat 的用户。

## 开发启示

### 启示一：收不到短帧，先分清行规程问题还是解析器问题

**现象**：定长帧要等换行、偶尔少一个 `0x11`，按 `Ctrl-C` 还会中断。

**底层原因**：规范模式按行交付并解释控制字符，`ICRNL/ISTRIP/IXON` 等还可能改写或吞掉二进制字节；`O_NONBLOCK` 只改等待方式，不会关掉这些处理。

**可操作动作与面试答法**：打开后 `tcgetattr`、`cfmakeraw`，明确 `CS8`、校验/停止位、波特率、关闭不用的流控，检查 `tcsetattr` 返回值，再按协议长度和校验组帧。面试可答：**“raw 让行规程不做行编辑，不是设波特率；接收还要处理短读、粘包和 EINTR。PTY 能练软件语义，替代不了真实 UART 的电气和时序验证。”** 真实 `/dev/ttyUSB0` 还需驱动、权限和节点，WSL 默认没有很正常。

### 启示二：给阻塞读加超时有两条路，read 的返回值要分清

**现象**：读线程偶尔永远醒不来；改成非阻塞后又不停 `EAGAIN` 占 CPU；`read` 返回 0 就关 fd，结果漏收数据。

**底层原因**：等待由驱动/行规程的等待队列决定；`read=0` 在 tty 超时和关闭路径上都可能出现；信号中断会让阻塞读返回 `EINTR`；`poll` 触发的条件与你要的“完整一帧”不是一回事。

**可操作动作与面试答法**：简单串口可设 `VMIN=0, VTIME=5`；要同时等多个 fd 或管理截止时间，就用 `O_NONBLOCK` 配 `poll/epoll`，用单调时钟维护 deadline，对 `EINTR` 重试、对短读累积、对 `EAGAIN` 回到等待。面试答：**“超时优先改 VMIN/VTIME，或用非阻塞加 poll；可读不等于收到完整一帧，read 返回 0 也不能一律当 EOF。”**

### 启示三：ioctl 不是“用户态直接碰寄存器”的通行证

**现象**：能写 `ioctl(fd, 命令, &cfg)`，就以为驱动只是做寄存器读写；或由“普通文件有缓存”推出“字符设备都没缓存”。

**底层原因**：字符/块按内核访问模型分类；字符设备走自己的操作表和队列，不以“是否缓存”划界。驱动要处理用户指针、长度/权限校验、并发、DMA、中断和资源生命周期，`ioctl` 的命令码与结构体是 ABI。

**可操作动作与面试答法**：按“VFS → `file->f_op` → 驱动 → 硬件”作答；sysfs 导出属性，ioctl 做组合控制，不能随意跨版本、跨平台复用请求号。被问 GPIO/UART/I2C/SPI 怎么选，先说“**点线用 GPIO，点对点异步串行用 UART，带地址的多从机中低速用 I2C，高速同步全双工用 SPI**”，再补电气层、上拉、片选和速率。

## 小结与下一篇预告

开头三个现象可以闭环了：不返回是规范模式在等行；要等换行、特殊字节被解释，是 `ICANON/ECHO/ISIG` 等行为；`O_NONBLOCK` 返回 `EAGAIN` 只说明此刻没有数据，应去 `poll`。**串口数据经过驱动、tty 核心和行规程，按 termios 规则交到用户态；`/dev`、`/sys`、`/proc` 是不同窗口，`ioctl` 是受驱动约束的控制通道。** 记住：字符/块按访问模型分，raw 不是波特率，超时不是 EOF。

下一篇把视角从设备切回整机：**17 Linux 性能排查：WSL 可用的工具箱**。CPU 忙、内存涨、I/O 等待高时，先用 `top/vmstat/pidstat` 判断哪种资源饱和，再定位进程。

自测问题：

1）为什么在 PTY 上设了 115200，也不能说“UART 的波特率配置正确”？

<details>
<summary>点击查看问题 1 答案</summary>

PTY 没有真实线路按位发送，设波特率通常只是记录线路参数，不产生对应时序和误差。`tcsetattr` 成功不能证明真实 UART 的驱动、分频和时钟正确；真实 UART 还要验证信号层。

</details>

2）`VMIN=0, VTIME=5` 时 `read` 返回 0，表示对端关闭了吗？想等完整一帧该怎么做？

<details>
<summary>点击查看问题 2 答案</summary>

不一定。非规范模式且 `VMIN=0` 时，它可能是这轮 0.5 秒超时；tty 的读返回 0 不能一律当 EOF。应把 `read` 的字节放进入缓冲区，按长度/分隔符判断帧是否完整，循环 `poll/read`，并处理 `EINTR`、短读和 HUP/ERR。`VMIN=N` 也可能被信号、超时或关闭打断，累积逻辑不能省。

</details>

3）你用 `ioctl` 给 I2C 传感器发配置，驱动还要做哪些用户态看不到的事？

<details>
<summary>点击查看问题 3 答案</summary>

驱动要检查请求码、参数和权限，安全复制用户数据，组装 I2C 消息并检查 ACK/超时，处理并发、电源和资源生命周期，再把传输交给控制器（中断、DMA 或轮询）并报告错误。`ioctl` 只是入口，不是碰寄存器的许可证。

</details>
