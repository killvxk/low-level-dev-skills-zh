---
name: rust-profiling
description: Rust 性能分析技能。适用场景：为 Rust 二进制文件生成火焰图、使用 cargo-llvm-lines 测量单态化膨胀、使用 cargo-bloat 分析二进制大小、使用 Criterion 进行微基准测试，或解读带有内联帧的性能分析结果。触发条件：查询 cargo flamegraph、cargo-bloat、cargo-llvm-lines、Criterion 基准测试、Rust 性能分析，或二进制大小分析。
---

# Rust 性能分析

## 目的

引导 agent 进行 Rust 性能分析：通过 cargo-flamegraph 生成火焰图、二进制大小分析、单态化膨胀测量、Criterion 微基准测试，以及解读带有内联 Rust 帧的性能分析结果。

## 触发场景

- "如何为 Rust 程序生成火焰图？"
- "我的 Rust 二进制文件很大——如何找出原因？"
- "如何编写 Criterion 基准测试？"
- "如何测量单态化膨胀？"
- "Rust 性能低于预期——如何分析？"
- "如何在 Rust 中使用 perf？"

## 工作流程

### 1. 为性能分析构建

```bash
# 带调试符号的 release 构建（可读性能分析所必需）
# Cargo.toml：
[profile.release-with-debug]
inherits = "release"
debug = true

cargo build --profile release-with-debug

# 或快速方式：release + 内联调试信息
CARGO_PROFILE_RELEASE_DEBUG=true cargo build --release
```

### 2. 使用 cargo-flamegraph 生成火焰图

```bash
# 安装
cargo install flamegraph

# Linux：使用 perf（需要 perf_event_paranoid ≤ 1）
sudo sh -c 'echo 1 > /proc/sys/kernel/perf_event_paranoid'
cargo flamegraph --bin myapp -- arg1 arg2

# macOS：使用 DTrace（需要 sudo）
sudo cargo flamegraph --bin myapp -- arg1 arg2

# 分析测试
cargo flamegraph --test mytest -- test_filter

# 分析基准测试
cargo flamegraph --bench mybench -- --bench

# 输出
# 在当前目录生成 flamegraph.svg
# 在浏览器中打开：firefox flamegraph.svg
```

自定义火焰图选项：
```bash
# 更多采样
cargo flamegraph --freq 1000 --bin myapp

# 过滤到特定线程
cargo flamegraph --bin myapp -- args 2>/dev/null

# 直接使用 perf 以获得更多控制
perf record -g -F 999 ./target/release-with-debug/myapp args
perf script | stackcollapse-perf.pl | flamegraph.pl > out.svg
```

### 3. 使用 cargo-bloat 分析二进制大小

```bash
# 安装
cargo install cargo-bloat

# 按大小显示前几个函数
cargo bloat --release -n 20

# 按 crate 显示大小分布
cargo bloat --release --crates

# 仅包含特定 crate
cargo bloat --release --filter myapp

# 比较变更前后
cargo bloat --release --crates > before.txt
# 做出修改
cargo bloat --release --crates > after.txt
diff before.txt after.txt
```

典型输出：
```
 File  .text    Size    Crate Name
 2.4%   3.0% 47.0KiB      std <std macros>
 1.8%   2.3% 35.5KiB   myapp myapp::heavy_module::process
 1.2%   1.5% 23.1KiB    serde serde::de::...
```

### 4. 使用 cargo-llvm-lines 测量单态化膨胀

```bash
# 安装
cargo install cargo-llvm-lines

# 显示 LLVM IR 行数（单态化的代理指标）
cargo llvm-lines --release | head -40

# 仅过滤到你的 crate
cargo llvm-lines --release | grep '^myapp'
```

典型输出：
```
   Lines      Copies  Function name
   85330           1  [LLVM passes]
    7761          92  core::fmt::write
    4672          11  myapp::process::<impl MyTrait for T>
    3201          47  <alloc::vec::Vec<T> as core::ops::Drop>::drop
```

高 `Copies` 数 = 单态化膨胀。修复方式：
```rust
// 之前：泛型，对每个 T 都单态化
fn process<T: AsRef<[u8]>>(data: T) -> usize {
    do_work(data.as_ref())
}

// 之后：薄泛型包装器 + 具体内部函数
fn process<T: AsRef<[u8]>>(data: T) -> usize {
    fn inner(data: &[u8]) -> usize { do_work(data) }
    inner(data.as_ref())
}
```

### 5. Criterion 微基准测试

```toml
# Cargo.toml
[dev-dependencies]
criterion = { version = "0.5", features = ["html_reports"] }

[[bench]]
name = "my_bench"
harness = false
```

```rust
// benches/my_bench.rs
use criterion::{black_box, criterion_group, criterion_main, Criterion, BenchmarkId};

fn bench_process(c: &mut Criterion) {
    // 简单基准测试
    c.bench_function("process 1000 items", |b| {
        let data: Vec<i32> = (0..1000).collect();
        b.iter(|| process(black_box(&data)))  // black_box 防止优化消除
    });
}

fn bench_sizes(c: &mut Criterion) {
    let mut group = c.benchmark_group("process_sizes");

    for size in [100, 1000, 10000].iter() {
        let data: Vec<i32> = (0..*size).collect();
        group.bench_with_input(
            BenchmarkId::from_parameter(size),
            &data,
            |b, data| b.iter(|| process(black_box(data))),
        );
    }
    group.finish();
}

criterion_group!(benches, bench_process, bench_sizes);
criterion_main!(benches);
```

```bash
# 运行所有基准测试
cargo bench

# 运行特定基准测试
cargo bench --bench my_bench

# 带过滤器运行
cargo bench -- process_sizes

# 与基准线对比（保存/加载）
cargo bench -- --save-baseline before
# 做出修改
cargo bench -- --baseline before

# 查看 HTML 报告
open target/criterion/report/index.html
```

### 6. perf 与 Rust（Linux）

```bash
# 记录
perf record -g ./target/release-with-debug/myapp args
perf record -g -F 999 ./target/release-with-debug/myapp args  # 更高频率

# 报告
perf report                     # 交互式 TUI
perf report --stdio --no-call-graph | head -40   # 文本模式

# 注解特定函数
perf annotate myapp::hot_function

# stat（快速计数器）
perf stat ./target/release/myapp args
```

Rust 特定的 perf 技巧：
- 使用 `debug = 1`（仅行表）构建，以更快的速度获得行级归因
- 使用 `RUSTFLAGS="-C force-frame-pointers=yes"` 获得更好的调用图，无需 DWARF 展开
- 禁用 ASLR 以获得可复现的地址：`setarch $(uname -m) -R ./myapp`

### 7. heaptrack / DHAT 分析内存分配

```bash
# heaptrack（Linux）
heaptrack ./target/release/myapp args
heaptrack_print heaptrack.myapp.*.zst | head -50

# DHAT 通过 Valgrind
valgrind --tool=dhat ./target/debug/myapp args
# 用 dh_view.html 打开 dhat-out.*
```

火焰图设置和 Criterion 配置，见 [references/cargo-flamegraph-setup.md](references/cargo-flamegraph-setup.md)。

## 相关技能

- 使用 `skills/rust/rustc-basics` 了解构建配置（调试符号、profile）
- 使用 `skills/profilers/linux-perf` 了解 perf 基础知识
- 使用 `skills/profilers/flamegraphs` 了解如何阅读和解读火焰图 SVG
- 使用 `skills/profilers/valgrind` 了解使用 massif/DHAT 进行内存分配分析
