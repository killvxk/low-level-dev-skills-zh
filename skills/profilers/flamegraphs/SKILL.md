---
name: flamegraphs
description: 火焰图（Flamegraph）生成与解读技能。适用场景：将 perf、Valgrind Callgrind 或其他分析器的输出转换为 SVG 火焰图（使用 Brendan Gregg 的 FlameGraph 工具集），或通过阅读火焰图来识别性能瓶颈。触发条件：查询火焰图、stackcollapse、flamegraph.svg、识别热点帧、宽帧与高帧，或性能可视化相关问题。
---

# 火焰图

## 用途

指导开发者完成从分析器数据到 SVG 火焰图的完整流程，并教授如何解读火焰图以驱动具体的优化决策。

## 触发场景

- "如何从 perf 数据生成火焰图？"
- "如何读懂火焰图？"
- "火焰图中出现宽帧——这意味着什么？"
- "如何从 Callgrind 生成火焰图？"
- "我想对比两个火焰图（优化前后）"

## 工作流程

### 1. 安装 FlameGraph 工具集

```bash
git clone https://github.com/brendangregg/FlameGraph
# 无需安装；脚本直接在仓库中使用
export PATH=$PATH:/path/to/FlameGraph
```

### 2. perf → 火焰图（最常见路径）

```bash
# 步骤 1：采集数据
perf record -F 999 -g -o perf.data ./prog

# 步骤 2：生成脚本输出
perf script -i perf.data > out.perf

# 步骤 3：折叠调用栈
stackcollapse-perf.pl out.perf > out.folded

# 步骤 4：生成 SVG
flamegraph.pl out.folded > flamegraph.svg

# 步骤 5：查看
xdg-open flamegraph.svg     # Linux
open flamegraph.svg          # macOS
```

一行命令：

```bash
perf record -F 999 -g ./prog && perf script | stackcollapse-perf.pl | flamegraph.pl > fg.svg
```

### 3. 差分火焰图（优化前后对比）

```bash
# 采集两份分析数据
perf record -g -o before.data ./prog_old
perf record -g -o after.data ./prog_new

# 折叠调用栈
perf script -i before.data | stackcollapse-perf.pl > before.folded
perf script -i after.data  | stackcollapse-perf.pl > after.folded

# 差分（红色 = 性能退化，蓝色 = 性能提升）
difffolded.pl before.folded after.folded | flamegraph.pl > diff.svg
```

### 4. Callgrind → 火焰图

```bash
valgrind --tool=callgrind --callgrind-out-file=cg.out ./prog
stackcollapse-callgrind.pl cg.out | flamegraph.pl > fg.svg
```

### 5. 其他分析器输入

```bash
# Go pprof
go tool pprof -raw -output=prof.txt prog
stackcollapse-go.pl prof.txt | flamegraph.pl > fg.svg

# DTrace
dtrace -x ustackframes=100 -n 'profile-99 /execname=="prog"/ { @[ustack()] = count(); }' \
  -o out.stacks sleep 10
stackcollapse.pl out.stacks | flamegraph.pl > fg.svg

# Java（async-profiler）
async-profiler -d 30 -f out.collapsed PID
flamegraph.pl out.collapsed > fg.svg
```

### 6. 读懂火焰图

火焰图是调用栈的可视化表示：

- **X 轴**：CPU 时间占比（不是时间顺序）— 越宽 = 耗时越多
- **Y 轴**：调用栈深度 — 越高 = 调用链越深
- **颜色**：随机（无实际含义）— 差分模式除外

**关注点：**

| 视觉特征 | 含义 | 行动建议 |
|---------|---------|--------|
| 底部宽帧 | 该函数本身是热点 | 优化该函数 |
| 宽帧上方有许多细高柱 | 调用了许多不同的被调函数 | 热点在于分发；减少调用开销 |
| 非常高的栈，底部很宽 | 深层递归 | 检查递归深度；考虑迭代实现 |
| 顶部平台 | 没有被调函数的叶函数 | 这里才是真正的热点 |
| 许多窄而相同的栈 | 多线程执行相同工作 | 考虑并行化或批处理 |

**找到可操作的热点：**

1. 找到最宽的顶部帧（上方没有或只有很窄的子帧）
2. 那里就是 CPU 时间实际消耗的地方
3. 向下追溯，理解是什么调用了它以及为何调用

**差分火焰图：**

- 红色帧：新分析中耗时更多（性能退化）
- 蓝色帧：新分析中耗时更少（性能提升）
- 只在一个分析中存在的帧显示为纯色

### 7. flamegraph.pl 选项

```bash
flamegraph.pl --title "My App" \
              --subtitle "Release build, workload X" \
              --width 1600 \
              --height 16 \
              --minwidth 0.5 \
              --colors java \
              out.folded > fg.svg
```

| 选项 | 效果 |
|--------|--------|
| `--title` | SVG 标题 |
| `--width` | 宽度（像素） |
| `--height` | 帧高度（像素） |
| `--minwidth` | 忽略宽度小于 N% 的帧（减少杂乱） |
| `--colors` | 调色板：`hot`（默认）、`mem`、`io`、`java`、`js`、`perl`、`red`、`green`、`blue` |
| `--inverted` | 倒置图（根在顶部的冰柱图） |
| `--reverse` | 反转调用栈 |
| `--cp` | 一致调色板（相同函数跨 SVG 颜色一致） |

## 参考资料

工具安装、stackcollapse 脚本和调色板选项，请参阅 [references/tools.md](references/tools.md)。

## 相关技能

- 使用 `skills/profilers/linux-perf` 采集 perf 数据
- 使用 `skills/profilers/valgrind` 采集 Callgrind 数据
- 使用 `skills/compilers/clang` 基于采样分析数据进行 LLVM PGO 优化
