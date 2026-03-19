# CMake 项目模板

## 最小 C 库 + 可执行文件

```text
myproject/
├── CMakeLists.txt
├── include/
│   └── mylib/
│       └── mylib.h
├── src/
│   ├── mylib.c
│   └── main.c
└── test/
    └── test_mylib.c
```

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyProject VERSION 1.0 LANGUAGES C)

set(CMAKE_C_STANDARD 11)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)   # 供 clang-tidy / IDE 使用

# 库
add_library(mylib STATIC src/mylib.c)
target_include_directories(mylib PUBLIC include)
target_compile_options(mylib PRIVATE -Wall -Wextra)

# 可执行文件
add_executable(myapp src/main.c)
target_link_libraries(myapp PRIVATE mylib)

# 测试
enable_testing()
add_executable(test_mylib test/test_mylib.c)
target_link_libraries(test_mylib PRIVATE mylib)
add_test(NAME mylib_tests COMMAND test_mylib)

# 安装
install(TARGETS myapp RUNTIME DESTINATION bin)
install(TARGETS mylib ARCHIVE DESTINATION lib)
install(DIRECTORY include/ DESTINATION include)
```

---

## 通过 FetchContent 使用 GoogleTest 的 C++ 项目

```cmake
cmake_minimum_required(VERSION 3.20)
project(MyProject VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 主库
add_library(mylib STATIC
    src/engine.cpp
    src/parser.cpp
)
target_include_directories(mylib PUBLIC include PRIVATE src)
target_compile_options(mylib PRIVATE
    -Wall -Wextra
    $<$<CONFIG:Debug>:-g -Og>
    $<$<CONFIG:Release>:-O2 -DNDEBUG>
)

# 主可执行文件
add_executable(myapp src/main.cpp)
target_link_libraries(myapp PRIVATE mylib)

# 测试
include(FetchContent)
FetchContent_Declare(
    googletest
    GIT_REPOSITORY https://github.com/google/googletest.git
    GIT_TAG        v1.14.0
    GIT_SHALLOW    TRUE
)
set(gtest_force_shared_crt ON CACHE BOOL "" FORCE)
FetchContent_MakeAvailable(googletest)

enable_testing()
add_executable(unit_tests
    test/test_engine.cpp
    test/test_parser.cpp
)
target_link_libraries(unit_tests PRIVATE mylib GTest::gtest_main)
include(GoogleTest)
gtest_discover_tests(unit_tests)
```

---

## Sanitizer 选项模式

```cmake
# 放置于 CMakeLists.txt 的项目级别

option(SANITIZE_ADDRESS  "启用 ASan"  OFF)
option(SANITIZE_THREAD   "启用 TSan"  OFF)
option(SANITIZE_UNDEFINED "启用 UBSan" OFF)

set(SANITIZER_FLAGS "")
if(SANITIZE_ADDRESS)
    list(APPEND SANITIZER_FLAGS -fsanitize=address -fno-omit-frame-pointer)
endif()
if(SANITIZE_THREAD)
    list(APPEND SANITIZER_FLAGS -fsanitize=thread)
endif()
if(SANITIZE_UNDEFINED)
    list(APPEND SANITIZER_FLAGS -fsanitize=undefined)
endif()

if(SANITIZER_FLAGS)
    # 应用到此目录及其子目录中的所有目标
    add_compile_options(${SANITIZER_FLAGS})
    add_link_options(${SANITIZER_FLAGS})
endif()
```

---

## 依赖管理模式

### 有回退的外部包

```cmake
find_package(ZLIB QUIET)
if(NOT ZLIB_FOUND)
    message(STATUS "未找到 ZLIB，正在下载...")
    include(FetchContent)
    FetchContent_Declare(zlib
        GIT_REPOSITORY https://github.com/madler/zlib.git
        GIT_TAG        v1.3.1
    )
    FetchContent_MakeAvailable(zlib)
    set(ZLIB_TARGET zlibstatic)
else()
    set(ZLIB_TARGET ZLIB::ZLIB)
endif()
target_link_libraries(myapp PRIVATE ${ZLIB_TARGET})
```

### 随项目附带的库（Vendor）

```cmake
add_subdirectory(third_party/json)
target_link_libraries(myapp PRIVATE nlohmann_json::nlohmann_json)
```
