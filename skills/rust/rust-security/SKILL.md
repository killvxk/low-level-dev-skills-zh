---
name: rust-security
description: Rust 安全技能，涵盖供应链安全与内存安全开发。适用场景：使用 cargo-audit 审计依赖项、使用 cargo-deny 执行策略、审查 RUSTSEC 公告、编写内存安全的 FFI 模式，或将模糊测试和 Miri 集成到安全审查流程中。触发条件：查询 cargo-audit、cargo-deny、RUSTSEC 公告、供应链安全、Rust CVE、安全 FFI，或模糊测试安全问题。
---

# Rust 安全

## 目的

引导 agent 进行 Rust 安全实践：使用 cargo-audit 审计依赖项、使用 cargo-deny 执行策略、RUSTSEC 公告数据库、FFI 的内存安全模式，以及将模糊测试与 Miri 结合用于安全审查。

## 触发场景

- "如何检查我的 Rust 依赖项是否存在 CVE？"
- "如何使用 cargo-audit？"
- "如何在 CI 中强制执行依赖策略？"
- "RUSTSEC 公告数据库是什么？"
- "如何在 Rust 中编写内存安全的 FFI？"
- "如何对我的 Rust 库进行模糊测试以发现安全漏洞？"

## 工作流程

### 1. cargo-audit — 漏洞扫描

```bash
# 安装
cargo install cargo-audit --locked

# 扫描当前项目
cargo audit

# 包含被忽略项的完整输出
cargo audit --deny warnings

# 审计 lockfile（CI 友好）
cargo audit --file Cargo.lock

# JSON 输出用于 CI 集成
cargo audit --json | jq '.vulnerabilities.list[].advisory.id'
```

输出格式：

```
error[RUSTSEC-2023-0052]: Vulnerability in `vm-superio`
    Severity: low
       Title: MMIO Register Misuse
    Solution: upgrade to `>= 0.7.0`
```

### 2. cargo-deny — 策略执行

cargo-deny 超越了简单的审计：它执行许可证策略、禁止特定 crate、检查来源，并验证重复依赖版本。

```bash
cargo install cargo-deny --locked

# 初始化 deny.toml
cargo deny init

# 运行所有检查
cargo deny check

# 运行特定检查
cargo deny check advisories
cargo deny check licenses
cargo deny check bans
cargo deny check sources
```

`deny.toml` 配置：

```toml
[advisories]
vulnerability = "deny"      # 拒绝已知漏洞
unmaintained = "warn"       # 对不维护的 crate 发出警告
yanked = "deny"             # 拒绝被撤回的版本

# 忽略特定公告
ignore = [
    "RUSTSEC-2021-0145",    # 已知对我们的用法是误报
]

[licenses]
unlicensed = "deny"
allow = [
    "MIT", "Apache-2.0", "Apache-2.0 WITH LLVM-exception",
    "BSD-2-Clause", "BSD-3-Clause", "ISC", "Unicode-DFS-2016",
]
# 对专有项目拒绝 GPL
deny = ["GPL-2.0", "GPL-3.0"]

[bans]
multiple-versions = "warn"  # 同一 crate 出现两次时发出警告
wildcards = "deny"          # 拒绝通配符依赖

[[bans.deny]]
name = "openssl"            # 强制改用 rustls
wrappers = ["reqwest"]      # 如果只被这些 crate 依赖则允许

[sources]
unknown-registry = "deny"
unknown-git = "deny"
allow-git = [
    "https://github.com/my-org/private-crate",
]
```

GitHub Actions CI 集成：

```yaml
- name: Security audit
  run: |
    cargo install cargo-deny --locked
    cargo deny check
```

### 3. RUSTSEC 公告数据库

RUSTSEC 数据库位于 https://rustsec.org/，追踪漏洞、不再维护的 crate 和不健全的代码。

```bash
# 从 CLI 浏览公告
cargo audit --db ~/.cargo/advisory-db fetch
ls ~/.cargo/advisory-db/crates/

# 查看特定公告
curl https://rustsec.org/advisories/RUSTSEC-2023-0001.json | jq .

# 常见类别
# type: vulnerability — 可利用的安全漏洞
# type: unmaintained — 不再维护（供应链风险）
# type: unsound — safe API 中有文档记录的不健全性
# type: yanked — crate 版本从 crates.io 被撤回
```

### 4. 内存安全的 FFI 模式

Rust/C 边界常见的不安全来源：

```rust
// 不安全模式——来自 C 的原始指针，无生命周期
extern "C" fn process_data(data: *const u8, len: usize) {
    // 不要这样做——无边界检查，无生命周期保证
    let slice = unsafe { std::slice::from_raw_parts(data, len) };
}

// 安全模式——使用前先验证
extern "C" fn process_data(data: *const u8, len: usize) -> i32 {
    // 验证指针和长度
    if data.is_null() || len == 0 || len > 1024 * 1024 {
        return -1;
    }
    // 安全性：非空，len 已验证，由 C 以有效缓冲区调用
    let slice = unsafe { std::slice::from_raw_parts(data, len) };
    do_work(slice);
    0
}

// 对常见模式使用安全包装 crate
use nix::unistd::read;   // 安全的 POSIX 包装器
use windows::Win32::System::Memory::VirtualAlloc;  // 安全的 Windows 绑定
```

### 5. 模糊测试发现安全漏洞

```bash
# cargo-fuzz — 基于 libFuzzer
cargo install cargo-fuzz

# 初始化
cargo fuzz init
cargo fuzz add my_target

# fuzz/fuzz_targets/my_target.rs
# #![no_main]
# use libfuzzer_sys::fuzz_target;
# fuzz_target!(|data: &[u8]| {
#     if let Ok(s) = std::str::from_utf8(data) {
#         let _ = my_lib::parse(s);
#     }
# });

# 运行模糊测试（长时间运行）
cargo fuzz run my_target

# 结合检查器提升安全覆盖率
cargo fuzz run my_target -- -sanitizer=address

# 复现崩溃
cargo fuzz run my_target artifacts/my_target/crash-xxxx
```

```bash
# Honggfuzz — 适合安全目标
cargo install honggfuzz
cargo hfuzz run my_target
```

### 6. Miri 检验健全性

```bash
# 安装 Miri
rustup +nightly component add miri

# 在 Miri 下运行测试
cargo +nightly miri test

# 检查 unsafe 代码中的 UB
MIRIFLAGS="-Zmiri-disable-isolation -Zmiri-backtrace=full" \
  cargo +nightly miri test

# Miri 能检测：
# - 释放后使用
# - 悬空引用
# - 无效指针算术
# - 数据竞争（配合 -Zmiri-tree-borrows）
# - 读取未初始化内存
```

### 7. 供应链加固

```bash
# 在应用中锁定 Cargo.lock（而非库）
# 始终为二进制文件提交 Cargo.lock

# 验证校验和（cargo 已自动完成）
cargo fetch --locked    # 若 Cargo.lock 不匹配则失败

# 审计所有依赖（包括传递依赖）
cargo tree              # 查看完整依赖树
cargo tree -d           # 显示重复版本

# 使用 cargo-vet 对新依赖进行同行审查
cargo install cargo-vet
cargo vet              # 检查所有依赖是否已经过审查

# 最小依赖原则
cargo machete          # 找出未使用的依赖
```

## 相关技能

- 使用 `skills/rust/rust-sanitizers-miri` 了解 Miri 和检查器的详细用法
- 使用 `skills/runtimes/fuzzing` 了解模糊测试策略和语料库管理
- 使用 `skills/rust/rust-unsafe` 了解 unsafe 代码审查模式
- 使用 `skills/rust/cargo-workflows` 了解 Cargo.lock 和工作空间管理
