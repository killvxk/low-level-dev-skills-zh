---
name: valgrind
description: Valgrind 性能分析器技能，用于内存错误检测和缓存分析。适用场景：运行 Memcheck 查找堆损坏、释放后使用、内存泄漏或未初始化读取；或使用 Cachegrind/Callgrind 进行缓存模拟和函数级性能分析。触发条件：查询涉及 valgrind、memcheck、堆泄漏、不使用 sanitizers 的释放后使用、cachegrind、callgrind、KCachegrind，或 massif 内存分析。
---

# Valgrind

## 用途

引导代理使用 Valgrind 工具套件：Memcheck 用于内存错误检测，Cachegrind 用于缓存模拟，Callgrind 用于调用图分析，Massif 用于堆内存分析。

## 触发场景

- "我的程序有内存泄漏 / 释放后使用"
- "我不能用 ASan——可以用 Valgrind 代替吗？"
- "如何在不用 perf 的情况下分析缓存行为？"
- "如何用 Callgrind 可视化调用图？"
- "如何分析堆分配模式？"
- "Valgrind 报告了第三方代码中的错误，我无法修复"

## 工作流程

### 1. Memcheck — 内存错误检测

使用 `-g -O1` 编译可获得最佳结果。`-O0` 也可以；避免使用 `-O2`+，否则可能产生误报。

```bash
valgrind --tool=memcheck \
         --leak-check=full \
         --show-leak-kinds=all \
         --track-origins=yes \
         --error-exitcode=1 \
         ./prog [args]
```

关键标志：

| 标志 | 默认值 | 效果 |
|------|--------|------|
| `--leak-check=full` | summary | 完整泄漏详情 |
| `--show-leak-kinds=all` | definite | 显示所有泄漏类型 |
| `--track-origins=yes` | no | 显示未初始化值的来源（较慢） |
| `--error-exitcode=N` | 0 | 发现错误时以 N 退出（CI 集成） |
| `--log-file=file` | stderr | 将报告保存到文件 |
| `--suppressions=file` | none | 抑制已知的误报 |
| `--gen-suppressions=yes` | no | 为错误打印抑制指令 |
| `--max-stackframe=N` | 2000000 | 增大深栈的限制 |
| `--malloc-fill=0xAB` | off | 填充已分配内存（检测未初始化使用） |
| `--free-fill=0xCD` | off | 填充已释放内存（检测释放后使用） |

### 2. 理解 Memcheck 输出

```text
==12345== Invalid read of size 4
==12345==    at 0x4007A2: foo (main.c:15)
==12345==    by 0x400846: main (main.c:30)
==12345==  Address 0x5204040 is 0 bytes after a block of size 40 alloc'd
==12345==    at 0x4C2FB0F: malloc (in /usr/lib/valgrind/vgpreload_memcheck.so)
==12345==    by 0x40074B: main (main.c:25)
```

- **Invalid read/write（非法读/写）**：越界访问；检查数组边界
- **Use of uninitialised value（使用未初始化值）**：先读后写；使用 `--track-origins=yes`
- **Invalid free / double free（非法释放/双重释放）**：malloc/free 不匹配；检查所有权
- **Definitely lost（确定泄漏）**：没有指针指向该块；明确的泄漏
- **Indirectly lost（间接泄漏）**：通过链式泄漏丢失；通常意味着一个根泄漏
- **Possibly lost（可能泄漏）**：可能指向块中间；自定义分配器中常见误报

### 3. 泄漏类型

| 类型 | 含义 |
|------|------|
| Definitely lost（确定泄漏） | 没有指针指向该块 |
| Indirectly lost（间接泄漏） | 通过另一个泄漏的块丢失 |
| Possibly lost（可能泄漏） | 指针指向块中间 |
| Still reachable（仍可达） | 退出时指针仍存在；不是泄漏，但从未释放 |

对于库代码：使用 `--show-leak-kinds=definite,indirect` 可减少 still-reachable 的噪音。

### 4. 抑制规则

```bash
# 为当前错误生成抑制规则
valgrind --gen-suppressions=yes ./prog 2>&1 | grep -A20 '{'

# 示例抑制文件（valgrind.supp）
{
   openssl_uninit
   Memcheck:Cond
   fun:SHA256_Init
   ...
}

# 使用抑制文件
valgrind --suppressions=valgrind.supp ./prog
```

### 5. Cachegrind — 缓存模拟

```bash
valgrind --tool=cachegrind ./prog

# 输出：cachegrind.out.PID
# 标注源码
cg_annotate cachegrind.out.12345 --auto=yes

# 对比两次运行
cg_diff cachegrind.out.before cachegrind.out.after
```

关键指标：

- `I1mr` / `ILmr`：L1/LL 指令缓存未命中率
- `D1mr` / `DLmr`：L1/LL 数据读未命中率
- `D1mw` / `DLmw`：L1/LL 数据写未命中率

### 6. Callgrind — 调用图分析

```bash
valgrind --tool=callgrind --callgrind-out-file=callgrind.out ./prog

# 分析
callgrind_annotate callgrind.out

# 在 KCachegrind 中可视化（图形界面）
kcachegrind callgrind.out
```

Callgrind 比 `perf` 慢，但无需 root 权限，并提供精确的调用计数。

### 7. Massif — 堆内存分析

```bash
valgrind --tool=massif ./prog

# 可视化
ms_print massif.out.PID | less

# 图形界面
massif-visualizer massif.out.PID
```

Massif 显示堆使用量随时间的变化；适合查找峰值分配位置和追踪渐进式泄漏。

### 8. 性能考量

Valgrind Memcheck 运行速度比原生慢 10-50 倍。缓解措施：

- 使用更短的代表性工作负载
- 使用 `--error-exitcode=1` 在 CI 中快速失败
- 在开发期间使用 ASan（`-fsanitize=address`）进行更快的内存检查
- 将 Valgrind 保留用于无法使用 ASan 的场景（旧工具链、类生产环境）

关于 Valgrind 与 ASan 的对比，参见 [references/valgrind-vs-asan.md](references/valgrind-vs-asan.md)。

## 相关技能

- 使用 `skills/runtimes/sanitizers` 获取更快的 ASan/UBSan 替代方案
- 使用 `skills/profilers/linux-perf` 进行 CPU 级别分析（比 Cachegrind 更快）
- 使用 `skills/profilers/flamegraphs` 可视化 Callgrind 输出
