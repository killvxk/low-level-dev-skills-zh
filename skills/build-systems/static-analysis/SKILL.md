---
name: static-analysis
description: C/C++ 代码库静态分析技能。适用场景：加固代码质量、处理噪声告警构建、运行 clang-tidy、cppcheck 或 scan-build、解读检查类别、抑制误报，或将静态分析集成到 CI。触发条件：涉及 clang-tidy 检查项、cppcheck、scan-build、compile_commands.json、代码加固或静态分析警告的查询。
---

# 静态分析（Static Analysis）

## 目的

引导开发者为 C/C++ 选择、运行和分类静态分析工具——clang-tidy、cppcheck 和 scan-build——包括抑制策略和 CI 集成。

## 触发场景

- "如何对我的项目运行 clang-tidy？"
- "应该启用哪些 clang-tidy 检查项？"
- "cppcheck 报告了误报——如何抑制？"
- "如何配置 scan-build 进行更深层的分析？"
- "我的构建因静态分析警告噪声过多"
- "如何为 clang-tidy 生成 compile_commands.json？"

## 工作流程

### 1. 生成 compile_commands.json

clang-tidy 需要编译数据库：

```bash
# CMake（推荐）
cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
ln -s build/compile_commands.json .

# Bear（用于基于 Make 的项目）
bear -- make

# compiledb（Make 的替代方案）
pip install compiledb
compiledb make
```

### 2. 运行 clang-tidy

```bash
# 单个文件
clang-tidy src/foo.c -- -std=c11 -I include/

# 通过 compile_commands.json 处理整个项目
run-clang-tidy -p build/ -j$(nproc)

# 启用特定检查项
clang-tidy -checks='bugprone-*,modernize-*,performance-*' src/foo.cpp

# 自动应用修复
clang-tidy -checks='modernize-use-nullptr' -fix src/foo.cpp
```

### 3. 检查类别决策树

```text
目标？
├── 发现真实 bug            → bugprone-*, clang-analyzer-*
├── 现代化 C++ 代码         → modernize-*
├── 遵循核心指南            → cppcoreguidelines-*
├── 发现性能问题            → performance-*
├── 安全加固                → cert-*, hicpp-*
└── 可读性/代码风格         → readability-*, llvm-*
```

| 类别 | 关键检查项 | 捕获内容 |
|------|-----------|----------|
| `bugprone-*` | `use-after-move`、`integer-division`、`suspicious-memset-usage` | 可能的 bug |
| `modernize-*` | `use-nullptr`、`use-override`、`use-auto` | C++11/14/17 惯用法 |
| `cppcoreguidelines-*` | `avoid-goto`、`pro-bounds-*`、`no-malloc` | C++ 核心指南 |
| `performance-*` | `unnecessary-copy-initialization`、`avoid-endl` | 性能退化 |
| `clang-analyzer-*` | `core.*`、`unix.*`、`security.*` | 路径敏感 bug |
| `cert-*` | `err34-c`、`str51-cpp` | CERT 编码标准 |

### 4. .clang-tidy 配置文件

```yaml
# .clang-tidy — 放在项目根目录
Checks: >
  bugprone-*,
  modernize-*,
  performance-*,
  -modernize-use-trailing-return-type,
  -bugprone-easily-swappable-parameters
WarningsAsErrors: 'bugprone-*,clang-analyzer-*'
HeaderFilterRegex: '^(src|include)/.*'
CheckOptions:
  - key: modernize-loop-convert.MinConfidence
    value: reasonable
  - key: readability-identifier-naming.VariableCase
    value: camelCase
```

### 5. 抑制误报

```cpp
// 抑制单行
int result = riskyOp(); // NOLINT(bugprone-signed-char-misuse)

// 抑制块
// NOLINTNEXTLINE(cppcoreguidelines-avoid-magic-numbers)
constexpr int BUFFER_SIZE = 4096;

// 抑制整个函数
[[clang::suppress("bugprone-*")]]
void legacy_code() { /* ... */ }
```

或在 `.clang-tidy` 中：

```yaml
# 排除第三方目录
HeaderFilterRegex: '^(src|include)/.*'
# 禁用特定检查项
Checks: '-bugprone-easily-swappable-parameters'
```

### 6. 运行 cppcheck

```bash
# 基础运行
cppcheck --enable=all --std=c11 src/

# 使用 compile_commands.json
cppcheck --project=build/compile_commands.json

# 包含特定检查并抑制噪声
cppcheck --enable=warning,performance,portability \
         --suppress=missingIncludeSystem \
         --suppress=unmatchedSuppression \
         --error-exitcode=1 \
         src/

# 生成 XML 报告供 CI 使用
cppcheck --xml --xml-version=2 src/ 2> cppcheck-report.xml
```

| `--enable=` 值 | 检查内容 |
|----------------|----------|
| `warning` | 未定义行为、不良实践 |
| `performance` | 冗余操作、低效模式 |
| `portability` | 不可移植构造 |
| `information` | 配置和使用说明 |
| `all` | 以上所有内容 |

### 7. 使用 scan-build 进行路径敏感分析

```bash
# 拦截 Make 构建
scan-build make

# 拦截 CMake 构建
scan-build cmake --build build/

# 查看 HTML 报告
scan-view /tmp/scan-build-*/

# 使用特定检查器
scan-build -enable-checker security.insecureAPI.gets \
           -enable-checker alpha.unix.cstring.BufferOverlap \
           make
```

scan-build 比 clang-tidy 能发现更深层的 bug：跨函数的 use-after-free、逻辑错误导致的死存储、复杂路径上的空指针解引用。

### 8. CI 集成

```yaml
# GitHub Actions
- name: 静态分析
  run: |
    cmake -S . -B build -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
    run-clang-tidy -p build -j$(nproc) -warnings-as-errors '*'

- name: cppcheck
  run: |
    cppcheck --enable=warning,performance \
             --suppress=missingIncludeSystem \
             --error-exitcode=1 \
             src/
```

clang-tidy 检查项详情见 [references/clang-tidy-checks.md](references/clang-tidy-checks.md)。

## 相关技能

- Clang 工具链和诊断标志使用 `skills/compilers/clang`
- GCC 警告作为补充分析使用 `skills/compilers/gcc`
- 运行时 bug 检测使用 `skills/runtimes/sanitizers`（与静态分析配合）
- `CMAKE_EXPORT_COMPILE_COMMANDS` 设置使用 `skills/build-systems/cmake`
