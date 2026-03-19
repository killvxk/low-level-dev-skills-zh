---
name: rust-debugging
description: Rust 系统编程调试技能。适用场景：使用 GDB 或 LLDB 调试 Rust 二进制文件、启用 Rust 美化打印、解读 panic 和回溯、使用 tokio-console 调试 async/await、单步执行 no_std 代码，或高效使用 dbg! 和 tracing 宏。触发条件：查询 rust-gdb、rust-lldb、RUST_BACKTRACE、Rust panic、调试异步 Rust、tokio-console 或美化打印。
---

# Rust 调试

## 目的

引导 agent 调试 Rust 程序：带 Rust 美化打印（pretty-printers）的 GDB/LLDB、回溯配置、panic 分类、使用 tokio-console 调试异步，以及 `#[no_std]` 调试策略。

## 触发场景

- "如何使用 GDB/LLDB 调试 Rust 二进制文件？"
- "如何从 Rust panic 获取完整回溯？"
- "如何调试异步 Rust / Tokio？"
- "GDB 中的 Rust 美化打印不起作用"
- "如何在生产环境调试 Rust panic？"
- "如何使用 dbg! 和 tracing？"

## 工作流程

### 1. 为调试构建

```bash
# 调试构建（默认）——完整调试信息，无优化
cargo build

# 带调试信息的 release 构建（用于分析真实工作负载）
cargo build --release --profile release-with-debug
# 或在 Cargo.toml 中配置：
# [profile.release-with-debug]
# inherits = "release"
# debug = true

# 直接运行
cargo run
cargo run -- arg1 arg2
```

### 2. 带 Rust 美化打印的 GDB

```bash
# 使用 rust-gdb 包装器（自动设置美化打印）
rust-gdb target/debug/myapp

# 或在 ~/.gdbinit 中手动设置：
# python
# import subprocess, sys
# ...
```

Rust 的常用 GDB 会话：
```gdb
# 基本操作
(gdb) break main
(gdb) run arg1 arg2
(gdb) next           # 单步跳过
(gdb) step           # 单步进入
(gdb) continue

# Rust 感知的检查
(gdb) print my_string     # 通过美化打印显示 String 内容
(gdb) print my_vec        # 显示 Vec 元素
(gdb) print my_option     # 显示 Some(value) 或 None
(gdb) info locals

# 在 panic 处断点
(gdb) break rust_panic
(gdb) break core::panicking::panic

# 回溯
(gdb) bt              # 简短回溯
(gdb) bt full         # 包含局部变量的完整回溯
```

### 3. 带 Rust 美化打印的 LLDB

```bash
# 使用 rust-lldb 包装器
rust-lldb target/debug/myapp

# 手动设置
lldb target/debug/myapp
(lldb) command script import /path/to/rust/lib/rustlib/etc/lldb_lookup.py
(lldb) command source /path/to/rust/lib/rustlib/etc/lldb_commands
```

常用 LLDB 会话：
```lldb
(lldb) b main::main
(lldb) r arg1 arg2
(lldb) n              # 单步跳过
(lldb) s              # 单步进入
(lldb) c              # 继续
(lldb) frame variable # 显示局部变量
(lldb) p my_string    # 使用美化打印输出变量
(lldb) bt             # 回溯
(lldb) bt all         # 所有线程
```

### 4. 回溯配置

```bash
# 简短回溯（panic 时的默认值）
RUST_BACKTRACE=1 ./myapp

# 包含所有帧的完整回溯
RUST_BACKTRACE=full ./myapp

# 带符号（需要调试构建或独立调试信息）
RUST_BACKTRACE=full ./target/debug/myapp

# 以编程方式捕获回溯
use std::backtrace::Backtrace;
let bt = Backtrace::capture();
eprintln!("{bt}");
```

对于 release 二进制文件，将调试符号保存在独立文件中：
```bash
# 构建带调试信息的 release
cargo build --release
objcopy --only-keep-debug target/release/myapp target/release/myapp.debug
strip --strip-debug target/release/myapp
objcopy --add-gnu-debuglink=target/release/myapp.debug target/release/myapp
```

### 5. Panic 分类

```rust
// 设置自定义 panic 钩子用于结构化日志记录
use std::panic;

panic::set_hook(Box::new(|info| {
    let backtrace = std::backtrace::Backtrace::force_capture();
    eprintln!("PANIC: {info}");
    eprintln!("{backtrace}");
    // 写入文件、发送到 Sentry 等
}));
```

常见 panic 模式：
| Panic 信息 | 可能原因 |
|-----------|---------|
| `index out of bounds: the len is N but the index is M` | 数组/Vec 越界访问 |
| `called Option::unwrap() on a None value` | 对 None 使用 unwrap |
| `called Result::unwrap() on an Err value` | 对错误使用 unwrap |
| `attempt to subtract with overflow` | 整数下溢（调试构建） |
| `assertion failed` | `assert!` 或 `assert_eq!` 失败 |
| `stack overflow` | 无限递归 |

在 release 中使用 `panic = "abort"` 以获取崩溃转储而非展开。

### 6. dbg! 宏

```rust
// dbg! 打印文件、行号、值，并返回该值
let result = dbg!(some_computation(x));
// 输出：[src/main.rs:15] some_computation(x) = 42

// 链式输出多个值
let (a, b) = dbg!((compute_a(), compute_b()));

// 在迭代器链中检查
let sum: i32 = (0..10)
    .filter(|x| dbg!(x % 2 == 0))
    .map(|x| dbg!(x * x))
    .sum();
```

### 7. 使用 tracing 进行结构化日志记录

```toml
[dependencies]
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
```

```rust
use tracing::{debug, error, info, instrument, warn};

#[instrument]  // 自动追踪函数进入/退出及参数
fn process(id: u64, data: &str) -> Result<(), Error> {
    debug!("Processing item");
    info!(item_id = id, "Started processing");

    if data.is_empty() {
        warn!(item_id = id, "Empty data");
        return Err(Error::EmptyData);
    }

    error!(item_id = id, err = ?some_result, "Failed");
    Ok(())
}

// 在 main 中初始化
tracing_subscriber::fmt()
    .with_env_filter("myapp=debug,warn")
    .init();
```

```bash
# 运行时控制日志级别
RUST_LOG=debug ./myapp
RUST_LOG=myapp::module=trace,warn ./myapp
```

### 8. 使用 tokio-console 调试异步

```toml
[dependencies]
console-subscriber = "0.3"
tokio = { version = "1", features = ["full", "tracing"] }
```

```rust
// 在 main 中
console_subscriber::init();
```

```bash
# 安装并运行 tokio-console
cargo install tokio-console
tokio-console  # 连接到端口 6669 上运行的 Rust 进程
```

tokio-console 展示：任务状态、waker 活动、阻塞任务、poll 耗时。

GDB/LLDB 命令参考和美化打印设置，见 [references/rust-gdb-pretty-printers.md](references/rust-gdb-pretty-printers.md)。

## 相关技能

- 使用 `skills/rust/rustc-basics` 了解调试信息标志和构建配置
- 使用 `skills/debuggers/gdb` 了解 GDB 基础知识
- 使用 `skills/debuggers/lldb` 了解 LLDB 基础知识
- 使用 `skills/rust/rust-sanitizers-miri` 了解内存安全和未定义行为
