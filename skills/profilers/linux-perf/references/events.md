# Linux perf 事件参考

来源：<https://perf.wiki.kernel.org/index.php/Main_Page>
来源：<https://man7.org/linux/man-pages/man1/perf-stat.1.html>

## 目录

1. [硬件事件](#硬件事件)
2. [软件事件](#软件事件)
3. [跟踪点](#跟踪点)
4. [指标解读](#指标解读)

---

## 硬件事件

这些事件映射到硬件 PMU（性能监控单元）计数器，可用性取决于 CPU 型号。

| 事件 | 含义 |
|------|------|
| `cycles` | CPU 时钟周期 |
| `instructions` | 已退休的指令数 |
| `cache-references` | L1D 缓存访问次数 |
| `cache-misses` | L1D 缓存未命中次数 |
| `branch-instructions` | 已执行的分支指令数 |
| `branch-misses` | 分支预测失败次数 |
| `bus-cycles` | 总线周期数 |
| `stalled-cycles-frontend` | 前端取指停顿周期数 |
| `stalled-cycles-backend` | 后端等待执行单元停顿周期数 |
| `ref-cycles` | 参考（未缩放）周期数 |

### 原始 PMU 事件（Intel Skylake 示例）

```bash
# L2 未命中
perf stat -e r412e ./prog

# LLC（L3）未命中
perf stat -e r2b4 ./prog

# DTLB 未命中
perf stat -e r08085 ./prog

# 内存带宽（近似值）
perf stat -e 'cpu/event=0xd1,umask=0x20/u' ./prog
```

使用 `ocperf.py` 或 Intel PMU 工具获取命名别名。

---

## 软件事件

这些事件由内核在软件层面追踪，不依赖硬件 PMU。

| 事件 | 含义 |
|------|------|
| `cpu-clock` | CPU 时钟（软件定时器） |
| `task-clock` | 任务在 CPU 上的时间 |
| `page-faults` | 总缺页次数（次要 + 主要） |
| `minor-faults` | 次要缺页（页在内存中但未映射） |
| `major-faults` | 主要缺页（需从磁盘读取页） |
| `context-switches` | 主动 + 被动上下文切换次数 |
| `cpu-migrations` | 进程迁移到不同 CPU 的次数 |
| `alignment-faults` | 未对齐内存访问次数 |
| `emulation-faults` | 需要模拟的指令次数 |

---

## 跟踪点

需要 root 权限（`perf_event_paranoid` ≤ 0 或使用 `sudo`）。

```bash
# 列出所有跟踪点
perf list tracepoint

# 调度器
sched:sched_switch
sched:sched_wakeup
sched:sched_process_fork

# 系统调用
syscalls:sys_enter_read
syscalls:sys_exit_read
syscalls:sys_enter_write

# 块 I/O
block:block_rq_issue
block:block_rq_complete

# 网络
net:netif_receive_skb
net:net_dev_xmit
```

---

## 指标解读

| 指标 | 计算公式 | 解读 |
|------|---------|------|
| IPC | `instructions / cycles` | < 1.0：停顿；> 2.0：优化良好 |
| CPI | `cycles / instructions` | IPC 的倒数 |
| 缓存未命中率 | `cache-misses / cache-references` | > 10%：显著问题 |
| 分支预测失败率 | `branch-misses / branch-instructions` | > 5%：值得关注 |
| 前端停顿占比 | `stalled-cycles-frontend / cycles` | > 20%：指令取指瓶颈 |
| 后端停顿占比 | `stalled-cycles-backend / cycles` | > 20%：执行瓶颈 |

### 瓶颈诊断

- **低 IPC + 高后端停顿 + 高缓存未命中** → 受内存带宽限制；改善数据局部性
- **低 IPC + 高前端停顿** → 指令缓存压力；分离冷热代码，启用 PGO
- **高分支预测失败率** → 不可预测的分支；对数据排序，使用剖析引导的分支提示
- **主要缺页次数多** → 内存抖动；减少工作集或增加物理内存
