---
name: rust-cross
description: Rust 交叉编译技能。适用场景：为不同目标架构或操作系统构建 Rust 二进制文件、使用 cross 或 cargo-zigbuild 进行封闭式交叉编译、配置 .cargo/config.toml 的交叉目标，或针对嵌入式和裸机系统。触发条件：查询 Rust 交叉编译、rustup targets、cross 工具、cargo-zigbuild、aarch64-unknown-linux-gnu、thumbv7m-none-eabi，或为嵌入式构建。
---

# Rust 交叉编译

## 目的

引导 agent 进行 Rust 交叉编译：添加 rustup 目标、使用 `cross` 进行基于 Docker 的封闭式交叉构建、使用 `cargo-zigbuild` 实现零配置交叉编译、配置 `.cargo/config.toml`，以及嵌入式裸机目标。

## 触发场景

- "如何为 ARM/aarch64 交叉编译 Rust？"
- "如何为不同操作系统构建 Rust 二进制文件？"
- "如何使用 cross 工具进行 Rust 交叉编译？"
- "如何为嵌入式（no_std）目标构建 Rust？"
- "如何使用 cargo-zigbuild？"
- "我的交叉编译 Rust 二进制文件无法在目标上运行"

## 工作流程

### 1. 添加 rustup 目标

```bash
# 列出已安装的目标
rustup target list --installed

# 列出所有可用目标
rustup target list

# 添加目标
rustup target add aarch64-unknown-linux-gnu
rustup target add x86_64-unknown-linux-musl   # 静态 Linux
rustup target add wasm32-unknown-unknown       # WASM
rustup target add thumbv7m-none-eabi          # Cortex-M

# 为目标构建
cargo build --target aarch64-unknown-linux-gnu --release
```

### 2. 常用目标三元组

| 目标 | 使用场景 |
|------|---------|
| `x86_64-unknown-linux-gnu` | Linux x86-64（glibc） |
| `x86_64-unknown-linux-musl` | Linux x86-64（musl，静态） |
| `aarch64-unknown-linux-gnu` | ARM64 Linux（树莓派 4、AWS Graviton） |
| `aarch64-unknown-linux-musl` | ARM64 Linux 静态 |
| `x86_64-pc-windows-gnu` | Windows x86-64（MinGW） |
| `x86_64-pc-windows-msvc` | Windows x86-64（MSVC） |
| `x86_64-apple-darwin` | macOS x86-64 |
| `aarch64-apple-darwin` | macOS Apple Silicon |
| `wasm32-unknown-unknown` | WASM（浏览器） |
| `wasm32-wasi` | WASM with WASI |
| `thumbv7m-none-eabi` | Cortex-M3 裸机 |
| `thumbv7em-none-eabihf` | 带 FPU 的 Cortex-M4/M7 |
| `riscv32imac-unknown-none-elf` | RISC-V 32 位裸机 |

### 3. cross 工具（基于 Docker，最简便）

`cross` 使用预构建的 Docker 镜像，其中包含正确的交叉工具链：

```bash
# 安装
cargo install cross

# 构建（cargo 的直接替代）
cross build --target aarch64-unknown-linux-gnu --release
cross test --target aarch64-unknown-linux-gnu

# Cross.toml — 项目配置
```

```toml
# Cross.toml
[target.aarch64-unknown-linux-gnu]
image = "ghcr.io/cross-rs/aarch64-unknown-linux-gnu:main"
pre-build = [
    "apt-get update && apt-get install -y libssl-dev:arm64"
]

[build.env]
passthrough = ["PKG_CONFIG_PATH", "OPENSSL_DIR"]
```

### 4. cargo-zigbuild（零配置，使用 zig cc）

`zig cc` 自带完整的 C 交叉工具链——无需系统交叉编译器：

```bash
# 安装
cargo install cargo-zigbuild
# 还需要安装 zig：https://ziglang.org/download/

# 构建（无 Docker，无系统交叉编译器）
cargo zigbuild --target aarch64-unknown-linux-gnu --release
cargo zigbuild --target x86_64-unknown-linux-musl --release

# 指定 glibc 版本（对兼容性很重要）
cargo zigbuild --target aarch64-unknown-linux-gnu.2.17 --release
# 针对 glibc 2.17 构建（兼容性极好）

# 在 Linux/macOS 上交叉编译到 Windows
cargo zigbuild --target x86_64-pc-windows-gnu --release
```

`cargo-zigbuild` 相比 `cross` 的优势：

- 不需要 Docker
- 更快（无容器启动开销）
- 开箱即用支持大多数目标
- 支持精确的 glibc 版本定向

### 5. 针对交叉目标配置 .cargo/config.toml

```toml
# .cargo/config.toml

[target.aarch64-unknown-linux-gnu]
linker = "aarch64-linux-gnu-gcc"    # 系统交叉链接器
# 或使用 zig：
# linker = "zig"
# rustflags = ["-C", "link-arg=cc", "-C", "link-arg=-target", "-C", "link-arg=aarch64-linux-gnu"]

[target.x86_64-unknown-linux-musl]
linker = "x86_64-linux-musl-gcc"
rustflags = ["-C", "target-feature=+crt-static"]

[target.wasm32-unknown-unknown]
runner = "wasmtime"    # 使用 wasmtime 运行 WASM 测试

[target.thumbv7m-none-eabi]
runner = "qemu-arm -cpu cortex-m3"
```

### 6. 使用 musl 构建静态二进制文件

```bash
# 添加 musl 目标
rustup target add x86_64-unknown-linux-musl

# 构建静态链接二进制文件
cargo build --target x86_64-unknown-linux-musl --release

# 验证是静态链接
file target/x86_64-unknown-linux-musl/release/myapp
# → ELF 64-bit, statically linked, not stripped

# 或使用 cargo-zigbuild（musl 更简便）
cargo zigbuild --target x86_64-unknown-linux-musl --release
```

### 7. 嵌入式裸机（#[no_std]）

```toml
# .cargo/config.toml
[build]
target = "thumbv7em-none-eabihf"   # 设置默认目标

[target.'cfg(target_arch = "arm")']
runner = "probe-run --chip STM32F411CE"
```

```rust
// src/main.rs
#![no_std]
#![no_main]

use core::panic::PanicInfo;

#[cortex_m_rt::entry]
fn main() -> ! {
    loop {}
}

#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    loop {}
}
```

```toml
# Cargo.toml
[dependencies]
cortex-m = "0.7"
cortex-m-rt = "0.7"

[profile.release]
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
```

```bash
cargo build --release  # 使用 .cargo/config.toml 中的默认目标
```

目标三元组参考和嵌入式设置详情，见 [references/](references/)。

## 相关技能

- 使用 `skills/rust/rustc-basics` 了解编译器和 profile 配置
- 使用 `skills/compilers/cross-gcc` 了解底层交叉编译器设置
- 使用 `skills/zig/zig-cross` 了解 Zig 的原生交叉编译方式
- 使用 `skills/build-systems/cmake` 当 Rust 是 CMake 交叉构建的一部分时
