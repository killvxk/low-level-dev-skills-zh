# GCC 示例与错误模式

## 目录

1. [标准构建配方](#标准构建配方)
2. [常见错误模式](#常见错误模式)
3. [预处理器检查](#预处理器检查)
4. [汇编输出](#汇编输出)

---

## 标准构建配方

### 调试构建

```bash
gcc -std=c11 -g -Og -Wall -Wextra -Wpedantic -o prog src/*.c
```

### 发布构建

```bash
gcc -std=c11 -O2 -DNDEBUG -Wall -fstack-protector-strong -D_FORTIFY_SOURCE=2 \
    -o prog src/*.c
```

### 共享库

```bash
gcc -std=c11 -O2 -fPIC -Wall -shared -Wl,-soname,libfoo.so.1 \
    -o libfoo.so.1.0 foo.c
ln -sf libfoo.so.1.0 libfoo.so.1
ln -sf libfoo.so.1   libfoo.so
```

### 独立环境（嵌入式）

```bash
arm-none-eabi-gcc -std=c11 -O2 -g -Wall \
    -mcpu=cortex-m4 -mthumb -mfloat-abi=hard -mfpu=fpv4-sp-d16 \
    -ffreestanding -nostdlib \
    -T linker.ld -o firmware.elf startup.s main.c
```

---

## 常见错误模式

### undefined reference to 'foo'

**原因：** 链接器找不到该符号。最常见的原因：

1. 缺少 `-lfoo` 标志
2. 库列在需要它的目标文件之前

```bash
# 错误：库在目标文件之前
gcc main.o -lz -o prog       # 如果 main.o 使用 zlib，这可能失败
# 正确
gcc main.o -o prog -lz       # -l 标志放在目标文件之后
```

### multiple definition of 'x'

变量在头文件中被*定义*（而非仅声明），且该头文件被多个编译单元包含。

```c
// header.h — 错误
int counter = 0;    // 定义

// header.h — 正确
extern int counter; // 仅声明

// counter.c
int counter = 0;    // 唯一定义
```

### implicit declaration of function（C99+：错误）

缺少 `#include`。添加头文件或前向声明该函数。

```bash
# 查找哪个头文件声明了某个函数
man 3 strdup | grep SYNOPSIS
```

### relocation truncated to fit: R_X86_64_PC32

二进制文件超过 2 GB，或符号超出 32 位相对重定位的范围。

```bash
# 修复：使用 large 代码模型
gcc -mcmodel=large -O2 -o prog ...
```

### ABI 不匹配（C++）

混用了以不同 `-std=c++NN` 编译的目标文件，或使用了不同版本的 `libstdc++`。症状：链接时找不到 `std::string` 或 `std::list` 的方法。

修复：使用相同的 `-std=` 编译所有编译单元，并链接到同一个运行时。

### 信号处理程序中的栈溢出 / SIGSEGV

x86-64 信号处理程序中使用了红区。修复：内核/信号代码使用 `-mno-red-zone`。

---

## 预处理器检查

```bash
# 完整预处理输出
gcc -E src.c -o src.i

# 显示所有预定义宏
gcc -dM -E - < /dev/null

# 按顺序显示宏 + include
gcc -dD -E src.c

# 检查 __GNUC__ 的值
gcc -dM -E - < /dev/null | grep GNUC

# 查找 include 搜索路径
gcc -v -E - < /dev/null 2>&1 | sed -n '/#include </,/End of search/p'
```

---

## 汇编输出

```bash
# 默认（AT&T）语法
gcc -S -O2 foo.c -o foo.s

# Intel 语法
gcc -S -masm=intel -O2 foo.c -o foo.s

# C 源码与汇编交错
gcc -S -O2 -fverbose-asm foo.c -o foo.s

# 从目标文件反汇编（使用 objdump）
objdump -d -M intel -S foo.o   # -S 交错源码（需要 -g）
```
