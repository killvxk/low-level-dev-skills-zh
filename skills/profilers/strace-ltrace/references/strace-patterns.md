# strace/ltrace 模式参考

## strace 输出格式

```text
syscall_name(arg1, arg2, ...) = return_value [error]
```

示例：

```text
openat(AT_FDCWD, "/etc/passwd", O_RDONLY) = 3
read(3, "root:x:0:0:root:/root:/bin/bash\n"..., 4096) = 1234
write(1, "hello\n", 6) = 6
close(3) = 0
mmap(NULL, 4096, PROT_READ|PROT_WRITE, MAP_PRIVATE|MAP_ANONYMOUS, -1, 0) = 0x7f1234567000
clone(child_stack=0, flags=CLONE_VM|CLONE_FS|...) = 12346
openat(AT_FDCWD, "/missing", O_RDONLY) = -1 ENOENT (No such file or directory)
```

## 常见问题诊断

### 二进制无法启动

```bash
# 检查动态链接器问题
strace -e trace=openat ./myapp 2>&1 | grep -E "\.so|ENOENT"
# 查找缺失的共享库

# 检查 execve 本身
strace -e execve ./myapp
# execve("/path/to/myapp", ["./myapp"], ...) = -1 ENOEXEC → 二进制格式错误

# 检查解释器行（#!）
strace -e execve ./myscript 2>&1 | head -5
```

### 文件未找到问题

```bash
# 全面的文件访问跟踪
strace -e trace=openat,open,stat,access,faccessat ./myapp 2>&1 | \
    grep -v "= [0-9]$" | \
    grep -E "ENOENT|EACCES"

# 显示程序搜索的所有路径
strace -e trace=openat ./myapp 2>&1 | \
    awk '/openat/ { match($0, /"([^"]+)"/, arr); print arr[1] }'
```

### 网络问题

```bash
# 查看所有尝试建立的连接
strace -e trace=connect -s 256 ./myapp 2>&1 | grep connect

# DNS 解析（通常是 getaddrinfo → /etc/resolv.conf + UDP）
strace -f -e trace=openat,connect,sendto,recvfrom ./myapp 2>&1 | \
    grep -E "resolv|dns|53"

# 显示完整套接字地址
strace -e trace=network -s 256 ./myapp 2>&1

# TLS 握手调试
strace -e trace=network -s 4096 ./myapp 2>&1 | grep -A5 connect
```

### 权限问题

```bash
# Capability 检查
strace -e trace=prctl,capget,capset ./myapp 2>&1

# setuid / setgid 问题
strace -e trace=setuid,setgid,setresuid ./myapp

# SELinux/seccomp 终止
strace -e trace=all ./myapp 2>&1 | tail -20
# SIGSYS = seccomp 终止；SIGKILL 可能是 OOM 或策略
```

### 内存问题（strace 侧）

```bash
# 大型 mmap 调用（潜在内存耗尽）
strace -e trace=mmap,munmap,brk ./myapp 2>&1 | grep "ENOMEM\|failed"

# 栈问题
strace -e trace=mmap,getrlimit,setrlimit ./myapp 2>&1 | head -30
```

## strace -c 输出分析

```text
% time     seconds  usecs/call     calls    errors syscall
------ ----------- ----------- --------- --------- ----------------
 62.34    0.012456         124       100        12 read
 18.91    0.003782          37       102         0 write
 11.23    0.002246        1123         2         0 futex
  3.45    0.000690         690         1         0 nanosleep
  2.01    0.000402           4       100         0 close
  1.12    0.000224           2       112        10 openat
  0.94    0.000188           2        84         0 stat
```

关键列：

- `% time` → 进程在内核中的时间占比
- `usecs/call` → 每次调用平均耗时（高 = 阻塞调用）
- `errors` → 失败调用次数（非零 = 存在问题）

## ltrace 过滤模式

```bash
# 跟踪内存分配函数
ltrace -e "malloc,calloc,realloc,free" ./myapp

# 跟踪字符串函数
ltrace -e "strcmp,strcpy,strncpy,strcat,strlen,strdup" ./myapp

# 跟踪文件函数（C 标准库层）
ltrace -e "fopen,fclose,fread,fwrite,fgets,fputs,fprintf,fscanf" ./myapp

# 跟踪格式化函数（查找格式字符串漏洞）
ltrace -e "printf,fprintf,sprintf,snprintf,vprintf" ./myapp -s 256

# 跟踪 pthread 函数
ltrace -e "pthread_*" ./myapp

# 跟踪动态链接
ltrace -e "dlopen,dlsym,dlclose" ./myapp
```

## 结合 strace + gdb

```bash
# 找到导致错误的精确代码位置：
# 1. 用 strace 找到失败的系统调用
strace -e trace=openat ./myapp 2>&1 | grep ENOENT

# 2. 在 GDB 中设置系统调用捕获点
gdb ./myapp
(gdb) catch syscall openat
(gdb) condition 1 $rax == -2  # -ENOENT
(gdb) run
# 在触发 ENOENT 的精确代码位置停止
(gdb) bt
(gdb) info locals
```

## Docker / 容器中的 strace

```bash
# Docker：需要 --cap-add=SYS_PTRACE
docker run --cap-add=SYS_PTRACE myimage strace ./myapp

# 或在 Kubernetes 中：添加 securityContext
# securityContext:
#   capabilities:
#     add: ["SYS_PTRACE"]

# 检查 strace 是否在容器中工作
strace echo test 2>&1 | head -3
```
