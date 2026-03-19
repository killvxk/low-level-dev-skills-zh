# 二进制加固标志参考

来源：https://best.openssf.org/Compiler-Hardening-Guides/Compiler-Options-Hardening-Guide-for-C-and-C++

## 完整加固构建命令

### GCC（Linux）

```bash
CFLAGS="-O2 -pipe \
  -Wall -Wformat -Wformat-security -Werror=format-security \
  -fstack-protector-strong \
  -fstack-clash-protection \
  -fcf-protection \
  -D_FORTIFY_SOURCE=3 \
  -D_GLIBCXX_ASSERTIONS \
  -fPIE"

CXXFLAGS="${CFLAGS} -D_GLIBCXX_ASSERTIONS"

LDFLAGS="-pie \
  -Wl,-z,relro \
  -Wl,-z,now \
  -Wl,-z,noexecstack \
  -Wl,-z,nodlopen \
  -Wl,-z,nodump \
  -Wl,--as-needed"

gcc ${CFLAGS} ${LDFLAGS} -o prog main.c
```

### Clang（Linux）

```bash
CFLAGS="-O2 \
  -fstack-protector-strong \
  -fstack-clash-protection \
  -D_FORTIFY_SOURCE=3 \
  -fPIE \
  -fsanitize=safe-stack"

LDFLAGS="-pie \
  -Wl,-z,relro -Wl,-z,now -Wl,-z,noexecstack \
  -fsanitize=safe-stack"

clang ${CFLAGS} ${LDFLAGS} -o prog main.c
```

### 共享库

```bash
# 共享库加固（注意：使用 -fPIC 而非 -fPIE）
CFLAGS="-O2 -fPIC -fstack-protector-strong -D_FORTIFY_SOURCE=2"
LDFLAGS="-shared -Wl,-z,relro -Wl,-z,now -Wl,-z,noexecstack"

gcc ${CFLAGS} ${LDFLAGS} -o libfoo.so foo.c
```

## 标志参考表

| 标志 | 编译器 | 链接器 | 效果 |
|------|--------|--------|------|
| `-fstack-protector-strong` | GCC/Clang | — | 对高风险函数添加栈金丝雀 |
| `-fstack-protector-all` | GCC/Clang | — | 对所有函数添加栈金丝雀（较慢） |
| `-fstack-clash-protection` | GCC ≥8/Clang ≥11 | — | 防止栈-堆碰撞 |
| `-fcf-protection` | GCC ≥8/Clang | — | Intel CET：IBT + 影子栈 |
| `-D_FORTIFY_SOURCE=2` | GCC/Clang | — | 带检查的 libc 包装器（级别 2） |
| `-D_FORTIFY_SOURCE=3` | GCC ≥12/Clang ≥12 | — | 更彻底的 FORTIFY |
| `-fPIE` | GCC/Clang | — | 编译为 PIE（需要 `-pie` 链接） |
| `-pie` | — | GCC/Clang | 链接为位置无关可执行文件 |
| `-Wl,-z,relro` | — | GCC/Clang (ld) | 重定位后将 GOT 标记为只读 |
| `-Wl,-z,now` | — | GCC/Clang (ld) | 立即绑定 → 完全 RELRO |
| `-Wl,-z,noexecstack` | — | GCC/Clang (ld) | 不可执行栈（NX） |
| `-Wl,-z,separate-code` | — | GCC/Clang (ld) | 分离代码/数据 PT_LOAD 段 |
| `-fsanitize=cfi` | Clang + LTO | — | 控制流完整性（需要 -flto） |
| `-fsanitize=safe-stack` | Clang | — | SafeStack（独立的不安全栈） |
| `-Wformat -Wformat-security` | GCC/Clang | — | 警告格式字符串问题 |
| `-Werror=format-security` | GCC/Clang | — | 危险格式字符串报错 |

## 发行版默认设置

| 发行版 | 默认加固配置 |
|--------|------------|
| Debian/Ubuntu | PIE、RELRO、金丝雀、FORTIFY=2 |
| Fedora/RHEL | PIE、完全 RELRO、金丝雀、FORTIFY=3（Fedora 38+） |
| Alpine | PIE、RELRO、金丝雀（基于 musl） |
| Arch Linux | PIE、RELRO、金丝雀、FORTIFY=2 |

检查你的发行版使用的配置：
```bash
dpkg-buildflags --query   # Debian/Ubuntu
rpm --eval "%{build_cflags}"  # Fedora/RHEL
```
