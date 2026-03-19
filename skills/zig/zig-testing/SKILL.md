---
name: zig-testing
description: Zig 测试技能，用于编写和运行测试。适用场景：使用 zig build test、编写 comptime 测试、使用测试过滤器、使用测试分配器检测内存泄漏，或使用 Zig 内置的模糊测试（0.14+）。触发条件：查询 Zig 测试、zig test、zig build test、comptime 测试、测试分配器、Zig 模糊测试或检测 Zig 测试中的内存泄漏。
---

# Zig 测试

## 目的

指导代理使用 Zig 的测试系统：`zig build test` 和 `zig test`、comptime 测试模式、测试过滤器、用于泄漏检测的测试分配器，以及 Zig 0.14 中引入的内置模糊测试。

## 触发场景

- "如何在 Zig 中编写和运行测试？"
- "如何过滤要运行的 Zig 测试？"
- "如何在 Zig 测试中检测内存泄漏？"
- "如何在 Zig 中编写 comptime 测试？"
- "如何使用 Zig 的内置模糊测试？"
- "如何测试 Zig 库？"

## 工作流程

### 1. 编写和运行测试

```zig
// src/math.zig
const std = @import("std");
const testing = std.testing;

pub fn add(a: i32, b: i32) i32 {
    return a + b;
}

pub fn divide(a: f64, b: f64) !f64 {
    if (b == 0.0) return error.DivisionByZero;
    return a / b;
}

// 测试可以和被测代码在同一文件，也可以在专用测试文件中
test "add: basic addition" {
    try testing.expectEqual(@as(i32, 5), add(2, 3));
    try testing.expectEqual(@as(i32, -1), add(2, -3));
}

test "add: identity" {
    try testing.expectEqual(@as(i32, 42), add(42, 0));
}

test "divide: normal case" {
    const result = try divide(10.0, 2.0);
    try testing.expectApproxEqAbs(result, 5.0, 1e-9);
}

test "divide: by zero returns error" {
    try testing.expectError(error.DivisionByZero, divide(1.0, 0.0));
}
```

```bash
# 运行单个文件中的所有测试
zig test src/math.zig

# 通过构建系统运行所有测试
zig build test

# 详细输出
zig build test -- --verbose

# 按名称运行特定测试（子字符串匹配）
zig build test -- --test-filter "add"
```

### 2. build.zig 测试配置

```zig
// build.zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    // 单元测试步骤
    const unit_tests = b.addTest(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });

    const run_unit_tests = b.addRunArtifact(unit_tests);

    // 集成测试（独立可执行文件）
    const integration_tests = b.addTest(.{
        .root_source_file = b.path("tests/integration.zig"),
        .target = target,
        .optimize = optimize,
    });
    const run_integration = b.addRunArtifact(integration_tests);

    // `zig build test` 同时运行两者
    const test_step = b.step("test", "Run all tests");
    test_step.dependOn(&run_unit_tests.step);
    test_step.dependOn(&run_integration.step);

    // `zig build test-unit` 仅运行单元测试
    const unit_step = b.step("test-unit", "Run unit tests");
    unit_step.dependOn(&run_unit_tests.step);
}
```

### 3. 测试分配器——泄漏检测

`std.testing.allocator` 在测试模式下包装一个 `GeneralPurposeAllocator`，并在每个测试结束时报告泄漏：

```zig
const std = @import("std");
const testing = std.testing;

test "ArrayList: no leaks" {
    // testing.allocator 检测泄漏并报告
    var list = std.ArrayList(u32).init(testing.allocator);
    defer list.deinit();   // 必须 defer 以归还内存

    try list.append(1);
    try list.append(2);
    try list.append(3);

    try testing.expectEqual(@as(usize, 3), list.items.len);
    // 如果忘记 defer list.deinit()，测试会报告泄漏
}

test "custom allocation" {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer {
        const leaked = gpa.deinit();
        // .ok 表示无泄漏；.leak 表示内存未被释放
        testing.expect(leaked == .ok) catch @panic("memory leaked!");
    }
    const allocator = gpa.allocator();

    const buf = try allocator.alloc(u8, 1024);
    defer allocator.free(buf);  // 忘记则泄漏
}
```

### 4. 测试断言

```zig
const testing = std.testing;

// 相等性
try testing.expectEqual(expected, actual);
try testing.expectEqualStrings("hello", result_str);
try testing.expectEqualSlices(u8, expected_slice, actual_slice);

// 近似相等（用于浮点数）
try testing.expectApproxEqAbs(expected, actual, tolerance);
try testing.expectApproxEqRel(expected, actual, tolerance);

// 错误
try testing.expectError(error.MyError, might_fail());
try testing.expect(condition);    // 基本布尔断言

// 比较
try testing.expect(a < b);
try testing.expectStringStartsWith(str, "prefix");
try testing.expectStringEndsWith(str, "suffix");
```

### 5. Comptime 测试

Zig 可以在 comptime 运行测试——对编译时常量和类型级别检查非常有用：

```zig
const std = @import("std");
const testing = std.testing;

// 测试 comptime 函数
fn isPowerOfTwo(n: comptime_int) bool {
    return n > 0 and (n & (n - 1)) == 0;
}

// Comptime 断言（为 false 时报编译错误）
comptime {
    std.debug.assert(isPowerOfTwo(16));
    std.debug.assert(!isPowerOfTwo(15));
    std.debug.assert(isPowerOfTwo(1024));
}

// 使用 comptime 已知值的测试（在测试模式下于 comptime 运行）
test "isPowerOfTwo: comptime" {
    comptime {
        try testing.expect(isPowerOfTwo(8));
        try testing.expect(!isPowerOfTwo(7));
    }
}

// 类型级别测试
test "type properties" {
    // 在 comptime 验证对齐和大小
    comptime {
        try testing.expectEqual(8, @alignOf(u64));
        try testing.expectEqual(4, @sizeOf(u32));
        try testing.expectEqual(true, @typeInfo(u8).Int.signedness == .unsigned);
    }
}
```

### 6. 模糊测试（Zig 0.14+）

Zig 0.14 引入了内置的模糊测试器，使用覆盖率引导的模糊测试：

```zig
// fuzz_target.zig
const std = @import("std");

// 模糊测试入口点：接收任意字节
export fn fuzz(input: []const u8) void {
    // 用模糊输入调用被测函数
    parseInput(input) catch {};
}

fn parseInput(data: []const u8) !void {
    if (data.len < 4) return error.TooShort;
    const magic = std.mem.readInt(u32, data[0..4], .little);
    if (magic != 0xDEADBEEF) return error.BadMagic;
    // ... 更多解析
}
```

```bash
# 运行模糊测试器
zig build fuzz -Dfuzz=fuzz_target

# 带语料库目录
zig build fuzz -Dfuzz=fuzz_target -- corpus/

# 模糊测试器生成有趣的输入并保存到 corpus/
# 崩溃会保存为产物

# 重现特定崩溃
zig build test-fuzz -- corpus/crash-xxxx
```

build.zig 的模糊测试配置：

```zig
// 在 build.zig 中添加
const fuzz_exe = b.addExecutable(.{
    .name = "fuzz",
    .root_source_file = b.path("src/fuzz_target.zig"),
    .target = target,
    .optimize = .ReleaseSafe,
});
fuzz_exe.root_module.fuzz = true;   // 启用模糊测试插桩
const fuzz_step = b.step("fuzz", "Run fuzzer");
fuzz_step.dependOn(&b.addRunArtifact(fuzz_exe).step);
```

## 相关技能

- 使用 `skills/zig/zig-build-system`——用于 build.zig 配置和测试步骤设置
- 使用 `skills/zig/zig-comptime`——用于通过 comptime 断言测试的 comptime 求值模式
- 使用 `skills/runtimes/fuzzing`——用于 libFuzzer/AFL 作为替代模糊测试框架
- 使用 `skills/runtimes/sanitizers`——用于配合 Zig 测试使用 AddressSanitizer
