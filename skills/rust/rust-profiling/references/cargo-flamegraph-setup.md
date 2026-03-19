# cargo-flamegraph 设置与 Criterion 参考

## cargo-flamegraph 设置

### Linux 前置条件

```bash
# 安装 perf
sudo apt-get install linux-tools-common linux-tools-$(uname -r)  # Debian/Ubuntu
sudo dnf install perf                                              # Fedora
sudo pacman -S perf                                                # Arch

# 允许当前用户使用 perf（选择其一）
sudo sh -c 'echo 1 > /proc/sys/kernel/perf_event_paranoid'   # 临时
echo 'kernel.perf_event_paranoid = 1' | sudo tee -a /etc/sysctl.d/perf.conf  # 永久
sudo sysctl -p /etc/sysctl.d/perf.conf

# 允许内核符号
sudo sh -c 'echo 0 > /proc/sys/kernel/kptr_restrict'
```

### macOS 前置条件

macOS 上使用 DTrace。需要完整磁盘访问权限并注意 SIP 问题：

```bash
# 检查 DTrace 是否正常工作
sudo dtrace -n 'BEGIN { exit(0); }'

# 若受 SIP 限制，进入恢复模式并执行：
# csrutil enable --without dtrace
```

### 安装

```bash
cargo install flamegraph

# 火焰图脚本依赖
# Linux：inferno（默认，纯 Rust）
# 或安装 Brendan Gregg 的脚本：
git clone https://github.com/brendangregg/FlameGraph
export PATH="$PATH:/path/to/FlameGraph"
```

### 使用模式

```bash
# 带参数分析二进制文件
cargo flamegraph --bin myapp -- --workers 4 --input data.bin

# 分析特定测试
cargo flamegraph --test integration_tests -- test_name

# 分析基准测试（与 Criterion 对比）
cargo flamegraph --bench my_bench -- --bench benchmark_name

# 分析示例
cargo flamegraph --example my_example

# 自定义频率（采样/秒，越高越精确，开销越大）
cargo flamegraph --freq 997 --bin myapp   # 997 Hz 避免混叠

# 输出到指定文件
cargo flamegraph -o profile.svg --bin myapp

# 自动在浏览器中打开
cargo flamegraph -o /tmp/fg.svg --bin myapp && xdg-open /tmp/fg.svg
```

### 阅读火焰图

```
宽帧  = 更多 CPU 时间
高栈  = 深调用链
平坦顶部 = CPU 实际花费在这里的时间

x 轴：不是时间，而是每个栈层级内按字母顺序排列
y 轴：调用栈深度（底部 = 最先调用）
```

关注点：
- 顶部附近的宽帧（热叶节点——CPU 实际花费时间的地方）
- 意外的 std/alloc 帧（过度分配）
- 在紧密循环中出现的许多细 `<closure>` 帧（闭包开销）

## Criterion 参考

### 基准测试结构

```rust
use criterion::{
    black_box, criterion_group, criterion_main,
    Criterion, BenchmarkId, Throughput,
};
use std::time::Duration;

fn bench_throughput(c: &mut Criterion) {
    let mut group = c.benchmark_group("throughput");

    // 设置测量时间和采样数量
    group.measurement_time(Duration::from_secs(10));
    group.sample_size(100);

    for size in [1024usize, 4096, 65536] {
        let data = vec![0u8; size];

        // 以字节/秒报告吞吐量
        group.throughput(Throughput::Bytes(size as u64));
        group.bench_with_input(
            BenchmarkId::from_parameter(size),
            &data,
            |b, data| b.iter(|| process(black_box(data))),
        );
    }
    group.finish();
}
```

### 统计配置

```rust
fn configure(c: &mut Criterion) -> &mut Criterion {
    c.measurement_time(Duration::from_secs(10))  // 测量持续时间
     .sample_size(200)                            // 采样迭代次数
     .warm_up_time(Duration::from_secs(3))        // 测量前的预热时间
     .noise_threshold(0.05)                       // 5% 噪声阈值
     .significance_level(0.05)                    // p 值阈值
     .confidence_level(0.95)                      // 置信区间宽度
}
```

### 自定义测量（挂钟时间 vs CPU 时间）

```rust
use criterion::measurement::WallTime;

// 默认是 WallTime。对于无 I/O 的 CPU 密集型场景，通常足够。
// 对于异步基准测试，使用 tokio 的运行时：

fn bench_async(c: &mut Criterion) {
    let rt = tokio::runtime::Runtime::new().unwrap();
    c.bench_function("async_op", |b| {
        b.to_async(&rt).iter(|| async_operation())
    });
}
```

### 比较结果

```bash
# 保存基准线
cargo bench -- --save-baseline main-branch

# 切换分支并比较
git checkout my-feature
cargo bench -- --baseline main-branch
```

输出示例：
```
process/1024            time:   [12.345 µs 12.456 µs 12.567 µs]
                        change: [-5.2312% -4.8956% -4.5600%] (p = 0.00 < 0.05)
                        Performance has improved.
```

### Criterion 与 Async（Tokio）

```toml
[dev-dependencies]
criterion = { version = "0.5", features = ["async_tokio"] }
tokio = { version = "1", features = ["full"] }
```

```rust
use criterion::async_executor::TokioExecutor;

fn bench_async(c: &mut Criterion) {
    c.bench_function("async_fn", |b| {
        b.to_async(TokioExecutor).iter(|| async {
            async_fn(black_box(42)).await
        })
    });
}
```
