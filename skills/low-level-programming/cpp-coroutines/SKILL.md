---
name: cpp-coroutines
description: 用于理解协程机制和调试的 C++20 协程技能。适用场景：使用 co_await、co_yield、co_return、实现 promise_type、理解协程帧布局、在 GDB 中调试已挂起的协程，或使用 Compiler Explorer 检查帧分配情况。触发条件：查询 C++20 协程、co_await、co_yield、promise_type、coroutine_handle、协程挂起，或协程帧。
---

# C++20 协程（Coroutines）

## 目的

指导代理学习 C++20 协程机制：`co_await`、`co_yield`、`co_return`、实现必要的 `promise_type`、理解协程帧内存布局、在 GDB 中调试已挂起的协程，以及减少帧分配开销。

## 触发条件

- "co_await、co_yield 和 co_return 是如何工作的？"
- "如何为协程实现 promise_type？"
- "协程如何挂起和恢复？"
- "如何在 GDB 中调试已挂起的协程？"
- "协程帧占用多少内存？"
- "如何用 co_yield 编写生成器？"

## 工作流程

### 1. 三个协程关键字

```cpp
// co_return — 返回一个值并结束协程
co_return value;

// co_yield — 产生一个值，挂起，稍后恢复
co_yield value;

// co_await — 挂起，直到一个可等待对象完成
auto result = co_await some_awaitable;
```

如果一个函数包含这三个关键字中的任意一个，它就是协程。其返回类型必须是带有 `promise_type` 的协程类型。

### 2. 最简协程类型 — Task

```cpp
#include <coroutine>
#include <stdexcept>
#include <optional>

template <typename T>
struct Task {
    struct promise_type {
        std::optional<T> value;
        std::exception_ptr exception;

        Task get_return_object() {
            return Task{std::coroutine_handle<promise_type>::from_promise(*this)};
        }

        std::suspend_always initial_suspend() { return {}; }  // 延迟启动
        std::suspend_always final_suspend() noexcept { return {}; }

        void return_value(T v) { value = std::move(v); }

        void unhandled_exception() { exception = std::current_exception(); }
    };

    std::coroutine_handle<promise_type> handle;

    explicit Task(std::coroutine_handle<promise_type> h) : handle(h) {}

    Task(Task&&) = default;
    Task& operator=(Task&&) = default;

    ~Task() { if (handle) handle.destroy(); }

    T get() {
        handle.resume();                      // 恢复直到完成
        if (handle.promise().exception)
            std::rethrow_exception(handle.promise().exception);
        return std::move(*handle.promise().value);
    }
};

// 用法
Task<int> compute() {
    co_return 42;
}

int main() {
    auto task = compute();
    int result = task.get();   // 42
}
```

### 3. 使用 co_yield 的生成器

```cpp
template <typename T>
struct Generator {
    struct promise_type {
        T current_value;

        Generator get_return_object() {
            return Generator{std::coroutine_handle<promise_type>::from_promise(*this)};
        }

        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        void return_void() {}
        void unhandled_exception() { throw; }

        std::suspend_always yield_value(T value) {
            current_value = value;
            return {};                     // 产值后挂起
        }
    };

    std::coroutine_handle<promise_type> handle;

    explicit Generator(std::coroutine_handle<promise_type> h) : handle(h) {}
    ~Generator() { if (handle) handle.destroy(); }

    struct iterator {
        std::coroutine_handle<promise_type> handle;
        bool done;

        iterator& operator++() {
            handle.resume();
            done = handle.done();
            return *this;
        }
        T operator*() const { return handle.promise().current_value; }
        bool operator!=(std::default_sentinel_t) const { return !done; }
    };

    iterator begin() {
        handle.resume();                   // 推进到第一个 yield
        return {handle, handle.done()};
    }
    std::default_sentinel_t end() { return {}; }
};

// 用法
Generator<int> iota(int start, int end) {
    for (int i = start; i < end; ++i)
        co_yield i;
}

for (int x : iota(0, 5)) {
    std::cout << x << ' ';   // 0 1 2 3 4
}
```

### 4. 可等待对象（Awaitable）— 自定义 co_await 目标

```cpp
// 可等待对象需要三个方法：
// await_ready() — 返回 true 表示不挂起
// await_suspend(handle) — 挂起：存储 handle，安排恢复
// await_resume() — co_await 表达式的返回值

struct TimerAwaitable {
    int delay_ms;

    bool await_ready() const noexcept { return delay_ms <= 0; }

    void await_suspend(std::coroutine_handle<> h) {
        // 安排在延迟后调用 h.resume()
        std::thread([h, this]() {
            std::this_thread::sleep_for(std::chrono::milliseconds(delay_ms));
            h.resume();
        }).detach();
    }

    void await_resume() const noexcept {}  // 无返回值
};

// suspend_always 和 suspend_never 是内置的可等待对象
std::suspend_always{};   // 始终挂起
std::suspend_never{};    // 从不挂起（无操作）
```

### 5. 协程帧布局与内存

编译器分配一个协程帧（堆对象），其中包含：
- 跨越挂起点存活的局部变量
- promise 对象
- 当前挂起状态（从哪里恢复）
- 指向恢复/销毁函数的指针

```cpp
// 使用 Compiler Explorer（godbolt.org）检查帧大小
// 编译选项：g++ -std=c++20 -O2 -S
// 查找生成的汇编中的 operator new 调用大小
// 或：clang -std=c++20 -O2 -emit-llvm -S | grep "coro.size"

// 减小帧大小：
// 1. 不要让大对象在 co_await 期间存活
struct Bad {
    std::vector<char> large_buf;   // 整个 vector 都在帧中
    co_return large_buf.size();    // large_buf 跨越挂起点
};

// 2. 挂起前将数据移出
std::vector<char> buf = get_data();
size_t sz = buf.size();            // 只捕获需要的内容
buf.clear();                       // 挂起前释放
co_await next_event;
// sz 仍然有效；buf 已释放
```

### 6. 在 GDB 中调试已挂起的协程

```bash
# resume() 后协程以普通栈帧形式出现
# 要检查已挂起的协程：

(gdb) info locals
# 查找 coroutine_handle 变量

# 打印 promise 对象
(gdb) p *(promise_type*)(handle.__handle_)
# GDB 14+ 提供协程专用支持
(gdb) info coroutines        # GCC 协程支持（实验性）

# 逐步执行协程
(gdb) step     # 进入 co_await 实现
(gdb) finish   # 从协程帧函数返回
(gdb) next     # 跨越挂起点执行

# 查看所有线程（运行在线程池上的协程）
(gdb) info threads
(gdb) thread 2
(gdb) bt
```

### 7. 常见陷阱

| 问题 | 原因 | 修复方法 |
|------|------|----------|
| 在非协程中使用 `co_await` | 函数缺少协程返回类型 | 将返回类型改为协程类型 |
| `co_return` 后 handle 悬空 | 协程结束后仍使用 handle | 恢复前检查 `handle.done()` |
| 重复恢复 | 对已恢复的协程再次恢复 | 跟踪状态；仅在挂起时恢复 |
| 协程帧从不释放 | 忘记调用 `handle.destroy()` | 使用 RAII 包装器（Task, Generator） |
| 堆分配开销 | 每次协程调用都分配新帧 | 使用 `-O2` 启用 HALO（堆分配消除优化） |
| 递归 co_await 深度过大 | 深链导致栈溢出 | 使用 `std::coroutine_handle<>` 尾调用模式 |

## 相关技能

- 使用 `skills/compilers/cpp-templates` 了解其他 C++20 高级特性
- 使用 `skills/rust/rust-async-internals` 了解 Rust 等效的 Future/Poll 模型
- 使用 `skills/debuggers/gdb` 管理 GDB 会话
