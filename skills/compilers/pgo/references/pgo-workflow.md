# PGO 工作流程参考

## GCC 剖析数据格式

| 格式 | 标志 | 说明 |
|------|------|------|
| GCOV（经典） | `-fprofile-generate` / `-fprofile-use` | `.gcda` + `.gcno` 文件 |
| AutoFDO | `-fauto-profile=file` | 通过 `create_gcov` 从 perf 数据转换 |

## Clang 剖析数据格式

| 格式 | 标志 | 说明 |
|------|------|------|
| 基于 IR（插桩）| `-fprofile-instr-generate` / `-fprofile-instr-use` | `.profraw` → 合并 → `.profdata` |
| 采样（SamplePGO）| `-fprofile-sample-use` | 来自 perf/DTrace，无开销 |
| 上下文敏感 PGO | `-fcs-profile-generate` | 两阶段 IR-PGO，用于更深层上下文 |

## llvm-profdata 命令

```bash
# 合并多个原始剖析文件
llvm-profdata merge -output=merged.profdata *.profraw

# 带权重合并（工作负载 A 比 B 权重更高）
llvm-profdata merge -output=merged.profdata \
    -weighted-input=3,workloadA.profraw \
    -weighted-input=1,workloadB.profraw

# 显示剖析统计信息
llvm-profdata show --all-functions merged.profdata | head -50

# 两个剖析文件的重叠度（检查代表性）
llvm-profdata overlap profile1.profdata profile2.profdata
```

## 上下文敏感 PGO（CS-PGO）工作流程

CS-PGO 通过追踪调用点上下文提供更精确的内联决策：

```bash
# 阶段 1：常规 PGO
clang -O2 -fprofile-instr-generate prog.c -o prog.instr1
./prog.instr1 < workload.input
llvm-profdata merge -output=stage1.profdata *.profraw

# 阶段 2：使用阶段 1 剖析数据进行 CS-PGO 插桩
clang -O2 -fprofile-use=stage1.profdata \
      -fcs-profile-generate prog.c -o prog.instr2
./prog.instr2 < workload.input
llvm-profdata merge -output=cs.profdata *.profraw

# 最终构建
clang -O2 -fprofile-use=cs.profdata prog.c -o prog.cspgo
```

## 工作负载代表性

PGO 构建的质量取决于收集剖析数据所使用的工作负载。

检查清单：

- [ ] 工作负载覆盖所有主要代码路径（热循环、分支）
- [ ] 工作负载时长：至少 30 秒的代表性执行
- [ ] 多工作负载合并：给类生产环境场景赋予更高权重
- [ ] 避免仅覆盖一次性启动路径（除非启动性能很重要）

警示信号：

- 在小型合成基准上训练并用于通用场景部署
- 仅在错误路径上训练
- 从调试构建收集剖析数据（插桩应使用 `-O2`）

## BOLT 配置参考

```bash
llvm-bolt prog -data prof.fdata -o prog.bolt \
    -reorder-blocks=ext-tsp     # 最佳基本块重排算法
    -reorder-functions=hfsort   # Hutch 排序函数布局
    -split-functions             # 拆分热/冷函数部分
    -split-all-cold              # 将所有冷代码移至 .cold 节
    -eliminate-unreachable       # 移除死代码
    -frame-opt=hot               # 优化热函数中的帧指针用法
    -use-gnu-stack               # 兼容 GNU 栈
    -dyno-stats                  # 打印优化统计信息
```

## 基准测试模板

```bash
#!/bin/bash
set -e
WORKLOAD="./bench_input"
RUNS=5

hyperfine --runs $RUNS "./prog_baseline $WORKLOAD" \
          "./prog_pgo $WORKLOAD" \
          "./prog_bolt $WORKLOAD" \
          --export-markdown results.md
```
