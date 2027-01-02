# 06 ARM 交叉编译与 QEMU：让 reactor 离开 x86

***
> 对应原大纲：六、交叉编译、`file`／`uname -m` 架构确认、`qemu-arm -L` 运行。  
> 环境基线：Windows 上的 WSL2（典型为 x86_64），目标为 32 位 ARM hard-float（`arm-linux-gnueabihf`），QEMU 用户态模拟器 `qemu-arm`。若你的宿主或目标不同，命令前缀和模拟器要相应替换。

<br>

## 场景问题

Reactor 在本机 x86_64 的 WSL2 中构建、启动、调试都正常。现在你想把它编译成 ARM 程序，用 QEMU 验证功能。你执行了交叉编译器，生成文件也没报错，结果：

- 直接运行 `./build-arm/reactor`，Shell 说 `cannot execute binary file: Exec format error`。
- 改用 `qemu-arm ./build-arm/reactor`，又报找不到 `/lib/ld-linux-armhf.so.3`。
- 用 `uname -m` 看，还是 `x86_64`，于是怀疑“是不是交叉编译器没有生效？”
- 再试一次 CMake，发现它还是用 `/usr/bin/g++` 编译出了 x86 程序。

这些现象分别涉及**工具链选择、二进制架构、动态加载器与 sysroot、CMake 缓存**。做对“交叉编译”不只是把 `g++` 换成 `arm-linux-gnueabihf-g++`：还要确认生成的文件是 ARM、运行工具是匹配的 QEMU，并让运行时能找到目标架构的动态库。

<br>

## 核心概念

### 宿主机、目标机与编译器的三种身份

交叉编译中至少有三个不同的对象，不要混为一谈：

| 对象 | 本系列实验中的含义 | 如何确认 |
|---|---|---|
| 宿主机（host） | 运行编译器和 QEMU 的 WSL2 环境，典型为 x86_64 | `uname -m` |
| 交叉编译器本身 | 一个在 x86_64 上运行的普通程序，但输出 ARM 代码 | `arm-linux-gnueabihf-g++ -dumpmachine`、`--version` |
| 目标程序 | 交叉编译器生成的 ARM ELF 文件 | `file ./build-arm/<executable>`，或 `readelf -h` 查看 ELF 头 |

`uname -m` 报告的是**当前运行内核的机器类型**，它输出 `x86_64` 并不代表交叉编译失败；它只是在告诉你“我仍在 x86_64 宿主机上”。要确认目标程序，应看 `file` 输出（例如 `ELF 32-bit LSB pie executable, ARM, EABI5 ...`）或 `readelf -h` 的 `Machine: ARM`。`uname -m` 的价值在于确认宿主机，用于对照而不是直接验证目标文件。

`arm-linux-gnueabihf-g++ -dumpmachine` 应输出类似 `arm-linux-gnueabihf`，表示这份 GCC 的目标三元组。这个前缀不是随机名字：

- `arm`：目标指令集为 ARM（此处是 32 位 ABI，并非 `aarch64` 的 64 位 ARM）；
- `linux`：目标系统为 Linux；
- `gnueabihf`：GNU EABI，hard-float（硬件浮点 ABI）约定；
- `g++`：C++ 编译器驱动。

如果宿主是 x86_64，而用普通 `g++`，得到的是 x86_64 ELF；用 `arm-linux-gnueabihf-g++`，编译器在 x86_64 上运行，目标产物是 ARM。若目标其实是 64 位 ARM，则应使用 `aarch64-linux-gnu-g++` 与 `qemu-aarch64` 等对应工具，不能把 `arm-linux-gnueabihf` 的产物交给 `qemu-arm` 之外的错误组合。

### CMake 交叉编译：在配置阶段选择工具链

CMake 不靠“你在命令行里碰巧加了什么编译参数”来决定编译器，而是读取工具链设置。最清晰的方式是提供一个 toolchain file，并在**第一次配置**时用 `-DCMAKE_TOOLCHAIN_FILE=...` 指定。可以把下面的内容保存到 `/tmp/linux-lab/arm-linux-gnueabihf.toolchain.cmake`（也可以放进项目的 cmake 目录，由团队维护）：

```cmake
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(CMAKE_C_COMPILER arm-linux-gnueabihf-gcc)
set(CMAKE_CXX_COMPILER arm-linux-gnueabihf-g++)

set(CMAKE_FIND_ROOT_PATH /usr/arm-linux-gnueabihf)
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
```

逐项理解：

- `CMAKE_SYSTEM_NAME Linux` 告诉 CMake 在做交叉编译（当它不同于宿主时），并影响它寻找目标库和运行测试的策略。
- `CMAKE_SYSTEM_PROCESSOR arm` 描述目标处理器；具体用哪套浮点 ABI、指令集仍主要由编译器三元组和编译选项决定。
- `CMAKE_C_COMPILER`、`CMAKE_CXX_COMPILER` 指向交叉编译器命令。若项目只启用 C++，C 编译器不一定被使用，但 CMake 项目默认可能启用两种语言，写全可避免误用主机编译器。
- `CMAKE_FIND_ROOT_PATH` 指向目标 sysroot 的常见位置；下面几个 `MODE_*` 让 `find_package`、头文件和库查找以目标根目录为主，而 `PROGRAM` 仍可找宿主机上运行的工具。Debian／Ubuntu 交叉工具链的库常位于 `/usr/arm-linux-gnueabihf`，具体路径以本机安装为准。
- **工具链文件在第一次配置时确定编译器，相关值会进入 `CMakeCache.txt`。** 对一个已经用 x86 编译器配置过的目录再传 `-DCMAKE_TOOLCHAIN_FILE=...`，不保证把缓存里的编译器、链接器、库搜索结果全部换掉；最稳妥是使用全新的 `build-arm` 目录。若 `build-arm` 已经存在旧缓存，换一个新目录名，或在确认它只是本次实验的构建产物后删除重配。

配置与构建命令：

```bash
cmake -S . -B build-arm \
  -DCMAKE_TOOLCHAIN_FILE=/tmp/linux-lab/arm-linux-gnueabihf.toolchain.cmake
cmake --build build-arm -j"$(nproc)"
```

配置输出里可检查编译器标识和 CMake 的 compiler detection；配置完成后还可查缓存：

```bash
grep -E '^CMAKE_(C|CXX)_COMPILER:' build-arm/CMakeCache.txt
```

预期路径包含 `arm-linux-gnueabihf-g++`／`gcc`，而不是 `/usr/bin/g++`。若仍然显示主机编译器，或配置报告编译器测试失败，先不要反复构建；检查是否复用了旧目录、toolchain 文件路径是否拼错、交叉编译器是否真的在 PATH 中。项目若依赖第三方库，还需要**目标架构的库和头文件**位于 sysroot；不能把宿主机 x86 的 `.a`／`.so` 直接链进 ARM 程序，缺少依赖时通常应在配置阶段得到明确的 `find_package`／查找错误，而不是侥幸通过。

### QEMU 用户态与 sysroot：谁来加载 ARM 动态程序

交叉编译出来的程序不能直接由 x86_64 内核执行（除非配置了额外的 binfmt_misc 处理，实验不依赖这种系统级设置）。`qemu-arm` 是 QEMU 的**用户态模拟器**：它读取 ARM ELF，把 ARM 指令翻译执行，并把系统调用转交给宿主 Linux 内核。它不是 `qemu-system-arm` 那种带虚拟主板、内核和设备的整机模拟；没有自己的客户机内核，主要适合验证程序的用户态功能。

一个动态链接的 ARM ELF 中记录了动态加载器（interpreter）的路径，常见为 `/lib/ld-linux-armhf.so.3`。这个路径是**目标系统视角的路径**，而你的 x86_64 WSL2 根文件系统下没有同名 ARM 加载器；它安装在前缀 `/usr/arm-linux-gnueabihf` 下，例如：

```text
/usr/arm-linux-gnueabihf/lib/ld-linux-armhf.so.3
```

`qemu-arm -L /usr/arm-linux-gnueabihf ./prog` 中的 `-L` 设置的是 ELF 加载器／库的前缀（相当于 `QEMU_LD_PREFIX`），让 QEMU 在这个目录下寻找目标动态加载器和目标库。于是 `/lib/ld-linux-armhf.so.3` 会按前缀找到对应文件；找不到时，QEMU 报“Could not open '/lib/ld-linux-armhf.so.3'”等错误。**这不是简单地把宿主 `/lib` 换成前缀的全部文件系统**：它主要影响加载器和库的查找；程序运行时请求的配置、数据文件路径仍要按你的程序语义和运行目录准备。

如果程序是静态链接的，可能没有动态加载器，`-L` 的缺失不一定触发同类错误；但项目若仍动态链接 libstdc++／libc，就需要目标库。是否动态链接以 `file` 输出里的 `dynamically linked`、`statically linked` 或 `readelf -l` 的 interpreter 为准。交叉编译工具链一般会提供 ARM 版 libc 和 libstdc++；若缺失，需安装对应交叉运行时库，而不是把 x86 库复制到前缀下。

`file` 的输出可能包含 `interpreter /lib/ld-linux-armhf.so.3`；这里的路径是二进制所要求的默认路径，不等于 QEMU 一定要从宿主根目录找它，`-L` 就是用来指定前缀的。若本机交叉工具链的 sysroot 安装位置不同，可用：

```bash
find /usr -name 'ld-linux-armhf.so.3' 2>/dev/null
```

找到加载器后，取它上面两级的目录作为 `-L` 前缀（例如路径为 `<prefix>/lib/ld-linux-armhf.so.3` 时，前缀是 `<prefix>`）；不要照抄别人的机器路径。

### QEMU 跑通能证明什么，不能证明什么

- **能证明**：这个二进制是 QEMU 能解析的目标架构 ELF，动态加载器和目标库在给定前缀下可找到，程序启动路径、基本协议功能在这个用户态模拟环境中能走到。
- **不能证明**：真实 ARM 开发板上一定能运行；真实内核版本、设备驱动、硬件浮点实现、交叉 libc 差异、架构扩展（如 NEON 可用性）都可能不同。
- **不能证明**：性能、延迟、吞吐和真实硬件一致。QEMU 的指令翻译、系统调用转发和调度时序与真实板卡差别很大；`timeout`／`top`／`strace` 在 QEMU 下的数字不能直接外推到真实设备。
- **不能证明**：`file` 显示 ARM 就说明程序逻辑正确。`file` 只读取格式头；功能正确还要启动、请求、日志和测试。

因此，QEMU 是“尽早验证交叉编译产物和基本功能”的工具，不应替代最终在目标硬件或目标板卡环境上的验证。

<br>

## 动手实验

### 实验目标

1. 验证交叉编译器和 QEMU 的用户态工具链是否可用。
2. 用一个独立小程序观察 ARM ELF、`file`、`uname -m` 与 `qemu-arm -L`。
3. 用 CMake toolchain file 为 Reactor 配置、构建出 ARM 版本，并检查缓存里的编译器。
4. 通过 QEMU 运行 Reactor，结合日志、`ss`、`timeout` 判断“格式正确”和“功能可运行”。

### 环境与工具

```bash
uname -m
command -v arm-linux-gnueabihf-g++
command -v arm-linux-gnueabihf-gcc
command -v qemu-arm
arm-linux-gnueabihf-g++ --version
arm-linux-gnueabihf-g++ -dumpmachine
qemu-arm --version
```

在典型的 Debian／Ubuntu 系 WSL2 上，`arm-linux-gnueabihf-g++` 通常由 `g++-arm-linux-gnueabihf` 等交叉编译包提供，`qemu-arm` 通常来自 `qemu-user`；不同发行版的包名和版本可能不同。命令不存在时先按系统包管理器安装对应包，不要用普通 `g++` 或 `qemu-system-arm` 硬替代。`uname -m` 输出 `x86_64` 是正常宿主；`-dumpmachine` 应输出 ARM 目标三元组。

<br>

### 步骤一：先交叉编译一个不依赖项目的小程序

先用最小程序确认问题不在 Reactor：

```bash
cat > /tmp/linux-lab/arm_hello.cpp <<'CPP'
#include <iostream>

int main() {
    std::cout << "hello from ARM" << std::endl;
    return 0;
}
CPP
arm-linux-gnueabihf-g++ -std=c++17 -g -O2 -Wall -Wextra \
  /tmp/linux-lab/arm_hello.cpp -o /tmp/linux-lab/arm_hello
file /tmp/linux-lab/arm_hello
```

典型输出包含：

```text
arm_hello: ELF 32-bit LSB pie executable, ARM, EABI5 version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-armhf.so.3, ...
```

`ARM`、`EABI5`、`dynamically linked`、interpreter 是关键字段；PIE、BuildID 等字符串及字节序细节可能不同。若 `file` 显示的是 `x86-64`，说明用了错误的编译器；若显示 `ARM aarch64`，说明目标是 64 位而工具链组合不一致。

现在用 QEMU 运行（先确认下面 sysroot 前缀存在于你的机器；Ubuntu/Debian 常见路径如下）：

```bash
qemu-arm -L /usr/arm-linux-gnueabihf /tmp/linux-lab/arm_hello
echo "exit=$?"
```

预期打印 `hello from ARM`，退出码 `0`。如果报 `Could not open '/lib/ld-linux-armhf.so.3'`，按核心概念中 `find /usr -name 'ld-linux-armhf.so.3'` 找到真实前缀后，把 `-L` 改成对应目录再试；不要急着改 `/etc` 或复制 x86 库。也可以先用 `arm-linux-gnueabihf-g++ -print-sysroot` 查看交叉工具链报告的 sysroot，再据此定位。如果 `-L` 后的路径存在但 QEMU 仍报缺其他 `.so`，先看具体缺少的文件名，确认对应的 ARM 运行库是否安装。

还可以用宿主对比命令观察架构：

```bash
uname -m
```

它显示宿主（如 `x86_64`），不因你在同一条 Shell 中交叉编译了 ARM 程序而改变。**这正是 `file` 与 `uname -m` 的分工：前者看目标文件，后者看当前内核环境。** 可选地运行 `readelf -h /tmp/linux-lab/arm_hello | grep -E 'Class|Machine|Type'`，会看到 `ELF32`、`ARM` 等 ELF 头信息。

<br>

### 步骤二：准备工具链文件并配置 Reactor 的 ARM 构建

先创建这个只用于实验的工具链文件：

```bash
cat > /tmp/linux-lab/arm-linux-gnueabihf.toolchain.cmake <<'CMAKE'
set(CMAKE_SYSTEM_NAME Linux)
set(CMAKE_SYSTEM_PROCESSOR arm)

set(CMAKE_C_COMPILER arm-linux-gnueabihf-gcc)
set(CMAKE_CXX_COMPILER arm-linux-gnueabihf-g++)

set(CMAKE_FIND_ROOT_PATH /usr/arm-linux-gnueabihf)
set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)
set(CMAKE_FIND_ROOT_PATH_MODE_PACKAGE ONLY)
CMAKE
```

进入 Reactor 源码根目录，**使用新的 `build-arm`** 配置（不要复用之前原生构建的 `build`）：

```bash
cd ~/src/reactor
pwd
ls -la CMakeLists.txt
cmake -S . -B build-arm \
  -DCMAKE_TOOLCHAIN_FILE=/tmp/linux-lab/arm-linux-gnueabihf.toolchain.cmake
echo "configure exit=$?"
```

如果 `build-arm` 已经存在并且是旧的配置，可能提示目录已配置但编译器不同，或看似成功却仍在用旧缓存。处理方式是改用新的目录名（如 `build-arm-2`），或在确认它只是此前 ARM 实验的构建目录后移除并重配。查看生成的缓存：

```bash
grep -E '^CMAKE_(C|CXX)_COMPILER:' build-arm/CMakeCache.txt
```

这里应看到交叉编译器路径（例如 `/usr/bin/arm-linux-gnueabihf-g++`），而不是普通 `/usr/bin/g++`。如果项目依赖第三方库，配置可能因找不到 ARM 版本的库而失败；这是交叉编译必须面对的环境问题，应补充目标 sysroot 中的依赖，或以项目提供的 ARM 依赖方案配置，不能直接拿宿主机库来掩盖。

<br>

### 步骤三：构建 ARM 版并通过 `file` 确认

```bash
cmake --build build-arm -j"$(nproc)"
echo "build exit=$?"
```

构建成功后，定位生成的可执行文件；它的路径可能因目标名和 `RUNTIME_OUTPUT_DIRECTORY` 而不同：

```bash
cmake --build build-arm --target help
find build-arm -maxdepth 3 -type f -perm -111 -print
file ./build-arm/<executable>
```

这里的 `<executable>` 要替换为上一步真实的服务目标文件。`file` 输出应出现 `ARM`（本实验为 32 位 `ARM`、`EABI5` 等）及对应的 interpreter；若仍是 `x86-64`，检查 `CMakeCache.txt`、是否误用了别的构建目录、构建输出里实际调用的编译器路径。**不要只看“构建成功”就认为产物一定是 ARM。**

`--target help` 和 `find ... -perm -111` 的输出可能包含测试二进制或生成脚本；它们只用于辅助定位，最终以 `CMakeLists.txt` 中定义的服务目标和构建日志里的链接路径为准。若生成器不支持 `help` 目标，直接跳过该命令。

若项目生成多个可执行文件（服务、测试工具等），可分别 `file` 查看；不要默认所有输出都是同一个目标架构。若 `ctest` 需要运行测试，交叉编译时 CMake 可能不会自动运行目标程序（通常需要 `CMAKE_CROSSCOMPILING_EMULATOR` 或手工通过 QEMU 执行）；本实验以直接运行服务目标为准，测试是否启用取决于项目配置，不能笼统说 `ctest` 必然可在交叉环境直接通过。

<br>

### 步骤四：用 QEMU 运行，观察真实行为

先用受限时间运行，记录日志与退出码。**执行前确认端口没有被上一份 x86 实例占用**；如果服务仍占用同一个端口，QEMU 里的程序可能因 `Address already in use` 退出，这不是架构问题。下面把日志留在 `/tmp/linux-lab/reactor-arm.log`：

```bash
timeout -k 2s 5s qemu-arm -L /usr/arm-linux-gnueabihf \
  ./build-arm/<executable> > /tmp/linux-lab/reactor-arm.log 2>&1
echo "run exit=$?"
tail -n 30 /tmp/linux-lab/reactor-arm.log
```

如果 Reactor 是持续运行的服务，5 秒后仍健康存活时通常会看到 `run exit=124`；看日志确认它是否打印了启动／监听等信息。若它立即退出，日志里可能出现缺少加载器、库、配置或端口占用等问题，应按实际错误继续查。`-k 2s` 表示 timeout 到点发送 TERM 后，如果 2 秒仍未退出，再补发 KILL；它不是诊断工具，只是实验清理保障。

若要交互式观察服务和请求，可以在终端 A 前台启动（不使用 timeout）：

```bash
qemu-arm -L /usr/arm-linux-gnueabihf ./build-arm/<executable>
```

在终端 B 查看端口和进程，并发一次实际请求（假设监听 `9417` 且协议匹配）：

```bash
ss -ltnp | grep ':9417'
ps -T -p <qemu_pid>
curl -v --max-time 3 http://127.0.0.1:9417/
```

QEMU 用户态下，宿主机内核负责实际 socket，系统调用从模拟程序转交；在 WSL2 中 `ss` 通常能看到对应的监听，但进程显示与具体实现有关。若 `curl` 已有 HTTP 响应，说明 ARM 程序在模拟环境里走到协议处理；若无响应，结合 `reactor-arm.log`、`ss`、`strace`（第 05 篇）判断，不要仅凭 `file` 已显示 ARM 就认为功能通过。实验结束在终端 A 按 `Ctrl+C` 停止前台服务，或另开终端确认 PID 后 `kill -TERM <pid>`。

<br>

### 步骤五：做一次对照总结

```bash
file ./build/<executable>        # 原生 x86 构建，路径以第 04 篇为准
file ./build-arm/<executable>    # ARM 交叉构建
uname -m                         # 宿主机架构
```

你可能看到原生程序是 `x86-64`，ARM 程序是 `ARM`，而 `uname -m` 始终是 `x86_64`。这三点共同说明：你成功用交叉编译器生成了 ARM 产物，但当前运行环境仍是 x86_64；ARM 程序需要匹配的 QEMU／目标环境来运行。`file` 和实际 QEMU 运行、日志观察分别回答“格式对不对”和“功能有没有跑起来”，两者不能互相替代。

<br>

### 常见失败原因与解决办法

| 现象 | 常见原因 | 怎么查、怎么办 |
|---|---|---|
| `arm-linux-gnueabihf-g++: command not found` | 交叉编译工具链未安装或不在 PATH | `command -v`、`arm-linux-gnueabihf-g++ --version`；按发行版安装对应交叉工具链，不要把普通 `g++` 改名冒充 |
| `qemu-arm: command not found` | 未安装 QEMU 用户态工具 | 确认 `command -v qemu-arm`；Debian／Ubuntu 通常来自 `qemu-user`，不是 `qemu-system-arm` |
| `Exec format error` 直接运行 ARM 程序 | x86_64 内核不会把 ARM ELF 当本机程序执行 | 用匹配的 `qemu-arm -L <sysroot> ./prog`；或通过项目配置好的交叉运行机制，本实验不依赖全局 binfmt 设置 |
| `qemu-arm: Could not open '/lib/ld-linux-armhf.so.3'` | `-L` 前缀错误或缺少目标动态加载器 | `find /usr -name 'ld-linux-armhf.so.3' 2>/dev/null`；用正确前缀；确认 ARM libc 运行库已安装 |
| `qemu-arm: ... Invalid ELF image for this architecture` | 二进制是 x86 或 aarch64，而用的是 `qemu-arm`；或三种架构不匹配 | `file` 看文件目标；使用 `arm-linux-gnueabihf-*` 与 `qemu-arm`；aarch64 需 `aarch64-linux-gnu-*` 与 `qemu-aarch64` |
| CMake 仍然用 `/usr/bin/g++`／产物是 x86-64 | 复用了旧构建目录的缓存，或 `-DCMAKE_TOOLCHAIN_FILE` 路径错误、未传 | 用全新构建目录；检查 `CMakeCache.txt`；确认 toolchain 文件路径存在且变量设置正确 |
| CMake 找不到依赖的库 `Could NOT find ...` | sysroot 中没有目标架构的依赖；`CMAKE_FIND_ROOT_PATH` 不匹配 | 查看完整错误；安装或交叉构建 ARM 依赖并放入 sysroot；不要把 x86 库链进去 |
| `CMakeCache.txt` 目录不匹配或缓存异常 | 把构建目录移动／复制到了别处，或沿用旧配置 | 在目标路径用全新构建目录重新配置；不要在不确定时随手递归删除 |
| QEMU 启动后报端口占用 | 已有 x86 或另一个 ARM 服务占用同端口 | `ss -ltnp \| grep ':9417'` 查归属；确认是自己的旧实验后停止，或者换端口 |
| `ctest` 在交叉编译环境中未按预期执行 | 交叉编译默认不直接执行目标二进制，测试框架需要模拟器配置 | 查项目对 `CMAKE_CROSSCOMPILING_EMULATOR` 的说明；手工 `qemu-arm` 运行测试二进制确认；不要把未运行的测试说成通过 |
| `timeout` 返回 124 就怀疑崩溃 | 服务本来就持续运行，到时限被终止 | 看日志与 `ss`；124 是限时实验的预期结果之一；若启动即退则会看到其他状态码与错误日志 |
| QEMU 下性能数字很差 | 用户态指令翻译与系统调用转发有开销，时序不同于真实硬件 | QEMU 只用于功能验证；性能请在目标硬件上测，不能用其数据做优化结论 |

<br>

## 开发启示

### 启示一：交叉编译是一条链，不是一次替换

正确的链路至少包括：**匹配目标的交叉编译器 → 生成的 ELF 架构正确 → 找到匹配的动态加载器／目标库 → 用匹配的用户态模拟器或真实板卡运行 → 用日志和请求验证功能**。只检查第一环“编译命令没报错”不够；只检查 `file` 显示 ARM 也不够。每一环都用对应的证据确认，才能区分是架构问题、sysroot 问题、程序问题还是端口问题。

### 启示二：`uname -m` 和 `file` 各看各的对象

`uname -m` 描述当前内核运行的机器架构，帮助确认宿主机；`file ./prog` 读取目标文件的 ELF 头，帮助确认交叉编译产物。**不要用 `uname -m` 输出 `x86_64` 来否定交叉编译，也不要以为 `file` 显示 ARM 就能让它在 x86_64 上直接运行。** 两者的组合才是完整图景。

### 启示三：切换工具链必须切换构建目录的“记忆”

CMake 把编译器、链接器、依赖查找结果写进 `CMakeCache.txt`，这是一份有记忆的配置。用同一构建目录在原生与交叉、不同 ABI、不同生成器之间切换，常得到难以解释的旧缓存行为。为不同目标使用独立构建目录，并在配置后检查缓存里的编译器，是最省时间的做法。交叉依赖也必须来自目标架构，而不是“能链上就行”。

### 启示四：QEMU 验证功能边界，不替代真实硬件

QEMU 用户态能让 ARM 程序在 x86_64 WSL2 里尽早运行，适合检查交叉构建产物和基本逻辑。它不模拟真实硬件性能、外设和完整内核环境；能跑通 QEMU 只是第一层通过。要在简历或项目结论里写“支持 ARM”，还需要在目标硬件或与目标一致的环境中验证，并明确验证了哪些功能、哪些没有测。

<br>

## 小结与自测

先在 `file` 中确认 ARM、再在 QEMU 中运行，而不是用 `uname -m` 判断交叉产物；`file` 只证明格式，运行和日志才证明基本功能。CMake 通过 toolchain file 选择交叉编译器、目标系统与查找根目录，工具链与构建目录一一对应；build 目录缓存了编译器信息，所以 `build-arm` 要全新使用。`qemu-arm -L <sysroot>` 为动态链接的 ARM 程序提供加载器和库查找前缀。`qemu-arm` 与 `qemu-system-arm`、`arm-linux-gnueabihf` 与 `aarch64-linux-gnu` 不可混用；QEMU 通过不代表真实板卡和性能也已通过。

**自测问题：**

1. `file ./build-arm/prog` 显示 ARM，但 `uname -m` 显示 `x86_64`，这矛盾吗？各自说明什么？
2. `qemu-arm -L /usr/arm-linux-gnueabihf ./prog` 中的 `-L` 是做什么的？程序若报找不到 `/lib/ld-linux-armhf.so.3`，你会怎么检查？
3. 为什么已经在命令行传入 `-DCMAKE_TOOLCHAIN_FILE=...`，产物还可能是 x86-64？如何预防？
4. 能在 QEMU 中启动并响应请求，是否可以宣布“ARM 版本已完全验证”？还缺什么？

<details>
<summary>点击查看参考答案</summary>

**第 1 题**：不矛盾。`file` 读取目标 ELF 文件的头，显示它是 ARM 架构，说明交叉编译生成了 ARM 产物；`uname -m` 报告当前运行内核／宿主机的机器架构，你仍在 x86_64 的 WSL2 中运行 QEMU。两者描述的对象不同。要运行 ARM 程序需匹配的 QEMU 或目标硬件，`uname -m` 不能替代 `file` 对目标文件的检查。

**第 2 题**：`-L` 设置 QEMU 的加载器／库查找前缀，通常用于让动态链接的 ARM 程序找到目标架构的动态加载器（如 `/lib/ld-linux-armhf.so.3`）和库。出现找不到加载器时，用 `find /usr -name 'ld-linux-armhf.so.3' 2>/dev/null` 或 `arm-linux-gnueabihf-g++ -print-sysroot` 核对前缀，检查 ARM 运行库是否安装；不要通过复制 x86 库或随手修改系统根目录来“修”。

**第 3 题**：常见原因是复用了之前用宿主编译器配置过的构建目录，`CMakeCache.txt` 中仍缓存着 x86 的编译器及相关检查结果；也可能 toolchain 路径写错、未真正传入或项目设置覆盖。应在全新构建目录中配置，并检查 `CMakeCache.txt` 中的 `CMAKE_CXX_COMPILER` 和构建输出里的编译器命令；确认 toolchain 文件存在且变量正确。

**第 4 题**：不能。QEMU 用户态只验证了在模拟环境中程序能启动、目标格式和动态库查找基本正常、相关功能在这个环境中可运行。它不能证明真实 ARM 板卡上的驱动、内核特性、硬件浮点／指令扩展完全兼容，也不能代表真实性能。还需要在目标硬件或一致的目标环境中做功能、兼容性、性能和稳定性验证，并明确测试覆盖范围。

</details>
