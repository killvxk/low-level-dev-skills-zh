---
name: wasm-emscripten
description: 使用 Emscripten 将 C/C++ 编译为 WebAssembly 的技能。适用场景：使用 emcc 将 C/C++ 编译为 WASM、配置 EXPORTED_FUNCTIONS、理解 WASM 内存模型、使用 Asyncify 处理异步 C 代码、用浏览器开发者工具或 wasm-opt 调试 .wasm 文件，或针对 WASI 与浏览器环境进行定向开发。触发条件：查询涉及 Emscripten、emcc、C/C++ 的 WebAssembly、WASM 内存模型、Asyncify、EXPORTED_FUNCTIONS、WASI，或 wasm-opt。
---

# WebAssembly 与 Emscripten

## 用途

引导代理使用 Emscripten 将 C/C++ 编译为 WebAssembly：emcc 标志选择、函数导出、内存模型配置、Asyncify 实现异步 C 代码、调试 WASM 二进制文件，以及 WASI 与浏览器目标的区别。

## 触发场景

- "如何用 Emscripten 将 C 编译为 WebAssembly？"
- "如何将 C 函数导出给 JavaScript？"
- "Emscripten 的 WebAssembly 内存如何工作？"
- "如何调试 .wasm 文件？"
- "如何使用 Asyncify 让同步 C 代码变为异步？"
- "WASI 和 Emscripten 浏览器目标有什么区别？"

## 工作流程

### 1. 安装与首次构建

```bash
# 安装 Emscripten SDK
git clone https://github.com/emscripten-core/emsdk.git
cd emsdk
./emsdk install latest
./emsdk activate latest
source ./emsdk_env.sh    # 将 emcc 添加到 PATH

# 验证安装
emcc --version

# 将 C 编译为 WASM（浏览器目标）
emcc hello.c -o hello.html          # 生成 hello.html + hello.js + hello.wasm
emcc hello.c -o hello.js            # 仅 JS + WASM（无 HTML shell）

# 本地服务（WASM 需要 HTTP，不能用 file://）
python3 -m http.server 8080
# 打开：http://localhost:8080/hello.html
```

### 2. 将函数导出给 JavaScript

```c
// math.c
#include <emscripten.h>

// EMSCRIPTEN_KEEPALIVE 防止死代码消除
EMSCRIPTEN_KEEPALIVE
int add(int a, int b) {
    return a + b;
}

EMSCRIPTEN_KEEPALIVE
double sqrt_approx(double x) {
    return x * 0.5 + 1.0;
}
```

```bash
# 导出指定函数
emcc math.c -o math.js \
  -s EXPORTED_FUNCTIONS='["_add","_sqrt_approx"]' \
  -s EXPORTED_RUNTIME_METHODS='["ccall","cwrap"]' \
  -s MODULARIZE=1 \
  -s EXPORT_NAME=MathModule

# C 函数需要以下划线开头
```

```javascript
// 在 JS 中使用导出的函数
const Module = await MathModule();

// 直接调用
const result = Module._add(3, 4);

// 通过 ccall（类型安全）
const result2 = Module.ccall('add', 'number', ['number', 'number'], [3, 4]);

// 通过 cwrap（创建可调用的 JS 函数）
const add = Module.cwrap('add', 'number', ['number', 'number']);
console.log(add(3, 4));  // 7
```

### 3. 内存模型

Emscripten 提供线性内存堆，C 和 JS 均可访问：

```bash
# 配置初始和最大堆大小
emcc prog.c -o prog.js \
  -s INITIAL_MEMORY=16MB \
  -s MAXIMUM_MEMORY=256MB \
  -s ALLOW_MEMORY_GROWTH=1    # 允许动态增长

# 栈大小（默认 64KB）
emcc prog.c -o prog.js -s STACK_SIZE=1MB

# 共享内存（用于 SharedArrayBuffer / 线程）
emcc prog.c -o prog.js -s SHARED_MEMORY=1 -s USE_PTHREADS=1
```

```javascript
// 从 JS 访问 C 内存
const ptr = Module._malloc(1024);     // 分配
Module.HEAPU8.set([1, 2, 3], ptr);   // 写入字节
Module._free(ptr);                     // 释放

// 读取 C 字符串
const strPtr = Module.ccall('get_message', 'number', [], []);
const str = Module.UTF8ToString(strPtr);

// 向 C 写入字符串
const jsStr = "hello";
const cStr = Module.stringToNewUTF8(jsStr);  // malloc + 拷贝
Module._process_string(cStr);
Module._free(cStr);
```

### 4. Asyncify — 异步环境中的同步 C

Asyncify 允许同步 C 代码为异步操作（如 `fetch()`、sleep 等）暂停和恢复：

```c
// async.c
#include <emscripten.h>

// C 中的同步 sleep（阻塞 C，但让出给 JS 事件循环）
EM_JS(void, do_fetch, (const char *url), {
    // Emscripten 生成包装器，在 JS 运行时暂停 C
    Asyncify.handleAsync(async () => {
        const resp = await fetch(UTF8ToString(url));
        const text = await resp.text();
        console.log(text);
    });
});

void process_url(const char *url) {
    do_fetch(url);     // 在 C 中看起来是同步的
    printf("fetch complete\n");
}
```

```bash
# 启用 Asyncify
emcc async.c -o async.js \
  -s ASYNCIFY \
  -s ASYNCIFY_STACK_SIZE=16384 \
  -O2   # Asyncify 在开启优化时效果更好
```

### 5. 优化与 wasm-opt

```bash
# 优化级别
emcc prog.c -O0 -o prog.js    # 无优化（构建最快）
emcc prog.c -O2 -o prog.js    # 平衡
emcc prog.c -O3 -o prog.js    # 激进
emcc prog.c -Os -o prog.js    # 优化体积
emcc prog.c -Oz -o prog.js    # 激进体积优化（Emscripten 最小）

# 使用 wasm-opt（Binaryen）后处理
wasm-opt -Oz -o prog.opt.wasm prog.wasm    # 优化体积
wasm-opt -O4 -o prog.opt.wasm prog.wasm    # 优化速度

# 比较大小
ls -lh prog.wasm prog.opt.wasm
```

### 6. 调试 WASM

```bash
# 带调试信息构建
emcc prog.c -g -O0 -o prog.html \
  -s ASSERTIONS=1 \
  -s SAFE_HEAP=1      # 捕获未对齐访问

# 在 Chrome DevTools 中：
# Sources → prog.wasm → 逐行 C 源码调试
# （需要 -g 和支持 WASM 调试的浏览器）

# 使用 LLDB 和 WASM（wasmtime）
# 参见 skills/runtimes/wasm-wasmtime 的 CLI WASM 调试
```

```bash
# Emscripten 调试辅助选项
emcc prog.c -o prog.js \
  -s ASSERTIONS=2       # 广泛的运行时检查
  -s SAFE_HEAP=1        # 清理堆访问
  -s STACK_OVERFLOW_CHECK=1

# 打印生成的 JS
emcc prog.c -o prog.js && cat prog.js | head -100
```

### 7. WASI 与浏览器目标对比

| 特性 | 浏览器（Emscripten） | WASI |
|------|---------------------|------|
| 宿主 API | Web API（fetch、WebGL 等） | POSIX 子集（文件、stdin/stdout） |
| 运行时 | 浏览器 JS 引擎 | wasmtime、wasmer、WAMR、Node.js |
| 线程 | SharedArrayBuffer + pthreads | wasi-threads（有限） |
| 网络 | fetch()、WebSocket | wasi-http（preview2） |
| 使用场景 | Web 应用 | 服务端、CLI 工具、边缘计算 |

```bash
# 构建 WASI 目标（无浏览器 JS，纯 WASM）
emcc prog.c -o prog.wasm --target=wasi

# 或使用 wasi-sdk（比 Emscripten 更好的 WASI 支持）
/opt/wasi-sdk/bin/clang --sysroot=/opt/wasi-sdk/share/wasi-sysroot \
  prog.c -o prog.wasm
wasmtime prog.wasm
```

Emscripten 链接器标志参考，参见 [references/emscripten-linker-flags.md](references/emscripten-linker-flags.md)。

## 相关技能

- 使用 `skills/runtimes/wasm-wasmtime` 进行 wasmtime CLI 和 Rust 嵌入的服务端 WASM
- 使用 `skills/compilers/clang` 通过 WASI SDK 进行基于 Clang 的 WASM 编译
- 使用 `skills/binaries/elf-inspection` 检查 WASM 二进制结构
