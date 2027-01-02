# Linux 常用命令大纲

> 制定：2027-01-02 ｜ 依据：`00丨现在的状态.md` 的真实自评、`02丨epoll-Reactor-server.md`、`10丨考后端侧网关冲刺计划.md`
> 目标：不背命令大全，能在 WSL2 里独立完成「编译 → 启动 → 看状态 → 查日志 → 定位问题 → 清理」。
> 节奏：期末考后，每天 15–20 分钟，配合 reactor / device-gateway 实操；3 天过完 P0。

## 一、优先级

- **P0（冲刺期间就会用）**：文件与文本、权限、管道与重定向、进程与端口、信号与后台、gdb / strace、CMake / 交叉编译 / qemu-arm
- **P1（投递后补）**：`/proc`、`lsof`、`tcpdump`、Shell 脚本、ssh / scp
- **P2（暂时不碰）**：awk / sed 高级用法、systemd 深入、内核调优、复杂 Shell 编程

## 二、文件与目录

- [ ] 看目录：`pwd`、`ls -la`、`cd`、`tree`（可选）
- [ ] 基本操作：`cp`、`mv`、`rm`、`mkdir -p`、`touch`
- [ ] 查找文件：`find . -name "*.cpp"`、`which`、`whereis`
- [ ] 查看文件：`cat`、`less`、`head`、`tail -f`、`wc -l`
- [ ] 搜索内容：`grep -rn "keyword" .`、`grep -n`
- [ ] 链接与权限：`chmod`、`chown`、`ln -s`；会看 `rwx` 权限
- [ ] 压缩归档：`tar -czf` / `tar -xzf`（知道即可）

## 三、Shell 基础

- [ ] 管道：`cmd1 | cmd2`、`grep`、`wc`、`sort`、`uniq`
- [ ] 重定向：`>`、`>>`、`2>&1`、`tee`
- [ ] 逻辑与状态：`&&`、`||`、`;`、`$?`
- [ ] 环境变量：`export`、`echo $PATH`、临时变量 `VAR=...`
- [ ] 通配符：`*`、`?`
- [ ] 帮助：`--help`、`man`

## 四、进程、线程与信号

- [ ] 看进程：`ps -ef`、`ps aux`、`pgrep`、`pidof`
- [ ] 看线程：`ps -T -p <pid>`、`top -H`
- [ ] 资源：`top`、`free`、`df -h`、`du -sh`
- [ ] 结束进程：`kill -15 <pid>`（SIGTERM）、`kill -9 <pid>`（SIGKILL）、`pkill`
- [ ] 后台运行：`&`、`jobs`、`fg`、`bg`、`nohup ... &`
- [ ] 分清 SIGTERM / SIGKILL / SIGHUP 的区别；理解退出码 `$?`

## 五、网络与端口

- [ ] 本机地址：`ip a`（`ifconfig` 了解）
- [ ] 端口与连接：`ss -ltnp`、`ss -tnp`（知道 `netstat` 是旧命令）
- [ ] 连通性：`ping`、`nc`、`curl` 基础
- [ ] 抓包：`tcpdump -i lo -nn 'tcp port 9417'`（P1）
- [ ] 文件描述符：`lsof -p <pid>`、`ls -l /proc/<pid>/fd`（P1）

## 六、构建、调试与 ARM 验证

- [ ] CMake：`cmake -S . -B build`、`cmake --build build -j$(nproc)`、`ctest`
- [ ] 直接编译：`g++ -std=c++17 -g -O2 ...`
- [ ] gdb：`gdb ./prog`、`run`、`bt`、`break`、`next`、`print`、`quit`
- [ ] strace：`strace -f -p <pid>`、`-e trace=network`；会看 `read` / `write` / `epoll_wait`
- [ ] 运行日志：`tail -f`、`tee`、`grep`
- [ ] 交叉编译：`arm-linux-gnueabihf-g++ --version`、CMake toolchain file
- [ ] QEMU：`qemu-arm -L /usr/arm-linux-gnueabihf ./prog`
- [ ] 确认架构：`file ./prog`、`uname -m`（host x86_64 vs ARM）
- [ ] 可选：`timeout` 控运行时间

## 七、编辑器

- [ ] vim 基本操作：`i`、`Esc`、`:wq`、`:q!`、`/搜索`、`dd`、`u`
- [ ] 会用 VS Code Remote - WSL 或编辑 WSL 里的文件

## 八、改完一条链路的验收

- [ ] 自己手动：进入仓库 → cmake 配置 → 编译 → 启动 → `ss` 看端口 → `ps` 看线程 → `grep` / `tail` 看日志 → `kill` 停止
- [ ] 对一条报错，能用 `grep` / `strace` / `gdb` 缩小范围并说清
- [ ] 能把 reactor 编译成 ARM 程序，用 `file` 确认架构，用 `qemu-arm` 运行
- [ ] 能解释 `sudo`、`chmod +x` 的作用，以及脚本为什么需要执行权限

## 九、面试自测（能口述）

- [ ] 查看端口被哪个进程占用？→ `ss -ltnp`
- [ ] `SIGTERM` 与 `SIGKILL` 有什么区别？
- [ ] 服务放后台并保留日志？→ `nohup ... > log 2>&1 &`
- [ ] 怎么查线程和每个线程的 CPU？→ `ps -T -p` / `top -H`
- [ ] 怎么找日志里的错误？→ `grep -rn` / `tail -f`
- [ ] 程序卡住怎么查系统调用？→ `strace -f -p`
- [ ] 怎么确认二进制是 ARM？怎么运行？→ `file`、`qemu-arm -L ...`
- [ ] 硬链接与软链接的区别？→ `ln` / `ln -s`

## 十、3 天最小安排

- **D1**：文件 / 文本 / 权限 / 管道重定向 + 在 reactor 上练 `ls`、`grep`、`tail`、`tee`
- **D2**：进程 / 线程 / 信号 / 端口 + 练 `ps -T`、`top -H`、`ss -ltnp`、`kill`
- **D3**：gdb / strace / file / qemu-arm + 走一遍构建、启动、调试、停止链路
