# AGENTS.md

本仓库中 AI 智能体的工作指南。

## 项目概述

一套精心整理的 AI 智能体技能（skill），用于系统级和低级 C/C++ 开发工具链。每个技能（skill）是一个遵循 [SKILL.md 格式（SKILL.md format）](https://github.com/anthropics/skills) 的 Markdown 文件。技能按类别组织，并相互交叉引用。

## 仓库结构

```
skills/
├── compilers/        # gcc, clang, llvm, msvc-cl, cross-gcc
├── debuggers/        # gdb, lldb, core-dumps
├── profilers/        # linux-perf, valgrind, flamegraphs
├── build-systems/    # cmake, make, ninja
├── binaries/         # elf-inspection, linkers-lto, binutils
├── runtimes/         # sanitizers, fuzzing
└── low-level-programming/  # assembly-x86, assembly-arm, interpreters
```

每个技能包含一个 `SKILL.md` 文件，以及可选的 `references/` 目录（存放详细内容）。

## 验证命令

```bash
# 验证 Markdown 格式（需要 markdownlint-cli）
markdownlint skills/**/*.md

# 检查技能的前置元数据（frontmatter）是否为有效 YAML
head -5 skills/compilers/gcc/SKILL.md

# 验证所有技能是否包含必需章节
grep -l "## Purpose" skills/**/SKILL.md | wc -l
grep -l "## Triggers" skills/**/SKILL.md | wc -l
grep -l "## Workflow" skills/**/SKILL.md | wc -l
grep -l "## Related" skills/**/SKILL.md | wc -l

# 检查交叉引用格式（应使用反引号（backtick），而非链接形式）
grep -r "skills/[a-z]" skills/ --include="*.md" | grep -v "`skills/"
```

## SKILL.md 格式

### YAML 前置元数据（Frontmatter）

```yaml
---
name: skill-name
description: <skill-name> skill for <domain>. Use when <scenarios>. Activates on <triggers>.
---
```

- `name`：小写字母，连字符分隔，与目录名一致
- `description`：必须包含 "Use when"（使用场景）和 "Activates on"（激活条件）子句

### 必需章节

每个 SKILL.md 必须包含：

1. **Purpose（用途）**（1-2 句话）：描述该技能的功能
2. **Triggers（触发条件）**（4-6 条）：激活该技能的用户查询模式
3. **Workflow（工作流程）**（编号子章节）：分步骤指导，包含：
   - 决策树（代码块中的 ASCII 图）
   - 命令表格
   - 带语言标签的代码示例
   - 错误/症状对照表
4. **Related skills（相关技能）**（2 条以上引用）：使用反引号格式的交叉引用

## 代码风格规范

### Markdown

- 正文最大长度：500 行（详尽的列表内容放入 `references/` 目录）
- 代码块：始终包含语言标签（` ```bash `、` ```c `、` ```cmake `）
- 表格：使用管道符（pipe）语法，含表头分隔行
- 列表：无序列表用 `-`，有序列表用 `1.`

### 交叉引用

技能引用使用反引号格式：
- **正确**：`skills/compilers/gcc`
- **错误**：`"the gcc skill"` 或 `[gcc](skills/compilers/gcc)`

内部引用格式：`[references/flags.md](references/flags.md)`

### 命名规范

- 技能目录：小写字母，连字符分隔（如 `linux-perf`、`cross-gcc`）
- SKILL.md：始终大写
- 参考文件：小写字母加扩展名（如 `flags.md`、`cheatsheet.md`）

### 代码示例

代码示例应满足：
- 尽可能完整且可编译
- 附有注释说明用途
- 相关命令之间用空行分组

```bash
# 注释说明用途
gcc -Wall -Wextra -O2 -o prog main.c

# 相关命令跟在空行之后
./prog
```

### 表格

| 命令 | 效果 |
|------|------|
| `cmd` | 描述 |

| 症状 | 原因 | 修复方法 |
|------|------|----------|
| 错误信息 | 根本原因 | 解决方案 |

### 决策树

```
问题？
├── 是 → 执行 A
└── 否 → 执行 B
```

## 常见工作流程

### 添加新技能

1. 创建 `skills/<category>/<skill-name>/SKILL.md`
2. 添加必需章节（Purpose、Triggers、Workflow、Related skills）
3. 若内容超过 500 行，创建 `references/` 目录
4. 更新 README.md 中的技能表格
5. 在 2 个以上相关技能中添加交叉引用

### 更新已有技能

1. 保持正文在 500 行以内
2. 将详尽的标志（flag）列表移入 `references/` 目录
3. 保留编号的工作流程子章节
4. 保留已有的交叉引用

### 验证变更

1. 运行 `markdownlint skills/**/*.md`
2. 验证前置元数据中包含 `name` 和 `description` 字段
3. 检查所有代码块是否带有语言标签
4. 确认交叉引用使用反引号格式
5. 确保 Related skills 章节包含 2 条以上引用

## 质量检查清单

- [ ] 前置元数据：`name` 和 `description` 字段已填写
- [ ] description：包含 "Use when" 和 "Activates on" 子句
- [ ] Purpose：1-2 句话
- [ ] Triggers：4-6 条用户查询模式
- [ ] Workflow：包含编号子章节（1、2、3……）
- [ ] 代码块：已包含语言标签
- [ ] Related skills：2 条以上反引号格式引用
- [ ] 正文长度：不超过 500 行
