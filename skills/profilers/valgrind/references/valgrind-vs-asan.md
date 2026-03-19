# Valgrind 与 AddressSanitizer 对比

## 比较

| 特性 | Valgrind Memcheck | AddressSanitizer（ASan） |
|------|-------------------|------------------------|
| 速度减慢 | 10-50 倍 | 2 倍 |
| 内存开销 | 2-4 倍 | ~2 倍 |
| 需要重新编译 | 否 | 是 |
| 需要 root | 否 | 否 |
| 堆越界 | 是 | 是 |
| 栈越界 | 有限 | 是 |
| 全局越界 | 否 | 是 |
| 释放后使用 | 是 | 是 |
| 返回后使用 | 否 | 是（需要标志） |
| 未初始化读取 | 是 | 否（使用 MSan） |
| 泄漏检测 | 是 | 是（通过 LeakSanitizer） |
| 平台 | Linux/macOS/FreeBSD | GCC/Clang on Linux/macOS/Windows |
| 内核/未修改二进制 | 是 | 否（需要插桩构建） |

## 何时使用哪个

**使用 ASan 的情况：**

- 你掌控构建过程
- 你希望在开发中快速迭代
- 你需要捕获栈溢出和全局越界
- CI/CD 集成（速度很重要）

**使用 Valgrind 的情况：**

- 你无法重新编译（测试预构建的二进制文件）
- 你需要检测未初始化值（使用 `--track-origins=yes`）
- 你需要缓存分析（Cachegrind）或调用图（Callgrind）
- 你需要堆使用分析（Massif）
- 你使用的旧工具链不支持 sanitizers

## 两者同时使用

不建议在同一个二进制上同时运行 ASan 和 Valgrind（两者都会拦截 `malloc`/`free`）。每次运行只选一个。

但可以这样做：在 dev CI 中用 ASan 编译，作为单独的夜间检查在非插桩二进制上运行 Valgrind Memcheck，用于未初始化值检测。

## 组合 sanitizers 以实现最大覆盖

```bash
# ASan + UBSan + LeakSanitizer（全部支持 Clang/GCC）
clang -fsanitize=address,undefined -g -O1 -o prog main.c

# MemorySanitizer（未初始化读取；仅 Clang；需要全 clang 构建）
clang -fsanitize=memory -g -O1 -o prog main.c

# ThreadSanitizer（数据竞争）
clang -fsanitize=thread -g -O1 -o prog main.c
```
