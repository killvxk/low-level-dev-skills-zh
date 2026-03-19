# Conan 与 vcpkg 模式参考手册

## vcpkg Baseline 固定

Baseline 将所有包固定到特定的 vcpkg commit：

```json
// 带 baseline 的 vcpkg.json
{
    "name": "myapp",
    "version": "1.0.0",
    "builtin-baseline": "e79c0d2b5d72eb3063cf32a1f7de1a3e8f6b5d3a",
    "dependencies": [
        "zlib",
        "fmt",
        { "name": "openssl", "version>=": "3.0.0" }
    ]
}
```

```bash
# 获取当前 baseline
git -C /path/to/vcpkg rev-parse HEAD

# 更新 baseline
vcpkg x-update-baseline
```

## vcpkg Feature Flags

```json
// 启用特定功能
{
    "dependencies": [
        {
            "name": "boost",
            "features": ["filesystem", "program_options", "regex"]
        },
        {
            "name": "openssl",
            "default-features": false,
            "features": ["ssl", "crypto"]
        }
    ]
}
```

## vcpkg 自定义 Triplets

```cmake
# 自定义 triplet 文件：triplets/x64-linux-release.cmake
set(VCPKG_TARGET_ARCHITECTURE x64)
set(VCPKG_CRT_LINKAGE static)
set(VCPKG_LIBRARY_LINKAGE static)
set(VCPKG_CMAKE_SYSTEM_NAME Linux)
set(VCPKG_BUILD_TYPE release)  # 仅构建 release，不构建 debug
```

```bash
# 使用自定义 triplet
cmake -S . -B build \
    -DCMAKE_TOOLCHAIN_FILE=/vcpkg/scripts/buildsystems/vcpkg.cmake \
    -DVCPKG_TARGET_TRIPLET=x64-linux-release \
    -DVCPKG_OVERLAY_TRIPLETS=triplets/
```

## vcpkg 在 CI 中的使用（GitHub Actions）

```yaml
- name: 配置 vcpkg
  uses: lukka/run-vcpkg@v11
  with:
    vcpkgGitCommitId: 'e79c0d2...'  # 固定 commit

- name: 配置 CMake
  run: |
    cmake -S . -B build \
      -DCMAKE_TOOLCHAIN_FILE=$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake \
      -DCMAKE_BUILD_TYPE=Release

- name: 构建
  run: cmake --build build -j$(nproc)
```

## Conan 二进制缓存

```bash
# 查看 Conan Center（默认远程）
conan remote list

# 添加 Artifactory 远程（企业环境）
conan remote add mycompany https://artifactory.company.com/artifactory/api/conan/conan-local

# 上传构建好的包
conan upload "*" --remote mycompany --confirm

# 下载预构建包（无需 --build=missing）
conan install . --remote mycompany
```

## Conan Lockfile（可复现构建）

```bash
# 生成 lockfile
conan lock create . --build=missing

# 使用 lockfile 进行可复现构建
conan install . --lockfile=conan.lock

# 依赖变更后更新 lockfile
conan lock update conan.lock
```

## 混合使用 Conan 与非 Conan 依赖

```cmake
# CMakeLists.txt
# Conan 管理的依赖
find_package(fmt REQUIRED)
find_package(OpenSSL REQUIRED)

# 系统提供的依赖（不在 Conan 中）
find_package(Threads REQUIRED)
find_package(X11)

# 随项目附带的依赖（in-tree）
add_subdirectory(third_party/myhdr)
```

## vcpkg Overlay Ports（自定义包）

```text
my-project/
├── vcpkg.json
└── ports/
    └── mylib/
        ├── vcpkg.json
        ├── portfile.cmake
        └── usage
```

```cmake
# portfile.cmake
vcpkg_from_github(
    OUT_SOURCE_PATH SOURCE_PATH
    REPO myorg/mylib
    REF v1.2.3
    SHA512 abc...
    HEAD_REF main
)
vcpkg_cmake_configure(SOURCE_PATH "${SOURCE_PATH}")
vcpkg_cmake_install()
vcpkg_cmake_config_fixup()
file(INSTALL "${SOURCE_PATH}/LICENSE" DESTINATION "${CURRENT_PACKAGES_DIR}/share/${PORT}")
```

```bash
# 使用 overlay port
cmake -S . -B build \
    -DCMAKE_TOOLCHAIN_FILE=/vcpkg/scripts/buildsystems/vcpkg.cmake \
    -DVCPKG_OVERLAY_PORTS=ports/
```

## Conan 私有包

```python
# conanfile.py（用于自己的库）
class MyLibConan(ConanFile):
    name = "mylib"
    version = "1.0.0"
    exports_sources = "src/*", "include/*", "CMakeLists.txt"

    def layout(self):
        cmake_layout(self)

    def build(self):
        cmake = CMake(self)
        cmake.configure()
        cmake.build()

    def package(self):
        cmake = CMake(self)
        cmake.install()

    def package_info(self):
        self.cpp_info.libs = ["mylib"]
```

```bash
# 构建并导出到本地缓存
conan create . --build=missing

# 然后在其他项目中使用
# conanfile.txt:
# [requires]
# mylib/1.0.0
```
