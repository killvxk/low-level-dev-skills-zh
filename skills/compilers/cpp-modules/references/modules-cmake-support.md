# C++20 模块 CMake 支持参考

来源：https://cmake.org/cmake/help/latest/manual/cmake-cxxmodules.7.html

## 目录

1. [版本要求](#版本要求)
2. [FILE_SET CXX_MODULES](#file_set-cxx_modules)
3. [生成器支持](#生成器支持)
4. [编译器支持矩阵](#编译器支持矩阵)

## 版本要求

| 功能 | 最低 CMake 版本 |
|------|----------------|
| 稳定 `CXX_MODULES` FILE_SET | 3.28 |
| 实验性模块（Ninja） | 3.25 |
| `import std;` 支持 | 3.30（配合 MSVC STL） |

## FILE_SET CXX_MODULES

```cmake
add_library(mylib)
target_sources(mylib
    PUBLIC
        FILE_SET CXX_MODULES FILES
            include/mylib.cppm        # 模块接口
            include/mylib-utils.cppm  # 分区
    PRIVATE
        src/mylib-impl.cpp            # 实现单元（module; 非 export module）
)

# 随库一起安装模块接口单元
install(TARGETS mylib
    ARCHIVE DESTINATION lib
    FILE_SET CXX_MODULES DESTINATION include/mylib
)
```

## 生成器支持

| 生成器 | 模块支持 | 说明 |
|--------|----------|------|
| Ninja ≥1.11 | 完整 | 最佳支持；用于开发 |
| Ninja Multi-Config | 完整 | CMake ≥3.28 |
| MSBuild（VS 2022） | 完整 | MSVC 模块支持良好 |
| Make | 无 | 不支持动态依赖 |
| Xcode | 部分 | 实验性 |

开发时始终使用 Ninja 进行模块构建：

```bash
cmake -S . -B build -G Ninja -DCMAKE_CXX_STANDARD=20
```

## 编译器支持矩阵

| 编译器 | 状态 | 说明 |
|--------|------|------|
| MSVC 19.34+（VS 2022 17.4+） | 最佳 | 支持 `import std;` |
| Clang ≥16 | 良好 | 使用 `--precompile` 流水线 |
| Clang ≥18 | 更好 | 支持 stdlib 模块 |
| GCC ≥14 | 改善中 | `-fmodules-ts` 更稳定 |
| GCC 11–13 | 实验性 | 存在较多边界情况 |

### MSVC 特定

```cmake
# 在 MSVC 中启用标准库模块
target_compile_features(mylib PUBLIC cxx_std_23)
# C++23 中：import std; // 配合 MSVC 和 CMake 3.30+ 可用
```

### Clang 特定标志

```cmake
# 强制 Clang 使用模块编译模式
if(CMAKE_CXX_COMPILER_ID STREQUAL "Clang")
    target_compile_options(mylib PRIVATE -fmodules)
endif()
```

### GCC 特定

```cmake
if(CMAKE_CXX_COMPILER_ID STREQUAL "GNU")
    target_compile_options(mylib PRIVATE -fmodules-ts)
    # GCC 将 BMI 存储在构建目录相对的 gcm.cache/ 中
endif()
```
