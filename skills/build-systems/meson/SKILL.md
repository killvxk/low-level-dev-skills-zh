---
name: meson
description: Meson 构建系统技能，适用于 C/C++ 项目。适用场景：搭建 Meson 项目、配置构建选项、使用 wrap 系统管理依赖、交叉编译，或将 Meson 集成到 CI。触发条件：涉及 meson setup、meson compile、meson wrap、meson test、cross-file、meson.build，或从 CMake/Autotools 迁移到 Meson 的查询。
---

# Meson

## 目的

引导开发者完成 Meson 项目搭建、构建配置、wrap 依赖系统及交叉编译——覆盖 GLib、systemd、GStreamer、Mesa 等众多主流 C/C++ 项目所使用的构建系统。

## 触发场景

- "如何搭建 Meson 构建？"
- "如何在 Meson 中添加依赖？"
- "如何使用 Meson 进行交叉编译？"
- "Meson wrap 找不到我的依赖"
- "如何在 Meson 中配置构建选项？"
- "如何从 CMake/Autotools 迁移到 Meson？"

## 工作流程

### 1. 项目搭建

```bash
# 配置（源目录、构建目录为位置参数）
meson setup builddir

# 带选项
meson setup builddir \
    --buildtype=release \
    --prefix=/usr/local \
    -Db_lto=true \
    -Db_sanitize=address

# 重新配置（修改已有 builddir 的选项）
meson configure builddir -Dbuildtype=debug

# 显示所有可用选项
meson configure builddir
```

| `--buildtype` | 等效标志 |
|---------------|----------|
| `debug`（默认） | `-O0 -g` |
| `debugoptimized` | `-O2 -g` |
| `release` | `-O3 -DNDEBUG` |
| `minsize` | `-Os -DNDEBUG` |
| `plain` | 不添加任何标志 |

### 2. 构建与测试

```bash
# 构建（从源目录执行）
meson compile -C builddir

# 或进入 builddir 直接使用 ninja
cd builddir && ninja

# 运行测试
meson test -C builddir
meson test -C builddir --verbose          # 显示测试输出
meson test -C builddir -t 5               # 超时倍率 5x
meson test -C builddir --suite unit       # 仅运行 'unit' 套件

# 安装
meson install -C builddir
# 演习
meson install -C builddir --dry-run
```

### 3. meson.build 结构

```python
project('myapp', 'c', 'cpp',
  version : '1.0.0',
  default_options : [
    'c_std=c11',
    'cpp_std=c++17',
    'warning_level=2',
  ]
)

# 查找系统依赖
glib_dep = dependency('glib-2.0', version : '>=2.68')
threads_dep = dependency('threads')

# 包含目录
inc = include_directories('include')

# 库
mylib = static_library('mylib',
  sources : ['src/lib.c', 'src/util.c'],
  include_directories : inc,
)

# 可执行文件
executable('myapp',
  sources : ['src/main.c'],
  include_directories : inc,
  link_with : mylib,
  dependencies : [glib_dep, threads_dep],
  install : true,
)

# 测试
test('basic', executable('test_basic',
  sources : ['tests/test_basic.c'],
  link_with : mylib,
))
```

### 4. 使用 wrap 管理依赖

```bash
# 搜索 wrap
meson wrap search zlib

# 安装 wrap（从 wrapdb 下载 .wrap 文件）
meson wrap install zlib
meson wrap install gtest

# 列出已安装的 wrap
meson wrap list

# 更新所有 wrap
meson wrap update
```

在 `meson.build` 中：

```python
# 若系统库未找到则使用 wrap 作为后备
zlib_dep = dependency('zlib',
  fallback : ['zlib', 'zlib_dep'],  # [wrap_name, dep_variable]
)

# 强制使用 wrap（用于可重现构建）
zlib_dep = dependency('zlib',
  fallback : ['zlib', 'zlib_dep'],
  default_options : ['default_library=static'],
)
```

`subprojects/zlib.wrap` 结构：

```ini
[wrap-file]
directory = zlib-1.3
source_url = https://zlib.net/zlib-1.3.tar.gz
source_hash = <sha256>

[provide]
zlib = zlib_dep
```

### 5. 构建选项

在 `meson_options.txt` 中定义（Meson ≥1.1 可用 `meson.options`）：

```python
option('with_tests', type : 'boolean', value : true,
  description : '构建单元测试')

option('backend', type : 'combo',
  choices : ['opengl', 'vulkan', 'software'],
  value : 'opengl',
  description : '渲染后端')

option('max_connections', type : 'integer',
  min : 1, max : 1024, value : 64)
```

在 `meson.build` 中使用：

```python
if get_option('with_tests')
  subdir('tests')
endif
```

### 6. 交叉编译

创建交叉文件（`cross/arm-linux.ini`）：

```ini
[binaries]
c = 'arm-linux-gnueabihf-gcc'
cpp = 'arm-linux-gnueabihf-g++'
ar = 'arm-linux-gnueabihf-ar'
strip = 'arm-linux-gnueabihf-strip'
pkgconfig = 'arm-linux-gnueabihf-pkg-config'

[properties]
sys_root = '/path/to/sysroot'

[host_machine]
system = 'linux'
cpu_family = 'arm'
cpu = 'cortex-a9'
endian = 'little'
```

```bash
meson setup builddir-arm --cross-file cross/arm-linux.ini
meson compile -C builddir-arm
```

### 7. CMake 迁移速查

| CMake | Meson 等效 |
|-------|-----------|
| `add_executable` | `executable()` |
| `add_library` | `library()` / `static_library()` / `shared_library()` |
| `target_include_directories` | 目标中的 `include_directories` 参数 |
| `target_link_libraries` | `dependencies` / `link_with` |
| `find_package` | `dependency()` |
| `option()` | `meson_options.txt` 中的 `option()` |
| `add_subdirectory` | `subdir()` |
| `install(TARGETS ...)` | 目标中的 `install : true` |

wrap 模式和子项目配置详见 [references/meson-wrap.md](references/meson-wrap.md)。

## 相关技能

- 需要或偏好 CMake 时使用 `skills/build-systems/cmake`
- Meson 以 Ninja 为后端，参见 `skills/build-systems/ninja`
- 交叉编译器工具链搭建使用 `skills/compilers/cross-gcc`
- 编译器标志上下文使用 `skills/compilers/gcc` 或 `skills/compilers/clang`
