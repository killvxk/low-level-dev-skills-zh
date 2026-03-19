---
name: ninja
description: Ninja 构建系统技能。适用场景：诊断 Ninja 构建失败、理解 Ninja 作为低级构建执行器（由 CMake 或其他元构建系统生成）的角色、调整并行度、解读 Ninja 输出，或处理 build.ninja 文件。触发条件：涉及 ninja 报错、ninja 并行度、ninja 详细输出、build.ninja 格式，或 Ninja 作为 CMake 生成器的查询。
---

# Ninja

## 目的

引导开发者将 Ninja 用作构建执行器：诊断失败、控制并行度、从 CMake 生成，以及在需要时理解 `.ninja` 文件格式。

## 触发场景

- "Ninja 失败了——如何获取更多输出？"
- "如何在 CMake 中使用 Ninja？"
- "Ninja 使用多少个并行任务？"
- "如何在 Ninja 中添加自定义构建步骤？"
- "`build.ninja` 文件是什么？"

## 工作流程

### 1. Ninja 作为 CMake 生成器

Ninja 最常见的用途是作为 CMake 的构建执行器：

```bash
# 使用 Ninja 配置
cmake -S . -B build -G Ninja
cmake --build build                    # 内部调用 ninja

# 或直接调用 ninja
cd build && ninja

# 指定并行度
ninja -j4
ninja -j$(nproc)

# 构建特定目标
ninja myapp
ninja install
```

CMake 也支持 `Ninja Multi-Config`（多配置 Ninja）：

```bash
cmake -S . -B build -G "Ninja Multi-Config"
cmake --build build --config Release
cmake --build build --config Debug
```

### 2. 详细输出与诊断

```bash
# 显示完整命令（而非 [CC] foo.c）
ninja -v

# 演习（显示将要构建的内容）
ninja -n

# 显示目标需要重新构建的原因
ninja -d explain myapp

# 打印所有目标
ninja -t targets all

# 按规则分组打印目标
ninja -t targets rule cc

# 依赖关系图（graphviz）
ninja -t graph myapp | dot -Tsvg -o deps.svg
```

### 3. 常用 Ninja 标志

| 标志 | 作用 |
|------|------|
| `-j N` | 并行任务数（默认：CPU 数 + 2） |
| `-l N` | 负载均值 > N 时不启动新任务 |
| `-k N` | N 次失败后继续（默认 1） |
| `-v` | 详细：显示完整命令行 |
| `-n` | 演习 |
| `-C dir` | 执行前切换到 `dir` 目录 |
| `-t tool` | 运行子工具（`clean`、`query`、`targets`、`graph`、`compdb`） |

### 4. 清理

```bash
ninja -t clean          # 删除构建输出
ninja -t clean -g       # 同时删除生成文件
```

或通过 CMake：

```bash
cmake --build build --target clean
```

### 5. compile_commands.json

Ninja（通过 CMake）可生成供 IDE 集成和 clang-tidy 使用的 `compile_commands.json`：

```bash
cmake -S . -B build -G Ninja -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
ln -sf build/compile_commands.json .
```

### 6. build.ninja 格式（参考）

极少手写，但了解格式有助于调试：

```ninja
# 变量
cflags = -Wall -O2

# 规则
rule cc
  command = gcc $cflags -c $in -o $out
  description = CC $in

# 构建边
build foo.o: cc foo.c

# 伪目标
build all: phony foo.o

# 默认目标
default all
```

关键概念：

- `rule`：定义如何从输入产生输出
- `build`：用具体文件实例化规则
- `$in` / `$out`：输入/输出的自动变量
- `phony`：总是被认为已过期的目标（类似 make 中的 `.PHONY`）

### 7. Ninja 子工具

```bash
# 列出所有构建目标
ninja -t targets

# 查询目标的依赖
ninja -t query myapp

# 清理（已提及）
ninja -t clean

# 生成 compile_commands.json（若生成器支持）
ninja -t compdb cc cxx > compile_commands.json

# 列出规则
ninja -t rules
```

### 8. 常见问题

| 问题 | 原因 | 解决方法 |
|------|------|----------|
| `ninja: error: 'foo.o', needed by 'prog', missing and no known rule to make it` | 缺少构建规则 | 用 CMake 重新生成；检查 `add_executable` 源文件列表 |
| 构建未拾取更改 | `build.ninja` 过时 | 重新运行 `cmake -S . -B build` |
| 并行构建速度极慢 | I/O 密集型构建 `-j` 过高 | 使用 `-l$(nproc)` 按负载限制 |
| 循环依赖 | 规则依赖自身 | 检查 CMake 目标依赖关系 |

完整的 Ninja 命令参考、`build.ninja` 格式详情及 CMake 集成模式，见 [references/cheatsheet.md](references/cheatsheet.md)。

## 相关技能

- 生成 Ninja 文件的 CMake 配置使用 `skills/build-systems/cmake`
- 基于 Make 的项目使用 `skills/build-systems/make`
