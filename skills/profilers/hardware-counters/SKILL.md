---
name: hardware-counters
description: 硬件性能计数器技能，用于底层 CPU 分析。适用场景：使用 perf stat 采集 PMU 事件、使用 PAPI 库、测量缓存缺失率和分支预测失败率、计算 IPC，或将 PMU 事件与源代码行关联。触发条件：查询硬件计数器、PMU 事件、perf stat -e、PAPI、缓存缺失率、分支预测失败、IPC 测量或 CPU 性能事件相关问题。
---

# 硬件性能计数器

## 用途

指导开发者进行硬件性能计数器分析：使用 `perf stat -e` 采集 PMU 事件、通过 PAPI 库实现可移植的计数器访问、解读缓存缺失率和分支预测失败率、计算 IPC，以及使用 `perf annotate` 将事件关联到源代码行。

## 触发场景

- "如何用 perf 测量缓存缺失率？"
- "如何统计分支预测失败次数？"
- "如何用 perf 计算 IPC（每时钟指令数）？"
- "如何使用 PAPI 库访问硬件计数器？"
- "如何找出哪些源代码行导致了最多缓存缺失？"
- "如何用性能计数器测量内存带宽？"

## 工作流程

### 1. perf stat — 基本计数器采集

```bash
# 基本硬件事件汇总
perf stat ./prog

# 输出示例：
#  Performance counter stats for './prog':
#
#      1,234,567,890      instructions
#        456,789,012      cycles
#         12,345,678      cache-misses         #    1.23 % of all cache refs
#         23,456,789      branch-misses        #    2.34 % of all branches
#
#       0.456789012 seconds time elapsed

# 派生指标（从输出中计算）
# IPC = instructions / cycles = 1,234,567,890 / 456,789,012 ≈ 2.70
# CPI = cycles / instructions ≈ 0.37
```

### 2. 使用 -e 指定 PMU 事件

```bash
# 指定硬件事件
perf stat -e instructions,cycles,cache-misses,branch-misses ./prog

# L1/L2/L3 缓存事件
perf stat -e \
  L1-dcache-loads,L1-dcache-load-misses,\
  L2-loads,L2-load-misses,\
  LLC-loads,LLC-load-misses \
  ./prog

# 内存带宽（Intel）
perf stat -e \
  uncore_imc/cas_count_read/,\
  uncore_imc/cas_count_write/ \
  ./prog

# TLB 缺失
perf stat -e dTLB-loads,dTLB-load-misses,iTLB-loads,iTLB-load-misses ./prog

# 分支预测失败率
perf stat -e branches,branch-misses ./prog
# 失败率 = branch-misses / branches × 100%

# 查看可用事件（因 CPU 而异）
perf list hardware          # 通用硬件事件
perf list cache             # 缓存事件
perf list pmu               # 当前 CPU 的原始 PMU 事件
```

### 3. 关键指标与阈值

| 指标 | 计算公式 | 健康 | 需关注 |
|--------|---------|---------|-----------|
| IPC | instructions / cycles | > 2.0（现代 x86） | < 1.0 |
| L1 缺失率 | L1-misses / L1-accesses | < 1% | > 5% |
| LLC 缺失率 | LLC-misses / LLC-accesses | < 1% | > 10% |
| 分支预测失败率 | branch-misses / branches | < 1% | > 5% |
| MPKI | 每千条指令的缺失次数 | — | L3 MPKI > 10 = 内存受限 |

```bash
# 计算 MPKI（每千条指令的缺失数）
perf stat -e instructions,LLC-load-misses ./prog
# MPKI = LLC-load-misses / (instructions / 1000)
```

### 4. 原始 PMU 事件（CPU 特定）

对于通用别名中没有的事件，使用原始事件码：

```bash
# Intel：使用 perf list 或查阅 Intel SDM
# 格式：rXXYY，其中 XX=umask，YY=event code
perf stat -e r0124 ./prog    # Intel 原始事件示例

# 使用 ocperf 列出 Intel 事件（OpenCL Perf Events）
pip install ocperf
ocperf.py list | grep "mem_load"

# 使用 libpfm4 获取事件名称
pfm_ls | grep "MEM_LOAD"
perf stat -e $(pfm_ls | grep "MEM_LOAD_RETIRED.L3_MISS") ./prog

# AMD：方式类似
perf stat -e r04041 ./prog   # AMD 原始事件
```

### 5. 使用 perf record/annotate 进行源码级分析

```bash
# 采集硬件事件
perf record -e LLC-load-misses -g ./prog

# 注解：按缓存缺失数排序显示源代码行
perf annotate --stdio

# 交互模式（需要调试符号）
perf report
# 在函数上按 'a' 进行注解

# 组合：采集热点 + 注解
perf record -e cycles:u -g ./prog
perf annotate --symbol=my_function --stdio 2>/dev/null | head -40

# 注解输出示例：
# Percent | Source code
#   45.23 |     for (int i = 0; i < N; i++)
#    3.12 |         sum += data[i];   ← 缓存缺失（跨步访问）
```

### 6. PAPI — 硬件计数器的可移植 API

PAPI 提供跨不同 CPU 架构的可移植 C API：

```c
#include <papi.h>
#include <stdio.h>

int main(void) {
    int Events[] = {PAPI_TOT_INS, PAPI_TOT_CYC,
                    PAPI_L2_TCM,  PAPI_BR_MSP};
    long long values[4];

    if (PAPI_library_init(PAPI_VER_CURRENT) != PAPI_VER_CURRENT) {
        fprintf(stderr, "PAPI init failed\n");
        return 1;
    }

    PAPI_start_counters(Events, 4);

    // --- 待测量的代码 ---
    do_work();
    // --------------------

    PAPI_stop_counters(values, 4);

    printf("Instructions:      %lld\n", values[0]);
    printf("Cycles:            %lld\n", values[1]);
    printf("IPC:               %.2f\n", (double)values[0]/values[1]);
    printf("L2 cache misses:   %lld\n", values[2]);
    printf("Branch mispred:    %lld\n", values[3]);

    return 0;
}
```

```bash
# 使用 PAPI 编译
gcc -O2 -g -o prog prog.c -lpapi

# 查看当前系统上可用的 PAPI 事件
papi_avail -a | head -30
papi_native_avail | grep "L3"    # 包含 "L3" 的原生事件
```

常用 PAPI 预设事件：

| 预设 | 事件 |
|--------|-------|
| `PAPI_TOT_INS` | 总指令数 |
| `PAPI_TOT_CYC` | 总周期数 |
| `PAPI_L1_DCM` | L1 数据缓存缺失 |
| `PAPI_L2_TCM` | L2 总缓存缺失 |
| `PAPI_L3_TCM` | L3 总缓存缺失 |
| `PAPI_BR_MSP` | 分支预测失败 |
| `PAPI_TLB_DM` | 数据 TLB 缺失 |
| `PAPI_FP_INS` | 浮点指令数 |
| `PAPI_VEC_INS` | 向量/SIMD 指令数 |

### 7. Intel PCM（性能计数器监视器）

```bash
# Intel PCM — 系统级计数器，现代内核无需 root
git clone https://github.com/intel/pcm
cd pcm && cmake -S . -B build && cmake --build build

# 测量内存带宽
./build/bin/pcm-memory 1    # 每 1 秒采样一次

# CPU 利用率 + IPC
./build/bin/pcm 1

# 每 socket 的缓存缺失细分
./build/bin/pcm 1 -csv | head -20
```

## 相关技能

- 使用 `skills/profilers/intel-vtune-amd-uprof` 进行有指导的微架构分析
- 使用 `skills/profilers/linux-perf` 进行 perf record/report 和火焰图生成
- 使用 `skills/low-level-programming/cpu-cache-opt` 应用缓存优化模式
- 使用 `skills/low-level-programming/simd-intrinsics` 提升 FLOPS/cycle 指标
