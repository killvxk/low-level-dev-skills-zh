---
name: llvm
description: LLVM IR 和 pass 流水线技能。适用场景：直接处理 LLVM 中间表示（IR）、运行 opt pass、使用 llc 生成 IR、检查或编写用于自定义 pass 的 LLVM IR，或理解 LLVM 后端如何将 IR 降级为汇编。触发条件：涉及 LLVM IR、opt、llc、llvm-dis、LLVM pass、IR 变换或构建基于 LLVM 工具的查询。
---

# LLVM IR 与工具

## 目的

引导开发者使用 LLVM IR 流水线：生成 IR、用 `opt` 运行优化 pass、用 `llc` 降级为汇编，以及检查 IR 以用于调试或性能工作。

## 触发场景

- "显示这个函数的 LLVM IR"
- "如何运行 LLVM 优化 pass？"
- "这条 LLVM IR 指令是什么意思？"
- "如何编写自定义 LLVM pass？"
- "为什么 LLVM 中的自动向量化没有生效？"

## 工作流程

### 1. 生成 LLVM IR

```bash
# 输出文本 IR（.ll）
clang -O0 -emit-llvm -S src.c -o src.ll

# 输出 bitcode（.bc）
clang -O2 -emit-llvm -c src.c -o src.bc

# 将 bitcode 反汇编为文本
llvm-dis src.bc -o src.ll
```

### 2. 用 `opt` 运行优化 pass

```bash
# 应用特定 pass
opt -passes='mem2reg,instcombine,simplifycfg' src.ll -S -o out.ll

# 标准优化流水线
opt -passes='default<O2>' src.ll -S -o out.ll
opt -passes='default<O3>' src.ll -S -o out.ll

# 列出可用 pass
opt --print-passes 2>&1 | less

# 在 pass 前后打印 IR
opt -passes='instcombine' --print-before=instcombine --print-after=instcombine src.ll -S -o out.ll 2>&1 | less
```

### 3. 用 `llc` 将 IR 降级为汇编

```bash
# 将 IR 编译为目标文件
llc -filetype=obj src.ll -o src.o

# 编译为汇编
llc -filetype=asm -masm-syntax=intel src.ll -o src.s

# 针对特定 CPU
llc -mcpu=skylake -mattr=+avx2 src.ll -o src.s

# 显示可用目标
llc --version
```

### 4. 检查 IR

理解关键 IR 构造：

| 构造 | 含义 |
|------|------|
| `alloca` | 栈分配（前 SSA；`mem2reg` 将其提升为寄存器） |
| `load`/`store` | 内存访问 |
| `getelementptr`（GEP） | 指针算术/字段访问 |
| `phi` | SSA φ 节点：合并来自前驱块的值 |
| `call`/`invoke` | 函数调用（`invoke` 有异常边） |
| `icmp`/`fcmp` | 整数/浮点比较 |
| `br` | 分支（条件或无条件） |
| `ret` | 返回 |
| `bitcast` | 位重解释（代码生成中为空操作） |
| `ptrtoint`/`inttoptr` | 指针↔整数（尽量避免） |

### 5. 关键 pass

| Pass | 作用 |
|------|------|
| `mem2reg` | 将 alloca 提升为 SSA 寄存器 |
| `instcombine` | 指令合并/窥孔优化 |
| `simplifycfg` | CFG 清理、死块消除 |
| `loop-vectorize` | 自动向量化 |
| `slp-vectorize` | 超字并行（直线代码向量化） |
| `inline` | 函数内联 |
| `gvn` | 全局值编号（公共子表达式消除） |
| `licm` | 循环不变代码外提 |
| `loop-unroll` | 循环展开 |
| `argpromotion` | 将指针参数提升为值 |
| `sroa` | 聚合体的标量替换 |

### 6. 调试错过的优化

```bash
# 为什么循环未向量化？
clang -O2 -Rpass-missed=loop-vectorize -Rpass-analysis=loop-vectorize src.c

# 转储 pass 流水线
clang -O2 -mllvm -debug-pass=Structure src.c -o /dev/null 2>&1 | less

# 每个 pass 后打印 IR（非常详细）
opt -passes='default<O2>' -print-after-all src.ll -S 2>&1 | less
```

### 7. 实用 LLVM 工具

| 工具 | 用途 |
|------|------|
| `llvm-dis` | bitcode → 文本 IR |
| `llvm-as` | 文本 IR → bitcode |
| `llvm-link` | 链接多个 bitcode 文件 |
| `llvm-lto` | 独立 LTO |
| `llvm-nm` | bitcode/目标文件中的符号 |
| `llvm-objdump` | 反汇编目标文件 |
| `llvm-profdata` | 合并/显示 PGO profile |
| `llvm-cov` | 覆盖率报告 |
| `llvm-mca` | 机器码分析器（吞吐量/延迟） |

binutils 等效工具见 `skills/binaries/binutils`。

## 相关技能

- 源代码级 Clang 标志使用 `skills/compilers/clang`
- 链接时 LTO 使用 `skills/binaries/linkers-lto`
- 微架构分析（配合 `llvm-mca`）使用 `skills/profilers/linux-perf`
