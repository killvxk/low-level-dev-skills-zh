# AArch64 / ARM 汇编参考

来源：<https://developer.arm.com/documentation/ddi0487/latest>（ARM 架构参考手册）
来源：<https://developer.arm.com/documentation/ihi0055/latest>（AAPCS64）

## 目录

1. [条件码](#条件码)
2. [按类别划分的关键指令](#按类别划分的关键指令)
3. [内存排序](#内存排序)
4. [NEON 数据类型](#neon-数据类型)
5. [Thumb-2 说明](#thumb-2-说明)

---

## 条件码

| 条件码 | 含义 | 标志位 |
|--------|------|--------|
| `EQ` | 相等 | Z=1 |
| `NE` | 不等 | Z=0 |
| `CS/HS` | 进位置位 / 无符号 ≥ | C=1 |
| `CC/LO` | 进位清零 / 无符号 < | C=0 |
| `MI` | 负数 | N=1 |
| `PL` | 非负数 | N=0 |
| `VS` | 溢出 | V=1 |
| `VC` | 无溢出 | V=0 |
| `HI` | 无符号 > | C=1, Z=0 |
| `LS` | 无符号 ≤ | C=0 或 Z=1 |
| `GE` | 有符号 ≥ | N=V |
| `LT` | 有符号 < | N≠V |
| `GT` | 有符号 > | Z=0, N=V |
| `LE` | 有符号 ≤ | Z=1 或 N≠V |
| `AL` | 始终（默认） | — |

条件跳转：`b.eq`、`b.ne`、`b.lt`、`b.ge`、`b.hi`、`b.ls` 等。

---

## 按类别划分的关键指令

### 加载与存储

```asm
ldr  x0, [x1]           ; 加载 64 位
ldr  w0, [x1]           ; 加载 32 位，零扩展
ldrb w0, [x1]           ; 加载 8 位，零扩展
ldrsb w0, [x1]          ; 加载 8 位，符号扩展
ldrh w0, [x1]           ; 加载 16 位，零扩展

str  x0, [x1]           ; 存储 64 位
strb w0, [x1]           ; 存储字节

; 前变址：访问前更新基址
ldr  x0, [x1, #8]!     ; x0 = [x1+8]; x1 += 8

; 后变址：访问后更新基址
ldr  x0, [x1], #8      ; x0 = [x1]; x1 += 8

; 对操作
ldp  x0, x1, [x2]      ; 加载一对
stp  x0, x1, [x2, #-16]!  ; 存储一对，预减

; 独占访问（用于原子操作）
ldxr x0, [x1]          ; 独占加载
stxr w2, x0, [x1]      ; 独占存储；w2=0 表示成功

; 获取/释放（用于无锁操作）
ldar  x0, [x1]         ; 带获取语义的加载
stlr  x0, [x1]         ; 带释放语义的存储
```

### 算术与逻辑

```asm
add  x0, x1, x2         ; x0 = x1 + x2
add  x0, x1, x2, lsl #2 ; x0 = x1 + (x2 << 2)
adds x0, x1, x2          ; 加法并设置标志位
adc  x0, x1, x2          ; 带进位加法

sub  x0, x1, x2
subs x0, x1, x2          ; 减法并设置标志位
sbc  x0, x1, x2          ; 带借位减法

mul   x0, x1, x2
madd  x0, x1, x2, x3    ; x0 = x1*x2 + x3
msub  x0, x1, x2, x3    ; x0 = x3 - x1*x2

and  x0, x1, x2
orr  x0, x1, x2
eor  x0, x1, x2         ; 异或
bic  x0, x1, x2         ; x0 = x1 & ~x2

lsl  x0, x1, #3         ; 逻辑左移 3 位
lsr  x0, x1, #3         ; 逻辑右移 3 位
asr  x0, x1, #3         ; 算术右移 3 位
ror  x0, x1, #3         ; 循环右移

clz  x0, x1             ; 计前导零
rbit x0, x1             ; 位反转
rev  x0, x1             ; 字节反转（64 位端序交换）
```

### 分支与系统

```asm
b    label              ; 无条件跳转
bl   label              ; 带链接跳转（调用）
blr  x0                 ; 带链接跳转到寄存器（间接调用）
br   x0                 ; 跳转到寄存器（间接跳转）
ret                     ; 返回（跳转到 x30）

cbz  x0, label          ; 若 x0 == 0 则跳转
cbnz x0, label          ; 若 x0 != 0 则跳转
tbz  x0, #3, label      ; 若 x0 的第 3 位 == 0 则跳转
tbnz x0, #3, label      ; 若第 3 位 != 0 则跳转

nop                     ; 无操作
wfe                     ; 等待事件
wfi                     ; 等待中断
isb                     ; 指令同步屏障
dsb  sy                 ; 数据同步屏障
dmb  ish                ; 数据内存屏障（内部共享域）

mrs  x0, cntvct_el0     ; 读取虚拟计时器计数值
mrs  x0, nzcv           ; 读取标志寄存器
msr  nzcv, x0           ; 写入标志寄存器
```

---

## 内存排序

| 指令 | 排序语义 |
|------|---------|
| `ldar` | 加载-获取（此后的读操作不会重排到此操作之前） |
| `stlr` | 存储-释放（此前的写操作不会重排到此操作之后） |
| `ldaxr` | 独占加载-获取 |
| `stlxr` | 独占存储-释放 |
| `dmb ish` | 数据内存屏障（内部共享域） |
| `dmb ishld` | 仅针对加载的 DMB |
| `dmb ishst` | 仅针对存储的 DMB |
| `dsb ish` | 数据同步屏障 |
| `isb` | 指令同步屏障 |

---

## NEON 数据类型

| C 类型 | 通道数 | 元素类型 |
|--------|--------|---------|
| `uint8x8_t` | 8 | uint8 |
| `uint8x16_t` | 16 | uint8 |
| `int16x4_t` | 4 | int16 |
| `int16x8_t` | 8 | int16 |
| `int32x2_t` | 2 | int32 |
| `int32x4_t` | 4 | int32 |
| `int64x1_t` | 1 | int64 |
| `int64x2_t` | 2 | int64 |
| `float32x2_t` | 2 | float |
| `float32x4_t` | 4 | float |
| `float64x2_t` | 2 | double |

常用内联函数类别（前缀 `v`）：

- 加载：`vld1q_f32`、`vld2q_u8`（交错）
- 存储：`vst1q_f32`
- 算术：`vaddq_f32`、`vsubq_s32`、`vmulq_f32`
- 比较：`vcgeq_f32`、`vceqq_u8`
- 移位：`vshlq_n_u32`、`vshrq_n_s16`
- 重排：`vuzpq_u8`、`vzipq_u8`、`vtrn1q_u32`
- 水平：`vpaddq_s32`、`vaddvq_f32`

---

## Thumb-2 说明

带有 Thumb-2 ISA 的 32 位 ARM（Cortex-M、Thumb 状态下的 Cortex-A）：

- 大多数 32 位 ARM 指令可作为 Thumb-2（32 位编码）使用
- 常用操作提供紧凑的 16 位编码
- `it`（If-Then）块用于无分支的条件执行
- 默认情况下大多数指令不设置条件码；使用 `s` 后缀更新标志位
- `bl` 范围：±16 MB；使用 `blx` 进行 ARM↔Thumb 互操作
