---
name: zig-compiler
description: Zig 编译器技能，用于系统编程。适用场景：编译 Zig 程序、选择优化模式、将 zig cc 用作 C 编译器、阅读 Zig 错误消息，或理解 Zig 的编译模型。触发条件：查询 zig build-exe、zig build-lib、优化模式、ReleaseSafe、ReleaseFast、ReleaseSmall、zig cc、zig ast-check 或 Zig 编译错误。
---

# Zig 编译器

## 目的

指导代理使用 Zig 编译器：优化模式、输出类型、将 `zig cc` 作为 C 编译器替代品、错误信息解读以及 Zig 编译流程。

## 触发场景

- "如何编译 Zig 程序？"
- "Zig 的优化模式有哪些，各自适用于什么场景？"
- "如何使用 zig cc 编译 C 代码？"
- "如何阅读 Zig 错误消息？"
- "如何编译 Zig 库？"
- "zig ast-check 是什么？"

## 工作流程

### 1. 基本编译

```bash
# 编译并运行单个文件
zig run src/main.zig

# 编译为可执行文件
zig build-exe src/main.zig

# 编译为静态库
zig build-lib src/mylib.zig

# 编译为共享库
zig build-lib src/mylib.zig -dynamic

# 编译为目标文件
zig build-obj src/main.zig

# 指定输出名称
zig build-exe src/main.zig -femit-bin=myapp
```

### 2. 优化模式

| 模式 | 标志 | `-O` 等价 | 用途 |
|------|------|-----------|------|
| `Debug`（默认）| `-O Debug` | `-O0 -g` | 编译快、全安全检查、带调试信息 |
| `ReleaseSafe` | `-O ReleaseSafe` | `-O2 + 检查` | 优化并保留安全检查 |
| `ReleaseFast` | `-O ReleaseFast` | `-O3` | 最高速度，移除安全检查 |
| `ReleaseSmall` | `-O ReleaseSmall` | `-Os` | 最小化二进制体积 |

```bash
zig build-exe src/main.zig -O Debug        # 开发构建
zig build-exe src/main.zig -O ReleaseSafe  # 带安全保障的生产版本
zig build-exe src/main.zig -O ReleaseFast  # 最高性能
zig build-exe src/main.zig -O ReleaseSmall # 嵌入式/WASM
```

`Debug` 和 `ReleaseSafe` 中的安全检查：
- 整数溢出 → 检测到后 panic，并显示源码位置
- 数组越界检查 → 越界时 panic
- 空指针解引用 → panic（而非崩溃）
- `unreachable` → panic
- 枚举标签验证 → 非法转换时 panic

`ReleaseFast`：将安全检查转换为`未定义行为`（与 C 的 `-O3` 语义相同）。仅在使用 `ReleaseSafe` 充分验证后才使用。

### 3. 目标规格

```bash
# 列出所有支持的目标
zig targets

# 为特定目标交叉编译
zig build-exe src/main.zig \
    -target aarch64-linux-gnu \
    -O ReleaseFast

# 嵌入式（无 OS）
zig build-exe src/main.zig \
    -target thumb-freestanding-eabi \
    -O ReleaseSmall

# WebAssembly
zig build-exe src/main.zig \
    -target wasm32-freestanding \
    -O ReleaseSmall \
    --export=main

# 常见目标三元组：cpu-os-abi
# x86_64-linux-gnu, x86_64-windows-gnu, aarch64-macos-none
# thumbv7m-freestanding-eabi, wasm32-wasi, wasm32-freestanding
```

### 4. zig cc——C 编译器替代品

Zig 自带一个 C/C++ 编译器（`zig cc` / `zig c++`），由 Clang 和 musl 提供支持。它是自包含的——无需系统 libc。

```bash
# 编译 C 代码
zig cc -O2 -Wall main.c -o myapp

# 编译 C++ 代码
zig c++ -std=c++17 -O2 main.cpp -o myapp

# 为 ARM 交叉编译 C（无需交叉工具链！）
zig cc -target aarch64-linux-gnu -O2 main.c -o myapp-arm

# 使用 musl 静态链接
zig cc -target x86_64-linux-musl main.c -o myapp-static

# 在 CMake 中使用（覆盖编译器）
CC="zig cc" CXX="zig c++" cmake -S . -B build
cmake --build build

# 在 Makefile 中使用
CC="zig cc" make
```

`zig cc` 相比 gcc/clang 的优势：
- 无需系统工具链（完全自包含）
- 内置对任意支持目标的交叉编译
- 始终附带最新版本的 clang
- 内置 musl libc，支持 Linux 静态构建

### 5. 输出格式

```bash
# 输出 LLVM IR
zig build-exe src/main.zig --emit-llvm-ir

# 输出汇编
zig build-exe src/main.zig --emit-asm
cat main.s

# 同时输出二进制和汇编
zig build-exe src/main.zig -femit-bin=myapp -femit-asm=myapp.s
```

### 6. AST 检查与语法验证

```bash
# 不编译，只检查语法
zig ast-check src/main.zig

# 格式化代码
zig fmt src/main.zig
zig fmt src/          # 格式化整个目录

# 检查格式而不修改
zig fmt --check src/

# 词法分析（调试 zig fmt 时使用）
zig tokenize src/main.zig
```

### 7. 读取 Zig 错误消息

Zig 错误消息包含：
- 源文件和行号
- 带箭头的列指示符
- 用于提供上下文的注释消息

```
src/main.zig:10:5: error: expected type 'u32', found 'i32'
    x: i32 = 5,
    ^
src/main.zig:7:5: note: struct field 'x' declared here
    x: u32,
    ^
```

关键错误模式：
| 错误 | 含义 |
|------|------|
| `error: expected type 'X', found 'Y'` | 类型不匹配 |
| `error: use of undeclared identifier 'X'` | 缺少导入或拼写错误 |
| `error: integer overflow` | 编译时溢出（在编译时捕获）|
| `error: cannot assign to constant` | 对 `const` 变量赋值 |
| `error: unused variable 'x'` | 所有变量必须被使用 |
| `error: unused function parameter 'x'` | 使用 `_ = x;` 抑制此错误 |

抑制"未使用"错误：
```zig
_ = unused_variable;  // 显式丢弃
```

### 8. 版本与环境

```bash
# 检查 Zig 版本
zig version

# 显示构建配置
zig env

# 显示标准库位置
zig env | grep lib_dir
```

关于优化模式详情和目标三元组参考，请参见 [references/zig-optimize-modes.md](references/zig-optimize-modes.md)。

## 相关技能

- 使用 `skills/zig/zig-build-system`——用于含 build.zig 的多文件项目
- 使用 `skills/zig/zig-cinterop`——用于从 Zig 调用 C 以及反向调用
- 使用 `skills/zig/zig-cross`——用于交叉编译目标和 sysroot
- 使用 `skills/zig/zig-debugging`——用于配合 GDB/LLDB 调试 Zig 二进制文件
