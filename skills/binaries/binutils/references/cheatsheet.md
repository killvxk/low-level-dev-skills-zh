# GNU Binutils 速查表

Source: <https://sourceware.org/binutils/docs/binutils/>
Source: <https://man7.org/linux/man-pages/man1/objcopy.1.html>

## 目录

1. [ar — 静态归档](#ar--静态归档)
2. [strip — 移除符号](#strip--移除符号)
3. [objcopy — 二进制转换](#objcopy--二进制转换)
4. [addr2line — 地址转源码](#addr2line--地址转源码)
5. [strings — 提取文本](#strings--提取文本)
6. [c++filt — 符号反混淆](#cfilt--符号反混淆)
7. [ranlib — 归档索引](#ranlib--归档索引)
8. [交叉编译工具命名规则](#交叉编译工具命名规则)

---

## ar — 静态归档

```bash
# 创建归档（r=插入, c=创建, s=索引）
ar rcs libfoo.a foo.o bar.o baz.o

# 列出内容
ar t libfoo.a
ar tv libfoo.a           # 详细模式（含大小和日期）

# 提取所有对象文件
ar x libfoo.a

# 提取特定对象文件
ar x libfoo.a foo.o

# 添加/替换对象文件
ar r libfoo.a newbar.o

# 删除对象文件
ar d libfoo.a oldbar.o

# 将对象文件移动到末尾
ar m libfoo.a foo.o

# 将对象文件打印到 stdout
ar p libfoo.a foo.o

# 显示符号索引
ar s libfoo.a            # 重建索引
nm libfoo.a              # 打印所有对象的符号
```

**ar 操作码：**

| 代码 | 含义 |
|------|---------|
| `r` | 向归档中插入/替换文件 |
| `d` | 从归档中删除文件 |
| `t` | 列出目录内容 |
| `x` | 提取文件 |
| `p` | 将文件打印到 stdout |
| `m` | 在归档内移动文件 |
| `s` | 写入对象文件索引 |

**ar 修饰符（附加到操作码后）：**

| 修饰符 | 含义 |
|----------|---------|
| `c` | 若归档不存在则创建 |
| `s` | 写入索引（等同于运行 ranlib） |
| `v` | 详细模式 |
| `u` | 仅更新比归档副本更新的文件 |
| `D` | 确定性模式（时间戳/UID 置零，用于可复现构建） |

对于 LTO 归档，用 `gcc-ar` 或 `llvm-ar` 替代 `ar`。

---

## strip — 移除符号

```bash
# 移除所有符号和调试信息（文件最小）
strip --strip-all prog

# 仅移除调试节（保留符号表供崩溃报告使用）
strip --strip-debug prog

# 仅移除未使用的符号（为共享库保留动态符号）
strip --strip-unneeded prog

# 输出到新文件（保留原始文件）
strip -o prog.stripped prog

# 剥离共享库（保留导出符号）
strip --strip-unneeded libfoo.so

# 剥离特定节
strip --remove-section=.comment prog

# 详细模式：显示移除了哪些内容
strip -v prog
```

**发布推荐工作流：**

```bash
# 1. 以完整符号构建
gcc -g -O2 -o prog main.c

# 2. 单独保存调试信息
objcopy --only-keep-debug prog prog.debug

# 3. 剥离发布二进制
strip --strip-debug prog

# 4. 添加 debuglink，使 GDB 可找到 prog.debug
objcopy --add-gnu-debuglink=prog.debug prog
```

---

## objcopy — 二进制转换

```bash
# 从二进制文件中分离调试信息
objcopy --only-keep-debug prog prog.debug
objcopy --strip-debug prog

# 添加 debuglink（GDB 自动查找调试文件）
objcopy --add-gnu-debuglink=prog.debug prog

# 将 ELF 转为原始二进制（嵌入式系统）
objcopy -O binary prog prog.bin

# 将 ELF 转为 Intel HEX（嵌入式系统）
objcopy -O ihex prog prog.hex

# 将 ELF 转为 Motorola S-record
objcopy -O srec prog prog.srec

# 将二进制文件作为命名节添加
objcopy --add-section .firmware=firmware.bin \
        --set-section-flags .firmware=alloc,load,readonly,contents \
        prog prog_with_fw

# 移除节
objcopy --remove-section .comment prog

# 重命名节
objcopy --rename-section .text=.boot_text prog

# 修改节标志
objcopy --set-section-flags .data=alloc,contents,load prog

# 将二进制块嵌入为可访问符号
objcopy -I binary -O elf64-x86-64 \
        --rename-section .data=.rodata,alloc,load,readonly,data,contents \
        data.bin data_blob.o
# 提供：_binary_data_bin_start, _binary_data_bin_end, _binary_data_bin_size

# 调整 ELF 入口点
objcopy --adjust-start=0x1000 prog

# 更改架构（极少使用，需谨慎）
objcopy -O elf64-little prog

# 压缩调试节
objcopy --compress-debug-sections prog
```

**-I / -O / -B 标志：**

| 标志 | 含义 |
|------|---------|
| `-I binary` | 输入为原始二进制 |
| `-I elf64-x86-64` | 输入为 64 位 ELF |
| `-O binary` | 输出为原始二进制 |
| `-O ihex` | 输出为 Intel HEX |
| `-O srec` | 输出为 Motorola SREC |
| `-O elf32-littlearm` | 输出为 32 位小端 ARM ELF |
| `-B i386:x86-64` | 设置架构 |

---

## addr2line — 地址转源码

```bash
# 单个地址
addr2line -e prog 0x400a12
# 输出：/home/user/src/main.c:42

# 带函数名
addr2line -e prog -f 0x400a12
# 输出：
# my_function
# /home/user/src/main.c:42

# 多个地址
addr2line -e prog -f 0x400a12 0x400b34 0x401000

# 显示内联帧（对内联函数很重要）
addr2line -e prog -f -i 0x400a12

# 格式化输出（合并函数名 + 文件:行号）
addr2line -e prog -p -f -i 0x400a12
# 输出：my_function at /home/user/src/main.c:42
#       (inlined by) caller at /home/user/src/main.c:100

# 配合崩溃日志使用
grep -oP '0x[0-9a-f]+' crash.log | addr2line -e prog -f -i

# 配合 gdb 回溯地址使用
# 从 bt 输出复制原始地址，通过管道传给 addr2line
```

需要二进制文件以 `-g` 编译。对于已剥离的二进制，将 `-e` 指向未剥离的调试构建或 `.debug` 文件。

---

## strings — 提取文本

```bash
# 默认：打印所有节中长度 >= 4 的字符串
strings prog

# 最小长度 8
strings -n 8 prog

# 显示文件偏移（十六进制）
strings -t x prog

# 显示文件偏移（十进制）
strings -t d prog

# 搜索特定节
strings -j .rodata prog       # GNU strings 带节过滤（部分版本支持）
objdump -s -j .rodata prog    # 更通用的替代方式

# 常见用途
strings prog | grep -i "version"
strings prog | grep -i "copyright"
strings prog | grep -i "password"   # 安全审计
strings /lib/x86_64-linux-gnu/libc.so.6 | grep "GLIBC_"  # 检查 glibc 符号版本
```

---

## c++filt — 符号反混淆

```bash
# 反混淆单个符号
c++filt _ZN3foo3barEv
# 输出：foo::bar()

# 从 stdin 反混淆（逐行读取）
echo "_ZN3foo3barEv" | c++filt

# 反混淆 nm 输出
nm prog | c++filt

# 反混淆崩溃日志
cat crash.log | c++filt

# 反混淆链接器错误（未定义引用）
# 复制错误中的符号并传入：
c++filt _ZNSt3__112basic_stringIcNS_11char_traitsIcEENS_9allocatorIcEEE6appendEPKcm

# 替代方式：nm 加 -C 标志（内联反混淆）
nm -C prog
```

---

## ranlib — 归档索引

```bash
# 重建归档的符号索引
ranlib libfoo.a

# 等同于：ar s libfoo.a

# 对于 LTO 归档，使用工具链特定版本：
gcc-ranlib libfoo.a    # GCC LTO
llvm-ranlib libfoo.a   # LLVM/Clang LTO
```

---

## 交叉编译工具命名规则

所有工具名称前加目标三元组前缀：

```bash
aarch64-linux-gnu-ar       rcs libfoo.a foo.o
aarch64-linux-gnu-strip    prog
aarch64-linux-gnu-objcopy  -O binary prog prog.bin
aarch64-linux-gnu-addr2line -e prog -f 0x400a12
aarch64-linux-gnu-nm       libfoo.a
aarch64-linux-gnu-ranlib   libfoo.a
aarch64-linux-gnu-strings  prog

arm-none-eabi-objcopy  -O binary firmware.elf firmware.bin
arm-none-eabi-objcopy  -O ihex   firmware.elf firmware.hex
arm-none-eabi-size     firmware.elf     # 检查 text/data/bss 大小
```
