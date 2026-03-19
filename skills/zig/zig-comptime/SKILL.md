---
name: zig-comptime
description: Zig comptime 技能，用于编译时求值和元编程。适用场景：使用 comptime 参数、comptime 类型、通过 anytype 实现泛型、用 @typeInfo 进行 comptime 反射，或实现替代 C++ 模板的元编程模式。触发条件：查询 Zig comptime、编译时求值、Zig 泛型、anytype、@typeInfo、comptime 类型或 Zig 元编程。
---

# Zig comptime

## 目的

指导代理使用 Zig 的 `comptime` 系统：编译时函数求值、comptime 类型参数、通过 `anytype` 实现泛型、用 `@typeInfo` 进行类型反射，以及替代 C++ 模板和宏的元编程模式。

## 触发场景

- "Zig 中的 comptime 是如何工作的？"
- "如何在 Zig 中编写泛型函数？"
- "如何使用 @typeInfo 进行反射？"
- "如何在 Zig 中于编译时生成代码？"
- "anytype 在 Zig 中是如何工作的？"
- "Zig 泛型与 C++ 模板相比如何？"

## 工作流程

### 1. comptime 基础

```zig
// comptime 关键字强制在编译时求值
const x: comptime_int = 42;         // comptime 整数（任意精度）
const y: comptime_float = 3.14159;  // comptime 浮点数（任意精度）

// comptime 块——在编译时运行
comptime {
    const val = fibonacci(20);       // 在编译时计算
    std.debug.assert(val == 6765);   // 编译时断言
}

// comptime 参数——调用者必须提供编译时已知的值
fn makeArray(comptime T: type, comptime n: usize) [n]T {
    return [_]T{0} ** n;             // 由 n 个 T 类型零值构成的数组
}

const arr = makeArray(f32, 8);      // [8]f32 在编译时计算
```

### 2. 使用 comptime 类型参数的泛型函数

```zig
const std = @import("std");

// 泛型 max 函数——T 必须是编译时已知的
fn max(comptime T: type, a: T, b: T) T {
    return if (a > b) a else b;
}

// 用法：T 从参数推断，或显式指定
const r1 = max(i32, 3, 7);          // 7
const r2 = max(f64, 2.5, 1.8);     // 2.5

// 泛型 Stack 数据结构
fn Stack(comptime T: type) type {
    return struct {
        items: []T,
        top: usize,
        allocator: std.mem.Allocator,

        const Self = @This();

        pub fn init(allocator: std.mem.Allocator) !Self {
            return Self{
                .items = try allocator.alloc(T, 64),
                .top = 0,
                .allocator = allocator,
            };
        }

        pub fn push(self: *Self, value: T) void {
            self.items[self.top] = value;
            self.top += 1;
        }

        pub fn pop(self: *Self) ?T {
            if (self.top == 0) return null;
            self.top -= 1;
            return self.items[self.top];
        }

        pub fn deinit(self: *Self) void {
            self.allocator.free(self.items);
        }
    };
}

// 用法：Stack(i32) 和 Stack(f64) 是不同的类型
var int_stack = try Stack(i32).init(allocator);
defer int_stack.deinit();
int_stack.push(42);
```

### 3. anytype——鸭子类型的 comptime 参数

`anytype` 接受任意类型，编译器在调用点推断类型：

```zig
// anytype：函数适用于任何具有 .len 字段的类型
fn printLength(thing: anytype) void {
    std.debug.print("Length: {}\n", .{thing.len});
}

printLength("hello");                // 字符串字面量——有效
printLength([_]u8{1, 2, 3});        // 数组——有效
printLength(std.ArrayList(u32){});   // ArrayList——有效

// 带 comptime 检查的 anytype，提供更好的错误信息
fn serialize(writer: anytype, value: anytype) !void {
    // 在 comptime 验证 writer 具有 write 方法
    if (!@hasDecl(@TypeOf(writer), "write")) {
        @compileError("writer must have a write method");
    }
    try writer.write(std.mem.asBytes(&value));
}

// 结构体方法中的 anytype（标准库中广泛使用）
pub fn format(
    self: MyType,
    comptime fmt: []const u8,
    options: std.fmt.FormatOptions,
    writer: anytype,    // 任意 writer：文件、缓冲区等
) !void {
    try writer.print("{} {}", .{self.x, self.y});
}
```

### 4. 用 @typeInfo 进行类型反射

`@typeInfo` 在 comptime 返回一个描述类型结构的标签联合体（tagged union）：

```zig
const std = @import("std");
const TypeInfo = std.builtin.Type;

fn printTypeInfo(comptime T: type) void {
    const info = @typeInfo(T);
    switch (info) {
        .Int => |i| std.debug.print("Int: {} bits, {s}\n",
            .{i.bits, @tagName(i.signedness)}),
        .Float => |f| std.debug.print("Float: {} bits\n", .{f.bits}),
        .Struct => |s| {
            std.debug.print("Struct with {} fields:\n", .{s.fields.len});
            inline for (s.fields) |field| {
                std.debug.print("  {s}: {}\n", .{field.name, field.type});
            }
        },
        .Enum => |e| {
            std.debug.print("Enum with {} values:\n", .{e.fields.len});
            inline for (e.fields) |field| {
                std.debug.print("  {s} = {}\n", .{field.name, field.value});
            }
        },
        .Optional => |o| std.debug.print("Optional({s})\n", .{@typeName(o.child)}),
        .Array => |a| std.debug.print("[{}]{s}\n", .{a.len, @typeName(a.child)}),
        else => std.debug.print("Other type: {s}\n", .{@typeName(T)}),
    }
}

// 在 comptime 使用
comptime { printTypeInfo(u32); }   // Int: 32 bits, unsigned
comptime { printTypeInfo(f64); }   // Float: 64 bits
```

### 5. 编译时代码生成模式

```zig
// 在 comptime 生成查找表
const sin_table = blk: {
    const N = 256;
    var table: [N]f32 = undefined;
    @setEvalBranchQuota(10000);     // 对于耗时的 comptime 求值，增加配额
    for (0..N) |i| {
        const angle = @as(f32, @floatFromInt(i)) * (2.0 * std.math.pi / N);
        table[i] = @sin(angle);
    }
    break :blk table;
};

// Comptime 字符串处理
fn upperCase(comptime s: []const u8) [s.len]u8 {
    var result: [s.len]u8 = undefined;
    for (s, 0..) |c, i| {
        result[i] = std.ascii.toUpper(c);
    }
    return result;
}
const HELLO = upperCase("hello");  // 在编译时计算

// 结构性类型：接受任何具有特定字段的结构体
fn area(shape: anytype) f64 {
    const T = @TypeOf(shape);
    if (@hasField(T, "width") and @hasField(T, "height")) {
        return @as(f64, shape.width) * @as(f64, shape.height);
    } else if (@hasField(T, "radius")) {
        return std.math.pi * @as(f64, shape.radius) * @as(f64, shape.radius);
    } else {
        @compileError("shape must have width+height or radius fields");
    }
}
```

### 6. comptime 与 C++ 模板对比

| 特性 | C++ 模板 | Zig comptime |
|------|---------|--------------|
| 语法 | `template<typename T>` | `fn foo(comptime T: type)` |
| 错误信息 | 晦涩的实例化堆栈 | 清晰，指向定义处 |
| 特化 | `template<> class Foo<int>` | `if (T == i32) { ... }` 配合 `inline if` |
| SFINAE | 复杂的 enable_if | `@hasDecl`、`@hasField`、`@compileError` |
| 可变参数 | `template<typename... Ts>` | `anytype`、元组、`inline for` |
| 编译时间 | 可能非常慢 | 明确，受 `@setEvalBranchQuota` 限制 |
| 值 | 需要 `constexpr` | 任何表达式都可以是 `comptime` |
| 宏 | 独立的 `#define` 系统 | comptime 函数替代了大多数宏 |

### 7. 常见 comptime 模式

```zig
// 模式：对不支持类型报编译错误
fn serializeInt(comptime T: type, value: T) []const u8 {
    if (@typeInfo(T) != .Int) {
        @compileError("serializeInt requires an integer type, got: " ++ @typeName(T));
    }
    // ...
}

// 模式：条件编译
const is_debug = @import("builtin").mode == .Debug;
if (comptime is_debug) {
    // 仅在 debug 构建中包含
    validateInvariant(self);
}

// 模式：对编译时已知切片使用 inline for
const fields = std.meta.fields(MyStruct);
inline for (fields) |field| {
    // field.name、field.type 在 comptime 可用
    std.debug.print("{s}\n", .{field.name});
}
```

## 相关技能

- 使用 `skills/zig/zig-testing`——用于 comptime 断言和 comptime 代码测试
- 使用 `skills/zig/zig-build-system`——用于基于 comptime 的 build.zig 配置
- 使用 `skills/compilers/cpp-templates`——用于 C++ 模板等价模式
