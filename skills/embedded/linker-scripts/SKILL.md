---
name: linker-scripts
description: 适用于嵌入式裸机目标的链接脚本（Linker Script）技能。适用场景：编写或修改 GNU ld 链接脚本、将代码和数据放置到特定的 Flash 或 RAM 区域、理解 VMA 与 LMA 的区别、配置启动时的 .bss/.data 初始化、使用 MEMORY 和 SECTIONS 命令，或调试关于内存区域的链接器错误。触发条件：查询链接脚本、MEMORY 命令、SECTIONS 命令、.bss 初始化、VMA 与 LMA、弱符号，或将函数放置到特定内存区域。
---

# 链接脚本（Linker Scripts）

## 目的

指导代理编写和修改面向嵌入式目标的 GNU ld 链接脚本：MEMORY 和 SECTIONS 命令、用于代码重定位的 VMA 与 LMA、启动时的 `.bss`/`.data` 初始化、将段放置到特定区域，以及使用 PROVIDE/KEEP/ALIGN 指令。

## 触发条件

- "我如何为 MCU 编写链接脚本？"
- "我如何将函数放置到特定的 Flash/RAM 区域？"
- "链接脚本中 VMA 和 LMA 的区别是什么？"
- "启动时 .bss 和 .data 初始化是如何工作的？"
- "链接器错误：region 'FLASH' overflowed"
- "我如何在链接脚本中使用弱符号？"

## 工作流程

### 1. 链接脚本结构剖析

```ld
/* 最简 Cortex-M 链接脚本 */

ENTRY(Reset_Handler)            /* 入口点符号 */

MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}

SECTIONS
{
    .text :                     /* 代码段 */
    {
        KEEP(*(.isr_vector))    /* 中断向量表必须排在最前 */
        *(.text)
        *(.text.*)
        *(.rodata)
        *(.rodata.*)
        . = ALIGN(4);
        _etext = .;             /* Flash 内容结束地址 */
    } > FLASH

    .data : AT(_etext)          /* VMA = RAM，LMA = FLASH */
    {
        _sdata = .;
        *(.data)
        *(.data.*)
        . = ALIGN(4);
        _edata = .;
    } > RAM

    .bss :
    {
        _sbss = .;
        *(.bss)
        *(.bss.*)
        *(COMMON)
        . = ALIGN(4);
        _ebss = .;
    } > RAM

    /* 栈顶位于 RAM 顶端 */
    _estack = ORIGIN(RAM) + LENGTH(RAM);
}
```

### 2. VMA 与 LMA

- **VMA**（虚拟内存地址，Virtual Memory Address）：段在运行时所处的地址
- **LMA**（加载内存地址，Load Memory Address）：段在镜像（Flash）中存储的地址

对于 `.data`：存储在 Flash（LMA），启动时复制到 RAM（VMA）。

```ld
/* AT() 显式设置 LMA */
.data : AT(ADDR(.text) + SIZEOF(.text))
{
    _sdata = .;
    *(.data)
    _edata = .;
} > RAM          /* VMA 位于 RAM */
```

如果使用 `AT(_etext)`，`.data` 的 LMA 会自动紧跟在 `.text` 之后。

### 3. 启动时的 .bss / .data 初始化

C 运行时必须在 `main()` 之前将 `.data` 从 Flash 复制到 RAM 并将 `.bss` 清零：

```c
// startup.c 或等效的汇编启动代码（C 版本）
extern uint32_t _sdata, _edata, _sidata; // _sidata = .data 的 LMA
extern uint32_t _sbss, _ebss;

void Reset_Handler(void) {
    // 将 .data 从 Flash 复制到 RAM
    uint32_t *src = &_sidata;
    uint32_t *dst = &_sdata;
    while (dst < &_edata) *dst++ = *src++;

    // 将 .bss 清零初始化
    dst = &_sbss;
    while (dst < &_ebss) *dst++ = 0;

    // 调用 C++ 构造函数
    // （若使用 newlib，调用 __libc_init_array()）

    main();
    for (;;);  // 正常情况下不应返回
}
```

链接脚本提供 `_sidata`（`.data` 的 LMA）：

```ld
.data : AT(_etext)
{
    _sdata = .;
    *(.data)
    _edata = .;
} > RAM

_sidata = LOADADDR(.data);    /* .data 的 LMA，供启动代码使用 */
```

### 4. 将代码放置到特定区域

```ld
/* 将时间敏感代码放入 RAM 以加快执行速度 */
MEMORY
{
    FLASH (rx) : ORIGIN = 0x08000000, LENGTH = 512K
    RAM   (rwx): ORIGIN = 0x20000000, LENGTH = 128K
    CCM   (rwx): ORIGIN = 0x10000000, LENGTH = 64K   /* Cortex-M4 CCM */
}

.fast_code : AT(_etext)
{
    _sfast = .;
    *(.fast_code)   /* 用 __attribute__((section(".fast_code"))) 标记的段 */
    _efast = .;
} > CCM              /* 从 CCM RAM 运行 */
```

```c
// 将函数标记为放入 fast_code 段
__attribute__((section(".fast_code")))
void critical_isr_handler(void) {
    // 从 CCM RAM 运行
}
```

### 5. KEEP、ALIGN、PROVIDE

```ld
/* KEEP — 防止垃圾回收时移除该段 */
KEEP(*(.isr_vector))        /* 链接器 GC 不会删除中断向量表 */
KEEP(*(.init))
KEEP(*(.fini))

/* ALIGN — 将位置计数器推进到对齐边界 */
. = ALIGN(8);               /* 对齐到 8 字节 */

/* PROVIDE — 仅在符号未定义时定义（弱默认值） */
PROVIDE(_stack_size = 0x400);  /* 默认 1KB 栈；可在代码中覆盖 */

/* 栈的符号 */
.stack :
{
    . = ALIGN(8);
    . += _stack_size;
    _stack_top = .;
} > RAM

/* FILL — 填充未使用的字节 */
.text :
{
    *(.text)
    . = ALIGN(4);
    FILL(0xFF)             /* 用 0xFF 填充 Flash 间隙（擦除态） */
} > FLASH
```

### 6. 弱符号（Weak symbols）

```ld
/* 在链接脚本中 — 提供弱默认 ISR */
PROVIDE(NMI_Handler        = Default_Handler);
PROVIDE(HardFault_Handler  = Default_Handler);
PROVIDE(SysTick_Handler    = Default_Handler);
```

```c
// 在 C 中 — 弱默认处理函数
__attribute__((weak)) void Default_Handler(void) {
    for (;;);  // 死循环 — 在应用中覆盖此函数
}

// 通过定义同名的非弱符号来覆盖
void SysTick_Handler(void) {
    tick_count++;
}
```

### 7. 常见链接器错误

| 错误 | 原因 | 修复方法 |
|------|------|----------|
| `region 'FLASH' overflowed` | 二进制文件超出 Flash 容量 | 启用 LTO、`-Os`、移除未使用代码；使用 `--gc-sections` |
| `region 'RAM' overflowed` | RAM 使用过多 | 减小栈大小、使用静态缓冲区、检查 `.bss` 大小 |
| `undefined reference to '_estack'` | 链接脚本缺少符号 | 在链接脚本中定义 `_estack` |
| `no rule to process file` | `.ld` 扩展名未被识别 | 使用 `-T script.ld` 传入 |
| `cannot find linker script` | 路径错误 | 使用 `-L dir -T name.ld` |
| `.data` 段地址错误 | LMA 未设置 | 在 `.data` 段定义后添加 `AT(_etext)` |

```bash
# 分析各段大小
arm-none-eabi-size firmware.elf
arm-none-eabi-size -A firmware.elf    # 按段详细显示

# 显示所有段及其地址
arm-none-eabi-objdump -h firmware.elf

# 检查 .data 的 LMA 是否在 Flash 地址范围内
arm-none-eabi-readelf -S firmware.elf | grep -A2 "\.data"
```

关于链接脚本结构的详细说明，请参阅 [references/linker-script-anatomy.md](references/linker-script-anatomy.md)。

## 相关技能

- 使用 `skills/embedded/openocd-jtag` 将固件烧写到链接脚本中定义的地址
- 使用 `skills/embedded/freertos` 将 FreeRTOS 堆放置到特定 RAM 区域
- 使用 `skills/binaries/linkers-lto` 了解链接器 LTO 和符号标志
- 使用 `skills/binaries/elf-inspection` 检查段大小和地址
