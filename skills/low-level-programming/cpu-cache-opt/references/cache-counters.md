# 缓存性能计数器参考

## perf stat 缓存事件

### 通用（跨 CPU 可移植）

```bash
perf stat -e cache-references,cache-misses ./prog
```

| 事件 | 含义 |
|------|------|
| `cache-references` | 最后一级缓存（LLC）访问次数 |
| `cache-misses` | 最后一级缓存未命中次数 |

### x86 Intel PMU 事件

```bash
# 完整 L1/L2/L3 细分
perf stat -e \
    L1-dcache-loads,L1-dcache-load-misses,\
    L1-dcache-stores,L1-dcache-store-misses,\
    L2-dcache-loads,L2-dcache-load-misses,\
    LLC-loads,LLC-load-misses,LLC-stores,LLC-store-misses \
    ./prog
```

```bash
# 高级 Intel 事件（Skylake/Icelake）
perf stat -e \
    mem_load_retired.l1_miss,\
    mem_load_retired.l2_miss,\
    mem_load_retired.l3_miss,\
    mem_inst_retired.all_loads,\
    mem_load_l3_hit_retired.xsnp_hitm \
    ./prog
```

### 伪共享检测

```bash
# HITM = 缓存行在另一个核心中被修改后命中（伪共享指标）
perf stat -e \
    mem_load_l3_hit_retired.xsnp_hitm,\
    mem_load_l3_miss_retired.remote_hitm,\
    machine_clears.memory_ordering \
    ./prog
```

`xsnp_hitm` 或 `remote_hitm` 数值高 = 存在伪共享。

### ARM 缓存事件

```bash
# ARM64 缓存事件
perf stat -e \
    L1-dcache-load-misses,\
    L1-dcache-loads,\
    cache-misses,cache-references \
    ./prog

# ARM PMU 专用事件
perf stat -e \
    r0003,\   # L1D_CACHE
    r0006,\   # BUS_ACCESS
    r0017     # L2D_CACHE
    ./prog
```

## 解读缓存命中率

| 指标 | 计算公式 | 健康值 | 警告阈值 |
|------|---------|--------|---------|
| L1 未命中率 | L1-misses / L1-loads | < 1% | > 5% |
| LLC 未命中率 | LLC-misses / LLC-loads | < 1% | > 5% |
| 缓存未命中率 | cache-misses / cache-references | < 1% | > 5% |

## valgrind cachegrind

```bash
# 模拟缓存行为（无需真实硬件）
valgrind --tool=cachegrind --cache-sim=yes \
         --I1=32768,8,64 --D1=32768,8,64 \
         --LL=6291456,12,64 \
         ./prog

# 用缓存事件标注源码
cg_annotate cachegrind.out.* --auto=yes

# 比较两次运行结果
cg_diff cachegrind.out.before cachegrind.out.after
```

输出格式：

```text
=============================================================
I   refs:      1,234,567
I1  misses:        1,234
LLi misses:          123
I1  miss rate:      0.10%
LLi miss rate:      0.01%

D   refs:      2,345,678  (1,234,567 rd + 1,111,111 wr)
D1  misses:       23,456  (   12,345 rd +    11,111 wr)
LLd misses:        2,345  (    1,234 rd +     1,111 wr)
D1  miss rate:      1.00% (    1.00% + 1.00%)
LLd miss rate:      0.10% (    0.10% + 0.10%)
```

## 结构体布局分析

```bash
# GCC：显示结构体填充
gcc -g -O0 -Wpadded src/hot.c 2>&1 | grep "Wpadded"

# pahole 工具：显示结构体布局
pahole -C MyStruct ./myapp

# 输出示例：
struct MyStruct {
    int                        x;        /*     0     4 */
    /* XXX 4 bytes hole, try to pack */
    double                     y;        /*     8     8 */
    int                        z;        /*    16     4 */
    /* size: 24, cachelines: 1 */
};
```

## 缓存友好的内存分配模式

```c
// 缓存行对齐分配
#include <stdlib.h>

// C11
void *buf = aligned_alloc(64, 1024 * sizeof(float));

// POSIX
void *buf;
posix_memalign(&buf, 64, 1024 * sizeof(float));

// C++（C++17）
#include <memory>
auto buf = std::make_unique<float[]>(1024);  // 堆分配，可能未对齐
// 或：
alignas(64) float buf[1024];  // 栈上对齐

// 用于 STL 容器的自定义对齐分配器
template<typename T, size_t Align = 64>
struct AlignedAllocator {
    using value_type = T;
    T* allocate(size_t n) {
        return static_cast<T*>(aligned_alloc(Align, n * sizeof(T)));
    }
    void deallocate(T* p, size_t) { free(p); }
};

std::vector<float, AlignedAllocator<float>> vec(1024);
```

## 硬件预取器行为

现代 CPU 的硬件预取器能够检测：

- 顺序访问模式（步幅为 1）
- 固定步幅模式（步幅为 2、4……）
- 指针追踪（有限支持）

硬件预取器无法处理的情况：

- 不规则访问（随机、链表遍历）
- 访问模式依赖于计算得出的索引

适合使用手动预取的场景：

- 步幅在编译时已知但对硬件预取器来说太大
- 通过链式数据结构进行指针追踪
- 已知未来地址的软件流水线

```c
// 链表预取模式
Node *next = head;
while (next) {
    Node *curr = next;
    next = curr->next;
    if (next) __builtin_prefetch(next, 0, 1);  // 预取下一个节点
    process(curr->data);
}
```
