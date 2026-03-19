---
name: rustc-basics
description: Rust 编译器技能，用于系统编程。适用场景：选择 RUSTFLAGS、配置 Cargo 构建配置文件（profile）、调优发布版本、读取汇编或 MIR 输出、理解单态化（monomorphization），或诊断编译错误。触发条件：查询 rustc 标志、Cargo.toml profiles、opt-level、LTO、codegen-units、target-cpu、emit asm、MIR 或 Rust 构建性能。
---

# rustc 基础

## 目的

指导代理使用 Rust 编译器：RUSTFLAGS、Cargo profile 配置、构建模式、MIR 和汇编检查、单态化（monomorphization）以及常见编译错误模式。

## 触发场景

- "如何为 Rust 配置追求最高性能的发布版本？"
- "如何查看 Rust 函数的汇编输出？"
- "什么是单态化，为什么它让我的编译变慢？"
- "如何在 Rust 中启用 LTO？"
- "我的 Rust 二进制文件太大——如何缩减？"
- "如何读取 Rust 的 MIR 输出？"

## 工作流程

### 1. 选择构建模式

```bash
# Debug（默认）——编译快、无优化、带调试信息
cargo build

# Release——已优化，默认无调试信息
cargo build --release

# 仅检查（最快，不生成代码）
cargo check

# 为特定目标构建
cargo build --release --target aarch64-unknown-linux-gnu
```

### 2. Cargo.toml profile 配置

```toml
[profile.release]
opt-level = 3          # 0-3，"s"（大小），"z"（激进大小压缩）
debug = false          # true = 完整，1 = 仅行表，0 = 无
lto = "thin"           # false | "thin" | true（胖 LTO）
codegen-units = 1      # 1 = 最大优化，越大编译越快
panic = "abort"        # "unwind"（默认）| "abort"（更小的二进制）
strip = "symbols"      # "none" | "debuginfo" | "symbols"
overflow-checks = false # debug 默认为 true，release 默认为 false

[profile.release-with-debug]
inherits = "release"
debug = true           # 带调试符号的发布版本
strip = "none"

[profile.dev]
opt-level = 1          # 稍微加速 debug 构建
```

| 设置 | 影响 |
|------|------|
| `lto = true`（胖）| 最佳优化，链接最慢 |
| `lto = "thin"` | 良好优化，并行链接 |
| `codegen-units = 1` | 最佳内联，编译更慢 |
| `panic = "abort"` | 移除展开表，二进制更小 |
| `opt-level = "z"` | 激进的大小压缩 |

### 3. RUSTFLAGS

```bash
# 为单次构建设置
RUSTFLAGS="-C target-cpu=native" cargo build --release

# 启用所有目标 CPU 特性
RUSTFLAGS="-C target-cpu=native -C target-feature=+avx2,+bmi2" cargo build --release

# 在调用级别控制代码生成
RUSTFLAGS="-C opt-level=3 -C codegen-units=1 -C lto=on" cargo build --release
```

在 `.cargo/config.toml` 中持久化：
```toml
[build]
rustflags = ["-C", "target-cpu=native"]

[target.x86_64-unknown-linux-gnu]
rustflags = ["-C", "target-cpu=native", "-C", "link-arg=-fuse-ld=lld"]
```

### 4. 检查汇编输出

```bash
# 使用 cargo-show-asm（推荐）
cargo install cargo-show-asm
cargo asm --release 'myapp::module::function_name'

# 直接使用 rustc
rustc --emit=asm -C opt-level=3 -C target-cpu=native src/lib.rs
cat lib.s

# 查看 MIR（中级 IR，代码生成前）
rustc --emit=mir -C opt-level=3 src/lib.rs
cat lib.mir

# 查看 LLVM IR
rustc --emit=llvm-ir -C opt-level=3 src/lib.rs
cat lib.ll

# 在本地使用 Compiler Explorer（Godbolt）的方式
RUSTFLAGS="--emit=asm" cargo build --release
find target/ -name "*.s"
```

### 5. 理解单态化

Rust 泛型是单态化的——每种具体类型实例化都会产生独立代码。这导致：
- 二进制体积膨胀
- 编译时间变长
- 潜在的指令缓存压力

```bash
# 测量单态化膨胀
cargo install cargo-llvm-lines
cargo llvm-lines --release | head -30

# 显示：每个函数的 LLVM IR 行数（可看到单态化副本）
```

缓解策略：
```rust
// 1. 用 dyn Trait 做类型擦除（用分发代替单态化）
fn process(iter: &mut dyn Iterator<Item = i32>) { ... }

// 2. 非泛型内部函数模式
fn my_generic<T: AsRef<str>>(s: T) {
    fn inner(s: &str) { /* 实际工作 */ }
    inner(s.as_ref())  // 单态化只发生在薄包装层
}
```

### 6. 二进制大小压缩

```toml
[profile.release]
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
strip = "symbols"
```

```bash
# 检查二进制大小分布
cargo install cargo-bloat
cargo bloat --release --crates      # 按 crate 统计大小
cargo bloat --release -n 20         # 最大的 20 个函数

# 压缩可执行文件（以启动时间为代价）
upx --best --lzma target/release/myapp
```

### 7. 常见错误排查

| 错误 | 原因 | 修复方法 |
|------|------|----------|
| `cannot find function in this scope` | 缺少 `use` 或模块路径错误 | 添加 `use crate::module::fn_name` |
| `the trait X is not implemented for Y` | 缺少 impl 或泛型约束错误 | 实现 trait 或调整约束 |
| `lifetime may not live long enough` | 借用检查器生命周期问题 | 添加显式生命周期标注 |
| `cannot borrow as mutable because also borrowed as immutable` | 别名违规 | 重构借用，使其不重叠 |
| `use of moved value` | 值在移入闭包或函数后被使用 | 使用 `.clone()` 或借用 |
| `mismatched types: expected &str found String` | String 与 &str 混淆 | 使用 `.as_str()` 或 `&my_string` |

### 8. 常用 rustc 标志

```bash
# 显示给定优化级别下所有已启用的特性
rustc -C opt-level=3 --print cfg

# 列出所有可用目标
rustc --print target-list

# 显示目标特定的特性
rustc --print target-features --target x86_64-unknown-linux-gnu

# 解释错误代码
rustc --explain E0382
```

关于 RUSTFLAGS 参考和 Cargo profile 模式，请参见 [references/rustflags-profiles.md](references/rustflags-profiles.md)。

## 相关技能

- 使用 `skills/rust/cargo-workflows`——用于工作区管理和 Cargo 工具
- 使用 `skills/rust/rust-debugging`——用于通过 GDB/LLDB 调试 Rust 二进制文件
- 使用 `skills/rust/rust-profiling`——用于性能分析和火焰图
- 使用 `skills/rust/rust-sanitizers-miri`——用于内存安全验证
