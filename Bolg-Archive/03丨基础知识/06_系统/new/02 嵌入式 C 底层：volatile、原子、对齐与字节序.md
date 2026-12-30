# 02 嵌入式 C 底层：volatile、原子、对齐与字节序

> 所属阶段：第一阶段 · 先打主干 ｜ 优先级：S ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

<br>

## 场景问题

***

你写了一个“等标志位”的循环：另一个执行流（中断、信号处理函数或线程）把 `ready` 置 1，主循环 `while (!ready) {}`。在 `-O0` 下正常，`-O2` 下却卡死；给 `ready` 加上 `volatile` 后又好了。于是你以为 `volatile` 就是“多线程同步”。

接着，4 个线程各自执行 `counter++`，你给 `counter` 加了 `volatile`，结果仍是 `3,9xx,xxx`，而不是 `4,000,000`。再后来，串口协议里 `struct { uint8_t type; uint32_t len; }` 直接 `memcpy` 发送，对端收到的 `len` 总是错位；换到 ARM 上，类型大小、字节序的问题又一起冒出来。

这一篇把 `volatile`、`atomic`、内存序、对齐、字节序串成一条线：**先分清“编译器看到的语义”和“CPU 真正执行的顺序”，再谈同步与协议解析。**

<br>

## 核心概念

***

### volatile：只保证“访问真的发生”

**直觉**：变量可能被程序之外的东西改写（硬件寄存器、中断、信号处理函数），每次都必须真的读写。**精确**：C 标准把对 `volatile` 对象的访问视为可观察副作用，编译器不能缓存到寄存器、不能删除或合并访问，通常会按抽象机顺序为每次访问生成 load/store。

**它不保证三件事**：不保证原子——`v++` 的读、改、写仍可被其他线程交错；不是内存屏障——不阻止 CPU 重排，也不保证普通变量跨线程可见；不是“关闭所有优化”——其他局部变量照样进寄存器。它适合 MMIO 寄存器、信号处理函数的 `volatile sig_atomic_t` 标志、可能被硬件改写的变量；线程间共享计数器、指针、链表别指望它。

### 原子操作与内存序

C11 的 `<stdatomic.h>` 提供 `atomic_int`、`_Atomic long` 等。`atomic_fetch_add_explicit(&c, 1, memory_order_relaxed)` 把读-改-写做成不可分割的操作，`atomic_load`/`atomic_store` 做原子读写。默认的 `c++`、`atomic_store` 使用 `memory_order_seq_cst`。

**原子性解决“这一步不能被打断”，内存序解决“前面的写在别人看来何时可见”。** `relaxed` 只保本操作原子，不建立其他内存操作的顺序；`acquire`（读）之后的读写不能上移，与配对的 `release` 一起让释放前的写入可见；`release`（写）之前的读写不能下移；`acq_rel` 两者兼有；`seq_cst` 再加所有线程一致的总顺序，是默认值。

```c
int data = 0;  atomic_int ready = 0;
/* 线程 A */ data = 42;  atomic_store_explicit(&ready, 1, memory_order_release);
/* 线程 B */ while (!atomic_load_explicit(&ready, 1, memory_order_acquire)) { }
printf("%d\n", data);      /* 保证读到 42 */
```

`data` 没有其他并发访问；release/acquire 配对后，A 在 release 前的写入对 B 在 acquire 后的读取可见。只统计计数器、不发布其他数据时用 `relaxed` 即可，`pthread_join` 会提供最后的同步。

**内存屏障**：`atomic_thread_fence(order)` 在源码层约束顺序；`asm volatile("" ::: "memory")` 只是编译器屏障，本身不生成 CPU 指令；让其他核看到顺序要靠带 acquire/release 语义的指令或硬件屏障（AArch64 的 `dmb`、`ldar`/`stlr`）。**volatile 既不能替代编译器屏障，也不能替代硬件屏障。** x86-64 的 TSO 较强；AArch64 较弱，需要相应指令——这就是“x86 上能跑的无锁代码搬到 ARM 可能坏”的原因。

### CAS 与 ABA

`atomic_compare_exchange_strong(&slot, &expected, new)` 比较 `slot` 与 `expected`：相等就写入 `new` 并返回真；不等则不修改，并把当前值写回 `expected`。`weak` 在 LL/SC 架构（如 ARM）上可能虚假失败，要放在循环里；`strong` 不会。经典问题是 **ABA**：值从 A 变 B 又变回 A，CAS 以为没变过；可用版本号或指针+计数解决。

### 对齐、padding 与结构体

每种类型有对齐要求；编译器在成员之间插入 **padding** 让每个成员对齐，并在末尾补齐，使结构体大小是其对齐的倍数（数组元素才能对齐）。x86_64 与 AArch64 Linux 上：

```c
struct A { char c; int i; char d; };   /* 1 + 3 pad + 4 + 1 + 3 tail = 12 */
struct B { char c; char d; int i; };   /* 1 + 1 + 2 pad + 4 = 8 */
```

`offsetof(struct A, i)` 是 4，`sizeof(struct A)` 是 12，调换成员后 `sizeof(struct B)` 是 8。**padding 内容不确定**，所以不要 `memcmp` 比较结构体，更不要把整个结构体当协议或落盘格式。

`#pragma pack(1)` 或 `__attribute__((packed))` 可取消 padding，代价是成员可能落在非对齐地址。编译器知道 packed，直接访问成员通常会生成安全的字节级访问；但取 `&s.i` 传给别的函数、用 `_Atomic` 成员都会出问题——ARM 对非对齐访问可能异常或很慢，原子操作尤其要求自然对齐。**packed 只应在“线格式/磁盘格式”边界使用，立即拷贝到对齐结构体再计算。** 位域更不要用于协议或寄存器映射：位分配顺序、对齐、符号性都由实现定义；用固定宽度整数和移位掩码。

### 字节序

**小端**：最低有效字节放在低地址；**大端**：最高有效字节放在低地址。x86 和常见 AArch64 Linux 是小端；TCP/IP 的网络字节序是大端。检测（CPU 相关代码中常见的 union 写法）：

```c
uint32_t v = 0x01020304;
union { uint32_t u; unsigned char b[4]; } x = { .u = v };
/* b[0]==0x04 是小端；b[0]==0x01 是大端 */
```

C 标准中读取 union 的非活跃成员是实现定义，GCC 支持这种写法（C++ 中则是未定义行为）；更稳妥的是 `memcpy` 到 `unsigned char[4]`，或用编译期宏 `__BYTE_ORDER__ == __ORDER_LITTLE_ENDIAN__`。转换用 `htons/ntohs/htonl/ntohl`（网络 16/32 位）或 `htobe64/be64toh`。**结构体在小端机器上直接 `memcpy` 到大端机器，整数字段一定错**；协议两侧必须约定字节序并显式转换，也不要把原始缓冲区直接强转成结构体。

### 未定义行为：优化器的“许可”

有符号整数溢出、移位位数越界/为负、越界或空指针解引用、未初始化读取、非对齐指针解引用、违反 strict aliasing、多线程数据竞争，都是 UB。编译器在 `-O2` 下会“假设 UB 不会发生”来优化，于是同一份代码 `-O0` 能跑、`-O2` 出怪事。开发时开 `-Wall -Wextra`，在 WSL 上用 `-fsanitize=address,undefined` 跑测试；类型双关用 `memcpy` 而不是强转指针；并发共享数据用原子或锁。位操作同样要小心：`1u << n` 的 `n` 必须小于类型宽度，置位/清位/取位用 `x |= 1u << n`、`x &= ~(1u << n)`、`(x >> n) & 1u`，宏参数加括号。

### 栈、堆与嵌入式内存

每个线程有自己的栈；主线程栈大小由 `ulimit -s` 决定（glibc 下常是 8MB），线程默认也类似，可用 `pthread_attr_setstacksize` 调整。**大局部数组、深递归、`alloca`、变长数组都可能栈溢出**：Linux 有 guard page，通常表现为 SIGSEGV；裸机/RTOS 的任务栈常只有几 KB，溢出会静默踩坏其他内存。堆是所有线程共享的 `malloc/free` 区域；嵌入式长期运行的程序慎用动态内存，因为分配开销不确定、有碎片、失败路径难处理、泄漏和越界难发现，且 `malloc` 不是 async-signal-safe，不能在中断或信号处理器里调用。务实做法是初始化时一次性分配，或用静态数组、内存池、环形缓冲区；嵌入式 Linux 应用仍可用 `malloc`，但要清楚代价和边界。

<br>

## 动手实验（WSL）

***

### 目标与环境

在 WSL2 Ubuntu 22.04/24.04 上：用 `-O2` 观察 `volatile` 对轮询循环的影响、`volatile++` 的竞态与 `atomic` 的修复；用 `sizeof/offsetof` 验证 padding；用 union 判断本机字节序；交叉编译到 AArch64（可选 ARM32）对比类型大小。安装：

```bash
sudo apt update
sudo apt install -y gcc gcc-aarch64-linux-gnu qemu-user-static
# 可选，观察 32 位 ARM 的数据模型：
sudo apt install -y gcc-arm-linux-gnueabihf
```

以下均为**预期输出示例（因环境而异）**。没装 `qemu-aarch64-static` 时跳过运行步骤，只做编译和 `file`/`readelf` 检查即可。

### 实验一：`-O2` 下的 volatile 轮询

```c
/* spin.c */
#define _POSIX_C_SOURCE 200809L
#include <signal.h>
#include <stdio.h>
#include <unistd.h>

static volatile sig_atomic_t stop = 0;      /* 试着删掉 volatile */
static void on_alarm(int sig) { (void)sig; stop = 1; }

int main(void)
{
    signal(SIGALRM, on_alarm);
    alarm(1);
    while (!stop) { }
    puts("flag observed");
    return 0;
}
```

```bash
gcc -O2 -Wall -Wextra spin.c -o spin
time ./spin                                  # 约 1 秒后输出 flag observed
sed 's/static volatile sig_atomic_t stop/static sig_atomic_t stop/' spin.c > spin_nv.c
gcc -O2 -Wall -Wextra spin_nv.c -o spin_nv
timeout 3 ./spin_nv; echo "exit=$?"          # 很可能超时，exit=124
objdump -d --disassemble=main spin | head -40
objdump -d --disassemble=main spin_nv | head -40
```

**看到什么说明什么**：volatile 版每次循环都会从内存重新读 `stop`；去掉后，编译器可以假设循环内没人改它（信号处理函数修改非 volatile 对象本就是 UB），把读取提到循环外，主线程永远看不到 1。`timeout` 的 124 就是卡死的证据；但具体是否卡死会随 GCC 版本和优化策略不同，**这类代码本身不可靠，不能当生产写法**。对照反汇编时，重点看循环体里有没有那次 load，而不是死记指令。

### 实验二：`volatile` 不是原子，`atomic` 才是

```c
/* race.c */
#include <pthread.h>
#include <stdatomic.h>
#include <stdio.h>

#define N 1000000
#define T 4
static volatile int vcount;
static atomic_int acount;

static void *worker(void *arg)
{
    (void)arg;
    for (int i = 0; i < N; ++i) {
        vcount++;
        atomic_fetch_add_explicit(&acount, 1, memory_order_relaxed);
    }
    return NULL;
}

int main(void)
{
    pthread_t th[T];
    for (int i = 0; i < T; ++i)
        if (pthread_create(&th[i], NULL, worker, NULL)) { perror("pthread_create"); return 1; }
    for (int i = 0; i < T; ++i) pthread_join(th[i], NULL);
    printf("expected=%d volatile=%d atomic=%d\n", N * T, vcount, atomic_load(&acount));
    return 0;
}
```

```bash
gcc -O2 -Wall -Wextra -pthread race.c -o race
for i in 1 2 3; do ./race; done
```

预期输出示例：

```text
expected=4000000 volatile=3527818 atomic=4000000
expected=4000000 volatile=3996140 atomic=4000000
```

**看到什么说明什么**：`volatile` 版每次 `++` 都真的读写内存，但读和写之间可被其他线程插入，于是丢失更新；对 `vcount` 的并发读写还是数据竞争（UB），所以数值每次不同，甚至可能“碰巧”接近 4000000。`atomic` 的读-改-写不可分割，结果稳定等于 4000000；这里只用 `relaxed` 就够了，因为没有别的数据要通过它发布，最后的 `pthread_join` 提供同步。

### 实验三：布局、字节序与跨架构类型大小

```c
/* layout.c */
#include <stdio.h>
#include <stdint.h>
#include <stddef.h>

struct A { char c; int i; char d; };
struct B { char c; char d; int i; };

int main(void)
{
    union { uint32_t u; unsigned char b[4]; } x;
    x.u = 0x01020304u;
    printf("byte order: %02x %02x %02x %02x -> %s\n",
           x.b[0], x.b[1], x.b[2], x.b[3], x.b[0] == 0x04 ? "little" : "big");
    printf("A: sizeof=%zu offsetof(i)=%zu offsetof(d)=%zu\n",
           sizeof(struct A), offsetof(struct A, i), offsetof(struct A, d));
    printf("B: sizeof=%zu offsetof(i)=%zu\n", sizeof(struct B), offsetof(struct B, i));
    printf("char=%zu short=%zu int=%zu long=%zu longlong=%zu double=%zu ptr=%zu size_t=%zu\n",
           sizeof(char), sizeof(short), sizeof(int), sizeof(long), sizeof(long long),
           sizeof(double), sizeof(void *), sizeof(size_t));
    return 0;
}
```

```bash
gcc -O2 -Wall -Wextra layout.c -o layout_x86
./layout_x86
aarch64-linux-gnu-gcc -O2 -Wall -Wextra layout.c -o layout_arm
qemu-aarch64-static -L /usr/aarch64-linux-gnu ./layout_arm
# 可选：32 位 ARM，需已安装 gcc-arm-linux-gnueabihf
arm-linux-gnueabihf-gcc -O2 -Wall -Wextra layout.c -o layout_armhf
qemu-arm-static -L /usr/arm-linux-gnueabihf ./layout_armhf
```

预期输出示例（x86_64 与 AArch64 相同）：

```text
byte order: 04 03 02 01 -> little
A: sizeof=12 offsetof(i)=4 offsetof(d)=8
B: sizeof=8 offsetof(i)=4
char=1 short=2 int=4 long=8 longlong=8 double=8 ptr=8 size_t=8
```

32 位 ARM 的关键差异在最后一行：

```text
char=1 short=2 int=4 long=4 longlong=8 double=8 ptr=4 size_t=4
```

**看到什么说明什么**：`A` 与 `B` 成员相同、顺序不同，大小从 12 变为 8，证明 padding 的存在。x86_64 与 AArch64 同为 LP64，类型大小一致；ARM32 的 `long`、`void*`、`size_t` 是 4 字节（ILP32），把依赖 `sizeof(long)` 的协议结构直接搬到 32 位 ARM 会错位。三者都是小端，**字节序是具体平台/ABI 的属性，不是“ARM 就是大端”**。

### 常见失败原因

1. 链接报 `undefined reference to pthread_create`：编译时忘了加 `-pthread`。
2. 实验一不加 `volatile` 没有卡死：GCC 版本或优化策略不同；它依然是 UB，不能说明做法正确。
3. `qemu-aarch64-static` 报找不到 loader：回到 01 篇用 `-L /usr/aarch64-linux-gnu`，或改用 `-static` 编译；armhf 则检查 `gcc-arm-linux-gnueabihf` 是否装好、路径是否为 `/usr/arm-linux-gnueabihf`。

<br>

## 开发启示

***

### 启示一：轮询在 `-O2` 下卡死，加 `volatile` 不等于同步

**现象**：中断或信号处理函数置位的标志，主循环在 `-O0` 正常、`-O2` 卡死；加上 `volatile` 后恢复。

**底层原因**：没有 `volatile` 时，编译器认为循环内没人修改该对象，可以把读取提出循环；加上后每次都真的读。但这不代表读了就能安全并发：信号处理器与主程序共享的标志应当用 `volatile sig_atomic_t`；线程间共享的标志要用 `atomic` 或锁，否则是数据竞争。

**可操作动作与面试答法**：异步信号标志用 `volatile sig_atomic_t`；MMIO 寄存器用 `volatile` 映射并配合驱动的屏障接口；线程共享数据用 `atomic` 或互斥锁。面试答：**`volatile` 只告诉编译器每次访问都要发生，不保证原子性、不提供内存屏障、也不保证多线程可见性；它不是同步原语。**

### 启示二：`volatile` 计时器照样丢数；x86 上能跑的无锁代码，ARM 上要重新审视

**现象**：4 线程 `volatile` 计数小于 4,000,000，换成 `atomic` 后稳定；同样的 release/acquire 代码在 x86 上“看起来本来就能跑”，到 AArch64 偶尔异常。

**底层原因**：`++` 不是原子读-改-写；`volatile` 不阻止两个线程交错。内存序也分强弱：x86-64 是较强的 TSO，AArch64 是弱内存模型，允许更多重排，所以不能据 x86 的观察判断 ARM 上的正确性。`relaxed` 只保原子、不保顺序；发布其他数据要用 release/acquire 配对。

**可操作动作与面试答法**：纯计数用 `atomic_fetch_add_explicit(..., memory_order_relaxed)`；一个线程写数据、另一个线程读标志的“发布-订阅”用 store-release / load-acquire；复杂不变量用互斥锁。面试答：**原子解决“操作不可分割”，内存序解决“其他内存访问何时可见”；默认 seq_cst 最稳，`relaxed` 适合只统计不发布数据的场景。**

<br>

## 小结与下一篇预告

***

回到开头：`-O2` 下轮询卡死，是因为编译器把 `stop` 的读取提到了循环外，`volatile` 保证“每次都读”但不保证原子或屏障；`volatile` 计数值丢失，是因为 `counter++` 的读-改-写可被打断，必须用 `atomic_fetch_add`（纯计数可用 `relaxed`，发布其他数据要用 release/acquire）或锁；结构体直接发送错位，是因为 padding 和字节序——协议要显式序列化。有符号溢出、越界、数据竞争等都是 UB，`-O0` 能跑不代表正确。

下一篇 **03 进程与线程：CPU 到底在调度谁**，我们把视角从单个变量抬到执行流：进程和线程到底共享什么、为什么线程切换更快、协程和线程是什么关系、线程是不是越多越好。

自测问题：

1）`volatile int counter;` 让 4 个线程各执行 `counter++` 100 万次，结果可能是多少？为什么 `volatile` 修不好？

<details>
<summary>点击查看问题 1 答案</summary>

结果通常小于 4,000,000，且每次不同。`counter++` 包含读、加一、写回三步，`volatile` 只保证每步是真实的内存访问，不保证三步不可分割；两个线程可能读到同一个旧值，各自写回，丢失一次更新。对 `volatile int` 的并发读写仍是数据竞争（UB）。修复用 `atomic_fetch_add_explicit(&counter, 1, memory_order_relaxed)` 或加互斥锁。

</details>

<br>

2）`struct { char c; int i; char d; }` 在 x86_64 上占多少字节？`#pragma pack(1)` 后呢？为什么协议里不建议直接用 packed 结构体？

<details>
<summary>点击查看问题 3 答案</summary>

通常占 12 字节：`c` 偏移 0，`i` 前补 3 字节到偏移 4，`d` 偏移 8，末尾再补 3 字节到 12。`#pragma pack(1)` 后为 6 字节（偏移 0、1、5）。packed 能去掉 padding，但成员可能非对齐，取成员地址传给别人或在某些 ARM 上访问会出问题，原子成员更不行；它也不解决字节序和位域布局。协议应显式按字段序列化，packed 只在边界使用并立即拷贝到对齐结构体。

</details>
