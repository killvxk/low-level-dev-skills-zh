---
name: dwarf-debug-format
description: 用于理解调试信息的 DWARF 调试格式技能。适用场景：使用 dwarfdump 检查 DWARF 节、处理分离式 DWARF（.dwo 文件）、设置 debuginfod 进行远程符号解析，或理解 DWARF 与 LTO 和符号剥离的交互方式。触发条件：查询 DWARF、.debug_info、.debug_line、dwarfdump、分离式 DWARF、.dwo 文件、debuginfod 或调试信息剥离时激活。
---

# DWARF 调试格式

## 用途

引导理解和使用 DWARF 调试信息：关键的 DWARF 节、使用 `dwarfdump` 和 `readelf` 进行检查、分离式 DWARF（`.dwo` 文件）、用于远程符号服务器的 `debuginfod`，以及 LTO 和符号剥离对调试信息的影响。

## 触发场景

- "ELF 二进制文件中有哪些 DWARF 节？"
- "如何检查二进制文件中的 DWARF 调试信息？"
- "分离式 DWARF 是如何工作的？"
- "如何设置 debuginfod 自动获取调试符号？"
- "为什么 GDB 显示'no debugging symbols found'？"
- "LTO 如何影响 DWARF 调试信息？"

## 工作流程

### 1. DWARF 节概览

```bash
# 显示二进制文件中的所有节（包括 DWARF）
readelf -S prog | grep "\.debug"

# 常见 DWARF 节：
# .debug_info      — 类型、变量、函数（DIE — 调试信息条目）
# .debug_abbrev    — .debug_info 编码的缩写表
# .debug_line      — 行号表（源代码行 → 地址映射）
# .debug_str       — 标识符的字符串表
# .debug_loc       — 位置表达式（变量存储位置）
# .debug_ranges    — 编译单元的非连续地址范围
# .debug_aranges   — 快速查找：地址 → 编译单元
# .debug_pubnames  — 全局变量和函数名
# .debug_frame     — 调用帧信息（用于展开）
# .debug_types     — 类型单元条目（DWARF 4+）
# .debug_rnglists  — 范围列表（DWARF 5）
# .debug_loclists  — 位置列表（DWARF 5）
# .debug_addr      — 地址表（DWARF 5）
# .debug_line_str  — 行号字符串表（DWARF 5）
```

### 2. 使用 dwarfdump 检查 DWARF

```bash
# 安装 dwarfdump
apt-get install dwarfdump    # Ubuntu（libdwarf 的一部分）
brew install libdwarf        # macOS

# 转储所有 DWARF 信息
dwarfdump prog

# 转储特定节
dwarfdump --debug-info prog        # 类型、变量、函数
dwarfdump --debug-line prog        # 行号表
dwarfdump --debug-loc prog         # 变量位置
dwarfdump --debug-frame prog       # 调用帧信息

# readelf 替代方法（输出更简洁）
readelf --debug-dump=info prog | head -100
readelf --debug-dump=lines prog | head -50

# llvm-dwarfdump（输出更易读）
llvm-dwarfdump prog
llvm-dwarfdump --debug-info prog | grep "DW_AT_name"
llvm-dwarfdump --statistics prog   # 汇总 DWARF 大小
```

### 3. 读取 DWARF DIE 结构

```text
# 变量的 dwarfdump 示例输出
DW_TAG_compile_unit
  DW_AT_producer  : "GNU C17 13.2.0"
  DW_AT_language  : DW_LANG_C11
  DW_AT_name      : "main.c"
  DW_AT_comp_dir  : "/home/user/project"

  DW_TAG_subprogram
    DW_AT_name    : "add"
    DW_AT_type    : <0x42>  → 指向 int 类型 DIE
    DW_AT_low_pc  : 0x401130  ← 函数起始地址
    DW_AT_high_pc : 0x401150  ← 函数结束地址

    DW_TAG_formal_parameter
      DW_AT_name  : "a"
      DW_AT_type  : <0x42>
      DW_AT_location : DW_OP_reg5 (rdi)   ← 存储在寄存器 rdi 中

    DW_TAG_formal_parameter
      DW_AT_name  : "b"
      DW_AT_location : DW_OP_reg4 (rsi)   ← 存储在寄存器 rsi 中
```

标签（DW_TAG_*）：`compile_unit`、`subprogram`、`variable`、`formal_parameter`、`typedef`、`structure_type`、`member`、`array_type`、`pointer_type`、`base_type`

属性（DW_AT_*）：`name`、`type`、`location`、`low_pc`、`high_pc`、`byte_size`、`encoding`、`file`、`line`

### 4. 分离式 DWARF（.dwo 文件）

分离式 DWARF 将调试信息从链接后的二进制文件分离到 `.dwo` 附属文件中，减少链接器输入大小：

```bash
# 使用分离式 DWARF 编译
gcc -g -gsplit-dwarf -O2 -c main.c -o main.o
# 生成：main.o（无完整 DWARF 的对象文件）+ main.dwo（调试信息）

# 链接（链接器只处理小的 .o 文件，而非大型 DWARF）
gcc main.o -o prog
# prog 引用 main.dwo 但不嵌入它

# GDB 通过 prog 中的 DW_AT_GNU_dwo_name 属性找到 .dwo 文件
gdb prog    # 如果 main.dwo 与二进制同目录则自动工作

# 检查分离引用
readelf -S prog | grep "\.gnu_debuglink\|dwo"
dwarfdump prog | grep "dwo_name"    # 显示 .dwo 文件路径

# 将 .dwo 文件打包到单个 .dwp 以供分发
dwp -o prog.dwp prog        # GNU dwp 工具
llvm-dwp -o prog.dwp prog   # LLVM 版本
# 将 .dwp 放在 prog 同目录，GDB 即可找到所有调试信息
```

### 5. debuginfod——远程调试符号服务器

`debuginfod` 通过 HTTP 提供调试符号、源代码和可执行文件：

```bash
# 客户端：配置使用 debuginfod 服务器
export DEBUGINFOD_URLS="https://debuginfod.elfutils.org/"

# 缺少符号时，GDB 自动使用 debuginfod
gdb /usr/bin/git
# 如果本地未安装，GDB 将从 debuginfod 获取调试符号

# 显式获取
debuginfod-find debuginfo /usr/bin/git     # 获取调试信息
debuginfod-find source /usr/bin/git        # 获取源码

# 各发行版服务器
# Fedora:  https://debuginfod.fedoraproject.org/
# Ubuntu:  https://debuginfod.ubuntu.com/
# Debian:  https://debuginfod.debian.net/
# elfutils: https://debuginfod.elfutils.org/

# 在 GDB 中配置
(gdb) set debuginfod enabled on
(gdb) set debuginfod verbose 1

# 设置自己的 debuginfod 服务器
debuginfod -d /var/cache/debuginfod -p 8002 /path/to/binaries/
export DEBUGINFOD_URLS="http://localhost:8002"
```

### 6. LTO 与 DWARF

LTO 对 DWARF 调试信息有显著影响：

```bash
# 完整 LTO：DWARF 在链接时优化后生成
# 变量和函数可能被合并、内联或消除
gcc -flto -O2 -g main.c util.c -o prog
# prog 中的 DWARF 反映 LTO 后的状态（可能丢失部分信息）

# Thin LTO（更好地保留调试信息）
clang -flto=thin -O2 -g main.c util.c -o prog

# LTO 下获得最佳调试信息：使用 -Og 或单独的调试构建
gcc -Og -g main.c util.c -o prog_debug     # 无 LTO，完整调试
gcc -O2 -flto main.c util.c -o prog_fast   # LTO，有限调试

# Rust：非发布配置下 LTO 默认丢弃调试信息
[profile.dev]
lto = "off"    # 保留调试信息
```

### 7. 剥离与独立调试文件

```bash
# 剥离二进制（移除 DWARF 以供分发）
strip --strip-debug prog -o prog.stripped

# 保留独立调试文件
objcopy --only-keep-debug prog prog.debug
strip --strip-debug prog
# 将剥离后的二进制链接到其调试文件
objcopy --add-gnu-debuglink=prog.debug prog

# GDB 自动找到调试文件
gdb prog    # 通过 .gnu_debuglink 加载 prog.debug

# 或使用 eu-strip（elfutils）——一步同时创建两者
eu-strip -f prog.debug prog

# 验证调试链接
readelf -n prog | grep "Debug\|debuglink"

# 检查 DWARF 大小贡献
llvm-dwarfdump --statistics prog | grep "file size"
size --format=SysV prog | sort -k2rn | head -15
```

## 相关技能

- 使用 `skills/debuggers/debug-optimized-builds` 了解分离式 DWARF 构建调试
- 使用 `skills/debuggers/core-dumps` 在核心转储分析中使用 debuginfod
- 使用 `skills/binaries/elf-inspection` 了解通用 ELF 节检查
- 使用 `skills/build-systems/build-acceleration` 通过分离式 DWARF 加速链接
