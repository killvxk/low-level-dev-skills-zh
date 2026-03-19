# Zig 优化模式参考

## 模式对比表

| 特性 | Debug | ReleaseSafe | ReleaseFast | ReleaseSmall |
|------|-------|-------------|-------------|--------------|
| LLVM 优化级别 | 0 | 2 | 3 | s |
| 整数溢出 | panic | panic | 未定义行为 | 未定义行为 |
| 数组越界 | panic | panic | 未定义行为 | 未定义行为 |
| 空指针解引用 | panic | panic | 未定义行为 | 未定义行为 |
| `unreachable` | panic | panic | 未定义行为 | 未定义行为 |
| 调试信息 | 有 | 无 | 无 | 无 |
| 帧指针 | 有 | 无 | 无 | 无 |
| 编译速度 | 快 | 中 | 慢 | 中 |
| 二进制大小 | 大 | 中 | 中 | 小 |

## 安全检查详情

### 运行时可检测的安全检查（Debug/ReleaseSafe）

```zig
// 1. 整数溢出
const x: u8 = 200;
const y: u8 = x + 100;  // panic: integer overflow

// 安全替代方案：
const y = x +% 100;           // 回绕加法
const y = @addWithOverflow(x, 100);  // 返回 {result, overflowed}
const y = std.math.add(u8, x, 100) catch handle_overflow();

// 2. 数组越界
var arr = [3]u32{ 1, 2, 3 };
const x = arr[5];  // panic: index out of bounds

// 3. 可空类型空指针
var opt: ?*u32 = null;
const x = opt.?;  // panic: null value

// 4. 枚举标签
const val: u8 = 99;
const e = @as(MyEnum, @enumFromInt(val));  // 如果 99 不是有效标签则 panic

// 5. unreachable
fn get(x: u8) u8 {
    return switch (x) {
        0 => 10,
        1 => 20,
        else => unreachable,  // 在 Debug/ReleaseSafe 中执行时 panic
    };
}
```

### 各模式的使用时机

```
Debug：      始终用于开发。编译快 + 全部检查。
ReleaseSafe：安全性重要的预发布/生产环境（服务器、关键代码）。
             出错时行为与 Debug 相同——panic 而非 UB。
ReleaseFast：在 ReleaseSafe 充分测试后用于生产。
             最高吞吐量。错误变为未定义行为。
ReleaseSmall：WASM、嵌入式、关注体积的 CLI 工具。
```

## Panic 处理

```zig
// 默认 panic：打印到 stderr 并退出
// 在根文件中自定义 panic 处理器：
pub fn panic(msg: []const u8, error_return_trace: ?*std.builtin.StackTrace, ret_addr: ?usize) noreturn {
    std.log.err("PANIC: {s}", .{msg});
    // 写入文件、通知监控系统等
    std.process.exit(1);
}
```

## 编译时整数溢出

编译时溢出无论在哪种模式下都是错误：

```zig
comptime {
    const x: u8 = 300;  // error: integer value 300 cannot be coerced to type 'u8'
}
```

## 目标 CPU 特性

```bash
# 列出目标的 CPU 特性
zig targets | python3 -c "import sys,json; data=json.load(sys.stdin); [print(c['name']) for c in data['cpus'] if 'x86_64' in c.get('name','')]"

# 启用特定 CPU 特性
zig build-exe -target x86_64-linux-gnu \
    -mcpu baseline+avx2+bmi2 \
    src/main.zig

# 原生 CPU（所有可用特性）
zig build-exe -mcpu native src/main.zig

# 常见 CPU 预设
# baseline      — 架构的最低要求
# native        — 检测当前机器
# x86_64-v2     — SSE4.2（大多数虚拟机）
# x86_64-v3     — AVX2（Haswell+）
# cortex_a72    — Raspberry Pi 4
```

## 单文件编译标志

```bash
zig build-exe [标志] src/main.zig

-O <模式>                    # Debug|ReleaseSafe|ReleaseFast|ReleaseSmall
-target <三元组>             # cpu-os-abi
-mcpu <cpu[+特性...]>        # CPU/特性选择
-femit-bin=<路径>            # 输出二进制路径
-femit-asm=<路径>            # 输出汇编
-femit-llvm-ir=<路径>        # 输出 LLVM IR
-fno-emit-bin                # 跳过二进制，仅输出其他产物
-I <目录>                    # 添加包含目录
-L <目录>                    # 添加库目录
-l <名称>                    # 链接库
--strip                      # 剥除调试信息
-fstack-check                # 额外的栈溢出保护
-fsingle-threaded            # 禁用线程局部存储
--name <名称>                # 输出文件名（不含扩展名）
```

## WASM 特定内容

```bash
# WASI（WebAssembly 系统接口）
zig build-exe -target wasm32-wasi -O ReleaseSmall src/main.zig
wasmtime myapp.wasm

# 独立 WASM（浏览器）
zig build-exe \
    -target wasm32-freestanding \
    -O ReleaseSmall \
    --export=init \
    --export=update \
    -fno-entry \
    src/main.zig

# 检查 WASM 二进制大小
wasm-opt -Oz myapp.wasm -o myapp.opt.wasm
ls -lh myapp.opt.wasm
```
