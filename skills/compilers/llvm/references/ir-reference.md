# LLVM IR 参考

来源：<https://llvm.org/docs/LangRef.html>

## 目录

1. [类型](#类型)
2. [指令](#指令)
3. [属性与元数据](#属性与元数据)
4. [opt pass 名称](#opt-pass-名称)

---

## 类型

| 类型 | 说明 |
|------|------|
| `i1` | 1 位整数（布尔值） |
| `i8`, `i16`, `i32`, `i64` | N 位整数 |
| `float` | 32 位 IEEE 754 |
| `double` | 64 位 IEEE 754 |
| `ptr` | 不透明指针（LLVM 15+） |
| `[N x T]` | N 个 T 类型元素的数组 |
| `{T1, T2, ...}` | 结构体（紧凑型：`<{...}>`） |
| `<N x T>` | N 个元素的向量 |
| `void` | 无值 |

---

## 指令

### 内存

```llvm
%ptr = alloca i32, align 4           ; 栈分配
%val = load i32, ptr %ptr, align 4   ; 加载
store i32 42, ptr %ptr, align 4      ; 存储
%p2 = getelementptr i32, ptr %ptr, i64 1  ; 指针算术
```

### 算术

```llvm
%sum  = add  i32 %a, %b
%diff = sub  i32 %a, %b
%prod = mul  i32 %a, %b
%quot = sdiv i32 %a, %b   ; 有符号除法
%quot = udiv i32 %a, %b   ; 无符号除法
%rem  = srem i32 %a, %b   ; 有符号余数
%shl  = shl  i32 %a, 3    ; 左移
%lsr  = lshr i32 %a, 3    ; 逻辑右移
%asr  = ashr i32 %a, 3    ; 算术右移
%and  = and  i32 %a, %b
%or   = or   i32 %a, %b
%xor  = xor  i32 %a, %b
```

### 比较

```llvm
%c = icmp eq  i32 %a, %b   ; 整数比较：eq ne slt sle sgt sge ult ule ugt uge
%c = fcmp oeq float %a, %b  ; 浮点比较：oeq one olt ole ogt oge ord uno
```

### 控制流

```llvm
br label %next                        ; 无条件分支
br i1 %cond, label %true, label %false  ; 条件分支
ret i32 %val
ret void
%ret = call i32 @foo(i32 %a, i32 %b)
switch i32 %val, label %default [ i32 0, label %case0
                                   i32 1, label %case1 ]
```

### PHI 节点（SSA 合并）

```llvm
%result = phi i32 [ %val_from_block_a, %block_a ],
                   [ %val_from_block_b, %block_b ]
```

### 类型转换

```llvm
%i = trunc i64 %x to i32        ; 截断
%x = zext i32 %i to i64         ; 零扩展
%x = sext i32 %i to i64         ; 符号扩展
%p = inttoptr i64 %addr to ptr   ; 整数转指针
%n = ptrtoint ptr %p to i64      ; 指针转整数
%f = sitofp i32 %i to float      ; 有符号整数转浮点
%i = fptosi float %f to i32      ; 浮点转有符号整数
%d = fpext float %f to double    ; 浮点扩展
%f = fptrunc double %d to float  ; 浮点截断
```

---

## 属性与元数据

```llvm
; 函数属性
define i32 @foo(i32 %x) noinline nounwind readonly {

; 参数属性
define void @bar(i32 noundef %x, ptr nocapture nonnull %p) {

; 内联提示
define i32 @hot() alwaysinline {

; 对齐
%val = load i32, ptr %ptr, align 16
```

常见函数属性：

- `noinline` — 永不内联
- `alwaysinline` — 总是内联
- `noreturn` — 永不返回（如 `abort`）
- `nounwind` — 永不抛出异常
- `readonly` — 只读内存
- `readnone` — 不访问内存

---

## opt pass 名称（LLVM 14+ 新 pass 管理器）

| Pass 名称 | 作用 |
|-----------|------|
| `mem2reg` | 将 alloca 提升为 SSA |
| `instcombine` | 指令合并 |
| `simplifycfg` | CFG 简化 |
| `gvn` | 全局值编号 |
| `licm` | 循环不变代码外提 |
| `loop-vectorize` | 自动向量化 |
| `slp-vectorize` | SLP 向量化 |
| `inline` | 函数内联 |
| `early-cse` | 早期公共子表达式消除 |
| `dce` | 死代码消除 |
| `sroa` | 聚合体的标量替换 |
| `loop-unroll` | 循环展开 |
| `tailcallelim` | 尾调用消除 |
| `reassociate` | 重组以改善常量折叠 |

流水线示例：

```bash
opt -passes='mem2reg,instcombine,simplifycfg,gvn,licm' input.ll -S -o out.ll
```
