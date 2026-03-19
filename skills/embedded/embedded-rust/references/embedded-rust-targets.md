# 嵌入式 Rust 目标参考

来源：https://docs.rust-embedded.org/book/

## 目标三元组

| 架构 | 目标三元组 | 说明 |
|------|-----------|------|
| Cortex-M0, M0+ | `thumbv6m-none-eabi` | ARMv6-M，无硬件除法 |
| Cortex-M3 | `thumbv7m-none-eabi` | ARMv7-M |
| Cortex-M4, M7（无 FPU）| `thumbv7em-none-eabi` | ARMv7E-M |
| Cortex-M4F, M7F | `thumbv7em-none-eabihf` | ARMv7E-M + 硬件浮点 |
| Cortex-M23 | `thumbv8m.base-none-eabi` | ARMv8-M 基础版 |
| Cortex-M33, M55 | `thumbv8m.main-none-eabihf` | ARMv8-M 主线 + FPU |
| RISC-V RV32I | `riscv32i-unknown-none-elf` | 裸机 RISC-V 32 位 |
| RISC-V RV32IMAC | `riscv32imac-unknown-none-elf` | 带乘法 + 原子操作 |
| RISC-V RV32GC | `riscv32gc-unknown-none-elf` | 完整标准扩展 |
| RISC-V RV64GC | `riscv64gc-unknown-none-elf` | 64 位 RISC-V |
| AVR（实验性）| `avr-unknown-gnu-atmega328` | Arduino/ATmega |
| MSP430 | `msp430-none-elf` | TI MSP430 |
| Xtensa LX6（ESP32）| `xtensa-esp32-none-elf` | 需要 espup 工具链 |

## 安装目标

```bash
# 标准目标（rustup）
rustup target add thumbv7em-none-eabihf
rustup target add riscv32imac-unknown-none-elf

# Xtensa（ESP32）——需要 esp-rs 工具链
curl -LO https://github.com/esp-rs/espup/releases/latest/download/espup-x86_64-unknown-linux-gnu
chmod +x espup-x86_64-unknown-linux-gnu
./espup-x86_64-unknown-linux-gnu install
source ~/export-esp.sh
```

## 按 MCU 系列的常用 HAL Crate

| MCU | Crate |
|-----|-------|
| STM32F4 | `stm32f4xx-hal` |
| STM32L4 | `stm32l4xx-hal` |
| STM32H7 | `stm32h7xx-hal` |
| nRF52840 | `nrf52840-hal` |
| nRF9160 | `nrf9160-hal` |
| RP2040 | `rp2040-hal` |
| ESP32-C3 | `esp32c3-hal`（通过 esp-idf-hal）|
| STM32 全系列 | `embassy-stm32`（异步 HAL）|
| nRF 全系列 | `embassy-nrf` |
| RP2040 | `embassy-rp` |

## 内存配置

```toml
# memory.x — 放在 Cargo.toml 旁边供 cortex-m-rt 使用
MEMORY
{
  FLASH : ORIGIN = 0x08000000, LENGTH = 512K
  RAM   : ORIGIN = 0x20000000, LENGTH = 128K
}
```

```toml
# .cargo/config.toml
[target.thumbv7em-none-eabihf]
rustflags = [
    "-C", "link-arg=-Tlink.x",      # cortex-m-rt 链接脚本
    "-C", "link-arg=--nmagic",       # 禁用页对齐（节省空间）
]
```

## probe-rs 芯片名称

```bash
# 查找芯片名称
probe-rs chip list | grep -i "stm32f4"
probe-rs chip list | grep -i "nrf52"
probe-rs chip list | grep -i "rp2040"

# 常用名称
# STM32F411CEUx, STM32F407VGTx, STM32L476RGTx
# nRF52840_xxAA, nRF9160_xxAA
# RP2040
# ESP32C3        （通过 espflash，不使用 probe-rs）
```
