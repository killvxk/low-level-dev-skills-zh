---
name: rust-unsafe
description: Rust unsafe 代码技能，用于系统编程。适用场景：编写或审查 unsafe Rust、了解哪些操作需要 unsafe、在 unsafe 代码之上实现安全抽象、审计 unsafe 块，或理解裸指针、transmute 和 extern。触发条件：查询 unsafe Rust、裸指针、transmute、unsafe 块、编写安全包装器、UnsafeCell、unsafe trait 实现或审计 unsafe 代码。
---

# Rust unsafe

## 目的

指导代理编写、审查和推理 unsafe Rust：哪些操作需要 `unsafe`、如何编写安全抽象、审计模式、常见陷阱，以及何时使用 `unsafe`。

## 触发场景

- "我什么时候需要在 Rust 中使用 unsafe？"
- "如何在 unsafe 代码上编写安全抽象？"
- "如何审计一个 unsafe 块？"
- "Rust 中裸指针的规则是什么？"
- "transmute 是什么，什么情况下使用它是安全的？"
- "如何正确实现 UnsafeCell？"

## 工作流程

### 1. unsafe 的五项超能力

`unsafe` 恰好赋予了五种在安全 Rust 中不可用的能力：

1. **解引用裸指针**（`*const T`、`*mut T`）
2. **调用 unsafe 函数**（包括 `extern "C"` 函数）
3. **访问或修改可变静态变量**
4. **实现 unsafe trait**（`Send`、`Sync`）
5. **访问联合体（union）的字段**

Rust 中的其他一切——包括内存分配、借用、闭包——即使在 `unsafe` 块内也遵循安全规则。

### 2. 裸指针

```rust
// 创建裸指针（安全——尚未解引用）
let x = 42u32;
let ptr: *const u32 = &x;
let mut_ptr: *mut u32 = &mut some_val as *mut u32;

// 空指针
let null: *const u32 = std::ptr::null();
let null_mut: *mut u32 = std::ptr::null_mut();

// 解引用（unsafe）
let val = unsafe { *ptr };

// 空指针检查
if !ptr.is_null() {
    let val = unsafe { *ptr };
}

// 偏移量计算（计算安全，解引用 unsafe）
let arr = [1u32, 2, 3, 4, 5];
let p = arr.as_ptr();
let third = unsafe { *p.add(2) };   // arr[2]
let also_third = unsafe { *p.offset(2) };

// 从裸指针构造切片
let slice: &[u32] = unsafe {
    std::slice::from_raw_parts(p, arr.len())
};
```

裸指针解引用的健全性规则：
- 指针必须非空
- 指针必须对 `T` 正确对齐
- 内存必须已为 `T` 初始化
- 不得违反别名规则（同一位置只能有一个 `&mut`）
- 内存必须在引用的整个生命周期内有效

### 3. unsafe 函数与 unsafe trait

```rust
// 声明 unsafe 函数（调用者必须遵守不变量）
/// # Safety
/// `ptr` 必须非空且对 `T` 正确对齐，并指向已初始化的数据。
/// 调用者必须确保同一位置不存在其他可变引用。
unsafe fn read_ptr<T>(ptr: *const T) -> T {
    ptr.read()  // ptr::read 是 unsafe 的
}

// 调用 unsafe 函数
let val = unsafe { read_ptr(some_ptr) };

// unsafe trait——实现者必须遵守安全不变量
unsafe trait MyUnsafeTrait {
    fn operation(&self);
}

// 实现 unsafe trait 本身也是 unsafe 的
unsafe impl MyUnsafeTrait for MyType {
    fn operation(&self) { /* 必须遵守 trait 的不变量 */ }
}

// Send 和 Sync
// Send：类型可以移动到另一个线程
// Sync：类型可以在线程间共享（&T 是 Send）
unsafe impl Send for MyType {}
unsafe impl Sync for MyType {}
```

### 4. unsafe 上的安全抽象

```rust
// 黄金法则：unsafe 块应该尽可能小、隔离，
// 并用维护不变量的安全 API 包装

pub struct MyVec<T> {
    ptr: *mut T,
    len: usize,
    cap: usize,
}

impl<T> MyVec<T> {
    pub fn new() -> Self {
        MyVec { ptr: std::ptr::NonNull::dangling().as_ptr(), len: 0, cap: 0 }
    }

    // 安全的公开 API
    pub fn get(&self, index: usize) -> Option<&T> {
        if index < self.len {
            // Safety: index < len 保证 ptr+index 在边界内且已初始化
            Some(unsafe { &*self.ptr.add(index) })
        } else {
            None
        }
    }

    // # Safety 注释记录不变量
    pub fn push(&mut self, val: T) {
        if self.len == self.cap {
            self.grow();
        }
        // Safety: grow() 后 len < cap，所以 ptr+len 在边界内
        unsafe { self.ptr.add(self.len).write(val) };
        self.len += 1;
    }
}

// 实现 Drop 以清理资源
impl<T> Drop for MyVec<T> {
    fn drop(&mut self) {
        // Safety: ptr 用此 layout 分配，且所有元素已初始化
        unsafe {
            std::ptr::drop_in_place(std::slice::from_raw_parts_mut(self.ptr, self.len));
            std::alloc::dealloc(self.ptr as *mut u8,
                std::alloc::Layout::array::<T>(self.cap).unwrap());
        }
    }
}
```

### 5. transmute

```rust
// transmute：将一种类型的位重新解释为另一种类型
// 两种类型必须具有相同的大小

// 安全用法：
let x: u32 = 0x3f800000;
let f: f32 = unsafe { std::mem::transmute(x) };  // 位 → 浮点数

// 转换切片指针（如果类型大小/对齐相同则健全）
let bytes: &[u8] = &[0x00, 0x00, 0x80, 0x3f];
let floats: &[f32] = unsafe {
    std::slice::from_raw_parts(bytes.as_ptr() as *const f32, 1)
};

// 尽量使用安全替代方案：
let f = f32::from_bits(x);         // 用于浮点位转换，而非 transmute
let n = u32::from_ne_bytes(bytes); // 用于字节数组转换，而非 transmute
```

transmute 常见陷阱：
- 大小不匹配（编译错误，但注意泛型类型）
- 创建无效的枚举值
- 创建生命周期错误的引用

### 6. UnsafeCell——内部可变性

```rust
use std::cell::UnsafeCell;

// UnsafeCell 是通过共享引用进行可变操作的唯一方式
struct MyCell<T> {
    value: UnsafeCell<T>,
}

impl<T: Copy> MyCell<T> {
    fn new(val: T) -> Self {
        MyCell { value: UnsafeCell::new(val) }
    }

    fn get(&self) -> T {
        // Safety: 单线程，无并发修改
        unsafe { *self.value.get() }
    }

    fn set(&self, val: T) {
        // Safety: 单线程，无未完成的引用
        unsafe { *self.value.get() = val }
    }
}
```

### 7. unsafe 审计清单

审查 `unsafe` 块时：

- [ ] 是否有 `// Safety:` 注释解释不变量？
- [ ] 裸指针是否非空？
- [ ] 裸指针是否对目标类型正确对齐？
- [ ] 内存是否已初始化？
- [ ] 引用的生命周期是否有效？
- [ ] 是否遵守了别名规则（无同时存在的 `&` 和 `&mut`）？
- [ ] 对于 `extern "C"`：C 不变量是否已记录并验证？
- [ ] 对于 `Send`/`Sync` 实现：线程安全性是否真正得到保证？
- [ ] unsafe 块是否尽可能小？
- [ ] 是否有针对 unsafe 代码的 Miri 测试？

### 8. 何时使用 unsafe

```
在使用 unsafe 之前，检查：
├── std 是否有安全 API？（Vec、Box、Arc——通常有）
├── 某个 crate 是否处理了这个问题？（memmap2、nix、windows-sys）
├── 能否通过重构来避免？
└── 性能提升是否经过测量且确实显著？

合理的使用场景：
├── FFI 调用 C 库（extern "C"）
├── OS 级别的 API（系统调用、mmap、ioctl）
├── 性能关键的数据结构（自定义分配器、SoA 布局）
├── 硬件访问（嵌入式、驱动程序）
└── 实现安全抽象（标准库本身就是如此）
```

关于 unsafe 模式和审计示例，请参见 [references/unsafe-patterns.md](references/unsafe-patterns.md)。

## 相关技能

- 使用 `skills/rust/rust-sanitizers-miri`——Miri 是测试 unsafe 代码的必备工具
- 使用 `skills/rust/rust-ffi`——用于 FFI 上下文中的 unsafe 模式
- 使用 `skills/rust/rust-debugging`——用于调试 unsafe 代码中的 panic
- 使用 `skills/low-level-programming/memory-model`——用于 unsafe 中的别名和内存排序
