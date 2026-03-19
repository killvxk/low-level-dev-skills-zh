---
name: gdb
description: 用于 C/C++ 程序的 GDB 调试器技能。适用场景：启动 GDB 会话、设置断点、单步执行代码、检查变量、调试崩溃、使用逆向调试（record/replay）、通过 gdbserver 进行远程调试，或加载核心转储。触发条件：查询 GDB 命令、段错误、程序挂起、观察点、条件断点、美化打印器、Python GDB 脚本或多线程调试时激活。
---

# GDB

## 用途

引导从首次启动到高级工作流的完整 GDB 会话：崩溃诊断、逆向调试、远程调试和多线程检查。

## 触发场景

- "程序段错误/崩溃——如何调试？"
- "如何在条件 X 上设置断点？"
- "如何在 GDB 中检查内存/变量？"
- "如何调试远程嵌入式目标？"
- "GDB 显示 `??` 帧/无源码"
- "如何确定性地重现 bug？"（record/replay）

## 工作流程

### 1. 前提：使用调试信息编译

始终使用 `-g`（GCC/Clang）编译。对于最佳调试效果使用 `-Og` 或 `-O0`。

```bash
gcc -g -Og -o prog main.c
```

对于发布构建：使用 `-g -O2` 并保留带符号的二进制文件（用 `objcopy` 单独剥离）。

### 2. 启动 GDB

```bash
gdb ./prog                          # 加载二进制
gdb ./prog core                     # 加载核心转储
gdb -p 12345                        # 附加到运行中的进程
gdb --args ./prog arg1 arg2         # 传递参数
gdb -batch -ex 'run' -ex 'bt' ./prog  # 非交互式（CI）
```

### 3. 基本命令

| 命令 | 快捷键 | 效果 |
|------|--------|------|
| `run [args]` | `r` | 启动程序 |
| `continue` | `c` | 断点后继续 |
| `next` | `n` | 步过（源代码行） |
| `step` | `s` | 步入 |
| `nexti` | `ni` | 步过（机器指令） |
| `stepi` | `si` | 步入（机器指令） |
| `finish` | | 运行到当前函数结束 |
| `until N` | | 运行到第 N 行 |
| `return [val]` | | 强制从函数返回 |
| `quit` | `q` | 退出 GDB |

### 4. 断点与观察点

```gdb
break main                          # 在函数处设断点
break file.c:42                     # 在行处设断点
break *0x400abc                     # 在地址处设断点
break foo if x > 10                 # 条件断点
tbreak foo                          # 临时断点（触发一次）
rbreak ^mylib_.*                    # 对所有匹配函数设正则断点

watch x                             # 观察点：x 改变时中断
watch *(int*)0x601060               # 观察内存地址
rwatch x                            # x 被读取时中断
awatch x                            # 读取或写入时中断

info breakpoints                    # 列出所有断点
delete 3                            # 删除断点 3
disable 3                           # 禁用但不删除
enable 3
```

### 5. 检查状态

```gdb
print x                             # 打印变量
print/x x                           # 十六进制打印
print *ptr                          # 解引用指针
print arr[0]@10                     # 打印数组的 10 个元素
display x                           # 每次停止时自动打印 x
undisplay 1

info locals                         # 所有局部变量
info args                           # 函数参数
info registers                      # 所有 CPU 寄存器
info registers rip rsp rbp          # 特定寄存器
x/10wx 0x7fff0000                   # 检查地址处的 10 个字
x/s 0x400abc                        # 以字符串形式检查
x/i $rip                            # 检查当前指令

backtrace                           # 调用栈（bt）
bt full                             # bt + 局部变量
frame 2                             # 切换到帧 2
up / down                           # 在栈中上下移动
```

### 6. 多线程调试

```gdb
info threads                        # 列出线程
thread 3                            # 切换到线程 3
thread apply all bt                 # 所有线程回溯
thread apply all bt full            # 所有线程完整回溯
set scheduler-locking on            # 步进时暂停其他线程
```

### 7. 逆向调试（record/replay）

逆向调试需要 `target record-full` 或 `target record-btrace`（Intel PT）：

```gdb
# 软件记录（慢但通用）
record                              # 开始记录
run
# ... 触发 bug ...
reverse-continue                    # 回到上一个断点
reverse-next                        # 向后单步
reverse-step
reverse-finish

# Intel 处理器追踪（快速，硬件级）
target record-btrace pt
run
# 查看指令历史
record instruction-history
```

### 8. 使用 gdbserver 进行远程调试

在目标机器上：

```bash
gdbserver :1234 ./prog
# 或附加：
gdbserver :1234 --attach 5678
```

在宿主机上：

```bash
gdb ./prog
(gdb) target remote 192.168.1.10:1234
(gdb) break main
(gdb) continue
```

交叉编译时：在宿主机使用 `aarch64-linux-gnu-gdb`。

### 9. 常见问题

| 现象 | 原因 | 解决方法 |
|------|------|---------|
| `No symbol table` | 未使用 `-g` 编译 | 使用 `-g` 重新编译 |
| 回溯中的 `??` 帧 | 缺少调试信息或栈损坏 | 安装 debuginfo 包；检查栈溢出 |
| `Cannot access memory at address` | 空指针解引用/已释放内存 | 解引用前检查指针；使用 ASan |
| 回溯中的 `SIGABRT` | `abort()` 或断言失败 | 向上查找帧找到断言位置 |
| GDB 在 `run` 时挂起 | 二进制等待输入 | 重定向 stdin：`run < /dev/null` |
| 断点位置错误 | 优化器移动了代码 | 使用 `-Og` 编译；或使用 `nexti` |

### 10. GDB 初始化文件（~/.gdbinit）

```gdb
set history save on
set history size 1000
set print pretty on
set print array on
set print array-indexes on
set pagination off
set confirm off
```

命令速查表，见 [references/cheatsheet.md](references/cheatsheet.md)。
美化打印器和 Python 脚本，见 [references/scripting.md](references/scripting.md)。

## 相关技能

- 使用 `skills/debuggers/core-dumps` 加载核心文件
- 使用 `skills/debuggers/lldb` 了解基于 LLDB 的工作流
- 使用 `skills/runtimes/sanitizers` 在需要调试器前发现 bug
- 使用 `skills/compilers/gcc` 了解 `-g` 标志详情
