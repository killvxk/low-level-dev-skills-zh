# GDB 命令速查表

来源：<https://sourceware.org/gdb/documentation/>
来源：<https://aaronbloomfield.github.io/pdr/docs/gdb_vs_lldb.html>

## 目录

1. [启动](#启动)
2. [执行控制](#执行控制)
3. [断点与观察点](#断点与观察点)
4. [检查](#检查)
5. [调用栈](#调用栈)
6. [内存](#内存)
7. [线程](#线程)
8. [逆向调试](#逆向调试)
9. [显示格式](#显示格式)

---

## 启动

```gdb
gdb prog                         加载二进制
gdb prog core                    加载核心文件
gdb -p PID                       附加到进程
gdb --args prog a b c            传递参数
gdb -batch -ex 'run' -ex 'bt'   非交互式
set args a b c                   加载后设置参数
```

---

## 执行控制

```gdb
run / r [args]                   启动
continue / c                     继续
next / n                         步过（源码行）
step / s                         步入（源码行）
nexti / ni                       步过（机器指令）
stepi / si                       步入（机器指令）
finish                           运行到函数结束
until N                          运行到当前文件第 N 行
until file.c:N                   运行到特定行
advance foo                      运行到 foo 的下一次调用
return [expr]                    强制返回值
signal SIGUSR1                   发送信号
kill                             终止程序
```

---

## 断点与观察点

```gdb
break main                       函数断点
break file.c:42                  行断点
break *0x400abc                  地址断点
break foo if x > 0               条件断点
tbreak foo                       临时断点（触发一次）
rbreak regex                     正则匹配所有函数
catch throw                      C++ 异常抛出
catch syscall mmap               系统调用断点

watch var                        写观察点
rwatch var                       读观察点
awatch var                       读/写观察点
watch *(int*)addr                内存观察点

info breakpoints / info watch    列出
delete N                         删除断点 N
disable N / enable N             切换
ignore N count                   跳过 N 次
commands N                       命中时执行命令
```

---

## 检查

```gdb
print expr / p expr              打印表达式
print/x expr                     十六进制打印
print/t expr                     二进制打印
print/f expr                     浮点打印
print/c expr                     字符打印
print/d expr                     有符号整数打印
print/u expr                     无符号整数打印
print/a expr                     地址形式打印

print arr@N                      打印 N 个元素
print *ptr                       解引用
print *((int*)ptr)               强制转换并解引用

display expr                     每次停止时打印
undisplay N                      移除自动显示
info display                     列出

ptype var                        打印变量类型
whatis var                       简要类型信息
info locals                      所有局部变量
info args                        函数参数
info variables                   所有全局变量
```

---

## 调用栈

```gdb
backtrace / bt                   调用栈
bt N                             顶部 N 帧
bt full                          帧 + 局部变量
bt -N                            底部 N 帧
frame N / f N                    选择帧 N
up / down                        在栈中移动
info frame                       帧信息
info args                        当前帧参数
info locals                      当前帧局部变量
```

---

## 内存

```gdb
x/Nuf addr                       检查内存
  N = 数量
  u = 单位：b（字节）h（半字=2）w（字=4）g（双字=8）
  f = 格式：x（十六进制）d（十进制）u（无符号）o（八进制）t（二进制）f（浮点）s（字符串）i（指令）

示例：
x/10wx 0x7fff0000                10 个字（十六进制）
x/4gx $rsp                       栈顶的 4 个双字
x/20i $rip                       从 RIP 起的 20 条指令
x/s 0x400abc                     字符串
x/b &var                         单个字节

set {int}0xaddr = 42             写内存
set var = 42                     设置变量
```

---

## 线程

```gdb
info threads                     列出线程
thread N                         切换到线程 N
thread apply all bt              所有线程回溯
thread apply all bt full
thread apply 1 2 print x         对特定线程应用
set scheduler-locking on/off     步进时锁定/解锁其他线程
```

---

## 逆向调试

```gdb
record                           开始软件记录
record btrace                    开始硬件追踪
record stop                      停止记录
reverse-continue / rc            向后回到上一个事件
reverse-next / rn                逆向步过
reverse-step / rs                逆向步入
reverse-finish                   逆向完成
set exec-direction reverse       让 n/s 向后执行
set exec-direction forward       恢复
record instruction-history       显示已记录指令（btrace）
record function-call-history     显示调用历史（btrace）
```

---

## 显示格式

| 格式 | 代码 | 示例 |
|------|------|------|
| 十六进制 | `/x` | `p/x var` |
| 十进制 | `/d` | `p/d var` |
| 二进制 | `/t` | `p/t var` |
| 浮点 | `/f` | `p/f var` |
| 字符 | `/c` | `p/c var` |
| 字符串 | `/s` | `x/s ptr` |
| 指令 | `/i` | `x/5i $pc` |
