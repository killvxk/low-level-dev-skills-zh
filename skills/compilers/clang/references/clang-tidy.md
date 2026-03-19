# clang-tidy 参考

来源：<https://clang.llvm.org/extra/clang-tidy/>

## 配置（.clang-tidy）

```yaml
---
Checks: >
  clang-analyzer-*,
  bugprone-*,
  modernize-*,
  performance-*,
  readability-identifier-naming,
  -modernize-use-trailing-return-type,
  -readability-magic-numbers
WarningsAsErrors: 'bugprone-*'
HeaderFilterRegex: '.*'
FormatStyle: file
CheckOptions:
  - key: readability-identifier-naming.VariableCase
    value: camelCase
```

## 常用调用方式

```bash
# 单个文件
clang-tidy src.cpp -- -std=c++17 -I./include

# 使用 compile_commands.json 处理所有文件
clang-tidy $(find src -name '*.cpp') -p build/

# 应用修复（原地修改）
clang-tidy -fix src.cpp -- -std=c++17

# 并行（需要 run-clang-tidy 脚本）
run-clang-tidy -j4 -p build/ 2>&1 | tee tidy.log

# 用 CMake 生成 compile_commands.json
cmake -DCMAKE_EXPORT_COMPILE_COMMANDS=ON -S . -B build
ln -sf build/compile_commands.json .
```

## 关键检查族

| 检查族 | 说明 |
|--------|------|
| `bugprone-*` | use-after-move、悬空引用、可疑构造 |
| `clang-analyzer-*` | CSA：内存泄漏、空指针解引用、API 误用 |
| `modernize-*` | C++11/14/17/20 升级模式 |
| `performance-*` | 不必要的拷贝、按值传递候选 |
| `readability-*` | 命名、复杂度、清晰度 |
| `cppcoreguidelines-*` | C++ 核心指南 |
| `cert-*` | CERT 编码标准检查 |
| `hicpp-*` | HIC++ 标准检查 |
| `portability-*` | 跨平台问题 |

## 抑制检查

```cpp
// NOLINT：抑制此行所有检查
int x = getValue();  // NOLINT

// NOLINT(check-name)：抑制特定检查
int y = getValue();  // NOLINT(bugprone-narrowing-conversions)

// NOLINTNEXTLINE：抑制下一行
// NOLINTNEXTLINE(modernize-use-auto)
MyType* ptr = new MyType();
```

在 `.clang-tidy` 中，在检查项前加 `-` 可禁用：

```yaml
Checks: 'modernize-*,-modernize-use-trailing-return-type'
```
