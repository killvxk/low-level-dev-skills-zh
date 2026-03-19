# Emscripten 链接器标志参考

来源：https://emscripten.org/docs/tools_reference/settings_reference.html

## 关键设置

| 标志 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `EXPORTED_FUNCTIONS` | list | `["_main"]` | 导出给 JS 的 C 函数（需要前缀 `_`） |
| `EXPORTED_RUNTIME_METHODS` | list | `[]` | 运行时辅助函数：`ccall`、`cwrap`、`allocate` 等 |
| `MODULARIZE` | bool | `0` | 将输出包装在返回 Promise 的函数中 |
| `EXPORT_NAME` | string | `"Module"` | 导出的 JS 模块名称 |
| `INITIAL_MEMORY` | int | 16MB | WASM 堆初始大小 |
| `MAXIMUM_MEMORY` | int | 2GB | 启用 ALLOW_MEMORY_GROWTH 时的最大 WASM 堆 |
| `ALLOW_MEMORY_GROWTH` | bool | `0` | 允许堆动态增长 |
| `STACK_SIZE` | int | 64KB | C 栈大小 |
| `ASSERTIONS` | 0/1/2 | debug 时为 `1` | 运行时安全断言 |
| `SAFE_HEAP` | bool | `0` | 检查所有堆访问的对齐 |
| `ASYNCIFY` | bool | `0` | 启用 Asyncify 支持异步 C |
| `USE_PTHREADS` | bool | `0` | 启用 pthreads（需要 SharedArrayBuffer） |
| `SHARED_MEMORY` | bool | `0` | 启用共享内存 |
| `SINGLE_FILE` | bool | `0` | 将 WASM 以 base64 嵌入 JS |
| `ENVIRONMENT` | string | `"web,webview,worker,node"` | 目标环境 |
| `FILESYSTEM` | bool | `1` | 包含虚拟文件系统 |
| `EXIT_RUNTIME` | bool | `0` | main() 返回时调用 exit() |
| `INVOKE_RUN` | bool | `1` | 自动运行 main() |
| `NO_EXIT_RUNTIME` | bool | `1` | 退出时不销毁运行时 |

## 常用配置

### 最小化库（无 main，无文件系统）

```bash
emcc lib.c -o lib.js \
  -s EXPORTED_FUNCTIONS='["_my_func"]' \
  -s EXPORTED_RUNTIME_METHODS='["cwrap"]' \
  -s FILESYSTEM=0 \
  -s MODULARIZE=1 \
  -s EXPORT_NAME=MyLib \
  -s ENVIRONMENT=web \
  -Os
```

### Node.js WASM 模块

```bash
emcc prog.c -o prog.js \
  -s ENVIRONMENT=node \
  -s MODULARIZE=1 \
  -s EXPORT_NAME=MyModule \
  -O2
# 使用方式：const M = await require('./prog.js')()
```

### 多线程应用

```bash
emcc prog.c -o prog.js \
  -s USE_PTHREADS=1 \
  -s PTHREAD_POOL_SIZE=4 \
  -s INITIAL_MEMORY=64MB \
  -O2
# 需要：Cross-Origin-Opener-Policy: same-origin
#       Cross-Origin-Embedder-Policy: require-corp
```

### 最小化 WASI 构建

```bash
emcc prog.c -o prog.wasm \
  --target=wasi \
  -s ENVIRONMENT=node \
  -Os
```
