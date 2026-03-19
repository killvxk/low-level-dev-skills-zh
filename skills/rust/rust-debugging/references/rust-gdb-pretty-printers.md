# Rust GDB/LLDB 美化打印参考

## GDB 设置

### 通过 rust-gdb 自动配置

`rust-gdb` 是随 rustup 安装的包装脚本，会自动加载 Rust 美化打印：

```bash
# 找到包装器
which rust-gdb
# /home/user/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/bin/rust-gdb

# 使用它
rust-gdb ./target/debug/myapp
```

### 手动配置 ~/.gdbinit

```python
# ~/.gdbinit
python
import subprocess, sys

# 找到 rustc sysroot
sysroot = subprocess.check_output(['rustc', '--print', 'sysroot']).decode().strip()
sys.path.insert(0, f'{sysroot}/lib/rustlib/etc')
import gdb_lookup
end

# 启用美化打印
set print pretty on
set print array on
```

## GDB 的 Rust 命令

### 类型

```gdb
# 打印表达式的类型
(gdb) ptype my_var
(gdb) whatis my_var

# 检查 String
(gdb) p my_string
$1 = "hello world"

# 检查 Vec<T>
(gdb) p my_vec
$2 = vec![1, 2, 3, 4, 5]
(gdb) p my_vec.len

# 检查 Option<T>
(gdb) p my_option
$3 = Some(42)

# 检查 Result<T, E>
(gdb) p my_result
$4 = Ok(42)
# 或
$4 = Err(MyError { ... })

# 检查 HashMap
(gdb) p my_map
$5 = HashMap{...}
```

### Rust 中的断点

```gdb
# 按完整路径在函数处断点
(gdb) break myapp::module::function_name

# 在 trait 方法处断点
(gdb) break '<MyType as MyTrait>::method'

# 在闭包处断点（Rust 闭包名称会被混淆）
(gdb) break myapp::module::function_name::{closure#0}

# 在 panic 处断点
(gdb) break rust_panic
(gdb) break std::panicking::begin_panic

# 在特定文件:行处断点
(gdb) break src/main.rs:42

# 条件断点
(gdb) break myapp::process if id == 100
```

### 线程调试

```gdb
# 列出所有线程
(gdb) info threads

# 切换到线程
(gdb) thread 2

# 对所有线程应用命令
(gdb) thread apply all bt

# 将调度器锁定到当前线程
(gdb) set scheduler-locking on
```

## LLDB 设置

### 通过 rust-lldb 自动配置

```bash
rust-lldb ./target/debug/myapp
```

### 手动设置

```bash
# 找到 Rust LLDB 脚本
rustc --print sysroot
# /home/user/.rustup/toolchains/stable-x86_64-unknown-linux-gnu

# 在 LLDB 会话中加载脚本
(lldb) command script import ~/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/etc/lldb_lookup.py
(lldb) command source ~/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/etc/lldb_commands
```

## LLDB 的 Rust 命令

```lldb
# 设置断点
(lldb) b myapp::module::function_name
(lldb) b src/main.rs:42

# 在 panic 处断点
(lldb) b rust_panic

# 打印变量
(lldb) frame variable my_var
(lldb) p my_vec

# 打印特定字段
(lldb) p my_struct.field

# 所有局部变量
(lldb) frame variable

# 线程列表
(lldb) thread list

# 回溯
(lldb) thread backtrace
(lldb) thread backtrace all
```

## VS Code / IDE 集成

### CodeLLDB 扩展（推荐用于 Rust）

`.vscode/launch.json`：
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "lldb",
            "request": "launch",
            "name": "Debug myapp",
            "program": "${workspaceFolder}/target/debug/myapp",
            "args": ["--flag", "value"],
            "cwd": "${workspaceFolder}",
            "env": {
                "RUST_BACKTRACE": "1",
                "RUST_LOG": "debug"
            },
            "sourceMap": {
                "/rustc/...": "${env:HOME}/.rustup/toolchains/stable-x86_64-unknown-linux-gnu/lib/rustlib/src/rust"
            }
        },
        {
            "type": "lldb",
            "request": "launch",
            "name": "cargo test -- module_name",
            "cargo": {
                "args": ["test", "--no-run", "--lib"],
                "filter": { "name": "myapp", "kind": "lib" }
            },
            "args": ["module_name"],
            "cwd": "${workspaceFolder}"
        }
    ]
}
```

## 调试 #[no_std] 二进制文件

```bash
# 通过 OpenOCD + GDB 连接嵌入式目标
openocd -f interface/stlink.cfg -f target/stm32f4x.cfg &
rust-gdb target/thumbv7em-none-eabihf/debug/firmware \
    --ex "target remote localhost:3333"

# 或使用 probe-rs
cargo install probe-run
probe-run --chip STM32F411CE target/thumbv7em-none-eabihf/debug/firmware
```

## 符号还原（Demangling）

```bash
# 手动还原 Rust 符号
echo '_ZN4core4fmt9Formatter9write_fmt17hb4f5d866d07ffa27E' | rustfilt
# core::fmt::Formatter::write_fmt

# 安装 rustfilt
cargo install rustfilt

# 或使用 c++filt
echo '_ZN4core4fmt9Formatter9write_fmt17hb4f5d866d07ffa27E' | c++filt
```
