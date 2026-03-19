---
name: msvc-cl
description: 用于 Windows C/C++ 项目的 MSVC cl.exe 和 clang-cl 技能。适用场景：配置 Visual Studio 构建、MSBuild，或将 clang-cl 作为 MSVC 的直接替代品。涵盖 GCC/Clang 标志到 MSVC 等价标志的转换、运行时库选择、Windows SDK 设置，以及诊断 MSVC 特有错误。触发条件：查询 cl.exe、clang-cl、/O 标志、/MT 与 /MD、PDB 文件、Windows ABI 或 MSVC 项目设置时激活。
---

# MSVC cl.exe 和 clang-cl

## 用途

引导使用 Windows C/C++ 编译：MSVC `cl.exe`、作为 MSVC 兼容驱动的 `clang-cl`、MSBuild 项目设置以及运行时库选择。

## 触发场景

- "如何在命令行中使用 MSVC 编译？"
- "MSVC 中 `-O2` 的等价标志是什么？"
- "/MT 还是 /MD — 该选哪个？"
- "如何用 clang-cl 替代 cl.exe？"
- "在 Windows 上遇到 LNK 错误"
- "如何生成 PDB 文件？"

## 工作流程

### 1. 配置环境

MSVC 需要 Visual Studio 环境变量。使用开发者命令提示符，或手动配置：

```cmd
REM x64 本机
"C:\Program Files\Microsoft Visual Studio\2022\Community\VC\Auxiliary\Build\vcvars64.bat"

REM x86 交叉编译（宿主 x64，目标 x86）
"...\vcvarsamd64_x86.bat"

REM 检查编译器版本
cl /?
```

在 CMake 中，使用 "Visual Studio 17 2022" 生成器，或传入 `-DCMAKE_GENERATOR="Visual Studio 17 2022"`。

### 2. 标志转换：GCC → MSVC

| GCC/Clang | MSVC cl.exe | 说明 |
|-----------|-------------|------|
| `-O0` | `/Od` | 调试，不优化 |
| `-O1` | `/O1` | 最小化体积 |
| `-O2` | `/O2` | 最大化速度 |
| `-O3` | `/Ox` | 完全优化 |
| `-Os` | `/Os` | 优先体积 |
| `-g` | `/Zi` | PDB 调试信息 |
| `-g`（内嵌）| `/Z7` | 调试信息内嵌到对象文件 |
| `-Wall` | `/W3` 或 `/W4` | 警告级别 |
| `-Werror` | `/WX` | 警告视为错误 |
| `-std=c++17` | `/std:c++17` | 标准选择 |
| `-DFOO=1` | `/DFOO=1` | 预处理器定义 |
| `-I path` | `/I path` | 头文件路径 |
| `-c` | `/c` | 只编译不链接 |
| `-o out` | `/Fe:out.exe` 或 `/Fo:out.obj` | 输出文件 |
| `-shared` | `/LD` | 构建 DLL |
| `-fPIC` | （Windows 上隐式） | Windows 上不需要 |
| `-flto` | `/GL`（编译）+ `/LTCG`（链接）| 全程序优化 |

### 3. 运行时库选择

这是 Windows 上 LNK 错误最常见的来源。

| 标志 | 运行时 | 使用场景 |
|------|--------|---------|
| `/MD` | `MSVCRT.dll`（动态） | 发布版，DLL 链接（推荐默认） |
| `/MDd` | `MSVCRTd.dll`（调试动态）| 调试构建 |
| `/MT` | 静态 CRT | 独立 exe；避免与 DLL 混用 |
| `/MTd` | 静态 CRT 调试 | 调试 + 静态 |

**规则：** 链接中的所有对象和库必须使用相同的运行时。混用 `/MT` 和 `/MD` 会导致 `LNK2038: mismatch detected`。

### 4. clang-cl

`clang-cl` 是 Clang 的 MSVC 兼容驱动。它接受 `cl.exe` 风格的标志，可以在大多数 MSBuild/CMake 项目中替代 `cl.exe`。

```cmd
REM 安装：LLVM Windows 发行版的一部分，或 VS 的 "LLVM" 组件

REM 基本用法（MSVC 风格标志）
clang-cl /O2 /std:c++17 /MD src.cpp /Fe:prog.exe

REM 使用 /clang: 传入 Clang 原生标志
clang-cl /O2 /clang:-Rpass=inline src.cpp /Fe:prog.exe

REM 在 CMake 中使用
cmake -DCMAKE_C_COMPILER=clang-cl -DCMAKE_CXX_COMPILER=clang-cl ..
```

与 MSVC STL 兼容的最低 Clang 版本：Clang 8+。对 MSVC STL 的 C++20 特性支持：Clang 14+。

来源：<https://learn.microsoft.com/en-us/cpp/build/clang-support-msbuild>

### 5. PDB 文件与调试

```cmd
REM 使用 /Zi（外部 PDB）和 /Fd（PDB 名称）编译
cl /Zi /Fd:prog.pdb /O2 src.cpp /link /DEBUG

REM /Z7：调试信息内嵌到 .obj（对象文件无独立 PDB）
cl /Z7 /O2 src.cpp /link /DEBUG /PDB:prog.pdb
```

对于 WinDbg 或 VS 调试器，确保 PDB 文件与可执行文件位于同一目录，或设置符号路径。

### 6. 常见 LNK 错误

| 错误 | 原因 | 解决方法 |
|------|------|---------|
| `LNK2019: unresolved external` | 缺少 `.lib` | 在项目设置中添加库，或使用 `/link foo.lib` |
| `LNK2038: mismatch detected for 'RuntimeLibrary'` | 混用 `/MT` 和 `/MD` | 统一使用 `/MD` 或 `/MT` |
| `LNK1104: cannot open file 'foo.lib'` | 库不在搜索路径中 | 通过 `/LIBPATH:` 或 `LIB` 环境变量添加路径 |
| `LNK2005: already defined` | 多重定义 | 使用 `__declspec(selectany)` 或检查重复定义 |
| `LNK4098: defaultlib 'LIBCMT' conflicts` | 运行时不匹配 | 显式传入 `/NODEFAULTLIB:LIBCMT` 或统一运行时 |

### 7. 常用 cl.exe 标志

```cmd
REM 预处理输出
cl /P src.cpp       # 生成 src.i

REM 汇编输出
cl /FA /O2 src.cpp  # 生成 src.asm（MASM 语法）
cl /FAs             # 交错显示源码 + 汇编

REM 显示包含文件
cl /showIncludes src.cpp

REM 编译器版本
cl /?  2>&1 | findstr /i "version"
```

标志详细说明，见 [references/flags.md](references/flags.md)。

## 相关技能

- 使用 `skills/compilers/clang` 了解 clang-cl 的 Clang 原生诊断
- 使用 `skills/build-systems/cmake` 了解 Windows 上的 CMake 工具链配置
- 使用 `skills/debuggers/lldb` 或 WinDbg 调试 MSVC 构建的二进制文件
