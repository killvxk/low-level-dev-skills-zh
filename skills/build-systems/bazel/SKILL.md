---
name: bazel
description: C/C++ 项目的 Bazel 构建系统技能。适用场景：编写带有 cc_library 和 cc_binary 规则的 BUILD 文件、注册工具链、配置远程执行、调试沙箱问题、使用 query 和 cquery 分析依赖图、或从 CMake 迁移到 Bazel。触发条件：涉及 Bazel、BUILD 文件、cc_library、cc_binary、Bzlmod、bazel query、远程执行，或 Bazel 工具链注册的查询。
---

# Bazel

## 用途

引导完成 C/C++ 项目的 Bazel 使用：编写 BUILD 文件、cc_library/cc_binary 规则、工具链注册、远程执行、依赖图查询、Bzlmod 依赖管理以及沙箱调试。

## 触发场景

- "如何为 C++ 库编写 Bazel BUILD 文件？"
- "如何用 Bzlmod 添加外部依赖？"
- "如何调试 Bazel 沙箱错误？"
- "如何查询 Bazel 依赖图？"
- "如何配置 Bazel 远程执行？"
- "如何注册自定义 C++ 工具链？"

## 工作流程

### 1. 工作区结构

```
my-project/
├── MODULE.bazel         # Bzlmod 依赖文件（Bazel ≥6）
├── WORKSPACE            # 遗留配置（某些功能仍需要）
├── BUILD                # 根构建文件
├── src/
│   ├── BUILD
│   └── main.cc
└── lib/
    ├── BUILD
    ├── mylib.cc
    └── mylib.h
```

### 2. 基础 BUILD 文件 — cc_library / cc_binary

```python
# lib/BUILD
cc_library(
    name = "mylib",
    srcs = ["mylib.cc"],
    hdrs = ["mylib.h"],
    copts = ["-Wall", "-Wextra", "-std=c++17"],
    visibility = ["//visibility:public"],
    deps = [
        "@com_google_absl//absl/strings",     # 外部依赖
        "//util:helpers",                      # 内部依赖
    ],
)

cc_test(
    name = "mylib_test",
    srcs = ["mylib_test.cc"],
    deps = [
        ":mylib",
        "@com_google_googletest//:gtest_main",
    ],
)
```

```python
# src/BUILD
cc_binary(
    name = "main",
    srcs = ["main.cc"],
    deps = ["//lib:mylib"],
    linkopts = ["-lpthread"],
)
```

```bash
# 构建
bazel build //src:main
bazel build //...           # 构建所有

# 测试
bazel test //lib:mylib_test
bazel test //...            # 运行所有测试

# 运行
bazel run //src:main -- arg1 arg2

# 输出路径
bazel-bin/src/main
```

### 3. Bzlmod — 现代依赖管理

```python
# MODULE.bazel
module(
    name = "my_project",
    version = "1.0",
)

bazel_dep(name = "abseil-cpp", version = "20240116.2")
bazel_dep(name = "googletest", version = "1.14.0")
bazel_dep(name = "rules_cc", version = "0.0.9")
bazel_dep(name = "platforms", version = "0.0.8")

# 对于尚未进入 BCR（Bazel Central Registry）的 http_archive 依赖
# 使用模块扩展（module extensions）
```

```bash
# 检查可用版本
bazel mod graph | head -30

# 显示依赖树
bazel mod deps --depth=2
```

### 4. 依赖图查询

```bash
# 显示目标的所有依赖
bazel query "deps(//src:main)"

# 查找反向依赖（谁依赖了这个？）
bazel query "rdeps(//..., //lib:mylib)"

# 查找两次构建之间的变化
bazel query "filter('//lib', deps(//src:main))"

# cquery — 感知配置的查询
bazel cquery "deps(//src:main)" --output=files

# 显示目标的 include 路径
bazel cquery "//lib:mylib" --output=build

# 在构建图中查找环
bazel query --nohost_deps --noimplicit_deps \
  "somepath(//src:main, //lib:mylib)"

# aquery — 操作图（显示编译器标志、输入、输出）
bazel aquery "//src:main"
bazel aquery "//src:main" --output=jsonproto | jq '.actions[0].arguments'
```

### 5. 工具链注册

```python
# platforms/BUILD
platform(
    name = "linux_x86_64",
    constraint_values = [
        "@platforms//os:linux",
        "@platforms//cpu:x86_64",
    ],
)

# toolchains/BUILD
cc_toolchain_suite(
    name = "my_toolchain",
    toolchains = {
        "k8": ":my_k8_toolchain",
    },
)

cc_toolchain(
    name = "my_k8_toolchain",
    all_files = ":empty",
    compiler_files = ":compiler_wrapper",
    # ... 其他文件组
)

toolchain(
    name = "my_cc_toolchain",
    toolchain = ":my_k8_toolchain",
    toolchain_type = "@bazel_tools//tools/cpp:toolchain_type",
    target_compatible_with = ["@platforms//os:linux"],
)
```

```python
# MODULE.bazel — 注册工具链
register_toolchains("//toolchains:my_cc_toolchain")
```

### 6. 远程执行

```bash
# 使用 --remote_executor 标志
bazel build //... \
  --remote_executor=grpc://buildgrid.example.com:50051 \
  --remote_instance_name=main

# Google Cloud Build 远程执行
bazel build //... \
  --remote_executor=remotebuildexecution.googleapis.com \
  --remote_instance_name=projects/my-project/instances/default \
  --google_default_credentials

# 仅使用缓存（不启用远程执行）
bazel build //... \
  --remote_cache=grpc://cache.example.com:9092

# 显示缓存命中情况
bazel build //... --remote_upload_local_results=true
```

### 7. 沙箱调试

```bash
# 显示沙箱的输入和输出
bazel build //src:main --sandbox_debug

# 以详细沙箱模式运行构建
bazel build //src:main --verbose_failures --sandbox_debug

# 完全禁用沙箱（仅用于调试）
bazel build //src:main --spawn_strategy=local

# 常见沙箱错误
# "No such file or directory" → 缺少数据依赖
#   修复：将文件添加到 `data = [...]` 属性中
# "Permission denied" → 试图在沙箱外写入
#   修复：使用 genrule 输出路径而非硬编码路径
# "FAILED: Build did NOT complete successfully" → 检查详细输出

# 查看 Bazel 实际执行的命令
bazel build //src:main --subcommands
```

关于 Bazel C++ 工具链配置，见 [references/bazel-cpp-toolchain.md](references/bazel-cpp-toolchain.md)。

## 相关技能

- 使用 `skills/build-systems/cmake` 了解 CMake 作为替代构建系统
- 使用 `skills/build-systems/build-acceleration` 将 sccache 与 Bazel 远程缓存集成
- 使用 `skills/compilers/gcc` 或 `skills/compilers/clang` 了解 Bazel `copts` 中使用的编译器标志
