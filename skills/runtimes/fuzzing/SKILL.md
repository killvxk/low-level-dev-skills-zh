---
name: fuzzing
description: 模糊测试（Fuzzing）技能，用于 C/C++ 中自动化的输入驱动漏洞发现。适用场景：为 libFuzzer 或 AFL++ 设置模糊测试目标、在解析或 I/O 边界处定义模糊测试入口点、将模糊测试集成到 CI、管理语料库，或将模糊测试与 sanitizers 结合使用。触发条件：查询涉及 libFuzzer、AFL、afl-fuzz、模糊测试目标、语料库管理、覆盖率引导模糊测试，或 OSS-Fuzz 集成。
---

# 模糊测试（Fuzzing）

## 用途

引导代理设置和运行覆盖率引导的模糊测试：libFuzzer（进程内）和 AFL++（基于 fork），以及 sanitizer 集成和 CI 流水线配置。

## 触发场景

- "如何对我的解析器/反序列化器进行模糊测试？"
- "什么是模糊测试目标？如何编写一个？"
- "如何设置 libFuzzer？"
- "如何在我的程序上使用 AFL++？"
- "如何在 CI 中运行模糊测试？"
- "模糊测试器发现了崩溃——如何复现？"

## 工作流程

### 1. 编写模糊测试目标（libFuzzer）

模糊测试目标是一个接受任意字节并测试代码的函数。

```c
// fuzz_parser.c
#include <stdint.h>
#include <stddef.h>
#include "myparser.h"

// libFuzzer 用随机数据调用的入口点
int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    // 对无效输入不能 abort/exit（这是预期行为）
    // 不能读取 [data, data+size) 范围之外的数据

    MyParser *p = parser_create();
    if (p) {
        parser_feed(p, (const char *)data, size);
        parser_destroy(p);
    }
    return 0;  // 始终返回 0（非零意味着丢弃输入）
}
```

关键规则：

- 绝对不要调用 `abort()`、`exit()`，或使用在调用间持久化的全局状态
- 优雅地处理所有输入（崩溃 = 发现了 bug）
- 保持目标高速：模糊测试器会调用它数百万次

### 2. 使用 libFuzzer 构建

```bash
# Clang（libFuzzer 内置于 Clang）
clang -fsanitize=fuzzer,address -g -O1 \
    fuzz_parser.c myparser.c -o fuzz_parser

# 同时使用 UBSan
clang -fsanitize=fuzzer,address,undefined -g -O1 \
    fuzz_parser.c myparser.c -o fuzz_parser
```

`-fsanitize=fuzzer` 会链接 libFuzzer 并提供 `main()`。不要在模糊测试目标中提供自己的 `main()`。

### 3. 运行 libFuzzer

```bash
# 创建语料库目录
mkdir -p corpus

# 用已知良好的输入填充语料库（极大加速覆盖率）
cp tests/inputs/* corpus/

# 运行模糊测试器
./fuzz_parser corpus/ -max_len=65536 -timeout=10

# 限制运行时间
./fuzz_parser corpus/ -max_total_time=3600

# 并行运行（指定作业数）
./fuzz_parser corpus/ -jobs=4 -workers=4

# 最小化语料库（删除冗余输入）
./fuzz_parser -merge=1 corpus_min/ corpus/
```

常用标志：

| 标志 | 默认值 | 效果 |
|------|--------|------|
| `-max_len=N` | 4096 | 输入最大字节数 |
| `-timeout=N` | 1200 | 单次运行超过 N 秒则终止 |
| `-max_total_time=N` | 0（无限） | 总模糊测试时间 |
| `-runs=N` | -1（无限） | 总运行次数 |
| `-dict=file` | none | 有趣 token 的字典 |
| `-jobs=N` | 1 | 并行作业数（每个写自己的日志） |
| `-merge=1` | off | 合并模式：最小化语料库 |

### 4. 复现崩溃

libFuzzer 将崩溃输入写入名为 `crash-<hash>`、`oom-<hash>`、`timeout-<hash>` 的文件。

```bash
# 复现
./fuzz_parser crash-abc123

# 用 GDB 调试
gdb ./fuzz_parser
(gdb) run crash-abc123
```

### 5. AFL++ 设置

AFL++ 是一个基于 fork 的模糊测试器，适用于任意程序（不只是有模糊测试入口点的程序）。

```bash
# 安装
apt install afl++     # 或从源码构建

# 对目标进行插桩
CC=afl-clang-fast CXX=afl-clang-fast++ \
  cmake -S . -B build-afl -DCMAKE_BUILD_TYPE=Debug
cmake --build build-afl

# 或直接编译
afl-clang-fast -g -O1 -o prog_afl main.c myparser.c

# 创建输入语料库
mkdir -p afl-input afl-output
echo "hello" > afl-input/seed1

# 运行
afl-fuzz -i afl-input -o afl-output -- ./prog_afl @@
# @@ 会被输入文件路径替换
# 对于基于 stdin 的程序：去掉 @@
afl-fuzz -i afl-input -o afl-output -- ./prog_afl
```

### 6. AFL++ 持久模式（更快）

持久模式避免每次输入都 `fork()`——对库模糊测试速度提升显著：

```c
// 在你的 harness 中：
#include "myparser.h"

int main(int argc, char **argv) {
    while (__AFL_LOOP(1000)) {
        // 读取输入
        unsigned char *buf = NULL;
        ssize_t len = read(0, &buf, MAX_SIZE);  // 或使用 afl_custom_mutator
        parser_feed((char*)buf, len);
        free(buf);
    }
    return 0;
}
```

### 7. 语料库管理

```bash
# AFL++ 语料库最小化
afl-cmin -i afl-output/default/queue -o corpus_min -- ./prog_afl @@

# 合并多次运行的 libFuzzer 语料库
./fuzz_parser -merge=1 merged_corpus/ run1_corpus/ run2_corpus/

# 显示覆盖率（libFuzzer）
./fuzz_parser corpus/ -runs=0 -print_coverage=1
```

### 8. CI 集成

```yaml
# GitHub Actions 示例
- name: 构建模糊测试目标
  run: |
    clang -fsanitize=fuzzer,address,undefined -g -O1 \
      fuzz_parser.c myparser.c -o fuzz_parser

- name: 短时间模糊测试（回归检查）
  run: |
    ./fuzz_parser corpus/ -max_total_time=60 -error_exitcode=1
    # 如有已知崩溃输入也运行一遍：
    ls known_crashes/ 2>/dev/null | xargs -I{} ./fuzz_parser known_crashes/{}
```

长时间模糊测试，请使用 OSS-Fuzz 或 ClusterFuzz 基础设施。

### 9. 字典文件

字典包含引导变异的有趣 token：

```bash
# parser.dict
kw1="<"
kw2=">"
kw3="</"
kw4='="'
kw5="\x00"
kw6="\xff\xfe"
```

```bash
./fuzz_parser corpus/ -dict=parser.dict
```

## 参考资料

关于模糊测试目标模板、语料库种子示例和 OSS-Fuzz 集成指南，参见 [references/targets.md](references/targets.md)。

## 相关技能

- 使用 `skills/runtimes/sanitizers` 向模糊测试构建中添加 ASan/UBSan
- 使用 `skills/compilers/clang` 了解 Clang 特定的 libFuzzer 标志
- 使用 `skills/debuggers/gdb` 调试模糊测试器发现的崩溃输入
