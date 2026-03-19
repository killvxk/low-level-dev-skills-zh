---
name: debug-optimized-builds
description: 用于诊断发布代码问题的优化构建调试技能。适用场景：调试 RelWithDebInfo 构建、使用 -Og 实现可调试的优化、处理分离式 DWARF、应用 GDB 调度器锁定、读取内联帧，或理解"value optimized out"消息。触发条件：查询调试优化代码、RelWithDebInfo、-Og、GDB 中的内联函数、value optimized out、带 -O2 的 GDB 或调试发布构建时激活。
---

# 调试优化构建

## 用途

引导调试带优化编译的代码：选择合适的调试友好优化级别、读取内联帧、诊断"value optimized out"、使用分离式 DWARF 加快调试构建，以及应用针对优化代码的 GDB 技巧。

## 触发场景

- "GDB 显示 'value optimized out'——这是什么意思？"
- "如何调试发布构建？"
- "如何在 GDB 中查看内联函数帧？"
- "-O0 和 -Og 在调试上有什么区别？"
- "如何在 CMake 中使用 RelWithDebInfo？"
- "优化代码中的断点落在错误的行上"

## 工作流程

### 1. 选择正确的构建配置

```
目标？
├── 完全可调试，无优化
│   → -O0 -g                        （最慢，所有变量可见）
├── 可调试，部分优化（大多数开发工作推荐）
│   → -Og -g                        （-Og 保持良好的调试体验）
├── 带调试信息的发布构建（已发布，崩溃可调试）
│   → -O2 -g -gsplit-dwarf          （或 -O2 -g1 减少信息量）
└── 完整发布（无调试符号）
    → -O2 -DNDEBUG
```

**`-Og`**：GCC 的"调试友好优化"——启用不影响调试的优化。变量保留在 GDB 可见的寄存器中。行号保持准确。**开发的最佳平衡点。**

```bash
# GCC / Clang
gcc -Og -g -Wall main.c -o prog

# CMake 构建类型
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug          # -O0 -g
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo # -O2 -g -DNDEBUG
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release        # -O2 -DNDEBUG
```

### 2. "Value optimized out"——原因与解决方法

```text
(gdb) print my_variable
$1 = <optimized out>
```

这意味着编译器决定在此时不需要存储变量的值——可能是：
- 仅保留在寄存器中（不是 GDB 正在查看的寄存器）
- 通过常量传播折叠为常量
- 因为在此之后不再使用而被消除
- 被后续的优化值替代

**解决方法：**

```c
// 1. 将变量标记为 volatile（防止被优化掉）
volatile int counter = 0;
// 谨慎使用——会改变语义

// 2. 使用 GCC 属性
int counter __attribute__((used)) = 0;

// 3. 以较低优化级别编译有问题的翻译单元
// 在 CMake 中：
set_source_files_properties(tricky.c PROPERTIES COMPILE_FLAGS "-O0")

// 4. 对整个构建使用 -Og 而不是 -O2

// 5. 直接查看寄存器值
// (gdb) info registers
// (gdb) p/x $rax       # 值可能在寄存器中
```

### 3. 在 GDB 中读取内联帧

优化后，频繁调用的小函数会被内联。GDB 将这些显示为额外的帧：

```text
(gdb) bt
#0  process_packet (data=0x7ff..., len=<optimized out>)
    at network.c:45
#1  0x0000... in dispatch_handler (pkt=0x7ff...)
    at handler.c:102
#2  (inlined by) event_loop () at main.c:78
#3  0x0000... in main () at main.c:200

# (inlined by) 帧是虚拟的——显示被内联到上面实际帧中的调用链
```

```bash
# 导航内联帧
(gdb) frame 2          # 跳转到内联帧
(gdb) up               # 向上移动（包括内联帧）
(gdb) down             # 向下移动

# 显示包括内联帧在内的所有帧
(gdb) backtrace full

# 在内联函数内部设置断点
(gdb) break network.c:45      # 可能命中多个内联调用点
(gdb) break process_packet    # 命中所有内联展开点
```

### 4. 行号不一致

优化器重新排列指令，因此 GDB 中的"当前行"可能会跳转：

```bash
# 查看哪些指令对应哪些源代码行
(gdb) disassemble /s function_name    # 交错显示源码和汇编

# 按机器指令步进（在优化代码中更准确）
(gdb) si        # stepi — 一条机器指令
(gdb) ni        # nexti — 一条机器指令（不步入）

# 显示当前位置的混合源码/汇编
(gdb) layout split   # TUI 模式：源码 + 汇编并排
(gdb) set disassemble-next-line on

# 跳转到特定地址（当行步进不可靠时）
(gdb) jump *0x400a2c
```

### 5. 优化多线程代码的 GDB 调度器锁定

优化后，步进时线程可能以意外方式竞争：

```bash
# 锁定调度器——步进时只有当前线程运行
(gdb) set scheduler-locking on

# 模式：
# off      — 所有线程自由运行（默认）
# on       — 步进时只有当前线程运行
# step     — 单步时只有当前线程运行
#            （继续时所有线程运行）
# replay   — 用于逆向调试

# 常见调试会话
(gdb) set scheduler-locking step    # 步进时防止其他线程干扰
(gdb) break my_function
(gdb) continue
(gdb) set scheduler-locking on     # 检查时锁定
(gdb) next
(gdb) set scheduler-locking off    # 解锁以正常继续
```

### 6. 分离式 DWARF——更快的调试构建

分离式 DWARF 将调试信息卸载到 `.dwo` 文件，减少链接器输入：

```bash
# 使用分离式 DWARF 编译
gcc -g -gsplit-dwarf -O2 -c file.c -o file.o
# 生成：file.o（对象文件）+ file.dwo（DWARF 附属文件）

# 链接——最终二进制中无调试信息，只有引用
gcc -g -gsplit-dwarf file.o -o prog

# GDB 通过二进制中嵌入的路径找到 .dwo 文件
gdb prog    # 如果 .dwo 文件与二进制位于同一目录，自动工作

# 将所有 .dwo 打包到单个 .dwp 以供分发
dwp -o prog.dwp prog    # GNU dwp 工具
gdb prog    # 有 .dwp 在同一目录时

# CMake
add_compile_options(-gsplit-dwarf)
```

### 7. 优化构建的实用 GDB 命令

```bash
# 显示变量实际存储位置（寄存器 vs 栈）
(gdb) info locals           # 所有局部变量（可能显示 <optimized out>）
(gdb) info args             # 函数参数

# 强制求值表达式
(gdb) call (int)my_func(42)  # 调用实际函数获取值

# 直接监视内存地址（而非变量名）
(gdb) watch *0x7fffffffe430

# 打印内存内容
(gdb) x/10xw $rsp           # 栈指针处的 10 个字（十六进制）
(gdb) x/s 0x4008a0          # 地址处的字符串

# 无调试符号时捕获崩溃
(gdb) bt             # 回溯——即使无符号也显示地址
(gdb) info sharedlibrary    # 显示已加载的库以解析符号

# 优化调试的 .gdbinit 辅助设置
# set print pretty on
# set print array on
# set disassembly-flavor intel
```

## 相关技能

- 使用 `skills/debuggers/gdb` 了解完整的 GDB 会话管理
- 使用 `skills/debuggers/dwarf-debug-format` 了解 DWARF 调试信息详情
- 使用 `skills/debuggers/core-dumps` 对优化崩溃进行事后调试
- 使用 `skills/compilers/gcc` 了解 `-Og`、`-g` 和调试标志选择
