# 04 CMake 构建与运行日志：从源码到能启动

***
> 对应原大纲：六、CMake、直接编译、运行日志与 timeout。  
> 环境：WSL2、GCC／G++（支持 C++17）、CMake、Make 或 Ninja、GNU coreutils 的 `timeout`。CMake 版本和生成器不同，输出格式会略有差异。

<br>

## 场景问题

代码拉下来了，README 只写了两行：“用 CMake 构建”“启动服务”。你依次输入了 `cmake`、`make`、`./server`，有时看到 `Configuring done` 就以为成功了，有时编译通过了却不知道生成的可执行文件在哪；终于启动后，终端里没有输出，关掉终端又找不到任何日志。你开始怀疑：**构建到底完成了哪几步？进程没输出，是没启动、没写日志，还是日志被缓冲了？**

本篇把“源码到进程”拆成几个具有不同证据的阶段：

```text
CMake 配置 → 生成构建文件 → 编译与链接 → [测试] → 启动进程 → 写日志／监听端口
```

前一阶段成功不能保证后一阶段成功；后一阶段失败时，要回到它自己的证据，而不是笼统地说“构建有问题”。我们先用一个自包含的小程序验证编译器，再在 Reactor 仓库里练 CMake，最后把运行日志留下来。

<br>

## 核心概念

### 阶段一：CMake 不是编译器，它是构建系统生成器

CMake 读取 `CMakeLists.txt`，检测编译器和依赖，然后为指定生成器（例如 Unix Makefiles 或 Ninja）生成构建文件。`cmake -S . -B build` 可以理解为：

- `-S .`：源码目录（Source）是当前目录，里面应有顶层 `CMakeLists.txt`；
- `-B build`：构建目录（Binary）是当前目录下的 `build`，生成 Makefile／Ninja 文件、缓存和中间产物都放这里。

配置阶段输出类似：

```text
-- Configuring done (0.4s)
-- Generating done (0.3s)
-- Build files have been written to: /home/alice/src/reactor/build
```

这表示配置和生成成功，**通常还没有完成项目目标的编译**；它已经做了编译器可用性检查等动作。若中间出现 `CMake Error`，`Configuring done` 不应被当成成功标志，后一行往往还有错误摘要。

`-S` 和 `-B` 让源码与构建分离，好处是清理构建产物不必删除源码，也能为不同工具链创建不同目录。但**同一构建目录会缓存编译器和配置项**，切换编译器（尤其是第 06 篇的交叉编译）时，应使用全新的构建目录，例如 `build-arm`，而不是复用已有的 `build`。

### 阶段二：用 `cmake --build` 编译，而不是记死输出路径

`cmake --build build` 让 CMake 调用已经生成的构建系统，对默认目标进行编译和链接；`-j` 控制并行任务数：

```bash
cmake --build build -j"$(nproc)"
```

`$(nproc)` 在 WSL2 中返回可用的逻辑处理器数。并行能加速，但出错时不同任务的输出可能交错；排错时可临时改成 `cmake --build build -j1`，让第一个错误更清楚。并行任务也不是越多越好，内存紧张时过高的 `-j` 会触发 OOM，此时可改成较小的数字。

构建成功的典型输出以 `Built target <name>` 结束，生成的可执行文件路径由 `CMakeLists.txt` 中的 `add_executable(<name> ...)`、`RUNTIME_OUTPUT_DIRECTORY` 等决定，不能仅凭教程猜成 `build/server`。可以查看目标列表和构建产物：

```bash
cmake --build build --target help
find build -maxdepth 3 -type f -perm -111 -print
```

`--target help` 对 Makefile 生成器通常会列出可用目标；`find` 列出有执行位的文件，其中可能包括测试二进制和脚本。**最可靠的定位方式仍是阅读项目声明**：例如搜索 `add_executable`，或者看 CMake 构建日志里 `Linking CXX executable <path>` 这一行。找到了二进制不等于知道它需要什么参数、配置和端口，那些应看 README、启动脚本和源码。

若某个生成器不支持 `help` 目标，跳过该命令，直接查看 `CMakeLists.txt` 和构建输出中的链接目标即可；不要为了找二进制去猜测并执行所有带 `x` 位的文件。

### 阶段三：`ctest` 是测试运行器，不是“构建第二步”

CTest 运行项目通过 `add_test` 注册的测试。`ctest --test-dir build -N` 只列出、不执行；`ctest --test-dir build --output-on-failure` 执行并在失败时显示输出。较旧版本的 CTest 不支持 `--test-dir` 时，可以：

```bash
cd build
ctest --output-on-failure
```

注意几点：

- `ctest` 退出码为 `0` 才表示它运行的测试全部通过；出现失败通常返回非零。
- 项目没有注册测试时，可能提示 `No tests were found!!!`。这不是“测试已经通过”，而是没有测试可跑；如果原大纲要求 `ctest`，要把“没有测试”和“构建工具不支持”区分开。
- 构建成功只能说明编译和链接完成；测试通过只说明这套测试覆盖的断言通过了，都不能证明所有输入下服务正确。

### 直接编译参数：`-std=c++17 -g -O2` 分别在做什么

CMake 最终也会调用编译器。用一个不依赖项目的小例子理解常见参数：

```bash
g++ -std=c++17 -g -O2 -Wall -Wextra hello.cpp -o hello
```

- `-std=c++17`：按 C++17 标准编译（具体特性支持还取决于 GCC 版本）。
- `-g`：在二进制中生成调试信息，让 gdb 能把指令、地址和源码行、变量对应起来。
- `-O2`：开启常规优化，通常会让程序运行更快、代码体积和调试体验发生变化。
- `-Wall -Wextra`：打开常见警告；警告默认不会让构建失败，也不等于运行时一定没有错误，但值得先修掉。
- `-o hello`：指定输出文件；不写 `-o` 通常默认输出 `a.out`。输入文件里的 `...` 只是示意，不能直接复制为真实命令。

**`-g` 和 `-O2` 可以同时出现，但优化可能改变变量的存储位置，gdb 里可能看到 `<optimized out>`，源码行与执行的对应也可能被重排。** 要稳定单步调试，重新编译时可用 `-O0 -g`（CMake 中通常通过 `CMAKE_BUILD_TYPE=Debug` 或单独设置 CMAKE_CXX_FLAGS 实现，具体取决于项目配置），不要把“编译带 `-g`”误解为“无论优化等级都能看到所有局部变量”。`-O2` 下断点存在、调用栈可见，但单步和变量观察不一定符合源码顺序。

### 运行日志：先确定产生了什么，再确定去了哪里

一个服务启动后没有输出，可能是：

1. 进程根本没有启动，或启动后立即退出。
2. 程序只把关键信息写进了自己的日志文件，而不是 stdout／stderr。
3. stdout 是块缓冲，重定向到文件后内容还在缓冲区，没刷新。
4. 输出被 `>` 覆盖了上一次的内容，或者写到了当前目录下其他文件。
5. `grep` 过滤掉了真正有用的行，或只看了 stdout 没看 stderr。

因此启动时尽量把 stdout 和 stderr 一起留下：

```bash
timeout 5s ./build/<executable> > /tmp/linux-lab/reactor.log 2>&1
```

`timeout 5s` 用 GNU timeout 在 5 秒后向程序发信号（默认 SIGTERM），便于做一次性实验，避免一个前台服务永远占着终端。若程序在 5 秒内仍然存活、被 timeout 终止，退出码通常是 `124`；如果它在 5 秒内自行以其他状态退出，你会看到那个退出码。想给程序更长的清理时间并在其后强杀，可用 `timeout -k 2s 5s ...`。**124 本身只说明“到时间被终止了”，不等于崩溃，也不能证明程序健康。**

长时间运行时，通常用 `tail -f` 跟踪日志，用 `tail -F` 兼顾日志轮转。`tee` 让输出同时到屏幕和文件：

```bash
./build/<executable> 2>&1 | tee /tmp/linux-lab/reactor.log
```

默认 `$?` 是管道最后一个命令 `tee` 的退出码，不一定是服务的退出码；需要判断中间程序状态时，开启 `set -o pipefail` 或分别记录。用 `Ctrl+C` 停止前台服务时，要清楚它是否会对 `SIGINT` 做清理；更可控的测试方式仍是确认 PID 后用 `kill -TERM`（见第 02 篇）。

C/C++ 写到重定向文件的 stdout 可能被全缓冲，可能只有缓冲区满、程序正常退出或显式 flush 时才出现。看到日志“还没写”先别断言进程没执行；可以让程序按行刷新、使用无缓冲的 stderr，或在实验时缩短运行观察时间。强杀或崩溃可能丢失尚未刷新的缓冲内容。

### `timeout` 的退出码怎么看

| 退出码 | 常见含义 |
|---:|---|
| `124` | 命令在规定时间内未结束，被 `timeout` 终止（除非又发生其他退出情形） |
| `125` | `timeout` 自身出错 |
| `126` | 找到了命令但无法执行（权限或格式问题等） |
| `127` | 找不到要执行的命令 |
| 其他 | 命令自己返回的退出码；`124` 之外的具体含义要结合程序和服务日志 |

不要把 `timeout` 的输出和命令输出混在一起：`timeout` 通常不额外打印错误，错误来自被执行程序或其 stderr。看到 `exit=124` 时，看日志判断它是在正常等待请求、卡死，还是只是运行时间超过了实验设定的 5 秒。

<br>

## 动手实验

### 实验目标

1. 用直接编译验证 C++17 工具链，并读懂 `-g`、`-O2`、`-o`。
2. 在 Reactor 仓库完成 CMake 配置、构建和测试，定位实际可执行文件。
3. 用重定向、`tee`、`tail`、`grep` 留下运行日志，用 `timeout` 和退出码判断阶段结果。

### 环境与工具

```bash
mkdir -p /tmp/linux-lab
command -v g++
command -v cmake
cmake --version
g++ --version
```

如果 `g++` 或 `cmake` 不存在，先按你的 WSL2 发行版安装构建工具链；不要假设所有镜像都预装了它们。下面示意使用 `~/src/reactor` 作为仓库路径，请替换成自己的仓库；**不要不看清目录就执行递归删除或对 `build/` 以外的路径操作。**

<br>

### 步骤一：用最小的独立程序验证编译器

```bash
cat > /tmp/linux-lab/hello.cpp <<'CPP'
#include <iostream>

int main() {
    std::cout << "hello from C++17" << std::endl;
    return 0;
}
CPP
g++ -std=c++17 -g -O2 -Wall -Wextra \
  /tmp/linux-lab/hello.cpp -o /tmp/linux-lab/hello
/tmp/linux-lab/hello
echo "exit=$?"
file /tmp/linux-lab/hello
```

预期程序打印 `hello from C++17`，退出码 `0`；`file` 显示类似 `ELF 64-bit LSB pie executable, x86-64`。这证明宿主环境的编译器能生成可执行文件，但它**不证明** Reactor 能构建，后者的依赖、标准和构建规则更多。

尝试制造一次编译错误时，可以复制文件后去掉一个分号再编译，观察第一行 `error:` 和对应的文件名、行号、列号。修复后重新编译。不要用 `-w` 屏蔽警告来“让它通过”，先看警告是否暴露了真正的问题。`-g -O2` 的组合与 `-O0 -g` 的调试体验，将在第 05 篇用程序实际验证。

<br>

### 步骤二：在仓库根目录配置 CMake

```bash
cd ~/src/reactor
pwd
ls -la CMakeLists.txt
cmake -S . -B build
```

如果当前目录不是存放顶层 `CMakeLists.txt` 的目录，`-S .` 就会报找不到源码文件；先 `pwd`、`ls` 找到正确路径。常见成功输出：

```text
-- Configuring done (...)
-- Generating done (...)
-- Build files have been written to: /home/.../reactor/build
```

看到这几行说明配置和生成已完成，下一步仍要构建。**常见配置失败原因与读法：**

- `The source directory ... does not contain a CMakeLists.txt file`：`-S` 指错目录，或项目不是 CMake 项目。
- `No CMAKE_CXX_COMPILER could be found`：编译器未安装、不在 PATH，或工具链配置错误；检查 `g++ --version` 和 CMake 的编译器检测日志。
- `Could not find a package configuration file provided by "<Pkg>"` 一类错误：缺少依赖或 `CMAKE_PREFIX_PATH` 没设置；先读完整错误，确认项目 README 要求的依赖，再决定安装，不要盲装同名包。
- 配置中途出现 `CMake Error`：即使最后也打印了生成信息，也要以错误块和 CMake 退出码为准。可以紧接着运行 `echo "configure exit=$?"`，确认是否为 `0`。

如果是重复配置已有 `build/`，CMake 会重用缓存。修改编译器、工具链或关键选项导致难以解释的缓存问题时，创建一个新的构建目录（例如 `build-clean` 或 `build-arm`）最干净；不要为了“清理”而随意删掉不确定的目录。

<br>

### 步骤三：编译并确认目标与产物

```bash
cmake --build build -j"$(nproc)"
echo "build exit=$?"
```

成功时会看到目标编译、链接和 `Built target <name>`，退出码为 `0`。若失败，先看第一个真正的错误，而不是最后一条“构建失败”摘要；并行输出混乱时重跑：

```bash
cmake --build build -j1
```

CMake 只负责把任务交给生成器，编译器错误、链接器缺失符号、头文件找不到都属于构建阶段。例如：

- `fatal error: <header>: No such file or directory`：头文件路径或依赖缺失。
- `undefined reference to ...`：链接时缺少实现、源文件或库，不能靠改运行参数解决。
- 编译器直接报语法错误：根据文件名、行号回到源码；本篇不展开 C++ 语法。

定位 Reactor 的可执行文件：

```bash
cmake --build build --target help
find build -maxdepth 3 -type f -perm -111 -print
```

`find` 会列出有执行权限的文件，测试程序、生成脚本也可能在内。再查看项目 `CMakeLists.txt` 里的 `add_executable` 或构建输出里的链接目标，确定真正要启动的路径。后文用 `./build/<executable>` 代表它；**不要不经查看就把某个随机可执行文件当服务启动。**

<br>

### 步骤四：列出并运行测试

```bash
ctest --test-dir build -N
ctest --test-dir build --output-on-failure
echo "ctest exit=$?"
```

`-N` 只列出测试；第二条才运行。如果项目没有测试，可能看到 `No tests were found`，这应当被如实记录为“项目没有可运行的 CTest 用例”，而不是“全部通过”。如果 `--test-dir` 不被识别，进入构建目录运行 `ctest --output-on-failure`。测试失败时，先看 `--output-on-failure` 给出的失败用例名、断言和可执行文件位置，再回到对应源代码或运行环境。

<br>

### 步骤五：启动、留下日志并判断健康状态

先准备日志路径，再用 `timeout` 限时启动。假设真正可执行文件是 `./build/reactor_server`（**请按上一步的实际路径替换**）：

```bash
timeout -k 2s 5s ./build/<executable> > /tmp/linux-lab/reactor.log 2>&1
echo "run exit=$?"
tail -n 30 /tmp/linux-lab/reactor.log
```

如果程序是一个必须持续运行、等待连接的服务，常见结果是日志显示已启动或监听信息，5 秒后 `run exit=124`。这并不表示它挂掉；它说明启动后一直存活到实验时限，被 timeout 按规则终止。若它在 5 秒内因端口占用、配置缺失等退出，可能看到非 `124` 的退出码和日志里的具体原因。若它成功在 5 秒内自行结束，则 `124` 不会出现，具体看程序语义。

为了在服务存活时检查“是否真的工作”，可以在另一个终端持续查看：

```bash
tail -F /tmp/linux-lab/reactor.log
```

或使用 `tee` 在前台同时观察并保存（按 `Ctrl+C` 结束前台程序；若程序需要优雅停止，优先在另一终端按 PID 发送 TERM）：

```bash
./build/<executable> 2>&1 | tee /tmp/linux-lab/reactor.log
```

若 Reactor 监听 `9417`，可在它存活期间另开终端：

```bash
ss -ltnp | grep ':9417'
pgrep -af '<executable>'
tail -n 30 /tmp/linux-lab/reactor.log
grep -nEi 'error|fail|listen|start' /tmp/linux-lab/reactor.log | tail -n 20
```

这里的关键词只是示例；服务实际输出的字段可能不同。`ss` 有监听、进程存在、日志里有启动记录，这三者分别从内核、进程表和应用三个角度提供证据；任何一项不满足，就沿着那一项继续查，而不是只看某一个命令。若要在后台保留服务，使用第 02 篇的 `nohup ... > log 2>&1 &`，记录 `$!`，并在结束时精确 `kill -TERM <pid>`。

**看到什么说明什么：**

- `Configuring done`：生成构建系统成功，不代表可执行文件已经产生。
- `Built target`：编译和链接成功，不代表程序启动参数、动态库路径、端口配置正确。
- `ctest` 通过：所定义的测试通过；没有测试不是通过。
- `ps` 有进程不等于端口在监听；`ss` 有监听也不等于应用能正确响应。
- 日志里有错误、`timeout` 返回 124、或者日志暂时为空，都要结合程序行为解释，不能只看单行输出下结论。

<br>

### 常见失败原因与解决办法

| 现象 | 常见原因 | 怎么查、怎么办 |
|---|---|---|
| `cmake -S . -B build` 找不到 `CMakeLists.txt` | 当前目录不对，或项目顶层文件在其他目录 | `pwd`、`ls -la`；把 `-S` 指向正确的顶层源码目录 |
| 配置输出 `CMake Error` 但末尾似乎有生成信息 | 把中间步骤当成成功，忽略了错误块 | 看 `echo $?` 和完整错误；按缺少的依赖或路径逐项解决 |
| 构建错误很多且交错 | 使用 `-j` 并行输出，第一处错误被淹没 | 用 `-j1` 重跑；修掉第一个真正的编译错误后再并行 |
| `Built target` 了却找不到程序 | 目标路径／名称不是想当然的 `build/server`，输出目录被设置到别处 | 查看 `CMakeLists.txt` 的 `add_executable` 和构建日志中的链接路径，用 `find build ...` 辅助 |
| `ctest` 报 `No tests were found` | 项目未注册测试，或运行目录不对 | 用 `ctest --test-dir build -N` 确认；如实记录无测试，不要误报通过 |
| 启动立即退出，退出码非 0 | 端口占用、缺少配置、参数错误、动态库缺失、代码异常 | 看 stderr／日志前几行；按第 03、05 篇继续查；不要只看 `timeout` 退出码 |
| `timeout` 返回 `124` | 到时限时进程仍在运行并被终止 | 若服务应持续运行，这是预期的限时实验；检查日志确认不是卡死，适当延长或交互启动 |
| 日志文件为空但进程曾运行 | stdout 缓冲尚未刷新、输出到别处、被覆盖、程序压根没输出 | 改为前台观察或用 `tee`；检查重定向顺序；让程序行刷新或查看设计日志 |
| `cmd 2>&1 \| tee log` 的 `$?` 是 0，但服务其实失败 | 默认管道状态是最后一个命令 `tee` 的 | 用 `set -o pipefail` 或分别检查状态；不要把 `tee` 的成功当服务成功 |
| 端口已被占用 | 上一次服务未停、其他服务占用、实验端口冲突 | `ss -ltnp \| grep ':9417'` 找 PID；确认是自己后优雅停止，或明确换端口 |
| 源码不是 C++17 或编译器版本过旧 | 缺少语言特性支持 | `g++ --version`；按项目要求调整，不盲目修改项目标准 |

<br>

## 开发启示

### 启示一：把“编译通过”与“服务可用”拆成两个问题

编译器和链接器只回答源码能否变成目标文件、符号能否解析、产物能否生成。程序能否启动还取决于运行时参数、配置、动态库、端口、权限和外部依赖。**排查时先说出停在哪一阶段**，就不会把“端口被占用”误当成构建失败，也不会拿 `Built target` 当作所有问题已解决的证据。

### 启示二：调试构建要服务于观察

`-g -O2` 是性能构建与基本调试信息的折中，但优化可能改变变量可用性和执行顺序。需要精确单步、查看局部变量时，用 `-O0 -g` 的调试构建；需要复现性能或观察线上同类二进制时，再使用 `-O2` 构建，并接受调试受限的事实。理解构建选项，比背“加 `-g` 就能调试”更有用。

### 启示三：没有日志，先问日志路径和缓冲，而不是先加 `sleep`

在服务启动前就把 stdout 和 stderr 一起重定向；需要实时看时用 `tail -f` 或 `tee`；前台和后台、正常退出和强杀的日志行为不同。输出缓冲可能让你在重定向文件里晚几秒甚至到退出时才能看到内容。先核对启动方式、重定向顺序和程序日志实现，再决定是否需要调整刷新策略。

### 启示四：限时实验是好习惯，但退出码要读完整

`timeout` 让“永远运行的服务”可以安全练习，避免忘记结束进程。但 `124` 只代表到时间被终止，可能发生在正常服务、卡死进程或等待输入的程序上。要结合应用日志、`ps`、`ss` 和预期的运行模型判断，不要用单一退出码替代观察。

<br>

## 小结与自测

CMake 配置生成构建文件，`cmake --build` 进行编译与链接，`ctest` 运行已注册的测试，运行阶段才出现进程、端口与日志。直接编译的 `-std`、`-g`、`-O2`、`-o` 各司其职；`timeout` 限定实验时长，重定向和 `tee` 决定日志留在哪里。用 `file` 确认产物类型（第 06 篇会继续用），用 `ps`／`ss`／日志三角验证服务状态，再进入调试工具。

**自测问题：**

1. `cmake -S . -B build`、`cmake --build build`、`ctest --test-dir build` 各自做什么？哪一步成功能说明源码一定没有逻辑错误？
2. `g++ -std=c++17 -g -O2` 中每个选项的作用是什么？为什么用 gdb 精确单步时可能更偏好 `-O0 -g`？
3. 执行 `timeout 5s ./prog` 返回 `124`，是否说明程序崩溃？应该继续看什么？
4. `./prog 2>&1 | tee run.log` 的退出码默认由谁决定？怎样避免误判？

<details>
<summary>点击查看参考答案</summary>

**第 1 题**：`cmake -S . -B build` 配置并生成构建系统；`cmake --build build` 调用构建系统进行编译和链接；`ctest --test-dir build` 运行项目中注册的 CTest 测试。没有任何一步单独证明“逻辑一定正确”：配置成功不保证编译；构建成功不保证运行时正确；测试只覆盖已写出的用例，甚至可能没有测试。需要结合运行观察、测试覆盖和调试来判断。

**第 2 题**：`-std=c++17` 指定语言标准；`-g` 生成调试信息；`-O2` 开启优化。优化可能让局部变量被存在寄存器里或消除、把语句重排，从而让 gdb 显示 `<optimized out>` 或单步行为与源码不完全一致。`-O0 -g` 减少优化干扰，更适合源码级精确调试；但观察优化后的问题或性能时仍需要带优化的构建。

**第 3 题**：不一定。`124` 通常表示命令到规定时间仍未结束、被 `timeout` 终止。持续运行的服务被限时结束就会得到它；但真正卡死的程序同样会得到它。应查看服务日志、进程是否原本正常监听、`ss`／`ps` 和程序是否应在此时限内自行退出；若用了 `-k`，还要注意后续是否发送了强杀信号。

**第 4 题**：默认由管道最后一个命令 `tee` 决定，`tee` 通常成功写入就返回 `0`，即使前面的 `prog` 失败，`$?` 也可能为 `0`。可以在 Bash 中启用 `set -o pipefail` 让管道返回任一非零环节的状态，或分别记录／检查程序退出状态；同时确认重定向顺序 `2>&1` 让 stderr 也进入管道。

</details>
