# 链接脚本结构参考

来源：https://sourceware.org/binutils/docs/ld/Scripts.html

## 目录

1. [完整 STM32 示例](#完整-stm32-示例)
2. [位置计数器操作](#位置计数器操作)
3. [输出段属性](#输出段属性)
4. [内置函数](#内置函数)

## 完整 STM32 示例

```ld
/* STM32F407 — 1MB Flash，192KB RAM（128KB + 64KB CCM） */

ENTRY(Reset_Handler)

_Min_Heap_Size  = 0x800;    /* 最小堆 2KB */
_Min_Stack_Size = 0x400;    /* 最小栈 1KB */

MEMORY
{
    FLASH   (rx)  : ORIGIN = 0x08000000, LENGTH = 1024K
    RAM     (xrw) : ORIGIN = 0x20000000, LENGTH = 128K
    CCMRAM  (xrw) : ORIGIN = 0x10000000, LENGTH = 64K
}

SECTIONS
{
    /* 中断向量表排在 Flash 最前面 */
    .isr_vector :
    {
        . = ALIGN(4);
        KEEP(*(.isr_vector))
        . = ALIGN(4);
    } > FLASH

    /* 代码和只读数据 */
    .text :
    {
        . = ALIGN(4);
        *(.text)
        *(.text*)
        *(.glue_7)
        *(.glue_7t)
        *(.eh_frame)
        KEEP(*(.init))
        KEEP(*(.fini))
        . = ALIGN(4);
        _etext = .;
    } > FLASH

    /* ARM 异常展开表 */
    .ARM.extab : { *(.ARM.extab* .gnu.linkonce.armextab.*) } > FLASH
    .ARM : {
        __exidx_start = .;
        *(.ARM.exidx*)
        __exidx_end = .;
    } > FLASH

    /* C++ 构造函数/析构函数 */
    .preinit_array :
    {
        PROVIDE_HIDDEN(__preinit_array_start = .);
        KEEP(*(.preinit_array*))
        PROVIDE_HIDDEN(__preinit_array_end = .);
    } > FLASH

    .init_array :
    {
        PROVIDE_HIDDEN(__init_array_start = .);
        KEEP(*(SORT(.init_array.*)))
        KEEP(*(.init_array*))
        PROVIDE_HIDDEN(__init_array_end = .);
    } > FLASH

    .fini_array :
    {
        PROVIDE_HIDDEN(__fini_array_start = .);
        KEEP(*(SORT(.fini_array.*)))
        KEEP(*(.fini_array*))
        PROVIDE_HIDDEN(__fini_array_end = .);
    } > FLASH

    _sidata = LOADADDR(.data);  /* .data 的 LMA */

    .data :
    {
        . = ALIGN(4);
        _sdata = .;
        *(.data)
        *(.data*)
        *(.RamFunc)             /* 在 RAM 中运行的函数 */
        *(.RamFunc*)
        . = ALIGN(4);
        _edata = .;
    } > RAM AT > FLASH          /* AT() 的替代语法 */

    /* CCM 段（无需初始化 — 必须手动初始化） */
    .ccmram :
    {
        . = ALIGN(4);
        _sccmram = .;
        *(.ccmram)
        *(.ccmram*)
        . = ALIGN(4);
        _eccmram = .;
    } > CCMRAM AT > FLASH

    .bss :
    {
        _sbss = .;
        __bss_start__ = _sbss;
        *(.bss)
        *(.bss*)
        *(COMMON)
        . = ALIGN(4);
        _ebss = .;
        __bss_end__ = _ebss;
    } > RAM

    /* 用户堆 */
    ._user_heap_stack :
    {
        . = ALIGN(8);
        PROVIDE(end = .);
        PROVIDE(_end = .);
        . = . + _Min_Heap_Size;
        . = . + _Min_Stack_Size;
        . = ALIGN(8);
    } > RAM

    /* 栈顶 = RAM 顶端 */
    _estack = ORIGIN(RAM) + LENGTH(RAM);

    /* 丢弃不需要的段 */
    /DISCARD/ :
    {
        libc.a ( * )
        libm.a ( * )
        libgcc.a ( * )
    }
}
```

## 位置计数器操作

```ld
/* . = 当前位置计数器（VMA） */
. = 0x08000000;             /* 设置绝对地址 */
. = ALIGN(4);               /* 向上取整到 4 字节边界 */
. += 256;                   /* 预留 256 字节 */

/* 在相对于 MEMORY 的表达式中使用 */
_stack_top = ORIGIN(RAM) + LENGTH(RAM);
_flash_end  = ORIGIN(FLASH) + LENGTH(FLASH);
```

## 输出段属性

```ld
.section_name [address] [(type)] :
    [AT(lma)]
    [ALIGN(align) | ALIGN_WITH_INPUT]
    [SUBALIGN(subsection_align)]
    [constraint]
{
    output-section-command
} [> region] [AT > lma_region] [:phdr :phdr ...] [= fillexp]
```

类型修饰符：

| 类型 | 含义 |
|------|------|
| `NOLOAD` | 段不加载（例如 `.noinit` BSS 变体） |
| `DSECT` | 虚拟段（无输出） |
| `INFO` | 段包含链接信息 |
| `OVERLAY` | 覆盖段 |

```ld
/* NOLOAD — 段在运行时地址存在，但不包含在镜像中 */
.noinit (NOLOAD) :
{
    *(.noinit)
} > RAM
```

## 内置函数

| 函数 | 描述 |
|------|------|
| `ADDR(section)` | 返回指定段的 VMA |
| `LOADADDR(section)` | 返回指定段的 LMA |
| `SIZEOF(section)` | 返回指定段的字节大小 |
| `ALIGNOF(section)` | 返回指定段的对齐要求 |
| `DEFINED(symbol)` | 符号已定义返回 1，否则返回 0 |
| `MAX(a,b)` / `MIN(a,b)` | 算术最大值/最小值 |
| `ALIGN(exp, align)` | 将 exp 向上取整到 align 边界 |
| `ABSOLUTE(expr)` | 强制为绝对值（非相对值） |
| `BLOCK(expr)` | ALIGN 的同义词（旧版） |
| `DATA_SEGMENT_ALIGN(max,page)` | 用于可执行数据段 |
| `PROVIDE(sym = expr)` | 仅在 sym 未定义时才定义 |
| `PROVIDE_HIDDEN(sym = expr)` | 同上，但具有隐藏可见性 |
| `KEEP(pattern)` | 使用 `--gc-sections` 时不删除 |
| `SORT(pattern)` | 按名称排序匹配的段 |
| `SORT_BY_ALIGNMENT(pattern)` | 按对齐排序（最大的在前） |
