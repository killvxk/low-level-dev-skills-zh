# MSVC cl.exe 标志参考

来源：<https://learn.microsoft.com/en-us/cpp/build/reference/compiler-options>
来源：<https://learn.microsoft.com/en-us/cpp/build/clang-support-msbuild>

## 优化

| 标志 | 效果 |
|------|------|
| `/Od` | 禁用优化（调试） |
| `/O1` | 最小化体积 |
| `/O2` | 最大化速度（推荐发布版） |
| `/Ox` | 完全优化（类似 `-O3`） |
| `/Os` | 优先代码体积 |
| `/Ot` | 优先代码速度 |
| `/GL` | 全程序优化（LTO 编译阶段） |
| `/fp:fast` | 不安全的浮点优化 |
| `/fp:precise` | 默认浮点 |
| `/fp:strict` | 严格浮点语义 |

使用 `/GL` 时需配合 `/LTCG` 链接。

## 调试信息

| 标志 | 效果 |
|------|------|
| `/Zi` | 外部 PDB（推荐） |
| `/Z7` | 调试信息内嵌到 `.obj` |
| `/Zd` | 仅行号 |
| `/Fd:name.pdb` | 指定 PDB 文件名 |
| `/DEBUG` | 链接器：生成 PDB |
| `/DEBUG:FULL` | 完整调试符号 |
| `/DEBUG:FASTLINK` | 快速链接，调试时需要 PDB |

## 运行时库

| 标志 | 库 | 类型 |
|------|-----|------|
| `/MD` | `MSVCRT.dll` | 发布版动态 |
| `/MDd` | `MSVCRTd.dll` | 调试版动态 |
| `/MT` | `libcmt.lib` | 发布版静态 |
| `/MTd` | `libcmtd.lib` | 调试版静态 |

链接中的所有翻译单元必须使用相同选择。

## 警告

| 标志 | 效果 |
|------|------|
| `/W0` | 无警告 |
| `/W1` | 严重警告 |
| `/W2` | 重要警告 |
| `/W3` | 生产质量（默认） |
| `/W4` | 提示性警告 |
| `/Wall` | 所有警告（非常嘈杂） |
| `/WX` | 警告视为错误 |
| `/wd4100` | 禁用警告 C4100 |
| `/we4239` | 将 C4239 视为错误 |
| `/analyze` | 静态分析 |

## 标准

| 标志 | 标准 |
|------|------|
| `/std:c++14` | C++14 |
| `/std:c++17` | C++17 |
| `/std:c++20` | C++20 |
| `/std:c++latest` | 最新预览特性 |
| `/std:c11` | C11 |
| `/std:c17` | C17 |
| `/Za` | 禁用 Microsoft 扩展 |
| `/permissive-` | 标准一致性模式（推荐） |

## 输出控制

| 标志 | 效果 |
|------|------|
| `/c` | 只编译 |
| `/Fe:name` | 可执行文件名 |
| `/Fo:name` | 对象文件名 |
| `/FA` | 汇编列表 |
| `/FAs` | 源码 + 汇编交错显示 |
| `/P` | 预处理输出（`.i`） |
| `/showIncludes` | 打印包含文件树 |

## 链接（在 `/link` 后传入）

| 标志 | 效果 |
|------|------|
| `/SUBSYSTEM:CONSOLE` | 控制台应用 |
| `/SUBSYSTEM:WINDOWS` | GUI 应用 |
| `/DLL` | 构建 DLL |
| `/ENTRY:fn` | 自定义入口点 |
| `/LTCG` | 链接时代码生成（与 `/GL` 配合） |
| `/INCREMENTAL:NO` | 禁用增量链接 |
| `/LIBPATH:path` | 额外库搜索路径 |
| `/NODEFAULTLIB:lib` | 排除默认库 |
