---
name: linux-kernel-modules
description: Linux 内核模块技能，用于编写和调试可加载内核模块（LKM）。适用场景：使用 Kbuild 编写 LKM、添加模块参数、创建 /proc 和 sysfs 条目、实现字符设备、使用 KGDB 或 ftrace 调试、以及处理安全启动的模块签名。触发条件：查询 Linux 内核模块、可加载模块、Kbuild、模块参数、/proc 文件系统、sysfs、字符设备、KGDB 或模块签名相关问题。
---

# Linux 内核模块

## 用途

指导开发者编写可加载 Linux 内核模块（LKM）：Kbuild 构建系统、模块参数、/proc 和 sysfs 接口、字符设备实现、使用 KGDB 和 `ftrace` 进行内核调试，以及安全启动的模块签名。

## 触发场景

- "如何编写 Linux 内核模块？"
- "如何为内核模块添加参数？"
- "如何创建 /proc 或 sysfs 条目？"
- "如何实现字符设备驱动？"
- "如何使用 KGDB 调试内核模块？"
- "如何为安全启动签名内核模块？"

## 工作流程

### 1. 最简内核模块

```c
// hello.c — 最简可加载内核模块
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/init.h>

MODULE_LICENSE("GPL");
MODULE_AUTHOR("Your Name");
MODULE_DESCRIPTION("Minimal hello world module");
MODULE_VERSION("1.0");

static int __init hello_init(void)
{
    printk(KERN_INFO "hello: module loaded\n");
    return 0;   // 非零值 = 加载失败
}

static void __exit hello_exit(void)
{
    printk(KERN_INFO "hello: module unloaded\n");
}

module_init(hello_init);
module_exit(hello_exit);
```

```makefile
# Makefile — Kbuild 要求使用此结构
obj-m := hello.o

KDIR := /lib/modules/$(shell uname -r)/build

all:
	$(MAKE) -C $(KDIR) M=$(PWD) modules

clean:
	$(MAKE) -C $(KDIR) M=$(PWD) clean
```

```bash
# 编译
make

# 加载
sudo insmod hello.ko

# 验证已加载
lsmod | grep hello
dmesg | tail -5       # 查看 printk 输出

# 卸载
sudo rmmod hello

# 显示模块信息
modinfo hello.ko
```

### 2. 模块参数

```c
#include <linux/moduleparam.h>

static int count = 1;
static char *name = "world";

// module_param(变量, 类型, 权限)
// 权限：0 = 无 sysfs 条目，S_IRUGO = 可读，S_IWUSR = 可写
module_param(count, int, S_IRUGO | S_IWUSR);
MODULE_PARM_DESC(count, "Number of times to print (default: 1)");

module_param(name, charp, S_IRUGO);
MODULE_PARM_DESC(name, "Name to greet (default: world)");

static int __init hello_init(void)
{
    int i;
    for (i = 0; i < count; i++)
        printk(KERN_INFO "hello: Hello, %s!\n", name);
    return 0;
}
```

```bash
# 加载时传入参数
sudo insmod hello.ko count=3 name="kernel"

# 运行时修改（需要设置 S_IWUSR 权限）
echo 5 > /sys/module/hello/parameters/count
```

### 3. /proc 文件系统接口

```c
#include <linux/proc_fs.h>
#include <linux/seq_file.h>

static struct proc_dir_entry *proc_entry;

static int mymod_show(struct seq_file *m, void *v)
{
    seq_printf(m, "Counter: %d\n", my_counter);
    seq_printf(m, "Status: %s\n", my_status ? "active" : "idle");
    return 0;
}

static int mymod_open(struct inode *inode, struct file *file)
{
    return single_open(file, mymod_show, NULL);
}

static const struct proc_ops mymod_fops = {
    .proc_open    = mymod_open,
    .proc_read    = seq_read,
    .proc_lseek   = seq_lseek,
    .proc_release = single_release,
};

static int __init mymod_init(void)
{
    proc_entry = proc_create("mymod", 0444, NULL, &mymod_fops);
    if (!proc_entry)
        return -ENOMEM;
    return 0;
}

static void __exit mymod_exit(void)
{
    proc_remove(proc_entry);
}
```

```bash
cat /proc/mymod
```

### 4. sysfs 接口

```c
#include <linux/kobject.h>
#include <linux/sysfs.h>

static struct kobject *mymod_kobj;
static int mymod_value = 42;

static ssize_t value_show(struct kobject *kobj,
                          struct kobj_attribute *attr, char *buf)
{
    return sprintf(buf, "%d\n", mymod_value);
}

static ssize_t value_store(struct kobject *kobj,
                           struct kobj_attribute *attr,
                           const char *buf, size_t count)
{
    sscanf(buf, "%d", &mymod_value);
    return count;
}

static struct kobj_attribute value_attr =
    __ATTR(value, 0664, value_show, value_store);

static int __init mymod_init(void)
{
    mymod_kobj = kobject_create_and_add("mymod", kernel_kobj);
    if (!mymod_kobj) return -ENOMEM;
    return sysfs_create_file(mymod_kobj, &value_attr.attr);
}

static void __exit mymod_exit(void)
{
    sysfs_remove_file(mymod_kobj, &value_attr.attr);
    kobject_put(mymod_kobj);
}
```

```bash
cat /sys/kernel/mymod/value
echo 100 > /sys/kernel/mymod/value
```

### 5. 字符设备

```c
#include <linux/cdev.h>
#include <linux/fs.h>
#include <linux/uaccess.h>

#define DEVICE_NAME "mydev"
#define BUF_SIZE 1024

static int major;
static struct cdev my_cdev;
static char kernel_buf[BUF_SIZE];

static int mydev_open(struct inode *inode, struct file *file) { return 0; }
static int mydev_release(struct inode *inode, struct file *file) { return 0; }

static ssize_t mydev_read(struct file *f, char __user *buf, size_t len, loff_t *off)
{
    size_t to_copy = min(len, (size_t)BUF_SIZE);
    if (copy_to_user(buf, kernel_buf, to_copy)) return -EFAULT;
    return to_copy;
}

static ssize_t mydev_write(struct file *f, const char __user *buf, size_t len, loff_t *off)
{
    size_t to_copy = min(len, (size_t)(BUF_SIZE - 1));
    if (copy_from_user(kernel_buf, buf, to_copy)) return -EFAULT;
    kernel_buf[to_copy] = '\0';
    return to_copy;
}

static const struct file_operations mydev_fops = {
    .owner   = THIS_MODULE,
    .open    = mydev_open,
    .release = mydev_release,
    .read    = mydev_read,
    .write   = mydev_write,
};

static int __init mydev_init(void)
{
    major = register_chrdev(0, DEVICE_NAME, &mydev_fops);
    if (major < 0) return major;
    printk(KERN_INFO "mydev: registered with major %d\n", major);
    return 0;
}
```

```bash
# 创建设备节点（加载模块后）
sudo mknod /dev/mydev c $(cat /proc/devices | grep mydev | awk '{print $1}') 0
echo "test" > /dev/mydev
cat /dev/mydev
```

### 6. 使用 KGDB 和 ftrace 调试

```bash
# KGDB — 通过串口/网络使用内核 GDB
# 启动参数：kgdboc=ttyS0,115200 kgdbwait
# 或通过网络：kgdboe=@192.168.1.10/,@192.168.1.11/

# 在调试主机上：
gdb vmlinux
(gdb) target remote /dev/ttyS0
(gdb) set architecture i386:x86-64:intel
(gdb) info registers

# ftrace — 内核函数追踪器
echo function > /sys/kernel/debug/tracing/current_tracer
echo mymod_write > /sys/kernel/debug/tracing/set_ftrace_filter
echo 1 > /sys/kernel/debug/tracing/tracing_on
cat /sys/kernel/debug/tracing/trace

# 动态调试 — 启用 pr_debug() 输出
echo "module hello +p" > /sys/kernel/debug/dynamic_debug/control
```

### 7. 模块签名（安全启动）

```bash
# 生成签名密钥
openssl req -new -x509 -newkey rsa:2048 \
    -keyout signing_key.pem -out signing_cert.pem \
    -days 365 -subj "/CN=Module Signing Key/" -nodes

# 对模块签名
/usr/src/linux-headers-$(uname -r)/scripts/sign-file \
    sha256 signing_key.pem signing_cert.pem hello.ko

# 将证书导入 MOK 数据库
sudo mokutil --import signing_cert.pem
# （需要重启并在 UEFI 界面完成 MOK 注册）
```

关于 Kbuild 系统详情，请参阅 [references/kbuild-basics.md](references/kbuild-basics.md)。

## 相关技能

- 使用 `skills/observability/ebpf` 进行无需内核模块的用户态内核追踪
- 使用 `skills/debuggers/gdb` 管理与 KGDB 配合的 GDB 调试会话
- 使用 `skills/binaries/elf-inspection` 检查模块的 ELF 结构
