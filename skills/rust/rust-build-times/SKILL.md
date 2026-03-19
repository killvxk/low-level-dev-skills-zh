---
name: rust-build-times
description: Rust 编译时间优化技能，用于减少缓慢的编译速度。适用场景：使用 cargo-timings 分析构建、为 Rust 配置 sccache、使用 Cranelift 后端、拆分工作空间以提升并行度、在 thin LTO 和 fat LTO 之间做选择，或在 Rust 中使用 mold 链接器。触发条件：查询 Rust 编译缓慢、cargo-timings、sccache Rust、cranelift 后端、Rust 工作空间拆分、LTO 权衡，或 mold 链接器与 Rust 的结合使用。
---

# Rust 编译时间优化

## 目的

引导 agent 诊断并改善 Rust 编译速度：使用 `cargo-timings` 进行构建分析、使用 sccache 缓存、使用 Cranelift 代码生成后端加速开发构建、拆分工作空间 crate、LTO 配置权衡，以及使用快速链接器（mold/lld）。

## 触发场景

- "我的 Rust 项目编译太慢了"
- "如何分析哪些 crate 编译慢？"
- "如何为 Rust 配置 sccache？"
- "Cranelift 后端是什么，有什么帮助？"
- "应该使用 thin LTO 还是 fat LTO？"
- "如何在 Rust 中使用 mold 链接器？"

## 工作流程

### 1. 使用 cargo-timings 诊断

```bash
# 构建时生成时序报告
cargo build --timings

# 打开 build/cargo-timings/cargo-timing.html
# 展示：crate 编译时间线、并行度、瓶颈

# 对 release 构建
cargo build --release --timings

# 时序报告中需关注的关键点：
# - 长串行链（无并行）
# - 单个 crate 耗时超过 10 秒（优化候选）
# - proc-macro crate 阻塞所有下游
```

```bash
# cargo-llvm-lines — 统计每个函数的 LLVM IR 行数（单态化）
cargo install cargo-llvm-lines
cargo llvm-lines --release | head -20
# 展示生成最多 LLVM IR 的函数（模板爆炸问题）
```

### 2. sccache — Rust 编译缓存

```bash
# 安装
cargo install sccache
# 或：brew install sccache

# 为 Rust 构建配置
export RUSTC_WRAPPER=sccache

# 添加到 .cargo/config.toml（项目级或全局）
# ~/.cargo/config.toml
[build]
rustc-wrapper = "sccache"

# 查看缓存统计
sccache --show-stats

# 使用 S3 后端（适合 CI 团队）
export SCCACHE_BUCKET=my-rust-cache
export SCCACHE_REGION=us-east-1
export AWS_ACCESS_KEY_ID=xxx
export AWS_SECRET_ACCESS_KEY=yyy
sccache --start-server

# GitHub Actions 配合 sccache
# - uses: mozilla-actions/sccache-action@v0.0.4
```

### 3. Cranelift 代码生成后端

Cranelift 是一个快速的代码生成后端（相对于 LLVM）——生成的代码执行较慢，但编译速度快得多。非常适合开发构建：

```bash
# 安装 nightly（Cranelift 目前需要 nightly）
rustup toolchain install nightly
rustup component add rustc-codegen-cranelift-preview --toolchain nightly

# 仅对开发构建使用 Cranelift
# .cargo/config.toml
[unstable]
codegen-backend = true

[profile.dev]
codegen-backend = "cranelift"
```

```bash
# 单次构建时使用
CARGO_PROFILE_DEV_CODEGEN_BACKEND=cranelift \
RUSTFLAGS="-Zunstable-options" \
cargo +nightly build
```

Cranelift 与 LLVM 的权衡：
- 开发构建：Cranelift 编译速度快 20–40%
- 运行性能：LLVM 编译的代码更快（Cranelift 跳过了许多优化）
- Release 构建：始终使用 LLVM

### 4. 拆分工作空间以提升并行度

单个大型 crate 是串行编译的。拆分成较小的 crate 可以让 Cargo 并行处理：

```toml
# 之前：一个巨大的 crate
[package]
name = "monolith"    # 所有内容在一个 crate 中 = 串行编译

# 之后：带并行 crate 的工作空间
[workspace]
members = [
    "core",          # 并行编译
    "networking",    # 不依赖 ui → 与 ui 并行
    "ui",            # 不依赖 networking → 并行
    "server",        # 依赖 core + networking
    "cli",           # 依赖 core + ui
]
```

```bash
# 可视化依赖图
cargo tree | head -30
cargo tree --graph | dot -Tsvg > deps.svg   # 可视化图形

# 检查并行编译的 crate 数量
cargo build -j$(nproc) --timings    # 最大化并行度
```

有效拆分工作空间的规则：
- 首先消除循环依赖
- 将 proc-macro 单独拆为一个 crate（它们会阻塞所有下游）
- 将频繁变更的代码隔离（减少失效传播）

### 5. LTO 配置

LTO（链接时优化）提升运行时性能，但会增加链接时间：

```toml
# Cargo.toml profile 配置
[profile.release]
lto = "thin"         # thin LTO：性能好，比 "fat" 快得多
codegen-units = 1    # 最佳优化所需（但禁用并行）

[profile.release-fast]
inherits = "release"
lto = "fat"          # 完全 LTO：最高性能，链接非常慢

[profile.dev]
lto = "off"          # 开发时永不使用 LTO（影响编译速度）
codegen-units = 16   # 开发时最大化并行代码生成
```

LTO 对比：

| 设置 | 链接时间 | 运行性能 | 适用场景 |
|------|---------|---------|---------|
| `lto = false` | 快 | 基准 | 开发构建 |
| `lto = "thin"` | 中等 | +5–15% | 大多数 release 构建 |
| `lto = "fat"` | 慢 | +15–30% | 最高性能 |
| `codegen-units = 1` | 最慢 | 最优 | 配合 LTO 用于 release |

### 6. 快速链接器

对于大型 Rust 项目，链接器往往是瓶颈：

```bash
# mold — 最快的通用链接器（Linux）
sudo apt-get install mold

# .cargo/config.toml
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=mold"]

# 或使用 cargo-zigbuild（以 zig cc 作为链接器）
cargo install cargo-zigbuild
cargo zigbuild --release

# lld — LLVM 的链接器（比 GNU ld 快，随处可用）
# .cargo/config.toml
[target.x86_64-unknown-linux-gnu]
rustflags = ["-C", "link-arg=-fuse-ld=lld"]

# macOS：zld 或默认 lld
[target.x86_64-apple-darwin]
rustflags = ["-C", "link-arg=-fuse-ld=/usr/local/bin/zld"]
```

链接器速度对比（大型项目，典型值）：
- GNU ld：基准
- lld：约快 2×
- mold：约快 5–10×
- gold：约快 1.5×

### 7. 其他快速优化

```bash
# 降低调试信息级别（更快但可调试性降低）
# Cargo.toml
[profile.dev]
debug = 1           # 0=关闭，1=行表，2=完整（默认）
# debug=1 可节省开发构建 20-40% 的时间

# 拆分调试信息（减少链接器输入）
[profile.dev]
split-debuginfo = "unpacked"   # macOS：等同于 gsplit-dwarf

# 禁用增量编译（有时对完整重建更快）
CARGO_INCREMENTAL=0 cargo build

# 减少 proc-macro 编译时间（锁定重型 proc-macro 依赖版本）
# 重型 proc-macro：serde、tokio、axum — 保持版本稳定
```

## 相关技能

- 使用 `skills/rust/cargo-workflows` 了解 Cargo 工作空间和 profile 配置
- 使用 `skills/build-systems/build-acceleration` 了解 C/C++ 的等效构建加速
- 使用 `skills/debuggers/dwarf-debug-format` 了解调试信息大小与 split-dwarf 的权衡
- 使用 `skills/binaries/linkers-lto` 了解 LTO 内部机制
