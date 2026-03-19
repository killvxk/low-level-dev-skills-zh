---
name: rust-no-std
description: Rust no_std 嵌入式与裸机开发技能。适用场景：编写 #![no_std] crate、理解 core 与 std 的区别、使用带自定义分配器的 alloc crate、为嵌入式实现 panic 处理器，或在宿主机上测试 no_std crate。触发条件：查询 no_std Rust、#![no_std]、core crate、alloc crate、Rust 中的自定义分配器、嵌入式 panic 处理器，或在宿主机上测试 no_std。
---

# Rust no_std

## 目的

引导 agent 进行 `#![no_std]` Rust 开发：`core` 和 `alloc` 相比 `std` 提供了什么、实现自定义全局分配器、嵌入式目标的 panic 处理器选择，以及在宿主机上测试 `no_std` crate 的策略。

## 触发场景

- "如何编写 #![no_std] Rust crate？"
- "Rust 中 core、alloc 和 std 有什么区别？"
- "如何在 no_std 环境中使用 Vec 和 String？"
- "如何在 Rust 中实现全局分配器？"
- "如何在 no_std Rust 中处理 panic？"
- "如何在没有硬件的情况下测试 no_std crate？"

## 工作流程

### 1. no_std crate 结构

```rust
// src/lib.rs
#![no_std]

// core 始终可用（无需操作系统）
use core::fmt;
use core::mem;
use core::slice;

// alloc：堆集合——需要全局分配器
#[cfg(feature = "alloc")]
extern crate alloc;
#[cfg(feature = "alloc")]
use alloc::{vec::Vec, string::String, boxed::Box, format};

pub fn add(a: u32, b: u32) -> u32 {
    a + b
}
```

```toml
# Cargo.toml
[features]
default = []
alloc = []       # 选择性加入堆分配

[dependencies]
# 仅使用兼容 no_std 的依赖
```

### 2. core 与 alloc 与 std 的对比

| Crate | 需要操作系统 | 需要堆 | 提供内容 |
|-------|------------|--------|---------|
| `core` | 否 | 否 | 基本类型、trait、iter、fmt、mem、ptr、slice、option、result |
| `alloc` | 否 | 是（分配器） | Vec、String、Box、Arc、Rc、HashMap（需要全局分配器） |
| `std` | 是 | 是 | core + alloc 的全部 + 操作系统 API（线程、文件、套接字、环境） |

`std` 重新导出 `core` 和 `alloc` 中的所有内容，因此在 `std` 可用时，`use std::fmt` 和 `use core::fmt` 是等效的。

仅在 `core` 中可用的内容（无堆、无操作系统）：
```rust
// 以下内容在 no_std 中可用：
core::fmt::Write           // write! 宏的 trait
core::iter                 // 迭代器
core::ops                  // 运算符（+、-、*、Deref 等）
core::option::Option
core::result::Result
core::mem::{size_of, align_of, swap, replace}
core::ptr::{read, write, null, NonNull}
core::slice, core::str
core::sync::atomic         // 原子类型
core::cell::{Cell, UnsafeCell, RefCell}
core::cmp, core::convert, core::clone, core::default
core::num                  // 数值转换
core::panic::PanicInfo     // 用于 panic 处理器
```

### 3. 自定义全局分配器

要在 `no_std` 中使用 `alloc` crate，需要提供全局分配器：

```rust
// src/allocator.rs — 使用 linked_list_allocator 的嵌入式分配器
use linked_list_allocator::LockedHeap;

#[global_allocator]
static ALLOCATOR: LockedHeap = LockedHeap::empty();

pub fn init_heap(heap_start: usize, heap_size: usize) {
    unsafe {
        ALLOCATOR.lock().init(heap_start as *mut u8, heap_size);
    }
}
```

```toml
[dependencies]
linked-list-allocator = { version = "0.10", default-features = false }
```

```rust
// src/main.rs（裸机）
#![no_std]
#![no_main]

extern crate alloc;
use alloc::vec::Vec;

mod allocator;

// 在初始化代码中（BSS/data 初始化后）：
allocator::init_heap(0x20010000, 0x10000);  // 在 RAM+64KB 处放置 64KB 堆

// 现在 alloc 类型可以使用了：
let mut v: Vec<u32> = Vec::new();
v.push(42);
```

常见嵌入式分配器 crate：
- `linked-list-allocator`：通用，支持 `no_std`
- `buddy-alloc`：2 的幂次伙伴系统
- `dlmalloc`：Doug Lea 的 malloc 移植版
- `talc`：快速，适合嵌入式

### 4. Panic 处理器

在 `no_std` 中，你必须提供 panic 处理器——Rust 要求有一个：

```rust
// 选项 1：panic 时停机（最简单，适合生产）
use core::panic::PanicInfo;

#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    loop {}  // 永远自旋
}

// 选项 2：通过 defmt 打印 panic 信息（带调试探针的嵌入式）
#[panic_handler]
fn panic(info: &PanicInfo) -> ! {
    defmt::error!("{}", defmt::Display2Format(info));
    cortex_m::asm::udf();  // 未定义指令 → 硬错误
}

// 选项 3：使用 panic crate（在 Cargo.toml 中）
// panic-halt = "0.2"    — 自旋循环
// panic-reset = "0.1.1" — 重置 MCU
// panic-probe = "0.3"   — defmt + probe-rs
```

### 5. 编写可移植的 no_std 库

设计你的库使其在有无 `alloc` 的情况下都能工作：

```rust
#![no_std]
#[cfg(feature = "alloc")]
extern crate alloc;

pub struct Parser<'a> {
    data: &'a [u8],         // 借用切片：无需分配
    pos: usize,
}

impl<'a> Parser<'a> {
    pub fn new(data: &'a [u8]) -> Self {
        Parser { data, pos: 0 }
    }

    // 核心 API：返回借用数据，无分配
    pub fn next_token(&mut self) -> Option<&'a [u8]> { /* ... */ None }

    // Alloc API：仅在启用 alloc feature 时可用
    #[cfg(feature = "alloc")]
    pub fn collect_all(&mut self) -> alloc::vec::Vec<&'a [u8]> {
        let mut tokens = alloc::vec::Vec::new();
        while let Some(tok) = self.next_token() {
            tokens.push(tok);
        }
        tokens
    }
}
```

### 6. 在宿主机上测试 no_std

```toml
# Cargo.toml
[dev-dependencies]
std = []   # 仅在测试中允许 std（通过 cfg）

[features]
std = []
```

```rust
// lib.rs
#![cfg_attr(not(test), no_std)]  // 测试期间外均为 no_std
// 测试正常编译（有 std）——只有库代码是 no_std
```

或使用独立的测试框架：

```bash
# 针对宿主机运行测试（测试框架可用 std）
cargo test --target x86_64-unknown-linux-gnu

# 使用实际嵌入式目标通过 QEMU 测试
cargo test --target thumbv7em-none-eabihf  # 失败：裸机无测试运行器

# 解决方案：使用 defmt-test 或 probe-run 进行目标上测试
# 或：在宿主机上进行架构无关的纯逻辑测试
```

```bash
# 无需硬件检查 no_std 合规性
cargo check --target thumbv7em-none-eabihf
cargo build --target thumbv7em-none-eabihf
```

## 相关技能

- 使用 `skills/embedded/embedded-rust` 了解带 no_std 的 probe-rs、defmt 和 RTIC
- 使用 `skills/rust/rust-cross` 了解交叉编译目标设置
- 使用 `skills/rust/rust-unsafe` 了解分配器实现中所需的 unsafe 模式
- 使用 `skills/embedded/linker-scripts` 了解裸机目标中的堆区域放置
