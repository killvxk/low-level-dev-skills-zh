# Ninja 速查表

来源：<https://ninja-build.org/manual.html>

## 目录

1. [命令行](#命令行)
2. [子工具 (-t)](#子工具--t)
3. [build.ninja 格式](#buildninja-格式)
4. [变量与规则](#变量与规则)
5. [与 CMake 集成](#与-cmake-集成)
6. [故障排查](#故障排查)

---

## 命令行

```bash
ninja                          # 构建默认目标
ninja myapp                    # 构建特定目标
ninja install                  # 运行 install 目标
ninja clean                    # 删除输出（通过 -t clean）

ninja -j4                      # 恰好 4 个并行任务
ninja -j$(nproc)               # 使用全部可用 CPU
ninja -l4.0                    # 负载 > 4.0 时不启动新任务
ninja -k5                      # 最多 5 次失败后继续
ninja -k0                      # 无限继续

ninja -v                       # 详细：显示完整命令
ninja -n                       # 演习：显示将要运行的内容
ninja -C build/                # 先切换到 build/ 目录

ninja -d explain myapp         # 解释目标为何需要重新构建
ninja -d keepdepfile           # 使用后保留 .d 文件
ninja -d keeprsp               # 保留 .rsp 响应文件
ninja -d stats                 # 结束时打印构建统计信息
```

---

## 子工具 (-t)

```bash
# 列出所有目标
ninja -t targets
ninja -t targets all           # 所有目标（包括中间目标）
ninja -t targets rule cc       # 使用规则 'cc' 的目标

# 清理构建输出
ninja -t clean                 # 删除所有构建文件
ninja -t clean myapp           # 仅清理特定目标
ninja -t clean -g              # 同时删除生成文件

# 查询目标的依赖
ninja -t query myapp

# 生成依赖关系图（graphviz）
ninja -t graph myapp | dot -Tsvg -o deps.svg
ninja -t graph | dot -Tsvg -o all_deps.svg

# 生成 compile_commands.json（若规则支持）
ninja -t compdb cc cxx > compile_commands.json

# 列出所有规则
ninja -t rules

# 浏览（需要 curses）
ninja -t browse --port=8080 myapp
```

---

## build.ninja 格式

Ninja 文件几乎总是由 CMake 或其他工具生成。理解格式有助于调试生成的构建。

### 最小示例

```ninja
# 变量声明
cc = gcc
cflags = -Wall -O2

# 规则：如何将输入转换为输出
rule compile_c
  command = $cc $cflags -c $in -o $out
  description = CC $in
  depfile = $out.d
  deps = gcc             # 告知 ninja 读取 gcc 风格的 .d 文件

rule link
  command = $cc -o $out $in
  description = LINK $out

# 构建边：用具体文件实例化规则
build src/foo.o: compile_c src/foo.c
build src/bar.o: compile_c src/bar.c

# 链接
build myapp: link src/foo.o src/bar.o

# 伪目标：总是过期
build clean: phony
build all: phony myapp

# 默认目标（未指定时构建）
default all
```

### 关键概念

| 概念 | 说明 |
|------|------|
| `rule` | 定义构建命令模板 |
| `build` | 用具体文件实例化规则 |
| `$in` | 以空格分隔的输入文件列表 |
| `$out` | 以空格分隔的输出文件列表 |
| `$depfile` | Makefile 风格依赖文件（`.d`）的路径 |
| `deps = gcc` | 告知 ninja 解析 gcc 风格的 depfile 并管理 |
| `deps = msvc` | 解析 MSVC 风格的 `/showIncludes` 输出 |
| `phony` | 伪目标；总是被认为已过期 |
| `default` | 命令行未指定时构建的目标 |

---

## 变量与规则

### 特殊变量

| 变量 | 展开时机 |
|------|----------|
| `$in` | 构建边的输入文件 |
| `$out` | 构建边的输出文件 |
| `$depfile` | 依赖文件路径 |

### 变量作用域

```ninja
# 全局变量
cflags = -O2

# 规则级变量（在规则内覆盖全局）
rule compile_c
  command = gcc $cflags -c $in -o $out
  cflags = -O0      # 在规则内遮蔽全局变量

# 构建边变量（仅对此构建边覆盖）
build slow.o: compile_c slow.c
  cflags = -O0 -g   # 仅对此边有效
```

### 响应文件（用于过长的命令行）

```ninja
rule link
  command = gcc @$out.rsp -o $out
  rspfile = $out.rsp
  rspfile_content = $in $LINK_FLAGS
```

---

## 与 CMake 集成

```bash
# 生成 Ninja 构建文件
cmake -S . -B build -G Ninja

# 构建
cmake --build build
# 或：cd build && ninja

# 并行构建
cmake --build build -- -j$(nproc)

# 详细（查看实际命令）
cmake --build build -- -v
# 或：VERBOSE=1 ninja -C build

# 构建特定目标
cmake --build build --target myapp

# 清理
cmake --build build --target clean

# 多配置 Ninja
cmake -S . -B build -G "Ninja Multi-Config"
cmake --build build --config Release
cmake --build build --config Debug
```

### 生成 compile_commands.json

```bash
cmake -S . -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
ln -sf build/compile_commands.json .
```

---

## 故障排查

| 问题 | 原因 | 解决方法 |
|------|------|----------|
| `ninja: error: 'foo.o', needed by 'prog', missing and no known rule` | 文件缺失/规则未生成 | 重新运行 cmake；检查 `add_executable` 源文件 |
| 构建未拾取更改 | `build.ninja` 过时 | 重新运行 `cmake -S . -B build` |
| `ninja: build stopped: subcommand failed` | 编译/链接失败 | 阅读此行之前的报错；使用 `-v` 查看完整命令 |
| 并行构建输出混乱 | 多个任务同时写 stdout | 使用 `ninja -j1` 串行化；或添加 `pool console` |
| 循环依赖 | 目标间接依赖自身 | 检查 CMake `target_link_libraries` 中的循环 |
| 增量构建极慢 | 过多冗余构建边 | 检查 glob 或生成文件是否导致不必要的重新构建 |

### 调试目标为何重新构建

```bash
ninja -d explain myapp 2>&1 | head -30
```

输出将显示哪个依赖比目标更新，从而触发了重新构建。
