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

先看 11 月 20 日第 2 段实录里的普通顺序队列，再看同段约 26:47 的循环队列。两个程序都把 front 放在队头元素的前一个位置，rear 放在最后一个有效元素上。所以入队先移动 rear 再写，出队先移动 front 再读。两个下标相等表示队空。

## 普通顺序队列从 −1 起步

假设数组下标为 0 到 4。开始 front=rear=−1。10 入队时 rear 变为 0，写入 elem[0]。等到 50 也入队，rear=4。第一次出队时 front 从 −1 增到 0，读出 10。第二次出队读出 20。

下面把课堂的键盘输入替换成以 0 结尾的固定数组，保留 EnQueue 反复读取直到 x 为 0 的流程。若要改回键盘，在循环前和每次成功入队后分别用 `if(scanf("%d",&x)!=1) return;` 取下一个数。此时 0 是结束标志，不进入队列。

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>
#define MAXSIZE 5

typedef struct{
    int elem[MAXSIZE];
    int front,rear;
}SeQueue;

int main(void){
    void initQueue(SeQueue *q);
    void EnQueue(SeQueue *q);
    void DeQueue(SeQueue *q);
    SeQueue *q=(SeQueue *)malloc(sizeof(SeQueue));
    if(q==NULL) return 1;
    initQueue(q);
    EnQueue(q);
    DeQueue(q);
    DeQueue(q);
    printf("%d %d\n",q->front,q->rear);
    free(q);
    return 0;
}

void initQueue(SeQueue *q){
    q->rear=-1;
    q->front=-1;
}

void EnQueue(SeQueue *q){
    int input[]={10,20,30,40,50,0};
    int i=0,x=input[i];
    while(x!=0){
        if(q->rear<MAXSIZE-1){
            q->rear++;
            q->elem[q->rear]=x;
            x=input[++i];
        }else{
            printf("error\n");
            break;
        }
    }
}

void DeQueue(SeQueue *q){
    if(q->front!=q->rear){
        q->front++;
        printf("%d\n",q->elem[q->front]);
    }else printf("error\n");
}
```
{% endraw %}

预期输出

```text
10
20
1 4
```

此时只剩 30、40、50，前两格已经腾空，rear 却到达上限。再插入会报满，这叫假溢出。可以把元素向前搬，但一次搬移可能要 O(n)。循环队列允许队尾从最后一格绕回 0。

## 循环队列从 0 起步

沿用 12 月 4 日第 3 段约 43:19 层序遍历示例的初始化方式，front=rear=0。第一次入队写下标 1。不要把普通队列的 −1 带进这段代码，否则绕回后无法正常和 −1 比较。

|操作|front|rear|从队头到队尾的下标|逻辑队列|
|---|---|---|---|---|
|初始化|0|0|无|空|
|入 A B C D|0|4|1、2、3、4|ABCD|
|出两次|2|4|3、4|CD|
|入 E|2|0|3、4、0|CDE|
|入 F|2|1|3、4、0、1|CDEF|
|尝试入 G|2|1|3、4、0、1|仍为 CDEF|

物理数组是 E、F、旧 B、C、D。下标 2 是 front，不能直接读它，下一次出队先走到 3。这里额外留一格区分空和满。若再写 G，rear 会追上 front，所以要在移动前拒绝。

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>
#define MAXSIZE 5

typedef struct{
    int elem[MAXSIZE];
    int front,rear;
}SeQueue;

int main(void){
    void initQueue(SeQueue *q);
    int EnQueue(SeQueue *q,int x);
    int DeQueue(SeQueue *q);
    SeQueue *q;
    q=(SeQueue *)malloc(sizeof(SeQueue));
    if(q==NULL) return 1;
    initQueue(q);
    for(int x='A';x<='D';x++) EnQueue(q,x);
    DeQueue(q);
    DeQueue(q);
    EnQueue(q,'E');
    EnQueue(q,'F');
    int ok=EnQueue(q,'G');
    int len=(q->rear-q->front+MAXSIZE)%MAXSIZE;
    printf("%d %d %d %d\n",q->front,q->rear,len,ok);
    while(q->front!=q->rear) printf("%c",DeQueue(q));
    free(q);
    return 0;
}

void initQueue(SeQueue *q){
    q->front=0;
    q->rear=0;
}

int EnQueue(SeQueue *q,int x){
    if((q->rear+1)%MAXSIZE==q->front) return 0;
    q->rear=(q->rear+1)%MAXSIZE;
    q->elem[q->rear]=x;
    return 1;
}

int DeQueue(SeQueue *q){
    if(q->front==q->rear) return -1;
    q->front=(q->front+1)%MAXSIZE;
    return q->elem[q->front];
}
```
{% endraw %}

预期输出

```text
2 1 4 0
CDEF
```

为便于验证，EnQueue 返回是否成功，DeQueue 在空队时返回 −1，本题数据是字符，不会和 −1 冲突。若要存任意整数，可让函数返回成功标志，用额外的指针参数带出数据。

## 自己推公式

从 front 走到 rear，每走一步正好越过一名队员。不绕回时走 rear−front 步，绕回时走 M−front+rear 步。合起来是 (rear−front+M)%M。队满时长度为 M−1，等价于 (rear+1)%M 等于 front。两种队列入队和出队都是 O(1)。

## 补充练习 · 换成链队列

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


**自测** M=8，front=6，rear=2。元素下标依次为 7、0、1、2，长度 4，还能入 3 个。出一次后 front=7，新的队头下标为 0，尾元素仍在 2。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-07-expression %}) · [下一篇]({% post_url 2026-12-16-ds-course-09-tree %})
