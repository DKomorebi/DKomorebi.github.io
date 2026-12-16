---
layout: post
title: "数据结构分章精讲｜6.1 遍历篇｜递归、显式栈、层序与还原"
date: 2026-12-16 10:10:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "跟着一次函数调用读懂前中后序，用先序和中序反推树形。"
keywords: "数据结构, C, 6.1 遍历篇｜递归、显式栈、层序与还原"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

沿用上一节的树。先用手指从 A 出发，走完左边才去右边。每个结点有三次记录机会，刚到时、走完左边时、走完右边时。把记录动作放在不同位置，就得到三种深度优先遍历。

```text
        A
       / \
      B   C
     / \   \
    D   E   F
```

|规则|B 的子树|C 的子树|整棵树|
|---|---|---|---|
|先序，根左右|BDE|CF|ABDECF|
|中序，左根右|DBE|CF|DBEACF|
|后序，左右根|DEB|FC|DEBFCA|
|层序，从上到下逐层读|第二层 B|第二层 C|ABCDEF|

## 递归在等什么

程序把同一棵树走三次，order 分别取 1、2、3，每次只在指定的位置输出。以中序为例，调用 `walk(&a, 2)` 时先进入 B。此时 A 暂停，记住“回来后输出 A”。B 同样等待 D。D 的左孩子为空，输出 D，右孩子也为空，返回 B。接着输出 B，走 E，才回到 A。空指针直接返回保证每条路都会停。

{% raw %}
```c
#include <stdio.h>

#define CAP 6
typedef struct Node {
    char x;
    struct Node *l, *r;
} Node;

void walk(Node *p, int order) {
    if (!p) return;
    if (order == 1) putchar(p->x);
    walk(p->l, order);
    if (order == 2) putchar(p->x);
    walk(p->r, order);
    if (order == 3) putchar(p->x);
}

void inorder(Node *p) {
    Node *s[CAP];
    int top = 0;
    while (p || top) {
        while (p) {
            s[top++] = p;
            p = p->l;
        }
        p = s[--top];
        putchar(p->x);
        p = p->r;
    }
}

void level(Node *root) {
    Node *q[CAP];
    int front = 0, rear = 0;
    if (root) q[rear++] = root;
    while (front < rear) {
        Node *p = q[front++];
        putchar(p->x);
        if (p->l) q[rear++] = p->l;
        if (p->r) q[rear++] = p->r;
    }
}

int main(void) {
    Node d = {'D',NULL,NULL}, e = {'E',NULL,NULL}, f = {'F',NULL,NULL};
    Node b = {'B',&d,&e}, c = {'C',NULL,&f}, a = {'A',&b,&c};
    for (int i = 1; i <= 3; ++i) {
        walk(&a, i);
        putchar('\n');
    }
    inorder(&a);
    putchar('\n');
    level(&a);
    return 0;
}
```
{% endraw %}

预期输出

```text
ABDECF
DBEACF
DEBFCA
DBEACF
ABCDEF
```

## 把调用栈画成普通栈

中序先把 A、B、D 压栈。左边走空，弹出 D 记录它。D 右边也空，弹出 B，转去 B 的右子树 E。E 弹出后栈里还有 A。外层条件必须用“或”，因为指针走空时，栈里可能还有待访问的祖先。反过来弹出 A 后栈暂时空了，但 C 还没走。

层序用队列存已经发现、尚未展开的结点。队列变化是 [A] → [B,C] → [C,D,E] → [D,E,F] → [E,F] → [F] → 空。每次取队头，把孩子按从左到右追加到队尾，下一层就不会跑到本层前面。

四种遍历时间都是 O(n)。不计输出，递归和中序栈最多保留 O(h) 层。队列可能混有相邻两层，最宽层有 w 个结点时空间为 O(w)。这里 O(h) 和 O(w) 描述同时有效的元素数。本例直接按总结点数预留两个指针数组，每个数组实际分配 O(n) 空间。队尾只增不回绕，每个结点只入队一次。换更大的树时要把 CAP 至少调到结点总数。

## 遍历测验常见逆问题

已知先序 ABDECF 和中序 DBEACF，求后序。假设标签互异。

1. 先序首项 A 是根。在中序中切开得到 DBE 和 CF，左右各有 3、2 个结点。
2. 回到先序，跳过 A 后取 3 个 BDE，剩下 CF。切分长度来自中序，不能按一半分。
3. 左边根是 B，中序 D、B、E 说明 D 左 E 右。右边根是 C，中序 C、F 说明 F 在右。
4. 按左右根合并为 DEB + FC + A。若给中序和后序，改从后序末尾取根，仍由中序决定两边大小。

**反例** 先序 AB、后序 BA，B 可以是 A 的左孩子也可以是右孩子，不能唯一还原。若标签重复，先序和中序也可能失去唯一性。

**独立练习** 中序 BAC，后序 BCA。后序最后是 A，中序左边 B 右边 C，故先序为 ABC。再把树改成只有右孩子的三结点链，先序和中序都为 ABC，后序为 CBA。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-09-tree %}) · [下一篇]({% post_url 2026-12-16-ds-course-11-huffman %})
