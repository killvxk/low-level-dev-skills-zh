---
name: embedded-rust
description: 用于裸机微控制器开发的嵌入式 Rust 技能。适用场景：使用 probe-rs 或 cargo-embed 进行烧录和调试、设置 defmt 日志、使用 RTIC 框架、配置 cortex-m-rt 启动、编写 no_std + no_main 固件，或在 panic-halt 和 panic-semihosting 之间做选择。触发条件：查询嵌入式 Rust、probe-rs、cargo-embed、defmt、RTIC、cortex-m-rt、no_std 嵌入式或嵌入式 Rust 中的 panic 处理时激活。
---

# 嵌入式 Rust

## 用途

引导嵌入式 Rust 开发：使用 probe-rs/cargo-embed 进行烧录和调试、使用 defmt 进行结构化日志记录、RTIC 并发框架、cortex-m-rt 启动配置、no_std 配置以及 panic 处理器选择。

## 触发场景

- "如何将 Rust 固件烧录到 MCU？"
- "如何调试嵌入式 Rust 程序？"
- "如何在嵌入式 Rust 中使用 defmt 进行日志记录？"
- "如何使用 RTIC 实现中断驱动的并发？"
- "嵌入式 Rust 中的 `#![no_std] #![no_main]` 意味着什么？"
- "如何在 no_std 嵌入式 Rust 中处理 panic？"

## 工作流程

### 1. 项目设置

```toml
# Cargo.toml
[package]
name = "my-firmware"
version = "0.1.0"
edition = "2021"

[dependencies]
cortex-m = { version = "0.7", features = ["critical-section-single-core"] }
cortex-m-rt = "0.7"
defmt = "0.3"
defmt-rtt = "0.4"
panic-probe = { version = "0.3", features = ["print-defmt"] }

# Embassy（异步嵌入式）——RTIC 的替代方案
# embassy-executor = { version = "0.5", features = ["arch-cortex-m"] }

[profile.release]
opt-level = "s"       # 嵌入式的大小优化
lto = true
codegen-units = 1
debug = true          # 保留 defmt/probe-rs 的调试信息

# .cargo/config.toml
[build]
target = "thumbv7em-none-eabihf"    # Cortex-M4F / M7

[target.thumbv7em-none-eabihf]
runner = "probe-rs run --chip STM32F411CEUx"    # 构建后自动运行
rustflags = ["-C", "link-arg=-Tlink.x"]         # cortex-m-rt 链接脚本
```

### 2. 最小裸机程序

```rust
// src/main.rs
#![no_std]
#![no_main]

use cortex_m_rt::entry;
use defmt::info;
use defmt_rtt as _;      // defmt 的 RTT 传输
use panic_probe as _;    // 通过 defmt 打印的 panic 处理器

#[entry]
fn main() -> ! {
    info!("Booting up!");

    // 通过 PAC 或 HAL 访问外设
    let _core = cortex_m::Peripherals::take().unwrap();
    // let dp = stm32f4xx_hal::pac::Peripherals::take().unwrap();

    loop {
        info!("Running...");
        cortex_m::asm::delay(8_000_000);  // 粗略延时
    }
}
```

常见 MCU 的目标三元组：

| MCU 系列 | 目标三元组 |
|---------|-----------|
| Cortex-M0/M0+ | `thumbv6m-none-eabi` |
| Cortex-M3 | `thumbv7m-none-eabi` |
| Cortex-M4（无 FPU）| `thumbv7em-none-eabi` |
| Cortex-M4F / M7 | `thumbv7em-none-eabihf` |
| Cortex-M33 | `thumbv8m.main-none-eabihf` |
| RISC-V RV32IMAC | `riscv32imac-unknown-none-elf` |

```bash
rustup target add thumbv7em-none-eabihf
```

### 3. probe-rs——烧录与调试

```bash
# 安装 probe-rs
curl --proto '=https' --tlsv1.2 -LsSf https://github.com/probe-rs/probe-rs/releases/latest/download/probe-rs-tools-installer.sh | sh

# 烧录固件
probe-rs run --chip STM32F411CEUx target/thumbv7em-none-eabihf/release/firmware

# 交互式调试会话
probe-rs debug --chip STM32F411CEUx target/thumbv7em-none-eabihf/release/firmware

# 列出已连接的调试探针
probe-rs list

# 支持的芯片
probe-rs chip list | grep STM32
```

配合 `cargo` 使用：

```bash
# 使用 .cargo/config.toml 中配置的 runner
cargo run --release           # 构建、烧录并流式传输 defmt 日志
cargo build --release         # 仅构建
```

### 4. defmt——高效日志记录

defmt（de-formatter）将日志字符串编码为整数，传输最少字节，在宿主机上解码：

```rust
use defmt::{info, warn, error, debug, trace, Format};

// 基本日志
info!("Temperature: {} °C", temp);
warn!("Stack usage: {}/{}",  used, total);
error!("I2C error: {:?}", err);

// 为自定义类型派生 Format
#[derive(Format)]
struct Packet { id: u8, len: u16 }

info!("Received: {:?}", pkt);

// 断言（带 defmt 消息的 panic）
defmt::assert_eq!(result, expected);
defmt::assert!(condition, "message with {}", value);
```

defmt 后端（选择一个）：

```toml
# RTT（最快，需要连接调试探针）
defmt-rtt = "0.4"

# 半主机（较慢，无需 RTT 支持也可工作）
defmt-semihosting = "0.1"
```

### 5. RTIC——实时中断驱动并发

```rust
// Cargo.toml
// rtic = { version = "2", features = ["thumbv7-backend"] }

#[rtic::app(device = stm32f4xx_hal::pac, peripherals = true, dispatchers = [SPI1])]
mod app {
    use stm32f4xx_hal::{pac, prelude::*};
    use defmt::info;

    #[shared]
    struct Shared {
        counter: u32,
    }

    #[local]
    struct Local {}

    #[init]
    fn init(cx: init::Context) -> (Shared, Local) {
        info!("RTIC init");
        periodic_task::spawn().unwrap();
        (Shared { counter: 0 }, Local {})
    }

    #[task(shared = [counter])]
    async fn periodic_task(mut cx: periodic_task::Context) {
        loop {
            cx.shared.counter.lock(|c| *c += 1);
            info!("Count: {}", cx.shared.counter.lock(|c| *c));
            rtic_monotonics::systick::Systick::delay(500.millis()).await;
        }
    }

    #[task(binds = EXTI0, local = [], priority = 2)]
    fn button_isr(cx: button_isr::Context) {
        info!("Button pressed!");
    }
}
```

### 6. Panic 处理器

| Crate | 行为 | 适用场景 |
|-------|------|---------|
| `panic-halt` | 无限循环 | 生产环境，无调试探针 |
| `panic-probe` | defmt 消息 + 停机 | 使用 probe-rs 开发 |
| `panic-semihosting` | GDB 半主机输出 | 使用 GDB 开发 |
| `panic-reset` | 硬复位 | 看门狗式恢复 |

```toml
# 选择恰好一个 panic 处理器
[dependencies]
panic-halt = "0.2"           # 或：
panic-probe = { version = "0.3", features = ["print-defmt"] }
```

嵌入式 Rust 目标三元组参考，见 [references/embedded-rust-targets.md](references/embedded-rust-targets.md)。

## 相关技能

- 使用 `skills/embedded/openocd-jtag` 了解基于 OpenOCD 的调试（probe-rs 的替代方案）
- 使用 `skills/rust/rust-no-std` 了解 `#![no_std]` 模式和约束
- 使用 `skills/embedded/linker-scripts` 了解内存布局配置
- 使用 `skills/rust/rust-cross` 了解交叉编译工具链设置
