# Clang 标志参考

来源：<https://clang.llvm.org/docs/UsersManual.html>
来源：<https://clang.llvm.org/docs/ClangCommandLineReference.html>

## 目录

1. [优化](#优化)
2. [诊断](#诊断)
3. [Sanitizer](#sanitizer)
4. [LTO / PGO](#lto--pgo)
5. [代码生成](#代码生成)
6. [目标特定](#目标特定)

---

## 优化

| 标志 | 作用 |
|------|------|
| `-O0/1/2/3/Os/Oz/Og` | 与 GCC 语义相同 |
| `-Ofast` | `-O3` + `-ffast-math` |
| `-flto` | 完整 LTO |
| `-flto=thin` | ThinLTO（更快的链接） |
| `-fwhole-program-vtables` | 跨模块去虚拟化（需要 LTO） |
| `-fvirtual-function-elimination` | 移除不可达的虚函数（LTO） |
| `-fstrict-aliasing` | `-O2`+ 默认启用 |
| `-fno-strict-aliasing` | 禁用严格别名 |
| `-ffast-math` | 不安全的浮点优化（隐含 `-fno-honor-nans` 等） |
| `-ffp-model=fast/strict/precise` | Clang 特有的浮点模型控制 |

---

## 诊断

| 标志 | 作用 |
|------|------|
| `-Wall -Wextra` | 标准警告集 |
| `-Weverything` | 全部警告（仅用于审查） |
| `-Wpedantic` | 严格标准符合性警告 |
| `-Werror` | 警告视为错误 |
| `-Werror=foo` | 特定警告视为错误 |
| `-ferror-limit=N` | 达到 N 个错误后停止（默认 20） |
| `-ftemplate-backtrace-limit=N` | 模板实例化深度限制 |
| `-fno-elide-type` | 打印完整模板类型 |
| `-fdiagnostics-show-template-tree` | 模板不匹配的树形差异 |
| `-fdiagnostics-color=auto/always/never` | 颜色控制 |
| `-fdiagnostics-format=clang/msvc/vi` | 输出格式 |
| `--show-fixits` | 内联显示建议修复 |
| `-Rpass=<regex>` | 优化备注（pass 已执行转换） |
| `-Rpass-missed=<regex>` | 错过转换的备注 |
| `-Rpass-analysis=<regex>` | 分析备注 |
| `-fsave-optimization-record` | 将备注保存到 `.opt.yaml` |

---

## Sanitizer

| 标志 | Sanitizer |
|------|-----------|
| `-fsanitize=address` | ASan（堆/栈/全局越界、use-after-free） |
| `-fsanitize=undefined` | UBSan（未定义行为） |
| `-fsanitize=thread` | TSan（线程 sanitizer） |
| `-fsanitize=memory` | MSan（未初始化读取；需要全 Clang 构建） |
| `-fsanitize=leak` | LeakSanitizer（独立） |
| `-fsanitize-recover=all` | sanitizer 报错后继续运行 |
| `-fsanitize-blacklist=file` | 抑制特定函数/文件 |
| `-fno-omit-frame-pointer` | ASan 栈跟踪所需 |

完整决策树和报告解读见 `skills/runtimes/sanitizers`。

---

## LTO / PGO

| 标志 | 阶段 | 作用 |
|------|------|------|
| `-flto` | 编译+链接 | 通过 LLVM bitcode 进行完整 LTO |
| `-flto=thin` | 编译+链接 | ThinLTO |
| `-fuse-ld=lld` | 链接 | 使用 lld 链接器 |
| `-fprofile-instr-generate` | 编译 | LLVM PGO 插桩 |
| `-fprofile-instr-use=file` | 编译 | 应用 PGO profile |
| `-fprofile-generate` | 编译 | GCC 兼容的 profiling |
| `-fprofile-use=file` | 编译 | GCC 兼容的 profile 使用 |
| `-fprofile-sample-use=file` | 编译 | AutoFDO（基于采样） |
| `-fcs-profile-generate` | 编译 | 上下文敏感 PGO |

---

## 代码生成

| 标志 | 作用 |
|------|------|
| `-fPIC` | 位置无关代码 |
| `-fPIE` | 位置无关可执行文件 |
| `-fvisibility=hidden` | 默认符号可见性为隐藏 |
| `-fstack-protector-strong` | 栈金丝雀 |
| `-fcf-protection=full` | Intel CET（x86） |
| `-fsanitize-cfi-*` | 控制流完整性（需要 LTO） |
| `-mllvm -inline-threshold=N` | 直接调整内联阈值 |

---

## 目标特定

### x86-64

```bash
-march=x86-64-v2    # SSE4.2, POPCNT（Nehalem+）
-march=x86-64-v3    # AVX2（Haswell+）
-march=x86-64-v4    # AVX-512
-march=native       # 检测宿主 CPU
```

### AArch64 / ARM

```bash
-target aarch64-linux-gnu
-mcpu=cortex-a72
-mfloat-abi=hard
```

### WebAssembly

```bash
--target=wasm32-unknown-unknown
-nostdlib
```
