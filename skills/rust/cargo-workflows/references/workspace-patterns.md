# Cargo 工作区模式参考

## 工作区依赖管理

### 集中版本管理

```toml
# 根 Cargo.toml
[workspace.dependencies]
# 将所有工作区成员固定到相同版本
tokio = { version = "1.35", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
tracing = "0.1"
anyhow = "1.0"
thiserror = "1.0"

[workspace.package]
version = "0.1.0"
edition = "2021"
authors = ["team@example.com"]
license = "MIT OR Apache-2.0"
repository = "https://github.com/org/repo"
```

```toml
# 成员 Cargo.toml
[package]
name = "myapp-core"
version.workspace = true
edition.workspace = true
authors.workspace = true
license.workspace = true

[dependencies]
tokio.workspace = true         # 继承，包括特性
serde = { workspace = true, features = ["derive"] }  # 可以添加特性
```

## 特性解析（resolver = "2"）

在 edition 2021 工作区中使用 `resolver = "2"`（必须）：

```toml
[workspace]
resolver = "2"
```

- 构建依赖、dev-dependencies 和常规依赖各自独立解析特性
- 防止仅用于开发的依赖在生产构建中启用特性
- `target.cfg()` 条件特性被独立尊重

## 虚拟清单模式

没有自己 `[package]` 的工作区——仅用于协调成员：

```toml
# 根 Cargo.toml（虚拟清单）
[workspace]
members = ["crates/*", "tools/*"]
resolver = "2"

[workspace.package]
version = "0.1.0"
edition = "2021"

[profile.release]
lto = "thin"
```

适用于根目录不是已发布 crate 的 monorepo。

## 路径依赖 vs 注册表依赖

```toml
[dependencies]
# 路径（本地开发）
mylib = { path = "../mylib" }

# 注册表（已发布）
mylib = { version = "1.0" }

# Git（未发布 / 分叉）
mylib = { git = "https://github.com/user/mylib", branch = "main" }
mylib = { git = "https://github.com/user/mylib", rev = "abc1234" }

# 用本地路径覆盖注册表依赖（开发时使用）
# 在根 Cargo.toml 中：
[patch.crates-io]
serde = { path = "../my-serde-fork" }
```

## 选择性构建命令

```bash
# 仅构建指定工作区成员
cargo build -p myapp-core
cargo build -p myapp-cli --release

# 测试指定成员
cargo test -p myapp-core

# 测试所有成员
cargo test --workspace

# 构建所有成员
cargo build --workspace

# 排除成员
cargo build --workspace --exclude myapp-codegen
```

## Cargo.lock 管理

```bash
# 库：Cargo.lock 加入 .gitignore（让用户选择版本）
# 应用：Cargo.lock 纳入版本控制（可重现构建）

# 生成确定性锁文件
cargo generate-lockfile

# 更新单个依赖
cargo update -p tokio --precise 1.35.1

# 显示将要变更的内容
cargo update --dry-run
```

## CI 配置模式

### GitHub Actions 矩阵

```yaml
strategy:
  matrix:
    rust: [stable, beta, nightly]
    os: [ubuntu-latest, macos-latest, windows-latest]

steps:
  - uses: dtolnay/rust-toolchain@master
    with:
      toolchain: ${{ matrix.rust }}
      components: rustfmt, clippy

  - uses: Swatinem/rust-cache@v2

  - run: cargo check --workspace --all-features
  - run: cargo test --workspace
  - run: cargo clippy --workspace -- -D warnings
  - run: cargo fmt --check
```

### MSRV（最低支持 Rust 版本）

```toml
[package]
rust-version = "1.70"   # MSRV 声明

[workspace.package]
rust-version = "1.70"
```

```bash
# 针对 MSRV 测试
rustup install 1.70
cargo +1.70 check --workspace
```

## 已发布 crate 检查清单

```toml
[package]
name = "mycrate"
version = "1.0.0"
edition = "2021"
description = "简短描述"
license = "MIT OR Apache-2.0"
repository = "https://github.com/..."
documentation = "https://docs.rs/mycrate"
readme = "README.md"
keywords = ["systems", "async"]
categories = ["network-programming"]
exclude = ["tests/fixtures/**", ".github/**"]
```

```bash
# 验证将要发布的内容
cargo package --list

# 演习发布
cargo publish --dry-run

# 发布到 crates.io
cargo publish
```
