# West Manifest 参考

来源：https://docs.zephyrproject.org/latest/develop/west/manifest.html

## 目录

1. [west.yml 结构](#westyml-结构)
2. [常用命令](#常用命令)
3. [自定义模块](#自定义模块)

## west.yml 结构

```yaml
# west.yml — 放置于工作区根目录（T2 拓扑）
manifest:
  version: "0.13"

  remotes:
    - name: zephyrproject-rtos
      url-base: https://github.com/zephyrproject-rtos

  defaults:
    remote: zephyrproject-rtos

  projects:
    - name: zephyr
      revision: v3.7.0          # 固定到发布标签
      import: true              # 导入 Zephyr 自身的 west.yml

    # 添加自定义驱动模块
    - name: my-drivers
      url: https://github.com/myorg/my-drivers
      revision: main
      path: modules/my-drivers

  self:
    path: app                   # 本仓库在工作区中的路径
```

## 常用命令

```bash
# 从 manifest 初始化工作区
west init -m https://github.com/myorg/my-manifest workspace/
cd workspace && west update

# 将所有项目更新到 manifest 中指定的版本
west update

# 显示工作区状态
west list
west status

# 在所有项目中执行命令
west forall -c "git log --oneline -5"

# 仅抓取而不更新
west update --narrow

# 创建快照 manifest（冻结所有版本）
west manifest --resolve > west-snapshot.yml
```

## 自定义模块

将自定义 HAL 或驱动添加为 Zephyr 模块：

```yaml
# modules/my-hal/zephyr/module.yml
build:
  cmake: CMakeLists.txt
  kconfig: Kconfig

  settings:
    dts_root: .         # 如果模块包含 devicetree 绑定
    board_root: .       # 如果模块定义了自定义开发板
```

```cmake
# modules/my-hal/CMakeLists.txt
zephyr_include_directories(include)
zephyr_library_sources(src/my_hal.c)
```

```
# modules/my-hal/Kconfig
config MY_HAL
    bool "My HAL driver"
    depends on I2C
    help
      启用 My HAL I2C 驱动。
```
