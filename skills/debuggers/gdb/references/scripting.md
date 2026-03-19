# GDB Python 脚本与美化打印器

来源：<https://sourceware.org/gdb/current/onlinedocs/gdb.html/Python.html>

## GDB Python API 基础

GDB 内嵌了一个 Python 解释器。脚本可通过 `source script.py` 加载，或放在 `~/.gdb_scripts/` 目录中。

```python
import gdb

# 执行 GDB 命令
gdb.execute('bt full')

# 求值表达式
val = gdb.parse_and_eval('x')
print(val)

# 读取被调试进程的内存
inf = gdb.selected_inferior()
mem = inf.read_memory(0x601060, 16)

# 列出线程
for thr in gdb.selected_inferior().threads():
    print(thr.num, thr.name)
```

## 自定义美化打印器

```python
import gdb
import gdb.printing

class MyVectorPrinter:
    def __init__(self, val):
        self.val = val

    def to_string(self):
        data = self.val['_data']
        size = int(self.val['_size'])
        return f'MyVector of {size} elements'

    def children(self):
        data = self.val['_data']
        size = int(self.val['_size'])
        for i in range(size):
            yield f'[{i}]', (data + i).dereference()

    def display_hint(self):
        return 'array'

def build_printer(val):
    t = val.type.strip_typedefs()
    if t.name == 'MyVector':
        return MyVectorPrinter(val)
    return None

gdb.pretty_printers.append(build_printer)
```

在 GDB 中加载：

```gdb
source /path/to/printer.py
```

## STL 美化打印器（libstdc++）

```bash
# 安装 python3-gdb 包（Debian/Ubuntu）
sudo apt install python3-gdb

# 或使用 GCC 源码树中的打印器
# 如果 libstdc++ 使用 GDB 支持构建，则会自动加载
```

## 断点命令

```gdb
break foo
commands
  silent
  print "hit foo, x =", x
  continue
end
```

## 便利变量

```gdb
set $i = 0
while $i < 10
  print arr[$i]
  set $i = $i + 1
end
```

## 常用 define 别名

```gdb
define pbt
  thread apply all bt full
end

define hex
  print/x $arg0
end
```

放入 `~/.gdbinit`。
