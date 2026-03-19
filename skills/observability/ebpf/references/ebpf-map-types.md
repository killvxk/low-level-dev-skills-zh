# eBPF Map 类型参考

来源：https://docs.kernel.org/bpf/maps.html

## 目录

1. [核心 Map 类型](#核心-map-类型)
2. [Map 操作](#map-操作)
3. [Ringbuf 与 Perf Event Array 对比](#ringbuf-与-perf-event-array-对比)
4. [Map 固定（Pinning）](#map-固定pinning)

## 核心 Map 类型

| 类型 | 最大键 | 最大值 | 说明 |
|------|---------|-----------|-------|
| `BPF_MAP_TYPE_HASH` | 512 字节 | 65536 字节 | 通用哈希表 |
| `BPF_MAP_TYPE_ARRAY` | u32 | 65536 字节 | 固定大小，预分配，零初始化 |
| `BPF_MAP_TYPE_PROG_ARRAY` | u32 | 4 字节（prog fd） | 尾调用表 |
| `BPF_MAP_TYPE_PERF_EVENT_ARRAY` | u32 | 4 字节 | 每 CPU 的 perf 环形缓冲区 |
| `BPF_MAP_TYPE_PERCPU_HASH` | 512 字节 | 65536 字节 | 每 CPU 值，无需加锁 |
| `BPF_MAP_TYPE_PERCPU_ARRAY` | u32 | 65536 字节 | 每 CPU 数组 |
| `BPF_MAP_TYPE_STACK_TRACE` | u32 | 栈 ID | 栈追踪存储 |
| `BPF_MAP_TYPE_CGROUP_ARRAY` | u32 | 4 字节 | cgroup 文件描述符 |
| `BPF_MAP_TYPE_LRU_HASH` | 512 字节 | 65536 字节 | LRU 淘汰策略（内核 ≥4.10） |
| `BPF_MAP_TYPE_LRU_PERCPU_HASH` | 512 字节 | 65536 字节 | 每 CPU LRU 哈希表 |
| `BPF_MAP_TYPE_LPM_TRIE` | 可变 | 65536 字节 | 最长前缀匹配（适合 IP 地址） |
| `BPF_MAP_TYPE_ARRAY_OF_MAPS` | u32 | 4 字节（map fd） | 嵌套 map（map-in-map） |
| `BPF_MAP_TYPE_HASH_OF_MAPS` | 512 字节 | 4 字节（map fd） | 嵌套 map（map-in-map） |
| `BPF_MAP_TYPE_DEVMAP` | u32 | 4 字节 | XDP 设备重定向 |
| `BPF_MAP_TYPE_SOCKMAP` | u32 | 4 字节 | socket 重定向（BPF_SK_MSG） |
| `BPF_MAP_TYPE_CPUMAP` | u32 | 4 字节 | XDP CPU 重定向 |
| `BPF_MAP_TYPE_XSKMAP` | u32 | 4 字节 | AF_XDP socket 重定向 |
| `BPF_MAP_TYPE_SOCKHASH` | 可变 | 4 字节 | socket 哈希重定向 |
| `BPF_MAP_TYPE_CGROUP_STORAGE` | cgroup id | 65536 字节 | 每 cgroup 存储 |
| `BPF_MAP_TYPE_RINGBUF` | — | — | 共享环形缓冲区（内核 ≥5.8） |
| `BPF_MAP_TYPE_INODE_STORAGE` | inode 指针 | 65536 字节 | 每 inode 本地存储 |
| `BPF_MAP_TYPE_TASK_STORAGE` | task 指针 | 65536 字节 | 每任务本地存储 |
| `BPF_MAP_TYPE_BLOOM_FILTER` | — | — | 概率性成员测试 |

## Map 操作

### eBPF 程序中（内核端）

```c
// 查找
void *bpf_map_lookup_elem(void *map, const void *key);

// 更新（flags：BPF_ANY, BPF_NOEXIST, BPF_EXIST）
int bpf_map_update_elem(void *map, const void *key, const void *value, u64 flags);

// 删除
int bpf_map_delete_elem(void *map, const void *key);

// 原子加法（仅 ARRAY 和 PERCPU_ARRAY 支持）
// 使用 __sync_fetch_and_add() 进行原子递增
```

### 用户态（libbpf）

```c
#include <bpf/libbpf.h>

struct bpf_map *map = bpf_object__find_map_by_name(obj, "my_map");
int map_fd = bpf_map__fd(map);

// 查找
bpf_map_lookup_elem(map_fd, &key, &value);

// 更新
bpf_map_update_elem(map_fd, &key, &value, BPF_ANY);

// 删除
bpf_map_delete_elem(map_fd, &key);

// 遍历所有键
void *prev_key = NULL;
while (bpf_map_get_next_key(map_fd, prev_key, &key) == 0) {
    bpf_map_lookup_elem(map_fd, &key, &value);
    prev_key = &key;
}
```

## Ringbuf 与 Perf Event Array 对比

| 特性 | BPF_MAP_TYPE_RINGBUF | BPF_MAP_TYPE_PERF_EVENT_ARRAY |
|---------|---------------------|-------------------------------|
| 内核版本要求 | ≥5.8 | ≥4.3 |
| 内存共享方式 | 单个共享缓冲区 | 每 CPU 独立缓冲区 |
| 可变长度记录 | 支持 | 支持（带填充） |
| 开销 | 较低 | 较高 |
| 顺序保证 | 跨 CPU 保序 | 不保序 |
| API | `bpf_ringbuf_reserve/submit` | `bpf_perf_event_output` |

```c
// Ringbuf 用法（推荐）
struct {
    __uint(type, BPF_MAP_TYPE_RINGBUF);
    __uint(max_entries, 256 * 1024); // 256KB
} events SEC(".maps");

SEC("tracepoint/syscalls/sys_enter_read")
int trace(void *ctx)
{
    struct event *e = bpf_ringbuf_reserve(&events, sizeof(*e), 0);
    if (!e) return 0;
    e->pid = bpf_get_current_pid_tgid() >> 32;
    bpf_get_current_comm(&e->comm, sizeof(e->comm));
    bpf_ringbuf_submit(e, 0);
    return 0;
}
```

## Map 固定（Pinning）

将 map 固定到 BPF 文件系统以在程序间共享：

```bash
# 通过 bpftool 固定
bpftool map pin id 42 /sys/fs/bpf/my_map

# 在 libbpf 中加载已固定的 map
int map_fd = bpf_obj_get("/sys/fs/bpf/my_map");

# 如需挂载 bpffs
mount -t bpf bpf /sys/fs/bpf
```

在 BPF C 代码中固定 map（libbpf skeleton 会自动固定）：

```c
struct {
    __uint(type, BPF_MAP_TYPE_HASH);
    __uint(max_entries, 1024);
    __type(key, u32);
    __type(value, u64);
    __uint(pinning, LIBBPF_PIN_BY_NAME); // 固定到 /sys/fs/bpf/<name>
} my_map SEC(".maps");
```
