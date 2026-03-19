# translate-c 指南与 C ABI 类型参考

## 使用 translate-c

### 基本用法

```bash
# 翻译系统头文件
zig translate-c /usr/include/fcntl.h 2>/dev/null | head -100

# 带包含路径和宏定义的翻译
zig translate-c \
    -I /usr/include \
    -I ./vendor/mylib/include \
    -DLINUX \
    -D_GNU_SOURCE \
    ./vendor/mylib/include/mylib.h > mylib_translated.zig

# 跨平台翻译
zig translate-c \
    -target aarch64-linux-gnu \
    /usr/include/sys/socket.h > socket_arm.zig
```

### translate-c 的输出

给定 C 代码：
```c
typedef struct {
    int x;
    int y;
    float z;
} Vec3;

int process(Vec3 *v, size_t count, const char *name);

#define MAX_ITEMS 1024
```

translate-c 生成：
```zig
pub const Vec3 = extern struct {
    x: c_int = @import("std").mem.zeroes(c_int),
    y: c_int = @import("std").mem.zeroes(c_int),
    z: f32 = @import("std").mem.zeroes(f32),
};

pub extern fn process(v: ?*Vec3, count: usize, name: ?[*:0]const u8) c_int;

pub const MAX_ITEMS = @as(c_int, 1024);
```

### 工作流：translate-c → @cImport

1. 运行 `translate-c` 查看 Zig 对 C API 的解释
2. 识别类型映射、函数签名、指针可空性
3. 在实际代码中使用 `@cImport`（自动处理翻译）
4. 仅将翻译输出用作手动参考，而非源代码

## C ABI 类型映射参考

### 整数类型

| C 类型 | Zig 内建类型 | 说明 |
|--------|------------|------|
| `char` | `u8` / `i8` | 符号由实现定义 |
| `signed char` | `i8` | 始终有符号 |
| `unsigned char` | `u8` | 始终无符号 |
| `short` | `c_short` | 平台相关大小 |
| `unsigned short` | `c_ushort` | |
| `int` | `c_int` | 通常为 32 位 |
| `unsigned int` | `c_uint` | |
| `long` | `c_long` | Windows 上为 32 位，Linux/macOS 上为 64 位 |
| `unsigned long` | `c_ulong` | |
| `long long` | `c_longlong` | 64 位 |
| `unsigned long long` | `c_ulonglong` | |
| `size_t` | `usize` | |
| `ssize_t` | `isize` | |
| `ptrdiff_t` | `isize` | |
| `intptr_t` | `isize` | |
| `uintptr_t` | `usize` | |
| `int8_t` | `i8` | |
| `uint8_t` | `u8` | |
| `int16_t` | `i16` | |
| `uint16_t` | `u16` | |
| `int32_t` | `i32` | |
| `uint32_t` | `u32` | |
| `int64_t` | `i64` | |
| `uint64_t` | `u64` | |

### 指针类型

| C 类型 | Zig 类型 |
|--------|----------|
| `void *` | `*anyopaque` |
| `const void *` | `*const anyopaque` |
| `char *`（以空字符结尾）| `[*:0]u8` |
| `const char *`（以空字符结尾）| `[*:0]const u8` |
| `char *`（已知长度）| `[*]u8` 或 `[]u8` |
| `T *`（可空）| `?*T` |
| `T *`（非空）| `*T` |
| `T **` | `*?*T` 或 `**T` |
| `void (*fn)(int)` | `*const fn (c_int) callconv(.C) void` |

### 枚举类型

```c
// C 枚举
typedef enum {
    STATUS_OK = 0,
    STATUS_ERR = 1,
    STATUS_BUSY = 2,
} Status;
```

```zig
// 带 C ABI 的 Zig 等价写法
const Status = enum(c_int) {
    ok = 0,
    err = 1,
    busy = 2,
};
```

## 常见模式

### 回调函数（函数指针）

```c
// 带回调的 C API
typedef void (*callback_t)(void *ctx, int event);
void register_callback(callback_t cb, void *ctx);
```

```zig
const c = @cImport(@cInclude("mylib.h"));

fn my_callback(ctx: ?*anyopaque, event: c_int) callconv(.C) void {
    const self = @as(*MyType, @ptrCast(@alignCast(ctx)));
    self.handle(event);
}

// 注册
c.register_callback(my_callback, @ptrCast(my_obj));
```

### 错误处理（C errno 模式）

```zig
const c = @cImport({
    @cInclude("errno.h");
    @cInclude("string.h");
});

fn open_file(path: [*:0]const u8) !void {
    const fd = c.open(path, c.O_RDONLY);
    if (fd < 0) {
        const err = c.__errno_location().*;  // Linux
        const msg = c.strerror(err);
        std.log.err("open failed: {s}", .{msg});
        return error.OpenFailed;
    }
    defer _ = c.close(fd);
}
```

### 使用 C 分配器管理内存

```zig
const c = @cImport({
    @cInclude("stdlib.h");
    @cInclude("string.h");
});

// 分配 C 内存（必须用 c.free 释放）
const buf = c.malloc(1024) orelse return error.OutOfMemory;
defer c.free(buf);

const typed: [*]u8 = @ptrCast(buf);

// 通过 std.heap.c_allocator 将 Zig 分配器用作 C 分配器
const allocator = std.heap.c_allocator;
const data = try allocator.alloc(u8, 1024);
defer allocator.free(data);
```

## 空指针安全性

Zig 的指针模型强制进行显式空指针处理：

```zig
// C：char *result = get_name(id);  // 可能返回 NULL
// Zig：?[*:0]const u8

const result: ?[*:0]const u8 = c.get_name(id);
if (result) |name| {
    std.debug.print("name: {s}\n", .{name});
} else {
    std.debug.print("not found\n", .{});
}

// 或使用 orelse
const name = c.get_name(id) orelse {
    return error.NotFound;
};
```
