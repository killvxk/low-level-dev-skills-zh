# Meson Wrap 参考

## Wrap 文件类型

### wrap-file（归档下载）

```ini
[wrap-file]
directory = libfoo-1.2.3
source_url = https://example.com/libfoo-1.2.3.tar.gz
source_hash = abc123...sha256...

[provide]
libfoo = libfoo_dep
```

### wrap-git（git 克隆）

```ini
[wrap-git]
url = https://github.com/example/libfoo.git
revision = v1.2.3
depth = 1

[provide]
libfoo = libfoo_dep
```

### wrap-redirect（别名到另一个 wrap）

```ini
[wrap-redirect]
filename = subprojects/packagefiles/libfoo/meson.build
```

## Wrapdb 热门包

```bash
# 查看可用包
meson wrap search ""

# 常用包
meson wrap install zlib
meson wrap install openssl
meson wrap install sqlite3
meson wrap install gtest
meson wrap install benchmark  # Google Benchmark
meson wrap install nlohmann_json
meson wrap install fmt
meson wrap install spdlog
meson wrap install libuv
meson wrap install expat
```

## 不使用 wrapdb 的子项目

将源码放在 `subprojects/libfoo/` 中：

```text
subprojects/
└── libfoo/
    ├── meson.build      # 必须定义 libfoo_dep
    └── src/
        └── ...
```

在主 `meson.build` 中引用：

```python
libfoo_proj = subproject('libfoo')
libfoo_dep = libfoo_proj.get_variable('libfoo_dep')
```

## 为 wrap 项目打补丁

```text
subprojects/
├── zlib.wrap
└── packagefiles/
    └── zlib/
        └── meson.build   # 为非 Meson 项目提供 Meson 构建文件
```

在 `.wrap` 文件中：

```ini
[wrap-file]
directory = zlib-1.3
source_url = https://zlib.net/zlib-1.3.tar.gz
source_hash = ...
patch_directory = zlib   # 将 subprojects/packagefiles/zlib/ 合并到源码中
```

## 依赖后备模式

```python
# 模式 1：优先使用系统库，回退到 wrap
zlib_dep = dependency('zlib', fallback : ['zlib', 'zlib_dep'])

# 模式 2：仅使用 wrap（可重现构建）
zlib_dep = dependency('zlib',
  fallback : ['zlib', 'zlib_dep'],
  allow_fallback : true,
)

# 模式 3：required=false，手动检查
zlib_dep = dependency('zlib', required : false)
if not zlib_dep.found()
  zlib_dep = subproject('zlib').get_variable('zlib_dep')
endif

# 模式 4：强制从 wrap 使用静态库
gtest_dep = dependency('gtest',
  fallback : ['gtest', 'gtest_dep'],
  default_options : ['default_library=static'],
)
```

## 常见 meson.build 模式

### 条件编译

```python
conf = configuration_data()
conf.set('VERSION', meson.project_version())
conf.set10('HAVE_FEATURE', cc.has_function('feature_func'))
configure_file(input : 'config.h.in', output : 'config.h',
               configuration : conf)
```

### 编译器检查

```python
cc = meson.get_compiler('c')

# 检查函数
have_mmap = cc.has_function('mmap', prefix : '#include <sys/mman.h>')

# 检查头文件
have_sys_epoll = cc.has_header('sys/epoll.h')

# 检查类型
have_int128 = cc.has_type('__int128')

# 编译检查
have_atomics = cc.compiles('''
  #include <stdatomic.h>
  int main() { atomic_int x = 0; return atomic_load(&x); }
''', name : 'C11 atomics')
```

### 安装目标

```python
executable('myapp', ..., install : true)
install_headers('include/mylib.h', subdir : 'mylib')
install_data('data/config.json', install_dir : get_option('datadir') / 'myapp')
install_man('doc/myapp.1')
```
