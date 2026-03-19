---
name: cpu-cache-opt
description: 用于 C/C++ 和 Rust 的 CPU 缓存优化技能。适用场景：诊断缓存未命中、改善数据布局以提高缓存效率、使用 perf stat 缓存计数器、理解伪共享、预取，或设计 AoS 与 SoA 数据布局。触发条件：查询缓存未命中、缓存行、伪共享、perf 缓存计数器、数据布局优化、预取、AoS 与 SoA，或 L1/L2/L3 缓存性能。
---

# CPU 缓存优化

## 目的

指导代理进行缓存感知编程：使用 perf 诊断缓存未命中、数据布局变换（AoS→SoA）、伪共享检测与修复、预取，以及缓存友好的算法设计。

## 触发条件

- "我的程序缓存未命中率很高 — 如何修复？"
- "什么是伪共享，如何检测？"
- "应该使用 AoS 还是 SoA 数据布局？"
- "如何用 perf 测量缓存性能？"
- "如何使用 __builtin_prefetch？"
- "我的多线程程序因缓存问题比单线程更慢"

## 工作流程

### 1. 测量缓存性能

```bash
# 基本缓存计数器
perf stat -e cache-references,cache-misses,cycles,instructions ./prog

# L1/L2/L3 未命中细分
perf stat -e \
    L1-dcache-load-misses,\
    L1-dcache-loads,\
    L2-dcache-load-misses,\
    LLC-load-misses,\
    LLC-loads \
    ./prog

# 缓存未命中率 = L1-dcache-load-misses / L1-dcache-loads
# > 5% 值得关注；> 20% 非常严重

# 伪共享检测
perf stat -e \
    machine_clears.memory_ordering,\
    mem_load_l3_hit_retired.xsnp_hitm \
    ./prog
```

### 2. 缓存行基础

- 缓存行大小：x86-64、ARM（大多数平台）上为 **64 字节**
- L1 缓存：32–64 KB，~4 个周期延迟
- L2 缓存：256 KB–1 MB，~12 个周期延迟
- L3 缓存：6–64 MB，~40 个周期延迟
- 主内存：~200–300 个周期延迟

```c
// 查询缓存行大小
long cache_line = sysconf(_SC_LEVEL1_DCACHE_LINESIZE);

// 将数据对齐到缓存行
struct alignas(64) HotData {
    int counter;
    // ... 60 字节数据，恰好装入一行
};

// C 语言写法
typedef struct {
    int x;
} __attribute__((aligned(64))) AlignedData;
```

### 3. AoS 与 SoA 数据布局

```c
// AoS（结构体数组）— 默认布局
struct Particle {
    float x, y, z;     // 位置（12 字节）
    float vx, vy, vz;  // 速度（12 字节）
    float mass;         // （4 字节）
    int   flags;        // （4 字节）
};
Particle particles[N];  // 如果循环只需要位置，这种布局很差

// 问题：访问 particles[i].x 会加载 x,y,z,vx,vy,vz,mass,flags
// 但我们只需要 x,y,z → 75% 的已加载数据被浪费

// SoA（数组结构体）— 对 SIMD 和顺序访问更友好
struct ParticlesSoA {
    float *x, *y, *z;
    float *vx, *vy, *vz;
    float *mass;
    int   *flags;
};

// 访问 x[i]（i=0..N）会加载 16 个连续的 x 值 → 0% 浪费
// 自动向量化效果也更好
```

### 4. 常见缓存不友好模式

```c
// 差：随机访问（链表遍历）
Node *node = head;
while (node) {
    process(node->data);
    node = node->next;  // 指针追踪 = 每个节点一次缓存未命中
}

// 更好：池分配，使节点连续存放
// 或者：改写为使用索引的连续数组

// 差：矩阵遍历的步幅超过缓存行
for (int i = 0; i < N; i++)
    for (int j = 0; j < M; j++)
        sum += matrix[j][i];  // 按列访问行优先数组

// 好：行优先访问
for (int i = 0; i < N; i++)
    for (int j = 0; j < M; j++)
        sum += matrix[i][j];

// 差：包含热字段和冷字段的大结构体
struct Record {
    int id;           // 热：每次迭代都访问
    char name[128];   // 冷：很少访问
    int value;        // 热
    char desc[256];   // 冷
};

// 好：分离热数据和冷数据
struct RecordHot { int id; int value; };
struct RecordCold { char name[128]; char desc[256]; };
RecordHot hot_data[N];
RecordCold cold_data[N];
```

### 5. 伪共享（False Sharing）

当两个线程写入位于同一缓存行的不同变量时，就会发生伪共享，导致持续的缓存行失效。

```c
// 差：计数器很可能在同一缓存行（各 8 字节，行 = 64 字节）
int counter_a;  // 线程 A 的计数器
int counter_b;  // 线程 B 的计数器

// 都在同一缓存行 → 每次写入都会使另一个线程的缓存失效

// 好：填充到不同缓存行
struct alignas(64) PaddedCounter {
    int value;
    char padding[60];  // 确保下一个计数器在不同缓存行
};

PaddedCounter counters[NUM_THREADS];
// 线程 i：counters[i].value++

// C++ 标准做法
struct alignas(std::hardware_destructive_interference_size) PaddedCounter {
    int value;
};
```

### 6. 预取（Prefetching）

手动预取提示，用于隐藏内存延迟：

```c
#include <immintrin.h>  // 或 <xmmintrin.h>

// 预取用于读取（locality 0=非时序, 3=高时序）
__builtin_prefetch(ptr, 0, 3);  // 预取读，高时序
__builtin_prefetch(ptr, 1, 3);  // 预取写，高时序

// SSE 预取（x86）
_mm_prefetch((char*)ptr, _MM_HINT_T0);   // L1
_mm_prefetch((char*)ptr, _MM_HINT_T1);   // L2
_mm_prefetch((char*)ptr, _MM_HINT_T2);   // L3
_mm_prefetch((char*)ptr, _MM_HINT_NTA);  // 非时序（流式）

// 典型模式：提前 N 次迭代预取
#define PREFETCH_DIST 8
for (int i = 0; i < N; i++) {
    if (i + PREFETCH_DIST < N)
        __builtin_prefetch(&data[i + PREFETCH_DIST], 0, 3);
    process(data[i]);
}
```

预取规则：

- 预取太早 = 使用前缓存被换出
- 预取太晚 = 没有效益
- 预取距离 = 内存延迟 / 每次迭代时间（通常 8–32 个元素）

### 7. 缓存友好的算法设计

```c
// 矩阵运算的循环分块/分块（tiling）
// 处理适合缓存的小块，而非整行/整列
#define BLOCK 64  // 根据 L1 缓存大小调整

void matrix_mult_blocked(float *C, float *A, float *B, int N) {
    for (int i = 0; i < N; i += BLOCK)
    for (int k = 0; k < N; k += BLOCK)
    for (int j = 0; j < N; j += BLOCK)
    // 内部块适合 L1 缓存
    for (int ii = i; ii < i + BLOCK && ii < N; ii++)
    for (int kk = k; kk < k + BLOCK && kk < N; kk++)
    for (int jj = j; jj < j + BLOCK && jj < N; jj++)
        C[ii*N+jj] += A[ii*N+kk] * B[kk*N+jj];
}
```

关于 perf 缓存事件参考和伪共享检测模式，请参阅 [references/cache-counters.md](references/cache-counters.md)。

## 相关技能

- 使用 `skills/profilers/linux-perf` 进行 `perf stat` 和 `perf record` 缓存测量
- 使用 `skills/profilers/valgrind` — cachegrind 可模拟缓存行为
- 使用 `skills/low-level-programming/simd-intrinsics` — SoA 布局与 SIMD 向量化配合效果更好
- 使用 `skills/low-level-programming/memory-model` 了解并发场景下的伪共享
