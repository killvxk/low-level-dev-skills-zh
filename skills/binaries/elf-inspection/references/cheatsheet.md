# ELF 检查速查表

Source: <https://man7.org/linux/man-pages/man1/readelf.1.html>
Source: <https://man7.org/linux/man-pages/man1/objdump.1.html>
Source: <https://man7.org/linux/man-pages/man1/nm.1.html>
Source: <https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html-single/developing_c_and_cpp_applications_in_rhel_8/index>

## 快速参考

| 任务 | 命令 |
|------|---------|
| 文件类型 | `file prog` |
| 节大小 | `size prog` / `size --format=sysv prog` |
| 动态依赖 | `ldd prog` |
| 所有符号 | `nm prog` |
| 动态符号 | `nm -D lib.so` |
| C++ 反混淆 | `nm -C prog` |
| 未定义符号 | `nm -u prog` |
| ELF 头 | `readelf -h prog` |
| 节列表 | `readelf -S prog` |
| 段列表 | `readelf -l prog` |
| 动态节 | `readelf -d prog` |
| 符号表 | `readelf -s prog` |
| 重定位 | `readelf -r prog` |
| 注释（Build ID） | `readelf -n prog` |
| 反汇编 | `objdump -d prog` |
| Intel 语法 | `objdump -d -M intel prog` |
| 源码 + 汇编 | `objdump -d -S prog` |
| 字符串提取 | `strings prog` |
| 节十六进制转储 | `objdump -s -j .rodata prog` |

---

## nm 符号类型码

| 代码 | 含义 |
|------|---------|
| `T` | 全局函数（代码节） |
| `t` | 局部函数（代码节） |
| `D` | 全局已初始化数据 |
| `d` | 局部已初始化数据 |
| `B` | 全局未初始化数据（BSS） |
| `b` | 局部未初始化数据 |
| `R` | 全局只读数据 |
| `r` | 局部只读数据 |
| `U` | 未定义（外部依赖） |
| `W` | 全局弱符号 |
| `w` | 局部弱符号 |
| `V` | 弱对象（C++） |
| `I` | 间接引用 |
| `A` | 绝对符号 |
| `C` | 公共符号 |

---

## readelf 节说明

典型 ELF 中的关键节：

| 节名 | 内容 |
|---------|---------|
| `.text` | 可执行代码 |
| `.data` | 已初始化的全局/静态变量 |
| `.bss` | 未初始化的全局变量（启动时清零） |
| `.rodata` | 只读数据（字符串字面量、常量） |
| `.plt` | 过程链接表（PLT，延迟绑定） |
| `.got` | 全局偏移表（GOT） |
| `.got.plt` | PLT 条目的 GOT |
| `.dynsym` | 动态符号表 |
| `.dynstr` | 动态符号字符串 |
| `.rela.dyn` | `.data`/`.got` 的重定位 |
| `.rela.plt` | PLT 的重定位 |
| `.debug_*` | DWARF 调试信息 |
| `.note.gnu.build-id` | Build ID（内容的 SHA1） |
| `.gnu.hash` | 快速符号查找哈希表 |

---

## 加固检查

```bash
# PIE：ET_DYN = PIE 可执行文件（位置无关）
readelf -h prog | grep 'Type:'

# RELRO
readelf -l prog | grep 'GNU_RELRO'
readelf -d prog | grep BIND_NOW   # 完全 RELRO 需要 BIND_NOW

# NX（不可执行栈）
readelf -l prog | grep 'GNU_STACK'
# 标志应为 'RW' 而非 'RWE'

# 栈保护器
nm prog | grep __stack_chk_fail

# FORTIFY_SOURCE
nm prog | grep __memcpy_chk

# checksec（综合检查）
checksec --file=prog --output=json
```

---

## 共享库 SONAME

```bash
# 检查 SONAME
readelf -d libfoo.so | grep SONAME
objdump -p libfoo.so | grep SONAME

# 正确创建符号链接
ln -sf libfoo.so.1.2.3 libfoo.so.1
ln -sf libfoo.so.1 libfoo.so
```
