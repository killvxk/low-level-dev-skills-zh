---
name: memory-model
description: C++ 和 Rust 内存模型技能，用于并发编程。适用场景：理解内存排序、编写无锁数据结构、使用 std::atomic 或 Rust 原子类型、诊断数据竞争，或为原子操作选择正确的内存顺序。触发条件：查询内存排序、acquire-release、seq_cst、relaxed 原子操作、happens-before、内存屏障、std::atomic 或 Rust 原子排序相关问题。
---

# 内存模型

## 用途

指导开发者理解 C++ 和 Rust 内存模型：内存排序、happens-before 关系、原子操作、内存屏障（fence），以及无锁数据结构的实践模式。

## 触发场景

- "C++ 内存模型是什么？"
- "我的原子操作应该使用哪种内存顺序？"
- "acquire-release 和 seq_cst 有什么区别？"
- "如何在 C++ 中使用 std::atomic？"
- "Rust 原子类型中的 acquire/release 是什么？"
- "如何实现无锁队列？"

## 工作流程

### 1. 内存排序概览

现代 CPU 和编译器会为了性能对操作进行重排。内存模型规定了允许哪些重排，以及如何实现同步。

```text
排序强度（由弱到强）：
Relaxed < Release/Acquire < AcqRel < SeqCst

排序越强 = 同步越多 = 正确性更高，但速度更慢
排序越弱 = 屏障越少 = 速度更快，但需要仔细分析
```

### 2. 内存排序类型

| 排序 | C++ | Rust | 含义 |
|-------|-----|------|--------------|
| Relaxed | `memory_order_relaxed` | `Ordering::Relaxed` | 无顺序保证，仅保证原子性 |
| Consume | `memory_order_consume` | （使用 Acquire） | 数据依赖排序 |
| Acquire | `memory_order_acquire` | `Ordering::Acquire` | 该加载操作能看到匹配 release 之前的所有写入 |
| Release | `memory_order_release` | `Ordering::Release` | 该存储之前的所有写入对 acquire 端可见 |
| AcqRel | `memory_order_acq_rel` | `Ordering::AcqRel` | 读-改-写操作同时具备 acquire 和 release 语义 |
| SeqCst | `memory_order_seq_cst` | `Ordering::SeqCst` | 所有 seq_cst 操作之间存在全局总顺序 |

### 3. C++ std::atomic

```cpp
#include <atomic>
#include <thread>

std::atomic<int> counter{0};
std::atomic<bool> ready{false};

// 生产者线程
void producer() {
    data = 42;                              // (1) 写入数据
    ready.store(true, std::memory_order_release);  // (2) 发出信号
}

// 消费者线程
void consumer() {
    while (!ready.load(std::memory_order_acquire));  // (3) 等待信号
    assert(data == 42);                              // (4) 保证能看到 (1) 的写入
}
```

acquire-release 保证：若线程 A 对 X 执行 **release store**，线程 B 执行能读到 A 写入值的 **acquire load**，则 A 在 release 之前的所有写入在 B 执行 acquire 之后均可见。

### 4. 选择正确的排序

```text
用途？
├── 计数器（只需原子性，顺序无关）              → Relaxed
├── 引用计数（递减 + 最终检查）                 → AcqRel（递减），Acquire（检查是否为零）
├── 从一个线程向另一个线程发布数据              → Release（存储），Acquire（加载）
├── 互斥 / mutex 实现                          → AcqRel / SeqCst
├── 多生产者多消费者无锁队列                    → SeqCst（最安全的起点）
└── 序列号检查（简单标志位）                    → Release + Acquire
```

### 5. 常见模式

```cpp
// 模式一：自旋锁（Spinlock）
class Spinlock {
    std::atomic_flag flag = ATOMIC_FLAG_INIT;
public:
    void lock() {
        while (flag.test_and_set(std::memory_order_acquire))
            ; // 自旋等待
    }
    void unlock() {
        flag.clear(std::memory_order_release);
    }
};

// 模式二：引用计数（Reference counting）
class RefCounted {
    std::atomic<int> refcount{1};
public:
    void addref() {
        refcount.fetch_add(1, std::memory_order_relaxed);  // 只需原子性
    }
    void release() {
        if (refcount.fetch_sub(1, std::memory_order_acq_rel) == 1) {
            // AcqRel 确保能看到其他释放者的所有写入
            delete this;
        }
    }
};

// 模式三：单次初始化（One-time initialisation）
class LazyInit {
    std::atomic<void*> ptr{nullptr};
    std::mutex mtx;
public:
    void* get() {
        void* p = ptr.load(std::memory_order_acquire);
        if (p == nullptr) {
            std::lock_guard lock(mtx);
            p = ptr.load(std::memory_order_relaxed);
            if (p == nullptr) {
                p = create();
                ptr.store(p, std::memory_order_release);
            }
        }
        return p;
    }
};
```

### 6. Rust 原子类型

```rust
use std::sync::atomic::{AtomicBool, AtomicUsize, Ordering};
use std::sync::Arc;

// 简单计数器
let counter = Arc::new(AtomicUsize::new(0));

// 递增
counter.fetch_add(1, Ordering::Relaxed);

// 读取
let val = counter.load(Ordering::Relaxed);

// 发布/订阅模式
static READY: AtomicBool = AtomicBool::new(false);

// 发布者线程
unsafe { DATA = 42; }  // 写入数据
READY.store(true, Ordering::Release);  // 发出信号

// 订阅者线程
while !READY.load(Ordering::Acquire) {}
let d = unsafe { DATA };  // 安全：保证能看到发布者的写入
```

### 7. 内存屏障（Fence）

内存屏障在不针对特定变量执行原子操作的情况下提供排序保证：

```cpp
// C++ 屏障 — 等效于全局内存屏障
std::atomic_thread_fence(std::memory_order_acquire);  // Acquire 屏障
std::atomic_thread_fence(std::memory_order_release);  // Release 屏障

// 典型用法：多个原子写入后使用一个屏障
relaxed_atomic_a.store(1, std::memory_order_relaxed);
relaxed_atomic_b.store(2, std::memory_order_relaxed);
std::atomic_thread_fence(std::memory_order_release);  // 对以上所有操作生效的屏障
sentinel.store(true, std::memory_order_relaxed);
```

### 8. 常见错误

| 错误 | 修复方案 |
|---------|-----|
| 发布/订阅场景使用 Relaxed | 存储使用 Release，加载使用 Acquire |
| 到处使用 SeqCst | 先做性能分析；使用能保证正确性的最弱排序 |
| 忘记非原子加载本身不是原子的 | 所有共享可变数据需要原子类型或互斥锁 |
| 在 C++ 中用 `volatile` 保证线程安全 | `volatile` 不是内存排序工具，请使用 `atomic` |
| 不使用 SeqCst 却假设顺序一致性 | 不同平台有不同的默认一致性 |

关于内存排序规则和 happens-before 参考，请参阅 [references/cpp-memory-ordering.md](references/cpp-memory-ordering.md)。

## 相关技能

- 使用 `skills/runtimes/sanitizers` — TSan 可检测涉及非原子访问的数据竞争
- 使用 `skills/rust/rust-sanitizers-miri` 通过 Miri 检测 Rust 内存排序违规
- 使用 `skills/low-level-programming/assembly-x86` 理解生成的屏障指令
- 使用 `skills/debuggers/gdb` 调试并发程序中的线程状态
