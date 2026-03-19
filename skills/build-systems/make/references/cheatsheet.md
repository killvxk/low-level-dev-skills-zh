# GNU Make 速查表

来源：<https://www.gnu.org/software/make/manual/make.html>

## 自动变量

| 变量 | 含义 |
|------|------|
| `$@` | 目标文件名 |
| `$<` | 第一个先决条件 |
| `$^` | 所有先决条件（无重复） |
| `$+` | 所有先决条件（含重复） |
| `$?` | 比目标新的先决条件 |
| `$*` | 词干（模式规则中匹配的 `%` 部分） |
| `$(@D)` | `$@` 的目录部分 |
| `$(@F)` | `$@` 的文件部分 |
| `$(<D)` | `$<` 的目录部分 |
| `$(<F)` | `$<` 的文件部分 |

---

## 特殊目标

| 目标 | 作用 |
|------|------|
| `.PHONY: all clean` | 声明非文件目标 |
| `.DEFAULT_GOAL := all` | 设置默认目标 |
| `.SUFFIXES:` | 清除默认后缀规则 |
| `.SILENT:` | 全局抑制命令回显 |
| `.ONESHELL:` | 在同一个 shell 中运行所有配方行 |
| `.DELETE_ON_ERROR:` | 配方失败时删除目标文件 |

---

## 函数

| 函数 | 作用 |
|------|------|
| `$(wildcard *.c)` | 展开 glob |
| `$(patsubst %.c,%.o,files)` | 替换模式 |
| `$(subst from,to,text)` | 替换字面字符串 |
| `$(strip text)` | 去除空白 |
| `$(notdir path)` | 去除目录的文件名 |
| `$(dir path)` | 目录部分 |
| `$(basename file)` | 去除扩展名的文件名 |
| `$(suffix file)` | 仅扩展名 |
| `$(addprefix pre,list)` | 为每个词添加前缀 |
| `$(addsuffix suf,list)` | 为每个词添加后缀 |
| `$(filter %.c,list)` | 保留匹配的词 |
| `$(filter-out %.c,list)` | 移除匹配的词 |
| `$(sort list)` | 排序并去重 |
| `$(foreach var,list,expr)` | 循环 |
| `$(if cond,then,else)` | 条件判断 |
| `$(shell cmd)` | 执行 shell 命令 |
| `$(call var,arg1,arg2)` | 调用类函数变量 |
| `$(origin var)` | 变量的来源 |
| `$(value var)` | 不展开的变量值 |
| `$(info msg)` | 解析期间打印消息 |
| `$(error msg)` | 解析期间致命错误 |
| `$(warning msg)` | 解析期间警告 |

---

## 变量赋值

| 语法 | 类型 | 展开时机 |
|------|------|----------|
| `VAR = value` | 递归 | 使用时 |
| `VAR := value` | 简单 | 定义时 |
| `VAR ::= value` | POSIX 简单 | 定义时 |
| `VAR ?= value` | 条件 | 仅在未设置时 |
| `VAR += value` | 追加 | 取决于类型 |

---

## 条件语句

```makefile
ifeq ($(CC),gcc)
  CFLAGS += -fanalyzer
endif

ifneq ($(BUILD),release)
  CFLAGS += -g
endif

ifdef DEBUG
  CFLAGS += -DDEBUG
endif
```

---

## 多行变量

```makefile
define HELP_TEXT
用法: make [目标]
  all    - 构建所有内容
  clean  - 删除构建产物
endef

help:
	@echo '$(HELP_TEXT)'
```

---

## 仅顺序先决条件

```makefile
# build/ 必须存在，但其时间戳不触发重新构建
build/%.o: src/%.c | build
	$(CC) -c -o $@ $<
```

---

## 递归 make（慎用）

```makefile
SUBDIRS := lib src

.PHONY: all $(SUBDIRS)
all: $(SUBDIRS)

$(SUBDIRS):
	$(MAKE) -C $@
```

为保证正确性，优先使用基于 include 的平铺方案而非递归 make。

---

## 命令行覆盖

```bash
make CFLAGS="-O3 -march=native"    # 覆盖变量
make CC=clang                       # 更改编译器
make -n                             # 演习（打印命令）
make -B                             # 强制重新构建所有内容
make -k                             # 出错后继续
make -j$(nproc)                     # 并行构建
make -p                             # 打印数据库（所有规则）
make --warn-undefined-variables     # 捕获拼写错误
```
