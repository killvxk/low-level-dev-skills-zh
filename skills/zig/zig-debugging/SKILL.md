---
name: zig-debugging
description: Zig 调试技能。适用场景：使用 GDB 或 LLDB 调试 Zig 程序、解读 Zig 运行时 panic、使用 std.debug.print 追踪、配置调试构建，或在 VS Code 中调试 Zig 程序。触发条件：查询调试 Zig、Zig panic、zig gdb、zig lldb、std.debug.print、Zig 栈跟踪或 Zig 错误返回跟踪。
---

# Zig 调试

## 目的

指导代理调试 Zig 程序：GDB/LLDB 会话、解读 Zig panic 和错误返回跟踪、`std.debug.print` 日志记录、调试构建配置以及 IDE 集成。

## 触发场景

- "如何使用 GDB 调试 Zig 程序？"
- "如何解读 Zig panic 消息？"
- "如何使用 std.debug.print 进行调试？"
- "Zig 显示了错误返回跟踪——这是什么意思？"
- "如何在 VS Code 中设置 Zig 调试？"
- "如何从 Zig 崩溃中获取栈跟踪？"

## 工作流程

### 1. 构建调试版本

```bash
# 调试构建（默认）——完整调试信息，安全检查
zig build-exe src/main.zig -O Debug

# 使用构建系统
zig build            # 默认使用 Debug
zig build -Doptimize=Debug

# 直接运行并输出调试信息
zig run src/main.zig
```

### 2. 配合 Zig 使用 GDB

Zig 输出与 GDB 兼容的标准 DWARF 调试信息：

```bash
# 构建带调试信息的版本
zig build-exe src/main.zig -O Debug -femit-bin=myapp

# 启动 GDB
gdb ./myapp

# GDB 会话
(gdb) break main
(gdb) run arg1 arg2
(gdb) next          # 单步跳过
(gdb) step          # 单步进入
(gdb) continue
(gdb) print my_var
(gdb) info locals
(gdb) bt            # 回溯栈帧
```

在 Zig panic 处设置断点：
```gdb
(gdb) break __zig_panic_start
(gdb) break std.builtin.default_panic
```

### 3. 配合 Zig 使用 LLDB

```bash
lldb ./myapp

(lldb) b main
(lldb) r arg1 arg2
(lldb) n            # 下一步
(lldb) s            # 单步进入
(lldb) p my_var     # 打印
(lldb) frame variable
(lldb) bt           # 回溯栈帧
(lldb) c            # 继续

# 在 panic 处设置断点
(lldb) b __zig_panic
```

### 4. 解读 Zig panic

Zig panic 包含源码位置和原因：

```
thread 'main' panic: index out of bounds: index 5, len 3
/home/user/src/main.zig:15:14
/home/user/src/main.zig:42:9
???:?:?: (name not available)
```

常见 panic 消息：
| Panic | 原因 |
|-------|------|
| `index out of bounds: index N, len M` | 切片/数组越界访问 |
| `integer overflow` | Debug/ReleaseSafe 中的算术溢出 |
| `attempt to unwrap null` | 对 null 使用 `.?` 访问可空类型 |
| `reached unreachable code` | 执行了 `unreachable` |
| `casting...` | 无效的枚举标签或联合体访问 |
| `integer cast truncated bits` | `@intCast` 的值超出范围 |
| `out of memory` | 分配器失败 |

### 5. 错误返回跟踪

Zig 通过错误返回跟踪记录错误的传播路径：

```
error: FileNotFound
/home/user/src/main.zig:30:20: 0x10a3b in openConfig (main)
    const f = try std.fs.openFileAbsolute(path, .{});
                   ^
/home/user/src/main.zig:15:25: 0x10b12 in run (main)
    const cfg = try openConfig("/etc/myapp.conf");
                    ^
/home/user/src/main.zig:8:20: 0x10c44 in main (main)
    try run();
               ^
```

跟踪显示了错误传播的确切 `try` 链。从下往上读：`main → run → openConfig`。

在发布版本中启用：
```zig
// build.zig
const exe = b.addExecutable(.{
    .name = "myapp",
    .root_source_file = b.path("src/main.zig"),
    .target = target,
    .optimize = optimize,
    .error_tracing = true,  // 即使在 ReleaseFast 中也启用
});
```

### 6. 使用 std.debug.print 追踪

```zig
const std = @import("std");

pub fn main() !void {
    const x: u32 = 42;
    const name = "world";

    // 基本打印（始终输出到 stderr）
    std.debug.print("x = {d}, name = {s}\n", .{ x, name });

    // 打印任意值（对结构体很有用）
    const point = Point{ .x = 1, .y = 2 };
    std.debug.print("point = {any}\n", .{point});

    // 格式化输出
    std.debug.print("hex: {x}, binary: {b}\n", .{ x, x });

    // 日志级别（遵循编译时日志级别）
    const log = std.log.scoped(.my_module);
    log.debug("debug info: {d}", .{x});
    log.info("started processing", .{});
    log.warn("unusual condition", .{});
    log.err("failed: {s}", .{"reason"});
}
```

### 7. std.log 配置

```zig
// 在根文件覆盖默认日志级别
pub const std_options = std.Options{
    .log_level = .debug,  // .debug | .info | .warn | .err
};

// 自定义日志处理器
pub fn logFn(
    comptime level: std.log.Level,
    comptime scope: @TypeOf(.enum_literal),
    comptime format: []const u8,
    args: anytype,
) void {
    const prefix = "[" ++ @tagName(level) ++ "] (" ++ @tagName(scope) ++ "): ";
    std.debug.print(prefix ++ format ++ "\n", args);
}

pub const std_options = std.Options{
    .logFn = logFn,
};
```

### 8. VS Code / IDE 集成

安装 `zig.vscode-zig` 扩展和 CodeLLDB。

`.vscode/launch.json`：
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "lldb",
            "request": "launch",
            "name": "Debug Zig",
            "program": "${workspaceFolder}/zig-out/bin/myapp",
            "args": [],
            "cwd": "${workspaceFolder}",
            "preLaunchTask": "zig build"
        }
    ]
}
```

`.vscode/tasks.json`：
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "zig build",
            "type": "shell",
            "command": "zig build",
            "group": { "kind": "build", "isDefault": true },
            "problemMatcher": ["$zig"]
        }
    ]
}
```

## 相关技能

- 使用 `skills/zig/zig-compiler`——用于构建模式和调试信息标志
- 使用 `skills/debuggers/gdb`——用于 GDB 基础知识
- 使用 `skills/debuggers/lldb`——用于 LLDB 基础知识
- 使用 `skills/zig/zig-cinterop`——用于调试混合 Zig/C 代码
