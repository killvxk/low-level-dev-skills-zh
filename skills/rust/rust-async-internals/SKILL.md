---
name: rust-async-internals
description: Rust 异步内部原理技能，用于理解和调试异步 Rust。适用场景：理解 Future trait 和 poll 模型、Pin 与 Unpin、tokio 任务调度、使用 tokio-console 调试异步调用栈、追踪 waker 泄漏、使用 select! 和 join!，或避免在异步上下文中阻塞。触发条件：查询 Rust 异步内部原理、Future poll、Pin、Unpin、tokio-console、waker、异步调用栈、select!、join! 或异步中的阻塞问题。
---

# Rust 异步内部原理

## 目的

引导 agent 深入理解 Rust 异步/await 内部原理：Future trait 与 poll 循环、用于自引用类型的 `Pin`/`Unpin`、tokio 的任务模型、使用 tokio-console 诊断异步调用栈、查找 waker 泄漏，以及常见的 `select!`/`join!` 陷阱。

## 触发场景

- "Rust 中 async/await 究竟是如何工作的？"
- "Rust 异步中的 Pin 和 Unpin 是什么？"
- "我的异步代码很慢——如何分析性能？"
- "如何使用 tokio-console 调试异步任务？"
- "异步中有阻塞调用——该怎么办？"
- "select! 是如何工作的，有哪些陷阱？"

## 工作流程

### 1. Future trait — poll 模型

```rust
// std::future::Future（简化版）
pub trait Future {
    type Output;
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<Self::Output>;
}

pub enum Poll<T> {
    Ready(T),    // 计算完成，T 为结果
    Pending,     // 尚未就绪，已注册 waker，将再次被 poll
}
```

执行模型：
1. 调用 `.await` 时，会对 future 调用 `poll()`
2. 若返回 `Pending`：当前任务注册其 waker 并让出给运行时
3. 当 waker 被触发（I/O 就绪、定时器到期）后，运行时重新 poll
4. 若返回 `Ready(val)`：`.await` 表达式求值为 `val`

### 2. 实现一个简单的 Future

```rust
use std::{
    future::Future,
    pin::Pin,
    task::{Context, Poll},
    time::{Duration, Instant},
};

struct Delay { deadline: Instant }

impl Delay {
    fn new(dur: Duration) -> Self {
        Delay { deadline: Instant::now() + dur }
    }
}

impl Future for Delay {
    type Output = ();

    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        if Instant::now() >= self.deadline {
            Poll::Ready(())
        } else {
            // 注册 waker — 运行时调用 waker.wake() 来重新 poll
            // 生产环境中：应注册到 I/O 反应器或定时器轮
            let waker = cx.waker().clone();
            let deadline = self.deadline;
            std::thread::spawn(move || {
                let now = Instant::now();
                if deadline > now {
                    std::thread::sleep(deadline - now);
                }
                waker.wake();  // 通知运行时重新 poll
            });
            Poll::Pending
        }
    }
}

// 用法
async fn main() {
    Delay::new(Duration::from_secs(1)).await;
    println!("Done");
}
```

### 3. Pin 与 Unpin

`Pin<P>` 阻止移动指针 `P` 背后的值。这很重要，因为异步状态机包含自引用指针（指向 future 所在同一结构体的引用）：

```rust
// 为何需要 Pin：async fn 编译为状态机结构体
// 该结构体在 await 点之间可能存在自引用

async fn example() {
    let data = vec![1, 2, 3];
    let ref_to_data = &data;              // 指向同一栈帧的引用
    some_async_op().await;                // 挂起点
    println!("{:?}", ref_to_data);       // 挂起后仍使用该引用
}
// 状态机同时存储 `data` 和 `ref_to_data`。
// 若结构体被移动，`ref_to_data` 将变成悬空引用。
// Pin<&mut State> 防止状态机被移动。

// Unpin：一个标记 trait，表示类型即使在 Pin 后也可以安全移动
// 大多数类型会自动实现 Unpin
// async/await 生成的 Future 不实现 Unpin

// 通过 Box 创建 Pin（堆分配 → 安全）
let boxed: Pin<Box<dyn Future<Output = ()>>> = Box::pin(my_future);

// 栈上固定（unsafe，使用 pin! 宏）
use std::pin::pin;
let fut = pin!(my_future);
fut.await;   // 或直接 poll
```

### 4. tokio 任务模型

```rust
use tokio::task;

// 生成一个任务（在运行时线程池上并发运行）
let handle = tokio::spawn(async {
    // ... 异步工作 ...
    42
});
let result = handle.await.unwrap();  // 等待完成

// spawn_blocking — 用于 CPU 密集或阻塞 I/O
let result = task::spawn_blocking(|| {
    // 在专用阻塞线程池上运行
    std::fs::read_to_string("big_file.txt")
}).await.unwrap();

// 让出给运行时（协作式多任务）
tokio::task::yield_now().await;

// LocalSet — 用于 !Send futures（单线程）
let local = task::LocalSet::new();
local.run_until(async {
    task::spawn_local(async { /* !Send future */ }).await.unwrap();
}).await;
```

### 5. tokio-console — 异步任务检查器

```toml
# Cargo.toml
[dependencies]
console-subscriber = "0.3"
tokio = { version = "1", features = ["full", "tracing"] }
```

```rust
// main.rs
fn main() {
    console_subscriber::init();  // 必须在 tokio 运行时之前调用
    tokio::runtime::Builder::new_multi_thread()
        .enable_all()
        .build()
        .unwrap()
        .block_on(async_main());
}
```

```bash
# 安装 tokio-console CLI
cargo install --locked tokio-console

# 启用 tracing 运行你的应用
RUSTFLAGS="--cfg tokio_unstable" cargo run

# 在另一个终端连接 tokio-console
tokio-console

# tokio-console 展示：
# - 运行中的任务，包括名称、poll 耗时、唤醒次数
# - 慢任务（高 poll 耗时 = 在异步中阻塞了！）
# - 长时间挂起的任务（卡住了？）
# - 资源竞争（mutex/semaphore 等待时间）
```

### 6. 异步中的阻塞——常见错误

```rust
// 错误：异步上下文中的阻塞调用会阻塞整个线程
async fn bad() {
    std::thread::sleep(Duration::from_secs(1));  // 阻塞运行时线程！
    std::fs::read_to_string("file.txt").unwrap(); // 阻塞 I/O 会阻塞运行时！
}

// 正确：使用异步等效操作
async fn good() {
    tokio::time::sleep(Duration::from_secs(1)).await;   // 异步 sleep
    tokio::fs::read_to_string("file.txt").await.unwrap(); // 异步 I/O
}

// 正确：必须阻塞时，使用 spawn_blocking
async fn with_blocking() {
    let content = tokio::task::spawn_blocking(|| {
        heavy_cpu_computation()   // 在阻塞线程池中运行
    }).await.unwrap();
}
```

### 7. select! 与 join! 的陷阱

```rust
use tokio::select;

// select! — 第一个分支完成时返回，取消其他分支
select! {
    result = fetch_a() => println!("A: {:?}", result),
    result = fetch_b() => println!("B: {:?}", result),
    // 陷阱：输掉的分支会被立即 DROP
    // 若 fetch_a 胜出，fetch_b 的 future 被 drop（其状态机被清理）
    // 这是正确且安全的——但可能出乎意料
}

// join! — 等待所有分支完成
let (a, b) = tokio::join!(fetch_a(), fetch_b());

// 有偏向的 select（始终优先检查第一个分支）
loop {
    select! {
        biased;                        // 禁用公平性，按顺序检查
        _ = shutdown_signal.recv() => break,
        msg = queue.recv() => process(msg),
    }
}

// 在循环中使用 select! 处理值（使用 fuse）
let mut fut = some_future().fuse();   // FusedFuture：完成后可安全再次 poll
loop {
    select! {
        val = &mut fut => { /* ... */ break; }
        _ = interval.tick() => { /* 周期性工作 */ }
    }
}
```

## 相关技能

- 使用 `skills/rust/rust-debugging` 调试异步 Rust 程序的 GDB/LLDB
- 使用 `skills/rust/rust-profiling` 结合异步调用栈使用 cargo-flamegraph
- 使用 `skills/low-level-programming/cpp-coroutines` 对比 C++20 协程
- 使用 `skills/low-level-programming/memory-model` 了解异步上下文中的内存顺序
