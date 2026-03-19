# C++ 内存排序参考

## Happens-Before 关系

操作 A 与操作 B 之间的 **happens-before**（HB）关系意味着：当 B 执行时，A 的效果保证可见。

建立 HB 关系的方式：

1. **sequenced-before（顺序先于）**：同一线程内的程序顺序
2. **synchronizes-with（同步于）**：release 操作与读到其值的 acquire 操作之间存在同步关系
3. **传递性**：若 A HB B 且 B HB C，则 A HB C

```text
线程 1：                    线程 2：
x = 42;        ←─────────────────────────────────────
flag.store(true,             while(!flag.load(
  release);     ─ 同步于 ─    acquire));
                             assert(x == 42);  // HB 保证此断言成立
```

## 内存排序规则表

| 操作类型 | 有效排序 |
|----------------|----------------|
| 原子加载 | Relaxed, Consume, Acquire, SeqCst |
| 原子存储 | Relaxed, Release, SeqCst |
| 读-改-写（fetch_add, CAS 等） | 所有排序 |
| 内存屏障（Fence） | Relaxed, Acquire, Release, AcqRel, SeqCst |

## SeqCst 全局总顺序

`memory_order_seq_cst` 在所有线程的所有 `seq_cst` 操作之间建立单一的全局总顺序。每个线程观察到这些操作的顺序完全相同。

```cpp
std::atomic<bool> x{false}, y{false};
std::atomic<int> z{0};

void write_x() { x.store(true, std::memory_order_seq_cst); }
void write_y() { y.store(true, std::memory_order_seq_cst); }

void read_x_then_y() {
    while (!x.load(seq_cst));
    if (y.load(seq_cst)) z.fetch_add(1, seq_cst);
}
void read_y_then_x() {
    while (!y.load(seq_cst));
    if (x.load(seq_cst)) z.fetch_add(1, seq_cst);
}

// SeqCst 保证：两个读者都完成后，z 不可能为 0
// 使用较弱的排序时，z 可能为 0（两个读者都错过了对方的写入）
```

## CAS（比较并交换）模式

```cpp
// 强 CAS（不会虚假失败）
std::atomic<int> val{0};

int expected = 0;
bool success = val.compare_exchange_strong(
    expected,              // 失败时更新为实际值
    42,                    // 要写入的新值
    std::memory_order_acq_rel,   // 成功时的排序
    std::memory_order_relaxed    // 失败时的排序（仅加载）
);

// 弱 CAS（可能虚假失败，在重试循环中使用）
int expected = 0;
while (!val.compare_exchange_weak(expected, 42,
    std::memory_order_acq_rel,
    std::memory_order_relaxed)) {
    expected = 0;  // 失败时重置
}
```

CAS 排序规则：失败排序不能强于成功排序；失败排序不能是 Release 或 AcqRel（因为失败时只有加载操作）。

## 无锁栈

```cpp
template<typename T>
class LockFreeStack {
    struct Node {
        T data;
        Node* next;
    };
    std::atomic<Node*> head{nullptr};

public:
    void push(T val) {
        Node* node = new Node{val, nullptr};
        node->next = head.load(std::memory_order_relaxed);
        while (!head.compare_exchange_weak(
                node->next, node,
                std::memory_order_release,
                std::memory_order_relaxed)) {}
    }

    std::optional<T> pop() {
        Node* node = head.load(std::memory_order_acquire);
        while (node != nullptr &&
               !head.compare_exchange_weak(
                node, node->next,
                std::memory_order_acquire,
                std::memory_order_acquire)) {}
        if (node == nullptr) return std::nullopt;
        T val = std::move(node->data);
        // 注意：ABA 问题和安全内存回收未在此处理
        delete node;
        return val;
    }
};
```

## 平台内存模型

| 平台 | 默认排序 | 说明 |
|----------|-----------------|-------|
| x86/x86-64 | TSO（全存储顺序） | 加载不会与加载重排，存储不会与存储重排 |
| ARM64 | 弱序 | 最宽松；所有屏障需要显式指定 |
| POWER | 弱序 | 某些情况下比 ARM 更弱 |
| RISC-V | RVWMO | 按指令定义 |

x86 TSO 的含义：在 x86 上，Acquire/Release 操作本质上是"免费的"（无需显式屏障）。SeqCst 仍然需要 `mfence` 或锁定操作。在 ARM 上，每个 Acquire 需要一条 `dmb ish` 屏障指令。

## std::atomic_flag（最简原子类型）

```cpp
// 唯一保证无锁的原子类型
std::atomic_flag flag = ATOMIC_FLAG_INIT;  // 初始为 false

// 测试并置位（返回旧值，将其设为 true）
bool was_set = flag.test_and_set(std::memory_order_acquire);

// 清除（设为 false）
flag.clear(std::memory_order_release);

// C++20：仅测试不置位
bool val = flag.test(std::memory_order_acquire);
```

## Rust 排序对应关系

| C++ | Rust | 说明 |
|-----|------|-------|
| `memory_order_relaxed` | `Ordering::Relaxed` | |
| `memory_order_acquire` | `Ordering::Acquire` | |
| `memory_order_release` | `Ordering::Release` | |
| `memory_order_acq_rel` | `Ordering::AcqRel` | 仅用于读-改-写操作 |
| `memory_order_seq_cst` | `Ordering::SeqCst` | |
| `atomic_thread_fence(acquire)` | `fence(Ordering::Acquire)` | |
| `atomic_signal_fence` | （无直接对应） | |

## 快速选择指南

```text
仅用于计数（如统计信息）：
    → 所有操作使用 Relaxed

引用计数：
    → addref 使用 Relaxed
    → release 使用 AcqRel（检测归零）
    → 可选的最终加载使用 Acquire

单写者单读者标志位：
    → 存储使用 Release
    → 加载使用 Acquire

多写者单读者：
    → 所有修改使用 AcqRel
    → 读取使用 Acquire

需要跨多个原子变量的全局顺序：
    → 全部使用 SeqCst（但要做性能测试！）
```
