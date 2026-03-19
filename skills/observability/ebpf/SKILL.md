---
name: ebpf
description: Linux 可观测性和网络的 eBPF 技能。适用场景：使用 libbpf 或 bpftrace 编写 eBPF 程序、挂载 kprobe/tracepoint/XDP 钩子、调试验证器错误、使用 eBPF map，或实现跨内核版本的 CO-RE 可移植性。触发条件：查询 eBPF、bpftool、bpftrace、XDP 程序、libbpf、验证器错误、eBPF map 或使用 BPF 进行内核追踪相关问题。
---

# eBPF

## 用途

指导开发者使用 libbpf、bpftrace 和 bpftool 编写、加载和调试 eBPF 程序。涵盖 map 类型、程序类型、验证器错误、XDP 网络编程，以及 CO-RE 可移植性。

## 触发场景

- "如何编写 eBPF 程序来追踪系统调用？"
- "我的 eBPF 程序遇到验证器错误"
- "如何使用 bpftrace 追踪内核事件？"
- "如何在内核 eBPF 程序和用户态之间共享数据？"
- "如何编写用于包过滤的 XDP 程序？"
- "如何让我的 eBPF 程序跨内核版本可移植（CO-RE）？"

## 工作流程

### 1. 选择合适的工具

```
目标？
├── 单行内核追踪 / 脚本化        → bpftrace
├── 带用户态的生产级 eBPF 程序   → libbpf (C) 或 aya (Rust)
├── 检查已加载的程序和 map       → bpftool
└── 高性能包处理                 → XDP + libbpf
```

### 2. bpftrace — 快速内核追踪

```bash
# 追踪所有 execve 调用，打印进程名和参数
bpftrace -e 'tracepoint:syscalls:sys_enter_execve { printf("%s %s\n", comm, str(args->filename)); }'

# 按进程统计系统调用次数
bpftrace -e 'tracepoint:raw_syscalls:sys_enter { @[comm] = count(); }'

# read() 系统调用延迟直方图
bpftrace -e '
  tracepoint:syscalls:sys_enter_read { @start[tid] = nsecs; }
  tracepoint:syscalls:sys_exit_read  { @us = hist((nsecs - @start[tid]) / 1000); delete(@start[tid]); }'

# 列出可用的 tracepoint
bpftrace -l 'tracepoint:syscalls:*'
bpftrace -l 'kprobe:tcp_*'
```

### 3. libbpf skeleton — 最简 C 程序

```c
// counter.bpf.c — 内核端
#include <vmlinux.h>
#include <bpf/bpf_helpers.h>

struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __type(key, u32);
    __type(value, u64);
    __uint(max_entries, 1024);
} call_count SEC(".maps");

SEC("tracepoint/syscalls/sys_enter_read")
int trace_read(struct trace_event_raw_sys_enter *ctx)
{
    u32 pid = bpf_get_current_pid_tgid() >> 32;
    u64 *cnt = bpf_map_lookup_elem(&call_count, &pid);
    if (cnt)
        (*cnt)++;
    else {
        u64 one = 1;
        bpf_map_update_elem(&call_count, &pid, &one, BPF_ANY);
    }
    return 0;
}

char LICENSE[] SEC("license") = "GPL";
```

```c
// counter.c — 用户态加载器
#include "counter.skel.h"

int main(void) {
    struct counter_bpf *skel = counter_bpf__open_and_load();
    counter_bpf__attach(skel);
    // 读取 map，打印结果
    counter_bpf__destroy(skel);
}
```

```bash
# 使用 libbpf 构建
clang -g -O2 -target bpf -D__TARGET_ARCH_x86 -I/usr/include/bpf \
      -c counter.bpf.c -o counter.bpf.o
bpftool gen skeleton counter.bpf.o > counter.skel.h
gcc -o counter counter.c -lbpf -lelf -lz
```

### 4. eBPF map 类型

| Map 类型 | 键→值 | 适用场景 |
|----------|-----------|----------|
| `BPF_MAP_TYPE_HASH` | 任意→任意 | 按 PID 统计、状态存储 |
| `BPF_MAP_TYPE_ARRAY` | u32→固定 | 配置、按 CPU 索引的指标 |
| `BPF_MAP_TYPE_PERCPU_HASH` | 键→每 CPU 值 | 高频计数器（无锁） |
| `BPF_MAP_TYPE_RINGBUF` | — | 高效的内核→用户态事件传递 |
| `BPF_MAP_TYPE_PERF_EVENT_ARRAY` | — | 遗留的 perf 事件输出 |
| `BPF_MAP_TYPE_LRU_HASH` | 键→值 | 连接追踪、容量有限的存储 |
| `BPF_MAP_TYPE_PROG_ARRAY` | u32→程序 | 尾调用、程序链 |
| `BPF_MAP_TYPE_XSKMAP` | — | AF_XDP socket 重定向 |

新代码推荐使用 `BPF_MAP_TYPE_RINGBUF` 而非 `PERF_EVENT_ARRAY` — 开销更低，支持可变长度记录。

### 5. 验证器错误排查

| 错误信息 | 根本原因 | 修复方案 |
|---------------|-----------|-----|
| `invalid mem access 'scalar'` | 解引用无界指针 | 使用前进行空指针检查 |
| `R0 !read_ok` | 返回时未设置 R0 | 确保所有路径都设置了返回值 |
| `jump out of range` | 跳转目标超出程序末尾 | 重构条件分支 |
| `back-edge detected` | 反向跳转（循环） | 使用 `bpf_loop()` 辅助函数（内核 ≥5.17）或有界循环 |
| `unreachable insn` | return 之后的死代码 | 删除死分支 |
| `invalid indirect read` | 读取未初始化的栈字节 | 零初始化结构体：`struct foo x = {}` |
| `misaligned stack access` | 指针运算导致对齐问题 | 按 `__u64` 边界对齐读取 |

```bash
# 获取详细的验证器日志
bpftool prog load prog.bpf.o /sys/fs/bpf/prog type kprobe \
    2>&1 | head -100

# 检查已加载的程序
bpftool prog list
bpftool prog dump xlated id 42
```

### 6. XDP 程序

```c
// xdp_drop_icmp.bpf.c
#include <vmlinux.h>
#include <bpf/bpf_helpers.h>
#include <bpf/bpf_endian.h>

SEC("xdp")
int xdp_filter(struct xdp_md *ctx)
{
    void *data_end = (void *)(long)ctx->data_end;
    void *data     = (void *)(long)ctx->data;
    struct ethhdr *eth = data;

    if ((void *)(eth + 1) > data_end)
        return XDP_PASS;

    if (bpf_ntohs(eth->h_proto) != ETH_P_IP)
        return XDP_PASS;

    struct iphdr *ip = (void *)(eth + 1);
    if ((void *)(ip + 1) > data_end)
        return XDP_PASS;

    if (ip->protocol == IPPROTO_ICMP)
        return XDP_DROP;

    return XDP_PASS;
}
char LICENSE[] SEC("license") = "GPL";
```

```bash
# 将 XDP 程序挂载到网络接口
ip link set dev eth0 xdp obj xdp_drop_icmp.bpf.o sec xdp
# 移除
ip link set dev eth0 xdp off
# 使用原生（驱动）模式以获得最佳性能
ip link set dev eth0 xdp obj prog.bpf.o sec xdp mode native
```

XDP 返回码：`XDP_PASS`（放行）、`XDP_DROP`（丢弃）、`XDP_TX`（回环发送）、`XDP_REDIRECT`（重定向）。

### 7. CO-RE — 一次编译，到处运行

CO-RE（Compile Once - Run Everywhere）利用 BTF 类型信息在加载时重定位字段访问。

```c
// 使用基于 BTF 的字段访问（CO-RE 感知）
#include <vmlinux.h>        // 由运行中内核的 BTF 生成
#include <bpf/bpf_core_read.h>

SEC("kprobe/tcp_connect")
int trace_connect(struct pt_regs *ctx)
{
    struct sock *sk = (struct sock *)PT_REGS_PARM1(ctx);
    u16 dport = BPF_CORE_READ(sk, __sk_common.skc_dport);
    // BPF_CORE_READ 在加载时重定位字段偏移量
    bpf_printk("connect to port %d\n", bpf_ntohs(dport));
    return 0;
}
```

```bash
# 从运行中的内核生成 vmlinux.h
bpftool btf dump file /sys/kernel/btf/vmlinux format c > vmlinux.h

# 验证 BTF 已启用
ls /sys/kernel/btf/vmlinux
```

完整 map 类型参考，请参阅 [references/ebpf-map-types.md](references/ebpf-map-types.md)。

## 相关技能

- 使用 `skills/observability/ebpf-rust` 编写基于 Aya 框架的 Rust eBPF 程序
- 使用 `skills/profilers/linux-perf` 进行不依赖 eBPF 的 perf 追踪
- 使用 `skills/runtimes/binary-hardening` 进行 seccomp-bpf 系统调用过滤
- 使用 `skills/low-level-programming/linux-kernel-modules` 进行内核模块开发
