# x86-64 汇编参考

来源：<https://www.intel.com/content/www/us/en/developer/articles/technical/intel-sdm.html>
来源：<https://gitlab.com/x86-psABIs/x86-64-ABI>（System V AMD64 ABI）

## 目录

1. [指令集快速参考](#指令集快速参考)
2. [RFLAGS 位](#rflags-位)
3. [条件跳转代码](#条件跳转代码)
4. [SIMD 头文件](#simd-头文件)
5. [序言/尾声模式](#序言尾声模式)

---

## 指令集快速参考

### 数据移动

| 指令 | 效果 |
|------|------|
| `mov src, dst` | 复制 |
| `movzx src, dst` | 复制并零扩展 |
| `movsx src, dst` | 复制并符号扩展 |
| `movq xmm, r64` | 将 XMM 中的 64 位整数移到通用寄存器 |
| `lea mem, dst` | 加载有效地址（无内存访问） |
| `push r64` | `rsp -= 8; [rsp] = r64` |
| `pop r64` | `r64 = [rsp]; rsp += 8` |
| `xchg src, dst` | 交换（内存操作数时隐含 LOCK） |
| `cmpxchg src, dst` | 比较并交换（需要 LOCK 前缀） |

### 算术

| 指令 | 效果 |
|------|------|
| `add src, dst` | `dst += src` |
| `sub src, dst` | `dst -= src` |
| `mul r/m` | `rdx:rax = rax * r/m`（无符号） |
| `imul r/m` | `rdx:rax = rax * r/m`（有符号） |
| `imul src, dst` | `dst *= src`（双操作数） |
| `imul imm, src, dst` | `dst = src * imm`（三操作数） |
| `div r/m` | `rax = rdx:rax / r/m; rdx = 余数` |
| `inc dst` | `dst++` |
| `dec dst` | `dst--` |
| `neg dst` | `dst = -dst` |
| `idiv r/m` | 有符号除法 |

### 位操作

| 指令 | 效果 |
|------|------|
| `and src, dst` | 按位与 |
| `or src, dst` | 按位或 |
| `xor src, dst` | 按位异或 |
| `not dst` | 按位取反 |
| `shl/sal cnt, dst` | 左移 |
| `shr cnt, dst` | 右移（逻辑） |
| `sar cnt, dst` | 右移（算术，符号扩展） |
| `rol/ror cnt, dst` | 循环左移/右移 |
| `bsf src, dst` | 正向位扫描（最低置位位的索引） |
| `bsr src, dst` | 反向位扫描（最高置位位的索引） |
| `tzcnt src, dst` | 统计尾部零位数 |
| `lzcnt src, dst` | 统计前导零位数 |
| `popcnt src, dst` | 统计置位位数 |
| `bt src, idx` | 位测试 |
| `bts/btr/btc` | 位测试并置位/清零/取反 |

### 比较与分支

| 指令 | 效果 |
|------|------|
| `cmp a, b` | 为 `b - a` 设置标志位，不存储结果 |
| `test a, b` | 为 `a & b` 设置标志位，不存储结果 |
| `jmp target` | 无条件跳转 |
| `jcc target` | 条件跳转（见下表） |
| `cmovcc src, dst` | 条件移动 |
| `setcc dst` | 根据条件将字节设置为 0 或 1 |

---

## RFLAGS 位

| 标志 | 名称 | 置位条件 |
|------|------|---------|
| CF | 进位标志 | 无符号溢出 |
| ZF | 零标志 | 结果为零 |
| SF | 符号标志 | 结果为负 |
| OF | 溢出标志 | 有符号溢出 |
| PF | 奇偶标志 | 低字节中 1 的个数为偶数 |
| AF | 辅助进位标志 | 第 3 位向第 4 位进位 |
| DF | 方向标志 | 控制字符串指令方向 |

---

## 条件跳转代码

| 指令 | 条件 | 标志位 |
|------|------|--------|
| `je / jz` | 相等 / 为零 | ZF=1 |
| `jne / jnz` | 不等 | ZF=0 |
| `jl / jnge` | 有符号小于 | SF≠OF |
| `jle / jng` | 有符号 ≤ | ZF=1 或 SF≠OF |
| `jg / jnle` | 有符号 > | ZF=0 且 SF=OF |
| `jge / jnl` | 有符号 ≥ | SF=OF |
| `jb / jnae / jc` | 无符号 < | CF=1 |
| `jbe / jna` | 无符号 ≤ | CF=1 或 ZF=1 |
| `ja / jnbe` | 无符号 > | CF=0 且 ZF=0 |
| `jae / jnb / jnc` | 无符号 ≥ | CF=0 |
| `js` | 负数 | SF=1 |
| `jns` | 非负数 | SF=0 |
| `jo` | 溢出 | OF=1 |
| `jno` | 无溢出 | OF=0 |

---

## SIMD 头文件

| 头文件 | 提供内容 |
|--------|---------|
| `<xmmintrin.h>` | SSE（`__m128`，浮点操作） |
| `<emmintrin.h>` | SSE2（整数操作，双精度） |
| `<pmmintrin.h>` | SSE3 |
| `<tmmintrin.h>` | SSSE3 |
| `<smmintrin.h>` | SSE4.1 |
| `<nmmintrin.h>` | SSE4.2 |
| `<immintrin.h>` | AVX, AVX2, FMA, AVX-512（包含以上所有） |
| `<x86intrin.h>` | 所有 x86 内联函数，包括 BMI、ADX |

---

## 序言/尾声模式

### 带帧指针（-O0、-Og 下默认）

```asm
push   %rbp
mov    %rsp, %rbp
sub    $N, %rsp        ; 为局部变量分配 N 字节
; ... 函数体 ...
leave                  ; mov %rbp, %rsp; pop %rbp
ret
```

### 不带帧指针（-fomit-frame-pointer，-O1+ 默认）

```asm
sub    $N, %rsp        ; 分配局部变量 + 对齐栈
; ... 函数体 ...
add    $N, %rsp
ret
```

### 保存被调用者保存寄存器

```asm
push   %rbx
push   %r12
push   %r13
; ... 使用 rbx, r12, r13 的函数体 ...
pop    %r13
pop    %r12
pop    %rbx
ret
```

恢复顺序必须与压栈顺序相反。
