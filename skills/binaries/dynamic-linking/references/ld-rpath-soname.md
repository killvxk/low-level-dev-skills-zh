# RPATH、RUNPATH 与 Soname 参考手册

## ld.so 搜索路径配置

### 系统级配置（/etc/ld.so.conf）

```text
# /etc/ld.so.conf.d/mylib.conf
/usr/local/lib/myapp
/opt/myapp/lib
```

```bash
# 编辑配置文件后执行：
sudo ldconfig

# 验证
ldconfig -p | grep libmylib
```

### 用户级配置（LD_LIBRARY_PATH）

```bash
export LD_LIBRARY_PATH=/home/user/mylibs:$LD_LIBRARY_PATH
./myapp

# 生产环境中应避免使用 — 对 suid 二进制存在安全风险
# 对于可部署的二进制，改用 RUNPATH
```

## RPATH / RUNPATH 深入解析

### $ORIGIN 模式

| 模式 | 解析为 |
|---------|------------|
| `$ORIGIN` | 二进制文件所在目录 |
| `$ORIGIN/../lib` | 同级 `lib/` 目录 |
| `$ORIGIN/../../lib` | 向上两级，再进入 `lib/` |
| `$LIB` | 架构库目录（如 `lib/x86_64-linux-gnu`） |
| `$PLATFORM` | 平台字符串（如 `x86_64`） |

```bash
# 使用 $ORIGIN 的包布局
myapp/
├── bin/
│   └── myapp          # RUNPATH = $ORIGIN/../lib
└── lib/
    ├── libfoo.so.1
    └── libbar.so.2
```

### 修改已有 RPATH

```bash
# 查看
patchelf --print-rpath ./myapp
chrpath -l ./myapp

# 修改
patchelf --set-rpath '$ORIGIN/../lib' ./myapp
chrpath -r '$ORIGIN/../lib' ./myapp

# 移除
patchelf --remove-rpath ./myapp
chrpath -d ./myapp
```

### CMake RPATH 配置

```cmake
# 设置安装 RPATH
set(CMAKE_INSTALL_RPATH "$ORIGIN/../lib")

# 在构建时包含构建树 RPATH（便于测试）
set(CMAKE_BUILD_WITH_INSTALL_RPATH FALSE)

# 将默认安装路径添加到 RPATH
set(CMAKE_INSTALL_RPATH_USE_LINK_PATH TRUE)

# 使用 RUNPATH（new dtags）而非 RPATH
set(CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -Wl,--enable-new-dtags")
```

## Soname 版本生命周期

### 创建带版本的库

```bash
# 编译
gcc -fPIC -c libfoo.c -o libfoo.o

# 带 soname 链接
gcc -shared -Wl,-soname,libfoo.so.1 \
    libfoo.o -o libfoo.so.1.0.0

# 建立符号链接
ln -sf libfoo.so.1.0.0 libfoo.so.1   # soname — 由 ldconfig 维护
ln -sf libfoo.so.1     libfoo.so      # 链接名 — -lfoo 所使用
```

### 升级（Minor，ABI 兼容）

```bash
# 新版本发布
gcc -shared -Wl,-soname,libfoo.so.1 \
    libfoo.o -o libfoo.so.1.1.0

# 仅更新 libfoo.so.1 符号链接；保留 libfoo.so.1.0.0 用于回滚
ln -sf libfoo.so.1.1.0 libfoo.so.1
sudo ldconfig
```

### ABI 破坏性变更（Major 版本升级）

```bash
# 新主版本
gcc -shared -Wl,-soname,libfoo.so.2 \
    libfoo.o -o libfoo.so.2.0.0

ln -sf libfoo.so.2.0.0 libfoo.so.2
ln -sf libfoo.so.2     libfoo.so

# 旧的 libfoo.so.1* 继续保留，供已链接它的二进制使用
sudo ldconfig
```

## 版本脚本（GNU ld）

```text
# libfoo.map — 符号版本控制
LIBFOO_1.0 {
    global:
        foo_init;
        foo_process;
        foo_cleanup;
    local:
        *;
};

LIBFOO_1.1 {
    global:
        foo_process_ex;   # 1.1 新增
} LIBFOO_1.0;             # 继承 1.0 的符号
```

```bash
gcc -shared -Wl,--version-script=libfoo.map \
    -o libfoo.so.1 libfoo.o

# 检查带版本的符号
readelf -s --wide libfoo.so.1 | grep LIBFOO
```

## 调试动态链接

```bash
# 详细库解析过程
LD_DEBUG=libs ./myapp 2>&1 | head -50

# 所有链接器调试选项
LD_DEBUG=help ./myapp

# 常用 LD_DEBUG 值：
# libs      — 库搜索
# symbols   — 符号查找
# bindings  — 符号绑定
# files     — 已处理的输入文件
# all       — 所有信息（非常详细）

# 检查二进制所需的库
ldd -v ./myapp

# 运行前检查缺失的符号
ldd ./myapp | grep "not found"

# 模拟不同版本的库
LD_PRELOAD=/path/to/alternate/libfoo.so.1 ./myapp
```
