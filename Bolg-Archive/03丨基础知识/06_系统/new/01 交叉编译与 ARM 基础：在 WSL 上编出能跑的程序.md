# 01 交叉编译与 ARM 基础：在 WSL 上编出能跑的程序

> 所属阶段：第一阶段 · 先打主干 ｜ 优先级：S ｜ 实验环境：WSL2
> [返回大纲](<00 大纲.md>)

<br>

## 场景问题

***

你在 WSL 里写了一个普通 C 程序，`gcc hello.c -o hello` 运行正常。要上 ARM Linux 板子时，你把 `hello` 拷过去，板上回你：

```text
bash: ./hello: cannot execute binary file: Exec format error
```

同事让你用交叉编译器。你装上 `gcc-aarch64-linux-gnu`，改成 `aarch64-linux-gnu-gcc` 重新编译，`file` 看确实是 ARM 了。拷到板上再运行：

```text
bash: ./hello_arm: No such file or directory
```

文件明明在，`ls` 能看到，权限也有，怎么“没有这个文件”？两个报错对应两个问题：**产物是不是目标机能执行的格式**，以及**执行时还依赖目标机上的什么**。下面在 WSL 上复现它们，并讲清 ABI、sysroot、动态链接器和 ARM 基础。

<br>

## 核心概念

***

### 交叉编译：编译的地方和运行的地方不是一台机器

在一类机器上编译、在另一类机器上运行，叫**交叉编译**。编译器运行的机器是 host，产物运行的机器是 target；本例 host 是 WSL2 的 x86_64，target 是 AArch64 Linux。`gcc` 本身只是驱动：`gcc-aarch64-linux-gnu` 提供的 `aarch64-linux-gnu-gcc` 挂的是 AArch64 后端、汇编器和链接器，所以同一份源码换一个带前缀的编译器，就得到另一种指令集的文件。

为什么不直接在板子上编译？板端 CPU 慢、内存小，常只有精简 rootfs、没有编译器；开发机编译更快，工具链和 libc 版本也可固定、可复现。并非所有 ARM Linux 板都不能本地编译，但项目通常仍选交叉编译。

### ABI 与 sysroot：目标机的合同

ISA 回答“有哪些指令”，**ABI（应用二进制接口）回答“分开编译的代码怎么对接”**：参数和返回值放哪些寄存器、谁保存寄存器、类型大小与对齐、结构体布局、符号命名等。`aarch64-linux-gnu` 是 64 位 LP64、AAPCS64 调用约定；`arm-linux-gnueabihf` 是 32 位 ILP32、EABI 加硬浮点约定。WSL 的 x86_64 同为 LP64，`sizeof(long)` 一样，但寄存器和调用约定不同，二进制互不兼容。

交叉编译器还需要目标机的头文件、启动文件、libc 和动态链接器，这一整套按目标机视角组织的目录叫 **sysroot**。Ubuntu 的交叉包通常放在 `/usr/aarch64-linux-gnu`，`--sysroot=/path` 可以覆盖，厂商 SDK 往往用它指定 rootfs。**不要**把本机路径喂给交叉编译器：`-I/usr/include` 会读到 x86 的系统头文件，`-L/usr/lib/x86_64-linux-gnu` 会链接到 x86 库，常见报错是 `skipping incompatible ... file in wrong format`。头文件、库、loader 必须是同一目标 ABI 的一套。

### 动态链接：内核只负责交给 loader

动态链接程序的 ELF 里有一个 `PT_INTERP`，内容是解释器的路径，例如 `/lib/ld-linux-aarch64.so.1`。执行路径是：

```text
execve → 内核检查 ELF、映射段 → 发现 PT_INTERP，装载动态链接器
       → loader 按 DT_NEEDED 找 libc.so.6 → 重定位、初始化 → 跳到程序入口
```

内核并不替你解析 `printf` 在哪个库，那是 loader 的工作。`readelf -l` 的 `INTERP` 段给出解释器，`readelf -d` 的 `NEEDED` 给出依赖库。glibc loader 查找 `DT_NEEDED` 的大致顺序是：可执行文件的 `DT_RPATH`（无 `DT_RUNPATH` 时）→ `LD_LIBRARY_PATH` → `DT_RUNPATH` → `/etc/ld.so.cache` → 默认目录（如 `/lib`、`/usr/lib`）。

**面试答“动态库在板端怎么找”**，就按这个顺序说，再补工程做法：放标准目录并 `ldconfig`，或用 `-Wl,-rpath,'$ORIGIN/../lib'` 指向安装目录下的库；`LD_LIBRARY_PATH` 只适合临时排查。`ldd` 是借助动态链接器试跑的诊断工具，**在 x86 的 WSL 上对 AArch64 程序得不到可用结果**，下面验证。

### “No such file or directory” 其实是缺 loader

内核执行 `execve("./hello_arm")` 时：文件找到了，架构也对；接着要打开 `PT_INTERP` 指定的 `/lib/ld-linux-aarch64.so.1`，板子上没有；`execve` 返回 `ENOENT`，shell 把它翻译成“没有那个文件或目录”。**报错的主体是程序依赖的动态链接器，不是你的 ELF。** 所以 `ls` 成功和这个报错并不矛盾。

先 `file hello_arm`，或用 `aarch64-linux-gnu-readelf -l hello_arm | grep -A1 INTERP` 确认解释器路径；修复方向是把同一套 SDK 的 loader 和 libc 部署到目标 rootfs，或对简单工具静态链接。若报 `version 'GLIBC_2.34' not found`，则是 loader 找到了但目标 libc 太旧，属于符号版本不匹配。顺便区分：架构不对报 `Exec format error`，权限不足报 `Permission denied`，脚本因 CRLF 报 `bad interpreter: No such file or directory`。

### 静态链接与动态链接

| 对比项 | 静态链接（`-static`） | 动态链接（默认） |
| --- | --- | --- |
| 库代码 | 复制进可执行文件 | 留在 `.so`，运行时映射 |
| ELF 特征 | 无 `PT_INTERP`、无 `NEEDED libc` | 有解释器路径和依赖 |
| 体积 | 大（glibc 静态版数百 KB 起） | 小（几十 KB 级） |
| 部署 | 单文件，依赖少 | 依赖目标机的 loader 与库版本 |
| 更新与共享 | 库更新要重链接；libc 代码页不共享 | 多进程共享库代码；替换 `.so` 可统一更新 |

**静态链接不等于“没有 libc”**：libc 代码被复制进来了，`printf` 仍通过系统调用输出，只是运行时不用找 loader。静态 glibc 在用到 NSS 函数（如 `getpwnam`）时可能提示需要运行时共享库，本篇 hello 不受影响。

### ARM 的必要直觉

面试说“ARM 和 x86 的区别”，至少讲三层：

- **指令集**：AArch64 是 load/store 架构，运算在寄存器之间，访存用 `ldr`/`str`；有 31 个通用 64 位寄存器 `X0–X30`（低 32 位写作 `W0–W30`），另有 `SP`、`PC`。
- **调用约定**：AArch64 前 8 个整数/指针参数放 `X0–X7`，其余压栈，返回值在 `X0`，`X19–X28` 被调用者保存；`X30` 是链接寄存器，`bl` 把返回地址写入它，`ret` 从它返回。x86-64 SysV 用 `RDI、RSI、RDX、RCX、R8、R9` 传前 6 个参数，返回在 `RAX`。
- **内存模型**：x86-64 较强（TSO），AArch64 较弱，允许更多读写重排。**x86 上“碰巧能跑”的无锁代码搬到 ARM 可能出错**，这正是 02 篇 C11 atomics 与内存序的引子。

不用死记寄存器做应用开发，但读反汇编、看崩溃、理解“同一段 C 为什么汇编不同”时需要它。别只答“ARM 是 RISC、x86 是 CISC”。

### 工具分工

`file` 看架构、位宽、字节序、动态/静态、interpreter 和是否 stripped；`readelf -h/-l/-d` 分别看 ELF 头、段（含 `INTERP`）、动态段（含 `NEEDED`/`RUNPATH`）；`readelf -S/-s` 看节表与符号；`objdump -d` 反汇编；`strip` 删除符号和调试信息。Ubuntu 的 `readelf` 一般能读多种架构，若提示不支持就用 `aarch64-linux-gnu-readelf`。gcc 默认生成 PIE，所以 `readelf -h` 的 `Type` 常是 `DYN`，但 `file` 仍说它是可执行文件——**`DYN` 不等于共享库**，是否动态链接要看 `INTERP` 和 `NEEDED`。

<br>

## 动手实验（WSL）

***

### 目标与环境

在 WSL2（x86_64）用交叉工具链编译 `hello`，用 `file`、`readelf` 检查，看 `ldd` 失败、静态链接的区别，并用可选的 QEMU 用户态模拟器运行 ARM 程序、复现缺 loader 报错。环境：WSL2 Ubuntu 22.04/24.04，可联网并用 `sudo`：

```bash
uname -m                                       # 预期 x86_64
sudo apt update
sudo apt install -y gcc-aarch64-linux-gnu qemu-user-static
aarch64-linux-gnu-gcc --version | head -1
```

`qemu-user-static` 只用于可选的用户态模拟：它翻译单个 Linux 程序的指令和系统调用，不需要内核镜像、整机或开发板。以下均为**预期输出示例（因环境而异）**，地址、BuildID、版本号和大小都会不同。

### 步骤一：同一份源码，两个目标

```bash
mkdir -p ~/os-lab/01 && cd ~/os-lab/01
cat > hello.c <<'EOF'
#include <stdio.h>
#include <unistd.h>

int main(void)
{
    printf("hello, pid=%d, sizeof(long)=%zu\n", (int)getpid(), sizeof(long));
    return 0;
}
EOF

gcc -O2 -Wall hello.c -o hello_x86
aarch64-linux-gnu-gcc -O2 -Wall hello.c -o hello_arm
./hello_x86
file hello_x86 hello_arm
```

预期输出示例：

```text
hello, pid=12345, sizeof(long)=8
hello_x86: ELF 64-bit LSB pie executable, x86-64, dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, ...
hello_arm: ELF 64-bit LSB pie executable, ARM aarch64, dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, ...
```

直接 `./hello_arm` 通常报 `Exec format error`；若 binfmt 已被 QEMU 注册，会更早转成缺 loader 的 “No such file or directory”。两种表现都正常，以 `file`/`readelf` 为准。

**看到什么说明什么**：同一份源码，一个是 `x86-64`，一个是 `ARM aarch64`；两者都动态链接，但 interpreter 路径不同。目标机必须在后者这个路径上放对链接器。

### 步骤二：用 readelf 看架构、解释器、依赖

```bash
readelf -h hello_arm | grep -E 'Class:|Data:|Machine:|Type:|Entry point'
readelf -l hello_arm | grep -A1 INTERP
readelf -d hello_arm | grep -E 'NEEDED|RPATH|RUNPATH'
```

预期输出示例：

```text
  Machine:                           AArch64
  Type:                              DYN (Position-Independent Executable file)
  Entry point address:               0x...
      [Requesting program interpreter: /lib/ld-linux-aarch64.so.1]
 0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

**看到什么说明什么**：`Machine: AArch64` 说明交叉编译成功；`Type: DYN` 是默认 PIE 的表现，不是共享库；内核要去找 `/lib/ld-linux-aarch64.so.1`；依赖只有 `libc.so.6`，且没有 `RPATH`/`RUNPATH`，所以板上必须把它放在 loader 的默认搜索路径或 `ld.so.cache` 里。若 `readelf` 报不支持的架构，改用 `aarch64-linux-gnu-readelf`。

### 步骤三：让 ldd 失败——它查的是本机视角

```bash
ldd hello_x86
ldd hello_arm; echo "exit=$?"
```

预期输出示例：

```text
libc.so.6 => /lib/x86_64-linux-gnu/libc.so.6 (0x00007f...)
/lib64/ld-linux-x86-64.so.2 (0x00007f...)

not a dynamic executable
exit=1
```

不同版本的措辞可能是 `not a dynamic executable`，也可能提示格式或架构问题，重点是**它给不出这个 ARM 程序可用的依赖列表**。`ldd` 会借助本机动态链接器以特殊模式“试跑”ELF，x86 loader 读不懂 AArch64。交叉查依赖用 `aarch64-linux-gnu-readelf -d`，运行交给目标机或 QEMU。

### 步骤四：静态链接，拿掉解释器

```bash
aarch64-linux-gnu-gcc -O2 -static hello.c -o hello_arm_static
file hello_arm_static
readelf -l hello_arm_static | grep -c INTERP
readelf -d hello_arm_static | head -3
ls -lh hello_x86 hello_arm hello_arm_static
```

预期输出示例：

```text
hello_arm_static: ELF 64-bit LSB executable, ARM aarch64, ..., statically linked, ..., not stripped
0
There is no dynamic section in this file.
```

`ls -lh` 会看到静态版约 700–800K、动态版约 17K。**看到什么说明什么**：静态版 `file` 写 `statically linked`，没有 interpreter；`INTERP` 段计数为 0，也没有动态段。目标机执行时不必先找 loader，文件自包含，但仍通过系统调用获得操作系统服务。代价是体积从几十 KB 变成几百 KB，大量静态进程还会失去 libc 代码页共享。

### 步骤五（可选）：用 qemu-user 运行 ARM 程序

```bash
qemu-aarch64-static -L /usr/aarch64-linux-gnu ./hello_arm
qemu-aarch64-static ./hello_arm_static
qemu-aarch64-static ./hello_arm; echo "exit=$?"
```

预期输出示例：

```text
hello, pid=1234, sizeof(long)=8
hello, pid=1235, sizeof(long)=8
qemu-aarch64-static: Could not open '/lib/ld-linux-aarch64.so.1': No such file or directory
exit=...
```

`-L /usr/aarch64-linux-gnu` 是告诉 QEMU 把程序请求的绝对路径（loader、`libc.so.6`）前缀到这个 sysroot 下找；它没有修改 ELF，只是模拟目标机根目录。静态版没有解释器，所以不加 `-L` 也能跑。若交叉 libc 在别处，用 `dpkg -L libc6-arm64-cross | grep 'ld-linux-aarch64'` 找到它再换 `-L`。第三条命令复现的正是板上现象：**不是 `hello_arm` 不在，而是它要的解释器不在。**

### 步骤六：strip 与反汇编

```bash
cp hello_arm hello_arm_stripped
aarch64-linux-gnu-strip hello_arm_stripped
file hello_arm_stripped
nm hello_arm_stripped | head
aarch64-linux-gnu-objdump -d hello_arm | sed -n '/<main>:/,/^$/p' | head -20
```

预期输出示例（反汇编因编译器版本而异）：

```text
hello_arm_stripped: ELF 64-bit LSB pie executable, ARM aarch64, ..., stripped
nm: hello_arm_stripped: no symbols

0000000000000744 <main>:
 744:  a9bf7bfd  stp x29, x30, [sp, #-16]!
 75c:  94000000  bl  ...
 778:  d65f03c0  ret
```

**看到什么说明什么**：`strip` 删掉符号表、调试信息等链接和调试用的内容，机器码和动态依赖仍在，程序照常运行。`objdump` 里的 `stp x29, x30` 保存帧指针和返回地址，`bl` 发起调用，`ret` 从 `X30` 返回，正是 ABI 直觉的实物。**保留一份未 strip 的同版本二进制用于定位问题**，发布件再 strip。

### 常见失败原因

1. `apt` 找不到包：先 `sudo apt update`，确认启用 `universe`；`qemu-aarch64-static: command not found` 则是没装 `qemu-user-static`。
2. `ldd hello_arm` 失败是预期；`qemu -L` 仍缺 loader，说明 `-L` 下没有 `ld-linux-aarch64.so.1`，用 `ls`/`dpkg -L` 找真实 sysroot。
3. 静态链接报 `cannot find -lc`：重装 `gcc-aarch64-linux-gnu`（带 `libc6-dev-arm64-cross`）。

<br>

## 开发启示

***

### 启示一：看到“No such file or directory”，先查解释器

**现象**：`ls` 能看到程序、权限也对，板上却报 `No such file or directory`，换一块同型号板子可能就正常。

**底层原因**：动态链接程序执行时，内核要装载 `PT_INTERP` 指向的解释器；目标 rootfs 缺它时 `execve` 返回 `ENOENT`，shell 只能翻译成“没有那个文件”。缺 libc 或 glibc 版本不匹配，也会以缺文件或 `GLIBC_x.y not found` 的形式出现。

**可操作动作与面试答法**：`file`、`readelf -l` 看 interpreter，再 `ls` 目标机路径；部署同一套 SDK 的 loader 和 libc，或静态链接，或在 WSL 里用 `qemu-aarch64-static -L` 验证。面试答：**程序存在，但 ELF 要求的动态链接器不在目标 rootfs，内核找不到解释器，execve 返回 ENOENT。** 别只答“权限不够/路径错了”。

### 启示二：交叉编译是“工具链 + sysroot + libc 版本”的组合

**现象**：本机能链接，板上缺库；或链接时报 `skipping incompatible ... file in wrong format`；或板上报 `GLIBC_2.34 not found`。

**底层原因**：编译器按 ABI 生成代码，链接还要找目标架构的头文件、启动文件和库；运行时 loader 要能找到依赖，且目标 glibc 不能比构建时的旧。混用本机头文件/库、拼不同 SDK 的库，都会破坏这份契约。`readelf -d` 只说明构建时记了哪些 `NEEDED`，不代表板子上一定有。

**可操作动作与面试答法**：工具链与 sysroot 成对使用，记录 `gcc --version`、sysroot 路径和 rootfs 版本；用 `--sysroot` 指定目标环境，不传本机 `/usr/include` 和 x86 `.so`；查依赖用 `readelf -d`，查所需 glibc 符号版本用 `readelf -V`。QEMU 用户态能验证指令和部分系统调用，**不等于真机验证**。面试问“什么是 sysroot”，答：从目标机视角提供的头文件、库、启动文件和动态链接器集合，没有它就会用错本机头文件与库，破坏 ABI 一致性。


<br>

## 小结与下一篇预告

***

回到开头：`Exec format error` 是产物**架构不对**；换成 `aarch64-linux-gnu-gcc` 后 `file` 显示 `ARM aarch64`，说明架构对了，板上 `No such file or directory` 是因为 **`PT_INTERP` 指向的 `/lib/ld-linux-aarch64.so.1` 在目标 rootfs 中不存在**。把工具链、sysroot、libc 版本当成一套管理；用 `file`、`readelf -h -l -d` 检查产物，用 `objdump` 看指令，用 `strip` 瘦身但保留符号文件。

下一篇 **02 嵌入式 C 底层：volatile、原子、对齐与字节序**：为什么 `-O2` 下 `volatile` 的行为和你想的不一样，为什么它不能代替 `atomic`，结构体里的 padding 又会在协议解析时怎样坑你。

自测问题：

1）在 WSL 上 `ldd hello_arm` 得到 `not a dynamic executable`，是否说明它不是动态链接程序？

<details>
<summary>点击查看问题 1 答案</summary>

**不是。** `file`、`readelf` 已表明它是动态链接的 AArch64 程序。`ldd` 要借助动态链接器解析 ELF，而 WSL 用的是 x86 loader，读不懂 AArch64，才给出这种措辞。交叉查依赖用 `aarch64-linux-gnu-readelf -d`；验证运行要用目标机或 `qemu-aarch64-static -L <sysroot>`。

</details>

<br>

2）较新 Ubuntu 上动态链接的 ARM 程序拷到旧板子，报 `version 'GLIBC_2.34' not found`，原因和修复方向是什么？

<details>
<summary>点击查看问题 2 答案</summary>

目标板 rootfs 的 glibc 比构建时旧，程序需要的符号版本在目标 libc 中不存在；loader 能启动，但解析符号时版本检查失败。修复方向：用匹配板端 rootfs 的较旧工具链/sysroot 重新编译；评估整机兼容性后升级 glibc；或静态链接。可用 `readelf -V` 查看版本需求。

</details>


