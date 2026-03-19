# Rust 交叉编译目标参考

## 完整目标三元组格式

```text
<cpu_arch>-<vendor>-<os>-<abi>
```

- `cpu_arch`：x86_64、aarch64、armv7、thumbv7m、riscv32imac、wasm32，……
- `vendor`：unknown、pc、apple，（裸机时省略）
- `os`：linux、windows、macos、none（裸机）、wasi
- `abi`：gnu、musl、msvc、eabi、eabihf，（部分情况省略）

## 第一级目标（保证可用）

| 目标 | 平台 |
|------|------|
| `x86_64-unknown-linux-gnu` | Linux 64 位（glibc） |
| `x86_64-pc-windows-gnu` | Windows 64 位（MinGW） |
| `x86_64-pc-windows-msvc` | Windows 64 位（MSVC） |
| `x86_64-apple-darwin` | macOS 64 位 |
| `aarch64-unknown-linux-gnu` | ARM64 Linux |
| `aarch64-apple-darwin` | macOS Apple Silicon |
| `i686-unknown-linux-gnu` | Linux 32 位 |

## 常用第二级目标

| 目标 | 平台 | 备注 |
|------|------|------|
| `x86_64-unknown-linux-musl` | Linux 静态 | 无 glibc 依赖 |
| `aarch64-unknown-linux-musl` | ARM64 Linux 静态 | |
| `armv7-unknown-linux-gnueabihf` | ARM 32 位 Linux | 树莓派 2/3（32 位） |
| `wasm32-unknown-unknown` | WASM 浏览器 | 无 std |
| `wasm32-wasi` | WASM WASI | 部分 std |
| `x86_64-unknown-freebsd` | FreeBSD | |
| `aarch64-linux-android` | Android ARM64 | |
| `x86_64-linux-android` | Android x86-64 | |

## 裸机（嵌入式）目标

| 目标 | 架构 | 使用场景 |
|------|------|---------|
| `thumbv6m-none-eabi` | Cortex-M0/M0+ | RP2040、最低端 MCU |
| `thumbv7m-none-eabi` | Cortex-M3 | STM32F1、LPC1768 |
| `thumbv7em-none-eabi` | Cortex-M4/M7（无 FPU） | 无 FPU 的 STM32F4 |
| `thumbv7em-none-eabihf` | Cortex-M4/M7（有 FPU） | 带 FPU 的 STM32F4/F7 |
| `thumbv8m.main-none-eabi` | Cortex-M33 | STM32U5、nRF9160 |
| `riscv32imac-unknown-none-elf` | RISC-V 32 位 | ESP32-C3、GD32VF |
| `riscv64imac-unknown-none-elf` | RISC-V 64 位 | SiFive 开发板 |
| `avr-unknown-gnu-atmega328` | AVR | Arduino Uno（仅 nightly） |

## glibc 版本定向（cargo-zigbuild）

```bash
# 格式：<target>.<glibc_major>.<glibc_minor>
cargo zigbuild --target aarch64-unknown-linux-gnu.2.17   # 兼容性极强
cargo zigbuild --target x86_64-unknown-linux-gnu.2.28    # 现代系统
cargo zigbuild --target aarch64-unknown-linux-gnu.2.35   # Ubuntu 22.04+

# 检查二进制文件所需的 glibc 版本
objdump -T ./myapp | grep GLIBC
readelf -V ./myapp
```

## cross Docker 镜像

```bash
# 列出可用镜像
docker pull ghcr.io/cross-rs/aarch64-unknown-linux-gnu:main

# 可在 ghcr.io/cross-rs/<target>:main 获取
# aarch64-unknown-linux-gnu
# x86_64-unknown-linux-musl
# armv7-unknown-linux-gnueabihf
# aarch64-unknown-linux-musl
# x86_64-pc-windows-gnu
# ...（参见 https://github.com/cross-rs/cross）
```

## OpenSSL 交叉编译

OpenSSL 是交叉编译中最常见的痛点：

```bash
# 选项 1：改用 rustls（无 C 依赖）
# 在 Cargo.toml 中：
# reqwest = { version = "0.11", default-features = false, features = ["rustls-tls"] }

# 选项 2：cross 使用预构建的 OpenSSL
# Cross.toml：
# [target.aarch64-unknown-linux-gnu]
# pre-build = ["apt-get install -y libssl-dev:arm64"]

# 选项 3：cargo-zigbuild 使用 vendored OpenSSL
OPENSSL_STATIC=1 cargo zigbuild --target aarch64-unknown-linux-gnu

# 选项 4：openssl-src crate（从源码构建）
# [dependencies]
# openssl = { version = "0.10", features = ["vendored"] }
```

## 嵌入式项目结构

```text
my-embedded/
├── .cargo/
│   └── config.toml    # 默认目标、runner、链接器
├── Cargo.toml
├── memory.x           # 链接脚本（内存映射）
├── build.rs           # 将 memory.x 复制到 OUT_DIR
└── src/
    └── main.rs        # #![no_std] #![no_main]
```

```text
# STM32F4 的 .cargo/config.toml
[build]
target = "thumbv7em-none-eabihf"

[target.thumbv7em-none-eabihf]
runner = "probe-run --chip STM32F411CEUx"
rustflags = [
    "-C", "link-arg=-Tlink.x",
    "-C", "link-arg=--nmagic",
]
```

```toml
# 嵌入式 Cargo.toml
[dependencies]
cortex-m = { version = "0.7", features = ["critical-section-single-core"] }
cortex-m-rt = "0.7"
stm32f4xx-hal = { version = "0.20", features = ["stm32f411"] }
panic-probe = { version = "0.3", features = ["print-defmt"] }
defmt = "0.3"
defmt-rtt = "0.4"
```
