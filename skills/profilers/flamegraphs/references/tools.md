# 火焰图工具参考

来源：<https://github.com/brendangregg/FlameGraph>
来源：<https://www.brendangregg.com/flamegraphs.html>

## 目录

1. [FlameGraph 脚本](#flamegraph-脚本)
2. [各分析器的 stackcollapse 脚本](#各分析器的-stackcollapse-脚本)
3. [flamegraph.pl 选项](#flamegraphpl-选项)
4. [差分火焰图](#差分火焰图)
5. [替代火焰图工具](#替代火焰图工具)
6. [图形模式快速参考](#图形模式快速参考)

---

## FlameGraph 脚本

所有脚本来自：`git clone https://github.com/brendangregg/FlameGraph`

| 脚本 | 用途 |
|--------|---------|
| `stackcollapse-perf.pl` | 折叠 `perf script` 输出 |
| `stackcollapse-callgrind.pl` | 折叠 Valgrind Callgrind 输出 |
| `stackcollapse-gprof.pl` | 折叠 `gprof` 输出 |
| `stackcollapse-go.pl` | 折叠 Go pprof 原始输出 |
| `stackcollapse-stap.pl` | 折叠 SystemTap 输出 |
| `stackcollapse-dtrace.pl` | 折叠 DTrace 调用栈 |
| `stackcollapse-jstack.pl` | 折叠 Java jstack 输出 |
| `stackcollapse-ljp.pl` | 折叠 Lightweight Java Profiler 输出 |
| `stackcollapse.pl` | 通用折叠（DTrace 格式） |
| `flamegraph.pl` | 生成 SVG 火焰图 |
| `difffolded.pl` | 差分两个折叠栈文件 |
| `record-test.sh` | perf 采集示例脚本 |

---

## 各分析器的 stackcollapse 脚本

### Linux perf

```bash
perf record -F 999 -g -o perf.data ./prog
perf script -i perf.data > out.perf
stackcollapse-perf.pl out.perf > out.folded
flamegraph.pl out.folded > fg.svg
```

### Valgrind Callgrind

```bash
valgrind --tool=callgrind --callgrind-out-file=cg.out ./prog
stackcollapse-callgrind.pl cg.out > out.folded
flamegraph.pl out.folded > fg.svg
```

### DTrace（macOS / FreeBSD / Solaris）

```bash
# CPU 采样
sudo dtrace -x ustackframes=100 \
  -n 'profile-997 /execname=="prog"/ { @[ustack()] = count(); }' \
  -o out.stacks \
  sleep 30

stackcollapse.pl out.stacks > out.folded
flamegraph.pl out.folded > fg.svg

# 内核 + 用户态合并
sudo dtrace -x stackframes=100 \
  -n 'profile-997 { @[stack(),ustack()] = count(); }' \
  -o out.stacks sleep 30
```

### Go pprof

```bash
go tool pprof -raw -output=cpu.pprof ./prog
stackcollapse-go.pl cpu.pprof > out.folded
flamegraph.pl out.folded > fg.svg
```

### Java（async-profiler）

```bash
# async-profiler：https://github.com/async-profiler/async-profiler
asprof -d 30 -f out.collapsed -t <PID>
# -f out.collapsed 直接写出折叠格式
flamegraph.pl out.collapsed > fg.svg

# 或定期使用 jstack
for i in $(seq 1 100); do jstack <PID> >> jstacks.txt; sleep 0.1; done
stackcollapse-jstack.pl jstacks.txt > out.folded
flamegraph.pl out.folded > fg.svg
```

### Rust（cargo-flamegraph）

```bash
cargo install flamegraph
# 内部调用 perf 并生成 flamegraph.svg
cargo flamegraph --bin mybin
```

---

## flamegraph.pl 选项

```bash
flamegraph.pl [options] folded_input > output.svg
```

| 选项 | 默认值 | 效果 |
|--------|---------|--------|
| `--title "text"` | "Flame Graph" | SVG 标题 |
| `--subtitle "text"` | 无 | 标题下方的副标题 |
| `--width N` | 1200 | 宽度（像素） |
| `--height N` | 16 | 帧高度（像素） |
| `--minwidth N` | 0.1 | 最小帧宽度百分比（隐藏更小的帧） |
| `--fonttype font` | Verdana | 字体 |
| `--fontsize N` | 12 | 字号 |
| `--countname name` | "samples" | 工具提示中的计数标签 |
| `--nametype "Name:"` | "Function:" | 函数名标签 |
| `--colors palette` | hot | 调色板（见下） |
| `--bgcolors color` | — | 背景颜色 |
| `--cp` | 关闭 | 跨 SVG 使用一致调色板 |
| `--reverse` | 关闭 | 反转调用栈（类冰柱效果） |
| `--inverted` | 关闭 | 倒置图（根在顶部） |
| `--negate` | 关闭 | 差分值取反（配合 difffolded 使用） |
| `--factor N` | 1 | 将所有采样计数乘以 N |
| `--hash` | 关闭 | 按函数名确定性着色 |
| `--palette file` | — | 保存/加载调色板文件 |

### 调色板

| 调色板 | 最适用于 |
|---------|---------|
| `hot` | 默认；红/黄表示热点 |
| `cold` | 蓝色调 |
| `mem` | 内存分析 |
| `io` | I/O 分析 |
| `java` | Java（区分 JIT 编译与解释执行） |
| `js` | JavaScript |
| `perl` | Perl |
| `python` | Python |
| `red` / `green` / `blue` | 单色变体 |
| `aqua` | 青色调 |
| `orange` | 橙色调 |
| `yellow` | 黄色调 |
| `purple` | 紫色调 |

---

## 差分火焰图

对比两份分析数据：红色 = 耗时更多（退化），蓝色 = 耗时更少（提升）。

```bash
# 采集两份分析数据
perf record -g -o before.data ./prog_old
perf script -i before.data | stackcollapse-perf.pl > before.folded

perf record -g -o after.data ./prog_new
perf script -i after.data  | stackcollapse-perf.pl > after.folded

# 生成差分（正值 = 'after' 中的退化）
difffolded.pl before.folded after.folded | flamegraph.pl > diff.svg

# 反转：正值 = 'after' 中的提升
difffolded.pl -n after.folded before.folded | flamegraph.pl --negate > diff_inv.svg
```

解读差分图：

- **深红色**：函数在新分析中耗时明显更多
- **深蓝色**：函数在新分析中耗时明显更少
- **浅色**：变化较小
- **灰色/白色**：无变化
- **只在一个分析中存在的帧**：显示为纯色（红色或蓝色）

---

## 替代火焰图工具

### Speedscope（基于浏览器，交互式）

```bash
# 安装
npm install -g speedscope

# 使用
perf script | speedscope -
# 在浏览器中打开，支持左重、右重、三明治视图
```

### Firefox Profiler

```bash
# 支持通过 profiler.firefox.com 导入 perf 数据
perf script -F +pid > profile.perf
# 上传到 https://profiler.firefox.com
```

### inferno（Rust 实现，速度快）

```bash
cargo install inferno
perf script | inferno-collapse-perf | inferno-flamegraph > fg.svg
```

### pprof（Go，支持火焰图）

```bash
go tool pprof -http=:8080 profile.pb.gz
# Web UI 中提供火焰图视图
```

---

## 图形模式快速参考

| 视觉特征 | 解读 | 行动建议 |
|----------------|----------------|--------|
| 顶部宽帧（叶节点） | 该函数是 CPU 时间消耗所在 | 优化函数体 |
| 宽底部，细高柱 | 有很多不同的被调函数 | 减少调用开销；缓存；批处理 |
| 非常高的栈 | 深度递归或调用链 | 检查是否有不必要的深度；考虑迭代重写 |
| 顶部许多细碎帧 | 许多小函数共享时间 | 内联可能有帮助；或考虑算法层面的改进 |
| 一个宽帧占主导 | 单点瓶颈 | 优先在此集中优化 |
| 顶部平坦，下方多小帧 | 向量化 / 循环展开 | 通常是好现象；确认是否符合 SIMD 预期 |
| 差分：底部红色，顶部蓝色 | 瓶颈下移 | 调用链更深处引入了新热点 |

**可操作的热点**始终是最宽的、其上方没有（或只有极窄）子帧的帧。那里才是 CPU 时间实际被消耗的地方。
