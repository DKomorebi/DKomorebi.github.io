---
layout: post
title: "数据结构分章精讲｜2.2 单链表从建表到反转"
date: 2026-12-16 10:04:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "用带头结点的通讯录推演尾插、按值删除、反转与释放。"
keywords: "数据结构, C, 2.2 单链表从建表到反转"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

把单链表通讯录作业中的 SListPushBack、SListDelete 和 SListDestroy 放在一起看，会发现它们都在处理一件事。**从头出发，还能沿 next 找到哪些结点？** 画箭头比记赋值语句更可靠。

## 三个名字先分清

```text
head → H → [10] → [20] → [30] → NULL
           ↑
         首元结点
```

head 是指针，H 是不计入表长的头结点，10 所在结点才是第一个数据结点。空表仍有 H，只是 H 的 next 为空。没有头结点的版本则用空头指针表示空表。下面用局部变量 h 存 H，&h 取它的地址，p->next 等价于 (*p).next。

## 在 10 和 20 之间插入 15

令 p 指向 10，s 指向新结点。先令 s 的 next 指向原来的 20，再把 p 的 next 改成 s。若交换这两步，p 的 next 已经是 s，第二步会让 s 指向自己，后半段也丢了。按位插入时让 p 从 H 出发走 i−1 步，途中走到空指针说明越界。

删除也要找到前驱。若删 20，保留指向 20 的 q，把前驱连到 30，最后释放 q。先释放再读取 q 的 next 属于未定义行为，即使偶尔输出正确也不能依赖。

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int x;
    struct Node *next;
} Node;

Node *after(Node *p, int x) {
    Node *s = malloc(sizeof *s);
    if (!s) exit(EXIT_FAILURE);
    s->x = x;
    s->next = p->next;
    p->next = s;
    return s;
}

int eraseFirst(Node *head, int x) {
    Node *p = head;
    while (p->next && p->next->x != x) p = p->next;
    if (!p->next) return 0;
    Node *q = p->next;
    p->next = q->next;
    free(q);
    return 1;
}

void reverseList(Node *head) {
    Node *cur = head->next, *prev = NULL;
    while (cur) {
        Node *rest = cur->next;
        cur->next = prev;
        prev = cur;
        cur = rest;
    }
    head->next = prev;
}

void show(Node *p) {
    for (; p; p = p->next) printf("%d ", p->x);
    putchar('\n');
}

int main(void) {
    Node h = {0, NULL};
    Node *tail = &h;
    for (int x = 10; x <= 30; x += 10) tail = after(tail, x);
    after(h.next, 15);
    eraseFirst(&h, 20);
    show(h.next);
    reverseList(&h);
    show(h.next);
    while (h.next) eraseFirst(&h, h.next->x);
    printf("%d\n", eraseFirst(&h, 99));
    return 0;
}
```
{% endraw %}

预期输出

```text
10 15 30
30 15 10
0
```

## 申请和归还结点空间

`malloc(sizeof *s)` 按一个完整结点的大小申请内存。`sizeof s` 只计算指针本身的大小，通常装不下整个结点。申请失败会返回 NULL，示例用 exit 终止程序。成功后要自己写入数据和后继，因为 malloc 不会自动把成员初始化为零。删除时只对申请来的结点调用一次 free。

## 反转逐轮追踪

|轮次结束|prev 开始的已反转段|cur 开始的待处理段|
|---|---|---|
|初始|空|10→15→30|
|1|10|15→30|
|2|15→10|30|
|3|30→15→10|空|

每轮从右边取一个放到左边最前。rest 保存右边剩余部分的入口，否则一改箭头就找不到 15。最后把 H 接到 prev。空表跳过循环，单元素只改一次指向，都无需特殊分支。总时间 O(n)，额外只有固定几个指针。

## 从作业延伸的三个问题

1. **每次都从头找尾巴会怎样？** 建 n 个结点要走 0+1+…+(n−1) 步。保留 tail 后每次常数步，总计 O(n)。示例的 tail 只在建表时有效。若反转后仍要尾插，原首元变成新尾，空表则把尾指针设回 H。
2. **链表删除一定 O(1) 吗？** 已知前驱时改链是常数时间，按值找前驱最坏要看 n 个。清空循环每次删第一个，查找立即命中，总计 O(n)。h 是局部变量，不能对它调用 free。
3. **怎样删除所有相邻重复的 20？** 每次检查 p 的下一个。删掉它后让 p 原地再查，只有不删时才前进。拿 H→20→20→30 验算，若一删就移动会漏掉第二个。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-03-array %}) · [下一篇]({% post_url 2026-12-16-ds-course-05-ring %})
