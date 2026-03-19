---
name: cpp-modules
description: 现代 C++ 项目的 C++20 模块技能。适用场景：使用命名模块、模块分区、头文件单元、CMake MODULE_SOURCES、Clang -fmodules-ts、BMI 缓存问题，或从头文件迁移到模块。触发条件：涉及 C++20 模块、import 语句、模块接口单元、头文件单元或 BMI 文件的查询。
---

# C++20 模块（Modules）

## 目的

引导开发者编写、构建和调试 C++20 模块：命名模块与头文件单元的区别、模块分区、CMake 集成、编译器特定标志，以及与传统头文件的互操作性。

## 触发场景

- "如何编写 C++20 模块？"
- "如何在 CMake 中导入模块？"
- "命名模块和头文件单元有什么区别？"
- "我的模块出现 'cannot find module' 错误"
- "如何在 Clang 中使用 C++20 模块？"
- "如何从头文件迁移到模块？"

## 工作流程

### 1. 模块概念概述

```
C++20 模块类型：
├── 命名模块接口单元（.cppm / .ixx）  — 导出声明
├── 模块实现单元    （.cpp）           — 定义模块成员
├── 模块分区        （.cppm）          — 内部模块细分
└── 头文件单元      （任何头文件）     — 将传统头文件作为模块导入
```

命名模块是主要目标。头文件单元是传统代码的桥梁。除非需要访问宏，否则避免使用全局模块片段（Global Module Fragment）。

### 2. 命名模块——最小示例

```cpp
// math.cppm — 模块接口单元
export module math;          // 声明模块名

export int add(int a, int b) { return a + b; }
export double pi = 3.14159;

// 未导出（模块私有）
int internal_helper() { return 42; }
```

```cpp
// main.cpp — 消费者
import math;                 // 导入模块
#include <iostream>          // 传统头文件（仍然有效）

int main() {
    std::cout << add(2, 3) << "\n";  // 5
    std::cout << pi << "\n";
}
```

### 3. 模块分区

```cpp
// math-core.cppm — 分区
export module math:core;     // 模块 'math' 的 'core' 分区

export int add(int a, int b) { return a + b; }
```

```cpp
// math.cppm — 主模块接口
export module math;
export import :core;         // 重新导出分区
```

```cpp
// math-impl.cpp — 实现单元（无导出）
module math;                 // 属于 'math' 模块，不是分区
// 可访问所有 math 声明，但不导出任何内容
```

### 4. 头文件单元——桥接传统头文件

```cpp
// 将标准库头文件作为模块单元导入
import <iostream>;           // 头文件单元（编译器生成 BMI）
import <vector>;

// 或导入项目头文件（必须可作为头文件单元编译）
import "myheader.h";
```

头文件单元**不**向导入者提供宏。需要宏访问时，使用全局模块片段：

```cpp
module;                      // 全局模块片段从此开始
#include <cassert>           // 宏（如 assert()）在此可用
export module mymod;
// ... 模块其余部分
```

### 5. 使用 Clang 构建

```bash
# 编译模块接口 → 生成 .pcm（预编译模块）
clang++ -std=c++20 --precompile math.cppm -o math.pcm

# 使用 .pcm 编译实现
clang++ -std=c++20 -fmodule-file=math=math.pcm -c math.cpp -o math.o

# 编译消费者
clang++ -std=c++20 -fmodule-file=math=math.pcm main.cpp math.o -o prog
```

### 6. 使用 GCC 构建

```bash
# GCC ≥11 支持模块（≥11 为实验性，≥14 更稳定）
# 编译接口单元 → 在 gcm.cache/ 中生成 .gcm
g++ -std=c++20 -fmodules-ts math.cppm -c -o math.o

# 编译器自动发现 gcm.cache/ 中的 .gcm 文件
g++ -std=c++20 -fmodules-ts main.cpp math.o -o prog
```

### 7. CMake 集成（CMake ≥3.28）

```cmake
cmake_minimum_required(VERSION 3.28)
project(myproject LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)

add_library(math)
target_sources(math
    PUBLIC
        FILE_SET CXX_MODULES FILES    # 模块接口单元
            src/math.cppm
            src/math-core.cppm
    PRIVATE
        src/math-impl.cpp             # 实现单元
)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE math)
```

```bash
# 需要支持模块的生成器（Ninja ≥1.11 或 MSBuild）
cmake -S . -B build -G Ninja
cmake --build build
```

CMake 3.25–3.27（实验性）：

```cmake
cmake_minimum_required(VERSION 3.25)
set(CMAKE_EXPERIMENTAL_CXX_MODULE_CMAKE_API "3c375311-a3c9-4396-a187-3227ef642046")
set(CMAKE_EXPERIMENTAL_CXX_MODULE_DYNDEP ON)
```

### 8. 常见错误

| 错误 | 原因 | 解决方法 |
|------|------|----------|
| `module 'math' not found` | BMI 未在搜索路径中找到 | 先编译接口单元；检查 `-fmodule-file=` 标志 |
| `cannot import header in module` | 在模块范围内使用 `#include` | 将 `#include` 移到全局模块片段或使用 `import <>` |
| `redefinition of module 'math'` | 两个 `.cppm` 文件声明同一模块 | 每个模块只能有一个主接口 |
| `macro not available after import` | 宏不跨模块边界 | 将依赖宏的代码移到 GMF 或使用 `#include` |
| `ODR violation` | 多个分区中存在同名 | 每个名称只从一个分区导出 |
| BMI 缓存过时 | 变更后 `.pcm`/`.gcm` 未重新构建 | 清理构建或确保依赖跟踪正常工作 |

### 9. 与传统头文件互操作

```cpp
// 将 C 库包装为模块使用
export module cjson;

module;                       // 全局模块片段
#include <cjson/cJSON.h>      // 带宏的 C 头文件

export module cjson;          // 回到模块范围

// 重新导出关键类型（可选）
export using ::cJSON;
export using ::cJSON_Parse;
```

CMake 模块支持详情见 [references/modules-cmake-support.md](references/modules-cmake-support.md)。

## 相关技能

- PCH 作为模块替代方案使用 `skills/build-systems/build-acceleration`
- 编译器特定模块标志使用 `skills/compilers/gcc` 或 `skills/compilers/clang`
- CMake 项目配置使用 `skills/build-systems/cmake`
