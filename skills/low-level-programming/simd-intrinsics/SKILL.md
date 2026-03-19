---
name: simd-intrinsics
description: x86（SSE/AVX）和 ARM（NEON）向量化 SIMD 内联函数技能。适用场景：阅读自动向量化报告、编写 SSE2/AVX2/NEON 内联函数、在运行时检查 CPU 特性标志、在编译器内置函数与原始内联函数之间做出选择，或诊断自动向量化失败原因。触发条件：查询 SIMD、SSE2、AVX2、NEON、intrinsics、-fopt-info-vec、自动向量化或向量化失败相关问题。
---

# SIMD 内联函数

## 用途

指导开发者使用 SIMD：阅读自动向量化输出、编写 SSE2/AVX2/NEON 内联函数、运行时 CPU 特性检测，以及在编译器自动向量化与手动内联函数之间做出选择。

## 触发场景

- "如何检查我的循环是否被自动向量化？"
- "如何编写 SSE2/AVX2 内联函数？"
- "自动向量化失败了——如何修复？"
- "如何在运行时检查 CPU 特性？"
- "我应该用内联函数还是让编译器自动向量化？"
- "如何为 ARM 编写 NEON 内联函数？"

## 工作流程

### 1. 检查自动向量化状态

```bash
# GCC：显示向量化信息
gcc -O2 -march=native -fopt-info-vec src/hot.c -o hot

# 详细模式：显示未向量化和已向量化的结果
gcc -O2 -march=native -fopt-info-vec-missed -fopt-info-vec-optimized src/hot.c

# Clang：向量化诊断信息
clang -O2 -march=native \
    -Rpass=loop-vectorize \
    -Rpass-missed=loop-vectorize \
    -Rpass-analysis=loop-vectorize \
    src/hot.c -o hot

# 未向量化诊断示例：
# hot.c:15:5: remark: loop not vectorized: value that could not be identified as
# reduction is used outside the loop [-Rpass-missed=loop-vectorize]
```

常见自动向量化阻碍因素：

| 阻碍因素 | 修复方案 |
|---------|-----|
| 循环携带依赖（Loop-carried dependency） | 重构代码消除依赖 |
| 数据相关的提前退出（早期返回） | 将退出条件移到循环之后 |
| 非连续内存访问 | 使用 gather/scatter 或重构数据结构 |
| 别名（指针可能重叠） | 添加 `__restrict__` 或 `restrict` |
| 迭代次数未知 | 添加 `__builtin_expect` 或提示 |
| 循环体中有函数调用 | 内联该函数 |

```c
// 添加 restrict 帮助编译器向量化
void add_arrays(float * __restrict__ dst,
                const float * __restrict__ a,
                const float * __restrict__ b,
                size_t n) {
    for (size_t i = 0; i < n; i++)
        dst[i] = a[i] + b[i];  // 现在可以向量化了
}
```

### 2. 运行时 CPU 特性检测

```c
// Linux：使用 __builtin_cpu_supports（GCC/Clang）
if (__builtin_cpu_supports("avx2")) {
    process_avx2(data, len);
} else if (__builtin_cpu_supports("sse4.2")) {
    process_sse42(data, len);
} else {
    process_scalar(data, len);
}

// 可检测的特性：
__builtin_cpu_supports("sse2")
__builtin_cpu_supports("sse4.1")
__builtin_cpu_supports("sse4.2")
__builtin_cpu_supports("avx")
__builtin_cpu_supports("avx2")
__builtin_cpu_supports("avx512f")
__builtin_cpu_supports("bmi")
__builtin_cpu_supports("bmi2")
__builtin_cpu_supports("fma")
```

```c
// 可移植方案：直接使用 CPUID
#include <cpuid.h>

static int has_avx2(void) {
    unsigned int eax, ebx, ecx, edx;
    // CPUID leaf 7, subleaf 0
    __cpuid_count(7, 0, eax, ebx, ecx, edx);
    return (ebx >> 5) & 1;  // bit 5 = AVX2
}
```

### 3. SSE2 / SSE4.2 内联函数（x86）

```c
#include <immintrin.h>  // 所有 x86 内联函数

// SSE2：128 位向量
// __m128  = 4 个 float
// __m128d = 2 个 double
// __m128i = 整数（8x16, 4x32, 2x64, 16x8）

void sum_floats_sse2(float *dst, const float *a, const float *b, int n) {
    int i = 0;
    for (; i <= n - 4; i += 4) {
        __m128 va = _mm_loadu_ps(a + i);  // 非对齐加载
        __m128 vb = _mm_loadu_ps(b + i);
        __m128 vc = _mm_add_ps(va, vb);
        _mm_storeu_ps(dst + i, vc);       // 非对齐存储
    }
    // 处理剩余元素
    for (; i < n; i++) dst[i] = a[i] + b[i];
}
```

### 4. AVX2 内联函数（x86）

```c
#ifdef __AVX2__
#include <immintrin.h>

// __m256  = 8 个 float，__m256d = 4 个 double，__m256i = 整数

void sum_floats_avx2(float *dst, const float *a, const float *b, int n) {
    int i = 0;
    for (; i <= n - 8; i += 8) {
        __m256 va = _mm256_loadu_ps(a + i);
        __m256 vb = _mm256_loadu_ps(b + i);
        __m256 vc = _mm256_add_ps(va, vb);
        _mm256_storeu_ps(dst + i, vc);
    }
    // SSE2 处理尾部（4 个元素）
    for (; i <= n - 4; i += 4) {
        __m128 va = _mm_loadu_ps(a + i);
        __m128 vb = _mm_loadu_ps(b + i);
        _mm_storeu_ps(dst + i, _mm_add_ps(va, vb));
    }
    // 标量处理尾部
    for (; i < n; i++) dst[i] = a[i] + b[i];
}

// 融合乘加（FMA）— 一条指令完成 a*b+c
void fma_avx2(float *dst, const float *a, const float *b, const float *c, int n) {
    for (int i = 0; i <= n - 8; i += 8) {
        __m256 va = _mm256_loadu_ps(a + i);
        __m256 vb = _mm256_loadu_ps(b + i);
        __m256 vc = _mm256_loadu_ps(c + i);
        _mm256_storeu_ps(dst + i, _mm256_fmadd_ps(va, vb, vc)); // dst = a*b + c
    }
}
#endif
```

编译选项：`gcc -O2 -mavx2 -mfma src/simd.c`

### 5. NEON 内联函数（ARM/AArch64）

```c
#include <arm_neon.h>

// float32x4_t = 4 个 float（128 位）
// float32x8_t = 8 个 float（ARM SVE — 可伸缩向量）
// uint8x16_t  = 16 个字节
// int32x4_t   = 4 个 int32

void sum_floats_neon(float *dst, const float *a, const float *b, int n) {
    int i = 0;
    for (; i <= n - 4; i += 4) {
        float32x4_t va = vld1q_f32(a + i);  // 加载 4 个 float
        float32x4_t vb = vld1q_f32(b + i);
        float32x4_t vc = vaddq_f32(va, vb);  // 加法
        vst1q_f32(dst + i, vc);               // 存储 4 个 float
    }
    for (; i < n; i++) dst[i] = a[i] + b[i];
}

// AArch64 FMA
void fma_neon(float *dst, const float *a, const float *b, const float *c, int n) {
    for (int i = 0; i <= n - 4; i += 4) {
        float32x4_t va = vld1q_f32(a + i);
        float32x4_t vb = vld1q_f32(b + i);
        float32x4_t vc = vld1q_f32(c + i);
        vst1q_f32(dst + i, vfmaq_f32(vc, va, vb));  // vc + va*vb
    }
}
```

编译选项：`gcc -O2 -march=armv8-a+simd src/simd.c`

### 6. 选择自动向量化还是手写内联函数

```text
编译器能自动向量化吗？
  → 优先尝试：添加 __restrict__，消除复杂控制流，对齐数据
  → 用 -fopt-info-vec 或 -Rpass=loop-vectorize 检查
  → 若已向量化：验证正确性和性能

仍然需要内联函数？
  → 优先使用编译器内置函数：__builtin_popcount, __builtin_ctz
  → 适合手写 SIMD 的场景：精细调优的 shuffle、gather/scatter、水平规约
  → 不必手写 SIMD 的场景：简单的逐元素操作（让编译器处理）
```

### 7. 对齐与性能

```c
// 对齐内存分配（_mm256_load_ps 需要对齐，_mm256_loadu_ps 可选）
float *buf = (float *)aligned_alloc(32, n * sizeof(float));
// AVX2 需要 32 字节对齐，AVX-512 需要 64 字节

// 向编译器提示对齐
float *__attribute__((aligned(32))) buf = ...;

// 数据已对齐时使用对齐加载（更快）
__m256 v = _mm256_load_ps(aligned_ptr);    // 要求 32 字节对齐
__m256 v = _mm256_loadu_ps(unaligned_ptr); // 任意对齐，在旧 CPU 上略慢
```

关于 Intel Intrinsics Guide 参考和 NEON 速查表，请参阅 [references/intel-intrinsics-guide.md](references/intel-intrinsics-guide.md)。

## 相关技能

- 使用 `skills/compilers/gcc` 了解 `-march`、`-msse4.2`、`-mavx2` 等标志
- 使用 `skills/compilers/clang` 获取向量化诊断和自动向量化控制
- 使用 `skills/profilers/linux-perf` 通过 perf stat 计数器衡量 SIMD 的性能影响
- 使用 `skills/low-level-programming/assembly-x86` 阅读 SIMD 汇编输出
