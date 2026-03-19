# heaptrack 分析参考

## heaptrack_print 完整选项

```bash
heaptrack_print [options] <heaptrack.data.zst>

选项：
  -p, --print-peaks N       打印前 N 个峰值分配热点（默认：10）
  -a, --print-allocs N      打印前 N 个分配次数热点
  -t, --print-temporary N   打印前 N 个临时分配热点
  -l, --print-leaks N       打印前 N 个泄漏分配热点
  -s, --short               仅打印摘要
  -f, --flamegraph          打印火焰图兼容的折叠调用栈
  -m, --minimum-cost N      仅显示开销 >= N 字节的调用栈
  --help                    显示帮助信息
```

## 输出各部分说明

```text
total runtime: 5.23s
calls to allocation functions: 1,234,567 (236,049/s)
temporary allocations: 987,654 (188,847/s)
peak heap memory consumption: 123.45MB
peak RSS (including heap): 256.78MB
total memory leaked: 4.56MB
```

| 行 | 关注点 |
|------|--------------|
| `calls to allocation functions` | 次数极高 = 过多的小内存分配 |
| `temporary allocations` | 占比高 = 分配抖动（使用内存池/arena） |
| `peak heap consumption` | 实际最大堆内存；与内存预算对比 |
| `peak RSS` | 包含 mmap、栈、代码段；通常是峰值堆的 2 倍 |
| `total memory leaked` | 任何非零值 = 真实泄漏 |

## 热点输出格式

```text
hotspot 1: 45.23MB peak in 12,345 allocations with 67,890 temporary allocations
  myapp::cache::Cache::insert at src/cache.cpp:142
    myapp::request::handle at src/request.cpp:89
      std::vector<...>::push_back at ...
```

解读：

- 第一行：峰值字节数、总分配次数、临时分配次数
- 调用栈：顶部 = 叶节点（分配发生处），底部 = 根调用者

## 从 heaptrack 生成火焰图

```bash
# 生成折叠调用栈
heaptrack_print -f heaptrack.myapp.*.zst > heaptrack.folded

# 按峰值分配生成火焰图（默认）
flamegraph.pl --title "Heap Allocations (Peak)" \
              --countname bytes \
              heaptrack.folded > heap-peak.svg

# 按分配次数生成火焰图
heaptrack_print -f -a 100 heaptrack.myapp.*.zst > heaptrack-count.folded
flamegraph.pl --title "Allocation Count" heaptrack-count.folded > heap-count.svg

# 查看
xdg-open heap-peak.svg
```

## 常见分配热点模式

### 模式：过多的小内存分配

```text
hotspot: 50MB peak in 5,000,000 allocations
  std::string::operator= (copying small strings)
```

修复：使用 `std::string_view`、arena 分配器，或支持小字符串优化（SSO）的字符串实现。

### 模式：容器扩容

```text
hotspot: 30MB peak in 100,000 allocations
  std::vector::push_back (repeated reallocations)
```

修复：在 push_back 循环之前调用 `vec.reserve(expected_size)`。

### 模式：泄漏的连接/句柄

```text
leak: 2MB in 100 allocations
  MyConnection::connect at src/conn.cpp:45
```

修复：检查析构函数，确保使用 RAII 包装器，添加 `unique_ptr`。

### 模式：临时字符串分配

```text
temporary: 10M allocs/sec
  std::to_string(int) in hot loop
```

修复：使用 `fmt::to_string`、`std::format`，或预分配缓冲区。

## 对比不同分配器

```bash
# 使用系统分配器测试（基线）
heaptrack ./myapp > baseline.txt

# 使用 jemalloc 测试
LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libjemalloc.so heaptrack ./myapp > jemalloc.txt

# 使用 mimalloc 测试
LD_PRELOAD=/path/to/libmimalloc.so heaptrack ./myapp > mimalloc.txt

# 对比峰值内存
grep "peak heap" baseline.txt jemalloc.txt mimalloc.txt
```

## heaptrack GUI（heaptrack_gui）

基于 Qt 的 GUI 显示：

- 堆内存随时间变化的时间线
- 火焰图视图（交互式）
- 分配排名表
- 泄漏视图

```bash
# 启动 GUI
heaptrack_gui heaptrack.myapp.12345.zst

# 或事后分析
heaptrack_gui  # 文件 → 打开
```

GUI 标签页：

1. **Summary（摘要）**：总体统计
2. **Bottom-Up（自底向上）**：调用者 → 被调者（谁引发了分配）
3. **Top-Down（自顶向下）**：被调者 → 调用者（分配调用树）
4. **Flame Graph（火焰图）**：分配概览可视化
5. **Consumed（消耗）**：峰值内存时间线

## massif 与 heaptrack 快速命令对比

| 任务 | Valgrind massif | heaptrack |
|------|----------------|-----------|
| 录制 | `valgrind --tool=massif ./prog` | `heaptrack ./prog` |
| 打印摘要 | `ms_print massif.out.*` | `heaptrack_print -s heap*.zst` |
| 打印热点 | `ms_print massif.out.* \| head` | `heaptrack_print -p 10 heap*.zst` |
| 泄漏检测 | `valgrind --leak-check=full` | `heaptrack_print -l heap*.zst` |
| GUI | （无内置） | `heaptrack_gui heap*.zst` |
| 火焰图 | 手动转换 | `heaptrack_print -f heap*.zst \| flamegraph.pl` |
