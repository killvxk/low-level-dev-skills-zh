---
name: intel-vtune-amd-uprof
description: Intel VTune 和 AMD uProf 微架构分析技能。适用场景：分析热点、微架构瓶颈、内存访问模式、流水线停顿，或使用 Roofline 模型。涵盖 VTune 社区版（免费）以及作为免费替代方案的 AMD uProf。触发条件：查询 VTune、uProf、微架构分析、流水线停顿、内存带宽、Roofline 模型或硬件性能分析相关问题。
---

# Intel VTune 与 AMD uProf

## 用途

指导开发者使用 Intel VTune Profiler（免费社区版）和 AMD uProf 进行 CPU 微架构分析：热点识别、微架构分析、内存访问模式优化、流水线停顿诊断，以及 Roofline 模型分析。

## 触发场景

- "如何使用 Intel VTune 分析我的代码？"
- "什么是流水线停顿，如何减少它？"
- "如何使用 VTune 分析内存带宽？"
- "Roofline 模型是什么，如何使用？"
- "如何使用 AMD uProf 作为 VTune 的免费替代？"
- "我的代码缓存命中率很好，但还是很慢"

## 工作流程

### 1. VTune 安装（免费社区版）

```bash
# 下载 Intel VTune Profiler（社区版——免费）
# https://www.intel.com/content/www/us/en/developer/tools/oneapi/vtune-profiler.html

# 在 Linux 上安装
source /opt/intel/oneapi/vtune/latest/env/vars.sh

# CLI 用法
vtune -collect hotspots ./prog
vtune -collect microarchitecture-exploration ./prog
vtune -collect memory-access ./prog

# 在 GUI 中查看结果
vtune-gui &
# 文件 → 打开结果 → 选择 .vtune 目录

# 或使用 amplxe-cl（旧版 CLI）
amplxe-cl -collect hotspots ./prog
amplxe-cl -report hotspots -r result/
```

### 2. 分析类型

| 分析类型 | 发现的问题 | 使用时机 |
|----------|--------------|-------------|
| Hotspots（热点） | CPU 密集型函数 | 第一步——找出时间消耗所在 |
| Microarchitecture Exploration（微架构探索） | IPC、流水线停顿、已退休指令 | 热点之后——为何热点慢？ |
| Memory Access（内存访问） | 缓存缺失、DRAM 带宽、NUMA | 内存受限的代码 |
| Threading（线程） | 锁竞争、并行效率 | 多线程代码 |
| HPC Performance（HPC 性能） | 向量化、内存、Roofline | HPC/科学计算代码 |
| I/O | 磁盘和网络瓶颈 | I/O 受限的代码 |

### 3. 热点分析

```bash
# 采集并报告热点
vtune -collect hotspots -result-dir hotspots_result ./prog

# 按 CPU 时间报告函数排名
vtune -report hotspots -r hotspots_result -format csv | head -20

# CLI 输出示例：
# Function       CPU Time  Module
# compute_fft    4.532s    libfft.so
# matrix_mult    2.108s    prog
# parse_input    0.234s    prog
```

构建时包含调试信息以获得有意义的符号：
```bash
gcc -O2 -g ./prog.c -o prog     # 符号在 VTune 中可见
gcc -O2 -g -gsplit-dwarf -fno-omit-frame-pointer ./prog.c -o prog  # 更好的调用栈
```

### 4. 微架构探索——流水线停顿

```bash
vtune -collect microarchitecture-exploration -r micro_result ./prog
vtune -report summary -r micro_result
```

需要检查的关键指标：

| 指标 | 含义 | 良好值 |
|--------|---------|-----------|
| IPC（每时钟指令数） | 每个时钟周期退休的指令数 | x86：目标 > 2.0 |
| CPI（每指令时钟数） | IPC 的倒数 | 越低越好 |
| Bad Speculation（错误预测） | 分支预测失败 | < 5% |
| Front-End Bound（前端受限） | 指令解码瓶颈 | < 15% |
| Back-End Bound（后端受限） | 执行单元或内存停顿 | < 30% |
| Retiring（已退休） | 有效工作占比 | 理想 > 70% |
| Memory Bound（内存受限） | 等待内存的周期占比 | < 20% |

```
流水线分析（自顶向下方法论）：
├── Retiring（好，有效工作）
├── Bad Speculation（分支预测失败）
├── Front-End Bound（前端受限）
│   ├── Fetch Latency（取指延迟：指令缓存缺失、分支预测失败）
│   └── Fetch Bandwidth（取指带宽）
└── Back-End Bound（后端受限）
    ├── Memory Bound（内存受限）
    │   ├── L1 Bound → L1 缓存缺失
    │   ├── L2 Bound → L2 缓存缺失
    │   ├── L3 Bound → L3 缓存缺失
    │   └── DRAM Bound → 主存带宽受限
    └── Core Bound → ALU/计算受限
```

### 5. 内存访问分析

```bash
# 采集内存访问分析数据
vtune -collect memory-access -r mem_result ./prog

# 关键输出部分：
# - Memory Bound：等待内存的时间占比
# - LLC（末级缓存）缺失率
# - DRAM Bandwidth：实际达到的 GB/s 与理论峰值
# - NUMA：跨 socket 访问（多 socket 系统）
```

解读 DRAM 带宽：
```
DRAM Bandwidth: 18.4 GB/s
Peak Theoretical: 51.2 GB/s
Utilization: 36% — 可能不受 DRAM 带宽限制
```

若受 DRAM 带宽限制：优化数据布局（AoS → SoA）、减小工作集、改善空间局部性。

### 6. AMD uProf——AMD CPU 的免费替代方案

```bash
# 下载 AMD uProf
# https://www.amd.com/en/developer/uprof.html

# CLI 分析
AMDuProfCLI collect --config tbp ./prog          # 基于时间的分析
AMDuProfCLI collect --config assess ./prog       # 微架构评估
AMDuProfCLI collect --config memory ./prog       # 内存访问

# 生成报告
AMDuProfCLI report -i /tmp/uprof_result/ -o report.html

# 打开 GUI
AMDuProf &
```

AMD uProf 指标与 VTune 等效对应：
- `Retired Instructions` → IPC 分析
- `Branch Mispredictions` → Bad Speculation（错误预测）
- `L1/L2/L3 Cache Misses` → Memory Bound 各层级
- `Data Cache Accesses` → 缓存效率

### 7. Roofline 模型

Roofline 模型通过将实际性能与硬件极限对比，判断代码是计算受限还是内存受限：

```
性能（GFLOPS/s）
     |                    _______________
峰值 |                 /
性能 |              /  计算受限
     |           /
     |        /
     |     /  内存带宽受限
     |  /
     +------------------------------→
        算术强度（FLOPS/Byte）
```

```bash
# VTune Roofline 数据采集
vtune -collect hpc-performance -r roofline_result ./prog
# 然后：VTune GUI → Roofline 视图

# 手动计算：
# 算术强度 = FLOPS / 访问的内存字节数
# 峰值 FLOPS = CPU数 × 核数 × 频率 × 每核每周期FLOPS数
# 峰值带宽 = 硬件规格（如 DDR4-3200 双通道为 51.2 GB/s）

# 使用 likwid-perfctr 手动采集 Roofline 数据（Linux）
likwid-perfctr -C 0 -g FLOPS_DP ./prog          # 双精度 FLOPS
likwid-perfctr -C 0 -g MEM ./prog               # 内存带宽
```

## 相关技能

- 使用 `skills/profilers/hardware-counters` 通过 perf stat 采集原始 PMU 事件
- 使用 `skills/profilers/linux-perf` 在 Linux 上进行基于 perf 的分析
- 使用 `skills/low-level-programming/cpu-cache-opt` 优化内存访问模式
- 使用 `skills/low-level-programming/simd-intrinsics` 通过向量化提升 FLOPS 性能
