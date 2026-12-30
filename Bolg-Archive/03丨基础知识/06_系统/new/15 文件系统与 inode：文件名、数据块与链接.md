# 15 文件系统与 inode：文件名、数据块与链接

> 所属阶段：第二阶段 · 快速补漏 ｜ 优先级：A ｜ 实验环境：WSL2

> [返回大纲](<00 大纲.md>)

## 场景问题

你 `rm` 掉了一个 20 GB 的日志文件。`du -sh` 里确实看不到它了，可 `df -h` 的已用空间没有回来。你 `lsof | grep deleted` 一看，它还挂在服务进程的某个 fd 上。

另一天，你想给 WSL 主目录里的文件在 `/mnt/c` 下做个“省空间的链接”，执行 `ln a.txt /mnt/c/...` 却得到 `Invalid cross-device link`；换成 `ln -s` 倒是成功了。再往前，面试官问过：**inode 里到底有什么？文件名存在 inode 里吗？硬链接为什么不能跨文件系统？稀疏文件为什么 `ls -l` 很大、`du` 很小？**

这些问题都指向同一个模型：**文件名在目录里，元数据在 inode 里，内容在数据块里，`open` 后还有一层独立的打开引用。** 这一篇用 WSL 的 ext4 主目录做实验，不碰 `/mnt/c` 上的仓库——那里的文件系统语义不同，容易让你把特例当规律。

## 核心概念

### VFS：系统调用下面的“统一文件接口”

Linux 要同时支持 ext4、xfs、tmpfs、overlayfs、procfs、网络文件系统……上层的 `open/read/write/stat/unlink` 却不该为每种文件系统写一遍。中间的 **VFS（Virtual File System）** 提供统一对象模型和操作接口，具体文件系统实现自己的 `inode_operations`、`file_operations`、`super_operations`、`dentry_operations`。`/proc`、`/sys` 这类伪文件系统也在 VFS 之下，只是内容由内核现场生成，不对应磁盘数据块。

```text
进程: fd 表 → struct file（偏移、标志、f_op）→ dentry（名字）→ inode（元数据）→ 数据块
                      ↑ Page Cache
   open/read/write/stat/unlink/mkdir 等系统调用
                      ↓ VFS 统一接口
        ext4 / tmpfs / overlayfs / 9p(→Windows) / procfs ...
                      ↓
            块设备驱动、后端存储或内存
```

### 超级块、inode、目录项与数据块

- **超级块（superblock）**：一个已挂载文件系统的全局元数据——块大小、总块数/空闲块数、总 inode 数/空闲 inode 数、文件系统类型、状态、日志信息等。它属于整个文件系统，不是单个文件。`stat -f` 读到的就是文件系统级信息，`df` 的容量数字也来自这里。
- **inode**：一个文件对象的元数据，**inode 号只在同一个文件系统内有效**。它包含：文件类型与权限位（`st_mode`）、属主/属组、大小、atime/mtime/ctime、**硬链接计数**、数据块位置（ext4 中常用 extents 描述逻辑范围到物理块的映射）、标志位、扩展属性/ACL 等。**它不含文件名，也不含文件内容本身**；`stat` 打印的 `st_ino` 就是 inode 号。
- **目录项 / 目录**：目录本身也是一个文件，它的数据块里存放“名字 → inode 号（以及文件类型）”的映射。**文件名住在目录的数据里**，所以同一个 inode 可以有多个名字——这就是硬链接。`. `、`..` 也是目录项。
- **dentry**：VFS 在内存里表示路径中的一个名字节点（name、parent、指向 inode），由 dentry 缓存（dcache）加速路径查找；它是内存对象，不是磁盘上的目录项本身。磁盘上的“目录项”就是目录文件内容里的一条记录。

inode 数量在 ext4 格式化时就预先分配好了（`mkfs.ext4` 时决定每多少字节一个 inode），所以**数据块还有剩余时仍可能因为 inode 耗尽而写不了文件**。`df -h` 看块，`df -i` 看 inode；这解释了另一类“磁盘没满却 `No space left on device`”。

### 路径解析：名字怎么变成 inode

打开 `/home/you/fs-lab/a.txt` 时，内核从根目录（绝对路径）或当前工作目录（相对路径）出发，逐段处理 `home`、`you`、`fs-lab`、`a.txt`：

1. 在当前目录的名字映射里查下一段名字（先查 dcache，未命中再读目录的数据块）；查不到就是 `ENOENT`。
2. 检查目录的执行权限（目录的 `x` 表示能穿过），跨过挂载点时切换到对应文件系统的超级块。
3. 若某段是符号链接，就读取链接内容并重新从所在位置解析（绝对目标从根开始，相对目标相对链接文件所在目录），嵌套过深会以 `ELOOP` 失败。
4. 最终得到目标 dentry 和 inode；`open` 再创建/复用 `struct file`，在 fd 表里返回编号。

### 硬链接与软链接：同一 inode，还是另一条路径

| 对比 | 硬链接（`ln a b`） | 符号链接（`ln -s a b`） |
|---|---|---|
| inode | 与目标**同一个 inode** | 自己**新的 inode**，内容是目标路径字符串 |
| 链接计数 | 目标 inode 的 `st_nlink` 加 1 | 目标 inode 的链接计数不变 |
| 跨文件系统 | **不行**，`EXDEV` | 可以，路径本来就是字符串 |
| 删除“原文件” | 其他名字仍可访问 | 目标不在就变成悬空链接（dangling） |
| 目录 | 普通用户通常不能给目录建硬链接 | 可以软链接到目录 |
| 占用 | 只多一条目录项，不复制数据 | 多一个 inode + 路径字符串所占的块 |

**硬链接为什么不能跨文件系统？** 目录项记录的是本文件系统内的 inode 号，inode 号只在本文件系统内有意义；`/mnt/c` 和 ext4 是两套编号空间，VFS 不能拿一个数字去另一个文件系统找 inode，因此 `ln` 返回 `Invalid cross-device link`。**软链接可以跨文件系统**，因为它按路径解析，由目标那一侧的文件系统解释。

几个操作层面的坑：

- `ln -s TARGET LINK_NAME` 的参数顺序是“目标在前、链接名在后”。写反了会生成一个指向错误名字的链接。
- 硬链接是同一个 inode 的多个名字，**没有“原文件”和“副本”之分**；`rm` 一个名字只是把 `nlink` 减一。

### unlink 之后，空间什么时候释放

`unlink("app.log")` 做两件事：删掉目录中的那条名字记录，并把 inode 的链接计数减一。**只有当链接计数为 0，且没有进程还持有这个 inode 的打开引用（文件描述符、内存映射等）时，inode 和数据块才会真正释放，`df` 的可用空间才回来。** 仅仅 `rm` 掉名字，不等于内核马上回收数据。

所以“删了日志空间没回来”的典型轨迹是：服务进程以追加方式打开了日志，日志被轮转脚本 `rm`；进程的 fd 仍指向那个 inode，继续写还会继续消耗磁盘。`du` 遍历目录树，找不到这个名字，自然统计不到；`lsof +L1` 能列出链接计数为 0 但仍打开的文件。处理方式不是“再删一次”，而是让持有者**关闭 fd**（重启/重载、重新 `open` 新日志），或截断已打开文件（`copytruncate`）；轮转应设计“新建文件 + 通知进程重新打开”。这也接上了 07 篇：**路径名、inode、打开文件描述有不同生命周期。**

### 稀疏文件与 `df` / `du` 的差异

**稀疏文件（sparse file）** 用“逻辑大小”和“实际分配的块”分离来表示空洞：`truncate -s 1G sparse.bin` 后，`ls -l`/`stat` 的 size 是 1 GiB，但一个数据块都没分配，读空洞得到零。只有真正写入的区域才占块；`du` 默认统计的是**已分配块**，`du --apparent-size` 才按逻辑大小统计。复制时若按普通方式把零都写出去，空洞会被“填实”，`cp --sparse=always`、`tar --sparse` 等会尽量保留稀疏。

`df` 和 `du` 不一致，是两类统计口径不同：

- **`df`** 看文件系统超级块的块使用情况：已用、可用、总量。包含 inode 表、日志、元数据等开销，也包含“没有名字但仍有打开引用”的块；ext4 默认给 root 保留一部分块，所以 `Total − Used` 有时大于普通用户看到的 `Avail`。
- **`du`** 从目录树出发，把每个文件**已分配的块**累加。看不到被 unlink 但仍打开的文件，不统计 inode/目录/日志开销；有权限问题会少算，多个路径分别统计时硬链接可能重复计入。

所以排查顺序应是：`df -h` → `df -i` 排除 inode 耗尽 → `du -xh` 逐层找大目录 → 怀疑“删了没释放”查 `lsof +L1` 或 `/proc/<pid>/fd`。**不要只凭 `du` 比 `df` 小就断定有人偷了空间**：reserved 块、元数据、挂载点、被删但仍打开的文件都可能造成差异。

最后只需了解：**ext4 的日志（journal，jbd2）** 主要记录元数据变更（默认 `data=ordered` 还约束数据先于相关元数据写回），用于崩溃后一致性恢复，不是内容备份；要保证落盘仍要 `fsync`，原子重命名也不等于掉电持久。

## 动手实验（WSL）

**目标**：在 ext4 上验证 inode 共享、链接计数、软硬链接差异、稀疏文件、删除但打开的空间占用。环境：WSL2 Ubuntu，普通用户即可；可选 `lsof` 用 `sudo apt-get install -y lsof`。以下输出均为预期示例，inode 号、块数、时间因环境而异。

### 步骤一：确认文件系统并建立实验目录

```bash
mkdir -p ~/fs-lab && cd ~/fs-lab
df -T .
```

**看到什么说明什么**：`df -T .` 的 Type 列应为 `ext4`。如果这里是 `/mnt/c`，请切回 WSL 的 Linux 主目录。下文所有实验都在 `~/fs-lab` 进行。

### 步骤二：stat、ls -i 与硬/软链接

```bash
printf 'hello\n' > a.txt
ln a.txt hard.txt
ln -s a.txt soft.txt
ls -li
stat -c 'inode=%i links=%h size=%s type=%F name=%n' a.txt hard.txt soft.txt
printf 'more\n' >> a.txt
cat hard.txt soft.txt
ln a.txt /dev/shm/a-hard.txt        # 预期失败：跨文件系统
rm a.txt
cat hard.txt                        # 仍可读
cat soft.txt                        # 预期失败：悬空链接
rm hard.txt
```

预期输出（示意）：

```text
131074 -rw-r--r-- 2 user user    6 ... a.txt
131074 -rw-r--r-- 2 user user    6 ... hard.txt
131075 lrwxrwxrwx 1 user user    5 ... soft.txt -> a.txt
ln: failed to create hard link '/dev/shm/a-hard.txt' => 'a.txt': Invalid cross-device link
hello
more
more
cat: soft.txt: No such file or directory
```

**看到什么说明什么**：`ls -li` 中 `a.txt` 和 `hard.txt` 的 inode 号相同、链接计数为 2；`stat` 的结果同理。软链接 `soft.txt` 有独立 inode、类型是 symbolic link、大小是目标路径 `a.txt` 的 5 个字节，计数为 1。`rm a.txt` 后硬链接仍可读（链接计数减到 1），软链接因目标名字消失而悬空。跨文件系统硬链接报 `Invalid cross-device link`（`EXDEV`）；`/dev/shm` 是 tmpfs，正好演示“不同文件系统”。**硬链接不复制数据，修改任何一个名字都改同一个 inode。**

### 步骤三：造一个稀疏文件

```bash
truncate -s 1G sparse.bin
ls -lh sparse.bin
du -h sparse.bin
du -h --apparent-size sparse.bin
stat -c 'size=%s blocks512=%b' sparse.bin
dd if=/dev/zero of=sparse.bin bs=4096 count=1 conv=notrunc
du -h sparse.bin
stat -c 'size=%s blocks512=%b' sparse.bin
```

预期输出（示意）：

```text
-rw-r--r-- 1 user user 1.0G ... sparse.bin
0       sparse.bin
1.0G    sparse.bin
size=1073741824 blocks512=0
4.0K    sparse.bin
size=1073741824 blocks512=8
```

**看到什么说明什么**：`ls -lh` 和 `du --apparent-size` 显示逻辑大小 1 GiB，但 `du -h` 和 `stat` 的 `blocks` 说明实际只分配了 0 个数据块。向开头写入 4 KiB 后，逻辑大小仍是 1 GiB，实际块变成约 4 KiB。**`du` 看“占了多少块”，`ls -l`/`stat %s` 看“文件多长”**；稀疏文件的空洞读出来是零，但并未占用磁盘。

### 步骤四：删除仍被打开的文件

在一个终端里执行（`$$` 是当前 shell 的 PID；`dd` 要往 fd 里写，结束后关闭 fd）：

```bash
cd ~/fs-lab
exec 3> held.log
rm held.log
ls -l /proc/$$/fd/3
stat -Lc 'size=%s blocks512=%b' /proc/$$/fd/3
dd if=/dev/zero of=/proc/$$/fd/3 bs=1M count=64 conv=notrunc
stat -Lc 'size=%s blocks512=%b' /proc/$$/fd/3
du -sh ~/fs-lab
df -h ~
lsof -p $$ 2>/dev/null | grep deleted   # 若已安装 lsof
exec 3>&-
df -h ~
```

预期现象（示意）：

```text
lrwx------ 1 user user 64 ... /proc/1234/fd/3 -> /home/user/fs-lab/held.log (deleted)
size=0 blocks512=0
65536+0 records in
65536+0 records out
size=67108864 blocks512=131072
此时 du -sh ~/fs-lab 不包含这 64 MiB；df 的已用空间包含了它
关闭 fd 后：df 可用空间回升约 64 MiB
```

**看到什么说明什么**：`rm` 之后目录项已经消失（`ls` 找不到），但 `/proc/$$/fd/3` 还指向 `... (deleted)` 的 inode；通过它写入 64 MiB 仍会占用数据块，`du` 看不到（没有名字可遍历），`df` 却统计到。`exec 3>&-` 关闭最后一个打开引用后，inode 和数据块才释放，`df` 的可用空间才回来（差值约 64 MiB，可能受其他写入和延迟分配影响）。**路径删除和空间释放不是同一时刻。**

### 常见失败原因

1. `Invalid cross-device link`：硬链接跨了文件系统（`/dev/shm`、`/mnt/c`）；用软链接或在同一文件系统内建硬链接。
2. `ln -s` 后 `ls -l` 显示奇怪目标：参数顺序写成“链接名 目标”了，应为 `ln -s 目标 链接名`。
3. `cat soft.txt: No such file or directory`：正常，目标 `a.txt` 已被删，软链接不阻止目标消失；不要误以为 `ln -s` 也创建了数据副本。
4. `du` 和 `ls -l` 对不上：稀疏文件的逻辑大小 ≠ 已分配块；加 `--apparent-size` 或看 `stat` 的 `blocks`。

## 开发启示

### 启示一：日志轮转别只会 `rm`，要管理“谁还开着它”

**现象**：日志文件删了，磁盘还是满的；服务继续往已删除文件里写，`df` 持续下降。

**底层原因**：`unlink` 只删名字并递减 `nlink`；进程的打开文件描述仍引用 inode，数据块不能释放。`du` 看不到无名字的 inode，`df` 看得到。

**可操作动作与面试答法**：用 `lsof +L1` 找出仍打开但已删除的文件及其进程；让进程关闭旧 fd 并重新打开新文件（通知重载/重启，或在信号处理器里重新 `open`）；若不能重开，评估 `copytruncate`（截断原文件，短时间可能丢日志）并接受风险。面试答：**“删名字不等于释放空间。文件还有打开引用时 inode 保留，要等最后一个引用关闭；用 lsof 或 /proc/pid/fd 定位，修复要落在进程重开文件上。”**

### 启示二：硬链接是 inode 的多个名字，软链接是“按路径再走一次”

**现象**：做去重备份时用硬链接省空间，跨目录/跨挂载点就失败；或者把软链接打进固件镜像，到了板子上目标路径不存在，链接悬空。

**底层原因**：硬链接共享同一 inode，只能存在于同一文件系统；软链接只是保存目标路径，解析时依赖当前根目录和挂载布局。绝对软链接在 `chroot`/不同根文件系统里可能指向错误位置；相对软链接的可移植性通常更好。

**可操作动作与面试答法**：同一文件系统内用硬链接做去重；跨文件系统或需要“指向目录/可悬空”时用软链接；固件/容器中优先相对软链接并验证目标存在。面试答：**“硬链接是同一 inode 的多个目录项，不能跨文件系统；软链接是独立 inode 存路径，可跨文件系统，但目标删除会悬空，绝对路径还受根目录影响。”**

## 小结与下一篇预告

开头的问题现在有答案了：日志删除后空间没回来，是因为**进程还打开着那个被 unlink 的 inode**，`nlink` 为 0 但引用未清；硬链接不能跨文件系统，是因为 inode 号只在本文件系统内有效；软链接是独立 inode 存路径，可跨文件系统但会悬空。文件名在目录的数据里，inode 不含名字和内容；`df` 看文件系统级块使用，`du` 看目录树中已分配的块，稀疏文件的逻辑大小与已分配块可以差很多。

下一篇讲**串口与设备文件：termios、PTY 与设备模型**：同样都是“文件”，为什么 `/dev` 下的字符设备能读写出串口数据？`termios` 在改什么，PTY 又是什么？我们会用 `socat` 造一对伪终端，在 WSL 里练习原始模式、非阻塞读和 `poll`。

自测问题：

1）inode 里有什么？文件名存在哪里？为什么硬链接不复制数据？

<details>
<summary>点击查看问题 1 答案</summary>

inode 存文件元数据：类型和权限、uid/gid、大小、时间戳、硬链接计数、数据块位置（ext4 多为 extent 映射）、标志与扩展属性等；**不含文件名和文件内容**。文件名位于目录这个特殊文件的数据块里，以“名字 → inode 号”的目录项存在。硬链接只是在目录里再写一条指向同一 inode 号的名字，并把 `st_nlink` 加 1，数据块仍只有一份，所以不复制数据；删除其中一个名字只是把计数减一，计到 0 且无打开引用时才释放。

</details>

2）为什么硬链接不能跨文件系统，软链接却可以？软链接为什么可能悬空？

<details>
<summary>点击查看问题 2 答案</summary>

硬链接的目录项保存的是“本文件系统内的 inode 号”，inode 号只在一个文件系统的命名空间里有意义，VFS 不能拿它去另一个文件系统找 inode，因此会失败（`EXDEV`）。软链接有自己的 inode，内容是目标路径字符串；解析时按路径走到目标位置再查找，因此能跨越挂载点/文件系统。若目标路径被删除、改名或挂载布局变化，软链接保存的路径就找不到对象，于是悬空；硬链接至少还有其他名字引用同一 inode，不会因为删掉其中一个名字而悬空。

</details>
