---
name: include-what-you-use
description: C/C++ 头文件优化技能，使用 Include What You Use（IWYU）。适用场景：减少编译级联、解读 IWYU 报告、应用映射文件、决定使用前向声明还是完整 include、或将 IWYU 与 CMake 集成。触发条件：涉及 IWYU、include-what-you-use、头文件臃肿、减少 include、前向声明、编译级联，或 C++ 因头文件导致编译缓慢的查询。
---

# Include What You Use（IWYU）

## 用途

引导完成使用 IWYU 移除不必要的 `#include` 指令、解读 IWYU 报告和映射文件、在前向声明与完整 include 之间做选择，以及将 IWYU 集成到 CMake 构建中，从而降低大型代码库中的编译级联。

## 触发场景

- "如何使用 include-what-you-use？"
- "如何通过修复头文件来减少 C++ 编译时间？"
- "如何解读 IWYU 输出？"
- "应该使用前向声明还是 include？"
- "如何将 IWYU 与 CMake 集成？"
- "什么是编译级联，如何避免？"

## 工作流程

### 1. 安装并运行 IWYU

```bash
# 安装
apt-get install iwyu              # Ubuntu/Debian
brew install include-what-you-use # macOS

# 对单个文件运行
iwyu -Xiwyu --error main.cpp 2>&1

# 通过 compile_commands.json 运行
iwyu_tool.py -p build/ src/main.cpp 2>&1 | tee iwyu.log

# 对整个项目运行
iwyu_tool.py -p build/ 2>&1 | tee iwyu.log
```

### 2. CMake 集成

```cmake
# CMakeLists.txt — 在构建时将 IWYU 作为 include 检查器
find_program(IWYU_PROGRAM NAMES include-what-you-use iwyu)
if(IWYU_PROGRAM)
    set(CMAKE_CXX_INCLUDE_WHAT_YOU_USE
        ${IWYU_PROGRAM}
        -Xiwyu --mapping_file=${CMAKE_SOURCE_DIR}/iwyu.imp
        -Xiwyu --no_comments
    )
endif()
```

```bash
# 带 IWYU 分析的构建
cmake -S . -B build -DCMAKE_CXX_COMPILER=clang++
cmake --build build 2>&1 | tee iwyu.log
```

### 3. 解读 IWYU 输出

```text
main.cpp should add these lines:
#include <string>   // for std::string
#include "mylib/widget.h"  // for Widget

main.cpp should remove these lines:
- #include <vector>  // lines 5-5
- #include "internal/detail.h"  // lines 8-8

The full include-list for main.cpp:
#include <iostream>  // for std::cout
#include <string>    // for std::string
#include "mylib/widget.h"  // for Widget
---
```

输出说明：
- **should add**：使用了其符号但尚未 include 的头文件
- **should remove**：已 include 但未直接使用其符号的头文件
- **The full include-list**：最终头文件列表应有的样子

### 4. 自动应用 IWYU 修复

```bash
# fix_include 脚本（随 IWYU 一同安装）
fix_include < iwyu.log

# 选项
fix_include --nosafe_headers < iwyu.log    # 更激进 — 也会移除系统头文件
fix_include --comments < iwyu.log          # 保留 include 中的 // 注释
fix_include --dry_run < iwyu.log           # 预览变更，不实际应用

# 限制到特定文件
fix_include --only_re='src/.*\.cpp' < iwyu.log

# 一步完成运行和应用
iwyu_tool.py -p build/ 2>&1 | fix_include
```

### 5. 前向声明与完整 include

IWYU 偏好在完整类型不必要时使用前向声明（无定义的 class/struct 声明）：

```cpp
// full_include.h — 如果只用到指针，不要 include
#include "widget.h"      // 完整定义：Widget 成员、虚函数表等

// forward_decl.h — 使用 Widget* 或 Widget& 时足够
class Widget;            // 前向声明
void process(Widget *w); // 指针：前向声明就够了

// 前向声明足够的情况：
// - 指针或引用参数：Widget*, Widget&
// - 返回指针类型：Widget*
// - 基类在别处声明（但在 .cpp 中定义）

// 必须完整 include 的情况：
// - 继承自 Widget：class MyWidget : public Widget
// - 访问 Widget 成员：w.field, w.method()
// - 创建 Widget 实例：Widget w;
// - sizeof(Widget)
// - 模板实例化：std::vector<Widget>
```

```cpp
// 对 IWYU 友好的头文件
#pragma once
class Widget;            // 前向声明（节省下游编译代价）

class Container {
    Widget *head_;       // 指针：前向声明足够
public:
    void add(Widget *w);
    Widget *get(int idx);
};
// Container.cpp 中 include "widget.h" — 编译代价仅由 .cpp 承担
```

### 6. 第三方头文件的映射文件

IWYU 映射文件用于告知 IWYU 间接 include 的来源（例如 `#include <vector>` 由某个内部 STL 头文件提供）：

```python
# iwyu.imp — IWYU 映射文件
[
  # 将内部 LLVM 头文件映射到公开头文件
  { "include": ["<llvm/ADT/StringRef.h>", "private",
                 "<llvm/ADT/StringRef.h>", "public"] },

  # 将系统头文件映射到 POSIX 等价头文件
  { "include": ["<bits/types.h>", "private", "<sys/types.h>", "public"] },
  { "include": ["<bits/socket.h>", "private", "<sys/socket.h>", "public"] },

  # 符号 → 头文件 映射
  { "symbol": ["std::string", "private", "<string>", "public"] },
  { "symbol": ["NULL",        "private", "<cstddef>", "public"] },
]
```

```bash
# 使用映射文件
iwyu -Xiwyu --mapping_file=iwyu.imp main.cpp

# IWYU 自带常用映射
ls /usr/share/include-what-you-use/
# gcc.stl.headers.imp, boost-1.62.imp, libcxx.imp 等

iwyu -Xiwyu --mapping_file=/usr/share/include-what-you-use/gcc.stl.headers.imp
```

### 7. IWYU 的局限性

IWYU 并非万能，需注意以下限制：

```bash
# IWYU 可能给出错误建议的情况：
# - 来自头文件的宏（难以追踪）
# - 被包含头文件中的模板特化
# - ODR 链接正确性所需的头文件

# 安全的迭代工作流：
# 1. 运行 IWYU
# 2. 用 fix_include 应用修复
# 3. 重新构建并运行测试
# 4. 回退任何导致构建失败的修改
# 5. 重复，直到结果干净

# 检查编译级联：有多少个翻译单元 include 了某个头文件
grep -rl '#include "expensive.h"' src/ | wc -l
```

## 相关技能

- 使用 `skills/build-systems/build-acceleration` 了解 ccache 和其他编译加速技术
- 使用 `skills/build-systems/cmake` 了解构建分析工具与 CMake 的集成
- 使用 `skills/compilers/cpp-modules` 了解 C++20 模块作为 include 臃肿问题的长期解决方案
