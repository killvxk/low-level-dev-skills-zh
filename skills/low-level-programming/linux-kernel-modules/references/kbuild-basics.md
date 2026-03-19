# Kbuild 系统参考

来源：https://docs.kernel.org/kbuild/modules.html

## 目录

1. [Makefile 模式](#makefile-模式)
2. [多文件模块](#多文件模块)
3. [树外构建与树内构建](#树外构建与树内构建)
4. [Kbuild 变量](#kbuild-变量)

## Makefile 模式

```makefile
# 单文件模块
obj-m := hello.o

# 多文件模块（模块名 = mydriver）
obj-m := mydriver.o
mydriver-objs := core.o ops.o irq.o

# 单个 Makefile 构建多个模块
obj-m := module_a.o module_b.o

# 包含子目录的模块
obj-m := mydriver/

# Kbuild 调用
KDIR := /lib/modules/$(shell uname -r)/build
PWD  := $(shell pwd)

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean

install:
	$(MAKE) -C $(KDIR) M=$(PWD) modules_install
	depmod -a
```

## 多文件模块

```makefile
# Kbuild（或被 Kbuild 调用时的 Makefile）
obj-m := mydriver.o
mydriver-objs := \
    src/core.o    \
    src/pci.o     \
    src/irq.o     \
    src/dma.o
```

```c
// 每个 .c 文件是独立的编译单元
// 所有文件共享同一个模块（MODULE_LICENSE 等仅在一个文件中声明）
// 其他文件只需 include linux/module.h 以使用 EXPORT_SYMBOL
```

## 树外构建与树内构建

| | 树外（Out-of-tree） | 树内（In-tree） |
|-|------------|---------|
| 位置 | 独立目录 | 内核源码 `drivers/` 目录下 |
| 构建 | `make -C KDIR M=PWD` | 随内核执行 `make modules` |
| Kconfig | 未集成 | 需要 Kconfig 条目 |
| 签名 | 需要手动签名 | 由内核构建系统签名 |
| 污染内核 | 会污染（非 GPL 时） | 不会污染 |

## Kbuild 变量

| 变量 | 说明 |
|----------|-------------|
| `obj-m` | 待构建的模块对象 |
| `obj-y` | 编译进内核的对象（树内） |
| `ccflags-y` | 该目录的额外编译器标志 |
| `ldflags-y` | 额外链接器标志 |
| `subdir-y` | 递归进入的子目录 |
| `EXTRA_CFLAGS` | 已废弃，请使用 `ccflags-y` |
| `KBUILD_MODNAME` | 模块名（自动设置） |
| `KBUILD_EXTMOD` | 外部模块路径（由 M= 设置） |

```makefile
# 为模块添加额外标志
ccflags-y := -DDEBUG -I$(src)/include
ldflags-y := -T$(src)/mymodule.ld
```

## 常用内核 API

```c
/* 日志输出 */
printk(KERN_ERR "error: %d\n", err);    // KERN_EMERG/ALERT/CRIT/ERR/WARNING/NOTICE/INFO/DEBUG
pr_err("error: %d\n", err);             // 简写宏
dev_err(dev, "error: %d\n", err);       // 设备相关日志

/* 内存管理 */
void *kmalloc(size_t size, gfp_t flags);  // GFP_KERNEL（可睡眠），GFP_ATOMIC（中断中使用）
void kfree(void *ptr);
void *kzalloc(size_t size, gfp_t flags);  // 零初始化的 kmalloc
void *vmalloc(size_t size);               // 虚拟地址连续（物理地址不连续）

/* 同步 */
DEFINE_MUTEX(my_mutex);
mutex_lock(&my_mutex);
mutex_unlock(&my_mutex);

DEFINE_SPINLOCK(my_lock);
spin_lock_irqsave(&my_lock, flags);
spin_unlock_irqrestore(&my_lock, flags);

/* 用户态数据访问 */
copy_to_user(user_ptr, kernel_ptr, size);    // 返回未拷贝的字节数
copy_from_user(kernel_ptr, user_ptr, size);  // 返回未拷贝的字节数
```
