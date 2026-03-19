---
name: sanitizers
description: 编译器 sanitizer 技能，用于 C/C++ 的运行时 bug 检测。适用场景：使用 GCC 或 Clang 启用和解读 AddressSanitizer（ASan）、UndefinedBehaviorSanitizer（UBSan）、ThreadSanitizer（TSan）、MemorySanitizer（MSan）或 LeakSanitizer（LSan）。触发条件：查询涉及 sanitizer 标志、sanitizer 报告、ASAN_OPTIONS、内存错误、数据竞争、未定义行为、未初始化读取，或针对给定 bug 类别选择使用哪个 sanitizer。
---

# Sanitizers（运行时检测工具）

## 用途

引导代理选择、启用并解读编译器运行时 sanitizers，用于发现内存错误、未定义行为、数据竞争和内存泄漏。

## 触发场景

- "我的程序有内存错误——使用哪个 sanitizer？"
- "如何启用 ASan？"
- "如何解读 ASan/UBSan/TSan 报告？"
- "ASan 报告 heap-buffer-overflow——这是什么意思？"
- "如何抑制 sanitizers 中的误报？"
- "我可以在 CI 中使用 sanitizers 吗？"

## 工作流程

### 1. 决策树：选择哪个 sanitizer？

```bash
Bug 类别？
├── 内存越界、释放后使用、双重释放 → AddressSanitizer（ASan）
├── 栈越界、全局越界 → ASan（三者均涵盖）
├── 未初始化读取 → MemorySanitizer（MSan，仅 Clang，需要全 clang 构建）
├── 未定义行为（整数溢出、空指针解引用、错误类型转换） → UBSan
├── 数据竞争（多线程） → ThreadSanitizer（TSan）
├── 仅内存泄漏 → LeakSanitizer（LSan，独立或通过 ASan）
└── 多种类别 → ASan + UBSan（常用组合）；不能与 TSan 或 MSan 组合
```

### 2. AddressSanitizer（ASan）

```bash
# GCC 或 Clang
gcc -fsanitize=address -fno-omit-frame-pointer -g -O1 -o prog main.c
# 或
clang -fsanitize=address -fno-omit-frame-pointer -g -O1 -o prog main.c
```

运行时选项（通过 `ASAN_OPTIONS`）：

```bash
ASAN_OPTIONS=detect_leaks=1:abort_on_error=1:log_path=/tmp/asan.log ./prog
```

| `ASAN_OPTIONS` 键 | 效果 |
|-------------------|------|
| `detect_leaks=0/1` | 启用 LeakSanitizer（Linux 默认为 1） |
| `abort_on_error=1` | 调用 `abort()` 而非 `_exit()`（用于生成 core dump） |
| `log_path=path` | 将报告写入文件 |
| `symbolize=1` | 符号化地址（需要 PATH 中有 `llvm-symbolizer`） |
| `fast_unwind_on_malloc=0` | 更精确的栈跟踪（较慢） |
| `quarantine_size_mb=256` | 延迟重用已释放内存 |

**解读 ASan 输出：**

```text
==12345==ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000050
READ of size 4 at 0x602000000050 thread T0
    #0 0x401234 in foo /home/user/src/main.c:15
    #1 0x401567 in main /home/user/src/main.c:42

0x602000000050 is located 0 bytes after a 40-byte region
[0x602000000028, 0x602000000050) allocated at:
    #0 0x7f12345 in malloc ...
    #1 0x401234 in main /home/user/src/main.c:10
```

读法：`WRITE/READ` 中第一个栈帧是访问位置；`allocated at` 栈显示分配位置。该区域在 `[start, end)` 处共 40 字节，访问在 `end` 处 = 末端之后一字节（经典差一错误）。

### 3. UndefinedBehaviorSanitizer（UBSan）

```bash
gcc -fsanitize=undefined -g -O1 -o prog main.c
# 更完整：添加特定检查
gcc -fsanitize=undefined,integer -g -O1 -o prog main.c
```

常见 UBSan 检查：

- `signed-integer-overflow`（有符号整数溢出）
- `unsigned-integer-overflow`（无符号整数溢出，默认不在 `undefined` 中）
- `null` — 空指针解引用
- `bounds` — 数组索引越界（编译时可知边界）
- `alignment` — 未对齐指针访问
- `float-cast-overflow` — 浮点到整数转换溢出
- `vptr` — C++ vtable 类型不匹配
- `shift-exponent` — 移位量 >= 位宽

```bash
# 启用所有检查，包括整数溢出
gcc -fsanitize=undefined \
    -fsanitize=signed-integer-overflow,unsigned-integer-overflow,float-cast-overflow \
    -fno-sanitize-recover=all \   # 遇错 abort 而非继续
    -g -O1 -o prog main.c
```

`-fno-sanitize-recover=all`：使 UBSan 在第一个错误处 abort（CI 中很重要）。

**解读 UBSan 输出：**

```text
src/main.c:15:12: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
```

### 4. ThreadSanitizer（TSan）

```bash
# Clang 或 GCC（GCC ≥ 4.8）
clang -fsanitize=thread -g -O1 -o prog main.c

# TSan 与 ASan 和 MSan 不兼容
```

**解读 TSan 输出：**

```text
WARNING: ThreadSanitizer: data race (pid=12345)
  Write of size 4 at 0x7f... by thread T2:
    #0 increment /home/user/src/counter.c:8
  Previous read of size 4 at 0x7f... by thread T1:
    #0 read_counter /home/user/src/counter.c:3
```

### 5. MemorySanitizer（MSan）

MSan 检测未初始化内存的读取。**仅 Clang。需要全插桩构建**（不能混合 MSan 和非 MSan 对象）。

```bash
clang -fsanitize=memory -fno-omit-frame-pointer -g -O1 -o prog main.c
# 带来源跟踪（较慢，但显示未初始化值的来源）
clang -fsanitize=memory -fsanitize-memory-track-origins=2 -g -O1 -o prog main.c
```

系统库必须使用 MSan 重新构建，或替换为 MSan 插桩的包装器。使用 LLVM 的 `msan-libs` 工具链。

### 6. ASan + UBSan 组合

```bash
gcc -fsanitize=address,undefined -fno-sanitize-recover=all \
    -fno-omit-frame-pointer -g -O1 -o prog main.c
```

不能与 TSan 或 MSan 组合使用。

### 7. 抑制规则

```bash
# ASan 抑制文件
cat > asan.supp << 'EOF'
# 抑制 OpenSSL 初始化的泄漏
leak:CRYPTO_malloc
EOF

LSAN_OPTIONS=suppressions=asan.supp ./prog

# UBSan 抑制规则
cat > ubsan.supp << 'EOF'
signed-integer-overflow:third_party/fast_math.c
EOF
UBSAN_OPTIONS=suppressions=ubsan.supp:print_stacktrace=1 ./prog
```

### 8. CMake 集成

```cmake
option(SANITIZE "启用 sanitizers" OFF)
if(SANITIZE)
    set(san_flags -fsanitize=address,undefined -fno-sanitize-recover=all
                  -fno-omit-frame-pointer -g -O1)
    add_compile_options(${san_flags})
    add_link_options(${san_flags})
endif()
```

### 9. CI 集成

```yaml
# GitHub Actions 示例
- name: 使用 ASan+UBSan 构建
  run: |
    cmake -S . -B build -DSANITIZE=ON
    cmake --build build -j$(nproc)

- name: 在 sanitizers 下运行测试
  run: |
    ASAN_OPTIONS=abort_on_error=1:detect_leaks=1 \
    UBSAN_OPTIONS=print_stacktrace=1:halt_on_error=1 \
    ctest --test-dir build -j$(nproc) --output-on-failure
```

快速标志参考，参见 [references/flags.md](references/flags.md)。
报告解读示例，参见 [references/reports.md](references/reports.md)。

## 相关技能

- 使用 `skills/profilers/valgrind`，在 ASan 不可用时使用 Memcheck
- 使用 `skills/runtimes/fuzzing` 自动生成触发 sanitizer 错误的输入
- 使用 `skills/compilers/gcc` 或 `skills/compilers/clang` 了解构建标志上下文
