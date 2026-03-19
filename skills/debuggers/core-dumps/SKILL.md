---
name: core-dumps
description: 用于生产崩溃分类的核心转储（core dump）分析技能。适用场景：在 GDB 或 LLDB 中加载核心文件、在 Linux/macOS 上启用核心转储生成、使用 debuginfod 或调试信息包映射符号，或无需重新运行程序即可从崩溃中提取回溯信息。触发条件：查询核心文件、ulimit、coredumpctl、debuginfod、崩溃分类或分析生产二进制文件的段错误时激活。
---

# 核心转储

## 用途

引导启用、收集和分析核心转储，用于事后崩溃调查，无需重新运行有 bug 的程序。

## 触发场景

- "生产环境中程序崩溃了——如何分析核心转储？"
- "如何在 Linux 上启用核心转储？"
- "我有核心文件但没有符号/源码"
- "如何使用 debuginfod 获取核心文件的符号？"
- "coredumpctl 显示崩溃信息"

## 工作流程

### 1. 启用核心转储（Linux）

```bash
# 当前会话（注销后丢失）
ulimit -c unlimited

# 持久化（添加到 /etc/security/limits.conf）
*   soft   core   unlimited
*   hard   core   unlimited

# 检查当前限制
ulimit -c

# 设置核心文件模式（核心文件保存位置和命名方式）
# 默认：当前目录下的 'core'——通常不实用
sudo sysctl -w kernel.core_pattern=/tmp/core-%e-%p-%t
# %e = 可执行文件名，%p = PID，%t = 时间戳

# 持久化（添加到 /etc/sysctl.d/99-core.conf）
kernel.core_pattern=/tmp/core-%e-%p-%t
kernel.core_uses_pid=1
```

### 2. systemd/coredumpctl（现代 Linux）

如果 systemd 管理核心转储（Ubuntu 20+、Fedora、Arch 上常见）：

```bash
# 列出近期崩溃
coredumpctl list

# 显示最新崩溃的详情
coredumpctl info

# 在 GDB 中加载最新崩溃
coredumpctl gdb

# 加载特定 PID 的崩溃
coredumpctl gdb 12345

# 导出核心文件
coredumpctl dump -o myapp.core PID
```

核心文件存储位置：`/var/lib/systemd/coredump/`。

### 3. 启用核心转储（macOS）

```bash
# macOS 默认使用 /cores（必须具有 root 写权限）
ulimit -c unlimited

# 检查
ls /cores/

# launchd 启动的服务：在 plist 中设置
# <key>HardResourceLimits</key>
# <dict><key>Core</key><integer>9223372036854775807</integer></dict>
```

### 4. 使用 GDB 分析核心文件

```bash
# 加载二进制和核心文件
gdb ./prog core.12345

# 如果二进制被剥离符号，提供未剥离的副本
gdb ./prog-with-symbols core.12345

# 基本初始命令
(gdb) bt                    # 调用栈
(gdb) bt full               # 调用栈 + 局部变量
(gdb) info registers        # 崩溃时的 CPU 状态
(gdb) frame 2               # 跳转到感兴趣的帧
(gdb) info locals           # 当前帧的局部变量
(gdb) print ptr             # 检查指针

# 所有线程（多线程崩溃）
(gdb) thread apply all bt full
```

### 5. 使用 LLDB 分析核心文件

```bash
lldb ./prog -c core.12345

# 或
lldb
(lldb) target create ./prog --core core.12345

# 命令
(lldb) bt
(lldb) thread backtrace all
(lldb) frame select 2
(lldb) frame variable
```

### 6. 缺少符号：debuginfod

`debuginfod` 从中心服务器提供调试符号，通过构建 ID 映射到 DWARF 数据。

```bash
# 安装客户端（Debian/Ubuntu）
sudo apt install debuginfod

# 启用（添加到 ~/.bashrc 或 /etc/environment）
export DEBUGINFOD_URLS="https://debuginfod.ubuntu.com https://debuginfod.elfutils.org"

# 设置 DEBUGINFOD_URLS 后，GDB 自动获取符号
gdb ./prog core

# 手动查询
debuginfod-find debuginfo <build-id>
debuginfod-find source <build-id> /path/to/file.c
```

### 7. 缺少符号：手动方法

```bash
# 检查二进制是否有构建 ID
readelf -n ./prog | grep Build

# 查找正确的调试包
# Debian：apt install prog-dbg 或 prog-dbgsym
# RPM：dnf install prog-debuginfo

# 将 GDB 指向调试符号目录
(gdb) set debug-file-directory /usr/lib/debug

# 或使用 eu-readelf 转储构建 ID，然后找 .debug 文件
eu-readelf -n ./prog
find /usr/lib/debug -name "*.debug" | xargs eu-readelf -n 2>/dev/null | grep <build-id>
```

### 8. 剥离二进制并保留符号

最佳实践：带符号构建，剥离后分发，保留未剥离副本。

```bash
# 构建
gcc -g -O2 -o prog main.c

# 分离调试信息
objcopy --only-keep-debug prog prog.debug
objcopy --strip-debug prog prog.stripped

# 添加 debuglink，让 GDB 自动找到调试文件
objcopy --add-gnu-debuglink=prog.debug prog.stripped

# 部署 prog.stripped；将 prog.debug 保存在按构建 ID 索引的符号仓库中
```

### 9. 不启动完整调试会话的快速分类

```bash
# 非交互式打印回溯
gdb -batch -ex 'bt full' -ex 'thread apply all bt full' ./prog core 2>&1 | tee crash.txt

# 打印寄存器
gdb -batch -ex 'info registers' ./prog core

# 检查导致崩溃的信号
gdb -batch -ex 'info signal' ./prog core
```

完整速查表（包含核心文件模式令牌、coredumpctl、GDB/LLDB 命令、debuginfod 服务器以及剥离/符号工作流），见 [references/cheatsheet.md](references/cheatsheet.md)。

## 相关技能

- 使用 `skills/debuggers/gdb` 了解完整的 GDB 会话详情
- 使用 `skills/debuggers/lldb` 进行基于 LLDB 的分析
- 使用 `skills/runtimes/sanitizers` 在问题到达生产前发现 bug
- 使用 `skills/binaries/elf-inspection` 了解 `readelf`、构建 ID 和二进制检查
