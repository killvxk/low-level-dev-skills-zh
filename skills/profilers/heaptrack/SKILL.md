---
name: heaptrack
description: Linux 堆内存分析器 heaptrack 技能。适用场景：追踪堆分配、查找内存泄漏、测量堆内存峰值、识别分配热点，或对比两次运行之间的分配行为差异。触发条件：查询 heaptrack、堆分析、内存分配分析、heaptrack_print、分配热点或使用 heaptrack 进行内存泄漏检测相关问题。
---

# heaptrack

## 用途

指导开发者在 Linux 上使用 heaptrack 进行堆分配分析：录制分配追踪、使用 heaptrack_print 分析、识别泄漏和热点，以及对比多次运行结果。

## 触发场景

- "如何找到 C++ 程序中的内存分配热点？"
- "我的程序内存使用过多——如何找到原因？"
- "如何使用 heaptrack 检测内存泄漏？"
- "heaptrack 是什么，它与 Valgrind massif 有何不同？"
- "如何对比两个程序版本的内存使用？"
- "heaptrack_print 输出——如何解读？"

## 工作流程

### 1. 安装

```bash
# Ubuntu/Debian
sudo apt-get install heaptrack heaptrack-gui

# Fedora
sudo dnf install heaptrack

# Arch
sudo pacman -S heaptrack

# 从源码构建
git clone https://github.com/KDE/heaptrack.git
cmake -S heaptrack -B heaptrack-build -DCMAKE_BUILD_TYPE=Release
cmake --build heaptrack-build -j$(nproc)
```

### 2. 基本用法

```bash
# 分析程序（生成 heaptrack.<prog>.<pid>.zst）
heaptrack ./myapp arg1 arg2

# 附加到正在运行的进程
heaptrack --pid 12345

# 分析追踪文件
heaptrack_print heaptrack.myapp.12345.zst

# GUI 分析（需安装 heaptrack-gui）
heaptrack_gui heaptrack.myapp.12345.zst
```

### 3. 构建以获得更好的分析效果

```bash
# 构建时包含调试符号（获得可读的回溯信息的必要条件）
cmake -S . -B build -DCMAKE_BUILD_TYPE=RelWithDebInfo
cmake --build build

# 然后进行分析
heaptrack ./build/myapp
```

### 4. 解读 heaptrack_print 输出

```bash
heaptrack_print heaptrack.myapp.*.zst 2>/dev/null
```

关键部分：

```text
total runtime: 2.34s
calls to allocation functions: 145,234 (62,064/s)
temporary allocations: 89,123 (38,087/s)
peak heap memory consumption: 45.23MB
peak RSS (including heap): 78.45MB
total memory leaked: 2.34MB

# 分配热点排名（按峰值内存）
hotspot 1: 12.34MB peak
  myapp::cache::Cache::insert(...)
    at src/cache.cpp:142
  ...

# 泄漏分配排名
leak 1: 2.34MB leaked in 1,234 allocations
  myapp::connection::Connection::new(...)
    at src/connection.cpp:67
```

| 指标 | 含义 |
|--------|---------|
| `total memory leaked` | 分配后从未释放的内存 |
| `peak heap consumption` | 任意时刻的最大活跃堆内存 |
| `temporary allocations` | 在同一调用栈中分配后即释放的内存 |
| `calls to allocation functions` | malloc/new/realloc 的总调用次数 |

### 5. 过滤与分析选项

```bash
# 显示前 N 个热点
heaptrack_print -p 10 heaptrack.myapp.*.zst  # 前 10 个热点

# 生成火焰图数据
heaptrack_print -f heaptrack.myapp.*.zst > alloc.folded
flamegraph.pl alloc.folded > alloc.svg

# 仅显示泄漏分配
heaptrack_print -l heaptrack.myapp.*.zst

# 显示超过阈值的分配
heaptrack_print --min-cost 1048576 heaptrack.myapp.*.zst  # 仅显示 >1MB 的分配

# 简短摘要
heaptrack_print -s heaptrack.myapp.*.zst
```

### 6. 对比两次运行

```bash
# 录制基线
heaptrack ./myapp --config baseline.conf
mv heaptrack.myapp.*.zst before.zst

# 修改代码后再次录制
heaptrack ./myapp --config new.conf
mv heaptrack.myapp.*.zst after.zst

# 对比（显示热点差异）
heaptrack_print before.zst | head -20 > before.txt
heaptrack_print after.zst  | head -20 > after.txt
diff before.txt after.txt
```

### 7. heaptrack 与 Valgrind massif 对比

| 特性 | heaptrack | Valgrind massif |
|---------|-----------|-----------------|
| 开销 | ~2-3x | ~20x |
| 输出 | 压缩追踪 + GUI | 文本/ms_print |
| 泄漏检测 | 支持 | 支持 |
| 峰值追踪 | 支持 | 支持 |
| 时间维度视图 | 支持（GUI） | 支持（ms_print） |
| 平台支持 | 仅 Linux | Linux、macOS |
| 需要重新编译 | 不需要 | 不需要 |
| 调用图 | 完整调用栈 | 完整调用栈 |

大多数情况下推荐使用 heaptrack；若需要跨平台可移植性或详细的快照对比，则使用 massif。

### 8. 与 Rust 集成

heaptrack 在 Rust 二进制使用系统分配器时可正常工作：

```rust
// Rust：使用系统分配器，使 heaptrack 能够拦截
use std::alloc::System;
#[global_allocator]
static A: System = System;
```

```bash
# 分析 Rust 二进制
cargo build --release
heaptrack ./target/release/myapp

# 注意：调试符号可提升回溯信息的可读性
cargo build --profile release-with-debug
heaptrack ./target/release-with-debug/myapp
```

关于 heaptrack_print 输出参考和 GUI 用法，请参阅 [references/heaptrack-analysis.md](references/heaptrack-analysis.md)。

## 相关技能

- 使用 `skills/profilers/valgrind` 进行 Memcheck（正确性检查）和 massif（替代堆分析器）
- 使用 `skills/profilers/linux-perf` 与内存分析同步进行 CPU 分析
- 使用 `skills/rust/rust-profiling` 了解 Rust 特定的分配分析方法
- 使用 `skills/runtimes/sanitizers` — ASan LeakSanitizer 在无分析开销的情况下检测泄漏
