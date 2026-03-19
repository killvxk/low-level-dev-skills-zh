# Zig 目标三元组参考

## 三元组格式

```
<cpu_arch>-<os>-<abi>
```

- `cpu_arch`：x86_64、aarch64、arm、thumb、thumbv6m、thumbv7m、thumbv7em、thumbv8m、riscv32、riscv64、mips、mipsel、wasm32、wasm64 等
- `os`：linux、windows、macos、ios、freebsd、netbsd、openbsd、dragonfly、solaris、freestanding、wasi、other
- `abi`：none、gnu、gnueabi、gnueabihf、musl、musleabi、musleabihf、eabi、eabihf、msvc、android 等

## Linux 目标

| 三元组 | ABI | 说明 |
|--------|-----|------|
| `x86_64-linux-gnu` | glibc | 标准 Linux x86-64 |
| `x86_64-linux-musl` | musl | 静态链接，无 glibc 依赖 |
| `x86_64-linux-gnux32` | glibc x32 | 64 位系统上使用 32 位指针 |
| `aarch64-linux-gnu` | glibc | ARM64 Linux |
| `aarch64-linux-musl` | musl | ARM64 静态链接 |
| `aarch64_be-linux-gnu` | glibc | ARM64 大端序 |
| `arm-linux-gnueabi` | glibc 软浮点 | ARM32，无 FPU |
| `arm-linux-gnueabihf` | glibc 硬浮点 | 带 FPU 的 ARM32 |
| `armv7-linux-gnueabihf` | glibc | 带 FPU 的 ARMv7（Pi 2/3）|
| `riscv32-linux-gnu` | glibc | RISC-V 32 位 Linux |
| `riscv64-linux-gnu` | glibc | RISC-V 64 位 Linux |
| `mipsel-linux-gnu` | glibc | MIPS 小端序 |
| `powerpc64le-linux-gnu` | glibc | POWER 小端序 |
| `s390x-linux-gnu` | glibc | IBM Z 系列 |

## Windows 目标

| 三元组 | 说明 |
|--------|------|
| `x86_64-windows-gnu` | MinGW ABI，可交叉编译 |
| `x86_64-windows-msvc` | MSVC ABI，需要 Windows SDK |
| `aarch64-windows-gnu` | ARM64 Windows（MinGW）|
| `i386-windows-gnu` | 32 位 Windows |

## macOS / iOS 目标

| 三元组 | 说明 |
|--------|------|
| `x86_64-macos-none` | macOS Intel |
| `aarch64-macos-none` | macOS Apple Silicon（M1/M2/M3）|
| `x86_64-ios-none` | iOS 模拟器（x86-64）|
| `aarch64-ios-none` | iOS 设备 |

**注意**：交叉编译到 macOS 需要 macOS SDK。

## 嵌入式（独立）目标

### ARM Cortex-M

| 三元组 | MCU 系列 | 说明 |
|--------|---------|------|
| `thumb-freestanding-eabi` | 通用 Thumb | |
| `thumbv6m-freestanding-eabi` | Cortex-M0/M0+ | RP2040 核心 |
| `thumbv7m-freestanding-eabi` | Cortex-M3 | STM32F1、LPC17xx |
| `thumbv7em-freestanding-eabi` | Cortex-M4/M7（软浮点）| |
| `thumbv7em-freestanding-eabihf` | Cortex-M4/M7（硬浮点）| STM32F4/F7、nRF52 |
| `thumbv8m.base-freestanding-eabi` | Cortex-M23 | |
| `thumbv8m.main-freestanding-eabi` | Cortex-M33/M35P | STM32U5、nRF9160 |
| `thumbv8m.main-freestanding-eabihf` | 带 FPU 的 Cortex-M33 | |

### ARM Cortex-A（独立）

| 三元组 | CPU | 使用场景 |
|--------|-----|----------|
| `aarch64-freestanding-eabi` | Cortex-A（64 位）| 裸机 A72 |
| `arm-freestanding-eabihf` | Cortex-A（32 位）| 裸机 A9/A15 |

### RISC-V

| 三元组 | 说明 |
|--------|------|
| `riscv32-freestanding` | RISC-V 32 位（通用）|
| `riscv32im-freestanding` | 带乘法扩展 |
| `riscv32imc-freestanding` | 带乘法和压缩扩展 |
| `riscv32imac-freestanding` | 带原子操作（ESP32-C3）|
| `riscv64-freestanding` | RISC-V 64 位 |
| `riscv64gc-freestanding` | RISC-V 64 位带 GC 扩展 |

### 其他

| 三元组 | 说明 |
|--------|------|
| `mips-freestanding-none` | MIPS32 裸机 |
| `avr-freestanding-none` | AVR（Arduino）|
| `bpf-freestanding-none` | eBPF |

## WASM 目标

| 三元组 | 使用场景 |
|--------|----------|
| `wasm32-freestanding` | 浏览器（无 WASI）|
| `wasm32-wasi` | WASI 运行时（wasmtime/wasmer）|
| `wasm64-freestanding` | 64 位 WASM（实验性）|

## CPU 特性字符串

```bash
# x86_64 常见特性
x86_64                     # 基准（仅 SSE2）
x86_64+sse4.2              # SSE 4.2
x86_64+avx                 # AVX（Sandy Bridge）
x86_64+avx2+bmi+bmi2       # AVX2（Haswell）
x86_64+avx512f             # AVX-512 基础
x86_64v2                   # x86-64-v2 微架构级别
x86_64v3                   # x86-64-v3（AVX2、BMI2）

# ARM64 常见 CPU
cortex_a53                  # Pi 3、众多手机
cortex_a72                  # Pi 4
cortex_a76                  # Snapdragon 855+
apple_m1                    # Apple M1
neoverse_n1                 # AWS Graviton2

# ARM Cortex-M CPU
cortex_m0                   # Cortex-M0
cortex_m0plus               # Cortex-M0+
cortex_m3                   # Cortex-M3
cortex_m4                   # Cortex-M4（无 FPU）
cortex_m4+vfp4              # 带 FPU 的 Cortex-M4
cortex_m7+vfp5_d16          # 带 FPU 的 Cortex-M7
cortex_m33                  # Cortex-M33
cortex_m33+vfp5_d16         # 带 FPU 的 Cortex-M33

# RISC-V 扩展
riscv32i                    # 基本整数
riscv32im                   # + 乘法
riscv32imc                  # + 压缩
riscv32imac                 # + 原子操作 + 压缩
riscv64gc                   # 64 位通用
```
