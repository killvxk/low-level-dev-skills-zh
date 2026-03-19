---
name: cpp-templates
description: C++ 模板技能，用于读懂模板错误和优化编译时间。适用场景：解读模板错误堆栈、设置 -ftemplate-backtrace-limit、编写 concept 和 requires 子句、理解 SFINAE 与 concept 的区别，或使用 Templight 分析模板实例化瓶颈。触发条件：涉及 C++ 模板、模板错误信息、concept、requires 表达式、SFINAE、模板元编程或模板编译缓慢的查询。
---

# C++ 模板（Templates）

## 目的

引导开发者读懂并修复模板错误信息、使用 concept 作为更清晰的约束、理解 SFINAE 与 concept 的权衡，以及使用 Templight 分析模板实例化深度和编译时间。

## 触发场景

- "如何读懂这个巨大的 C++ 模板错误？"
- "如何使用 concept 约束模板？"
- "SFINAE 和 concept 有什么区别？"
- "我的模板让编译非常慢"
- "如何编写 requires 子句？"
- "如何分析模板实例化时间？"

## 工作流程

### 1. 读懂模板错误信息

模板错误会打印完整的实例化链。策略：**从底部往上读**。

```text
prog.cpp:25:5: error: no matching function for call to 'sort'
  std::sort(v.begin(), v.end());
  ^~~~~~~~~
/usr/include/c++/13/bits/stl_algo.h:4869:5: note: candidate:
    template<class _RAIter>
    void std::sort(_RAIter, _RAIter)
note: template argument deduction/substitution failed:
prog.cpp:25:5: note: 'MyType' is not a valid type for this template
                             ^~~~~~~~
```

读取规则：
1. 找到第一条错误行（输出顶部）——那是你的代码
2. 跳过所有 `note:` 行，直到找到 "required from here" 或 "in instantiation of"
3. 堆栈底部显示替换失败的类型

```bash
# 限制回溯深度以减少噪音
g++   -ftemplate-backtrace-limit=3  prog.cpp
clang -ftemplate-depth=32           prog.cpp   # 默认 1024

# 显示简化错误（GCC 12+）
g++ -fconcepts-diagnostics-depth=3  prog.cpp   # 用于 concept 失败
```

### 2. SFINAE——传统约束技术

SFINAE（Substitution Failure Is Not An Error，替换失败不是错误）会静默地移除替换失败的重载：

```cpp
#include <type_traits>

// 仅对算术类型启用函数
template <typename T,
    std::enable_if_t<std::is_arithmetic_v<T>, int> = 0>
T square(T x) { return x * x; }

// 通过返回类型使用 SFINAE
template <typename T>
auto to_string(T x) -> std::enable_if_t<std::is_integral_v<T>, std::string> {
    return std::to_string(x);
}

// void_t 技术用于检测成员存在性
template <typename, typename = void>
struct has_size : std::false_type {};

template <typename T>
struct has_size<T, std::void_t<decltype(std::declval<T>().size())>>
    : std::true_type {};
```

SFINAE 错误难以理解。新代码优先使用 concept（C++20）。

### 3. Concept——现代约束（C++20）

```cpp
#include <concepts>

// 定义 concept
template <typename T>
concept Arithmetic = std::is_arithmetic_v<T>;

template <typename T>
concept Printable = requires(T x) {
    { std::cout << x } -> std::same_as<std::ostream&>;
};

template <typename T>
concept Container = requires(T c) {
    c.begin();
    c.end();
    c.size();
    typename T::value_type;
};

// 将 concept 作为约束
template <Arithmetic T>
T square(T x) { return x * x; }

// 缩写函数模板（C++20）
auto square(Arithmetic auto x) { return x * x; }

// requires 子句（更复杂的条件）
template <typename T>
    requires Arithmetic<T> && (sizeof(T) >= 4)
T big_square(T x) { return x * x; }

// auto 参数中的 concept
void print_container(const Container auto& c) {
    for (const auto& elem : c) std::cout << elem << ' ';
}
```

### 4. Requires 表达式

```cpp
// requires { expression; } — 检查表达式是否有效
// requires { expression -> type; } — 检查表达式的类型

template <typename T>
concept HasPush = requires(T c, typename T::value_type v) {
    c.push_back(v);                          // 必须有效
    { c.front() } -> std::same_as<typename T::value_type&>;  // 类型检查
    { c.size() } -> std::convertible_to<std::size_t>;        // 可转换
    requires std::default_initializable<T>;  // 嵌套要求
};

// 复合 requires（所有条件必须满足）
template <typename T>
concept Sortable = requires(T a, T b) {
    { a < b } -> std::convertible_to<bool>;
    { a == b } -> std::convertible_to<bool>;
};
```

### 5. SFINAE 与 concept 对比

| 方面 | SFINAE | Concept |
|------|--------|---------|
| 语法 | 复杂、冗长 | 简洁、可读 |
| 错误信息 | 晦涩的大段文字 | 清晰的约束失败 |
| 编译时间 | 可能较慢（大量替换） | 通常更快 |
| C++ 版本 | C++11 | C++20 |
| 短路 | 否 | 是（concept 包含关系） |
| `if constexpr` 中使用 | 笨拙 | 自然 |
| 重载排序 | 通过优先级手动管理 | 按约束特异性自动排序 |

迁移方法：将 `enable_if` 替换为 concept 约束；将 `void_t` 辅助替换为 `requires`。

### 6. 使用 Templight 分析模板实例化

```bash
# 安装 Templight（基于 Clang 的分析器）
# https://github.com/mikael-s-persson/templight

# 带 Templight 追踪的构建
clang++ -Xtemplight -profiler -Xtemplight -memory \
        -std=c++17 prog.cpp -o prog

# 将追踪转换为可视化格式
templight-convert -f callgrind -o prof.out templight.pb

# 使用 KCachegrind 查看
kcachegrind prof.out

# 不使用 Templight 查找主要模板实例化开销
# ClangBuildAnalyzer（更简单）
ClangBuildAnalyzer --start /tmp/build
cmake --build build
ClangBuildAnalyzer --stop /tmp/build capture.bin
ClangBuildAnalyzer --analyze capture.bin | head -50
```

### 7. 减少模板编译时间

```cpp
// 1. 显式实例化——编译一次，到处使用
// header.h
template <typename T>
T transform(T x);

extern template int transform<int>(int);    // 抑制实例化

// impl.cpp
#include "header.h"
template int transform<int>(int);           // 仅在此处实例化

// 2. 尽可能优先使用函数模板而非类模板
// （函数按需实例化；类模板提前实例化）

// 3. 使用 concept 短路失败的替换
// （concept 检查比完整替换失败更快）

// 4. 将重型模板头文件与轻量头文件分离
// - 将类型定义放在 forward_decls.h 中
// - 将模板实现放在 impl.h 中（仅在需要处包含）

// 5. 使用 if constexpr 代替特化
template <typename T>
void process(T x) {
    if constexpr (std::is_integral_v<T>) {
        handle_int(x);
    } else {
        handle_other(x);
    }
}
```

## 相关技能

- ccache 和 PCH 以减少整体编译时间使用 `skills/build-systems/build-acceleration`
- Clang 特定诊断和 concept 错误输出使用 `skills/compilers/clang`
- 另一个高级 C++20 特性使用 `skills/low-level-programming/cpp-coroutines`
