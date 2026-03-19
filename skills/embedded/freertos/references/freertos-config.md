# FreeRTOS 配置参考

来源：https://www.freertos.org/a00110.html

## 目录

1. [核心配置](#核心配置)
2. [内存管理](#内存管理)
3. [钩子函数](#钩子函数)
4. [定时器配置](#定时器配置)
5. [中断配置（ARM Cortex-M）](#中断配置arm-cortex-m)

## 核心配置

```c
/* 调度器行为 */
#define configUSE_PREEMPTION                    1  // 抢占式（0=协作式）
#define configUSE_TIME_SLICING                  1  // 同优先级时轮转
#define configUSE_PORT_OPTIMISED_TASK_SELECTION 0  // 1=Cortex-M 上使用 CLZ 指令
#define configUSE_TICKLESS_IDLE                 0  // 1=低功耗无节拍模式

/* 节拍与时钟 */
#define configCPU_CLOCK_HZ                      (SystemCoreClock)  // Hz
#define configTICK_RATE_HZ                      1000               // 节拍/秒
#define configSYSTICK_CLOCK_HZ                  (configCPU_CLOCK_HZ / 8)  // 若不同

/* 任务限制 */
#define configMAX_PRIORITIES                    8
#define configMINIMAL_STACK_SIZE                128   // 字（不是字节）
#define configMAX_TASK_NAME_LEN                 16
#define configIDLE_SHOULD_YIELD                 1     // 空闲任务让步给同优先级任务

/* 堆 */
#define configTOTAL_HEAP_SIZE                   ((size_t)(32 * 1024))  // 字节
```

## 内存管理

FreeRTOS 提供五种堆实现（`heap_1.c` 到 `heap_5.c`）：

| 堆 | 分配 | 释放 | 说明 |
|----|------|------|------|
| heap_1 | 是 | 否 | 最简单；不释放；确定性 |
| heap_2 | 是 | 是 | 最优匹配；无合并；碎片化 |
| heap_3 | malloc/free | malloc/free | 标准库线程安全封装 |
| heap_4 | 是 | 是 | 带合并的首次匹配；推荐 |
| heap_5 | 是 | 是 | heap_4 跨多个非连续区域 |

对于 heap_5（多内存区域）：

```c
#include "heap_5.h"

// 定义内存区域
const HeapRegion_t xHeapRegions[] = {
    { (uint8_t *)0x20000000, 0x8000 },  // SRAM1：32KB
    { (uint8_t *)0x10000000, 0x4000 },  // CCM：16KB
    { NULL, 0 }                          // 终止符
};

// 在 vTaskStartScheduler() 前调用
vPortDefineHeapRegions(xHeapRegions);
```

## 钩子函数

```c
// configUSE_MALLOC_FAILED_HOOK=1 时必须定义
void vApplicationMallocFailedHook(void) {
    __disable_irq();
    for (;;);
}

// configCHECK_FOR_STACK_OVERFLOW > 0 时必须定义
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName) {
    (void)xTask;
    // 记录 pcTaskName，停机
    __disable_irq();
    for (;;);
}

// 由空闲任务调用（configUSE_IDLE_HOOK=1）
void vApplicationIdleHook(void) {
    // 可以在此进入低功耗模式
    __WFI();  // ARM：等待中断
}

// 每个节拍调用（configUSE_TICK_HOOK=1）
void vApplicationTickHook(void) {
    // 保持简短——在 ISR 内以节拍速率运行
}
```

## 定时器配置

```c
#define configUSE_TIMERS                        1
#define configTIMER_TASK_PRIORITY               (configMAX_PRIORITIES - 1)
#define configTIMER_QUEUE_LENGTH                10
#define configTIMER_TASK_STACK_DEPTH            (configMINIMAL_STACK_SIZE * 2)
```

```c
// 单次定时器示例
TimerHandle_t xTimer = xTimerCreate(
    "WdogTimer",           // 名称（仅用于调试）
    pdMS_TO_TICKS(5000),   // 周期
    pdFALSE,               // pdTRUE=自动重载，pdFALSE=单次
    (void *)0,             // 定时器 ID
    vTimerCallback         // 回调函数
);
xTimerStart(xTimer, 0);

void vTimerCallback(TimerHandle_t xTimer) {
    // 在定时器任务上下文中运行——不能直接与 ISR 交互
}
```

## 中断配置（ARM Cortex-M）

```c
// 这些必须与你的 MCU 的 NVIC 优先级分组匹配
#define configPRIO_BITS                         4   // Cortex-M4/M7：4 位
#define configLIBRARY_LOWEST_INTERRUPT_PRIORITY 15
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY 5

// 派生值（不要修改）
#define configKERNEL_INTERRUPT_PRIORITY \
    (configLIBRARY_LOWEST_INTERRUPT_PRIORITY << (8 - configPRIO_BITS))
#define configMAX_SYSCALL_INTERRUPT_PRIORITY \
    (configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY << (8 - configPRIO_BITS))
```

**规则**：调用 FreeRTOS API（`FromISR` 变体）的 ISR 必须具有数字优先级 ≥ `configMAX_SYSCALL_INTERRUPT_PRIORITY`。数字优先级更低（紧急程度更高）的 ISR 不能调用 FreeRTOS API。

```c
// 在 NVIC 设置中
NVIC_SetPriority(USART1_IRQn, 6);  // 正确：6 >= 5（MAX_SYSCALL）
NVIC_SetPriority(DMA1_IRQn, 2);    // 对 FromISR 不正确：2 < 5
```
