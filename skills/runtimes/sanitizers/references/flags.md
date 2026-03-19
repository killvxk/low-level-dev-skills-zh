# Sanitizer 标志参考

来源：<https://clang.llvm.org/docs/UsersManual.html#controlling-code-generation>
来源：<https://clang.llvm.org/docs/AddressSanitizer.html>
来源：<https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html>
来源：<https://clang.llvm.org/docs/ThreadSanitizer.html>
来源：<https://clang.llvm.org/docs/MemorySanitizer.html>

## 快速参考表

| Sanitizer | 标志 | GCC | Clang | 说明 |
|-----------|------|-----|-------|------|
| ASan | `-fsanitize=address` | 4.8+ | 3.1+ | |
| UBSan | `-fsanitize=undefined` | 4.9+ | 3.3+ | |
| TSan | `-fsanitize=thread` | 4.8+ | 3.1+ | 与 ASan/MSan 不兼容 |
| MSan | `-fsanitize=memory` | 不支持 | 3.3+ | 需要全 clang 构建 |
| LSan | `-fsanitize=leak` | 4.8+ | 3.1+ | 独立或通过 ASan |
| CFI | `-fsanitize=cfi-*` | 不支持 | 需要 LTO | |

## 编译器标志

### sanitizer 标志的必要配套选项

```bash
-fno-omit-frame-pointer   # ASan 中的精确栈跟踪
-g                         # 报告中的源码位置
-O1                        # 推荐：代码保持合理，比 -O0 更好
```

### 恢复控制

```bash
-fno-sanitize-recover=all         # 第一个错误处 abort（CI 推荐）
-fno-sanitize-recover=undefined   # 仅对 UBSan 错误 abort
-fsanitize-recover=all            # 错误后继续（记录所有）
```

### 单独的 UBSan 检查

```bash
# 启用所有未定义行为
-fsanitize=undefined

# 特定检查（可添加到 -fsanitize=undefined）
-fsanitize=integer                # 溢出、除法、移位
-fsanitize=signed-integer-overflow
-fsanitize=unsigned-integer-overflow  # 默认不在 'undefined' 中
-fsanitize=float-divide-by-zero
-fsanitize=float-cast-overflow
-fsanitize=null
-fsanitize=alignment
-fsanitize=bounds                 # 数组索引（仅编译时边界）
-fsanitize=vptr                   # C++ 虚调用类型不匹配
-fsanitize=pointer-overflow
-fsanitize=builtin                # __builtin_* 误用
```

### ASan 特定选项

```bash
-fsanitize-address-use-after-scope   # 检测作用域后使用 bug
-fsanitize-address-use-after-return  # 检测返回后使用（较慢）
```

## 运行时选项（环境变量）

### ASAN_OPTIONS

```bash
ASAN_OPTIONS=key=value:key2=value2 ./prog
```

| 键 | 默认值 | 效果 |
|----|--------|------|
| `detect_leaks` | 1 | 启用 LeakSanitizer |
| `abort_on_error` | 0 | abort() 替代 _exit() |
| `exitcode` | 1 | 错误时的退出码 |
| `log_path` | stderr | 将报告写入此处 |
| `symbolize` | 1 | 符号化（需要 llvm-symbolizer） |
| `fast_unwind_on_malloc` | 1 | 快速（不太精确）栈跟踪 |
| `quarantine_size_mb` | 256 | 延迟重用已释放内存 |
| `max_uar_stack_size_log` | 20 | 返回后使用的栈大小 |
| `handle_segv` | 1 | ASan 处理 SIGSEGV |
| `print_stats` | 0 | 退出时打印内存统计 |
| `check_initialization_order` | 0 | 检测初始化顺序 bug |

### UBSAN_OPTIONS

| 键 | 效果 |
|----|------|
| `print_stacktrace=1` | 包含栈跟踪 |
| `halt_on_error=1` | 第一个错误处停止 |
| `suppressions=file` | 加载抑制文件 |
| `log_path=file` | 写入文件 |

### TSAN_OPTIONS

| 键 | 效果 |
|----|------|
| `history_size=N` | 内存访问历史（0-7，默认 1） |
| `halt_on_error=1` | 第一个竞争处停止 |
| `suppressions=file` | 抑制已知竞争 |
| `report_signal_unsafe=0` | 抑制信号处理器竞争警告 |

### LSAN_OPTIONS

| 键 | 效果 |
|----|------|
| `suppressions=file` | 抑制已知泄漏 |
| `report_objects=1` | 打印泄漏对象地址 |
| `max_leaks=N` | 最多报告 N 个泄漏 |
