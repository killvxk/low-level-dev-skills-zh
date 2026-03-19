---
name: elf-inspection
description: Linux ELF 二进制检查技能。适用场景：使用 readelf、objdump、nm 或 ldd 检查 ELF 可执行文件或共享库，了解符号可见性、节布局、动态依赖、Build ID 或重定位条目。触发条件：涉及 ELF 格式、共享库依赖、符号表、节大小、二进制中的 DWARF 调试信息、二进制体积分析，或出现未定义符号错误的查询。
---

# ELF 检查（ELF Inspection）

## 用途

引导完成 Linux ELF 二进制检查：符号表、节布局、动态链接、调试信息，以及链接器错误诊断。

## 触发场景

- "这个二进制文件依赖哪些库？"
- "为什么这个二进制文件这么大？"
- "我遇到了 `undefined reference` 或运行时符号找不到的问题"
- "如何检查二进制文件中是否包含调试信息？"
- "如何查看一个库导出了哪些符号？"
- "如何检查二进制文件是否为 PIE / 是否有 RELRO？"

## 工作流程

### 1. 快速概览：`file` 与 `size`

```bash
file prog                    # 类型、架构、链接方式、是否已剥离
size prog                    # 节大小：text、data、bss
size --format=sysv prog      # 按节详细分解
```

### 2. 动态依赖：`ldd`

```bash
ldd ./prog                   # 显示所有共享库依赖
ldd -v ./prog                # 详细模式：包含符号版本
ldd ./prog | grep libssl     # 检查某个库被加载的原因

# 对库文件（非可执行文件）
ldd ./libfoo.so
```

若 `ldd` 显示 `not found`，说明共享库不在 `LD_LIBRARY_PATH` 或 `/etc/ld.so.conf` 中。

解决方法：

```bash
export LD_LIBRARY_PATH=/path/to/libs:$LD_LIBRARY_PATH
# 或安装库后运行 ldconfig
sudo ldconfig
```

### 3. 符号：`nm`

```bash
nm prog                       # 所有符号（T=代码, D=数据, U=未定义等）
nm -D ./libfoo.so             # 仅动态符号
nm -C prog                    # 反混淆 C++ 符号
nm --defined-only prog        # 仅已定义的符号
nm -u prog                    # 仅未定义（所需）的符号
nm -S prog                    # 包含符号大小

# 搜索特定符号
nm -D /usr/lib/libssl.so | grep SSL_read
```

符号类型码：

- `T` / `t` — 文本（代码）：全局 / 局部
- `D` / `d` — 数据（已初始化）：全局 / 局部
- `B` / `b` — BSS（未初始化）：全局 / 局部
- `R` / `r` — 只读数据：全局 / 局部
- `U` — 未定义（链接时需由外部提供）
- `W` / `w` — 弱符号

### 4. 节（Section）：`readelf`

```bash
readelf -h prog               # ELF 头（架构、类型、入口点）
readelf -S prog               # 所有节
readelf -l prog               # 程序头（段）
readelf -d prog               # 动态节（类似 ldd，但显示原始数据）
readelf -s prog               # 符号表
readelf -r prog               # 重定位
readelf -n prog               # 注释（Build ID、ABI 标签）
readelf --debug-dump=info prog | head -100  # DWARF 信息
readelf -a prog               # 以上所有内容
```

### 5. 反汇编与源码：`objdump`

```bash
# 反汇编所有代码节
objdump -d prog
objdump -d -M intel prog      # Intel 语法

# 反汇编 + 混合源码（编译时需加 -g）
objdump -d -S prog

# 反汇编特定符号
objdump -d prog | awk '/^[0-9a-f]+ <main>:/,/^$/'

# 所有节（包括数据节）
objdump -D prog

# 头信息
objdump -f prog
objdump -p prog               # 私有头（包含所需库）
```

### 6. 二进制加固检查

```bash
# 检查 PIE、RELRO、栈金丝雀、NX
# 使用 checksec（需单独安装）
checksec --file=prog

# 手动检查：
readelf -h prog | grep Type           # ET_DYN = PIE，ET_EXEC = 非 PIE
readelf -d prog | grep GNU_RELRO      # RELRO 是否存在
readelf -d prog | grep BIND_NOW       # 完全 RELRO
readelf -s prog | grep __stack_chk    # 栈保护器
readelf -l prog | grep GNU_STACK      # NX 位（RW = 不可执行，RWE = 可执行栈）
```

### 7. 节大小分析（二进制体积分析）

```bash
# 详细节大小
size --format=sysv prog | sort -k2 -nr | head -20

# 按对象文件贡献（使用 -Wl,--print-map 或 bloaty）
# Bloaty（需单独安装）：https://github.com/google/bloaty
bloaty prog

# 检查剥离前后的差异
file prog
strip --strip-all -o prog.stripped prog
ls -lh prog prog.stripped
```

### 8. Build ID

Build ID 唯一标识某次二进制/库构建，可用于 `debuginfod` 查找。

```bash
readelf -n prog | grep 'Build ID'
# 或
file prog | grep BuildID
```

### 9. 常见诊断流程

**"运行时符号未定义"**

```bash
# 哪个库本应提供该符号？
nm -D libfoo.so | grep mysymbol
# 该库是否在运行时路径中？
ldd ./prog | grep libfoo
# 检查 LD_PRELOAD / LD_LIBRARY_PATH
```

**"二进制文件太大"**

```bash
size --format=sysv prog | sort -k2 -nr | head
nm -S --defined-only prog | sort -k2 -nr | head -20
objdump -d prog | awk '/^[0-9a-f]+ </{fn=$2} /^[0-9a-f]/{count[fn]++} END{for(f in count) print count[f], f}' | sort -nr | head -20
```

快速参考，见 [references/cheatsheet.md](references/cheatsheet.md)。

## 相关技能

- 使用 `skills/binaries/linkers-lto` 了解链接器标志和 LTO
- 使用 `skills/binaries/binutils` 使用 ar、strip、objcopy、addr2line
- 使用 `skills/debuggers/core-dumps` 了解 Build ID 和 debuginfod 的使用
