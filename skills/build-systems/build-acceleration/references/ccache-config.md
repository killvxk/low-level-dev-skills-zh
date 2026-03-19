# ccache 配置参考手册

Source: https://ccache.dev/manual/latest.html

## 目录

1. [配置文件位置](#配置文件位置)
2. [关键配置项](#关键配置项)
3. [CI / 共享缓存](#ci--共享缓存)
4. [命中率故障排查](#命中率故障排查)

## 配置文件位置

ccache 按以下顺序读取配置（后者覆盖前者）：
1. `/etc/ccache.conf` — 系统级
2. `$CCACHE_CONFIGPATH` — 覆盖路径
3. `~/.config/ccache/ccache.conf` — 用户配置
4. `$CCACHE_DIR/ccache.conf` — 每个缓存目录

## 关键配置项

```ini
# 缓存存储
max_size = 20G              # 最大缓存大小（K、M、G、T 后缀）
cache_dir = /var/cache/ccache  # 非默认位置

# 压缩（节省大量空间，轻微 CPU 开销）
compression = true
compression_level = 6       # 1-9，默认 6

# 调试（生产环境中关闭）
log_file = /tmp/ccache.log
debug = false

# 哈希行为
hash_dir = false            # 不将当前工作目录纳入哈希（有助于共享缓存）
base_dir = /project         # 从哈希的文件路径中剥离此前缀

# 头文件处理
sloppiness = include_file_mtime,include_file_ctime,time_macros
# time_macros: 忽略 __DATE__ 和 __TIME__ 宏的变化
# include_file_mtime: 不对所有包含文件执行 stat（更快，有轻微风险）

# PCH 支持
sloppiness = pch_defines,time_macros  # GCC PCH 所需
```

## CI / 共享缓存

适用于 GitHub Actions / Jenkins 配合共享 NFS：

```yaml
# .github/workflows/build.yml
- name: 恢复 ccache
  uses: actions/cache@v4
  with:
    path: ~/.cache/ccache
    key: ccache-${{ runner.os }}-${{ hashFiles('**/CMakeLists.txt') }}
    restore-keys: ccache-${{ runner.os }}-

- name: 配置 ccache
  run: |
    ccache --set-config=max_size=500M
    ccache --set-config=compression=true
    ccache --set-config=hash_dir=false
    ccache --set-config=base_dir=${{ github.workspace }}

- name: 构建
  run: cmake --build build -j$(nproc)

- name: ccache 统计
  run: ccache -s
```

## 命中率故障排查

```bash
# 完整统计信息
ccache -s -v

# 主要未命中原因：
# "called for preprocessing"  → 编译器以预处理模式调用，不支持
# "unsupported code directive" → 内联汇编或 ccache 无法处理的 pragma
# "cache miss"                → 正常，首次编译
# "preprocessor error"        → 修复预处理器调用

# 重置统计信息（不清除缓存）
ccache --zero-stats

# 在不编译的情况下强制检查缓存命中
CCACHE_READONLY=1 make
```

常见未命中原因及修复方法：

| 未命中原因 | 修复方法 |
|-------------|-----|
| 源码中使用绝对路径 | 将 `base_dir` 设置为项目根目录 |
| `__DATE__`/`__TIME__` 宏 | 在 `sloppiness` 中添加 `time_macros` |
| PCH 变化导致全部失效 | 在 `sloppiness` 中添加 `pch_defines` |
| 工作目录不同 | 设置 `hash_dir=false` |
| 编译器版本变化 | 符合预期，行为正确 |
| 响应文件（`@file`） | 使用 `CCACHE_COMPILERCHECK=content` |
