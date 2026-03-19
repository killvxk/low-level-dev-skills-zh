---
name: make
description: GNU Make 构建系统技能，适用于 C/C++ 项目。适用场景：编写或调试 Makefile、理解模式规则和自动依赖生成、管理 CFLAGS/LDFLAGS、将临时编译命令转换为可维护的 Makefile，或诊断增量构建问题。触发条件：涉及 Makefile、make 目标、模式规则、伪目标（phony target）、依赖跟踪、递归 make 或 make 报错的查询。
---

# GNU Make

## 目的

引导开发者掌握 C/C++ 项目的惯用 Makefile 模式：伪目标（phony target）、模式规则、自动依赖生成及常见构建惯例。

## 触发场景

- "如何为我的 C 项目编写 Makefile？"
- "我的 Makefile 每次都重新构建所有内容"
- "如何在 Make 中添加依赖跟踪？"
- "`$@`、`$<`、`$^` 是什么意思？"
- "出现 'make: Nothing to be done for all' 怎么办？"
- "如何将 shell 编译脚本转换为 Makefile？"

## 工作流程

### 1. C 语言最小正确 Makefile

```makefile
CC      := gcc
CFLAGS  := -std=c11 -Wall -Wextra -g -O2
LDFLAGS :=
LDLIBS  :=

SRCS    := $(wildcard src/*.c)
OBJS    := $(SRCS:src/%.c=build/%.o)
TARGET  := build/prog

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) $(LDFLAGS) -o $@ $^ $(LDLIBS)

build/%.o: src/%.c | build
	$(CC) $(CFLAGS) -c -o $@ $<

build:
	mkdir -p build

clean:
	rm -rf build
```

自动变量说明：

- `$@` — 目标名
- `$<` — 第一个先决条件
- `$^` — 所有先决条件（去重）
- `$*` — 词干（模式规则中 `%` 匹配的部分）
- `$(@D)` — `$@` 的目录部分

### 2. 自动依赖生成

不添加依赖跟踪时，修改头文件不会触发引用该头文件的 `.c` 文件重新编译。

```makefile
CC      := gcc
CFLAGS  := -std=c11 -Wall -Wextra -g -O2
DEPFLAGS = -MMD -MP            # -MMD：生成 .d 文件；-MP：为头文件生成伪目标

SRCS    := $(wildcard src/*.c)
OBJS    := $(SRCS:src/%.c=build/%.o)
DEPS    := $(OBJS:.o=.d)
TARGET  := build/prog

.PHONY: all clean

all: $(TARGET)

$(TARGET): $(OBJS)
	$(CC) $(LDFLAGS) -o $@ $^ $(LDLIBS)

build/%.o: src/%.c | build
	$(CC) $(CFLAGS) $(DEPFLAGS) -MF $(@:.o=.d) -c -o $@ $<

-include $(DEPS)    # '-' 忽略首次构建时不存在 .d 文件的错误

build:
	mkdir -p build

clean:
	rm -rf build
```

### 3. 模式规则速查

```makefile
# 编译 C
%.o: %.c
	$(CC) $(CFLAGS) -c -o $@ $<

# 编译 C++
%.o: %.cpp
	$(CXX) $(CXXFLAGS) -c -o $@ $<

# 生成汇编
%.s: %.c
	$(CC) $(CFLAGS) -S -o $@ $<

# 对每个文件运行工具
build/%.processed: src/%.raw | build
	mytool $< > $@
```

### 4. 常见 Make 模式

#### 调试与发布构建

```makefile
BUILD ?= release

ifeq ($(BUILD),debug)
  CFLAGS += -g -Og -DDEBUG
else
  CFLAGS += -O2 -DNDEBUG
endif
```

用法：`make BUILD=debug`

#### 并行构建

```bash
make -j$(nproc)     # 使用全部 CPU
make -j4            # 恰好 4 个任务
```

加 `-Otarget`（或 `-O`）可保证输出顺序：`make -j$(nproc) -O`

#### 详细输出

```makefile
# 在 Makefile 中：用 @ 抑制回显
build/%.o: src/%.c | build
	@echo "  CC  $<"
	@$(CC) $(CFLAGS) -c -o $@ $<
```

通过 `make V=1` 覆盖静默（当使用 `$(V)` 守卫时）：

```makefile
Q := $(if $(V),,@)
build/%.o: src/%.c
	$(Q)$(CC) $(CFLAGS) -c -o $@ $<
```

#### 安装

```makefile
PREFIX ?= /usr/local

install: $(TARGET)
	install -d $(DESTDIR)$(PREFIX)/bin
	install -m 0755 $(TARGET) $(DESTDIR)$(PREFIX)/bin/
```

### 5. 多目录项目

对中型项目，避免使用递归 make（脆弱且缓慢）。改用平铺 Makefile 并包含子 makefile：

```makefile
# project/Makefile
include lib/module.mk
include src/app.mk
```

```makefile
# lib/module.mk
LIB_SRCS := $(wildcard lib/*.c)
LIB_OBJS := $(LIB_SRCS:lib/%.c=build/lib_%.o)
OBJS      += $(LIB_OBJS)

build/lib_%.o: lib/%.c
	$(CC) $(CFLAGS) -c -o $@ $<
```

### 6. 常见错误

| 错误 | 原因 | 解决方法 |
|------|------|----------|
| `No rule to make target 'foo.o'` | 缺少源文件或规则 | 检查源文件路径和模式规则 |
| `Nothing to be done for 'all'` | 目标已是最新 | 触摸一个源文件或运行 `make clean` |
| `Circular dependency dropped` | 目标依赖自身 | 检查依赖链 |
| `missing separator` | Tab 与空格混用 | 配方必须使用 Tab，不能用空格 |
| `*** multiple target patterns` | 模式规则语法错误 | 检查 `%` 位置 |
| 每次都重新构建 | 时间戳错误，或缺少 PHONY | 检查 `date`；确保 `all` 在 `.PHONY` 中 |
| 头文件修改未被检测 | 无依赖跟踪 | 添加 `-MMD -MP` 和 `-include $(DEPS)` |

完整变量和函数参考，见 [references/cheatsheet.md](references/cheatsheet.md)。

## 相关技能

- CMake 项目使用 `skills/build-systems/cmake`
- 以 Ninja 作为 make 后端时使用 `skills/build-systems/ninja`
- CFLAGS 详细说明使用 `skills/compilers/gcc`
