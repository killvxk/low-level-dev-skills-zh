# low-level-dev-skills（中文版）

> **原始项目**：[mohitmishra786/low-level-dev-skills](https://github.com/mohitmishra786/low-level-dev-skills)
> 本仓库为原项目的中文翻译版本，所有技能内容、代码示例和目录结构与原项目保持一致。

一套精选的 AI 智能体技能集，专注于系统编程（systems programming）和底层编程（low-level programming）——涵盖 C/C++、Rust 和 Zig 工具链。这些技能为编译器、调试器、性能分析器、构建系统、运行时检测工具、底层编程、嵌入式开发、可观测性和 WebAssembly 提供专家级指导。

**[在 skills.sh 上查看](https://skills.sh/mohitmishra786/low-level-dev-skills)**

## 安装

使用单条命令安装全部技能：

```bash
npx skills add mohitmishra786/low-level-dev-skills --all
```

或交互式选择特定技能：

```bash
npx skills add mohitmishra786/low-level-dev-skills
```

全局安装，使技能在所有项目中可用：

```bash
npx skills add mohitmishra786/low-level-dev-skills --all --global
```

### 按语言 / 标签安装

使用 `--skill` 标志安装特定技能包（多个技能名以空格分隔）：

```bash
# C/C++ 工具链（编译器、调试器、构建系统、性能分析器）
npx skills add mohitmishra786/low-level-dev-skills --skill gcc clang llvm msvc-cl cross-gcc pgo cmake make ninja meson conan-vcpkg static-analysis gdb lldb core-dumps linux-perf valgrind flamegraphs strace-ltrace heaptrack sanitizers fuzzing elf-inspection linkers-lto binutils dynamic-linking assembly-x86 assembly-arm interpreters simd-intrinsics memory-model cpu-cache-opt

# Rust 技能包（编译器、Cargo、调试、性能分析、FFI、交叉编译、运行时检测、异步、安全）
npx skills add mohitmishra786/low-level-dev-skills --skill rustc-basics cargo-workflows rust-debugging rust-profiling rust-ffi rust-cross rust-sanitizers-miri rust-unsafe rust-async-internals rust-security rust-no-std rust-build-times

# Zig 技能包（编译器、构建系统、C 互操作、调试、交叉编译、测试、编译期计算）
npx skills add mohitmishra786/low-level-dev-skills --skill zig-compiler zig-build-system zig-cinterop zig-debugging zig-cross zig-testing zig-comptime

# 嵌入式开发（FreeRTOS、Zephyr、OpenOCD、链接器脚本、嵌入式 Rust）
npx skills add mohitmishra786/low-level-dev-skills --skill freertos zephyr openocd-jtag linker-scripts embedded-rust

# 可观测性（eBPF、二进制加固）
npx skills add mohitmishra786/low-level-dev-skills --skill ebpf ebpf-rust binary-hardening

# WebAssembly
npx skills add mohitmishra786/low-level-dev-skills --skill wasm-emscripten wasm-wasmtime

# 核心基础（各语言的编译器 + 调试器 + 性能分析器）
npx skills add mohitmishra786/low-level-dev-skills --skill gcc clang rustc-basics zig-compiler gdb lldb linux-perf cmake cargo-workflows zig-build-system

# 仅构建系统
npx skills add mohitmishra786/low-level-dev-skills --skill cmake make ninja meson conan-vcpkg static-analysis zig-build-system cargo-workflows build-acceleration bazel include-what-you-use

# 性能分析器和性能工具
npx skills add mohitmishra786/low-level-dev-skills --skill linux-perf valgrind flamegraphs strace-ltrace heaptrack rust-profiling intel-vtune-amd-uprof hardware-counters

# 运行时安全（运行时检测工具、模糊测试、Miri、二进制加固）
npx skills add mohitmishra786/low-level-dev-skills --skill sanitizers fuzzing rust-sanitizers-miri rust-unsafe binary-hardening rust-security

# 二进制分析（ELF、链接器、动态链接、binutils、DWARF）
npx skills add mohitmishra786/low-level-dev-skills --skill elf-inspection linkers-lto binutils dynamic-linking dwarf-debug-format
```

## 支持的智能体

技能兼容 30 余款 AI 编程智能体：

| 智能体 | 技能目录 |
|--------|----------|
| [Claude Code](https://claude.com/product/claude-code) | `.claude/skills/` |
| [Cursor](https://cursor.sh) | `.cursor/skills/` |
| [Codex](https://openai.com/codex) | `.codex/skills/` |
| [GitHub Copilot](https://github.com/features/copilot) | `.github/copilot/skills/` |
| [Cline](https://cline.bot) | `.cline/skills/` |
| [Windsurf](https://codeium.com/windsurf) | `.windsurf/skills/` |
| [Gemini CLI](https://gemini.google.com) | `.gemini/skills/` |
| [Kilo](https://kilo.ai) | `.kilo/skills/` |

此外还支持：Amp、Antigravity、Augment、Droid、Goose、Kiro CLI、OpenCode、Roo、Trae、VSCode 等众多智能体。

## 使用示例

安装完成后，在 AI 智能体中调用技能：

### C/C++ 工具链
```
/gcc How do I enable link-time optimization?
/gdb Set a conditional breakpoint in GDB
/cmake What's the modern way to find packages?
/static-analysis Run clang-tidy on my whole project
/pgo Walk me through a GCC PGO workflow
/dynamic-linking My binary can't find its shared library
/cpp-modules How do I write a C++20 named module?
/cpp-templates How do I use concepts as constraints?
/binary-hardening How do I add RELRO and PIE to my binary?
```

### Rust
```
/rustc-basics Configure a release build for maximum performance
/cargo-workflows Set up a Cargo workspace with multiple crates
/rust-debugging Debug a Rust panic with GDB
/rust-profiling Generate a flamegraph for my Rust binary
/rust-ffi Generate bindings to a C library with bindgen
/rust-cross Cross-compile Rust for ARM with cargo-zigbuild
/rust-async-internals Debug a waker leak in my async code
/rust-security Audit my dependencies with cargo-deny
/rust-no-std Set up a no_std crate for embedded
/rust-build-times Speed up my Rust workspace compilation
```

### Zig
```
/zig-compiler What optimization mode should I use?
/zig-build-system Add a C library to my build.zig
/zig-cinterop Call a C function from Zig using @cImport
/zig-cross Cross-compile Zig for Raspberry Pi
/zig-testing How do I detect memory leaks in Zig tests?
/zig-comptime Write a generic Stack using comptime
```

### 嵌入式开发
```
/freertos How do I detect stack overflow in FreeRTOS?
/zephyr Build and flash a Zephyr app with west
/openocd-jtag Connect GDB to my STM32 via OpenOCD
/linker-scripts Place my code in CCM RAM with a linker script
/embedded-rust Flash and debug with probe-rs and defmt
```

### 可观测性与安全
```
/ebpf Write a bpftrace one-liner to trace system calls
/ebpf-rust Write an eBPF program in Rust with Aya
/binary-hardening Check my binary with checksec
/wasm-emscripten Compile my C library to WebAssembly
/wasm-wasmtime Embed wasmtime in my Rust application
```

### 性能分析与二进制分析
```
/linux-perf Generate a flame graph from perf data
/strace-ltrace Trace system calls to find a missing config file
/sanitizers Which sanitizer should I use for memory leaks?
/valgrind How do I suppress known false positives?
/heaptrack Find allocation hotspots in my C++ server
/intel-vtune-amd-uprof Analyze pipeline stalls in my hot function
/hardware-counters Measure cache miss rate with perf stat
```

### 高级调试
```
/concurrency-debugging Read a TSan data race report
/debug-optimized-builds Why does GDB say "value optimized out"?
/dwarf-debug-format Set up debuginfod for automatic symbols
```

## 技能列表

### C/C++ 编译器（8 个技能）

| Skill | 用途 |
|-------|------|
| `gcc` | GCC 标志、优化级别、警告与诊断信息 |
| `clang` | Clang/LLVM 工具链、诊断信息、运行时检测工具集成 |
| `llvm` | LLVM IR、优化 pass、opt/llc 流水线 |
| `msvc-cl` | MSVC cl.exe 与 clang-cl，Windows 工具链 |
| `cross-gcc` | 交叉编译三元组（triplets）、sysroot、嵌入式目标 |
| `pgo` | 基于性能剖析的优化（Profile-guided optimization）——GCC、Clang、BOLT |
| `cpp-modules` | C++20 模块：具名模块、头文件单元、CMake 集成 |
| `cpp-templates` | 模板报错解读、概念（concepts）、requires 子句、Templight |

### 调试器（6 个技能）

| Skill | 用途 |
|-------|------|
| `gdb` | GDB 调试会话、断点、反向调试、远程调试 |
| `lldb` | LLDB 命令、GDB 迁移、IDE 集成 |
| `core-dumps` | 核心转储（Core dump）文件分析、debuginfod、生产环境崩溃排查 |
| `concurrency-debugging` | TSan 报告解读、死锁排查、happens-before 推理 |
| `debug-optimized-builds` | RelWithDebInfo 构建、-Og 优化、内联帧、"value optimized out" 问题 |
| `dwarf-debug-format` | DWARF 节（sections）、dwarfdump、split DWARF、debuginfod |

### 性能分析器（7 个技能）

| Skill | 用途 |
|-------|------|
| `linux-perf` | perf record/report、火焰图数据、内核符号 |
| `valgrind` | memcheck、cachegrind、抑制文件配置 |
| `flamegraphs` | perf 到 SVG 的火焰图生成流水线、栈帧解读 |
| `strace-ltrace` | 系统调用与库调用追踪、ENOENT/EPERM 问题排查 |
| `heaptrack` | 堆内存分配分析、泄漏检测、热点定位 |
| `intel-vtune-amd-uprof` | VTune 热点分析、微架构分析、Roofline 模型 |
| `hardware-counters` | perf stat -e、PAPI、缓存缺失率、IPC 分析 |

### 构建系统（9 个技能）

| Skill | 用途 |
|-------|------|
| `make` | 规范的 Makefile 写法、模式规则、依赖生成 |
| `cmake` | 现代 CMake、目标优先（targets-first）、工具链文件 |
| `ninja` | Ninja 诊断、并行度调优、CMake 集成 |
| `meson` | Meson 配置、wrap 依赖系统、交叉编译 |
| `static-analysis` | clang-tidy、cppcheck、scan-build——排查工作流 |
| `conan-vcpkg` | 使用 Conan 和 vcpkg 进行 C/C++ 包管理 |
| `build-acceleration` | ccache、sccache、unity 构建、PCH、split-DWARF |
| `bazel` | BUILD 文件、cc_library/cc_binary、远程执行、Bzlmod |
| `include-what-you-use` | 配合 CMake 使用 IWYU、报告解读、前向声明优化 |

### 二进制分析（4 个技能）

| Skill | 用途 |
|-------|------|
| `elf-inspection` | readelf、objdump、nm、ldd、节（section）分析 |
| `linkers-lto` | GNU ld/gold/lld、-flto、链接顺序、符号问题 |
| `binutils` | ar、strip、objcopy、addr2line 工作流 |
| `dynamic-linking` | dlopen、RPATH/RUNPATH、soname 版本管理、LD_PRELOAD |

### 运行时安全（6 个技能）

| Skill | 用途 |
|-------|------|
| `sanitizers` | ASan/UBSan/TSan/MSan 选择决策树与报告排查 |
| `fuzzing` | libFuzzer/AFL、语料库管理、CI 集成 |
| `binary-hardening` | checksec、RELRO、PIE、CFI、影子栈（shadow stack）、seccomp-bpf |
| `wasm-emscripten` | emcc 标志、EXPORTED_FUNCTIONS、内存模型、Asyncify |
| `wasm-wasmtime` | wasmtime CLI、WASI preview2、组件模型（component model）、Rust 嵌入 |

### 底层编程（9 个技能）

| Skill | 用途 |
|-------|------|
| `assembly-x86` | x86-64 AT&T/Intel 语法、调用约定（calling conventions）、内联汇编 |
| `assembly-arm` | AArch64/ARM Thumb、AAPCS、内联汇编 |
| `assembly-riscv` | RV32/RV64 ISA、psABI、内联汇编、QEMU 仿真 |
| `interpreters` | 字节码虚拟机、调度循环（dispatch loops）、JIT 基础 |
| `simd-intrinsics` | SSE2/AVX2/NEON 内联函数（intrinsics）、自动向量化报告 |
| `memory-model` | C++/Rust 内存排序（memory orderings）、acquire-release 语义、无锁模式 |
| `cpu-cache-opt` | 缓存缺失分析、AoS 与 SoA 布局、伪共享（false sharing）、预取 |
| `cpp-coroutines` | co_await/co_yield/co_return、promise_type、协程帧布局、GDB 调试 |
| `linux-kernel-modules` | LKM（可加载内核模块）、Kbuild、/proc、sysfs、字符设备、KGDB |

### 可观测性（2 个技能）

| Skill | 用途 |
|-------|------|
| `ebpf` | bpftool、libbpf、bpftrace、校验器报错、XDP、CO-RE |
| `ebpf-rust` | Aya 框架、aya-bpf、aya-log、map 共享、tokio 集成 |

### 嵌入式开发（5 个技能）

| Skill | 用途 |
|-------|------|
| `freertos` | 任务、队列、互斥锁、栈溢出检测、GDB 调试 |
| `zephyr` | west build、Kconfig、设备树（devicetree）、日志、native_sim 目标 |
| `openocd-jtag` | OpenOCD 配置、Flash 烧录、GDB 远程连接、JTAG 与 SWD 对比 |
| `linker-scripts` | MEMORY/SECTIONS 语法、VMA 与 LMA、.bss/.data 初始化、弱符号 |
| `embedded-rust` | probe-rs、cargo-embed、defmt、RTIC、cortex-m-rt、no_std |

### Rust（12 个技能）

| Skill | 用途 |
|-------|------|
| `rustc-basics` | RUSTFLAGS、Cargo 构建配置（profiles）、MIR/汇编输出、单态化（monomorphization） |
| `cargo-workflows` | 工作空间（Workspaces）、特性（features）、build.rs、nextest、cargo-deny |
| `rust-debugging` | rust-gdb/rust-lldb、回溯（backtraces）、tokio-console、dbg! 宏 |
| `rust-profiling` | cargo-flamegraph、cargo-bloat、cargo-llvm-lines、Criterion |
| `rust-ffi` | bindgen、cbindgen、sys crate、安全 FFI 封装 |
| `rust-cross` | cross 工具、cargo-zigbuild、裸机（bare-metal）、no_std |
| `rust-sanitizers-miri` | 通过 RUSTFLAGS 启用 ASan/TSan，使用 Miri 检测 unsafe 未定义行为 |
| `rust-unsafe` | 裸指针、transmute、UnsafeCell、审计检查清单 |
| `rust-async-internals` | Future/poll 模型、Pin/Unpin、tokio-console、select!/join! |
| `rust-security` | cargo-audit、cargo-deny、RUSTSEC、安全 FFI、模糊测试流水线 |
| `rust-no-std` | #![no_std]、core 与 std 的区别、alloc crate、自定义分配器 |
| `rust-build-times` | cargo-timings、sccache、Cranelift、工作空间拆分、mold |

### Zig（7 个技能）

| Skill | 用途 |
|-------|------|
| `zig-compiler` | zig build-exe/lib、优化模式、zig cc、错误信息解读 |
| `zig-build-system` | build.zig、模块（modules）、C 集成、build.zig.zon 包管理 |
| `zig-cinterop` | @cImport、translate-c、extern struct、packed struct、导出 |
| `zig-debugging` | 配合 GDB/LLDB 调试 Zig、panic 处理、错误返回追踪、std.debug |
| `zig-cross` | 内置交叉编译、目标三元组、zig cc 交叉编译、WASM |
| `zig-testing` | zig build test、编译期测试（comptime testing）、测试分配器、模糊测试 |
| `zig-comptime` | 编译期（comptime）求值、anytype 泛型、@typeInfo 反射 |

**合计：74 个技能**

## 设计理念

每个技能均遵循 [SKILL.md 格式](https://github.com/anthropics/skills)。主体内容控制在 500 行以内；详细的参考资料存放于 `references/` 目录中，仅在需要时按需加载（渐进式信息披露）。

各技能在工作流存在交叉时会相互引用（例如：`rust-profiling` + `linux-perf`、`zig-cinterop` + `zig-build-system`、`sanitizers` + `fuzzing`、`embedded-rust` + `linker-scripts`、`ebpf` + `ebpf-rust`）。

## 贡献指南

欢迎贡献！如需新增或改进技能：

1. Fork 本仓库
2. 在 `skills/<category>/<skill-name>/SKILL.md` 中创建或修改技能文件
3. 遵循 SKILL.md 格式，包含必要章节（Purpose、Triggers、Workflow、Related skills）
4. 在 `references/` 中添加超出 500 行的参考内容
5. 提交 Pull Request

## 许可证

本项目基于 [mohitmishra786/low-level-dev-skills](https://github.com/mohitmishra786/low-level-dev-skills) 翻译而来，原项目采用 [MIT License](LICENSE)。中文翻译内容同样以 MIT License 发布。

## 主题标签

`ai-agent-skills` `low-level-programming` `c-cpp-toolchain` `systems-programming` `compilers` `debuggers` `profilers` `build-systems` `rust` `zig` `embedded` `cross-compilation` `ebpf` `webassembly` `freertos` `zephyr` `risc-v`
