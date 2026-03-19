# SIMD 内联函数速查参考

## x86 头文件

```c
#include <immintrin.h>   // 所有 x86 SIMD（推荐单一引入）
#include <xmmintrin.h>   // SSE
#include <emmintrin.h>   // SSE2
#include <pmmintrin.h>   // SSE3
#include <tmmintrin.h>   // SSSE3
#include <smmintrin.h>   // SSE4.1
#include <nmmintrin.h>   // SSE4.2
#include <avxintrin.h>   // AVX
#include <avx2intrin.h>  // AVX2
#include <avx512fintrin.h> // AVX-512
#include <arm_neon.h>    // ARM NEON
```

## x86 向量类型

| 类型 | 位宽 | 元素 | 说明 |
|------|-------|----------|-------------|
| `__m64` | 64 位 | 不固定 | MMX（遗留） |
| `__m128` | 128 位 | 4x f32 | SSE 浮点 |
| `__m128d` | 128 位 | 2x f64 | SSE 双精度 |
| `__m128i` | 128 位 | 整数变体 | SSE 整数 |
| `__m256` | 256 位 | 8x f32 | AVX 浮点 |
| `__m256d` | 256 位 | 4x f64 | AVX 双精度 |
| `__m256i` | 256 位 | 整数变体 | AVX2 整数 |
| `__m512` | 512 位 | 16x f32 | AVX-512 浮点 |
| `__m512d` | 512 位 | 8x f64 | AVX-512 双精度 |
| `__m512i` | 512 位 | 整数变体 | AVX-512 整数 |

## SSE2 / AVX2 浮点内联函数

| 操作 | SSE2 (4xf32) | AVX2 (8xf32) |
|-----------|-------------|-------------|
| 对齐加载 | `_mm_load_ps` | `_mm256_load_ps` |
| 非对齐加载 | `_mm_loadu_ps` | `_mm256_loadu_ps` |
| 对齐存储 | `_mm_store_ps` | `_mm256_store_ps` |
| 非对齐存储 | `_mm_storeu_ps` | `_mm256_storeu_ps` |
| 加法 | `_mm_add_ps` | `_mm256_add_ps` |
| 减法 | `_mm_sub_ps` | `_mm256_sub_ps` |
| 乘法 | `_mm_mul_ps` | `_mm256_mul_ps` |
| 除法 | `_mm_div_ps` | `_mm256_div_ps` |
| FMA (a*b+c) | `_mm_fmadd_ps` (FMA) | `_mm256_fmadd_ps` |
| FMA (a*b-c) | `_mm_fmsub_ps` | `_mm256_fmsub_ps` |
| 最小值 | `_mm_min_ps` | `_mm256_min_ps` |
| 最大值 | `_mm_max_ps` | `_mm256_max_ps` |
| 平方根 | `_mm_sqrt_ps` | `_mm256_sqrt_ps` |
| 绝对值（掩码） | `_mm_andnot_ps(sign, v)` | `_mm256_andnot_ps` |
| 广播填充 | `_mm_set1_ps(x)` | `_mm256_set1_ps(x)` |
| 设置元素 | `_mm_set_ps(d,c,b,a)` | `_mm256_set_ps(...)` |
| 清零 | `_mm_setzero_ps()` | `_mm256_setzero_ps()` |
| 相等比较 | `_mm_cmpeq_ps` | `_mm256_cmp_ps(..., _CMP_EQ_OQ)` |
| 混合选择 | `_mm_blend_ps` | `_mm256_blend_ps` |
| 重排 | `_mm_shuffle_ps` | `_mm256_shuffle_ps` |
| 水平加法 | `_mm_hadd_ps` (SSE3) | `_mm256_hadd_ps` |

## AVX2 整数内联函数（常用）

| 操作 | 32 位整数 (8x32) |
|-----------|------------------|
| 加载 | `_mm256_loadu_si256` |
| 存储 | `_mm256_storeu_si256` |
| 加法 | `_mm256_add_epi32` |
| 减法 | `_mm256_sub_epi32` |
| 低位乘法 | `_mm256_mullo_epi32` |
| 按位与 | `_mm256_and_si256` |
| 按位或 | `_mm256_or_si256` |
| 按位异或 | `_mm256_xor_si256` |
| 左移 | `_mm256_slli_epi32(v, n)` |
| 右移 | `_mm256_srli_epi32(v, n)` |
| 聚集加载（32 位索引） | `_mm256_i32gather_epi32(base, idx, scale)` |
| 广播填充 | `_mm256_set1_epi32(x)` |
| 相等比较 | `_mm256_cmpeq_epi32` |
| 字节级混合 | `_mm256_blendv_epi8` |

## ARM NEON 类型

| 类型 | 元素 | 位宽 |
|------|----------|-------|
| `uint8x8_t` | 8x u8 | 64 位 |
| `uint8x16_t` | 16x u8 | 128 位 |
| `uint16x4_t` | 4x u16 | 64 位 |
| `uint16x8_t` | 8x u16 | 128 位 |
| `uint32x2_t` | 2x u32 | 64 位 |
| `uint32x4_t` | 4x u32 | 128 位 |
| `uint64x1_t` | 1x u64 | 64 位 |
| `uint64x2_t` | 2x u64 | 128 位 |
| `float32x2_t` | 2x f32 | 64 位 |
| `float32x4_t` | 4x f32 | 128 位 |
| `float64x2_t` | 2x f64 | 128 位 |

## NEON 加载/存储/运算

| 操作 | NEON (4xf32) |
|-----------|-------------|
| 加载 | `vld1q_f32(ptr)` |
| 存储 | `vst1q_f32(ptr, v)` |
| 加法 | `vaddq_f32(a, b)` |
| 减法 | `vsubq_f32(a, b)` |
| 乘法 | `vmulq_f32(a, b)` |
| FMA | `vfmaq_f32(acc, a, b)` — acc + a*b |
| 最小值 | `vminq_f32(a, b)` |
| 最大值 | `vmaxq_f32(a, b)` |
| 绝对值 | `vabsq_f32(v)` |
| 平方根 | `vsqrtq_f32(v)` |
| 广播填充 | `vdupq_n_f32(x)` |
| 清零 | `vdupq_n_f32(0.0f)` |
| 水平求和 | `vaddvq_f32(v)` — 水平加法规约 |

## 编译器特性开关

```c
// 为特定函数指定目标属性（GCC/Clang）
__attribute__((target("avx2,fma")))
void process_avx2(float *dst, const float *src, int n) {
    // 可在此使用 AVX2 和 FMA 内联函数
    // 即使整体编译未使用 -mavx2
}

__attribute__((target("sse4.2")))
uint32_t checksum_sse42(const char *data, size_t len) {
    // 使用 _mm_crc32_u8() 等
}

// 根据 CPU 特性动态派发
__attribute__((ifunc("resolve_process")))
void process(float *dst, const float *src, int n);

static typeof(process) *resolve_process(void) {
    if (__builtin_cpu_supports("avx2")) return process_avx2;
    if (__builtin_cpu_supports("sse4.2")) return process_sse42;
    return process_scalar;
}
```

## 在线资源

- Intel Intrinsics Guide（英特尔内联函数指南）：<https://www.intel.com/content/www/us/en/docs/intrinsics-guide/>
- ARM NEON 参考：<https://developer.arm.com/architectures/instruction-sets/intrinsics/>
- Compiler Explorer (Godbolt)：<https://godbolt.org/> — 查看汇编输出
- uops.info：指令延迟/吞吐量数据
