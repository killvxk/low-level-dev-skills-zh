---
name: interpreters
description: 在 C/C++ 中实现语言运行时的字节码解释器和 JIT 编译器技能。适用场景：设计字节码分发循环（switch、计算跳转、线程代码）、实现基于栈或基于寄存器的虚拟机、使用 mmap/mprotect 添加简单 JIT，或理解解释器设计中的性能权衡。触发条件：查询字节码虚拟机、分发循环、计算跳转、JIT 编译基础、跟踪 JIT，或实现脚本语言运行时。
---

# 解释器与字节码虚拟机

## 目的

指导代理在 C/C++ 中实现高效字节码解释器和简单 JIT：分发策略、虚拟机架构选择，以及性能优化模式。

## 触发条件

- "如何实现快速的字节码分发循环？"
- "switch 分发和计算跳转（computed goto）有什么区别？"
- "如何实现基于寄存器与基于栈的虚拟机？"
- "如何为解释器添加基本的 JIT 编译？"
- "为什么我的解释器很慢？"

## 工作流程

### 1. 虚拟机架构选择

| 风格 | 描述 | 典型示例 |
|------|------|---------|
| 基于栈 | 操作数在值栈上；字节码紧凑 | JVM、CPython、WebAssembly |
| 基于寄存器 | 操作数在虚拟寄存器中；指令数更少 | Lua 5+、Dalvik |
| 直接线程（Direct threading） | 每条"指令"是一次函数调用 | 部分 Forth 实现 |
| 续延传递（Continuation-passing） | 解释器函数返回续延 | 学术用途 |

**基于栈：** 实现简单，编译目标简单；代码生成更容易。每个表达式需要更多指令。
**基于寄存器：** 分发迭代次数更少；编译器中需要寄存器分配；对复杂表达式有更好的缓存行为。

### 2. 分发循环策略

#### Switch 分发（最简单，基准性能）

```c
while (1) {
    uint8_t op = *ip++;
    switch (op) {
        case OP_LOAD:  push(constants[*ip++]); break;
        case OP_ADD:   { Value b = pop(); Value a = pop(); push(a + b); } break;
        case OP_HALT:  return;
        // ...
    }
}
```

问题：`switch` 编译为跳转表中的单个间接跳转。由于所有操作码共用同一个间接跳转，现代 CPU 对其预测非常困难。

#### 计算跳转（GCC/Clang 扩展 — 最快的可移植方案）

```c
// 标签地址表
static const void *dispatch_table[] = {
    [OP_LOAD]  = &&op_load,
    [OP_ADD]   = &&op_add,
    [OP_HALT]  = &&op_halt,
    // ...
};

#define DISPATCH() goto *dispatch_table[*ip++]

DISPATCH();  // 开始执行

op_load:
    push(constants[*ip++]);
    DISPATCH();

op_add: {
    Value b = pop(); Value a = pop(); push(a + b);
    DISPATCH();
}

op_halt:
    return;
```

每个操作码结束时都有自己的间接跳转。CPU 可以针对每个操作码训练分支预测器，大幅提升预测率。

**注意：** `&&label` 是 GCC/Clang 扩展，不是标准 C。使用 `#ifdef __GNUC__` 保护，并为其他编译器提供 switch 降级方案。

#### 直接线程代码（最激进）

每个字节码字都是函数指针或标签地址；虚拟机本身就是取指-译码-执行循环。

```c
typedef void (*Handler)(VM *vm);

// 字节码是 handler 数组
Handler bytecode[] = { op_load, op_push_1, op_add, op_halt };

for (int i = 0; ; i++) {
    bytecode[i](vm);
}
```

### 3. 值表示

**标签指针（Tagged pointer）：** 将类型标签存储在指针的低位（指针对齐至少保证 2 位空闲）：

```c
typedef uintptr_t Value;
#define TAG_INT    0x0
#define TAG_FLOAT  0x1
#define TAG_PTR    0x2
#define TAG_MASK   0x3

#define INT_VAL(v)   ((int64_t)(v) >> 2)
#define FLOAT_VAL(v) (*(float*)((v) & ~TAG_MASK))
#define IS_INT(v)    (((v) & TAG_MASK) == TAG_INT)
```

**NaN 装箱（NaN boxing，64 位）：** 将非 double 值存储在 NaN 位模式中：

```c
// IEEE 754 安静 NaN：指数全为 1，尾数 != 0
// 使用高尾数位作为类型标签，低 48 位作为有效载荷
// 允许将指针/整数/布尔/nil 放入 double 大小的槽中
```

V8（早期）、LuaJIT、JavaScriptCore 均使用此方法。

### 4. 栈管理

```c
#define STACK_SIZE 4096
Value stack[STACK_SIZE];
Value *sp = stack;  // 栈指针

#define PUSH(v) (*sp++ = (v))
#define POP()   (*--sp)
#define TOP()   (sp[-1])
#define PEEK(n) (sp[-(n)-1])

// 溢出检查
#define PUSH_SAFE(v) do { \
    if (sp >= stack + STACK_SIZE) { vm_error("stack overflow"); } \
    PUSH(v); \
} while(0)
```

### 5. 内联缓存（Inline Caching, IC）

内联缓存通过缓存每个调用点最近观察到的类型，加速属性查找和方法分发。

```c
struct CallSite {
    Type   cached_type;      // 最近观察到的接收者类型
    void  *cached_method;    // 缓存的函数指针
    int    miss_count;       // 未命中次数
};

void invoke_method(VM *vm, CallSite *cs, Value receiver, ...) {
    Type t = GET_TYPE(receiver);
    if (t == cs->cached_type) {
        // 缓存命中：直接调用，无需查找
        cs->cached_method(vm, receiver, ...);
    } else {
        // 缓存未命中：查找并更新缓存
        void *method = lookup_method(t, name);
        cs->cached_type = t;
        cs->cached_method = method;
        cs->miss_count++;
        method(vm, receiver, ...);
    }
}
```

多态内联缓存（PIC）：缓存最多 N 个（通常为 4 个）类型-方法对。

### 6. 简单 JIT（mmap + 机器码）

对于 x86-64：分配可执行内存，写入机器码字节，然后调用。

```c
#include <sys/mman.h>
#include <string.h>

typedef int (*JitFn)(int a, int b);

JitFn jit_compile_add(void) {
    // x86-64：add rdi, rsi; mov rax, rdi; ret
    static const uint8_t code[] = {
        0x48, 0x01, 0xF7,   // add rdi, rsi
        0x48, 0x89, 0xF8,   // mov rax, rdi
        0xC3                 // ret
    };

    void *mem = mmap(NULL, sizeof(code),
                     PROT_READ | PROT_WRITE | PROT_EXEC,
                     MAP_PRIVATE | MAP_ANONYMOUS, -1, 0);
    if (mem == MAP_FAILED) return NULL;

    memcpy(mem, code, sizeof(code));

    // 在某些系统（macOS Apple Silicon）上：必须使用 mprotect
    // mprotect(mem, sizeof(code), PROT_READ | PROT_EXEC);

    return (JitFn)mem;
}
```

在 macOS Apple Silicon（M 系列）上：使用 `pthread_jit_write_protect_np()` 或 `MAP_JIT` 标志。

### 7. 性能优化技巧

1. **分发：** 在 GCC/Clang 上使用计算跳转而非 switch
2. **值：** 使用 NaN 装箱或标签指针；避免在热路径上进行装箱/拆箱
3. **栈：** 将栈指针保存在被调用者保存寄存器中（`register Value *sp asm("r15")` — GCC 全局寄存器变量）
4. **局部变量访问：** 将频繁访问的局部变量保存在虚拟机寄存器（结构体字段）中，而非实际栈上
5. **性能分析：** 使用 `perf` 或采样找出分发开销与实际工作的比例
6. **特化：** 为常见类型组合生成特化的处理函数（如整数+整数加法 vs 泛型加法）
7. **跟踪记录：** 跟踪 JIT（LuaJIT 方案）编译热跟踪而非完整函数

关于分发策略的性能对比，请参阅 [references/benchmarks.md](references/benchmarks.md)。

## 相关技能

- 使用 `skills/profilers/linux-perf` 对解释器分发循环进行性能分析
- 使用 `skills/low-level-programming/assembly-x86` 理解 JIT 输出
- 使用 `skills/runtimes/fuzzing` 对字节码解析器/加载器进行模糊测试
- 使用 `skills/compilers/llvm` 进行基于 LLVM IR 的 JIT（MCJIT / ORC JIT）
