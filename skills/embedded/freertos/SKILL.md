---
name: freertos
description: 用于嵌入式 RTOS 开发的 FreeRTOS 技能。适用场景：创建任务、管理优先级、使用队列和互斥锁、检测栈溢出、通过 FreeRTOSConfig.h 配置 FreeRTOS，或使用 OpenOCD 和 GDB 调试 FreeRTOS 应用程序。触发条件：查询 FreeRTOS 任务、队列、信号量、互斥锁、configASSERT、栈溢出、vTaskDelay 或 FreeRTOS 感知调试时激活。
---

# FreeRTOS

## 用途

引导 FreeRTOS 应用开发：任务创建和优先级、使用队列和信号量进行任务间通信、栈溢出检测、configASSERT，以及使用 GDB 和 OpenOCD 进行 FreeRTOS 感知调试。

## 触发场景

- "如何创建 FreeRTOS 任务？"
- "如何在 FreeRTOS 任务之间传递数据？"
- "我的 FreeRTOS 任务崩溃了——如何检测栈溢出？"
- "如何使用 FreeRTOS 互斥锁？"
- "如何使用 GDB 调试 FreeRTOS 任务？"
- "如何配置 FreeRTOSConfig.h？"

## 工作流程

### 1. 任务创建与优先级

```c
#include "FreeRTOS.h"
#include "task.h"

// 任务函数签名
void vMyTask(void *pvParameters) {
    const char *name = (const char *)pvParameters;
    for (;;) {
        // 任务主体——绝不能返回
        printf("Task %s running\n", name);
        vTaskDelay(pdMS_TO_TICKS(500));  // 让出 500ms
    }
}

int main(void) {
    // xTaskCreate(函数, 名称, 栈深度（字）, 参数, 优先级, 句柄)
    TaskHandle_t xHandle = NULL;
    xTaskCreate(vMyTask, "MyTask",
                configMINIMAL_STACK_SIZE + 128,  // 字，不是字节！
                (void *)"sensor",
                tskIDLE_PRIORITY + 2,            // 值越大优先级越高
                &xHandle);

    vTaskStartScheduler();  // 堆足够时永不返回
    for (;;);               // 不应该到达这里
}
```

优先级指南：
- `tskIDLE_PRIORITY`（0）——空闲任务，永不在此阻塞
- ISR 延迟任务——最高优先级，以快速响应中断
- 避免优先级超过 `configMAX_PRIORITIES - 1`

### 2. 队列——任务间数据传递

```c
#include "queue.h"

typedef struct { uint32_t sensor_id; float value; } SensorReading_t;

QueueHandle_t xSensorQueue;

void vProducerTask(void *pvParam) {
    SensorReading_t reading;
    for (;;) {
        reading.sensor_id = 1;
        reading.value = read_adc();
        // 发送；队列满时最多阻塞 10ms
        xQueueSend(xSensorQueue, &reading, pdMS_TO_TICKS(10));
        vTaskDelay(pdMS_TO_TICKS(100));
    }
}

void vConsumerTask(void *pvParam) {
    SensorReading_t reading;
    for (;;) {
        // 永久阻塞直到有数据
        if (xQueueReceive(xSensorQueue, &reading, portMAX_DELAY) == pdTRUE) {
            process(reading.value);
        }
    }
}

// 在启动调度器前创建
xSensorQueue = xQueueCreate(10, sizeof(SensorReading_t));
```

从 ISR 发送：使用 `xQueueSendFromISR()` 并传入 `&xHigherPriorityTaskWoken`。

### 3. 信号量与互斥锁

```c
#include "semphr.h"

// 二值信号量——信号通知（ISR→任务）
SemaphoreHandle_t xSem = xSemaphoreCreateBinary();

void UART_ISR(void) {
    BaseType_t xWoken = pdFALSE;
    xSemaphoreGiveFromISR(xSem, &xWoken);
    portYIELD_FROM_ISR(xWoken);
}

void vUartTask(void *p) {
    for (;;) {
        xSemaphoreTake(xSem, portMAX_DELAY);
        // 处理接收到的数据
    }
}

// 互斥锁——互斥访问（不能从 ISR 使用）
SemaphoreHandle_t xMutex = xSemaphoreCreateMutex();

void vCriticalSection(void) {
    if (xSemaphoreTake(xMutex, pdMS_TO_TICKS(100)) == pdTRUE) {
        // 受保护的访问
        shared_resource++;
        xSemaphoreGive(xMutex);
    }
}

// 递归互斥锁（同一任务可多次获取）
SemaphoreHandle_t xRecursive = xSemaphoreCreateRecursiveMutex();
xSemaphoreTakeRecursive(xRecursive, portMAX_DELAY);
xSemaphoreGiveRecursive(xRecursive);
```

对共享资源使用互斥锁（而非二值信号量）以获得优先级继承。

### 4. 栈溢出检测

```c
// FreeRTOSConfig.h
#define configCHECK_FOR_STACK_OVERFLOW  2  // 方法 2（模式 + 水位线）
#define configUSE_MALLOC_FAILED_HOOK    1

// 实现钩子函数（检测到溢出时调用）
void vApplicationStackOverflowHook(TaskHandle_t xTask, char *pcTaskName) {
    // 记录出问题的任务名，然后停机
    configASSERT(0);  // 触发断言失败
}

void vApplicationMallocFailedHook(void) {
    configASSERT(0);
}
```

运行时检查水位线：

```c
// 返回历史上的最小剩余栈字数
UBaseType_t uxHighWaterMark = uxTaskGetStackHighWaterMark(xHandle);
printf("Stack headroom: %lu words\n", uxHighWaterMark);
// 经验法则：保持余量 > 20 字
```

### 5. 基本 FreeRTOSConfig.h 设置

```c
// FreeRTOSConfig.h — 根据你的 MCU 调整
#define configCPU_CLOCK_HZ              (SystemCoreClock)
#define configTICK_RATE_HZ              1000          // 1ms 节拍
#define configMAX_PRIORITIES            8
#define configMINIMAL_STACK_SIZE        128           // 字
#define configTOTAL_HEAP_SIZE           (16 * 1024)  // 字节
#define configMAX_TASK_NAME_LEN         16

// 调试/安全
#define configUSE_TRACE_FACILITY        1
#define configUSE_STATS_FORMATTING_FUNCTIONS  1
#define configCHECK_FOR_STACK_OVERFLOW  2
#define configUSE_MALLOC_FAILED_HOOK    1
#define configASSERT(x) if((x)==0) { taskDISABLE_INTERRUPTS(); for(;;); }

// 特性
#define configUSE_MUTEXES               1
#define configUSE_RECURSIVE_MUTEXES     1
#define configUSE_COUNTING_SEMAPHORES   1
#define configUSE_TIMERS                1
#define configTIMER_TASK_STACK_DEPTH    (configMINIMAL_STACK_SIZE * 2)
```

### 6. 使用 OpenOCD 进行 GDB 调试

```bash
# 连接具有 FreeRTOS 线程感知的 GDB
# OpenOCD 提供 FreeRTOS 感知的 RTOS 插件

# 在 openocd.cfg 中添加
# source [find rtos/FreeRTOS.cfg]  # 大多数目标自动加载

# GDB 会话
(gdb) info threads          # 列出所有 FreeRTOS 任务
(gdb) thread 3              # 切换到任务 3
(gdb) bt                    # 该任务栈的回溯
(gdb) frame 2               # 检查特定帧

# 从 GDB 打印任务列表（启用 trace facility 后）
(gdb) call vTaskList(buf)
(gdb) printf "%s\n", buf
```

OpenOCD 设置详情，见 `skills/embedded/openocd-jtag`。
FreeRTOSConfig.h 参考，见 [references/freertos-config.md](references/freertos-config.md)。

## 相关技能

- 使用 `skills/embedded/openocd-jtag` 了解 GDB/OpenOCD 远程调试设置
- 使用 `skills/embedded/linker-scripts` 将 FreeRTOS 堆放置在特定 RAM 区域
- 使用 `skills/debuggers/gdb` 了解通用 GDB 会话管理
- 使用 `skills/embedded/zephyr` 了解内置设备管理的替代 RTOS
