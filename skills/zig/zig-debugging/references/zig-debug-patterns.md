# Zig 调试模式参考

## 自定义 Panic 处理器

```zig
// 在根文件（src/main.zig）中自定义 panic 处理器
pub fn panic(msg: []const u8, error_return_trace: ?*std.builtin.StackTrace, ret_addr: ?usize) noreturn {
    _ = ret_addr;
    std.debug.print("\n=== PANIC ===\n{s}\n", .{msg});
    if (error_return_trace) |trace| {
        std.debug.dumpStackTrace(trace.*);
    }
    std.debug.dumpCurrentStackTrace(null);
    std.process.exit(1);
}
```

## 栈跟踪工具

```zig
// 打印当前栈跟踪
std.debug.dumpCurrentStackTrace(null);

// 捕获栈跟踪
var addresses: [32]usize = undefined;
var trace = std.builtin.StackTrace{
    .instruction_addresses = &addresses,
    .index = 0,
};
std.debug.captureStackTrace(null, &trace);
// 稍后：
std.debug.dumpStackTrace(trace);

// 在 comptime 打印源码位置
const location = @src();
std.debug.print("{s}:{d}\n", .{ location.file, location.line });
```

## std.debug.print 的格式说明符

```zig
// {}：默认格式
// {d}：十进制整数
// {x}：十六进制（小写）
// {X}：十六进制（大写）
// {o}：八进制
// {b}：二进制
// {e}：浮点科学计数法
// {f}：浮点定点表示
// {s}：字符串/切片
// {c}：字符（u8 作为字符）
// {u}：Unicode 码点
// {any}：任意类型（使用 std 格式）
// {*}：指针地址

const val: u32 = 255;
std.debug.print("{d} {x} {b} {o}\n", .{val, val, val, val});
// → 255 ff 11111111 377

// 结构体格式化
const Point = struct { x: f32, y: f32 };
const p = Point{ .x = 1.5, .y = 2.7 };
std.debug.print("{}\n", .{p});
// → main.Point{ .x = 1.5e+00, .y = 2.7e+00 }

// 指针
const ptr: *const u32 = &val;
std.debug.print("{*}\n", .{ptr});
// → *const u32@0x7fff...
```

## 编译时调试

```zig
// 在编译时用 @compileLog 打印
fn fibonacci(comptime n: u32) u32 {
    @compileLog("computing fibonacci for n =", n);
    if (n <= 1) return n;
    return fibonacci(n - 1) + fibonacci(n - 2);
}

// 在编译时检查类型
const T = u32;
@compileLog(@typeName(T));           // → "u32"
@compileLog(@typeInfo(T));           // → TypeInfo 联合体
@compileLog(@sizeOf(T));             // → 4
@compileLog(@alignOf(T));            // → 4
@compileLog(@bitSizeOf(T));          // → 32
```

## Zig 类型的 GDB 命令

```gdb
# 打印 Zig 切片
(gdb) p my_slice
# 显示：{ptr = 0x..., len = 5}

# 检查切片元素
(gdb) p *my_slice.ptr@my_slice.len

# 打印 Zig 可空类型
(gdb) p my_optional

# 打印错误联合体
(gdb) p my_error_union

# Zig 栈帧显示经过 Zig 修饰的名称
# 使用以下命令解修饰：
(gdb) set print demangle on
(gdb) set demangle-style auto
```

## 内存调试

```zig
// 使用 GeneralPurposeAllocator 检测内存泄漏
var gpa = std.heap.GeneralPurposeAllocator(.{}){};
defer {
    const leaked = gpa.deinit();
    if (leaked == .leak) std.debug.print("Memory leaked!\n", .{});
}
const allocator = gpa.allocator();

// 调试分配失败
var gpa = std.heap.GeneralPurposeAllocator(.{
    .safety = true,           // 检查使用后释放
    .never_unmap = true,      // 保持内存映射（更快检测 UAF）
    .retain_metadata = true,  // 保留已释放块的元数据
}){};
```

## 测试与调试断言

```zig
const testing = std.testing;

// 在测试中
try testing.expect(x == 42);
try testing.expectEqual(@as(u32, 42), x);
try testing.expectEqualStrings("hello", result);
try testing.expectError(error.NotFound, fallible_fn());

// 调试断言（仅在 Debug/ReleaseSafe 中）
std.debug.assert(x > 0);  // 为 false 时 panic

// 带消息的自定义断言
if (x <= 0) {
    std.debug.panic("Expected positive x, got {d}", .{x});
}
```

## Zig 特定的 GDB 断点

```gdb
# 在任何 Zig panic 处设置断点
(gdb) break __zig_panic_start

# 通过模式匹配为特定 panic 源设置断点
(gdb) rbreak zig.*panic

# 监视切片越界
(gdb) watch -l array_var.len

# 捕获 GPA 中的分配失败
(gdb) break std.heap.GeneralPurposeAllocator.alloc
```
