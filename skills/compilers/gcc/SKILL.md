---
name: gcc
description: C/C++ 项目的 GCC 编译器技能。适用场景：选择优化级别、警告标志、调试构建、LTO、sanitizer 插桩，或诊断 GCC 编译错误。涵盖调试与发布构建的标志选择、ABI 问题、预处理器宏、配置引导优化（PGO）及与构建系统的集成。触发条件：涉及 gcc 标志、编译错误、性能调优、警告抑制或跨标准编译的查询。
---

# GCC

## 目的

引导开发者使用 GCC：标志选择、构建模式、警告分类、PGO、LTO 及常见错误模式。假设项目使用 GNU Make、CMake 或 shell 脚本。

## 触发场景

- "发布构建应该使用哪些标志？"
- "GCC 给出了我不理解的警告/错误"
- "如何用 GCC 启用 LTO / PGO？"
- "如何使用 `-fsanitize` 编译？"
- "我的二进制文件太大/太慢"
- 未定义引用错误、ABI 不匹配、符号缺失

## 工作流程

### 1. 选择构建模式

| 目标 | 推荐标志 |
|------|----------|
| 调试 | `-g -O0 -Wall -Wextra` |
| 调试 + 可调试的优化 | `-g -Og -Wall -Wextra` |
| 发布 | `-O2 -DNDEBUG -Wall` |
| 发布（最大性能，仅限本机） | `-O3 -march=native -DNDEBUG` |
| 发布（最小尺寸） | `-Os -DNDEBUG` |
| Sanitizer（开发） | `-g -O1 -fsanitize=address,undefined` |

始终显式传递 `-std=c11` / `-std=c++17`（或所需标准）。切勿依赖隐式默认值。

### 2. 警告纪律

从 `-Wall -Wextra` 开始。要进行更严格的标准合规性检查，添加 `-Wpedantic`。在 CI 中将所有警告视为错误：`-Werror`。

仅在狭窄作用域内抑制特定警告：

```c
#pragma GCC diagnostic push
#pragma GCC diagnostic ignored "-Wunused-parameter"
// ...
#pragma GCC diagnostic pop
```

除非作为处理第三方头文件的最后手段，否则不要传递 `-w`（它会静默所有警告）。

### 3. 调试信息

- `-g` — DWARF 调试信息，默认级别 2
- `-g3` — 包含宏定义（配合 GDB `macro expand` 使用）
- `-ggdb` — 针对 GDB 优化的 DWARF 扩展
- `-gsplit-dwarf` — 分离 `.dwo` 文件；减少链接时间，`debuginfod` 需要此选项

需要在 GDB 中查看可读的优化代码时，将 `-g` 与 `-Og`（而非 `-O0`）配合使用。

### 4. 优化决策树

```text
需要在固定机器上最大吞吐量？
  是 -> -O3 -march=native -flto
  否 -> 有性能分析数据？
           是 -> -O2 -fprofile-use
           否 -> -O2
尺寸受限（嵌入式、共享库）？
  是 -> -Os（或 clang 的 -Oz）
```

`-O3` vs `-O2`：`-O3` 添加激进的循环转换（`-funswitch-loops`、`-fpeel-loops`、`-floop-interchange`）和更激进的内联。仅在基准测试后使用 `-O3`；它有时会因 i-cache 压力而导致性能退步。

`-Ofast`：启用 `-ffast-math`，会破坏 IEEE 754 语义（NaN 处理、结合律）。除非数值域明确允许，否则避免使用。

### 5. 链接时优化（LTO）

```bash
# 编译
gcc -O2 -flto -c foo.c -o foo.o
gcc -O2 -flto -c bar.c -o bar.o
# 链接（必须再次传递 -flto）
gcc -O2 -flto foo.o bar.o -o prog
```

将 LTO 目标文件归档到静态库时，使用 `gcc-ar` / `gcc-ranlib` 代替 `ar` / `ranlib`。

并行 LTO：`-flto=auto`（使用 `make` 风格的 jobserver）或 `-flto=N`。

完整标志参考见 [references/flags.md](references/flags.md)。链接器级 LTO 配置见 `skills/binaries/linkers-lto`。

### 6. 配置引导优化（PGO）

```bash
# 步骤 1：插桩
gcc -O2 -fprofile-generate prog.c -o prog_inst
# 步骤 2：使用代表性工作负载运行
./prog_inst < workload.input
# 步骤 3：使用 profile 优化
gcc -O2 -fprofile-use -fprofile-correction prog.c -o prog
```

`-fprofile-correction` 处理多线程运行产生的 profile 数据不一致问题。

### 7. 预处理器与标准

- 查看宏展开：`gcc -E file.c | less`
- 转储预定义宏：`gcc -dM -E - < /dev/null`
- 强制严格标准：`-std=c11 -pedantic-errors`
- 禁用 GNU 扩展：`-std=c11`（而非 `-std=gnu11`）

### 8. 常见错误分类

| 症状 | 可能原因 | 解决方法 |
|------|----------|----------|
| `undefined reference to 'foo'` | 缺少 `-lfoo` 或链接顺序错误 | 添加 `-lfoo`；将 `-l` 标志移到目标文件之后 |
| `multiple definition of 'x'` | 变量在头文件中定义（而非仅声明） | 头文件中加 `extern`，在一个 `.c` 文件中定义 |
| `implicit declaration of function` | 缺少 `#include` | 添加头文件 |
| `warning: incompatible pointer types` | 错误的类型转换或缺少原型 | 修复类型；检查头文件 |
| C++ 的 ABI 错误 | 混用 `-std=` 或不同的 `libstdc++` | 统一所有编译单元的 `-std=` |
| `relocation truncated` | 32 位相对重定位溢出 | 使用 `-mcmodel=large` 或重构代码 |

sanitizer 报告请使用 `skills/runtimes/sanitizers`。

### 9. 实用单行命令

```bash
# 显示 -O2 启用的所有标志
gcc -Q --help=optimizers -O2 | grep enabled

# 仅预处理（检查 include/宏）
gcc -E -dD src.c -o src.i

# 汇编输出（Intel 语法）
gcc -S -masm=intel -O2 foo.c -o foo.s

# 显示 include 搜索路径
gcc -v -E - < /dev/null 2>&1 | grep -A20 '#include <...>'

# 检查是否支持某个标志
gcc -Q --help=target | grep march
```

完整标志速查表见 [references/flags.md](references/flags.md)。
常见错误模式和示例见 [references/examples.md](references/examples.md)。

## 相关技能

- 添加 `-fsanitize=*` 构建使用 `skills/runtimes/sanitizers`
- 切换到 clang/LLVM 使用 `skills/compilers/clang`
- 高级 LTO 链接器标志使用 `skills/binaries/linkers-lto`
- 调试 GCC 构建的二进制文件使用 `skills/debuggers/gdb`
