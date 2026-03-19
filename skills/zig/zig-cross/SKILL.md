---
name: zig-cross
description: Zig 交叉编译技能。适用场景：将 Zig 程序交叉编译到不同目标、使用 Zig 内置的交叉编译支持（嵌入式、WASM、Windows、ARM），或使用 zig cc 无需系统交叉工具链即可交叉编译 C 代码。触发条件：查询 Zig 交叉编译、zig 目标三元组、zig cc 交叉编译、Zig 嵌入式目标或 Zig WASM。
---

# Zig 交叉编译

## 目的

指导代理使用 Zig 内置的交叉编译能力：目标三元组选择、CPU 特性定位、用 `zig cc` 交叉编译 C 项目、嵌入式裸机目标以及 WASM 输出——无需任何系统交叉工具链。

## 触发场景

- "如何为 ARM 交叉编译 Zig 程序？"
- "如何为不同操作系统构建 Zig 程序？"
- "如何使用 Zig 为其他平台交叉编译 C 代码？"
- "如何为嵌入式/裸机构建 Zig 程序？"
- "如何用 Zig 以 WebAssembly 为目标？"
- "Raspberry Pi 应使用哪个 Zig 目标三元组？"

## 工作流程

### 1. Zig 原生交叉编译

Zig 内置了交叉编译能力——对于纯 Zig 代码，无需交叉工具链、Docker 或 sysroot：

```bash
# 列出所有支持的目标
zig targets | python3 -c "import sys,json; d=json.load(sys.stdin); [print(t) for t in d['libc']]"

# 为特定目标构建
zig build-exe src/main.zig -target aarch64-linux-gnu -O ReleaseFast

# 使用构建系统（将目标作为选项传入）
zig build -Dtarget=aarch64-linux-gnu -Doptimize=ReleaseFast

# 在 Linux/macOS 上为 Windows 交叉编译
zig build-exe src/main.zig -target x86_64-windows-gnu

# 在 Linux 上为 macOS 交叉编译（需要 macOS SDK）
zig build-exe src/main.zig -target aarch64-macos-none
```

### 2. 常见目标三元组

| 目标三元组 | 平台 |
|-----------|------|
| `x86_64-linux-gnu` | Linux x86-64（glibc）|
| `x86_64-linux-musl` | Linux x86-64（musl，静态链接）|
| `aarch64-linux-gnu` | ARM64 Linux（Pi 4、AWS Graviton）|
| `aarch64-linux-musl` | ARM64 Linux 静态链接 |
| `armv7-linux-gnueabihf` | ARM 32 位 Linux（Pi 2/3）|
| `x86_64-windows-gnu` | Windows x86-64 |
| `aarch64-macos-none` | macOS Apple Silicon |
| `x86_64-macos-none` | macOS Intel |
| `wasm32-freestanding` | WASM（浏览器，无 OS）|
| `wasm32-wasi` | 带 WASI 的 WASM |
| `thumbv7m-freestanding-eabi` | Cortex-M3 裸机 |
| `thumbv7em-freestanding-eabihf` | 带 FPU 的 Cortex-M4/M7 |
| `riscv32-freestanding` | RISC-V 32 位裸机 |

### 3. CPU 特性定位

```bash
# 原生 CPU（自动检测，仅用于原生构建）
zig build-exe src/main.zig -mcpu native

# 架构基准（兼容性最好）
zig build-exe src/main.zig -target x86_64-linux-gnu -mcpu baseline

# x86-64 带 AVX2
zig build-exe src/main.zig -target x86_64-linux-gnu -mcpu x86_64+avx2+bmi2

# Raspberry Pi 4（Cortex-A72）
zig build-exe src/main.zig -target aarch64-linux-gnu -mcpu cortex_a72

# 带 FPU 的 Cortex-M4
zig build-exe src/main.zig \
    -target thumbv7em-freestanding-eabihf \
    -mcpu cortex_m4+vfp4

# 列出目标的 CPU 特性
zig targets | python3 -c "
import sys,json
d=json.load(sys.stdin)
for c in d['cpus']:
    if 'cortex' in c['name']:
        print(c['name'])
"
```

### 4. 使用 zig cc 交叉编译 C

`zig cc` 无需系统交叉工具链即可交叉编译 C：

```bash
# 为 ARM64 Linux 交叉编译 C
zig cc -target aarch64-linux-gnu -O2 -o myapp-arm64 main.c

# 为 Windows 交叉编译 C
zig cc -target x86_64-windows-gnu main.c -o myapp.exe

# 使用 musl 静态链接交叉编译 C
zig cc -target x86_64-linux-musl -static main.c -o myapp-static

# 在 Makefile 中为所有平台使用
CC_LINUX_AMD64 = zig cc -target x86_64-linux-gnu
CC_LINUX_ARM64 = zig cc -target aarch64-linux-gnu
CC_WINDOWS     = zig cc -target x86_64-windows-gnu
```

### 5. 构建系统中的交叉编译

```zig
// build.zig——为所有目标交叉构建
pub fn build(b: *std.Build) void {
    const targets = [_]std.Target.Query{
        .{ .cpu_arch = .x86_64, .os_tag = .linux, .abi = .gnu },
        .{ .cpu_arch = .aarch64, .os_tag = .linux, .abi = .gnu },
        .{ .cpu_arch = .x86_64, .os_tag = .windows, .abi = .gnu },
        .{ .cpu_arch = .aarch64, .os_tag = .macos },
    };

    for (targets) |t| {
        const target = b.resolveTargetQuery(t);
        const exe = b.addExecutable(.{
            .name = b.fmt("myapp-{s}", .{@tagName(t.cpu_arch.?)}),
            .root_source_file = b.path("src/main.zig"),
            .target = target,
            .optimize = .ReleaseFast,
        });
        b.installArtifact(exe);
    }
}
```

```bash
# 构建所有目标
zig build
# 生成：zig-out/bin/myapp-x86_64、myapp-aarch64、myapp-x86_64.exe、myapp-aarch64
```

### 6. 嵌入式（裸机）目标

```bash
# 带 FPU 的 Cortex-M4（STM32F4xx）
zig build-exe src/main.zig \
    -target thumbv7em-freestanding-eabihf \
    -mcpu cortex_m4+vfp4 \
    -O ReleaseSmall \
    --script linker.ld
```

```zig
// src/main.zig——裸机入口点
const std = @import("std");

// 嵌入式的自定义 panic 处理器（无 OS）
pub fn panic(msg: []const u8, _: ?*std.builtin.StackTrace, _: ?usize) noreturn {
    // 切换 LED 或停机
    while (true) {}
}

// 入口点（与链接脚本匹配）
export fn _start() void {
    main() catch |err| {
        _ = err;
        while (true) {}
    };
}

fn main() !void {
    // 硬件初始化...
}
```

### 7. WebAssembly

```bash
# 独立 WASM（浏览器）
zig build-exe src/main.zig \
    -target wasm32-freestanding \
    -O ReleaseSmall \
    --export=init \
    --export=update \
    -fno-entry

# WASM WASI（wasmtime、wasmer）
zig build-exe src/main.zig \
    -target wasm32-wasi \
    -O ReleaseSafe
wasmtime myapp.wasm

# 优化 WASM 大小
wasm-opt -Oz myapp.wasm -o myapp.opt.wasm
```

关于目标三元组参考和嵌入式链接脚本设置，请参见 [references/zig-target-triples.md](references/zig-target-triples.md)。

## 相关技能

- 使用 `skills/zig/zig-compiler`——用于单文件编译标志
- 使用 `skills/zig/zig-build-system`——用于多目标 build.zig 配置
- 使用 `skills/compilers/cross-gcc`——在需要时设置系统交叉工具链
- 使用 `skills/rust/rust-cross`——对比 Rust 的交叉编译方法
