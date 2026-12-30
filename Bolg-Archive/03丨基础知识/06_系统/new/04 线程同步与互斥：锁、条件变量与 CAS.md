# 04 线程同步与互斥：锁、条件变量与 CAS
> 所属阶段：第一阶段 · 先打主干 ｜ 优先级：S ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

***

## 场景问题

***
你写了一个“线程安全”的计数器：4 个线程各把 `counter` 加 200 万次，代码只有一行 `counter++`，跑完却常常打印 760 万。你加了一把 `pthread_mutex_t`，数字对了。面试官顺着问：**为什么一行 C 代码会出错？把互斥锁换成自旋锁是不是更快？条件变量为什么必须和锁一起用？`if` 改成 `while` 防的是什么？**

再往深一层，你要用工作线程取数据、主线程处理，中间隔一个环形缓冲区，自然会写“空了就等、满了就等”。这里需要**等待别人的状态变化**，只靠锁写不出来——锁保证“不同时改”，不保证“等到想要的东西再走”。本篇解决：**共享数据怎么改不出错；线程怎么等、怎么通知不丢事件。**

<br>

## 核心概念

***
### 竞态、临界区与“看起来像原子”的 `++`

**直觉**：两个线程同时给同一本账本加钱，都读到 100，各自写回 101，一次加法凭空消失。

**精确**：竞态（race condition）指多个执行流并发访问共享状态，结果取决于调度时序。`counter++` 至少是“读入寄存器→加一→写回内存”，三步间都可能被抢占。不能交错执行的那段代码叫**临界区**，保护它的原则是**互斥**：任一时刻至多一个线程在里面。

**常见误区**：一行源码不是一条指令，x86 的 `add [mem], 1` 要带 `lock` 前缀才原子；数据竞争在 C11 下是未定义行为。**“跑了几次都对”不是证明**，200 万次里丢几次就足以说明问题。

<br>

### 互斥锁：让“等”变成睡眠

**直觉**：门上挂把锁，谁进来谁锁门，后来的人到门口排队。

**精确**：`pthread_mutex_lock` 在锁空闲时通常是一条用户态原子指令就拿到；发现被占用就进入内核睡眠（Linux 上走 futex 等待），被唤醒后重新竞争。**互斥锁有所有权**：谁 lock 谁 unlock，不能把锁“传”给别的线程；默认属性不可递归，同一线程重复 lock 会死锁。需要递归语义要显式设置 `PTHREAD_MUTEX_RECURSIVE`，但递归锁多半说明重入路径没想清楚。

**常见误区**：“加锁就绝对安全”只成立于**所有访问者都遵守同一把锁**；`pthread_mutex` 也不保证 FIFO，新来的线程可能先抢到。未竞争时加锁仅几十纳秒，**不要为省这点开销去换偶发错误**。

<br>

### 自旋锁：忙等不是“更快的锁”

**直觉**：进不去就原地转圈，门一开立刻冲进去，省掉“睡下→叫醒”的切换。

**精确**：自旋锁（spinlock）获取失败时循环执行原子测试，不主动让出 CPU。它适合**极短且绝不会睡眠**的临界区，以及内核中断上下文等不能睡眠的场合；用户态有 `pthread_spin_lock`。代价是等待者一直烧 CPU，持有者若被抢占其他核就空转；**它不能跨进程、不能递归**。

**常见误区**：用它保护会做 I/O、`malloc`、`printf` 或等条件变量的代码。持有者一旦睡眠，其他 CPU 全在空转，单核上更糟。**持自旋锁期间不能睡眠**，临界区只有几条赋值时自旋才可能赢。

<br>

### 读写锁、信号量：共享方式的两种变化

**读写锁**：读锁可被多个读者同时持有，写锁独占，适合**读远多于写且临界区不短**的场景。它不天然更快：加解锁都要改共享计数，缓存行在核间来回弹，读极多但临界区极短时可能比互斥锁慢；读者源源不断时写者还可能饥饿（glibc 默认读者优先）。

**信号量**：带原子计数的控制结构。`sem_wait` 把计数减一，为负就睡眠；`sem_post` 加一并唤醒等待者。计数为 1 是二值信号量，大于 1 可限制“最多 N 个线程同时进入”。**它与互斥锁最大的区别是所有权**：信号量可以由 A 线程 wait、B 线程 post，表达的是**资源数量**或事件，而不是“谁拥有临界区”。跨进程用命名信号量，下一篇细讲。

<br>

### 条件变量：它等的不是“锁”，是谓词

**直觉**：在银行取号（拿锁），发现柜台没准备好就趴着睡；柜台一喊，你醒来重新确认条件。

**精确**：条件变量本身不保存条件，条件在共享变量里，所以它必须配互斥锁。`pthread_cond_wait(&cond, &mutex)` **原子地**做三件事：释放 mutex、把线程挂到 cond 的等待队列、睡眠；返回前重新加锁。这个“释放并睡眠”的原子性，避免了“刚判断完没数据、还没睡，生产者就发了信号”的**丢唤醒**。

```c
pthread_mutex_lock(&lock);
while (count == 0)                      /* 必须 while */
    pthread_cond_wait(&not_empty, &lock);
int v = buf[out];                       /* 条件成立且持有锁 */
pthread_mutex_unlock(&lock);
```

**为什么是 while？** wait 可能**虚假唤醒**（POSIX 允许），也可能被别的消费者先抢走数据；醒来时 mutex 回来了，谓词未必还成立。`if` 只判断一次就会读到空缓冲区。**条件放在 while 里，改条件和判断条件都持同一把 mutex**。

**signal 还是 broadcast？** `signal` 至少唤醒一个等待者，适合“每来一个资源只需叫醒一个消费者”；`broadcast` 唤醒全部，适合多个等待者等不同谓词。用错 `signal` 会少叫醒人；不确定就 broadcast，代价是惊群。

<br>

### CAS、ABA 与无锁编程

**CAS（Compare-And-Swap）**：`atomic_compare_exchange_weak(&x, &expected, desired)` 的意思是“若 `x == expected` 就把 `x` 写成 `desired` 并成功；否则把 `x` 的当前值写回 `expected` 并失败”。它由一条原子指令完成（x86 是 `lock cmpxchg`）。无锁计数器可以这样写：

```c
static atomic_int n = 0;
void inc(void) {
    int old = atomic_load(&n);
    while (!atomic_compare_exchange_weak(&n, &old, old + 1)) { /* old 已更新 */ }
}
```

**CAS 的问题**：
- **ABA**：线程 1 读到栈顶是 A，准备把栈顶改成 A->next；这期间别人把 A 弹出、释放并重新分配，栈顶又变成 A。CAS 成功，但 A->next 已是别人的内容，链表被破坏。值看似没变，**历史却变过**。解决：带版本号的指针（tagged pointer）、延迟回收（hazard pointer、RCU），或双宽度 CAS（只能缩小窗口，不能根除）。计数器 `n` 从 0→1→0 不必担心 ABA，因为当前值相等就等价于可以直接加一。
- **活锁与饥饿**：失败就重试，竞争激烈时大量线程空转，某个线程可能一直输。
- **内存序**：还要用 `memory_order_acquire/release` 表达“先发布数据、再发布标志”。

**常见误区**：CAS 不是“无锁就更快”。临界区里有系统调用、内存分配、多个变量要一起改时，无锁结构的复杂度远超一把 mutex；**多变量一致性用锁更简单**。

<br>

### 生产者-消费者与读者-写者

**有界缓冲区**：环形队列，`in` 负责写、`out` 负责读，配两个条件变量——`not_empty`（消费者等）和 `not_full`（生产者等）。不变量是 `0 <= count <= N`，每次修改 count 都持锁，每次等待都在 while 里复查。

**读者-写者**：多个读者可同时读，写者独占。常见实现是读者计数加写者互斥锁：第一个读者进来锁写者，最后一个离开时释放；读者优先时写者要等全部读者走光，新读者还能插队。

| 机制 | 语义 | 等待方式 | 典型场景 |
|---|---|---|---|
| 互斥锁 | 临界区互斥，有所有权 | 睡眠，竞争时 futex | 保护共享数据，默认首选 |
| 自旋锁 | 临界区互斥，无所有权 | 忙等，不睡眠 | 内核/极短临界区 |
| 读写锁 | 读共享、写独占 | 睡眠 | 读远多于写且临界区不短 |
| 信号量 | 资源计数 | 计数为负则睡眠 | 限流、事件通知、跨进程同步 |
| 条件变量 | 等谓词为真 | 释放锁并睡眠 | 有界队列、状态变化通知 |
| CAS | 原子“比较并交换” | 失败重试 | 计数器、无锁结构，需处理 ABA |

<br>

## 动手实验（WSL）

***
**环境**：WSL2 Ubuntu，`gcc` 10+、glibc 2.34+。缺工具时 `sudo apt update && sudo apt install -y build-essential strace`。以下均为**预期输出示例（因环境而异）**，线程调度顺序每次不同。先 `mkdir -p ~/os-lab/04 && cd ~/os-lab/04`。

<br>

### 实验一：复现计数器竞态，再用互斥锁修复

**目标**：看到 `counter++` 丢更新，并确认同一份代码加锁后结果稳定。

```c
/* race.c */
#include <pthread.h>
#include <stdio.h>
#define NTHREADS 4
#define LOOPS 2000000
static long counter = 0;
static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static void *worker(void *arg) {
    (void)arg;
    for (long i = 0; i < LOOPS; i++) {
#ifdef USE_MUTEX
        pthread_mutex_lock(&lock); counter++; pthread_mutex_unlock(&lock);
#else
        counter++;            /* 读-改-写，三步不是原子的 */
#endif
    }
    return NULL;
}
int main(void) {
    pthread_t t[NTHREADS];
    for (int i = 0; i < NTHREADS; i++) pthread_create(&t[i], NULL, worker, NULL);
    for (int i = 0; i < NTHREADS; i++) pthread_join(t[i], NULL);
    printf("counter = %ld, expected = %d\n", counter, NTHREADS * LOOPS);
    return 0;
}
```

```bash
gcc -O1 -g -pthread race.c -o race
gcc -O1 -g -pthread -DUSE_MUTEX race.c -o race_mutex
for i in 1 2 3 4 5; do ./race; done
./race_mutex
```

预期输出（数字每次可能不同）：

```text
counter = 7684103, expected = 8000000
counter = 8000000, expected = 8000000      # 偶尔全对，不代表没有竞态
...
counter = 8000000, expected = 8000000      # 加锁版本稳定正确
```

**看到什么说明什么**：无锁版本大概率小于 8000000，差值就是被覆盖掉的更新；**加锁版本稳定等于 8000000**。`-O1` 只是让循环逻辑不被优化得面目全非；改 `-O2` 结果可能不同，但数据竞争始终是未定义行为。无锁版本每次都对时，把 `NTHREADS` 调到 8、`LOOPS` 降到 500000 再试，但“没观察到”不等于“没有”。

**常见失败原因**：忘记 `-pthread` 报未定义引用 `pthread_create`；`-O0` 只是让窗口更明显，不是修复；把 `printf` 放进临界区会拉长持有时间，仅观察可行。

<br>

### 实验二：用条件变量实现有界缓冲区

**目标**：用一把 mutex + 两个条件变量实现生产者-消费者，理解 `while` 与两把条件变量的必要。

```c
/* pc.c */
#include <pthread.h>
#include <stdio.h>
#define BUF_SIZE 4
#define ITEMS 12
static int buf[BUF_SIZE], in, out, count;
static pthread_mutex_t lock = PTHREAD_MUTEX_INITIALIZER;
static pthread_cond_t not_empty = PTHREAD_COND_INITIALIZER;
static pthread_cond_t not_full  = PTHREAD_COND_INITIALIZER;

static void put(int v) {
    pthread_mutex_lock(&lock);
    while (count == BUF_SIZE) pthread_cond_wait(&not_full, &lock);
    buf[in] = v; in = (in + 1) % BUF_SIZE; count++;
    pthread_cond_signal(&not_empty);
    pthread_mutex_unlock(&lock);
}
static int get(void) {
    pthread_mutex_lock(&lock);
    while (count == 0) pthread_cond_wait(&not_empty, &lock);
    int v = buf[out]; out = (out + 1) % BUF_SIZE; count--;
    pthread_cond_signal(&not_full);
    pthread_mutex_unlock(&lock);
    return v;
}
static void *producer(void *arg) {
    int id = *(int *)arg;
    for (int i = 0; i < ITEMS; i++) put(id * 100 + i);
    return NULL;
}
static void *consumer(void *arg) {
    (void)arg;
    for (int i = 0; i < ITEMS * 2; i++) printf("consume %d\n", get());
    return NULL;
}
int main(void) {
    pthread_t p[2], c; int id[2] = {1, 2};
    pthread_create(&c, NULL, consumer, NULL);
    pthread_create(&p[0], NULL, producer, &id[0]);
    pthread_create(&p[1], NULL, producer, &id[1]);
    pthread_join(p[0], NULL); pthread_join(p[1], NULL); pthread_join(c, NULL);
    return 0;
}
```

```bash
gcc -O1 -g -pthread pc.c -o pc
./pc | sort -n | head -8
./pc | wc -l
```

预期两条生产者分别产出 100–111 和 200–211，共 24 行，`wc -l` 输出 24。**看到什么说明什么**：消费者在 `count == 0` 时睡眠，生产者被 `not_full` 唤醒后继续；每个资源恰好被消费一次，没有死锁或重复。把两个 `while` 改成 `if`，这次运行多半仍“看起来正常”——**这是最危险的失败**，虚假唤醒或被抢走资源只在特定时序出现；可改成 3 个消费者、缓冲区调成 1 再反复跑。

**常见失败原因**：只在 wait 处加锁、唤醒者不拿锁，谓词改变没有互斥保护；漏掉 signal 导致等待者永久睡；`pthread_cond_timedwait(&c, &m, &ts)` 的 `ts` 是 `CLOCK_REALTIME` 的**绝对时间**，误按相对秒填会立刻超时。

<br>

### 实验三：用 `strace` 看 `futex`，再加可选检测工具

```bash
strace -f -e trace=futex -o pc.futex ./pc > /dev/null
head -20 pc.futex
```

预期片段（地址、线程号因环境而异）：

```text
[pid  12345] futex(0x7f..., FUTEX_WAIT_PRIVATE, 0, NULL) = 0
[pid  12346] futex(0x7f..., FUTEX_WAKE_PRIVATE, 1) = 1
```

**看到什么说明什么**：`FUTEX_WAIT_PRIVATE` 是条件变量睡眠（超时地址为 `NULL` 表示永久等）；`FUTEX_WAKE_PRIVATE` 是 signal 的唤醒，第三个参数 1 表示最多唤醒 1 个。**futex 不是“锁系统调用”**：它就是一块用户态内存地址加内核等待队列，glibc 无竞争时只用原子指令，不进内核；只有需要等待/唤醒才发系统调用。`_PRIVATE` 表示只在同进程线程间共享。`strace` 会改变时序，等待变多很正常。

**可选检测**：`gcc -fsanitize=thread -g -O1 -pthread race.c -o race_tsan && ./race_tsan` 能让 TSan 直接报 `data race`；WSL 若遇内存映射错误，用 `setarch "$(uname -m)" -R ./race_tsan`。**工具不报不代表没有竞态**。

<br>

## 开发启示

***
### 启示一：条件变量三件套——同一把锁、while、改完就通知

**现象**：代码在开发机压测正常，上线偶发线程“卡死”或读到空缓冲区，日志里看不出谁错了。

**底层原因**：`if` 只判断一次，遇到虚假唤醒或醒来前资源被抢走就越过条件；谓词在 wait 外修改却未持同一把锁会丢唤醒；改了条件忘 signal，等待者永远睡。**错在时序，不在逻辑**。

**可操作动作与面试答法**：锁 → while（谓词）→ cond_wait 是标准模板；所有读写谓词的线程持同一把 mutex；改变谓词后按语义 signal/broadcast。面试被问“条件变量为什么必须配锁”，答：**判断和睡眠之间有窗口，必须靠“原子地释放锁并睡眠”消除丢失唤醒；醒来后还要在 while 里复查谓词**。被问“if 行不行”，答：不行，是正确性问题。

<br>

### 启示二：锁粒度是设计题，先保证正确再谈性能

**现象**：加锁后正确但吞吐下降；为提速去掉锁，偶发数据错乱更难查。

**底层原因**：持锁越久，其他线程串行等待越久；锁内做 I/O、`malloc`、回调、`printf` 会放大不确定性。锁拆太细，多把锁的获取顺序不当又引入死锁（下一篇主题）。自旋锁在持锁者睡眠时把等待者变成 CPU 空转。

**可操作动作与面试答法**：先做“最小正确临界区”——只把必要读写包进来，拷贝、日志、计算移到锁外；热点计数器用 `atomic_fetch_add`；只在**持锁极短且不会睡眠**时考虑自旋锁；读写锁要在真实负载下测。面试答法：**互斥锁让等待者睡眠，适合可能睡眠或较长的临界区；自旋锁让等待者空转，适合极短且不能睡眠的内核路径；没有绝对更快，只有是否匹配**。

<br>

## 小结与下一篇预告

***
回到开头：`counter++` 会丢更新，是因为读-改-写不是原子操作，竞态本质是调度时序问题；**互斥锁让临界区互斥，自旋锁用忙等替代睡眠，适用场景不同**；**条件变量必须配同一把锁，等待放在 while 里**，因为锁只负责互斥，条件变量只负责“等谓词变真”；信号量是资源计数，没有锁的所有权；CAS 是乐观原子更新，要面对 ABA、重试和内存序。

下一篇讲**死锁**：从一把锁变成两把锁，“正确”的代码也会互相等待。我们会用 gdb 亲眼看到两个线程各自卡在 futex 上，再谈如何预防、避免和排查。

<br>

**自测**：

1）条件变量为什么必须和互斥锁一起用？`pthread_cond_wait` 返回时锁是什么状态？

<details>
<summary>点击查看问题 1 答案</summary>

因为“检查谓词”和“进入睡眠”必须原子。不配锁时，线程判断条件成立后、调用 wait 前，另一个线程改了条件并发 signal，此时没有等待者，signal 丢失，当前线程随后睡下去，这就是丢唤醒。`pthread_cond_wait` 内部释放 mutex 并进入等待队列，**返回前重新获取 mutex**；调用前必须持锁，返回后也持锁。POSIX 允许虚假唤醒，所以醒来后要在 while 里重新检查。

</details>

<br>

2）`pthread_mutex` 和 `pthread_spinlock` 该怎么选？

<details>
<summary>点击查看问题 2 答案</summary>

互斥锁竞争时让线程睡眠，等待时不占 CPU，适合临界区可能较长或会睡眠的场景，是默认选择。自旋锁失败时忙等，适合临界区极短、绝不做 I/O/`malloc`/`printf`/等条件的场景，常见于内核不能睡眠的上下文。单核用户态用自旋锁通常没好处：持有者被抢占后，等待者只能空转。自旋锁不可递归、不跨进程。选型看**临界区长度和能否睡眠**。

</details>


