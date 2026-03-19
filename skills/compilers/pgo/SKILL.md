---
name: pgo
description: 适用于 GCC 和 Clang 的 C/C++ 性能剖析引导优化（Profile-Guided Optimisation）技能。适用场景：在标准优化到达瓶颈后进一步压榨运行时性能、实现两阶段 PGO 构建、收集剖析数据，或使用 BOLT 进行链接后优化。触发条件：查询 PGO、profile-guided optimization、fprofile-generate、fprofile-use、插桩构建或 BOLT 时激活。
---

# PGO（性能剖析引导优化）

## 用途

引导完整的 PGO 工作流程：插桩构建 → 代表性负载 → 收集剖析数据 → 优化构建，涵盖 GCC 和 Clang，以及用于链接后优化的 BOLT。

## 触发场景

- "如何使用 PGO 加速我的二进制文件？"
- "什么是性能剖析引导优化，何时应该使用？"
- "如何使用 `-fprofile-generate` 和 `-fprofile-use`？"
- "我的 `-O3` 构建还不够快——下一步怎么办？"
- "BOLT 与 PGO 有何不同？"
- "如何收集具有代表性的剖析数据？"

## 工作流程

### 1. 何时使用 PGO

```text
是否已应用 -O3 -march=native？
  否  → 先应用标准优化
  是  → 工作负载是否分支密集或调用模式不规则？
          是 → PGO 可能带来 5-30% 的提升
          否  → PGO 可能帮助不大；先用 linux-perf 做性能分析
```

PGO 对以下场景最有帮助：

- 具有大量冷/热代码路径的大型二进制文件（编译器、数据库、服务器）
- 静态预测错误的分支密集型代码
- 内联决策通过剖析数据改善的函数调用密集型代码

### 2. GCC PGO 工作流程

```bash
# 步骤 1：插桩构建
gcc -O2 -fprofile-generate -fprofile-dir=./pgo-data \
    prog.c -o prog_instr

# 步骤 2：使用代表性负载运行
./prog_instr < workload1.input
./prog_instr < workload2.input
# 在 ./pgo-data/ 中生成 .gcda 文件

# 步骤 3：使用剖析数据构建优化二进制文件
gcc -O2 -fprofile-use -fprofile-dir=./pgo-data \
    -fprofile-correction \
    prog.c -o prog_pgo
```

`-fprofile-correction`：处理并行或非确定性运行导致的剖析计数不一致。始终包含此选项。

### 3. Clang PGO 工作流程（基于 IR，推荐）

```bash
# 步骤 1：插桩构建
clang -O2 -fprofile-instr-generate prog.c -o prog_instr

# 步骤 2：运行负载（生成 default.profraw）
./prog_instr < workload.input
LLVM_PROFILE_FILE="prog-%p.profraw" ./prog_instr  # 并行运行时按 PID 生成文件

# 步骤 3：合并原始剖析数据
llvm-profdata merge -output=prog.profdata *.profraw

# 步骤 4：优化构建
clang -O2 -fprofile-instr-use=prog.profdata prog.c -o prog_pgo
```

Clang 的 IR PGO 比 GCC 更精准，并支持 `SamplePGO`（基于采样，无插桩开销）。

### 4. Clang SamplePGO（采样，无插桩）

```bash
# 步骤 1：使用帧指针构建以获得准确调用栈
clang -O2 -fno-omit-frame-pointer prog.c -o prog

# 步骤 2：使用 perf 采样
perf record -b -e cycles:u ./prog < workload.input
perf script -F ip,brstack > perf.script  # 或使用 perf2bolt

# 步骤 3：转换 perf 数据
llvm-profgen --binary=./prog --perf-script=perf.script \
             --output=prog.profdata

# 步骤 4：优化构建
clang -O2 -fprofile-sample-use=prog.profdata prog.c -o prog_spgo
```

SamplePGO 适合无插桩开销的生产环境剖析。

### 5. CMake 集成

```cmake
option(PGO_INSTRUMENT "使用 PGO 插桩构建" OFF)
option(PGO_USE "使用 PGO 剖析数据构建" OFF)

if(PGO_INSTRUMENT)
    add_compile_options(-fprofile-instr-generate)
    add_link_options(-fprofile-instr-generate)
endif()

if(PGO_USE)
    add_compile_options(-fprofile-instr-use=${CMAKE_SOURCE_DIR}/prog.profdata)
    add_link_options(-fprofile-instr-use=${CMAKE_SOURCE_DIR}/prog.profdata)
endif()
```

构建脚本：

```bash
# 阶段 1：插桩
cmake -S . -B build-pgo-instr -DPGO_INSTRUMENT=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-pgo-instr -j$(nproc)

# 收集剖析数据
./build-pgo-instr/prog < workload.input
llvm-profdata merge -output=prog.profdata *.profraw

# 阶段 2：优化
cmake -S . -B build-pgo -DPGO_USE=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build-pgo -j$(nproc)
```

### 6. BOLT（链接后二进制优化）

BOLT 根据剖析数据重新排列最终二进制文件中的函数和基本块，提升指令缓存局部性。在 PGO 之后使用可额外获得 5-15% 的提升。

```bash
# 步骤 1：使用重定位支持构建
clang -O2 -Wl,--emit-relocs prog.c -o prog

# 步骤 2：使用 perf 收集剖析数据
perf record -e cycles:u -b ./prog < workload.input
perf2bolt prog -p perf.data -o prog.fdata

# 或使用插桩 BOLT
llvm-bolt prog -instrument -o prog.instr
./prog.instr < workload.input
# 生成 /tmp/prof.fdata

# 步骤 3：应用 BOLT 优化
llvm-bolt prog -data prog.fdata -o prog.bolt \
    -reorder-blocks=ext-tsp \
    -reorder-functions=hfsort \
    -split-functions \
    -split-all-cold \
    -dyno-stats
```

### 7. 验证 PGO 效果

```bash
# 对比插桩版本与 PGO 构建的性能
perf stat ./prog_baseline < workload.input
perf stat ./prog_pgo < workload.input

# 检查每个版本的热点函数
perf record ./prog_pgo < workload.input
perf report --stdio | head -30
```

完整工作流程详情及 Clang 与 GCC 剖析格式说明，见 [references/pgo-workflow.md](references/pgo-workflow.md)。

## 相关技能

- 使用 `skills/compilers/gcc` 了解 GCC 标志上下文
- 使用 `skills/compilers/clang` 了解 Clang PGO 和 SamplePGO 设置
- 使用 `skills/profilers/linux-perf` 收集 SamplePGO 的 perf 数据
- 使用 `skills/profilers/flamegraphs` 在应用 PGO 前识别热点路径
