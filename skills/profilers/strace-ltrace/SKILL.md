---
name: strace-ltrace
description: strace 和 ltrace 技能，用于系统调用和库调用跟踪。适用场景：二进制程序行为异常但未崩溃、诊断文件未找到错误、权限失败、网络问题，或通过跟踪系统调用和库函数调用来排查意外的库调用行为。触发条件：查询涉及 strace、ltrace、系统调用跟踪、库拦截、ENOENT、EPERM、strace -e，或在不使用调试器的情况下诊断二进制程序行为。
---

# strace / ltrace

## 用途

引导代理使用 `strace` 跟踪系统调用，使用 `ltrace` 跟踪库调用——这是在程序无崩溃、无调试器情况下诊断错误行为最有效的工具。

## 触发场景

- "我的程序行为异常——如何跟踪它的操作？"
- "如何找出一个二进制文件正在打开哪些文件？"
- "strace 显示 ENOENT——如何解读？"
- "如何用 strace 跟踪网络调用？"
- "ltrace 是什么？它与 strace 有何不同？"
- "如何跟踪正在运行的进程？"

## 工作流程

### 1. strace 基本用法

```bash
# 跟踪命令的所有系统调用
strace ./myapp arg1 arg2

# 附加到运行中的进程
strace -p 12345

# 同时跟踪子进程（-f = 跟随 fork）
strace -f ./myapp

# 保存到文件（原始输出——不是 stdout）
strace ./myapp 2> trace.txt

# 最实用：时间戳 + 汇总
strace -t -f ./myapp 2>&1 | head -100
```

### 2. 按系统调用类别过滤

```bash
# 仅跟踪文件操作
strace -e trace=file ./myapp

# 跟踪网络系统调用
strace -e trace=network ./myapp

# 跟踪指定系统调用
strace -e trace=open,openat,read,write ./myapp

# 跟踪进程管理
strace -e trace=process ./myapp

# 跟踪内存操作
strace -e trace=memory ./myapp

# 跟踪信号
strace -e trace=signal ./myapp

# 多个类别
strace -e trace=file,network ./myapp
```

| 类别 | 包含的系统调用 |
|------|--------------|
| `file` | open, openat, stat, access, unlink, rename, ... |
| `network` | socket, connect, bind, accept, send, recv, ... |
| `process` | fork, exec, wait, clone, exit, ... |
| `memory` | mmap, munmap, mprotect, brk, ... |
| `signal` | kill, sigaction, sigprocmask, ... |
| `ipc` | pipe, socket pair, shmget, ... |
| `desc` | close, dup, poll, select, epoll, ... |

### 3. 解读常见错误

```bash
# 查看返回值和错误
strace -e trace=file ./myapp 2>&1 | grep -E "ENOENT|EPERM|EACCES|ENOTSUP"
```

| 错误 | 含义 | 常见原因 |
|------|------|---------|
| `ENOENT` | 文件或目录不存在 | 配置文件缺失，路径错误 |
| `EACCES` | 权限拒绝 | 文件权限，SELinux |
| `EPERM` | 操作不允许 | 缺少 capability，需要 suid |
| `EADDRINUSE` | 地址已在使用中 | 端口已被绑定 |
| `ETIMEDOUT` | 连接超时 | 网络不可达，防火墙 |
| `ECONNREFUSED` | 连接被拒绝 | 服务器未监听 |
| `EAGAIN` | 资源暂时不可用 | 非阻塞 I/O，重试 |
| `ENOMEM` | 内存不足 | 分配失败 |
| `EBADF` | 错误的文件描述符 | 使用了已关闭/无效的 fd |
| `ENOEXEC` | 可执行文件格式错误 | 二进制文件架构不匹配 |

```bash
# 找出哪个文件未找到
strace ./myapp 2>&1 | grep 'ENOENT'
# 示例输出：
# openat(AT_FDCWD, "/etc/myapp.conf", O_RDONLY) = -1 ENOENT (No such file or directory)
# → 配置文件预期在 /etc/myapp.conf
```

### 4. 常用 strace 标志

```bash
# 完整显示字符串（默认截断为 32 字符）
strace -s 256 ./myapp

# 时间戳
strace -t ./myapp     # 挂钟时间
strace -T ./myapp     # 每个系统调用耗时
strace -r ./myapp     # 相对时间戳

# 系统调用计数汇总
strace -c ./myapp
# 显示每个系统调用的次数、时间、错误——非常适合性能分析

# 输出中显示 PID（配合 -f 使用）
strace -f -p ./myapp
# 输出：[pid 12346] open("/etc/passwd", O_RDONLY) = 3

# 解码数值参数
strace -e verbose=all ./myapp

# 在每个系统调用处打印指令指针
strace -i ./myapp
```

### 5. ltrace — 库调用跟踪

```bash
# 跟踪所有库调用
ltrace ./myapp

# 跟踪指定库函数
ltrace -e malloc,free,fopen ./myapp

# 跟踪嵌套调用（库 → 库）
ltrace -n 2 ./myapp   # 缩进嵌套调用

# 同时跟踪系统调用
ltrace -S ./myapp

# 附加到运行中的进程
ltrace -p 12345

# 汇总统计
ltrace -c ./myapp
```

典型 ltrace 输出：

```text
malloc(1024) = 0x55a1b2c3d000
fopen("/etc/myapp.conf", "r") = 0
free(0x55a1b2c3d000) = <void>
```

strace 与 ltrace 对比：

| | strace | ltrace |
|--|--------|--------|
| 跟踪对象 | 内核系统调用 | 用户态库调用 |
| 开销 | 较低 | 较高（PLT 钩子） |
| 显示内容 | `open()`、`read()`、`write()` | `fopen()`、`malloc()`、`printf()` |
| 适用场景 | 二进制与 OS/文件/网络交互 | 二进制调用了你看不到的库函数 |

### 6. 实用诊断工作流

```bash
# 找到缺失的配置文件
strace -e trace=openat,open ./myapp 2>&1 | grep ENOENT

# 找出程序建立了哪些网络连接
strace -e trace=network -f ./myapp 2>&1 | grep connect

# 调试动态库加载失败
strace -e trace=openat ./myapp 2>&1 | grep "\.so"

# 找出权限问题
strace -e trace=file ./myapp 2>&1 | grep -E "EACCES|EPERM"

# 调试启动缓慢（找出时间花在哪里）
strace -c ./myapp 2>&1
# 查找意外系统调用的高占比时间

# 监视 IPC/共享内存
strace -e trace=ipc,shm ./myapp

# 找出二进制 exec 了什么
strace -e trace=execve -f ./myapp
```

### 7. seccomp 过滤器调试

如果程序被 seccomp 策略杀死，strace 可以揭示是哪个系统调用触发了它：

```bash
strace -e trace=all ./myapp 2>&1 | tail -5
# 通常显示 SIGSYS 前的最后一个系统调用
```

关于 strace 输出模式和 ltrace 过滤示例，参见 [references/strace-patterns.md](references/strace-patterns.md)。

## 相关技能

- 当 strace 显示了失败位置且需要检查内部状态时，使用 `skills/debuggers/gdb`
- 使用 `skills/binaries/elf-inspection` 了解二进制文件使用的库和符号
- 使用 `skills/binaries/dynamic-linking` 诊断 `LD_*` 和库加载问题
- 使用 `skills/profilers/linux-perf` 进行性能剖析（strace 开销过大，不适合性能测量）
