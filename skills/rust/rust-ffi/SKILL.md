---
name: rust-ffi
description: Rust FFI（外部函数接口）与 C 互操作技能。适用场景：从 Rust 调用 C 库、使用 bindgen 生成 Rust 绑定、使用 cbindgen 将 Rust 函数导出到 C、为 unsafe FFI 编写安全包装器，或链接系统和厂商库。触发条件：查询 bindgen、cbindgen、extern "C"、unsafe FFI、Rust C 绑定、从 Rust 链接 C，或 sys crate。
---

# Rust FFI

## 目的

引导 agent 使用 Rust 的外部函数接口（Foreign Function Interface）：使用 bindgen 从 Rust 调用 C、使用 cbindgen 将 Rust 导出到 C、编写安全包装器、通过 `build.rs` 链接库，以及构建 sys crate。

## 触发场景

- "如何从 Rust 调用 C 库？"
- "如何使用 bindgen 生成 Rust 绑定？"
- "如何将 Rust 函数导出供 C 调用？"
- "如何为 unsafe C API 编写安全包装器？"
- "如何在 Rust 中链接系统库？"
- "什么是 sys crate，如何构建？"

## 工作流程

### 1. 不使用 bindgen 调用 C（手动声明）

```rust
// 手动声明外部 C 函数
use std::ffi::{c_int, c_char, c_void, CStr, CString};

extern "C" {
    fn strlen(s: *const c_char) -> usize;
    fn malloc(size: usize) -> *mut c_void;
    fn free(ptr: *mut c_void);
    fn my_lib_init(config: *const c_char) -> c_int;
    fn my_lib_process(handle: *mut c_void, data: *const u8, len: usize) -> c_int;
    fn my_lib_cleanup(handle: *mut c_void);
}

// 安全地调用 unsafe C 函数
fn init(config: &str) -> Result<*mut c_void, Error> {
    let c_config = CString::new(config)?;
    let result = unsafe { my_lib_init(c_config.as_ptr()) };
    if result != 0 {
        return Err(Error::InitFailed(result));
    }
    // 返回 handle...
    todo!()
}
```

### 2. 使用 bindgen 自动生成绑定

```toml
# Cargo.toml
[build-dependencies]
bindgen = "0.70"
```

```rust
// build.rs
use std::path::PathBuf;

fn main() {
    println!("cargo:rerun-if-changed=wrapper.h");
    println!("cargo:rustc-link-lib=mylib");
    println!("cargo:rustc-link-search=/usr/local/lib");

    let bindings = bindgen::Builder::default()
        .header("wrapper.h")
        .clang_arg("-I/usr/local/include")
        .clang_arg("-DMYLIB_VERSION=2")
        // 只为此库生成绑定（不含系统头文件）
        .allowlist_function("mylib_.*")
        .allowlist_type("MyLib.*")
        .allowlist_var("MYLIB_.*")
        // 为结构体派生常用 trait
        .derive_debug(true)
        .derive_default(true)
        // 屏蔽有问题的类型
        .blocklist_type("__va_list_tag")
        .generate()
        .expect("Unable to generate bindings");

    let out_path = PathBuf::from(std::env::var("OUT_DIR").unwrap());
    bindings
        .write_to_file(out_path.join("bindings.rs"))
        .expect("Couldn't write bindings!");
}
```

```rust
// src/lib.rs — 包含生成的绑定
#![allow(non_upper_case_globals)]
#![allow(non_camel_case_types)]
#![allow(non_snake_case)]

include!(concat!(env!("OUT_DIR"), "/bindings.rs"));
```

### 3. sys crate 模式

结构：
```
mylib-sys/
├── Cargo.toml
├── build.rs        # 链接库
├── wrapper.h       # 需要转译的 C 头文件
└── src/
    └── lib.rs      # 包含生成的绑定

mylib/             # 安全包装器
├── Cargo.toml
└── src/
    └── lib.rs
```

```toml
# mylib-sys/Cargo.toml
[package]
name = "mylib-sys"
version = "0.1.0"
links = "mylib"          # 告知 Cargo 此 crate 链接 libmylib

[build-dependencies]
bindgen = "0.70"
pkg-config = "0.3"       # 用于系统库检测
```

```rust
// mylib-sys/build.rs
fn main() {
    // 优先尝试 pkg-config
    if let Ok(lib) = pkg_config::probe_library("mylib") {
        for path in lib.include_paths {
            println!("cargo:include={}", path.display());
        }
        return;
    }

    // 回退：从 vendored 源码编译
    cc::Build::new()
        .file("vendor/mylib/src/mylib.c")
        .include("vendor/mylib/include")
        .compile("mylib");

    println!("cargo:rerun-if-changed=vendor/mylib/src/mylib.c");
}
```

### 4. 编写安全包装器

```rust
// mylib/src/lib.rs
use mylib_sys as ffi;
use std::ffi::{CStr, CString};

pub struct MyLib {
    handle: *mut ffi::mylib_t,
}

// 安全性：handle 不跨线程共享
unsafe impl Send for MyLib {}
unsafe impl Sync for MyLib {}

impl MyLib {
    pub fn new(config: &str) -> Result<Self, Error> {
        let c_config = CString::new(config).map_err(|_| Error::InvalidConfig)?;
        let handle = unsafe { ffi::mylib_create(c_config.as_ptr()) };
        if handle.is_null() {
            return Err(Error::InitFailed);
        }
        Ok(Self { handle })
    }

    pub fn process(&mut self, data: &[u8]) -> Result<usize, Error> {
        let result = unsafe {
            ffi::mylib_process(self.handle, data.as_ptr(), data.len())
        };
        if result < 0 {
            return Err(Error::ProcessFailed(result));
        }
        Ok(result as usize)
    }
}

impl Drop for MyLib {
    fn drop(&mut self) {
        unsafe { ffi::mylib_destroy(self.handle) };
    }
}
```

### 5. 使用 cbindgen 将 Rust 导出到 C

```toml
# Cargo.toml
[build-dependencies]
cbindgen = "0.27"
```

```rust
// src/lib.rs — 导出的 Rust API
#[no_mangle]
pub extern "C" fn mylib_create(config: *const std::ffi::c_char) -> *mut MyLib {
    // ...
    Box::into_raw(Box::new(instance))
}

#[no_mangle]
pub extern "C" fn mylib_destroy(ptr: *mut MyLib) {
    if !ptr.is_null() {
        unsafe { drop(Box::from_raw(ptr)) };
    }
}

#[no_mangle]
pub extern "C" fn mylib_process(
    ptr: *mut MyLib,
    data: *const u8,
    len: usize,
) -> std::ffi::c_int {
    let lib = unsafe { &mut *ptr };
    match lib.process(unsafe { std::slice::from_raw_parts(data, len) }) {
        Ok(n) => n as std::ffi::c_int,
        Err(_) => -1,
    }
}
```

```rust
// build.rs
fn main() {
    let crate_dir = std::env::var("CARGO_MANIFEST_DIR").unwrap();
    cbindgen::Builder::new()
        .with_crate(crate_dir)
        .with_language(cbindgen::Language::C)
        .generate()
        .expect("Unable to generate C bindings")
        .write_to_file("include/mylib.h");
}
```

### 6. 在 build.rs 中链接库

```rust
// build.rs — 常见模式
fn main() {
    // 静态库
    println!("cargo:rustc-link-lib=static=mylib");
    println!("cargo:rustc-link-search=native=/path/to/lib");

    // 动态库
    println!("cargo:rustc-link-lib=dylib=mylib");

    // Framework（macOS）
    println!("cargo:rustc-link-lib=framework=CoreFoundation");

    // 使用 cc crate 构建 C 源码
    cc::Build::new()
        .file("src/helper.c")
        .flag("-std=c11")
        .compile("helper");
}
```

bindgen 和 cbindgen 的配置详情，见 [references/bindgen-cbindgen.md](references/bindgen-cbindgen.md)。

## 相关技能

- 使用 `skills/rust/rustc-basics` 了解影响 FFI 构建的 RUSTFLAGS
- 使用 `skills/rust/cargo-workflows` 了解 build.rs 集成和 sys crate 布局
- 使用 `skills/zig/zig-cinterop` 了解 Zig 的等效 C 互操作方式
- 使用 `skills/binaries/dynamic-linking` 了解动态库链接详情
