---
name: conan-vcpkg
description: C/C++ 包管理器技能，涵盖 Conan 和 vcpkg。适用场景：为 C/C++ 项目添加第三方库依赖、管理二进制兼容性、与 CMake 集成，或在 Conan 和 vcpkg 之间做选择。触发条件：涉及 Conan、vcpkg、C++ 依赖管理、conanfile.txt、vcpkg.json、CMake 包集成，或 C++ 包管理器的查询。
---

# Conan 与 vcpkg

## 用途

引导完成使用 Conan 和 vcpkg 进行 C/C++ 依赖管理：声明依赖、与 CMake 集成、管理二进制兼容性，以及为给定项目选择合适的工具。

## 触发场景

- "如何用 Conan 添加 C++ 库依赖？"
- "如何在 CMake 中使用 vcpkg？"
- "Conan 和 vcpkg 有什么区别？"
- "如何用包管理器添加 zlib/openssl/fmt？"
- "如何创建 vcpkg.json 清单文件？"
- "我的 Conan 包构建失败，如何调试？"

## 工作流程

### 1. Conan 与 vcpkg 选择决策树

```text
选择哪个包管理器？
├── 团队主要在 Windows 使用 MSVC → vcpkg（MSVC 集成更好）
├── 需要二进制包（CI 中不进行源码构建）→ Conan（二进制缓存）
├── 需要交叉编译支持 → Conan（profiles）或基于 Zig 的构建
├── 需要指定某个包的特定版本 → Conan（版本控制灵活）
├── 快速项目启动，只需能用 → vcpkg（更简单）
└── 开源项目，面向广泛受众 → vcpkg（GitHub 集成）
```

### 2. vcpkg 安装配置

```bash
# 克隆 vcpkg
git clone https://github.com/microsoft/vcpkg.git
./vcpkg/bootstrap-vcpkg.sh    # Linux/macOS
./vcpkg/bootstrap-vcpkg.bat   # Windows

# 安装包（经典模式）
./vcpkg/vcpkg install zlib curl openssl

# 与 CMake 集成
cmake -S . -B build \
    -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake
```

### 3. vcpkg 清单模式（推荐）

```json
// vcpkg.json — 放置于项目根目录
{
    "name": "myapp",
    "version": "1.0.0",
    "dependencies": [
        "zlib",
        "curl",
        { "name": "openssl", "version>=": "3.0.0" },
        { "name": "boost-filesystem", "platform": "!windows" },
        {
            "name": "fmt",
            "features": ["core"]
        }
    ],
    "builtin-baseline": "abc123..."
}
```

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.20)
project(myapp)

find_package(ZLIB REQUIRED)
find_package(CURL REQUIRED)
find_package(fmt REQUIRED)

add_executable(myapp src/main.cpp)
target_link_libraries(myapp PRIVATE ZLIB::ZLIB CURL::libcurl fmt::fmt)
```

```bash
# 构建 — vcpkg 自动安装依赖
cmake -S . -B build \
    -DCMAKE_TOOLCHAIN_FILE=/path/to/vcpkg/scripts/buildsystems/vcpkg.cmake
cmake --build build
```

### 4. Conan 安装配置

```bash
# 安装 Conan
pip install conan

# 配置默认 profile（检测编译器、操作系统）
conan profile detect

# 查看 profile 信息
conan profile show
```

### 5. Conan 与 CMake 集成（Conan 2.x）

```ini
# conanfile.txt
[requires]
zlib/1.3
fmt/10.2.1
openssl/3.2.0

[generators]
CMakeDeps
CMakeToolchain

[options]
openssl/*:shared=False
```

```bash
# 安装依赖
conan install . --output-folder=build --build=missing

# 配置与构建
cmake -S . -B build \
    -DCMAKE_TOOLCHAIN_FILE=build/conan_toolchain.cmake \
    -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

```cmake
# CMakeLists.txt
find_package(ZLIB REQUIRED)
find_package(fmt REQUIRED)
find_package(OpenSSL REQUIRED)

add_executable(myapp src/main.cpp)
target_link_libraries(myapp PRIVATE
    ZLIB::ZLIB
    fmt::fmt
    OpenSSL::SSL OpenSSL::Crypto
)
```

### 6. Conan 交叉编译 profiles

```ini
# ~/.conan2/profiles/linux-arm64
[settings]
os=Linux
arch=armv8
compiler=gcc
compiler.version=12
compiler.libcxx=libstdc++11
build_type=Release

[buildenv]
CC=aarch64-linux-gnu-gcc
CXX=aarch64-linux-gnu-g++

[tool_requires]
# 在构建机（x86）上运行的工具
```

```bash
# 交叉编译
conan install . \
    --profile:build=default \
    --profile:host=linux-arm64 \
    --output-folder=build-arm \
    --build=missing
```

### 7. conanfile.py（高级用法）

```python
# conanfile.py
from conan import ConanFile
from conan.tools.cmake import CMakeToolchain, CMakeDeps, CMake

class MyAppConan(ConanFile):
    name = "myapp"
    version = "1.0"
    settings = "os", "compiler", "build_type", "arch"

    def requirements(self):
        self.requires("zlib/1.3")
        self.requires("fmt/10.2.1")
        if self.settings.os == "Linux":
            self.requires("openssl/3.2.0")

    def generate(self):
        tc = CMakeToolchain(self)
        tc.generate()
        deps = CMakeDeps(self)
        deps.generate()

    def build(self):
        cmake = CMake(self)
        cmake.configure()
        cmake.build()
```

### 8. 常用库依赖查找

| 库 | vcpkg 名称 | Conan 名称 |
|---------|-----------|-----------|
| zlib | `zlib` | `zlib/1.3` |
| OpenSSL | `openssl` | `openssl/3.2.0` |
| libcurl | `curl` | `libcurl/8.4.0` |
| {fmt} | `fmt` | `fmt/10.2.1` |
| spdlog | `spdlog` | `spdlog/1.12.0` |
| Boost | `boost` | `boost/1.83.0` |
| nlohmann-json | `nlohmann-json` | `nlohmann_json/3.11.3` |
| googletest | `gtest` | `gtest/1.14.0` |
| Google Benchmark | `benchmark` | `benchmark/1.8.3` |
| SQLite | `sqlite3` | `sqlite3/3.44.0` |
| protobuf | `protobuf` | `protobuf/4.25.1` |

关于 vcpkg baseline 固定和 Conan 二进制缓存配置，见 [references/package-manager-patterns.md](references/package-manager-patterns.md)。

## 相关技能

- 使用 `skills/build-systems/cmake` 了解 CMake 与 Conan 和 vcpkg 的集成
- 使用 `skills/compilers/cross-gcc` 了解使用 Conan profiles 进行交叉编译
- 使用 `skills/build-systems/ninja` 作为包管理项目的后端构建工具
