# ARM / AArch64 GCC 标志参考

来源：<https://gcc.gnu.org/onlinedocs/gcc/ARM-Options.html>
来源：<https://gcc.gnu.org/onlinedocs/gcc/AArch64-Options.html>

## AArch64（64 位 ARM）

| 标志 | 作用 |
|------|------|
| `-march=armv8-a` | ARMv8-A 基线 |
| `-march=armv8.2-a+fp16` | ARMv8.2 + FP16 |
| `-mcpu=cortex-a72` | 针对 Cortex-A72 调优 |
| `-mcpu=native` | 检测宿主 CPU（用于原生 AArch64 构建） |
| `-moutline-atomics` | 外联原子操作以提高 LSE 兼容性 |

## 32 位 ARM

| 标志 | 作用 |
|------|------|
| `-march=armv7-a` | ARMv7-A（Cortex-A 系列） |
| `-march=armv7-m` | ARMv7-M（Cortex-M3/M4） |
| `-mcpu=cortex-m4` | 针对 Cortex-M4 调优 |
| `-mthumb` | Thumb 指令集（16/32 位混合） |
| `-mthumb-interwork` | 允许在 ARM 和 Thumb 之间切换 |
| `-mfloat-abi=soft` | 软件浮点仿真 |
| `-mfloat-abi=softfp` | 硬件 FPU，软浮点 ABI（在整数寄存器中传递浮点数） |
| `-mfloat-abi=hard` | 硬件 FPU，硬浮点 ABI（在 FP 寄存器中传递浮点数） |
| `-mfpu=fpv4-sp-d16` | Cortex-M4 FPU（单精度） |
| `-mfpu=fpv5-d16` | Cortex-M7 FPU（双精度） |
| `-mfpu=neon` | NEON SIMD |
| `-mfpu=neon-vfpv4` | NEON + VFPv4 |

## 裸机/嵌入式

```bash
arm-none-eabi-gcc \
  -mcpu=cortex-m4 \
  -mthumb \
  -mfloat-abi=hard \
  -mfpu=fpv4-sp-d16 \
  -ffreestanding \
  -nostdlib \
  -nostartfiles \
  -T linker.ld \
  -o firmware.elf \
  startup.s main.c
```

关键标志说明：

- `-ffreestanding`：不假设宿主 C 库
- `-nostdlib`：不链接标准库
- `-nostartfiles`：不使用标准启动文件（`crt0.o` 等）
- `-T linker.ld`：使用自定义链接器脚本

## RISC-V

| 标志 | 作用 |
|------|------|
| `-march=rv64gc` | 64 位，通用 + 压缩 + 浮点 |
| `-march=rv32imc` | 32 位，整数 + 乘法 + 压缩 |
| `-mabi=lp64d` | 64 位 LP64，双精度 FP |
| `-mabi=ilp32` | 32 位 ILP32，软浮点 |
| `-mcpu=sifive-u74` | SiFive U74 核心 |
