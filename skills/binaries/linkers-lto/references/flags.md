# 链接器与 LTO 标志参考手册

Source: <https://sourceware.org/binutils/docs/ld/Options.html>
Source: <https://clang.llvm.org/docs/ThinLTO.html>
Source: <https://gcc.gnu.org/onlinedocs/gcc/Optimize-Options.html>（LTO 节）
Source: <https://lld.llvm.org/>

## 目录

1. [链接器选择](#链接器选择)
2. [GNU ld / gold 标志](#gnu-ld--gold-标志)
3. [lld 标志](#lld-标志)
4. [GCC LTO 标志](#gcc-lto-标志)
5. [Clang LTO 标志](#clang-lto-标志)
6. [MSVC LTCG](#msvc-ltcg)
7. [链接器脚本基础](#链接器脚本基础)
8. [常见链接器错误](#常见链接器错误)

---

## 链接器选择

```bash
# 通过 GCC/Clang 驱动
gcc -fuse-ld=gold  main.c -o prog
gcc -fuse-ld=lld   main.c -o prog
clang -fuse-ld=lld main.c -o prog

# 检查当前使用的链接器
gcc -v main.c -o /dev/null 2>&1 | grep 'Invoking\|collect2\|ld\b'

# mold（lld 的极速替代）
gcc -fuse-ld=mold  main.c -o prog
```

---

## GNU ld / gold 标志

通过 `-Wl,flag` 传递，或以 `-Wl,` 前缀传递（无空格）。

### 基础标志

| 标志 | 作用 |
|------|--------|
| `-o file` | 输出文件名 |
| `-e symbol` | 入口点 |
| `-L dir` | 添加库搜索目录 |
| `-l name` | 链接库 `libname.so` 或 `libname.a` |
| `-rpath dir` | 运行时库搜索路径（嵌入 ELF） |
| `-rpath-link dir` | 搜索间接依赖（不嵌入） |
| `-soname name` | 设置共享库的 SONAME |
| `-shared` | 构建共享库 |
| `-static` | 强制静态链接 |
| `-pie` | 构建位置无关可执行文件（PIE） |
| `-no-pie` | 强制非 PIE |

### 符号控制

| 标志 | 作用 |
|------|--------|
| `--export-dynamic` | 将所有符号加入动态表（dlopen 需要） |
| `--dynamic-list=file` | 指定动态符号列表 |
| `--version-script=file` | 控制符号版本与可见性 |
| `--retain-symbols-file=file` | 仅保留列出的符号 |
| `--strip-all` | 链接时剥离所有符号 |
| `--strip-debug` | 链接时剥离调试符号 |

### 死代码移除

```bash
# 编译时需加 -ffunction-sections -fdata-sections
-Wl,--gc-sections            # 移除未使用节
-Wl,--print-gc-sections      # 打印移除内容（调试用）
-Wl,--icf=safe               # 相同代码折叠，安全模式（gold/lld）
-Wl,--icf=all                # 激进 ICF（可能影响函数指针）
```

### 加固标志

```bash
-Wl,-z,relro                 # 启动后将重定位设为只读
-Wl,-z,now                   # 启动时解析所有 PLT 条目（完全 RELRO）
-Wl,-z,noexecstack           # 标记栈为不可执行
-Wl,-z,separate-code         # 将代码段与数据段分离
```

### 诊断

```bash
-Wl,--as-needed              # 仅链接实际需要的库
-Wl,--no-as-needed           # 始终链接指定的库（某些系统的默认行为）
-Wl,--warn-common            # 警告暂定定义
-Wl,--warn-unresolved-symbols   # 未解析符号时警告（非报错）
-Wl,-Map=prog.map            # 生成链接器 map 文件
-Wl,--print-map              # 将 map 打印到 stdout
-Wl,--stats                  # 打印链接器统计信息（gold）
-Wl,--verbose                # 详细链接器输出
```

### 组 / 循环依赖

```bash
-Wl,--start-group -lA -lB -Wl,--end-group
# 重复搜索 A 和 B，直到没有新符号被解析
# 解决静态归档之间的循环依赖
```

---

## lld 标志

lld（LLVM 链接器）接受大部分 GNU ld 标志，额外支持：

```bash
# ThinLTO 缓存
-Wl,--thinlto-cache-dir=/tmp/thinlto-cache
-Wl,--thinlto-cache-policy=cache_size_bytes=1g

# 并行 LTO 任务数
-Wl,--thinlto-jobs=8

# 相同代码折叠（ICF）
-Wl,--icf=safe
-Wl,--icf=all

# 打印统计信息
-Wl,-stats

# lld 特有：按调用图排序函数以提升启动性能
-Wl,--call-graph-profile-sort

# 重现链接失败
-Wl,--reproduce=repro.tar
```

---

## GCC LTO 标志

```bash
# 编译阶段（在对象文件旁生成 GIMPLE IR）
gcc -O2 -flto -ffunction-sections -fdata-sections -c foo.c -o foo.o

# 链接阶段（必须重复传递 -flto 和 -O 等级）
gcc -O2 -flto -Wl,--gc-sections foo.o bar.o -o prog

# 并行 LTO
gcc -O2 -flto=auto  ...   # 使用 jobserver 并行
gcc -O2 -flto=4     ...   # 精确 4 个线程

# 静态归档：必须使用 gcc-ar / gcc-ranlib
gcc-ar  rcs libfoo.a foo.o bar.o
gcc-ranlib libfoo.a

# 诊断 LTO 决策
gcc -O2 -flto -fdump-ipa-all foo.c -o prog   # 转储 IPA 分析
```

LTO 对象文件同时包含机器码和 GIMPLE IR。普通 `ar` 可以归档它们，但只有 `gcc-ar` 才能创建 LTO 链接所需的特殊索引。

---

## Clang LTO 标志

### 完整 LTO

```bash
clang -O2 -flto -fuse-ld=lld foo.c bar.c -o prog
```

### ThinLTO（大型项目首选）

```bash
# 编译
clang -O2 -flto=thin -c foo.c -o foo.o
clang -O2 -flto=thin -c bar.c -o bar.o

# 链接
clang -O2 -flto=thin -fuse-ld=lld foo.o bar.o -o prog \
    -Wl,--thinlto-cache-dir=/tmp/thinlto-cache

# ThinLTO 缓存大幅加速增量链接
```

### CMake 中配置 LTO

```cmake
# 对所有目标启用
set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)

# 或按目标启用（CMake 3.9+）
set_target_properties(myapp PROPERTIES INTERPROCEDURAL_OPTIMIZATION ON)
```

---

## MSVC LTCG

```cmd
REM 编译时启用全程序优化
cl /GL /O2 /c foo.cpp /Fo:foo.obj

REM 链接时启用 LTCG
link /LTCG foo.obj bar.obj /OUT:prog.exe

REM 或通过 MSBuild 属性：
<WholeProgramOptimization>true</WholeProgramOptimization>
```

`/GL` 编译 + `/LTCG` 链接 = MSVC 等效于 `-flto`。

---

## 链接器脚本基础

链接器脚本很少手写，但嵌入式系统必不可少：

```ld
/* Cortex-M 最小链接器脚本 */
MEMORY {
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}

SECTIONS {
    .text : {
        KEEP(*(.isr_vector))   /* 中断向量表必须排在最前面 */
        *(.text*)
        *(.rodata*)
    } > FLASH

    .data : {
        _sdata = .;
        *(.data*)
        _edata = .;
    } > RAM AT > FLASH        /* LMA 在 FLASH，VMA 在 RAM */

    .bss : {
        _sbss = .;
        *(.bss*)
        *(COMMON)
        _ebss = .;
    } > RAM

    _estack = ORIGIN(RAM) + LENGTH(RAM);
}
```

关键概念：

- `MEMORY`：定义带权限的地址区域
- `SECTIONS`：将节映射到区域
- `AT > FLASH`：加载地址在 FLASH，运行地址在 RAM（启动时复制）
- `KEEP(...)`：防止 `--gc-sections` 移除此节

---

## 常见链接器错误

| 错误 | 原因 | 解决方法 |
|-------|-------|-----|
| `undefined reference to 'foo'` | 库缺失 | 添加 `-lfoo`；将 `-l` 移至对象之后 |
| `cannot find -lfoo` | 库不在搜索路径 | 添加 `-L/path`；安装 `-dev` 包 |
| `multiple definition of 'x'` | 在多个翻译单元中定义 | 将其中一个改为 `static`；或在头文件中用 `extern` |
| `relocation truncated` | 地址超出重定位范围 | 使用 `-mcmodel=large`；或重组布局 |
| `version GLIBC_2.33 not found` | 二进制需要更新的 glibc | 在旧主机上构建；或静态链接 |
| `circular reference` | 归档相互依赖 | 使用 `--start-group`/`--end-group` |
| LTO 不匹配错误 | LTO 与非 LTO 对象混用 | 统一对所有对象重新使用 `-flto` 编译 |
| `file format not recognized` | 对象架构不匹配 | 检查是否所有对象都使用了正确的交叉编译器 |
