---
layout: post
title: "数据结构分章精讲｜3.2 队列、循环队列与链队列"
date: 2026-12-16 10:08:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "手推队尾回绕，推导判空、判满和长度公式，再用链队列处理最后一个元素。"
keywords: "数据结构, C, 3.2 队列、循环队列与链队列"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

打印机依次收到 A、B、C，先取走 A，再加入 D。接下来处理 B。这个规则叫先进先出，入队操作发生在队尾，出队操作发生在队头。若每次删除第一个就搬动所有人，出队要 O(n)。移动队头下标就能省去搬移。

## 为什么要绕回来

设数组下标为 0 到 4。front 指向第一个有效元素，rear 指向下一次写入位置，初始都为 0。只向右走时，哪怕前方已经腾出位置，rear 到达数组末端也无法继续，这叫假溢出。把下一位置写成 (i+1)%5，4 的下一格就回到了 0。

若五格全用，写满后 rear 会追上 front，空和满变成相同状态。这里约定空出一格，因此最多存四个元素。另一种做法是另存元素数量，此时五格都可用，判满条件也要一起改。

|操作|front|rear|逻辑队列|
|---|---|---|---|
|初始|0|0|空|
|入 A B C D|0|4|ABCD|
|出两次|2|4|CD|
|入 E|2|0|CDE|
|入 F|2|1|CDEF|
|尝试入 G|2|1|仍为 CDEF|

最后物理数组从左到右是 F、旧 B、C、D、E。下标 1 留空，旧值不算队员。从 2 开始按 2、3、4、0 的顺序读取。

## 自己推公式

没绕回时长度为 rear−front。绕回时先走到末端，再从 0 走到 rear，长度为 M−front+rear。合并成 (rear−front+M)%M。加 M 可以避免 C 中负数取余产生负下标。长度为 0 表示空，下一次前进会撞上队头表示满。

{% raw %}
```c
#include <stdio.h>

#define M 5
typedef struct { char a[M]; int front, rear; } Queue;

int size(const Queue *q) {
    return (q->rear - q->front + M) % M;
}

int push(Queue *q, char x) {
    int next = (q->rear + 1) % M;
    if (next == q->front) return 0;
    q->a[q->rear] = x;
    q->rear = next;
    return 1;
}

int pop(Queue *q, char *x) {
    if (q->front == q->rear) return 0;
    *x = q->a[q->front];
    q->front = (q->front + 1) % M;
    return 1;
}

int main(void) {
    Queue q = {0};
    char x;
    for (char c = 'A'; c <= 'D'; ++c) push(&q, c);
    pop(&q, &x);
    pop(&q, &x);
    push(&q, 'E');
    push(&q, 'F');
    int ok = push(&q, 'G');
    printf("%d %d %d %d\n", q.front, q.rear, size(&q), ok);
    while (pop(&q, &x)) putchar(x);
    return 0;
}
```
{% endraw %}

预期输出

```text
2 1 4 0
CDEF
```

## 换成链队列

保留一个头结点 H，队尾指针始终指向最后一个结点。空时尾指向 H，入队先接到尾部，再移动尾指针。出队删 H 后第一个。若删掉的恰好是尾结点，尾指针必须退回 H，否则下次入队会写到已释放的空间。

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int x;
    struct Node *next;
} Node;
typedef struct { Node h; Node *tail; } Queue;

void push(Queue *q, int x) {
    Node *p = malloc(sizeof *p);
    if (!p) exit(EXIT_FAILURE);
    p->x = x;
    p->next = NULL;
    q->tail->next = p;
    q->tail = p;
}

int pop(Queue *q, int *out) {
    Node *p = q->h.next;
    if (!p) return 0;
    *out = p->x;
    q->h.next = p->next;
    if (q->tail == p) q->tail = &q->h;
    free(p);
    return 1;
}

int main(void) {
    Queue q = {0};
    q.tail = &q.h;
    int x;
    push(&q, 7);
    if (pop(&q, &x)) printf("%d ", x);
    push(&q, 8);
    push(&q, 9);
    while (pop(&q, &x)) printf("%d ", x);
    printf("%d\n", q.tail == &q.h);
    return 0;
}
```
{% endraw %}

预期输出

```text
7 8 9 1
```

两种结构的入队、出队都只改常数个位置。循环队列预留固定空间，链队列按元素数分配且每个结点多一个指针。第六章层序遍历会把结点地址当队员，第七章广度优先搜索会把顶点编号当队员。

**自测** M=8，front=6，rear=2，当前元素下标为 6、7、0、1，长度 4，还能入 3 个。出队一次后 front=7，最后一个元素下标仍是 (rear−1+M)%M=1。空队列不能直接套这个式子取尾元素。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-07-expression %}) · [下一篇]({% post_url 2026-12-16-ds-course-09-tree %})
