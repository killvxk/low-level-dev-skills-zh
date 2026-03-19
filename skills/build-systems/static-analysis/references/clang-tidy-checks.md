# clang-tidy 检查项参考

## 高价值检查组

### bugprone-*（始终启用）

| 检查项 | 捕获内容 |
|--------|----------|
| `bugprone-use-after-move` | 使用已被移动的 C++ 对象 |
| `bugprone-integer-division` | 整数除法结果赋给浮点数 |
| `bugprone-suspicious-memset-usage` | 对指针执行 `memset(p, 0, sizeof(p))` |
| `bugprone-macro-parentheses` | 宏参数未加括号 |
| `bugprone-signed-char-misuse` | 有符号 char 用作数组索引 |
| `bugprone-string-constructor` | 使用 `std::string(0)` 而非 `""` |
| `bugprone-narrowing-conversions` | 整数窄化转换到较小类型 |
| `bugprone-branch-clone` | if/else 分支内容相同 |
| `bugprone-infinite-loop` | 没有退出条件的循环 |

### clang-analyzer-*（深层路径分析）

| 检查项 | 捕获内容 |
|--------|----------|
| `clang-analyzer-core.NullDereference` | 空指针解引用 |
| `clang-analyzer-core.UndefinedBinaryOperatorResult` | 表达式中使用未初始化的值 |
| `clang-analyzer-unix.Malloc` | malloc/free 误用 |
| `clang-analyzer-unix.API` | POSIX API 误用 |
| `clang-analyzer-security.insecureAPI.*` | `gets`、`strcpy`、`rand` |
| `clang-analyzer-cplusplus.NewDelete` | new/delete 不匹配 |

### modernize-*（C++11/14/17 升级）

| 检查项 | 迁移内容 |
|--------|----------|
| `modernize-use-nullptr` | `NULL` → `nullptr` |
| `modernize-use-override` | 为虚函数添加 `override` |
| `modernize-use-auto` | 推断明显类型 |
| `modernize-use-emplace` | `push_back(T(...))` → `emplace_back` |
| `modernize-loop-convert` | 索引 `for` 循环 → 范围 for |
| `modernize-use-default-member-init` | 类内成员初始化 |
| `modernize-use-nodiscard` | 添加 `[[nodiscard]]` |

### performance-*

| 检查项 | 捕获内容 |
|--------|----------|
| `performance-unnecessary-copy-initialization` | 可用 const 引用时却复制 |
| `performance-avoid-endl` | `std::endl` 会刷新缓冲区；改用 `'\n'` |
| `performance-for-range-copy` | 范围 for 复制了本可用引用的值 |
| `performance-move-const-arg` | 对 const 使用 `std::move` 无效 |

## 推荐入门配置

```yaml
Checks: >
  bugprone-*,
  clang-analyzer-core.*,
  clang-analyzer-unix.*,
  clang-analyzer-security.*,
  modernize-use-nullptr,
  modernize-use-override,
  performance-*,
  -modernize-use-trailing-return-type,
  -bugprone-easily-swappable-parameters,
  -bugprone-implicit-widening-of-multiplication-result
WarningsAsErrors: 'bugprone-*,clang-analyzer-*'
HeaderFilterRegex: '^(src|include)/.*'
```

## 抑制参考

```cpp
// 单行
foo(); // NOLINT
foo(); // NOLINT(check-name)

// 下一行
// NOLINTNEXTLINE(check-name)
foo();

// 块范围
// NOLINTBEGIN(check-name)
...
// NOLINTEND(check-name)
```

## 常见误报模式

| 误报 | 抑制策略 |
|------|----------|
| 第三方头文件 | 使用 `HeaderFilterRegex` 排除 |
| 平台兼容代码 | 在调用处使用 NOLINT |
| C 代码中的 C 风格强制转换 | C 项目禁用 `-modernize-use-*` |
| `bugprone-easily-swappable-parameters` 用于刻意设计的 API | 全局禁用 |
