---
name: wasm-wasmtime
description: 使用 wasmtime 的 WebAssembly 运行时技能。适用场景：使用 wasmtime CLI 运行 WASM 模块、使用 WASI preview2、使用组件模型、在 Rust 应用中嵌入 wasmtime、通过燃料计量限制执行，或在 wasmtime 中使用 DWARF 调试 WASM。触发条件：查询涉及 wasmtime、WASI、WASM 组件模型、wasmtime 嵌入、WIT 接口、燃料计量，或服务端 WebAssembly。
---

# wasmtime — 服务端 WASM 运行时

## 用途

引导代理使用 wasmtime：通过 CLI 运行 WASM 模块、WASI API、使用 WIT 接口的组件模型、在 Rust 应用中嵌入 wasmtime、燃料计量实现沙箱执行，以及使用 DWARF 调试信息调试 WASM。

## 触发场景

- "如何用 wasmtime 运行 WASM 文件？"
- "WASI 如何与 wasmtime 配合工作？"
- "如何在 Rust 应用中嵌入 wasmtime？"
- "什么是 WebAssembly 组件模型？"
- "如何用燃料限制 WASM 执行？"
- "如何在 wasmtime 中调试 WASM 模块？"

## 工作流程

### 1. wasmtime CLI

```bash
# 安装
curl https://wasmtime.dev/install.sh -sSf | bash

# 运行 WASM 模块
wasmtime hello.wasm

# 带 WASI 参数运行
wasmtime prog.wasm -- arg1 arg2

# 预开放目录（WASI 文件系统沙箱）
wasmtime --dir /tmp::/ prog.wasm    # 将宿主 /tmp 映射到 WASI 根目录

# 传递环境变量
wasmtime --env HOME=/home/user prog.wasm

# 调用指定导出函数
wasmtime run --invoke add math.wasm 3 4

# 检查导出
wasmtime explore math.wasm    # 交互式浏览器
wasmtime inspect math.wasm    # 显示所有导出/导入

# 提前编译为原生代码
wasmtime compile prog.wasm -o prog.cwasm
wasmtime run prog.cwasm
```

### 2. WASI preview2 API

WASI preview2 提供基于能力的 POSIX 类 API 集：

```bash
# wasmtime 原生支持 WASI p2
wasmtime --wasi-modules experimental-wasi-http prog.wasm

# 关键 WASI 接口（WIT）
# wasi:filesystem — 文件和目录访问
# wasi:sockets — TCP/UDP 网络（preview2）
# wasi:http — HTTP 客户端/服务端（实验性）
# wasi:cli — stdin/stdout/stderr，环境变量
# wasi:random — 安全随机数
# wasi:clocks — 系统时钟和单调时钟
```

### 3. 在 Rust 中嵌入 wasmtime

```toml
# Cargo.toml
[dependencies]
wasmtime = "24"
wasmtime-wasi = "24"
anyhow = "1"
```

```rust
use wasmtime::*;
use wasmtime_wasi::WasiCtxBuilder;

fn main() -> anyhow::Result<()> {
    // 使用默认配置创建引擎
    let engine = Engine::default();

    // 加载并编译 WASM 模块
    let module = Module::from_file(&engine, "prog.wasm")?;

    // 设置 WASI 上下文
    let wasi = WasiCtxBuilder::new()
        .inherit_stdio()
        .inherit_env()
        .preopened_dir("/tmp", "/")?
        .build();

    // 创建存储（持有 WASM 状态）
    let mut store = Store::new(&engine, wasi);

    // 实例化模块
    let instance = Instance::new(&mut store, &module, &[])?;

    // 调用导出的函数
    let add = instance.get_typed_func::<(i32, i32), i32>(&mut store, "add")?;
    let result = add.call(&mut store, (3, 4))?;
    println!("Result: {result}");

    Ok(())
}
```

### 4. 燃料计量 — CPU 限制

燃料计量限制执行的 WASM 指令数量，防止失控或恶意代码：

```rust
use wasmtime::*;

let mut config = Config::default();
config.consume_fuel(true);    // 启用燃料消耗

let engine = Engine::new(&config)?;
let module = Module::from_file(&engine, "untrusted.wasm")?;

let mut store = Store::new(&engine, ());
store.set_fuel(1_000_000)?;   // 允许执行 100 万条指令

let instance = Instance::new(&mut store, &module, &[])?;
let run = instance.get_typed_func::<(), ()>(&mut store, "run")?;

match run.call(&mut store, ()) {
    Ok(_) => println!("Completed, fuel remaining: {}", store.get_fuel()?),
    Err(e) if e.to_string().contains("all fuel consumed") => {
        println!("Timed out (fuel exhausted)");
    }
    Err(e) => eprintln!("Error: {e}"),
}
```

### 5. 组件模型与 WIT

组件模型在核心 WASM 之上添加了类型化接口定义（WIT）：

```wit
// math.wit — 接口定义
package example:math@1.0.0;

interface calculator {
    add: func(a: s32, b: s32) -> s32;
    sqrt: func(x: f64) -> f64;
}

world math-world {
    export calculator;
}
```

```bash
# 安装组件工具链
cargo install wasm-tools cargo-component

# 创建 Rust 组件
cargo component new --lib math-component
# 在 src/lib.rs 中实现 WIT 接口

# 构建组件
cargo component build --release

# 用 wasmtime 运行组件
wasmtime run math-component.wasm
```

```rust
// 在 Rust 中嵌入组件
use wasmtime::component::*;

wasmtime::component::bindgen!({
    world: "math-world",
    path: "math.wit",
});

let component = Component::from_file(&engine, "math.wasm")?;
let (calculator, _) = MathWorld::instantiate(&mut store, &component, &linker)?;
let result = calculator.call_add(&mut store, 3, 4)?;
```

### 6. 使用 DWARF 调试 WASM

```bash
# 带调试信息构建 WASM（Rust）
cargo build --target wasm32-wasi    # debug 构建默认包含 DWARF

# 带源码级调试信息运行
WASMTIME_BACKTRACE_DETAILS=1 wasmtime prog.wasm

# 完整 DWARF 栈跟踪
wasmtime --debug-info prog.wasm 2>&1

# 使用 GDB 和 WASM（wasmtime 开发构建）
wasmtime debug prog.wasm   # 实验性

# 使用 wasm-tools 检查
wasm-tools print prog.wasm | head -50     # 反汇编为 WAT
wasm-tools validate prog.wasm             # 验证 WASM 二进制
```

### 7. 性能配置

```rust
// 高性能嵌入配置
let mut config = Config::default();
config.cranelift_opt_level(OptLevel::SpeedAndSize);
config.parallel_compilation(true);
config.cache_config_load_default()?;    // 已编译模块的磁盘缓存

// 提前编译用于生产环境
// 1. 在构建流水线中预编译
let serialized = module.serialize()?;
std::fs::write("prog.cwasm", &serialized)?;

// 2. 运行时加载预编译版本（零编译开销）
let module = unsafe { Module::deserialize_file(&engine, "prog.cwasm")? };
```

## 相关技能

- 使用 `skills/runtimes/wasm-emscripten` 将 C/C++ 编译为浏览器/WASI 的 WASM
- 使用 `skills/rust/rust-async-internals` 了解 wasmtime Rust 嵌入中的异步模式
- 使用 `skills/runtimes/binary-hardening` 了解 WASM 沙箱的安全考量
