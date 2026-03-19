# Sanitizer 报告解读

## ASan 报告类型

### heap-buffer-overflow（堆缓冲区溢出）

```text
ERROR: AddressSanitizer: heap-buffer-overflow on address 0x602000000050
WRITE of size 4 at 0x602000000050 thread T0
    #0 0x401234 in write_past_end main.c:12
    #1 0x401567 in main main.c:40

0x602000000050 is located 0 bytes after a 40-byte region
allocated by thread T0 here:
    #0 0x7f... in malloc
    #1 0x401400 in main main.c:8
```

**诊断：** 第一个栈中帧 `#0` 是发生越界写入的位置（第 12 行）。分配在第 8 行，大小 40 字节。访问在区域末端之后 0 字节处——经典差一错误。

**修复模式：** 检查循环边界；确保 `i < n` 而非 `i <= n`；检查 `malloc(n * sizeof(T))` 是否包含所有元素。

---

### use-after-free（释放后使用）

```text
ERROR: AddressSanitizer: heap-use-after-free on address 0x602000000050
READ of size 8 at 0x602000000050 thread T0
    #0 0x401234 in use_ptr main.c:20

0x602000000050 is located 8 bytes inside a 40-byte region
freed by thread T0 here:
    #0 0x7f... in free
    #1 0x401300 in cleanup main.c:15
allocated by thread T0 here:
    #0 0x7f... in malloc
    #1 0x401200 in init main.c:5
```

**诊断：** 指针在第 15 行被释放，在第 20 行再次读取。找出 `cleanup` 和 `use_ptr` 之间的所有权错误。

---

### stack-buffer-overflow（栈缓冲区溢出）

```text
ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7fff...
WRITE of size 1 at 0x7fff... thread T0
    #0 0x401234 in foo main.c:8

Address 0x7fff... is located at offset 28 in frame <main.c:5:foo>
  This frame has 1 object(s):
    [0, 28) 'buf' (line 6)
```

**诊断：** 28 字节的栈数组 `buf`，在偏移 28 处写入 = 末端之后一位。检查 `gets()`、`strcpy()`、`sprintf()`。

---

### double-free（双重释放）

```text
ERROR: AddressSanitizer: attempting double-free on 0x602000000050
    #0 0x401234 in bad_free main.c:25

allocated here:
    ...
freed here (1st time):
    ...
freed here (2nd time / current):
    #0 0x401234 in bad_free main.c:25
```

---

## UBSan 报告类型

### signed-integer-overflow（有符号整数溢出）

```text
src/main.c:15:12: runtime error: signed integer overflow: 2147483647 + 1 cannot be represented in type 'int'
```
修复：使用 `int64_t` 或在运算前检查溢出。

### null pointer dereference（空指针解引用）

```text
src/main.c:20:3: runtime error: member access within null pointer of type 'struct Foo'
```
修复：解引用前检查指针 != NULL。

### shift exponent too large（移位量过大）

```text
src/main.c:8:14: runtime error: shift exponent 32 is too large for 32-bit type 'int'
```
修复：移位前转换为 `uint64_t`，或使用 `__builtin_expect`。

### misaligned access（未对齐访问）

```text
src/main.c:12:10: runtime error: load of misaligned address 0x... for type 'int', which requires 4-byte alignment
```
修复：使用 `memcpy` 读取未对齐数据；或确保指针已正确对齐。

---

## TSan 报告类型

### data race（数据竞争）

```text
WARNING: ThreadSanitizer: data race (pid=12345)
  Write of size 4 at 0x7f... by thread T2:
    #0 counter_increment counter.c:8
  Previous read of size 4 at 0x7f... by thread T1:
    #0 counter_read counter.c:3
  Location is global 'g_counter' of size 4 at 0x... (prog+0x...)
```

**诊断：** `g_counter` 被 T2 写入，被 T1 读取，没有同步。
**修复：** 添加互斥锁、原子操作，或使用 `__atomic_*` / `std::atomic`。

### lock order inversion（锁序反转，潜在死锁）

```text
WARNING: ThreadSanitizer: lock-order-inversion (potential deadlock)
  Mutex M1 acquired here while holding M2:
  Mutex M2 acquired here while holding M1:
```
修复：建立全局锁获取顺序；始终先获取 M1 再获取 M2。

---

## LSan 报告

```text
==12345==ERROR: LeakSanitizer: detected memory leaks

Direct leak of 40 byte(s) in 1 object(s) allocated from:
    #0 0x7f... in malloc
    #1 0x401234 in create_thing main.c:10
    #2 0x401567 in main main.c:35

SUMMARY: AddressSanitizer: 40 byte(s) leaked in 1 allocation(s).
```

**诊断：** `create_thing` 分配了 40 字节，从未释放。追踪返回对象的所有者，确定谁应调用 `free()`。
