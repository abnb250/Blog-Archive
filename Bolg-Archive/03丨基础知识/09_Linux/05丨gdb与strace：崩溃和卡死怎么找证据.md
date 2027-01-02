# 05 gdb 与 strace：崩溃和卡死怎么找证据

***
> 对应原大纲：六、gdb 与 strace（含 `bt`、断点、系统调用与 `epoll_wait`）。  
> 环境：WSL2、GDB、strace、G++。示例中的地址、行号、文件描述符和系统调用次序以你的程序和版本为准。

<br>

## 场景问题

Reactor 编译通过了，但运行时出现两种完全不同的场面：

- 第一种：刚启动就打印一句 `before crash`，随后 Shell 显示 `Segmentation fault`，进程直接消失，日志里没有更多信息。
- 第二种：进程还活着，`ps` 能看到，`ss` 也能看到监听，但发出去的请求一直没有响应；或者 CPU 占用很高，日志却不再增长。

第一种是**崩溃（crash）**，需要知道“从哪条执行路径、哪一行代码走到了非法操作”；第二种更接近**卡住／不推进（hang）**，需要知道“进程在等什么，或者是否在反复做某件没有进展的事”。`gdb` 擅长查看源码级调用栈、变量、断点；`strace` 擅长从系统调用边界看程序如何与内核交互。**两者不是互相替代，而是针对不同问题取不同证据。**

本篇先用一个必然空指针解引用的小程序练习 gdb，再把它与 strace 对照；随后介绍如何观察 Reactor 的系统调用和 `epoll_wait`。调试验证对象应是你自己的实验进程。

<br>

## 核心概念

### 崩溃与卡住：先分类，再选工具

| 现象 | 进程是否还在 | 优先工具 | 主要问题 |
|---|---|---|---|
| 段错误、中止、未捕获异常导致退出 | 通常不在 | gdb、日志、退出码 | 哪条调用路径触发了异常？局部变量和参数是什么？ |
| 进程存活但请求无响应 | 在 | 日志、`ss`、strace，必要时 gdb 附加 | 卡在哪个调用或锁上？是否只是事件循环空闲？ |
| CPU 持续很高但没进展 | 在 | `top -H`、gdb 线程栈、strace | 是死循环、反复系统调用、锁竞争还是正常忙？ |
| 进程被 SIGKILL 杀死 | 不在 | 日志、`dmesg` 等外部证据 | 可能根本无法在进程内调试；先查是谁杀的、为什么（OOM 等） |

Shell 中 C++ 程序被 `SIGSEGV` 结束时，`$?` 常见为 `139`（128+11）；被 `SIGABRT` 结束时常见为 `134`（128+6）。这些退出码能提示发生了什么信号，但不能指出源码位置，而且有程序自己使用特定退出码的情况。glibc 的堆损坏、未捕获的 C++ 异常通常会调用 `abort`，表现为 `SIGABRT`。**崩溃后的第一目标是保存现场和获取调用栈，不是立刻改一堆代码。**

### gdb 的核心模型：帧、断点、单步和变量

用 `-g` 编译后，gdb 能将机器指令映射回源文件与行号。`-O0` 能让局部变量和语句位置更接近源码；即使使用 `-O2 -g`，优化后的程序也常出现变量被优化掉、语句重排，不能期待和源码逐行一致。

启动 gdb：

```bash
gdb -q ./build/<executable>
```

`-q` 省略欢迎横幅。进入 `(gdb)` 提示符后，常用命令：

| 命令 | 作用 | 注意点 |
|---|---|---|
| `run` | 启动被调试程序 | 程序需要参数时用 `gdb --args ./prog arg1 arg2`，或在 gdb 中 `set args ...` |
| `bt` | 打印当前线程的调用栈（backtrace） | `#0` 是当前帧（通常是最内层、最近停下的位置），编号越大越往外层调用者 |
| `break main`／`break file.cpp:6` | 设置断点 | 函数名或“文件:行号”；程序到断点会停下 |
| `run` 或 `continue` | 从入口或断点继续运行 | 崩溃信号停下后想继续，必须先判断继续是否有意义 |
| `next` | 执行当前行并在下一源码行停下，通常不进入被调函数 | 相当于源码级“下一步”；`step` 才会进入函数 |
| `print p`、`print *p` | 打印变量或表达式值 | 优化构建中可能显示 `<optimized out>` |
| `quit` | 退出 gdb | 程序仍暂停时可能询问确认；输入 `y` 结束调试会话 |

当程序收到 `SIGSEGV` 等信号，gdb 默认会暂停并显示停止位置。此时 `bt` 给出到达该位置的调用链，`frame 0` 切到崩溃点，`print` 查看变量。gdb 的暂停只影响被调试进程；终止 gdb 不一定让一个已经崩溃的进程恢复，程序本身已经因信号终止。

`bt` 的读法要抓住“调用方向”：如果 `main` 调用 `parse`，`parse` 里解引用空指针，那么 `#0` 通常是 `parse`，`#1` 是 `main`。现代构建可能带模板、内联或库函数帧；重点是找到**第一处你写出的、与问题相关的源文件帧**，再结合变量和上下文确认根因，而不是只盯着最顶上的地址。

还可以附加到已运行的进程：

```bash
gdb -q -p <pid>
```

但能否 attach 取决于用户、权限和系统的 ptrace 限制。更简单可靠的方式通常是直接用 gdb 启动一个可复现问题的实验进程；对已经在运行的 Reactor 附加，有时会改变线程时序，先了解风险再进行。

### strace 的核心模型：系统调用是进程与内核的边界

`strace` 基于 ptrace，观察程序发起了哪些系统调用、参数、返回值和错误。像 `socket()`、`connect()`、`read()`、`write()`、`epoll_wait()` 这样的边界，能很直接地显示程序是在等网络连接、等输入、写文件，还是在事件循环里等待。

常用调用形式：

```bash
strace -f -p <pid>
strace -f -p <pid> -e trace=%network
strace -f -p <pid> -e trace=%network,read,write,epoll_wait
strace -f -tt -T ./build/<executable>
```

- `-f`：跟随被跟踪进程创建的线程与子进程。Reactor 是多线程的话，不加 `-f` 可能只能看到一个线程的发声，丢失其他线程的系统调用。
- `-p <pid>`：附加到一个已在运行的进程；通常需要同一用户并满足 ptrace 安全限制。
- `-e trace=...`：只跟踪指定的系统调用集合，减少噪声。`%network` 是 network 类系统调用的写法（可理解为覆盖 socket／connect／accept／send／recv 等网络操作）；大纲里写的 `-e trace=network` 指的是同一类。不同 strace 版本对类名的写法可能有差异，若其中一种报选项错误，可改用另一种并查本机 `strace --help`。**网络类不等于全部 I/O：`read`、`write`、`epoll_wait` 并不自动包含在 `%network` 中**，所以想同时观察它们，需要像上面那样显式列出。
- `-tt`：显示每个输出时间戳；`-T`：显示系统调用耗时（秒）。它们有助于看时间分布，但不适合作为性能基准，因为跟踪本身有开销。
- 可加 `-o /tmp/linux-lab/strace.log`，把跟踪输出写到文件，避免反复滚动终端；然后另开终端用 `tail -f`、`grep -n` 查看。

一行 strace 记录的结构是：**系统调用名 → 参数 → `=` 返回值**。例如下面的片段只是示意，实际 fd、长度和值都不同：

```text
accept4(3, {sa_family=AF_INET, sin_port=htons(54321), sin_addr=inet_addr("127.0.0.1")}, [16], SOCK_CLOEXEC) = 5
read(5, "GET / HTTP/1.1\r\n...", 65536) = 18
write(5, "HTTP/1.1 200 OK\r\n...", 120) = 120
```

可以这样读：`accept4` 从监听 fd 3 接受一个连接并返回新 fd 5；随后 `read` 在 fd 5 上读到请求字节；`write` 向 fd 5 写出响应。若返回值是 `-1`，后面常带 errno，例如 `-1 EAGAIN (Resource temporarily unavailable)`。**非阻塞 I/O 中出现 `EAGAIN`／`EWOULDBLOCK` 常常是正常设计的一部分**：当前没有数据，等下一次事件再试，不能仅凭这一条就判定错误。

### `epoll_wait` 是等待，不等于死循环

Reactor 常通过 `epoll_wait` 等待就绪事件。它返回 `0` 可能是超时，没有事件；返回大于 0 表示有事件；返回 `-1` 且 `EINTR` 可能是被信号打断。若 `strace` 里反复出现 `epoll_wait(..., -1)` 或长时间没有新请求的系统调用，先问：

- 这时是否真的有请求到达？`ss` 是否有连接、客户端是否发全了数据？
- 程序是否把工作线程卡在别处，只剩主线程在 `epoll_wait`？
- 线程池、锁、队列是否发生阻塞？这不一定表现为新的系统调用，可能需要 gdb 附加看所有线程栈（例如 `thread apply all bt`）。
- 它是否只是没有流量时的正常空闲？空闲的事件循环长时间睡眠并不是 bug。

同样，strace 能看到 `read` 在等，但不等于网络层一定有问题：可能客户端没发完、fd 映射错了，或者程序本来就应等下一个事件。**strace 提供的是系统调用事实，根因要把这些事实和程序逻辑、网络对端、线程状态拼起来。**

`epoll_wait` 的性能与计时也不宜用这种跟踪方式判断；它会明显改变时序。正确用法是：在可复现的实验进程中，缩小过滤范围，抓一小段，然后停止跟踪并分析。

### ptrace 权限、附加与启动方式

`gdb -p` 和 `strace -p` 需要 ptrace 权限。WSL2 中通常同一用户附加自己的进程可以工作；某些发行版启用了 Yama 的 `ptrace_scope` 限制，非父进程附加可能被拒绝；容器还会受 `CAP_SYS_PTRACE` 与 seccomp 策略影响。如果遇到：

```text
ptrace: Operation not permitted
```

先把要观察的程序作为 gdb／strace 的**子进程直接启动**（如 `gdb --args ./prog ...` 或 `strace -f -o trace.log ./prog`），这通常比 attach 更容易成功。也可以检查 `cat /proc/sys/kernel/yama/ptrace_scope` 了解当前策略，但不要为了做一次实验就盲目永久关闭系统安全设置；在实验环境确需更高权限时，也应限于自己拥有的进程并明白风险。

**观察会改变程序执行时序。** gdb 断点会让所有线程停下（默认 all-stop 模式），strace 会放大系统调用延迟。它们适合找“发生了什么”和“卡在哪里”，不适合直接作为“程序真实吞吐量为什么低”的最终测量。

<br>

## 动手实验

### 实验目标

1. 复现一个空指针崩溃，用 gdb 查看 `bt`、断点、`next`、`print`。
2. 验证 `-g -O0` 与优化级别对调试可见性的影响。
3. 用 strace 观察 strace 输出结构和 Reactor 的 `read`／`write`／`epoll_wait`。
4. 理解 `strace` 附加失败时的替代路径，以及何时该停止观察。

### 环境与工具

```bash
mkdir -p /tmp/linux-lab
command -v g++
command -v gdb
command -v strace
gdb --version
strace --version
```

若某个工具不存在，先在 WSL2 中安装对应调试工具；没有 gdb 可以做编译与 strace 部分，但不能用别的命令“假装”拿到了调用栈。以下命令中的 `...` 和尖括号占位符均为说明性内容，不要原样粘贴。

<br>

### 步骤一：编译并复现空指针崩溃

```bash
cat > /tmp/linux-lab/crash.cpp <<'CPP'
#include <iostream>

int main() {
    int *p = nullptr;
    std::cout << "before crash" << std::endl;
    *p = 42;
    std::cout << "after crash" << std::endl;
    return 0;
}
CPP
g++ -std=c++17 -g -O0 -Wall -Wextra \
  /tmp/linux-lab/crash.cpp -o /tmp/linux-lab/crash
/tmp/linux-lab/crash
echo "exit=$?"
```

预期先看到 `before crash`，然后 Shell 报 `Segmentation fault`，`exit=139`（不同 Shell 或 core 设置下提示文字可能略有不同）。`after crash` 通常不会打印，因为解引用空指针触发了非法内存访问；这是普通 C++ 中典型的未定义行为表现之一。

**看到什么说明什么**：退出码 139 提示进程被 `SIGSEGV` 终止，但不告诉你源码是哪一行、`p` 的值是什么。下一步用 gdb 保留并查看现场。

<br>

### 步骤二：在 gdb 里读调用栈和变量

```bash
gdb -q /tmp/linux-lab/crash
```

在 `(gdb)` 提示符中执行：

```text
(gdb) run
(gdb) bt
(gdb) print p
(gdb) quit
```

典型输出片段：

```text
Program received signal SIGSEGV, Segmentation fault.
0x0000000000001143 in main () at /tmp/linux-lab/crash.cpp:6
6	    *p = 42;
(gdb) bt
#0  main () at /tmp/linux-lab/crash.cpp:6
(gdb) print p
$1 = (int *) 0x0
```

地址和帧编号的显示可能因编译器和 gdb 版本不同；关键是：程序停在 `main` 中给 `*p` 赋值的那一行，`p` 的值为空指针 `0x0`。如果程序里还有其他函数，`bt` 会列出每一层调用，`#0` 是最内层当前帧。可在 `(gdb)` 中使用 `frame 0`、`list` 查看附近源码；输入 `quit` 退出。若 gdb 问是否退出调试会话，按提示确认即可。

再练习设置断点和单步：

```bash
gdb -q /tmp/linux-lab/crash
```

```text
(gdb) break main
(gdb) run
(gdb) next
(gdb) next
(gdb) print p
(gdb) next
(gdb) bt
(gdb) quit
```

`break main` 让程序在进入 `main` 时停下；`next` 逐行执行，通常会先经过 `int *p = nullptr`、输出语句，再到赋值语句。具体停在哪一行取决于编译器和源码行映射，**每次用 `list` 或终端显示的行号核对**。当 `next` 到 `*p = 42` 时，gdb 因 `SIGSEGV` 停下；这时 `print p` 应是 `0x0`，`bt` 应显示当前位置。不能因为“我按了两次 next 它还没崩”就认为代码没问题——可能你还没执行到那一行。

对比优化影响：把同一文件用下面的命令编译成另一个名字后，用 gdb 以同样方式运行：

```bash
g++ -std=c++17 -g -O2 -Wall -Wextra \
  /tmp/linux-lab/crash.cpp -o /tmp/linux-lab/crash_opt
gdb -q /tmp/linux-lab/crash_opt
```

`-O2` 可能把 `p` 的加载、赋值合并或优化掉，`print p` 可能不再是 `0x0`，甚至显示 `<optimized out>`。这并不矛盾：优化后的机器码不再保证每个源码变量都有独立可查的存储位置。**需要精确单步看变量时，优先使用 `-O0 -g`；要复现优化相关或发布版本的崩溃时，再用实际构建参数，并接受变量可见性可能受限。**

一个可复制的批处理写法是：

```bash
gdb -q -batch -ex run -ex bt /tmp/linux-lab/crash
```

`-batch` 让它执行完命令后退出，适合把调用栈记录到文本；但它不能代替你理解每一帧。

<br>

### 步骤三：先用一个小命令认识 strace 输出

```bash
strace -f -e trace=write /bin/echo hello
```

你通常会在最后看到类似：

```text
write(1, "hello\n", 6) = 6
```

`1` 是 stdout，第二个参数是写入内容（可能被 strace 转义或截断显示），`6` 是写入的字节数。这验证了 strace 可用，也说明这一行观察的是**系统调用 `write`**，不是 C++ 的 `std::cout` 函数本身；`std::cout` 最终可能调用 `write`。

接着看看一个完整程序退出时的系统调用形态（可选，选一个存在的 ELF 可执行文件来观察）：

```bash
strace -f -e trace=openat,read,write,close /tmp/linux-lab/hello
```

输出会比 echo 多得多，因为程序要加载动态库、读写内存、输出并退出。不要把“很多行”当成性能问题；系统调用本来就频繁，过滤后才有针对性。

<br>

### 步骤四：跟踪 Reactor 的网络与 I/O 观察一次请求

先按第 04 篇启动 Reactor，确认它正在运行，并得到其 PID（下面用 `<pid>` 表示，实际用 `pgrep -af`、`ps` 核对）。在终端 A 开始跟踪：

```bash
strace -f -p <pid> -tt -T -e trace=%network,read,write,epoll_wait
```

- 若提示 `ptrace: Operation not permitted` 或附不上去，先停止这条命令，改用下面的“从启动就跟踪”方式，不要立刻改系统安全参数。
- 这条跟踪只显示网络相关系统调用和 `read`、`write`、`epoll_wait`，不显示所有文件与内存系统调用；`%network` 是 network 类写法，与你原大纲中 `-e trace=network` 的类别含义一致。

在终端 B 向 Reactor 发一次请求。这里以它监听 `9417` 且接受 HTTP 为例，若你的 Reactor 是自定义协议，请换成对应的客户端请求：

```bash
curl -v --max-time 3 http://127.0.0.1:9417/
```

回到终端 A 观察。你可能会看到类似下面这些**形态**（fd、返回值、顺序随实现不同）：

```text
12:34:56.123456 epoll_wait(3, [{events=EPOLLIN, data={u32=5, ...}}], 128, -1) = 1 <0.000012>
12:34:56.123789 accept4(3, {sa_family=AF_INET, ...}, [16], SOCK_CLOEXEC) = 5 <0.000020>
12:34:56.123900 read(5, "GET / HTTP/1.1\r\n...", 65536) = 18 <0.000015>
12:34:56.123990 write(5, "HTTP/1.1 200 OK\r\n...", 120) = 120 <0.000030>
```

读取方式：

- `epoll_wait` 返回 `1` 表示有一个事件就绪，后面的事件数组显示了得到的 events；停在 `-1` 超时、没有事件时也不一定是故障。
- `accept4` 的返回 `5` 是新建连接的 socket fd，注意它和监听 fd `3` 不是同一个。
- `read(5, ...)` 的字符串只是 strace 打印的一段用户缓冲区内容，长度不等于整个请求的全部字节；strace 默认打印的字符串长度有限，可能截断。
- `write(5, ...)` 返回写入的字节数；写一半或返回 `-1 EAGAIN` 在非阻塞代码里可能需要后续事件继续处理，要结合程序实现。
- `<0.000030>` 是这次系统调用的耗时，不是业务处理总耗时，也不是网络 RTT。

观察够用后，在终端 A 按 `Ctrl+C`。若是以 `-p` 附加的跟踪，strace 会结束跟踪并脱离，一般允许被跟踪进程继续运行；随后用 `ps -p <pid> -o pid,stat,cmd` 确认。不要跟踪着就一直放着，strace 的输出和开销会持续影响服务。

想单独看网络系统调用、不关心读写事件：

```bash
strace -f -p <pid> -e trace=%network
```

想只看 `read`、`write`、`epoll_wait`：

```bash
strace -f -p <pid> -e trace=read,write,epoll_wait
```

如果附加被拒绝，或希望从进程启动的第一刻开始观察，可以直接让 strace 启动它（以下命令中的可执行文件和参数以 Reactor 实际启动方式为准）：

```bash
strace -f -tt -T -o /tmp/linux-lab/reactor.strace \
  -e trace=%network,read,write,epoll_wait \
  ./build/<executable>
```

服务在前台运行时，另开终端发请求，strace 输出写入 `/tmp/linux-lab/reactor.strace`；结束后可按 `Ctrl+C` 停止这个实验实例，再用 `grep -n 'epoll_wait\|read(\|write(' /tmp/linux-lab/reactor.strace | tail -n 30` 查看。**不要用 strace 启动你还要继续提供服务的生产实例**；调试时先使用可重启的测试实例。

如果暂时没有可用的 Reactor，也可以用第 03 篇的 Python HTTP 服务按同样过滤条件观察；Python 会额外产生许多解释器系统调用，`epoll_wait` 也可能因实现和版本不同而以 `select`／`poll` 出现。这恰好说明：**命令要能读实际输出，而不是强行寻找教程里写过的那一行。**

<br>

### 常见失败原因与解决办法

| 现象 | 常见原因 | 怎么查、怎么办 |
|---|---|---|
| `No symbol table is loaded`／gdb 看不到源码行 | 二进制未带 `-g`，或加载的不是带符号的目标 | 重新用 `-g` 构建，确认 gdb 打开的路径就是刚构建的文件 |
| `print p` 显示 `<optimized out>` | 使用 `-O2`／`-O3` 等优化，变量不在可读位置 | 用 `-O0 -g` 调试构建重现；理解发布构建下变量可能不可见 |
| `bt` 只有地址或库帧，没有自己的函数 | 缺调试符号、内联、裁剪或堆栈损坏 | 确认编译选项；从项目源文件帧往内查；必要时看反汇编，但这超出本篇范围 |
| `ptrace: Operation not permitted`／附加失败 | Yama 限制、用户不同、容器能力受限 | 作为工具的子进程启动（`gdb --args`、`strace -f ./prog`）或在可重启的测试实例上操作；不要盲目关闭系统安全策略 |
| `No such process` | PID 写错、进程已经退出或 PID 复用 | `pgrep -af`、`ps -p` 重新核对；用进程名字不如用明确命令行 |
| strace 输出太多刷屏 | 未过滤或未指定 `-o` | 缩小 `-e trace=...`；用 `-o` 写入文件，再用 `grep -n`、`tail` 看 |
| 看不到 `read`／`write`／`epoll_wait` | 只用了 `%network`，这些调用不在 network 类里 | 显式加入：`-e trace=%network,read,write,epoll_wait` |
| 只看到部分线程的系统调用 | 没有 `-f`，或关注的事件在其他线程 | 加 `-f`；用 `ps -T -p <pid>` 看线程；必要时 gdb `thread apply all bt` |
| 跟踪后服务明显变慢或时序变了 | strace／gdb 的额外开销和暂停改变时序 | 只在可重启的测试实例上短时间观察，不用它做性能定论 |
| 看到 `epoll_wait(...) = 0` 就认为程序坏了 | 可能是超时、空闲等待，或还没有真实请求 | 看客户端是否发请求、`ss` 连接状态、日志；结合线程栈和其他 syscall |
| 看到 `read(...) = -1 EAGAIN` 就判定故障 | 非阻塞 I/O 的正常分支 | 看程序是否按事件循环在稍后重试；单条 errno 不足以定根因 |
| `gdb -p` 后程序暂时不响应客户端 | 调试器默认暂停被调试线程，所有线程可能停住 | 这是调试的正常影响；别对正在对外服务的生产进程随意 attach |

<br>

## 开发启示

### 启示一：崩溃找调用栈，卡住找等待点

崩溃时 gdb 让你从故障点沿调用链回溯，重点看当前帧的源码、参数和变量；卡住时要找线程在等什么，strace 观察系统调用边界，gdb 的线程栈观察锁和调用链。两者交叉使用：strace 看到某个 fd 上的 `read` 没有返回，再用 gdb 看线程栈及 fd 对端；或者 gdb 显示卡在锁上，再用 strace 排除其他 I/O 阻塞。不要把所有“没响应”都丢给同一个工具。

### 启示二：先保证可复现，再让工具看得见

能否调试，取决于二进制是否带调试信息、问题是否能复现、跟踪对象是不是你启动的实例。`-g -O0` 是为精确调试服务的构建选择；用 `-O2` 观察发布行为时，要接受变量被优化、行号重排。一次只改一个变量：先在不带调试器时复现，再用同参数在调试器下运行；否则很难知道差异是代码改了还是调试器造成的。

### 启示三：系统调用是证据，不是根因判决书

`EAGAIN`、`epoll_wait` 返回 0、`accept4` 尚未返回，都可能是正常行为。判断必须结合：有没有真实请求、在哪个 fd 上、应用代码怎么处理返回值、其他线程在做什么、日志写了什么。strace 能避免凭空猜测“是不是卡在 `read`”，但最后仍需回到程序逻辑和网络对端。**先问这条记录排除了什么、支持了什么假设，再决定下一步。**

### 启示四：调试观察有成本，也有边界

strace 和 gdb 会降低速度、改变调度、改变超时结果；在 WSL2 或容器中附加还受 ptrace 权限限制。只在可重启的测试进程上进行短时间观察，优先缩小过滤范围、把输出保存为证据，然后离开调试器。生产环境中的持续可观测性、核心转储和分布式追踪是另一个层次的话题，本篇只是让你具备读懂最小现场的能力。

<br>

## 小结与自测

崩溃时用 `-g -O0` 构建，用 gdb 的 `run`、`bt`、`break`、`next`、`print`、`quit` 沿着调用链回看；优化构建下变量可能不可见，要以调试构建看清源码行为。卡住时用 strace 的 `-f`、`-p`、`-e trace=...`，把范围缩到网络、`read`、`write`、`epoll_wait`，读系统调用名、参数和返回值；`epoll_wait` 的空返回和 `EAGAIN` 可能正常。ptrace 受限时从工具直接启动测试进程，并始终记住观察本身会影响时序。

**自测问题：**

1. 程序因段错误退出，为什么优先用 gdb 看 `bt`，而不是只盯退出码 `139`？
2. gdb 中 `next`、`step`、`continue` 有什么区别？`print p` 显示 `<optimized out>` 时该考虑什么？
3. `strace -f -p <pid> -e trace=%network` 能看到 `read` 和 `epoll_wait` 吗？要观察它们应怎样写？
4. 程序卡住时，`epoll_wait` 返回 `0` 或 `read` 返回 `-1 EAGAIN` 是否一定是故障？你会再收集哪些证据？

<details>
<summary>点击查看参考答案</summary>

**第 1 题**：退出码 `139` 通常只说明进程收到 `SIGSEGV`（128+11）而终止，不能告诉你具体是哪一行、哪个调用或哪个指针为空。gdb 在信号处停下后，`bt` 展示调用栈，`print` 查看变量，能定位到源码位置和上下文；退出码只是分类线索，不是根因证据。若没有调试信息，则需要相应的调试构建或进一步查看反汇编／日志。

**第 2 题**：`next` 执行当前源码行并在下一行停下，通常越过函数调用；`step` 进入被调用函数内部；`continue` 从当前停点继续运行直到下一个断点、信号或结束。局部变量显示 `<optimized out>` 说明当前优化构建没有保留可读取的变量位置；应优先用 `-O0 -g` 的可复现调试构建，若必须分析优化构建，则接受变量不可见并结合其他证据。

**第 3 题**：不能。`%network` 是网络类系统调用，`read`、`write`、`epoll_wait` 不属于该类，必须显式列出，例如 `-e trace=%network,read,write,epoll_wait`，或者单独 `-e trace=read,write,epoll_wait`。另外要加 `-f` 才能跟随线程／子进程。

**第 4 题**：不一定。`epoll_wait` 返回 `0` 可能是没有事件或超时，是空闲事件循环的正常表现；非阻塞 I/O 上 `EAGAIN`／`EWOULDBLOCK` 常表示“现在没有数据，稍后再试”，也是事件驱动的常见路径。应进一步核对是否真的有请求到达（客户端、`ss`、日志）、线程是否都卡住（gdb `thread apply all bt`）、系统调用是否在特定 fd 上反复重试或阻塞，以及程序对返回值的处理。单个返回值不能直接判故障。

</details>
