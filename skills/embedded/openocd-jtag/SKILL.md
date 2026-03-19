---
name: openocd-jtag
description: 用于嵌入式硬件调试的 OpenOCD 技能。适用场景：为 JTAG 或 SWD 目标配置 OpenOCD、烧写固件、将 GDB 连接到裸机目标、设置硬件监视点，或将 J-Link 与 OpenOCD 配合使用。触发条件：查询 OpenOCD、JTAG、SWD、GDB 远程目标、Flash 编程、硬件断点、J-Link，或将 GDB 连接到 MCU。
---

# OpenOCD / JTAG 调试

## 目的

指导代理配置 OpenOCD 以支持 JTAG 和 SWD 目标、向微控制器烧写固件、挂载 GDB 进行裸机调试、设置硬件监视点，以及配置 J-Link 和 CMSIS-DAP 适配器。

## 触发条件

- "如何使用 OpenOCD 将 GDB 连接到 MCU？"
- "如何使用 OpenOCD 烧写固件？"
- "如何在 OpenOCD 中配置 J-Link？"
- "JTAG 和 SWD 的区别是什么？"
- "如何在 GDB 中设置硬件监视点？"
- "OpenOCD 提示 'Error: unable to find JTAG device' — 如何修复？"

## 工作流程

### 1. JTAG 与 SWD

| 特性 | JTAG | SWD（串行线调试） |
|------|------|-----------------|
| 引脚数 | 4+（TCK, TMS, TDI, TDO, TRST） | 2（SWCLK, SWDIO） |
| 多目标 | 支持（菊花链） | 不支持（单目标） |
| 速度 | 最高 30 MHz | 最高 10 MHz |
| 适用范围 | 完整 JTAG：Cortex-A/R、RISC-V | SWD：仅限 Cortex-M |
| 线缆成本 | 较复杂 | 仅 2 线，更简单 |

大多数 Cortex-M 微控制器同时支持两种协议。当引脚数受限时使用 SWD。

### 2. OpenOCD 配置

```tcl
# openocd.cfg — CMSIS-DAP（ST-Link v2、DAPLink）
source [find interface/cmsis-dap.cfg]
source [find target/stm32f4x.cfg]
adapter speed 4000              # kHz

# 显式选择 SWD
transport select swd

# J-Link 适配器
source [find interface/jlink.cfg]
jlink serial 123456789          # 可选：按序列号选择
source [find target/nrf52.cfg]
adapter speed 8000
```

```bash
# 运行 OpenOCD（保持运行，在 3333 端口提供 GDB 服务）
openocd -f openocd.cfg

# 常用接口配置文件
ls $(openocd --help 2>&1 | grep "scripts" | head -1)/interface/
# cmsis-dap.cfg, jlink.cfg, ftdi/olimex-arm-usb-ocd.cfg, stlink.cfg ...

# 常用目标配置文件
ls $(openocd --help 2>&1 | grep "scripts" | head -1)/target/
# stm32f4x.cfg, nrf52.cfg, esp32.cfg, rp2040.cfg, at91sam4s.cfg ...
```

### 3. 连接 GDB

```bash
# 终端 1：启动 OpenOCD
openocd -f openocd.cfg

# 终端 2：启动 GDB
arm-none-eabi-gdb firmware.elf

# GDB 命令
(gdb) target extended-remote :3333   # 连接到 OpenOCD
(gdb) monitor reset halt              # 复位并暂停目标
(gdb) load                            # 将 ELF 烧写到目标
(gdb) monitor reset init             # 烧写后重新初始化
(gdb) break main                      # 设置软件断点
(gdb) continue

# 快速调试一行命令
arm-none-eabi-gdb -ex "target extended-remote :3333" \
                  -ex "monitor reset halt" \
                  -ex "load" \
                  -ex "break main" \
                  -ex "continue" \
                  firmware.elf
```

### 4. 烧写固件

```bash
# 通过 OpenOCD telnet 接口烧写
telnet localhost 4444

# OpenOCD telnet 命令
> reset halt
> program firmware.elf verify reset
> exit

# 或通过 GDB
(gdb) monitor flash write_image erase firmware.bin 0x08000000
(gdb) monitor reset run

# 仅烧写（无调试）— 脚本模式
openocd -f openocd.cfg \
        -c "program firmware.elf verify reset exit"

# 烧写原始二进制文件
openocd -f openocd.cfg \
        -c "program firmware.bin 0x08000000 verify reset exit"
```

### 5. 硬件断点与监视点

软件断点（`break`）通过在指令内存中写入陷阱指令实现 — 在不使用调试寄存器的情况下，Flash XIP（原地执行）模式下无法使用。应改用硬件断点：

```bash
# 硬件断点（使用调试寄存器，Cortex-M 上数量有限：4-8 个）
(gdb) hbreak function_name
(gdb) hbreak *0x08001234

# 硬件监视点 — 在内存读/写时触发
(gdb) watch global_variable         # 写监视点
(gdb) rwatch some_buffer            # 读监视点
(gdb) awatch sensor_value           # 读或写监视点

# 列出所有断点/监视点
(gdb) info breakpoints

# Cortex-M 通常有：4-8 个硬件断点，2-4 个监视点
```

### 6. OpenOCD 命令参考

```bash
# 通过 telnet（4444 端口）或 GDB monitor 执行
monitor reset halt          # 复位并停在复位向量处
monitor reset init          # 复位并运行初始化脚本
monitor reset run           # 复位并自由运行
monitor halt                # 暂停运行中的目标
monitor resume              # 恢复执行
monitor mdw 0x20000000      # 以字（word）形式读取指定地址的内存
monitor mww 0x40021000 0x1  # 向指定地址写入一个字
monitor reg r0              # 读取寄存器
monitor arm disassemble 0x08000000 16  # 反汇编 16 条指令

# Flash 操作
monitor flash list
monitor flash erase_sector 0 0 0   # 擦除 sector 0
monitor flash write_bank 0 firmware.bin 0
```

### 7. 常见错误

| 错误 | 原因 | 修复方法 |
|------|------|----------|
| `unable to find JTAG device` | 接口错误、线缆问题或未上电 | 检查 USB 连接；给目标上电；核实接口配置 |
| `JTAG scan chain interrogation failed` | 目标配置错误或 SWD 模式问题 | 使配置与实际 MCU 匹配；尝试 `transport select swd` |
| `flash 'stm32f4x' is not supported` | 目标配置错误 | 检查 MCU 型号；使用正确的 `.cfg` 文件 |
| `Error: timed out while waiting for target halted` | 目标正在运行，未暂停 | 执行 `monitor halt`；检查 BOOT 引脚 |
| `Cannot access memory at address` | MMU、内存保护或地址错误 | 检查 MPU 配置；使用正确的 Flash/RAM 地址 |
| `Warn: target not examined yet` | OpenOCD 未连接到目标 | 检查电源和连接 |

### 8. J-Link 配置

```tcl
# 使用 J-Link 的 openocd.cfg
source [find interface/jlink.cfg]
jlink usb 0          # 使用找到的第一个 J-Link
transport select swd  # 或 jtag
adapter speed 4000

source [find target/stm32l4x.cfg]
```

J-Link GDB Server（OpenOCD 的替代方案）：

```bash
# Segger 自带的 GDB server
JLinkGDBServer -if SWD -device STM32L476RG -port 3333 &
arm-none-eabi-gdb -ex "target remote :3333" firmware.elf
```

## 相关技能

- 使用 `skills/embedded/freertos` 进行支持 FreeRTOS 感知的 OpenOCD 调试
- 使用 `skills/embedded/zephyr` 集成 Zephyr 的 `west debug` 功能
- 使用 `skills/debuggers/gdb` 管理 GDB 会话
- 使用 `skills/embedded/linker-scripts` 了解用于 Flash 地址的内存映射
