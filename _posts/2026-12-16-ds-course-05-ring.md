---
layout: post
title: "数据结构分章精讲｜2.3 循环链表、双链表与静态链表"
date: 2026-12-16 10:05:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "从空表开始画双向箭头，用删除唯一结点检验四条连接是否正确。"
keywords: "数据结构, C, 2.3 循环链表、双链表与静态链表"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

第三章实录开头复习的循环链表示意可用 head、tail 来读。下面以带头结点为约定，双链表程序是补充练习。

单链表沿 next 一直走会遇到空指针。现在做两个独立改动。第一，把尾部连回头部，解决反复轮转的问题。第二，每个结点多存一个前驱，解决向前走的问题。可以只改其中一个，也可以同时改。

## 四种画法

```text
单链        H → A → B → 空
循环单链    H → A → B → H
双链        空 ← H ⇄ A ⇄ B → 空
循环双链    H ⇄ A ⇄ B ⇄ H
```

最后那个 H 就是最左边的 H。这里全部采用头结点。循环单链的空表满足 H.next 指回 H。遍历从 H.next 出发，遇到 H 停止。若用“指针不为空”作条件，会永远绕圈。

只有尾指针 r 的带头循环单链表，r 的后继是 H，非空时再走一步就是首元。这样找首元和尾插都很快。但删尾仍要找到尾的前驱，靠 next 最坏需要 O(n)。

## 双向循环表怎样插入

用 p 和 q 表示一对相邻结点。插入 s 后，沿正方向应当是 p→s→q，反方向是 q→s→p。给新结点写两个邻居，再让旧邻居认识它。整个过程中先保存 q，就不怕覆盖 p 的后继。

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>

typedef struct dnode {
    int data;
    struct dnode *prev, *next;
} dnode;

dnode *insertAfter(dnode *p, int x) {
    dnode *q = p->next;
    dnode *s = (dnode *)malloc(sizeof(dnode));
    if (!s) exit(EXIT_FAILURE);
    s->data = x;
    s->prev = p;
    s->next = q;
    p->next = s;
    q->prev = s;
    return s;
}

int erase(dnode *h, dnode *s) {
    if (!s || s == h) return 0;
    dnode *p = s->prev, *q = s->next;
    p->next = q;
    q->prev = p;
    free(s);
    return 1;
}

int main(void) {
    dnode h = {0, NULL, NULL};
    h.prev = h.next = &h;
    dnode *a = insertAfter(&h, 10);
    dnode *b = insertAfter(a, 30);
    dnode *mid = insertAfter(a, 20);
    for (dnode *p = h.prev; p != &h; p = p->prev) printf("%d ", p->data);
    putchar('\n');
    erase(&h, mid);
    printf("%d ", a->next == b && b->prev == a);
    erase(&h, a);
    erase(&h, b);
    printf("%d\n", h.next == &h && h.prev == &h);
    return 0;
}
```
{% endraw %}

预期输出

```text
30 20 10
1 1
```

## 这里为什么没有专门处理首尾

只剩 B 时，B 的前驱和后继都是 H。删除时第一条赋值把 H.next 写成 H，第二条把 H.prev 写成 H，刚好恢复空表。插入空表同理，p 和 q 可以指向同一个对象的不同字段。函数约定传入的非空数据结点属于本表且尚未释放。删除后原指针失效，不能再次解引用。

验算只需沿正方向走一步再退一步，应回到原处。若漏写 q 的 prev，正向打印可能完全正常，反向却会跳过新结点或访问已释放内存。

## 补充一种不使用地址的链表

静态链表用数组下标充当游标，即“下一格在哪里”。用 −1 表示结束。

|格号|数据|next|
|---|---|---|
|0|H|3|
|1|20|−1|
|2|备用|−1|
|3|10|1|

从 0 读到 3，再读到 1，逻辑顺序是 10、20。若备用链的表头为 2，先从备用链摘下 2，把其中的数据填成 15，让 2 的 next 等于 1，最后把 3 的 next 改成 2。删除时要把不用的格子归还备用链，否则明明有空格却无法分配。物理上连续的数组也能表达逻辑上的链。

**自测** 已知某双链表中的结点地址，删除它要多久？有头结点的循环双链表只改两条连接，O(1)。若只知道它排第 100 位，仍需定位。由此可见，答题时要圈出“已知地址”还是“已知位序”。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-04-linked %}) · [下一篇]({% post_url 2026-12-16-ds-course-06-stack %})
