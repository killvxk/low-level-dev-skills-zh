# RUSTFLAGS 与 Cargo Profiles 参考

## RUSTFLAGS 完整参考

### 代码生成标志（-C）

| 标志 | 取值 | 效果 |
|------|------|------|
| `-C opt-level=N` | `0`-`3`, `s`, `z` | 优化级别 |
| `-C target-cpu=X` | `native`, `x86-64`, `x86-64-v3`... | 目标 CPU |
| `-C target-feature=+X` | `+avx2`, `+bmi2`, `+aes`... | 启用 CPU 特性 |
| `-C lto=X` | `off`, `thin`, `fat` | LTO 模式 |
| `-C codegen-units=N` | `1`-`N` | 并行代码生成单元数 |
| `-C panic=X` | `unwind`, `abort` | panic 策略 |
| `-C debuginfo=N` | `0`, `1`, `2` | 调试信息级别 |
| `-C strip=X` | `none`, `debuginfo`, `symbols` | 剥除输出内容 |
| `-C link-arg=X` | 任意链接器标志 | 将标志传给链接器 |
| `-C linker=X` | `lld`, `gold`, `mold` | 使用的链接器 |
| `-C overflow-checks=X` | `yes`, `no` | 整数溢出检查 |
| `-C force-frame-pointers=X` | `yes`, `no` | 帧指针发射 |
| `-C embed-bitcode=X` | `yes`, `no` | 嵌入 LLVM 位码（用于 LTO）|
| `-C relocation-model=X` | `static`, `pic`, `pie` | 重定位模型 |
| `-C code-model=X` | `tiny`, `small`, `large` | 代码模型 |

### 输出标志（--emit）

```bash
# 多种输出
rustc --emit=asm,llvm-ir,mir src/lib.rs

# 在 cargo 中：
RUSTFLAGS="--emit=asm" cargo build --release
```

| `--emit` 值 | 输出 |
|-------------|------|
| `asm` | 原生汇编 `.s` |
| `llvm-ir` | LLVM IR `.ll` |
| `llvm-bc` | LLVM 位码 `.bc` |
| `mir` | MIR 文本 `.mir` |
| `metadata` | `.rmeta` crate 元数据 |
| `link` | 最终链接产物（默认）|
| `dep-info` | `.d` Makefile 依赖 |

## Cargo Profile 选项（完整）

```toml
[profile.release]
# 优化
opt-level = 3                    # 0|1|2|3|"s"|"z"
lto = "thin"                     # false|"thin"|true
codegen-units = 1                # 整数

# 调试信息
debug = 0                        # false|0|"line-directives-only"|"line-tables-only"|1|true|2|"full"
debug-assertions = false         # 布尔值
split-debuginfo = "off"          # "off"|"packed"|"unpacked"

# 运行时行为
panic = "abort"                  # "unwind"|"abort"
overflow-checks = false          # 布尔值
rpath = false                    # 布尔值

# 输出
strip = "none"                   # "none"|"debuginfo"|"symbols"
incremental = false              # 布尔值

# 构建性能
build-override = {}              # 覆盖构建脚本的配置
```

## Profile 继承

```toml
# 自定义 profile 必须从 dev 或 release 继承
[profile.production]
inherits = "release"
lto = true
codegen-units = 1
panic = "abort"
strip = "symbols"

[profile.staging]
inherits = "release"
debug = 1
strip = "none"
```

## 按包覆盖 Profile

```toml
# 为特定依赖覆盖 profile
[profile.release.package.serde]
opt-level = 3

[profile.dev.package."*"]
opt-level = 1    # 即使在 dev 模式下也优化所有依赖
```

## 常用配置

### 最高性能

```toml
[profile.release]
opt-level = 3
lto = true
codegen-units = 1
panic = "abort"
```

```toml
# .cargo/config.toml
[build]
rustflags = ["-C", "target-cpu=native"]
```

### 最小二进制体积

```toml
[profile.release]
opt-level = "z"
lto = true
codegen-units = 1
panic = "abort"
strip = "symbols"
```

### 快速 CI 构建

```toml
[profile.dev]
opt-level = 0
incremental = true

[profile.dev.package."*"]
opt-level = 1    # 编译好的依赖比测试代码更快
```

## 链接器配置

```toml
# .cargo/config.toml

# 使用 mold（最快的链接器）
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=mold"]

# 使用 lld
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=lld"]

# macOS 上使用 lld
[target.x86_64-apple-darwin]
rustflags = ["-C", "link-arg=-fuse-ld=/usr/local/bin/lld"]
```

## x86-64 微架构级别

```bash
# Broadwell 及更新（大多数云虚拟机）
RUSTFLAGS="-C target-cpu=x86-64-v3" cargo build --release

# Cascade Lake 及更新（AVX-512）
RUSTFLAGS="-C target-cpu=x86-64-v4" cargo build --release

# 特定 CPU
RUSTFLAGS="-C target-cpu=skylake" cargo build --release
RUSTFLAGS="-C target-cpu=znver3" cargo build --release  # AMD Zen3
```
