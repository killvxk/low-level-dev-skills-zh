# Miri UB 模式参考

## Miri 能捕获的未定义行为

### 指针溯源违规

```rust
// 错误：重新分配后复用指针
let mut v: Vec<u32> = Vec::with_capacity(4);
let ptr = v.as_ptr();
v.push(1); v.push(2); v.push(3); v.push(4);
v.push(5);           // 触发重新分配
let val = unsafe { *ptr };  // UB：重新分配后的悬空指针
// Miri：指针必须在偏移量 0 处位于范围内

// 正确：push 后重新派生指针
v.push(5);
let ptr = v.as_ptr();  // 新鲜指针
```

### transmute 错误

```rust
// UB：无效枚举判别值
#[repr(u8)]
enum Color { Red = 0, Green = 1, Blue = 2 }

let x: u8 = 99;
let c = unsafe { std::mem::transmute::<u8, Color>(x) };  // UB
// Miri：枚举值的 tag 无效

// UB：bool 值非 0/1
let x: u8 = 2;
let b = unsafe { std::mem::transmute::<u8, bool>(x) };  // UB

// UB：指向未对齐数据的引用
let data = [0u8; 5];
let ptr = data[1..].as_ptr() as *const u32;  // 未对齐
let val = unsafe { *ptr };  // UB（在大多数平台上）
```

### Stacked Borrows 违规

```rust
// UB：重借用违规
let mut x = 5u32;
let raw = &mut x as *mut u32;
let r = unsafe { &mut *raw };   // 重借用原始指针
let _ = unsafe { *raw };        // UB：重借用活跃时访问原始指针
// Miri（严格溯源）：tag 违规

// 安全模式：原始访问前重借用作用域已结束
{
    let r = unsafe { &mut *raw };
    *r = 10;
}
let _ = unsafe { *raw };        // 现在可以——重借用已结束
```

### 未初始化内存

```rust
use std::mem::MaybeUninit;

// UB：初始化前读取
let mut uninit: MaybeUninit<u64> = MaybeUninit::uninit();
let ptr = uninit.as_mut_ptr();
let val = unsafe { ptr.read() };  // UB：读取未初始化内存
// Miri：使用未初始化数据

// 正确：先初始化
unsafe { ptr.write(42) };
let val = unsafe { ptr.read() };   // 正确

// UB：部分初始化
let mut buf = MaybeUninit::<[u8; 4]>::uninit();
let ptr = buf.as_mut_ptr() as *mut u8;
unsafe { ptr.write(1) };
// 仅第一个字节初始化；读取全部 4 个字节是 UB
let arr = unsafe { buf.assume_init() };  // UB
```

### 生命周期延长

```rust
// UB：返回局部变量的引用
fn bad<'a>() -> &'a u32 {
    let x = 42u32;
    unsafe { &*(&x as *const u32) }  // UB：返回后悬空
}
// Miri：指向 alloc 的指针悬空
```

## MIRIFLAGS 快速参考

```bash
# 开发（最宽松）
MIRIFLAGS="-Zmiri-disable-isolation" cargo +nightly miri test

# CI（严格）
MIRIFLAGS="-Zmiri-strict-provenance -Zmiri-check-number-validity" \
    cargo +nightly miri test

# 带随机调度的并发测试
MIRIFLAGS="-Zmiri-disable-isolation -Zmiri-seed=42 -Zmiri-num-cpus=4" \
    cargo +nightly miri test

# 忽略有意的泄漏（如全局对象）
MIRIFLAGS="-Zmiri-ignore-leaks -Zmiri-disable-isolation" \
    cargo +nightly miri test
```

## Miri 的限制

Miri 无法运行：
- 使用 Miri shim 不支持的 FFI/`extern "C"` 函数的代码
- 汇编（`asm!`）块
- Miri 未实现的平台特定系统调用
- 非常长时间运行的程序（解释器开销约 100×）

变通方案：
```rust
// 为 Miri 测试模拟 FFI 函数
#[cfg(not(miri))]
use real_ffi::dangerous_function;

#[cfg(miri)]
fn dangerous_function(x: u32) -> u32 {
    x  // Miri 的存根
}
```

## Rust 检查器对比

| 工具 | 检测内容 | 要求 | 开销 |
|------|---------|------|------|
| Miri | safe+unsafe Rust 中的 UB | nightly，纯 Rust | ~100× |
| ASan | 运行时内存错误 | nightly 用于 Rust 构建 | 2× |
| TSan | 运行时数据竞争 | nightly 用于 Rust 构建 | 5-15× |
| MSan | 运行时未初始化读取 | nightly，全量插桩 | 3× |
| UBSan | 整数 UB、空指针等 | nightly | <2× |
| `cargo check` | 类型、生命周期错误 | stable | 快 |
| Clippy | 常见错误模式 | stable | 快 |
