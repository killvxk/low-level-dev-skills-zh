# 核心转储速查表

来源：<https://man7.org/linux/man-pages/man5/core.5.html>
来源：<https://sourceware.org/gdb/current/onlinedocs/gdb.html/Core-File-Generation.html>
来源：<https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html-single/developing_c_and_cpp_applications_in_rhel_8/index>

## 目录

1. [启用核心转储](#启用核心转储)
2. [核心文件模式配置](#核心文件模式配置)
3. [systemd / coredumpctl](#systemd--coredumpctl)
4. [使用 GDB 分析](#使用-gdb-分析)
5. [使用 LLDB 分析](#使用-lldb-分析)
6. [debuginfod 符号服务](#debuginfod-符号服务)
7. [非交互式分类](#非交互式分类)
8. [macOS 核心转储](#macos-核心转储)
9. [剥离与符号管理](#剥离与符号管理)

---

## 启用核心转储

```bash
# 当前会话（临时）
ulimit -c unlimited

# 单进程（在代码或 shell 脚本中）
#include <sys/resource.h>
struct rlimit rl = { RLIM_INFINITY, RLIM_INFINITY };
setrlimit(RLIMIT_CORE, &rl);

# 持久化（所有用户）：添加到 /etc/security/limits.conf
*   soft   core   unlimited
*   hard   core   unlimited

# 检查当前限制
ulimit -c              # 当前 shell
cat /proc/self/limits  # 当前进程（Linux）

# 检查核心文件是否正在生成
ls -la /tmp/ | grep core
ls -la $(cat /proc/sys/kernel/core_pattern | sed 's/%[epstu]//g' | xargs dirname 2>/dev/null)
```

---

## 核心文件模式配置

```bash
# 显示当前模式
cat /proc/sys/kernel/core_pattern

# 常用有效模式（临时）
sudo sysctl -w kernel.core_pattern=/tmp/core-%e-%p-%t
# %e = 可执行文件名，%p = PID，%t = Unix 时间戳
# 其他令牌：%u=UID，%g=GID，%s=信号，%h=主机名

# 持久化：创建 /etc/sysctl.d/99-core.conf
[Unit]
kernel.core_pattern=/tmp/core-%e-%p-%t
kernel.core_uses_pid=1

sudo sysctl -p /etc/sysctl.d/99-core.conf

# 检查管道处理程序是否激活（如 systemd-coredump 或 apport）
cat /proc/sys/kernel/core_pattern
# 如果以 '|' 开头，则管道处理程序已激活：
# | /usr/lib/systemd/systemd-coredump ...   <- systemd
# | /usr/share/apport/apport %p ...         <- Ubuntu apport
```

**核心文件模式令牌：**

| 令牌 | 含义 |
|------|------|
| `%e` | 可执行文件名（不含路径） |
| `%E` | 可执行文件路径（/ → !） |
| `%p` | PID |
| `%P` | 转储进程的 PID（线程特定时为 tid） |
| `%u` | UID |
| `%g` | GID |
| `%s` | 信号编号 |
| `%t` | Unix 时间戳 |
| `%h` | 主机名 |
| `%c` | 核心文件大小软限制 |

---

## systemd / coredumpctl

```bash
# 列出所有记录的崩溃
coredumpctl list

# 显示特定可执行文件的崩溃
coredumpctl list myapp

# 显示最新崩溃的详细信息
coredumpctl info

# 显示特定 PID 的信息
coredumpctl info 12345

# 在 GDB 中打开最新崩溃
coredumpctl gdb

# 在 GDB 中打开特定崩溃
coredumpctl gdb myapp
coredumpctl gdb PID

# 导出核心文件
coredumpctl dump -o /tmp/myapp.core
coredumpctl dump PID -o /tmp/myapp.core

# 显示崩溃周围的日志
coredumpctl info --no-pager | grep -A5 "MESSAGE="

# 核心文件存储位置
ls /var/lib/systemd/coredump/

# 禁用 coredumpctl（恢复内核默认）
# 在 /etc/systemd/coredump.conf 中：
[Coredump]
Storage=none
```

---

## 使用 GDB 分析

```bash
# 加载二进制和核心文件
gdb ./prog /tmp/core-prog-12345-1700000000

# 如果二进制被剥离，使用调试构建
gdb ./prog-with-debug-symbols /tmp/core

# 基本初始会话
(gdb) bt                         # 调用栈
(gdb) bt full                    # 调用栈 + 每帧局部变量
(gdb) info registers             # 崩溃时的 CPU 寄存器
(gdb) frame 2                    # 跳转到帧 2
(gdb) info locals                # 该帧的局部变量
(gdb) print ptr                  # 检查指针
(gdb) x/10wx $rsp                # 检查栈指针附近的内存

# 所有线程
(gdb) thread apply all bt full

# 是什么信号导致崩溃？
(gdb) info signals               # 列出信号处理
(gdb) print $_siginfo            # 信号信息结构体（Linux）

# 检查 SIGABRT（断言失败）
(gdb) bt                         # 在调用栈中查找 __assert_fail 或 abort

# 格式化打印结构体
(gdb) set print pretty on
(gdb) print *my_struct_ptr

# 找出指针指向的位置
(gdb) info symbol 0x7fff12345678
(gdb) x/s 0x7fff12345678         # 如果可能是字符串
```

---

## 使用 LLDB 分析

```bash
# 加载核心文件
lldb ./prog -c core.12345
# 或：
lldb
(lldb) target create ./prog --core core.12345

# 基本命令
(lldb) bt                         # 回溯
(lldb) bt all                     # 所有线程
(lldb) thread backtrace all
(lldb) frame select 2             # 选择帧
(lldb) frame variable             # 局部变量
(lldb) register read              # CPU 寄存器
(lldb) memory read -s8 -fx -c10 0x7fff0000  # 检查内存

# 检查信号
(lldb) thread info
```

---

## debuginfod 符号服务

```bash
# 安装客户端
sudo apt install debuginfod      # Debian/Ubuntu
sudo dnf install elfutils-debuginfod-client  # Fedora/RHEL

# 设置 URL（添加到 ~/.bashrc 或 /etc/environment）
export DEBUGINFOD_URLS="https://debuginfod.ubuntu.com https://debuginfod.elfutils.org"

# 设置 DEBUGINFOD_URLS 后，GDB 自动使用 debuginfod
gdb ./stripped-prog core

# 检查构建 ID（debuginfod 查找所需）
readelf -n ./prog | grep 'Build ID'
file ./prog | grep BuildID

# 手动查找
debuginfod-find debuginfo <build-id-hex>
debuginfod-find source  <build-id-hex> /path/to/source.c

# 手动预热缓存
DEBUGINFOD_PROGRESS=1 gdb ./prog core
```

**公共 debuginfod 服务器：**

| 发行版 | URL |
|--------|-----|
| Ubuntu | `https://debuginfod.ubuntu.com` |
| Fedora | `https://debuginfod.fedoraproject.org` |
| Debian | `https://debuginfod.debian.net` |
| Arch Linux | `https://debuginfod.archlinux.org` |
| openSUSE | `https://debuginfod.opensuse.org` |
| 通用 | `https://debuginfod.elfutils.org` |

---

## 非交互式分类

```bash
# 从核心文件快速获取回溯（CI/自动化）
gdb -batch \
    -ex 'set print thread-events off' \
    -ex 'thread apply all bt full' \
    -ex 'info registers' \
    -ex 'quit' \
    ./prog core 2>&1 | tee crash_report.txt

# 一行命令：打印回溯和寄存器
gdb -batch -ex 'bt full' -ex 'info registers' ./prog core

# 从核心元数据检查信号编号
eu-readelf -n core | grep -i signal
readelf -n core 2>/dev/null | head -30

# 不使用 GDB 打印核心元数据
file core                 # 显示信号、PID、架构
```

---

## macOS 核心转储

```bash
# 启用
ulimit -c unlimited
# 核心文件保存到 /cores/core.<PID>

# 检查
ls /cores/

# 在 LLDB 中加载
lldb ./prog -c /cores/core.12345

# 为特定进程启用
taskgated policy ...     # 复杂；通常只需在设置 ulimit 后运行

# 禁用崩溃报告器（阻止对话框）
# sudo defaults write com.apple.CrashReporter DialogType none

# 检查崩溃日志（崩溃报告器写入 .crash 文件）
ls ~/Library/Logs/DiagnosticReports/
ls /Library/Logs/DiagnosticReports/
```

---

## 剥离与符号管理

```bash
# 最佳实践：保留按构建 ID 索引的未剥离副本
BUILD_ID=$(readelf -n prog | grep 'Build ID' | awk '{print $3}')
mkdir -p /srv/symbols/${BUILD_ID:0:2}
cp prog /srv/symbols/${BUILD_ID:0:2}/${BUILD_ID:2}.debug

# 剥离以供分发
objcopy --only-keep-debug prog prog.debug
strip --strip-debug prog
objcopy --add-gnu-debuglink=prog.debug prog

# 安装调试符号（Debian）
sudo apt install myapp-dbgsym   # 或 myapp-dbg

# 安装调试符号（Fedora/RHEL）
sudo dnf install myapp-debuginfo

# 告诉 GDB 调试文件的位置
(gdb) set debug-file-directory /usr/lib/debug:/srv/symbols
```
