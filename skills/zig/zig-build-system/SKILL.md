---
name: zig-build-system
description: Zig 构建系统技能，用于多文件 Zig 项目。适用场景：编写或调试 build.zig 文件、添加可执行文件或库、集成 C 源文件、配置构建时选项、使用 zig build test 运行测试，或管理 build.zig.zon 包清单。触发条件：查询 build.zig、b.addExecutable、addCSourceFiles、b.option、zig build、build.zig.zon 或 Zig 包管理。
---

# Zig 构建系统

## 目的

指导代理编写 `build.zig` 文件：可执行文件、库、C 源文件集成、构建选项、测试配置以及 `build.zig.zon` 包清单。

## 触发场景

- "如何设置 build.zig 文件？"
- "如何向 Zig 项目添加 C 库？"
- "如何在 Zig 中定义构建时选项？"
- "如何使用 zig build test 运行 Zig 测试？"
- "build.zig.zon 是什么，如何使用它？"
- "如何添加 Zig 包依赖？"

## 工作流程

### 1. 项目初始化

```bash
# 初始化新项目
mkdir myproject && cd myproject
zig init          # 创建 src/main.zig 和 build.zig

# 构建
zig build

# 运行
zig build run

# 测试
zig build test
```

### 2. build.zig 结构

```zig
const std = @import("std");

pub fn build(b: *std.Build) void {
    // 标准选项（--optimize、--target）
    const optimize = b.standardOptimizeOption(.{});
    const target = b.standardTargetOptions(.{});

    // 可执行文件
    const exe = b.addExecutable(.{
        .name = "myapp",
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });

    // 安装步骤（zig build → 复制到 zig-out/bin/）
    b.installArtifact(exe);

    // 运行步骤（zig build run）
    const run_cmd = b.addRunArtifact(exe);
    run_cmd.step.dependOn(b.getInstallStep());
    if (b.args) |args| {
        run_cmd.addArgs(args);
    }
    const run_step = b.step("run", "Run the app");
    run_step.dependOn(&run_cmd.step);

    // 测试步骤（zig build test）
    const unit_tests = b.addTest(.{
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });
    const run_unit_tests = b.addRunArtifact(unit_tests);
    const test_step = b.step("test", "Run unit tests");
    test_step.dependOn(&run_unit_tests.step);
}
```

### 3. 库

```zig
// 静态库
const lib = b.addStaticLibrary(.{
    .name = "mylib",
    .root_source_file = b.path("src/mylib.zig"),
    .target = target,
    .optimize = optimize,
});
b.installArtifact(lib);

// 共享库
const shared_lib = b.addSharedLibrary(.{
    .name = "mylib",
    .root_source_file = b.path("src/mylib.zig"),
    .target = target,
    .optimize = optimize,
    .version = .{ .major = 1, .minor = 0, .patch = 0 },
});
b.installArtifact(shared_lib);

// 将库链接到可执行文件
exe.linkLibrary(lib);
```

### 4. 添加 C 源文件

```zig
// 单个 C 文件
exe.addCSourceFile(.{
    .file = b.path("src/legacy.c"),
    .flags = &.{ "-std=c11", "-Wall", "-Wextra" },
});

// 多个 C 文件
exe.addCSourceFiles(.{
    .files = &.{
        "src/a.c",
        "src/b.c",
        "src/c.c",
    },
    .flags = &.{ "-std=c11", "-O2" },
});

// 包含目录
exe.addIncludePath(b.path("include/"));
exe.addIncludePath(.{ .cwd_relative = "/usr/local/include" });

// 系统库
exe.linkSystemLibrary("curl");
exe.linkSystemLibrary("ssl");
exe.linkLibC();  // 链接 libc（调用 C 标准库时必需）
```

### 5. 构建时选项

```zig
pub fn build(b: *std.Build) void {
    // 布尔选项
    const enable_logging = b.option(
        bool,
        "logging",
        "Enable debug logging",
    ) orelse false;

    // 枚举选项
    const Backend = enum { opengl, vulkan, software };
    const backend = b.option(
        Backend,
        "backend",
        "Rendering backend",
    ) orelse .opengl;

    // 整数选项
    const max_connections = b.option(
        u32,
        "max-connections",
        "Maximum concurrent connections",
    ) orelse 64;

    // 作为编译时常量传递给 Zig 代码
    const options = b.addOptions();
    options.addOption(bool, "enable_logging", enable_logging);
    options.addOption(Backend, "backend", backend);
    options.addOption(u32, "max_connections", max_connections);

    exe.root_module.addOptions("build_options", options);
}
```

在 Zig 源码中：
```zig
const build_options = @import("build_options");

pub fn main() void {
    if (build_options.enable_logging) {
        std.debug.print("Logging enabled\n", .{});
    }
}
```

```bash
# 在命令行传递选项
zig build -Dlogging=true -Dbackend=vulkan -Dmax-connections=256
```

### 6. 模块系统

```zig
// 创建模块（可跨目标复用）
const mymodule = b.addModule("mymodule", .{
    .root_source_file = b.path("src/mymodule.zig"),
});

// 在可执行文件中使用模块
exe.root_module.addImport("mymodule", mymodule);

// 在可执行文件和测试之间共享模块
const utils = b.addModule("utils", .{
    .root_source_file = b.path("src/utils.zig"),
});
exe.root_module.addImport("utils", utils);
unit_tests.root_module.addImport("utils", utils);
```

在 Zig 源码中：
```zig
const utils = @import("utils");
const mymodule = @import("mymodule");
```

### 7. 使用 build.zig.zon 管理包

```zig
// build.zig.zon
.{
    .name = "myapp",
    .version = "0.1.0",
    .minimum_zig_version = "0.13.0",

    .dependencies = .{
        .zig_clap = .{
            .url = "https://github.com/Hejsil/zig-clap/archive/refs/tags/0.9.1.tar.gz",
            .hash = "1220...",  // 运行 zig build 获取哈希值
        },
        .known_folders = .{
            .url = "https://github.com/ziglibs/known-folders/archive/refs/heads/master.tar.gz",
            .hash = "1220...",
        },
    },

    .paths = .{
        "build.zig",
        "build.zig.zon",
        "src",
        "LICENSE",
        "README.md",
    },
}
```

```zig
// build.zig——使用依赖
const clap_dep = b.dependency("zig_clap", .{
    .target = target,
    .optimize = optimize,
});
exe.root_module.addImport("clap", clap_dep.module("clap"));
```

```bash
# 获取依赖（创建 zig-cache/packages/）
zig build    # 首次运行时自动获取

# 如果哈希缺失，Zig 会打印哈希值——将其复制到 build.zig.zon
```

### 8. 自定义构建步骤

```zig
// 代码生成步骤
const gen_step = b.addSystemCommand(&.{
    "python3", "scripts/gen.py", "--output", "src/generated.zig",
});
exe.step.dependOn(&gen_step.step);

// 自定义安装步骤
const install_config = b.addInstallFile(
    b.path("config/default.toml"),
    "share/myapp/config.toml",
);
b.getInstallStep().dependOn(&install_config.step);
```

高级 build.zig 模式请参见 [references/build-zig-patterns.md](references/build-zig-patterns.md)。

## 相关技能

- 使用 `skills/zig/zig-compiler`——用于单文件构建和编译器标志
- 使用 `skills/zig/zig-cinterop`——用于 build.zig 中的 C 库集成
- 使用 `skills/zig/zig-cross`——用于 build.zig 中的交叉编译
- 使用 `skills/build-systems/cmake`——当将 Zig 嵌入 CMake 项目时
