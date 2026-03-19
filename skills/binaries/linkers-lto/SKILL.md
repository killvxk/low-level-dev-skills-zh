---
name: linkers-lto
description: 链接器与链接时优化（LTO）技能。适用场景：配置 GNU ld、gold 或 lld 的链接器标志、诊断链接顺序问题或链接时未定义符号、在实际项目中安全启用 LTO、或理解跨模块优化的权衡。触发条件：涉及链接器标志、-flto、ThinLTO、LTCG、--gc-sections、链接顺序错误、弱符号，或链接器脚本的查询。
---

# 链接器与 LTO

## 用途

引导完成链接器选择、常用链接器标志、链接顺序问题、LTO 配置及符号可见性管理。

## 触发场景

- "链接时出现 `undefined reference`"
- "如何在实际项目中启用 LTO？"
- "应该用哪个链接器：ld、gold 还是 lld？"
- "如何用 `--gc-sections` 缩减二进制体积？"
- "如何编写或理解链接器脚本？"
- "我遇到了重复符号或弱符号问题"

## 工作流程

### 1. 链接器选择

| 链接器 | 调用方式 | 优势 |
|--------|-----------|-----------|
| GNU ld (BFD) | 默认 | 通用、稳定 |
| gold | `-fuse-ld=gold` | 比 ld 更快（尤其 C++）；支持 LTO 插件 |
| lld (LLVM) | `-fuse-ld=lld` | 最快、并行、Clang LTO 必需 |

```bash
# 在 GCC 或 Clang 中使用 lld
gcc -fuse-ld=lld -o prog ...
clang -fuse-ld=lld -o prog ...

# 检查实际使用的链接器
gcc -v -o prog main.c 2>&1 | grep 'Invoking'
```

### 2. 常用链接器标志

```bash
# 通过编译器驱动传递链接器标志：
# -Wl,flag1,flag2   （逗号分隔，无空格）
# -Wl,flag1 -Wl,flag2  （分别用 -Wl 传递）

gcc main.c -o prog \
  -Wl,-rpath,/opt/mylibs/lib \     # 运行时库搜索路径
  -Wl,--as-needed \                 # 仅链接实际使用的库
  -Wl,--gc-sections \               # 移除未使用节（需 -ffunction-sections -fdata-sections）
  -Wl,-z,relro \                    # 启动后将重定位设为只读
  -Wl,-z,now \                      # 启动时解析所有符号（完全 RELRO）
  -L/opt/mylibs/lib -lfoo
```

### 3. 链接顺序（GNU ld）

GNU ld 从左到右处理归档文件。库必须位于需要它的对象之后。

```bash
# 错误：libfoo 提供 main.o 需要的符号
gcc main.o -lfoo libdep.a -o prog   # 若 libdep.a 依赖 libfoo 则可能失败

# 正确：依赖项位于被依赖项之后
gcc main.o -lfoo -ldep -o prog

# 若归档之间存在循环依赖：
gcc main.o -Wl,--start-group -lfoo -lbar -Wl,--end-group -o prog
# --start-group/--end-group：重复搜索直到没有新符号被解析
```

### 4. GCC LTO

```bash
# 编译阶段
gcc -O2 -flto -ffunction-sections -fdata-sections -c foo.c -o foo.o
gcc -O2 -flto -ffunction-sections -fdata-sections -c bar.c -o bar.o

# 链接阶段（必须再次传递 -flto）
gcc -O2 -flto -Wl,--gc-sections foo.o bar.o -o prog

# 归档：必须使用 gcc-ar / gcc-ranlib，而非普通 ar
gcc-ar rcs libfoo.a foo.o
gcc-ranlib libfoo.a
```

并行 LTO：

```bash
gcc -O2 -flto=auto foo.o bar.o -o prog   # 使用 jobserver
gcc -O2 -flto=4   foo.o bar.o -o prog    # 4 个并行任务
```

### 5. Clang / lld 的 LTO

```bash
# 完整 LTO
clang -O2 -flto -fuse-ld=lld foo.c bar.c -o prog

# ThinLTO（速度更快，质量接近）
clang -O2 -flto=thin -fuse-ld=lld foo.c bar.c -o prog

# CMake 中启用 LTO
set(CMAKE_INTERPROCEDURAL_OPTIMIZATION ON)   # 启用 -flto
```

ThinLTO 支持缓存：对未修改模块的后续构建速度更快。
缓存目录通过 `-Wl,--thinlto-cache-dir=/tmp/thinlto-cache` 指定。

### 6. 死代码剥离

```bash
# 编译时按函数/数据单独分节
gcc -O2 -ffunction-sections -fdata-sections -c foo.c -o foo.o

# 链接时执行垃圾回收
gcc -Wl,--gc-sections foo.o -o prog

# 验证移除了哪些内容
gcc -Wl,--gc-sections -Wl,--print-gc-sections foo.o -o prog 2>&1 | head -20
```

在 macOS 上，链接器默认剥离死代码（`-dead_strip`）。

### 7. 符号可见性

控制可见性可减小 DSO 体积并改善 LTO 效果：

```bash
# 默认隐藏所有符号，显式导出
gcc -fvisibility=hidden -O2 -shared -fPIC foo.c -o libfoo.so

# 在源码中标记导出符号：
__attribute__((visibility("default"))) int my_public_function(void);
```

或使用版本脚本：

```text
# foo.ver
{
  global: my_public_function; my_other_public;
  local: *;
};
```

```bash
gcc -Wl,--version-script=foo.ver -shared -fPIC -o libfoo.so foo.o
```

### 8. 常见链接器错误

| 错误 | 原因 | 解决方法 |
|-------|-------|-----|
| `undefined reference to 'foo'` | 库缺失或顺序错误 | 添加 `-lfoo`；将其移至需要它的对象之后 |
| `multiple definition of 'foo'` | 符号在两个翻译单元中定义 | 移除重复定义；使用 `static` 或 `extern` |
| `cannot find -lfoo` | 库不在搜索路径中 | 添加 `-L/path/to/lib`；安装开发包 |
| `relocation truncated` | 重定位中地址溢出 | 使用 `-mcmodel=large`；重新组织镜像布局 |
| `version 'GLIBC_2.33' not found` | 二进制需要更新的 glibc | 静态链接或在旧主机上重新构建 |
| `circular reference` | 归档之间相互依赖 | 使用 `--start-group`/`--end-group` |

### 9. 链接器 Map 文件

```bash
# 生成 map 文件（显示符号 → 节 → 文件的映射）
gcc -Wl,-Map=prog.map -o prog foo.o bar.o
less prog.map
```

用于调试二进制体积和符号放置问题。

完整的链接器与 LTO 标志参考，见 [references/flags.md](references/flags.md)。

## 相关技能

- 使用 `skills/binaries/elf-inspection` 检查生成的二进制文件
- 使用 `skills/compilers/gcc` 或 `skills/compilers/clang` 了解编译阶段的 LTO 标志
- 使用 `skills/binaries/binutils` 使用 ar、strip、objcopy
