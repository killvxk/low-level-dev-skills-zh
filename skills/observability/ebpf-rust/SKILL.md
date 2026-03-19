---
name: ebpf-rust
description: 使用 Aya 框架编写 Rust eBPF 程序的技能。适用场景：使用 aya-bpf 和 aya-log 编写 eBPF 程序、定义 BPF map 类型、与 tokio 用户态集成、在内核与用户态之间共享 map，或调试 Aya 的编译和加载错误。触发条件：查询 Aya、aya-bpf、Rust eBPF、aya-log、在 Rust 中编写 eBPF，或使用 tokio 的 BPF 程序相关问题。
---

# eBPF 与 Rust（Aya）

## 用途

指导开发者使用 Aya 框架在 Rust 中构建生产级 eBPF 程序：使用 `aya-bpf` 编写内核侧 BPF 代码、使用 `aya-log` 实现结构化日志、在 BPF 和用户态之间共享 map，以及与异步 tokio 集成。

## 触发场景

- "如何用 Rust 编写 eBPF 程序？"
- "如何使用 Aya 框架？"
- "如何在 Rust 中的内核和用户态之间共享 BPF map？"
- "如何在 Rust 的 BPF 程序中输出日志？"
- "我的 Aya 程序加载失败——如何调试？"
- "如何将 eBPF 程序与 tokio 集成？"

## 工作流程

### 1. 项目初始化

```bash
# 安装 aya-tool（从 vmlinux BTF 生成绑定）
cargo install aya-tool

# 从模板创建新的 Aya 项目
cargo install cargo-generate
cargo generate https://github.com/aya-rs/aya-template

# 工作空间布局（生成后）
# my-ebpf/
# ├── my-ebpf-ebpf/    <- 内核侧 crate（目标：bpf）
# ├── my-ebpf/         <- 用户态 crate（在宿主机上运行）
# └── xtask/           <- 构建辅助（cargo xtask build/run）
```

```bash
# 构建两端代码
cargo xtask build-ebpf          # 构建 BPF 对象
cargo xtask run                 # 构建 + 以 sudo 运行
```

### 2. 内核侧 BPF 程序

```rust
// my-ebpf-ebpf/src/main.rs
#![no_std]
#![no_main]

use aya_bpf::{
    macros::{map, tracepoint},
    maps::HashMap,
    programs::TracePointContext,
    helpers::bpf_get_current_pid_tgid,
};
use aya_log_ebpf::info;

#[map]
static CALL_COUNT: HashMap<u32, u64> = HashMap::with_max_entries(1024, 0);

#[tracepoint]
pub fn trace_read(ctx: TracePointContext) -> u32 {
    let pid = (bpf_get_current_pid_tgid() >> 32) as u32;

    // 查找或插入
    match unsafe { CALL_COUNT.get(&pid) } {
        Some(count) => {
            let _ = CALL_COUNT.insert(&pid, &(count + 1), 0);
        }
        None => {
            let _ = CALL_COUNT.insert(&pid, &1u64, 0);
        }
    }

    info!(&ctx, "read() called by pid {}", pid);
    0
}

#[panic_handler]
fn panic(_info: &core::panic::PanicInfo) -> ! {
    unsafe { core::hint::unreachable_unchecked() }
}
```

### 3. 使用 tokio 的用户态加载器

```rust
// my-ebpf/src/main.rs
use aya::{Bpf, programs::TracePoint, maps::HashMap};
use aya_log::BpfLogger;
use tokio::signal;

#[tokio::main]
async fn main() -> anyhow::Result<()> {
    // 加载编译好的 BPF 对象（构建时嵌入）
    let mut bpf = Bpf::load(include_bytes_aligned!(
        "../../target/bpf/my-ebpf-ebpf.bpf.o"
    ))?;

    // 初始化 BPF 程序的结构化日志
    BpfLogger::init(&mut bpf)?;

    // 挂载 tracepoint
    let program: &mut TracePoint = bpf.program_mut("trace_read").unwrap().try_into()?;
    program.load()?;
    program.attach("syscalls", "sys_enter_read")?;

    // 读取共享 map
    let map: HashMap<_, u32, u64> = HashMap::try_from(bpf.map("CALL_COUNT").unwrap())?;

    // 等待 Ctrl+C
    signal::ctrl_c().await?;

    // 打印最终统计
    for (pid, count) in map.iter().filter_map(|r| r.ok()) {
        println!("PID {}: {} reads", pid, count);
    }
    Ok(())
}
```

### 4. Aya 中的 Map 类型

```rust
use aya_bpf::maps::{HashMap, Array, RingBuf, PerfEventArray, LruHashMap};

// 哈希表
#[map]
static MY_MAP: HashMap<u32, u64> = HashMap::with_max_entries(1024, 0);

// 环形缓冲区（推荐用于事件传递）
#[map]
static EVENTS: RingBuf = RingBuf::with_byte_size(256 * 1024, 0);

// LRU 哈希表（连接追踪）
#[map]
static CONNS: LruHashMap<u32, ConnInfo> = LruHashMap::with_max_entries(10000, 0);

// 内核侧通过 RingBuf 发送事件
if let Ok(mut entry) = unsafe { EVENTS.reserve::<MyEvent>(0) } {
    entry.write(MyEvent { pid, ts });
    entry.submit(0);
}
```

```rust
// 用户态读取 RingBuf 事件
use aya::maps::RingBuf;
use tokio::io::unix::AsyncFd;

let ring = RingBuf::try_from(bpf.take_map("EVENTS").unwrap())?;
let mut ring = AsyncFd::new(ring)?;

loop {
    let mut guard = ring.readable_mut().await?;
    let rb = guard.get_inner_mut();
    while let Some(item) = rb.next() {
        let event: &MyEvent = unsafe { &*(item.as_ptr() as *const MyEvent) };
        println!("Event from PID {}", event.pid);
    }
    guard.clear_ready();
}
```

### 5. 支持的程序类型

| Aya 宏 | 程序类型 | 挂载目标 |
|-----------|-------------|---------------|
| `#[tracepoint]` | Tracepoint | `"syscalls", "sys_enter_read"` |
| `#[kprobe]` | kprobe | 函数名 |
| `#[kretprobe]` | kretprobe | 函数名 |
| `#[uprobe]` | uprobe | 用户态二进制 + 偏移量 |
| `#[xdp]` | XDP | 网络接口 |
| `#[tc]` | TC（流量控制） | 网络设备 + 方向 |
| `#[socket_filter]` | Socket 过滤器 | 原始 socket fd |
| `#[perf_event]` | Perf 事件 | perf_event fd |
| `#[lsm]` | LSM 钩子 | 安全钩子名称 |
| `#[sk_msg]` | Sockmap | socket map |

### 6. 生成内核类型绑定

```bash
# 从运行中内核的 BTF 生成绑定
aya-tool generate task_struct > src/vmlinux.rs

# 或使用 btf_type_tag 和 CO-RE
# aya-bpf 通过 bpf_core_read! 宏支持 CO-RE
```

```rust
// Aya 中的 CO-RE 字段访问
use aya_bpf::helpers::bpf_core_read;

let dport: u16 = unsafe {
    bpf_core_read!(sk, __sk_common.skc_dport)?
};
```

### 7. 调试加载失败

```bash
# 检查验证器错误（Aya 将其作为 Rust 错误抛出）
# 使用 RUST_LOG=debug 获取详细输出
RUST_LOG=debug cargo xtask run 2>&1 | grep -A 20 "verifier"

# 检查 BTF 信息
bpftool btf dump file /sys/kernel/btf/vmlinux | grep task_struct

# 加载后检查已注册的程序
bpftool prog list
bpftool prog dump xlated name trace_read
```

| 错误 | 原因 | 修复方案 |
|-------|-------|-----|
| `invalid mem access` | 无界指针解引用 | 读取前添加空指针检查 |
| `Type not found` | BTF 与内核不匹配 | 重新生成 vmlinux 绑定 |
| `Permission denied` | 缺少 CAP_BPF 或 CAP_SYS_ADMIN | 使用 `sudo` 运行或设置 capability |
| `map already exists` | map 已固定，名称冲突 | 取消固定或重命名 map |

## 相关技能

- 使用 `skills/observability/ebpf` 编写基于 libbpf 的 C 语言 eBPF 程序
- 使用 `skills/rust/rust-async-internals` 了解用户态使用的 tokio 异步模式
- 使用 `skills/rust/rust-unsafe` 了解 BPF 辅助函数中的 unsafe 代码模式
