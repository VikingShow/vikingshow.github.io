---
title: "C中的argc和argv是什么意思"
date: '2026-12-05T18:44:02+08:00'
draft: false
tags: ["C语言"]
categories: ["C语言"]
ShowToc: true
TocOpen: true
---

最近在学习 OSTEP，发现自己的 C 语言还处在懵懂的状态。学习过程中经常看到这样的 `main` 函数：

```c
#include <stdio.h>

int main(int argc, char *argv[]) {
    printf("%d\n", argc);

    for (int i = 0; i < argc; i++) {
        printf("argv[%d] = %s\n", i, argv[i]);
    }
    return 0;
}
```

<!--more-->

## argc 和 argv 分别是什么

做一个简单的实验就能看明白：编译上面的代码，然后带上几个参数运行。

```bash
gcc args.c -o args
./args hello world
```

输出：

```text
3
argv[0] = ./args
argv[1] = hello
argv[2] = world
```

由此可以得出结论：

- `argc` 是 **argument count**，也就是命令行参数的数量。注意它把程序名本身也算在内，所以上面只传了 `hello`、`world` 两个参数，`argc` 却是 3。
- `argv` 是 **argument vector**，也就是保存这些参数的字符串数组。`argv[0]` 是程序名，从 `argv[1]` 开始才是真正传入的参数。

## 为什么 argv 本质上是指针的指针

`argv` 表面上写作 `char *argv[]`，但数组作为函数参数传递时会退化为指针（decay）。

- 数组里的每个成员都是 `char *`；
- 数组本身退化为指向第一个成员的指针；
- 所以这个指针又是指向 `char *` 的指针。

因此 `char *argv[]` 本质上等价于 `char **argv`：

```c
int main(int argc, char **argv)
```

这也是为什么在函数里看到 `char *argv[]` 时，要把它理解成一个指向指针的指针。
