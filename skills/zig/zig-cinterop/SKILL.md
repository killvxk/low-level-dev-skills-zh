---
name: zig-cinterop
description: Zig C 互操作技能。适用场景：从 Zig 调用 C、从 C 调用 Zig、使用 @cImport 和 @cInclude、对 C 头文件运行 translate-c、定义 extern struct 和 packed struct、匹配 C ABI 类型，或构建混合 C/Zig 项目。触发条件：查询 @cImport、@cInclude、translate-c、extern struct、packed struct、Zig C ABI、从 Zig 调用 C、将 Zig 导出给 C，或 bindgen 等价物。
---

# Zig C 互操作

## 目的

指导代理使用 Zig 的 C 互操作能力：用 `@cImport`/`@cInclude` 调用 C、用 translate-c 检查头文件、用 `extern struct` 和 `packed struct` 定义 ABI 兼容类型、将 Zig 导出给 C 使用，以及使用 `zig cc` 进行混合 C/Zig 构建。

## 触发场景

- "如何从 Zig 调用 C 函数？"
- "如何使用 @cImport 和 @cInclude？"
- "如何将 Zig 函数导出给 C 调用？"
- "如何定义与 C 结构体匹配的结构体？"
- "translate-c 是做什么的？"
- "如何构建混合 C 和 Zig 的项目？"

## 工作流程

### 1. 使用 @cImport 从 Zig 调用 C

```zig
const c = @cImport({
    @cInclude("stdio.h");
    @cInclude("string.h");
    @cInclude("mylib.h");
    @cDefine("MY_FEATURE", "1");  // 等价于 -DMY_FEATURE=1
    @cUndef("SOME_MACRO");
});

pub fn main() void {
    _ = c.printf("Hello from C: %d\n", @as(c_int, 42));

    var buf: [256]u8 = undefined;
    _ = c.snprintf(&buf, buf.len, "formatted: %d", @as(c_int, 100));
}
```

在 `build.zig` 中：
```zig
exe.linkLibC();  // 使用 C 函数时必需
exe.addIncludePath(b.path("include/"));
```

### 2. translate-c——检查 C 头文件翻译结果

translate-c 将 C 头文件转换为 Zig 声明，让你能清楚地看到 Zig 如何理解 C API：

```bash
# 翻译头文件
zig translate-c /usr/include/stdio.h > stdio.zig

# 带宏定义和包含路径的翻译
zig translate-c -I include/ -DFEATURE=1 mylib.h > mylib.zig

# 翻译并检查特定类型
zig translate-c mylib.h | grep -A5 "struct MyStruct"
```

这是 Zig 版的 `bindgen`——用它来理解 Zig 生成的内容，然后在代码中直接使用 `@cImport`。

### 3. C 类型映射

| C 类型 | Zig 类型 |
|--------|----------|
| `int` | `c_int` |
| `unsigned int` | `c_uint` |
| `long` | `c_long` |
| `unsigned long` | `c_ulong` |
| `long long` | `c_longlong` |
| `size_t` | `usize` |
| `ssize_t` | `isize` |
| `char *` | `[*:0]u8`（以空字符结尾）|
| `const char *` | `[*:0]const u8` |
| `void *` | `*anyopaque` |
| `NULL` | `null` |
| `bool` | `bool`（C99）或 `c_int`（旧版）|
| `float` | `f32` |
| `double` | `f64` |

```zig
// 向 C 传递字符串
const str = "hello";
_ = c.puts(str);  // Zig 字符串字面量是 [*:0]const u8

// 动态字符串——需要空终止符
var buf: [64:0]u8 = undefined;
const len = std.fmt.bufPrint(buf[0..63], "hello {d}", .{42}) catch unreachable;
buf[len] = 0;
_ = c.puts(&buf);
```

### 4. extern struct——ABI 兼容结构体

使用 `extern struct` 精确匹配 C 结构体的内存布局：

```zig
// 匹配：struct Point { int x; int y; };
const Point = extern struct {
    x: c_int,
    y: c_int,
};

// 匹配：struct Header { uint32_t magic; uint16_t version; uint16_t flags; };
const Header = extern struct {
    magic: u32,
    version: u16,
    flags: u16,
};

// 与 C API 配合使用
var p = Point{ .x = 10, .y = 20 };
_ = c.draw_point(&p);
```

### 5. packed struct——位级别布局

```zig
// 匹配 C 位域：struct { uint8_t flags : 4; uint8_t type : 4; };
const Flags = packed struct(u8) {
    mode: u4,
    kind: u4,
};

// 用于线路协议的 packed struct
const IpHeader = packed struct(u32) {
    ihl: u4,
    version: u4,
    tos: u8,
    total_length: u16,
};

var h: IpHeader = @bitCast(@as(u32, raw_bytes));
```

### 6. 将 Zig 导出给 C

```zig
// 导出可从 C 调用的函数
export fn zig_add(a: c_int, b: c_int) c_int {
    return a + b;
}

// 导出时指定调用约定
pub fn my_func(x: u32) callconv(.C) u32 {
    return x * 2;
}

// 导出结构体（使用 extern struct 保证 C 布局）
export const VERSION: c_int = 42;
```

生成 C 头文件（手动或使用工具）：
```c
/* mylib.h */
#ifndef MYLIB_H
#define MYLIB_H
#include <stdint.h>

int zig_add(int a, int b);
uint32_t my_func(uint32_t x);
extern int VERSION;

#endif
```

### 7. 在 build.zig 中从 C 调用 Zig

```zig
// 将 Zig 构建为 C 兼容的静态库
const lib = b.addStaticLibrary(.{
    .name = "myzig",
    .root_source_file = b.path("src/lib.zig"),
    .target = target,
    .optimize = optimize,
});

// 使用该 Zig 库的 C 代码
const c_exe = b.addExecutable(.{
    .name = "c_consumer",
    .target = target,
    .optimize = optimize,
});
c_exe.addCSourceFile(.{
    .file = b.path("src/main.c"),
    .flags = &.{"-std=c11"},
});
c_exe.linkLibrary(lib);
c_exe.linkLibC();
b.installArtifact(c_exe);
```

### 8. 不透明类型与前向声明

```zig
// 前向声明的 C 结构体（不透明）
const FILE = opaque {};
extern fn fopen(path: [*:0]const u8, mode: [*:0]const u8) ?*FILE;
extern fn fclose(file: *FILE) c_int;
extern fn fprintf(file: *FILE, fmt: [*:0]const u8, ...) c_int;

// 不透明句柄模式
const MyHandle = opaque {};
extern fn lib_create() ?*MyHandle;
extern fn lib_destroy(h: *MyHandle) void;
```

### 9. 可变参数函数

```zig
// 通过 @cImport 直接使用可变参数 C 函数
const c = @cImport(@cInclude("stdio.h"));

// printf 通过 @cImport 可直接使用
_ = c.printf("value: %d\n", @as(c_int, 42));

// 对于自定义可变参数 C 函数，使用 extern 和 ...
extern fn my_log(level: c_int, fmt: [*:0]const u8, ...) void;
```

关于 translate-c 输出指南和 C ABI 类型参考，请参见 [references/translate-c-guide.md](references/translate-c-guide.md)。

## 相关技能

- 使用 `skills/zig/zig-compiler`——用于 `zig cc` C 编译和基本 Zig 构建
- 使用 `skills/zig/zig-build-system`——用于混合 C/Zig 项目的 `build.zig`
- 使用 `skills/binaries/elf-inspection`——验证符号导出和 ABI
- 使用 `skills/rust/rust-ffi`——与 Rust 的 C FFI 方法对比参考
