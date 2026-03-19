---
name: rust-sanitizers-miri
description: Rust 检查器与 Miri 内存安全验证技能。适用场景：在 Rust 代码上运行 AddressSanitizer 或 ThreadSanitizer、解读检查器报告、使用 Miri 检测 unsafe Rust 中的未定义行为，或验证 unsafe 代码的正确性。触发条件：查询 Rust ASan、Rust TSan、Miri、RUSTFLAGS sanitize、cargo miri、unsafe Rust UB，或解读 Rust 检查器输出。
---

# Rust 检查器与 Miri

## 目的

引导 agent 进行 Rust 运行时安全验证：通过 RUSTFLAGS 使用 ASan/TSan/MSan/UBSan、用 Miri 检测 unsafe 代码中的 UB（未定义行为），以及解读检查器报告。

## 触发场景

- "如何在 Rust 代码上运行 AddressSanitizer？"
- "如何使用 Miri 检查我的 unsafe Rust？"
- "如何在 Rust 程序上运行 ThreadSanitizer？"
- "我的 unsafe Rust 可能有 UB——如何检测？"
- "如何解读 Rust ASan 报告？"
- "能在 stable 上运行 Rust 检查器吗？"

## 工作流程

### 1. Rust 中的检查器（需要 nightly）

Rust 检查器需要 nightly 和兼容的平台：

```bash
# 安装 nightly
rustup toolchain install nightly
rustup component add rust-src --toolchain nightly

# AddressSanitizer（Linux、macOS）
RUSTFLAGS="-Z sanitizer=address" \
    cargo +nightly test -Zbuild-std \
    --target x86_64-unknown-linux-gnu

# ThreadSanitizer（Linux）
RUSTFLAGS="-Z sanitizer=thread" \
    cargo +nightly test -Zbuild-std \
    --target x86_64-unknown-linux-gnu

# MemorySanitizer（Linux，需要全量插桩构建）
RUSTFLAGS="-Z sanitizer=memory -Zsanitizer-memory-track-origins" \
    cargo +nightly test -Zbuild-std \
    --target x86_64-unknown-linux-gnu

# UndefinedBehaviorSanitizer
RUSTFLAGS="-Z sanitizer=undefined" \
    cargo +nightly test -Zbuild-std \
    --target x86_64-unknown-linux-gnu
```

`-Zbuild-std` 使用检查器重新构建标准库，这对于获得准确结果是必要的。

### 2. stable 的检查器变通方案

对于 stable Rust，可使用带预配置检查器的 Docker 镜像配合 `cross` 工具，或在含 nightly 镜像的 Docker 容器中运行 `cargo test`。

另外，对于无需 nightly 的简单 UB 检查：
```bash
# cargo-sanitize（包装器）
cargo install cargo-sanitize
cargo sanitize address
```

### 3. 解读 Rust 中的 ASan 输出

```
==12345==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000050
READ of size 4 at 0x602000000050 thread T0
    #0 0x401234 in myapp::module::function /src/main.rs:15
    #1 0x401567 in myapp::main /src/main.rs:42

0x602000000050 is located 0 bytes after a 40-byte region allocated at:
    #0 0x... in alloc::alloc::alloc ...
    #1 0x... in myapp::create_buffer /src/main.rs:10
```

Rust 特定模式：
| ASan 错误 | 可能的 Rust 原因 |
|-----------|----------------|
| `heap-buffer-overflow` | `unsafe` 切片越界访问 |
| `use-after-free` | Vec 重新分配后使用 `unsafe` 指针 |
| `stack-use-after-return` | 返回局部变量的引用 |
| `heap-use-after-free` | `drop()` 或 `Box::from_raw` 后继续使用 |

### 4. Miri — 未定义行为解释器

Miri 解释 Rust MIR 并检测检查器可能遗漏的 UB：

```bash
# 安装 Miri（需要 nightly）
rustup +nightly component add miri

# 在 Miri 下运行测试
cargo +nightly miri test

# 运行特定测试
cargo +nightly miri test test_name

# 在 Miri 下运行二进制文件
cargo +nightly miri run

# 使用 Stacked Borrows 模型（严格别名规则）
MIRIFLAGS="-Zmiri-strict-provenance" cargo +nightly miri test

# 禁用隔离（允许文件 I/O、随机性）
MIRIFLAGS="-Zmiri-disable-isolation" cargo +nightly miri test
```

### 5. Miri 能检测到什么

```rust
// 1. 悬空指针使用
unsafe {
    let x = Box::new(42);
    let ptr = Box::into_raw(x);
    let _ = Box::from_raw(ptr);  // drop
    let _val = *ptr;  // Miri：使用悬空指针
}

// 2. 无效枚举判别值
let x: u8 = 3;
let e = unsafe { std::mem::transmute::<u8, MyEnum>(x) };
// Miri：枚举值的 tag 无效

// 3. 读取未初始化内存
let uninit: MaybeUninit<u32> = MaybeUninit::uninit();
let val = unsafe { uninit.assume_init() };  // Miri：读取未初始化字节

// 4. Stacked Borrows 违规
let mut x = 5u32;
let ptr = &mut x as *mut u32;
let _ref = &x;  // 共享引用
unsafe { *ptr = 10; }  // Miri：共享借用存在时的可变访问

// 5. 数据竞争（多线程时）
// Miri 模拟顺序执行并通过 Stacked Borrows 检测竞争
```

### 6. Rust 的 ThreadSanitizer

```bash
RUSTFLAGS="-Z sanitizer=thread" \
    RUST_TEST_THREADS=8 \
    cargo +nightly test -Zbuild-std \
    --target x86_64-unknown-linux-gnu 2>&1 | head -50
```

TSan 输出：
```
WARNING: ThreadSanitizer: data race (pid=12345)
  Write of size 4 at 0x7f... by thread T2 (mutexes: write M1):
    #0 myapp::counter::increment src/counter.rs:10
  Previous read of size 4 at 0x7f... by thread T1:
    #0 myapp::counter::get src/counter.rs:5
```

### 7. 通过 MIRIFLAGS 配置 Miri

| 标志 | 效果 |
|------|------|
| `-Zmiri-disable-isolation` | 允许 I/O、时钟、随机性 |
| `-Zmiri-strict-provenance` | 严格指针溯源（比 LLVM 更严格） |
| `-Zmiri-symbolic-alignment-check` | 更严格的对齐检查 |
| `-Zmiri-check-number-validity` | 检查浮点数/整数有效性 |
| `-Zmiri-num-cpus=N` | 模拟 N 个 CPU（用于并发） |
| `-Zmiri-seed=N` | 随机调度的种子 |
| `-Zmiri-ignore-leaks` | 抑制内存泄漏错误 |
| `-Zmiri-tag-raw-pointers` | 追踪原始指针溯源 |

### 8. CI 集成

```yaml
# GitHub Actions
- name: Miri
  run: |
    rustup toolchain install nightly
    rustup +nightly component add miri
    cargo +nightly miri test
  env:
    MIRIFLAGS: "-Zmiri-disable-isolation"

- name: ASan (nightly)
  run: |
    rustup component add rust-src --toolchain nightly
    RUSTFLAGS="-Z sanitizer=address" \
    cargo +nightly test -Zbuild-std \
    --target x86_64-unknown-linux-gnu
```

## 相关技能

- 使用 `skills/rust/rust-debugging` 调试 Rust panic 的 GDB/LLDB
- 使用 `skills/runtimes/sanitizers` 了解 C/C++ 检查器用法和对比
- 使用 `skills/rust/rust-unsafe` 了解 unsafe Rust 模式和审查清单
- 使用 `skills/runtimes/fuzzing` 生成触发检查器错误的输入
