---
name: zephyr
description: 用于嵌入式开发的 Zephyr RTOS 技能。适用场景：使用 west 构建 Zephyr 应用程序、配置开发板和目标、使用 Kconfig 和 devicetree、使用 Zephyr shell 和日志子系统，或在 native_sim 目标上运行。触发条件：查询 Zephyr、west build、Kconfig、devicetree、Zephyr 日志、west flash、开发板目标，或本机 POSIX 仿真。
---

# Zephyr RTOS

## 目的

指导代理进行 Zephyr 应用程序开发：west 构建工作流、开发板配置、Kconfig 和 devicetree、Zephyr shell 和日志、用于主机测试的 native_sim 目标，以及使用 GDB 调试。

## 触发条件

- "如何用 west 构建 Zephyr 应用程序？"
- "如何使用 Kconfig 配置 Zephyr？"
- "如何在 Zephyr 中使用 devicetree overlay？"
- "如何向 Zephyr 应用程序添加日志？"
- "如何在主机上运行 Zephyr 进行测试？"
- "如何调试 Zephyr 应用程序？"

## 工作流程

### 1. 工作区设置与首次构建

```bash
# 安装 west
pip install west

# 从 Zephyr manifest 初始化工作区
west init ~/zephyrproject
cd ~/zephyrproject
west update                          # 获取 Zephyr + 所有模块

# 安装 Python 依赖
pip install -r ~/zephyrproject/zephyr/scripts/requirements.txt

# 安装 Zephyr SDK（包含所有目标的工具链）
# 从以下地址下载：https://github.com/zephyrproject-rtos/sdk-ng/releases
export ZEPHYR_SDK_INSTALL_DIR=~/zephyr-sdk-0.17.0
export ZEPHYR_BASE=~/zephyrproject/zephyr

# 为目标开发板构建 hello_world
west build -b nrf52840dk/nrf52840 samples/hello_world

# 烧写到硬件
west flash

# 打开串口监视器
west espressif monitor  # 或：screen /dev/ttyACM0 115200
```

常用开发板目标：

| 开发板 | 目标名称 |
|--------|---------|
| nRF52840 DK | `nrf52840dk/nrf52840` |
| STM32 Nucleo-F446RE | `nucleo_f446re` |
| Raspberry Pi Pico | `rpi_pico/rp2040` |
| ESP32 | `esp32_devkitc_wroom/esp32/procpu` |
| QEMU Cortex-M3 | `qemu_cortex_m3` |
| 本机 POSIX | `native_sim` |

### 2. 应用程序结构

```
my_app/
├── CMakeLists.txt
├── prj.conf              # Kconfig 片段
├── app.overlay           # devicetree overlay（可选）
└── src/
    └── main.c
```

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.20.0)
find_package(Zephyr REQUIRED HINTS $ENV{ZEPHYR_BASE})
project(my_app)
target_sources(app PRIVATE src/main.c)
```

### 3. Kconfig — 功能配置

```
# prj.conf — Kconfig 片段（键=值形式）
CONFIG_GPIO=y
CONFIG_UART_CONSOLE=y
CONFIG_LOG=y
CONFIG_LOG_DEFAULT_LEVEL=3     # 0=关闭 1=错误 2=警告 3=信息 4=调试
CONFIG_PRINTK=y
CONFIG_HEAP_MEM_POOL_SIZE=4096
CONFIG_MAIN_STACK_SIZE=2048
```

```bash
# 交互式 Kconfig 菜单
west build -t menuconfig

# 搜索配置选项
west build -t guiconfig

# 显示所有已启用的选项
west build -t config -- -n | grep "^CONFIG_"
```

### 4. Devicetree overlay

```dts
/* app.overlay — 开发板特定硬件扩展 */
/ {
    leds {
        compatible = "gpio-leds";
        my_led: led_0 {
            gpios = <&gpio0 13 GPIO_ACTIVE_LOW>;
            label = "My LED";
        };
    };
};

/* 覆盖节点属性 */
&uart0 {
    current-speed = <115200>;
};

/* 禁用已有节点 */
&spi1 {
    status = "disabled";
};
```

```c
// 在 C 代码中访问 devicetree 节点
#include <zephyr/devicetree.h>
#include <zephyr/drivers/gpio.h>

#define LED_NODE DT_ALIAS(led0)
static const struct gpio_dt_spec led = GPIO_DT_SPEC_GET(LED_NODE, gpios);

// 初始化并切换
gpio_pin_configure_dt(&led, GPIO_OUTPUT_ACTIVE);
gpio_pin_toggle_dt(&led);
```

### 5. 日志子系统

```c
#include <zephyr/logging/log.h>

LOG_MODULE_REGISTER(my_module, LOG_LEVEL_DBG);

void my_function(void) {
    LOG_INF("传感器值：%d", 42);
    LOG_WRN("电量低：%d%%", battery_pct);
    LOG_ERR("SPI 传输失败：%d", ret);
    LOG_DBG("调试详情：ptr=%p", ptr);
    LOG_HEXDUMP_DBG(buf, len, "原始缓冲区");
}
```

在 `prj.conf` 中配置后端：

```
CONFIG_LOG=y
CONFIG_LOG_BACKEND_UART=y        # UART 输出
CONFIG_LOG_BACKEND_RTT=y         # Segger RTT 输出
CONFIG_LOG_TIMESTAMP_DEFAULT=y   # 添加时间戳
CONFIG_LOG_PROCESS_THREAD_STACK_SIZE=512
```

### 6. native_sim — 主机测试

```bash
# 在主机上构建（无需硬件）
west build -b native_sim samples/hello_world

# 直接在主机上运行
./build/zephyr/zephyr.exe

# 使用 GDB 运行
gdb ./build/zephyr/zephyr.exe
(gdb) run

# 仿真 UART 通过 PTY 呈现
./build/zephyr/zephyr.exe &
screen $(ls /tmp/zephyr-uart-*)

# native_sim 额外选项
./build/zephyr/zephyr.exe --help
./build/zephyr/zephyr.exe --stop-at=5  # 仿真 5 秒后停止
```

`native_sim` 将 Zephyr 作为 Linux 进程运行。支持大多数 Zephyr API，非常适合单元测试和 CI。

### 7. 硬件调试

```bash
# west debug（自动启动 OpenOCD + GDB）
west debug

# 或手动使用 OpenOCD
west build -t run &
arm-zephyr-eabi-gdb build/zephyr/zephyr.elf
(gdb) target remote :3333
(gdb) monitor reset halt
(gdb) load
(gdb) continue

# Zephyr 线程感知 GDB（通过 OpenOCD RTOS 插件）
(gdb) info threads     # 列出 Zephyr 线程
(gdb) thread 2         # 切换到线程
```

关于 west manifest 的详细说明，请参阅 [references/west-manifest.md](references/west-manifest.md)。

## 相关技能

- 使用 `skills/embedded/openocd-jtag` 了解硬件调试详情
- 使用 `skills/embedded/freertos` 了解 FreeRTOS 作为替代 RTOS
- 使用 `skills/embedded/linker-scripts` 配置内存区域
- 使用 `skills/debuggers/gdb` 管理 GDB 会话
