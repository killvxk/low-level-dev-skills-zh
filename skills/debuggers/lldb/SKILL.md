---
name: lldb
description: 用于 C/C++/Swift/Objective-C 程序的 LLDB 调试器技能。适用场景：在 macOS、FreeBSD 或 Linux-clang 环境中使用 LLDB 调试、将 GDB 思维模式映射到 LLDB 命令、在 Xcode 或 VS Code 中使用 LLDB，或调试 Swift/Objective-C。触发条件：查询 LLDB 命令、GDB 到 LLDB 的迁移、Apple 平台调试、LLDB Python 脚本，或使用 clang 构建二进制的 IDE 集成调试时激活。
---

# LLDB

## 用途

引导 LLDB 会话，并将已有的 GDB 知识映射到 LLDB。涵盖命令差异、Apple 平台特定内容、Python 脚本和 IDE 集成。

## 触发场景

- "我在 macOS 上需要调试 C++ 程序"
- "LLDB 与 GDB 有何不同？"
- "如何在 LLDB 中执行 [GDB 命令]？"
- "LLDB 显示变量 `<unavailable>`"
- "如何在 VS Code 中使用 LLDB？"
- "如何编写 LLDB Python 脚本？"

## 工作流程

### 1. 启动 LLDB

```bash
lldb ./prog                         # 加载二进制
lldb ./prog -- arg1 arg2            # 带参数
lldb -p 12345                       # 附加到 PID
lldb -c core.1234                   # 加载核心转储
lldb ./prog core.1234               # 二进制 + 核心文件
```

### 2. GDB → LLDB 命令对照

来源：<https://lldb.llvm.org/use/map.html>

| GDB | LLDB | 说明 |
|-----|------|------|
| `run [args]` | `process launch [args]` / `r` | |
| `continue` | `process continue` / `c` | |
| `next` | `thread step-over` / `n` | |
| `step` | `thread step-in` / `s` | |
| `nexti` | `thread step-inst-over` / `ni` | |
| `stepi` | `thread step-inst` / `si` | |
| `finish` | `thread step-out` / `finish` | |
| `break main` | `breakpoint set -n main` / `b main` | |
| `break file.c:42` | `breakpoint set -f file.c -l 42` / `b file.c:42` | |
| `break *0x400abc` | `breakpoint set -a 0x400abc` / `b -a 0x400abc` | |
| `watch x` | `watchpoint set variable x` / `wa s v x` | |
| `print x` | `frame variable x` / `p x` | |
| `print/x x` | `p/x x` | |
| `info locals` | `frame variable` / `fr v` | |
| `info args` | `frame variable --arguments` | |
| `backtrace` | `thread backtrace` / `bt` | |
| `frame N` | `frame select N` / `f N` | |
| `info threads` | `thread list` | |
| `thread N` | `thread select N` | |
| `thread apply all bt` | `thread backtrace all` | |
| `x/10wx addr` | `memory read -s4 -fx -c10 addr` / `x/10xw addr` | |
| `set var = 42` | `expression var = 42` / `expr var = 42` | |
| `quit` | `quit` / `q` | |

### 3. 断点

```lldb
# 按名称
b main
breakpoint set --name foo
breakpoint set --name foo --condition 'x > 0'

# 按文件:行
b file.c:42
breakpoint set --file file.c --line 42

# 按地址
b -a 0x100003f20

# 按正则
breakpoint set --func-regex '^MyClass::'

# 列出
breakpoint list / br l

# 删除
breakpoint delete 2

# 禁用/启用
breakpoint disable 1
breakpoint enable 1

# 命中时执行命令
breakpoint command add 1
  > p x
  > continue
  > DONE
```

### 4. 检查状态

```lldb
# 打印变量
p x
frame variable x
p *ptr
p arr[0]

# 打印表达式
expression x * 2 + 1
expr (int)sqrt(9.0)

# 所有局部变量
frame variable
fr v -a          # 包含参数

# 寄存器
register read
register read rip rsp

# 内存
memory read --size 4 --format x --count 10 0x7fff0000
x/10xw 0x7fff0000          # GDB 兼容语法

# 类型信息
image lookup --type MyClass
type lookup MyClass
```

### 5. 观察点

```lldb
watchpoint set variable x           # 写观察点
watchpoint set variable -w read x   # 读观察点
watchpoint set variable -w read_write x
watchpoint set expression -- &x     # 按地址

watchpoint list
watchpoint delete 1
```

### 6. 线程

```lldb
thread list
thread select 3
thread backtrace all
thread backtrace --count 5           # 限制深度

# 单线程步进
thread step-over                     # 只步进当前线程
```

### 7. macOS / Apple 平台特定

```lldb
# 在共享缓存中查找符号
image lookup --address 0x18ab12345
image lookup --name objc_msgSend

# Objective-C 方法断点
b "-[NSArray objectAtIndex:]"
b "+[NSString stringWithFormat:]"

# 检查 Objective-C 对象
po myObject                          # 打印对象（调用 -description）
po [arr count]

# 显示已加载的库
image list
image list -b                        # 简要形式（仅名称）
```

### 8. VS Code 集成

安装 `CodeLLDB` 扩展。`.vscode/launch.json`：

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug (lldb)",
      "type": "lldb",
      "request": "launch",
      "program": "${workspaceFolder}/build/prog",
      "args": [],
      "cwd": "${workspaceFolder}",
      "preLaunchTask": "build"
    }
  ]
}
```

### 9. LLDB Python 脚本

```python
import lldb

def print_all_threads(debugger, command, result, internal_dict):
    target = debugger.GetSelectedTarget()
    process = target.GetProcess()
    for thread in process:
        print(f"Thread {thread.GetIndexID()}: {thread.GetName()}")
        for frame in thread:
            print(f"  {frame}")

def __lldb_init_module(debugger, internal_dict):
    debugger.HandleCommand('command script add -f myscript.print_all_threads pthreads')
```

加载：`command script import /path/to/myscript.py`

完整的 GDB↔LLDB 命令对照，见 [references/gdb-lldb-map.md](references/gdb-lldb-map.md)。

## 相关技能

- 使用 `skills/debuggers/gdb` 了解 GDB 工作流
- 使用 `skills/debuggers/core-dumps` 进行核心转储分析
- 使用 `skills/compilers/clang` 使用调试信息构建
