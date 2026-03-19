# 模糊测试目标与语料库参考

来源：<https://llvm.org/docs/LibFuzzer.html>
来源：<https://github.com/AFLplusplus/AFLplusplus/blob/stable/docs/fuzzing_in_depth.md>
来源：<https://google.github.io/clusterfuzz/>

## 目录

1. [libFuzzer 标志参考](#libfuzzer-标志参考)
2. [AFL++ 标志参考](#afl-标志参考)
3. [编写良好的模糊测试目标](#编写良好的模糊测试目标)
4. [语料库管理](#语料库管理)
5. [字典格式](#字典格式)
6. [模糊测试的 sanitizer 组合](#模糊测试的-sanitizer-组合)
7. [CI 集成模式](#ci-集成模式)
8. [OSS-Fuzz 集成](#oss-fuzz-集成)

---

## libFuzzer 标志参考

运行 `./fuzz_target -help=1` 查看所有选项。

### 常用标志

| 标志 | 默认值 | 效果 |
|------|--------|------|
| `-max_len=N` | 4096 | 最大输入字节数 |
| `-min_len=N` | 0 | 最小输入字节数 |
| `-len_control=N` | 100 | 输入长度增长速度 |
| `-timeout=N` | 1200 | 单次运行超过 N 秒后终止 |
| `-rss_limit_mb=N` | 2048 | RSS 超过 N MB 后终止 |
| `-malloc_limit_mb=N` | 0 | malloc 超过 N MB 后终止（0=关闭） |
| `-max_total_time=N` | 0 | 总模糊测试时间（0=无限） |
| `-runs=N` | -1 | 总执行次数（-1=无限） |
| `-jobs=N` | 1 | 并行模糊测试作业数 |
| `-workers=N` | N/2 | 每个作业的线程数 |
| `-dict=file` | none | token 字典 |
| `-seed=N` | 0 | 随机种子（0=使用时间） |
| `-seed_inputs=f1,f2` | none | 逗号分隔的种子文件 |
| `-merge=1` | off | 语料库合并模式 |
| `-minimize_crash=1` | off | 最小化崩溃输入 |
| `-print_coverage=1` | off | 退出时打印覆盖率 |
| `-use_value_profile=1` | off | 使用值比较分析 |
| `-error_exitcode=N` | 77 | 发现 bug 时的退出码 |
| `-artifact_prefix=dir/` | `./` | 崩溃文件写入位置 |
| `-exact_artifact_path=f` | none | 崩溃产物的精确路径 |
| `-verbosity=N` | 1 | 0=静默，1=正常，2=详细 |

### 语料库最小化

```bash
# 合并语料库：只保留增加新覆盖率的输入
./fuzz_target -merge=1 corpus_min/ corpus_old/ run1/ run2/

# 最小化单个崩溃输入（缩减为最小复现器）
./fuzz_target -minimize_crash=1 -max_total_time=60 crash-abc123
```

---

## AFL++ 标志参考

运行 `afl-fuzz -h` 查看完整帮助。

### 核心标志

| 标志 | 效果 |
|------|------|
| `-i dir` | 输入语料库目录 |
| `-o dir` | 输出目录（发现的内容保存在此） |
| `-t msec` | 每次执行超时（毫秒） |
| `-m MB` | 内存限制（MB，默认 50） |
| `-f file` | 输入文件路径（不使用 `@@` 时） |
| `-x dict` | token 字典 |
| `-s seed` | 随机种子 |
| `-n` | 哑模式（无插桩；盲目覆盖率） |
| `-d` | 禁用确定性变异（大输入更快） |
| `-D` | 启用确定性变异（较慢，更彻底） |
| `-M name` | 主模糊测试实例（多实例时） |
| `-S name` | 次级模糊测试实例 |
| `-c prog` | 使用 cmplog 二进制（记录比较） |
| `-l N` | Cmplog 级别（1=头部，2=比较，3=变换） |
| `-p schedule` | 功率调度：`fast`、`explore`、`exploit`、`rare` 等 |

### 多实例并行

```bash
# 主实例
afl-fuzz -i corpus/ -o findings/ -M main -- ./prog @@

# 次级实例（运行尽可能多个，最多 CPU 核数 - 1）
afl-fuzz -i corpus/ -o findings/ -S fuzzer1 -- ./prog @@
afl-fuzz -i corpus/ -o findings/ -S fuzzer2 -- ./prog @@
```

### 状态与输出

```bash
# 检查状态（在另一个终端）
afl-whatsup findings/

# 打印统计信息
cat findings/main/fuzzer_stats

# 显示覆盖率
afl-showmap -i findings/main/queue -o /dev/null -- ./prog @@
```

---

## 编写良好的模糊测试目标

### libFuzzer 目标结构

```c
#include <stdint.h>
#include <stddef.h>
#include <stdlib.h>
#include <string.h>

// 可选：一次性初始化
__attribute__((constructor))
static void init(void) {
    // 初始化日志、分配器等
    // 在 LLVMFuzzerTestOneInput 之前运行一次
}

int LLVMFuzzerTestOneInput(const uint8_t *data, size_t size) {
    // 拒绝过小的输入
    if (size < 4) return 0;

    // 如果 API 需要，制作以 null 结尾的副本
    char *buf = malloc(size + 1);
    if (!buf) return 0;
    memcpy(buf, data, size);
    buf[size] = '\0';

    // 调用目标 API
    my_parse_function(buf, size);

    free(buf);
    return 0;   // 始终返回 0；绝不调用 exit() 或 abort()
}
```

### 模糊测试目标中不应做的事

```c
// 错误：调用 exit() 不是崩溃，它会停止模糊测试
if (error) exit(1);   // 错误

// 错误：在调用间持久化的全局状态
static int count = 0;
count++;              // 错误：每次调用必须独立

// 错误：读取 [data, data+size) 之外的数据
char c = data[size];  // 未定义行为；可能不崩溃但是错误的

// 错误：向 data 写入
((uint8_t *)data)[0] = 0;  // 未定义行为

// 正确：对无效/无趣的输入返回 0
if (size < MIN_SIZE) return 0;
```

### 自定义变异器（libFuzzer）

```c
// 实现此函数以引导结构化输入的变异
extern "C" size_t LLVMFuzzerCustomMutator(
    uint8_t *data, size_t size, size_t max_size, unsigned int seed)
{
    // 反序列化、逻辑变异、重新序列化
    MyProto proto;
    if (!proto.ParseFromArray(data, size)) {
        // 如果无效，生成一个有效的
        proto = generate_valid_proto(seed);
    }
    mutate_field(proto, seed);
    std::string out = proto.SerializeAsString();
    if (out.size() > max_size) return 0;  // 太大
    memcpy(data, out.data(), out.size());
    return out.size();
}
```

---

## 语料库管理

### 为语料库播种

良好的初始种子能大幅减少达到覆盖率所需的时间：

```bash
# 使用现有测试输入
cp tests/inputs/* corpus/

# 使用真实样本（解析器、编解码器）
cp /usr/share/common-data/*.json corpus/

# 手动生成最小有效输入
echo '{}' > corpus/empty_json
echo '{"key":"val"}' > corpus/basic_json
```

### 语料库最小化（libFuzzer）

```bash
./fuzz_target -merge=1 corpus_min/ corpus_full/
# corpus_min/ 将只包含覆盖率唯一的输入
```

### 语料库去重（AFL++）

```bash
afl-cmin -i findings/main/queue -o corpus_min/ -- ./prog @@
```

### 测量语料库覆盖率

```bash
# libFuzzer：以 -runs=0 运行语料库测量覆盖率
./fuzz_target corpus/ -runs=0 -print_coverage=1

# 使用 llvm-cov：
# 用 -fprofile-instr-generate -fcoverage-mapping 编译
# 运行语料库
LLVM_PROFILE_FILE="fuzz_%p.profraw" ./fuzz_target corpus/ -runs=0
llvm-profdata merge -o fuzz.profdata fuzz_*.profraw
llvm-cov report ./fuzz_target -instr-profile=fuzz.profdata
```

---

## 字典格式

字典用有趣的 token 引导模糊测试器针对目标格式变异：

```c
# parser.dict — 每行一个条目
# 字符串 token（双引号）
kw1="<"
kw2=">"
kw3="</"
kw4="<!--"
kw5="-->"
kw6="<![CDATA["

# 二进制 token（十六进制转义）
null_byte="\x00"
utf8_bom="\xef\xbb\xbf"
max_uint32="\xff\xff\xff\xff"

# 整数值（用于整数比较）
magic1="\x89PNG"
magic2="%PDF"
magic3="PK\x03\x04"   # ZIP 魔数
```

libFuzzer：`./fuzz_target corpus/ -dict=parser.dict`
AFL++：`afl-fuzz -i corpus/ -o out/ -x parser.dict -- ./prog @@`

---

## 模糊测试的 sanitizer 组合

| 组合 | 构建标志 | 适用场景 |
|------|---------|---------|
| ASan + UBSan（推荐） | `-fsanitize=address,undefined` | 内存 bug + 未定义行为 |
| 仅 ASan | `-fsanitize=address` | 内存 bug（最快） |
| MSan | `-fsanitize=memory` | 未初始化读取（仅 Clang，较慢） |
| 仅覆盖率（无 sanitizer） | `-fsanitize=fuzzer` | 最高速度，较少 bug 捕获 |

```bash
# libFuzzer 推荐构建
clang -fsanitize=fuzzer,address,undefined \
      -fno-omit-frame-pointer -g -O1 \
      fuzz_target.c mylib.c -o fuzz_target
```

不要将 TSan 与 ASan 或 MSan 组合使用。

---

## CI 集成模式

### 短期回归运行（每次 PR）

```yaml
- name: 构建模糊测试目标
  run: |
    clang -fsanitize=fuzzer,address,undefined -g -O1 \
      fuzz_parser.c mylib.c -o fuzz_parser

- name: 模糊测试回归（60 秒）
  run: |
    ./fuzz_parser corpus/ \
      -max_total_time=60 \
      -error_exitcode=1 \
      -artifact_prefix=artifacts/

- name: 复现已知崩溃
  run: |
    for f in known_crashes/*; do
      ./fuzz_parser "$f" || exit 1
    done
```

### 长期模糊测试（计划/夜间）

```yaml
- name: 扩展模糊测试（1 小时）
  run: |
    ./fuzz_parser corpus/ \
      -max_total_time=3600 \
      -jobs=$(nproc) \
      -workers=$(nproc) \
      -artifact_prefix=findings/ \
      -error_exitcode=1

- name: 上传新语料库到缓存
  uses: actions/cache@v3
  with:
    path: corpus/
    key: fuzzcorpus-${{ github.run_id }}
    restore-keys: fuzzcorpus-
```

---

## OSS-Fuzz 集成

OSS-Fuzz 为开源项目提供大规模模糊测试基础设施。

最小项目布局：

```text
oss-fuzz-project/
├── project.yaml       # 项目元数据
├── Dockerfile         # 构建环境
├── build.sh           # 构建模糊测试目标
└── fuzz_target.c      # 模糊测试入口点
```

`build.sh` 示例：

```bash
#!/bin/bash -eu
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -- fuzz_parser
cp build/fuzz_parser $OUT/
cp corpus.zip $OUT/fuzz_parser_seed_corpus.zip
cp parser.dict $OUT/fuzz_parser.dict
```

参见：<https://google.github.io/oss-fuzz/getting-started/new-project-guide/>
