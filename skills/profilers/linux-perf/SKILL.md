---
name: linux-perf
description: Linux perf 性能分析器技能，用于 CPU 性能分析。适用场景：使用 perf record 收集采样剖析数据、生成 perf report、测量硬件计数器（缓存未命中、分支预测失败、IPC）、定位热点函数，或将 perf 数据导入火焰图工具。触发条件：查询涉及 perf、Linux 性能计数器、PMU 事件、离 CPU 分析、perf stat、perf annotate，或 Linux 上基于采样的性能分析。
---

# Linux perf

## 用途

引导代理使用 `perf` 进行 CPU 剖析：采样、硬件计数器测量、热点函数定位，以及与火焰图生成工具的集成。

## 触发场景

- "哪个函数占用了最多 CPU？"
- "如何测量缓存未命中 / IPC？"
- "如何用 `perf` 找到热点？"
- "如何从 perf 数据生成火焰图？"
- "perf 显示 `[unknown]` 或 `[kernel]` 帧"

## 工作流程

### 1. 前提条件

```bash
# 安装
sudo apt install linux-perf    # Debian/Ubuntu（版本匹配）
sudo dnf install perf          # Fedora/RHEL

# 检查权限
# 默认情况下 perf 需要 root 或 paranoid 级别 ≤ 1
cat /proc/sys/kernel/perf_event_paranoid
# 2 = 仅 CPU 统计（非内核），1 = 用户+内核，0 = 全部，-1 = 无限制

# 临时降低（仅当前会话）
sudo sysctl -w kernel.perf_event_paranoid=1

# 持久化设置
echo 'kernel.perf_event_paranoid=1' | sudo tee /etc/sysctl.d/99-perf.conf
sudo sysctl -p /etc/sysctl.d/99-perf.conf
```

编译目标程序时带上调试符号，以获得有用的帧数据：

```bash
gcc -g -O2 -fno-omit-frame-pointer -o prog main.c
# -fno-omit-frame-pointer：基于帧指针的栈展开所必须
# 替代方案：编译时带 DWARF CFI 并使用 --call-graph=dwarf
```

### 2. perf stat — 快速计数器

```bash
# 基本硬件计数器
perf stat ./prog

# 指定特定事件
perf stat -e cache-misses,cache-references,instructions,cycles,branch-misses ./prog

# 挂钟时间对比：N 次运行
perf stat -r 5 ./prog

# 附加到已有进程
perf stat -p 12345 sleep 10
```

解读 `perf stat` 输出：

- **IPC**（每周期指令数）< 1.0：受内存限制或流水线停顿
- **缓存未命中率** > 5%：存在明显缓存压力
- **分支预测失败率** > 5%：分支预测器压力较大

### 3. perf record — 采样

```bash
# 默认：以 1000 Hz 采样（cycles 事件）
perf record -g ./prog

# 指定频率
perf record -F 999 -g ./prog

# 指定事件
perf record -e cache-misses -g ./prog

# 附加到运行中的进程
perf record -F 999 -g -p 12345 sleep 30

# 离 CPU 分析（等待时间）
perf record -e sched:sched_switch -ag sleep 10

# DWARF 调用图（适用于无帧指针的二进制文件）
perf record -F 999 --call-graph=dwarf ./prog

# 保存到命名文件
perf record -o myapp.perf.data -g ./prog
```

### 4. perf report — 交互式分析

```bash
perf report                          # 读取 perf.data
perf report -i myapp.perf.data
perf report --no-children            # 仅自身时间（非累计）
perf report --sort comm,dso,sym      # 按字段排序
perf report --stdio                  # 非交互式文本输出
```

TUI 导航：

- `Enter` — 展开符号
- `a` — 反汇编标注（显示带命中计数的汇编）
- `s` — 显示源码（需要调试信息）
- `d` — 按 DSO（库）过滤
- `t` — 按线程过滤
- `?` — 帮助

### 5. perf annotate — 热点指令

```bash
# 显示带命中百分比的汇编
perf annotate sym_name

# 在 report 中：在符号上按 'a'
# 或直接执行：
perf annotate -i perf.data --symbol=hot_function --stdio
```

`mov` 或 `vmovdqa` 指令上的高命中计数提示该加载处发生了缓存未命中。

### 6. perf top — 实时分析

```bash
# 实时 top，类似 'top' 但针对函数
sudo perf top -g

# 按进程过滤
sudo perf top -p 12345
```

### 7. 导入火焰图

```bash
# 生成 perf script 输出
perf script > out.perf

# 使用 Brendan Gregg 的 FlameGraph 工具
git clone https://github.com/brendangregg/FlameGraph
./FlameGraph/stackcollapse-perf.pl out.perf > out.folded
./FlameGraph/flamegraph.pl out.folded > flamegraph.svg

# 在浏览器中打开 flamegraph.svg
```

参见 `skills/profilers/flamegraphs`，了解火焰图的读取与结果解读。

### 8. 常见问题

| 问题 | 原因 | 解决方法 |
|------|------|---------|
| `Permission denied` | `perf_event_paranoid` 过高 | 降低 paranoid 级别或使用 `sudo` 运行 |
| `[unknown]` 帧 | 缺少帧指针或调试信息 | 使用 `-fno-omit-frame-pointer` 重新编译，或用 `--call-graph=dwarf` |
| `[kernel]` 到处都是 | 内核符号不可见 | 使用 `sudo perf record`；安装 `linux-image-$(uname -r)-dbgsym` |
| `No kallsyms` | 内核符号不可用 | `echo 0 | sudo tee /proc/sys/kernel/kptr_restrict` |
| 短程序报告为空 | 程序退出太快 | 使用 `-F 9999` 或对更长的工作负载进行测量 |
| DWARF 展开慢 | DWARF 栈过大 | 用 `--call-graph dwarf,512` 限制大小 |

### 9. 常用事件

```bash
# 列出所有可用事件
perf list

# 常用硬件事件
cycles
instructions
cache-references
cache-misses
branch-instructions
branch-misses
stalled-cycles-frontend
stalled-cycles-backend

# 软件事件
context-switches
cpu-migrations
page-faults

# 跟踪点（需要 root）
sched:sched_switch
syscalls:sys_enter_read
```

计数器参考及解读指南，参见 [references/events.md](references/events.md)。

## 相关技能

- 使用 `skills/profilers/flamegraphs` 生成 SVG 火焰图并读取结果
- 使用 `skills/profilers/valgrind` 进行缓存模拟和内存剖析
- 使用 `skills/compilers/gcc` 或 `skills/compilers/clang` 从 perf 数据进行 PGO（AutoFDO）
