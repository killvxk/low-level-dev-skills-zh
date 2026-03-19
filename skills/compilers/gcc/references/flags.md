# GCC 标志参考

来源：<https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html>
来源：<https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html>
来源：<https://gcc.gnu.org/onlinedocs/gcc/Debugging-Options.html>

## 目录

1. [优化标志](#优化标志)
2. [调试标志](#调试标志)
3. [警告标志](#警告标志)
4. [加固标志](#加固标志)
5. [代码生成标志](#代码生成标志)
6. [LTO / PGO 标志](#lto--pgo-标志)
7. [诊断标志](#诊断标志)

---

## 优化标志

| 标志 | 启用内容 | 说明 |
|------|----------|------|
| `-O0` | 无 | 默认；最适合调试 |
| `-O1` | 基础 DCE、CSE、寄存器分配 | ~40 个子 pass |
| `-O2` | `-O1` + 向量化、内联、去虚拟化 | 标准发布 |
| `-O3` | `-O2` + 循环转换、激进内联 | 使用前先基准测试 |
| `-Os` | `-O2` 减去增大尺寸的 pass + `-finline-functions` | 共享库、嵌入式 |
| `-Og` | `-O1` 中适合调试的子集 | 调试周期中配合 `-g` 使用 |
| `-Ofast` | `-O3` + `-ffast-math` + `-fallow-store-data-races` | 破坏 IEEE 754；除非确定否则避免 |
| `-Oz` | 比 `-Os` 更激进 | 仅 clang；GCC 用 `-Os` |

### 关键子标志（细粒度调优）

| 标志 | 默认启用于 | 作用 |
|------|-----------|------|
| `-march=native` | 关 | 针对宿主 CPU 调优；不可移植 |
| `-mtune=native` | 关 | 针对宿主调度但不改变 ISA |
| `-fomit-frame-pointer` | `-O1`+ | 释放一个寄存器；破坏简单 profiling |
| `-funroll-loops` | 关 | 展开循环；通常损害 i-cache |
| `-fstrict-aliasing` | `-O2`+ | 假设类型间无别名（C §6.5p7） |
| `-fno-strict-aliasing` | 关 | 禁用；某些传统 C 代码需要 |
| `-fvisibility=hidden` | 关 | 默认符号可见性；减少 DSO 尺寸 |
| `-ffunction-sections -fdata-sections` | 关 | 每个符号单独一节；配合 `--gc-sections` 启用死代码剥离 |

---

## 调试标志

| 标志 | 作用 |
|------|------|
| `-g` | DWARF 级别 2（默认） |
| `-g1` | 最小调试（仅函数名、行号） |
| `-g2` | 默认；局部变量、类型 |
| `-g3` | 包含宏定义 |
| `-ggdb` | 针对 GDB 的 DWARF 扩展 |
| `-ggdb3` | GDB 扩展 + 宏 |
| `-gsplit-dwarf` | 分离 `.dwo` 文件；更快的链接 |
| `-gz` | 压缩调试节（zlib） |
| `-fno-eliminate-unused-debug-types` | 在 DWARF 中保留所有类型 |
| `-fdebug-prefix-map=old=new` | 重映射调试信息中的路径（可重现构建） |

---

## 警告标志

### 推荐基线

```bash
-Wall -Wextra -Wpedantic
```

### 其他有用的警告

| 标志 | 捕获内容 |
|------|----------|
| `-Wshadow` | 局部变量遮蔽外层作用域 |
| `-Wcast-align` | 未对齐的指针转换 |
| `-Wcast-qual` | 转换掉 `const`/`volatile` |
| `-Wconversion` | 隐式窄化转换 |
| `-Wdouble-promotion` | `float` 隐式提升为 `double` |
| `-Wformat=2` | printf/scanf 格式字符串问题（比 `-Wformat` 更严格） |
| `-Wnull-dereference` | 可能为 NULL 的指针解引用 |
| `-Wstack-usage=N` | 使用超过 N 字节栈空间的函数 |
| `-Wundef` | `#if` 中使用了未定义的标识符 |
| `-Wunreachable-code` | return/break 之后的代码（GCC 扩展） |
| `-fanalyzer` | GCC 10+ 静态分析器；较慢但能发现真实 bug |

### C++ 特定

| 标志 | 捕获内容 |
|------|----------|
| `-Woverloaded-virtual` | 隐藏基类虚函数 |
| `-Wnon-virtual-dtor` | 有虚函数但析构函数非虚的类 |
| `-Weffc++` | Effective C++ 指南（噪声较多） |
| `-Wold-style-cast` | C++ 代码中的 C 风格强制转换 |

---

## 加固标志

用于生产二进制文件（纵深防御）：

```bash
-D_FORTIFY_SOURCE=2          # libc 调用中的缓冲区溢出检测
-fstack-protector-strong      # 栈金丝雀（平衡：保护大多数帧）
-fstack-protector-all         # 每个函数（较慢）
-fPIE -pie                    # 位置无关可执行文件（ASLR）
-Wl,-z,relro -Wl,-z,now      # 只读重定位，立即绑定（完整 RELRO）
-fcf-protection=full          # Intel CET 影子栈 + IBT（仅 x86）
```

不要在同一编译单元中同时使用 `-fstack-protector-strong` 和 `-fno-stack-protector`。

---

## 代码生成标志

| 标志 | 作用 |
|------|------|
| `-fPIC` | 位置无关代码（共享库目标文件） |
| `-fPIE` | 位置无关可执行文件 |
| `-shared` | 构建共享库 |
| `-static` | 静态链接 |
| `-nostdlib` | 不链接标准库（嵌入式/独立环境） |
| `-ffreestanding` | 独立环境；不假设宿主标准库 |
| `-mcmodel=small/medium/large` | x86-64 代码模型；镜像 >2 GB 时使用 `large` |
| `-mno-red-zone` | 禁用 x86-64 128 字节红区（内核代码需要） |

---

## LTO / PGO 标志

| 标志 | 阶段 | 作用 |
|------|------|------|
| `-flto` | 编译+链接 | 启用 LTO |
| `-flto=auto` | 编译+链接 | 通过 jobserver 并行 LTO |
| `-flto=N` | 编译+链接 | N 个并行 LTO 任务 |
| `-fprofile-generate` | 编译 | PGO 插桩 |
| `-fprofile-use` | 编译 | 应用 `.gcda` profile 数据 |
| `-fprofile-correction` | 编译 | 处理不一致的 profile（并行工作负载） |
| `-fauto-profile=file` | 编译 | AutoFDO，来自 `perf` 采样（仅 Linux） |

创建 LTO 目标文件的归档时使用 `gcc-ar` / `gcc-ranlib`。

---

## 诊断标志

| 标志 | 作用 |
|------|------|
| `-fdiagnostics-color=auto` | 终端支持时输出彩色 |
| `-fmax-errors=N` | 达到 N 个错误后停止 |
| `-Q --help=optimizers -O2` | 列出 `-O2` 启用的所有优化 pass |
| `-v` | 详细：显示子命令、include 路径、库路径 |
| `-###` | 显示子命令但不执行 |
| `-save-temps` | 保留 `.i`、`.s` 中间文件 |
| `-Wa,-adhln=foo.lst` | 在目标文件旁生成汇编清单 |
| `-Rpass=inline` | （clang 风格；GCC 没有直接的 `-Rpass`） |
