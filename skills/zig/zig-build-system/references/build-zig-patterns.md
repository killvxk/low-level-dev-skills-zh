# build.zig 高级模式参考

## 多目标构建

```zig
pub fn build(b: *std.Build) void {
    const targets = [_]std.Target.Query{
        .{ .cpu_arch = .x86_64, .os_tag = .linux },
        .{ .cpu_arch = .aarch64, .os_tag = .linux },
        .{ .cpu_arch = .x86_64, .os_tag = .windows },
        .{ .cpu_arch = .aarch64, .os_tag = .macos },
    };

    for (targets) |t| {
        const target = b.resolveTargetQuery(t);
        const exe = b.addExecutable(.{
            .name = b.fmt("myapp-{s}-{s}", .{
                @tagName(t.cpu_arch.?),
                @tagName(t.os_tag.?),
            }),
            .root_source_file = b.path("src/main.zig"),
            .target = target,
            .optimize = .ReleaseFast,
        });
        b.installArtifact(exe);
    }
}
```

## 条件编译

```zig
// 基于目标
const builtin = @import("builtin");

pub fn build(b: *std.Build) void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});

    const exe = b.addExecutable(.{
        .name = "myapp",
        .root_source_file = b.path("src/main.zig"),
        .target = target,
        .optimize = optimize,
    });

    // 平台特定源文件
    const resolved = target.result;
    switch (resolved.os.tag) {
        .linux => exe.addCSourceFile(.{
            .file = b.path("src/platform/linux.c"),
            .flags = &.{"-std=c11"},
        }),
        .windows => exe.addCSourceFile(.{
            .file = b.path("src/platform/windows.c"),
            .flags = &.{"-std=c11"},
        }),
        .macos => exe.addCSourceFile(.{
            .file = b.path("src/platform/macos.c"),
            .flags = &.{"-std=c11"},
        }),
        else => {},
    }

    // Windows 特定链接
    if (resolved.os.tag == .windows) {
        exe.linkSystemLibrary("ws2_32");
        exe.linkSystemLibrary("advapi32");
    }
}
```

## 外部 C 库集成

### 使用 pkg-config

```zig
// 通过 pkg-config 查找并链接库
exe.linkSystemLibrary2("libcurl", .{ .use_pkg_config = .force });
exe.linkSystemLibrary2("openssl", .{ .use_pkg_config = .try_first });
exe.linkLibC();
```

### 使用显式路径（不使用 pkg-config）

```zig
const lib_path = b.path("vendor/mylib/lib");
const include_path = b.path("vendor/mylib/include");

exe.addLibraryPath(lib_path);
exe.addIncludePath(include_path);
exe.linkSystemLibrary("mylib");
exe.linkLibC();
```

### 从源码构建 C 库

```zig
const mylib = b.addStaticLibrary(.{
    .name = "mylib",
    .target = target,
    .optimize = optimize,
});
mylib.addCSourceFiles(.{
    .files = &.{
        "vendor/mylib/src/a.c",
        "vendor/mylib/src/b.c",
    },
    .flags = &.{ "-std=c99", "-fPIC" },
});
mylib.addIncludePath(b.path("vendor/mylib/include"));
mylib.linkLibC();

exe.linkLibrary(mylib);
exe.addIncludePath(b.path("vendor/mylib/include"));
```

## 测试模式

```zig
// 每个模块独立的测试二进制文件
const lib_tests = b.addTest(.{
    .root_source_file = b.path("src/lib.zig"),
    .target = target,
    .optimize = optimize,
    .test_runner = b.path("test_runner.zig"),  // 自定义测试运行器
});

// 按名称过滤测试
const run_lib_tests = b.addRunArtifact(lib_tests);
run_lib_tests.addArg("--test-filter=my_test_prefix");

// 集成测试
const integration_tests = b.addTest(.{
    .root_source_file = b.path("tests/integration.zig"),
    .target = target,
    .optimize = optimize,
});
integration_tests.root_module.addImport("mylib", mymodule);

const test_step = b.step("test", "Run all tests");
test_step.dependOn(&b.addRunArtifact(lib_tests).step);
test_step.dependOn(&b.addRunArtifact(integration_tests).step);
```

## 安装布局控制

```zig
// 默认：zig-out/bin/、zig-out/lib/
b.installArtifact(exe);

// 自定义安装目录
b.installFile(b.path("config/default.conf"), "etc/myapp/default.conf");
b.installDirectory(.{
    .source_dir = b.path("assets"),
    .install_dir = .prefix,
    .install_subdir = "share/myapp/assets",
});

// 安装头文件
b.installFile(b.path("src/mylib.h"), "include/mylib.h");

// 在构建时更改安装前缀
// zig build --prefix /usr/local
```

## 自定义构建步骤与运行器

```zig
// 生成版本文件
const version_step = b.addWriteFile("src/version.zig",
    b.fmt(
        \\pub const version = "{}";
        \\pub const git_hash = "{}";
    , .{ b.version, "abc1234" }),
);
exe.step.dependOn(&version_step.step);

// 运行代码生成器
const gen = b.addSystemCommand(&.{
    "python3",
    b.pathFromRoot("scripts/gen_bindings.py"),
    "--input", b.pathFromRoot("schema.json"),
    "--output", "src/bindings.zig",
});
exe.step.dependOn(&gen.step);

// 自定义步骤别名
const check_step = b.step("check", "Check for compile errors");
check_step.dependOn(&exe.step);
```

## 依赖树

```zig
// 打印依赖树
// zig build --verbose
// 显示所有步骤及其依赖关系

// 强制重新构建
// zig build --force
```

## 构建中可用的变量

```zig
pub fn build(b: *std.Build) void {
    _ = b.graph.zig_exe;         // Zig 编译器路径
    _ = b.graph.env_map;         // 环境变量
    _ = b.install_prefix;        // 安装前缀（--prefix）
    _ = b.cache_root;            // 缓存目录
    _ = b.global_cache_root;     // 全局缓存
    _ = b.build_root;            // 项目根目录
}
```
