# Rust unsafe 模式参考

## unsafe 契约

每个 unsafe 块都有一个隐式契约：程序员声明所有安全不变量均已得到满足。请务必记录这些不变量：

```rust
// 始终用 Safety 注释记录
// # Safety
// - `ptr` 必须非空
// - `ptr` 必须对齐到 `align_of::<T>()`
// - `ptr` 必须指向 `len` 个已初始化的 `T` 类型值
// - 在返回的切片生命周期内，内存必须保持有效且不被修改
unsafe fn raw_slice<'a, T>(ptr: *const T, len: usize) -> &'a [T] {
    std::slice::from_raw_parts(ptr, len)
}
```

## 裸指针模式

### NonNull——非空裸指针包装器

```rust
use std::ptr::NonNull;

struct Node<T> {
    data: T,
    next: Option<NonNull<Node<T>>>,
}

// 创建 NonNull
let boxed = Box::new(42u32);
let nn: NonNull<u32> = NonNull::new(Box::into_raw(boxed)).unwrap();

// 解引用（unsafe）
let val = unsafe { nn.as_ref() };

// 转换回 Box（获取所有权，会触发 drop）
let boxed_again = unsafe { Box::from_raw(nn.as_ptr()) };
```

### 指针算术

```rust
let arr = [1u32, 2, 3, 4, 5];
let ptr = arr.as_ptr();

// 按计数偏移（wrapping_add 调用安全，解引用仍需 unsafe）
let p3 = ptr.wrapping_add(2);  // 即使越界也不产生 UB（但不要解引用）
let third = unsafe { *ptr.add(2) };  // add: 越界则 UB，即使不解引用也是

// 指针间距离
let end = unsafe { ptr.add(arr.len()) };
let count = unsafe { end.offset_from(ptr) };  // count == 5
```

### 不创建引用的读写操作

```rust
// ptr::read：拷贝 T，不绑定生命周期
let val: u32 = unsafe { std::ptr::read(ptr) };

// ptr::write：写入 T，不 drop 旧值
unsafe { std::ptr::write(mut_ptr, new_val) };

// ptr::copy：memcpy（对于不重叠的用 copy_nonoverlapping）
unsafe { std::ptr::copy_nonoverlapping(src, dst, count) };
unsafe { std::ptr::copy(src, dst, count) };  // 允许重叠

// ptr::drop_in_place：运行析构函数而不释放内存
unsafe { std::ptr::drop_in_place(ptr) };
```

## 安全抽象模式

### 基于不变量的安全性

```rust
pub struct AlignedBuffer {
    ptr: NonNull<u8>,
    len: usize,
    align: usize,
}

impl AlignedBuffer {
    pub fn new(len: usize, align: usize) -> Option<Self> {
        let layout = std::alloc::Layout::from_size_align(len, align).ok()?;
        // Safety: layout.size() > 0（由 from_size_align 检查）
        let ptr = unsafe { std::alloc::alloc(layout) };
        let ptr = NonNull::new(ptr)?;  // 空指针检查
        Some(Self { ptr, len, align })
    }

    pub fn as_slice(&self) -> &[u8] {
        // Safety: ptr 非空、对齐，并指向 len 个已初始化字节
        // 不变量由构造函数维护，且无 unsafe 修改
        unsafe { std::slice::from_raw_parts(self.ptr.as_ptr(), self.len) }
    }
}
```

### Pin 与自引用结构体

```rust
use std::pin::Pin;

// Pin 防止值被移动（自引用结构体和 async 所必需）
struct SelfRef {
    data: String,
    data_ref: *const String,  // 指向自身
}

impl SelfRef {
    fn new(s: String) -> Pin<Box<Self>> {
        let mut boxed = Box::pin(SelfRef { data: s, data_ref: std::ptr::null() });
        // Safety: 我们将 data_ref 设置为指向自身的 data 字段
        // Pin 保证 Box 不会被移动，因此 data_ref 始终有效
        let ptr = &boxed.data as *const String;
        unsafe { boxed.as_mut().get_unchecked_mut().data_ref = ptr; }
        boxed
    }
}
```

## transmute 安全性表

| 来源类型 | 目标类型 | 安全？ | 替代方案 |
|----------|----------|--------|----------|
| `u32` | `f32` | ✓（大小相同）| `f32::from_bits(u)` |
| `[u8; 4]` | `u32` | ✓ | `u32::from_ne_bytes(arr)` |
| `&T` | `*const T` | ✓ | `ptr as *const T` |
| `*mut T` | `*const T` | ✓ | `ptr as *const T` |
| `&'a T` | `&'b T`（更长）| ✗ | 重构生命周期 |
| `Box<T>` | `*mut T` | ✓ | `Box::into_raw(b)` |
| `u8` | `bool` | ✗ 除非为 0/1 | 对值进行匹配 |
| `u8` | `MyEnum` | ✗ 除非是有效标签 | `MyEnum::try_from(u)` |
| `i32` | `u32` | ✓ | `i as u32` |
| `Vec<T>` | `Vec<U>` | ✗ | 手动转换 |

## 使用 Miri 测试 unsafe 代码

```bash
# 在 Miri 下运行 unsafe 测试
cargo +nightly miri test

# 使用更严格的来源检查
MIRIFLAGS="-Zmiri-strict-provenance" cargo +nightly miri test

# 隔离特定测试
cargo +nightly miri test test_my_unsafe_fn
```

可测试 unsafe 的模式：
```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_raw_slice_roundtrip() {
        let data = vec![1u32, 2, 3, 4, 5];
        let slice = unsafe { raw_slice(data.as_ptr(), data.len()) };
        assert_eq!(slice, &[1, 2, 3, 4, 5]);
    }
}
```

## 使用 clippy 检查 unsafe 代码

```bash
# 运行所有 lint，包括 unsafe 相关
cargo clippy -- -W clippy::undocumented-unsafe-blocks \
               -W clippy::multiple-unsafe-ops-per-block \
               -W clippy::transmute-undefined-repr \
               -W clippy::ptr-as-ptr

# 在生产代码中拒绝未注释的 unsafe 块
#![deny(clippy::undocumented_unsafe_blocks)]
```

## 栈借用规则（Miri 模型）

1. 每次借用在借用栈上创建一个新的"标签"
2. `&mut T` 访问会将栈上其上方的所有借用弹出（使它们无效）
3. `&T` 访问只要共享引用在栈上就有效
4. 裸指针访问：访问时标签必须仍在栈上

违规示例：
```rust
let mut x = 5u32;
let raw = &mut x as *mut u32;
let shared = &x;         // 共享借用被压入栈
let _ = unsafe { *raw }; // 违规：raw 的 &mut 标签已被 &x 无效化
```
