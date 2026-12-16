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

## 把课上的 DLR、LDR、LRD 写成函数

12 月 4 日第 2 段演示中序 LDR。D 表示访问当前根，L 和 R 表示完整遍历左、右子树。第 4 段约 11:49 的程序用 bnode 表示结点，data 存字符，lch 和 rch 是两个孩子指针。这里把图里的六个结点直接连接起来，集中练习遍历。

以 inOrder 为例，到 A 时先调左边 B，B 再调 D。D 左孩子为空，返回后输出 D，再走空的右孩子。回到 B 输出 B，接着走 E，最后返回 A 输出 A。函数调用要记住下一步该回到哪一行。把输出移到两次递归之前就是先序，移到最后就是后序。

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>
#define maxsize 30

typedef struct node{
    char data;
    struct node *lch,*rch;
}bnode;
typedef struct{
    bnode *elem[maxsize];
    int front,rear;
}SeQueue;
int depth=0;

int main(void){
    void preOrder(bnode *t);
    void inOrder(bnode *t);
    void postOrder(bnode *t);
    void preOrder2(bnode *t);
    void levelOrder(bnode *t);
    void depthOrder(bnode *t,int h);
    bnode d={'D',NULL,NULL},e={'E',NULL,NULL},f={'F',NULL,NULL};
    bnode b={'B',&d,&e},c={'C',NULL,&f},a={'A',&b,&c};
    bnode *bt=&a;
    preOrder(bt); printf("\n");
    inOrder(bt); printf("\n");
    postOrder(bt); printf("\n");
    preOrder2(bt); printf("\n");
    levelOrder(bt); printf("\n");
    depthOrder(bt,1);
    printf("%d\n",depth);
    return 0;
}

void preOrder(bnode *t){
    if(t!=NULL){
        printf("%c",t->data);
        preOrder(t->lch);
        preOrder(t->rch);
    }
}

void inOrder(bnode *t){
    if(t!=NULL){
        inOrder(t->lch);
        printf("%c",t->data);
        inOrder(t->rch);
    }
}

void postOrder(bnode *t){
    if(t!=NULL){
        postOrder(t->lch);
        postOrder(t->rch);
        printf("%c",t->data);
    }
}

void depthOrder(bnode *t,int h){
    if(t!=NULL){
        if(h>depth) depth=h;
        depthOrder(t->lch,h+1);
        depthOrder(t->rch,h+1);
    }
}

void preOrder2(bnode *t){
    bnode *q=t,*s[30];
    int top=-1;
    while(q!=NULL || top!=-1){
        while(q!=NULL){
            if(top==29) exit(EXIT_FAILURE);
            printf("%c",q->data);
            s[++top]=q;
            q=q->lch;
        }
        q=s[top--];
        q=q->rch;
    }
}

void initQueue(SeQueue *q){
    q->front=q->rear=0;
}

void EnQueue(SeQueue *q,bnode *p){
    if((q->rear+1)%maxsize==q->front) exit(EXIT_FAILURE);
    q->rear=(q->rear+1)%maxsize;
    q->elem[q->rear]=p;
}

bnode *DeQueue(SeQueue *q){
    if(q->front==q->rear) return NULL;
    q->front=(q->front+1)%maxsize;
    return q->elem[q->front];
}

void levelOrder(bnode *t){
    SeQueue Q;
    initQueue(&Q);
    if(t!=NULL) EnQueue(&Q,t);
    while(Q.front!=Q.rear){
        bnode *p=DeQueue(&Q);
        printf("%c",p->data);
        if(p->lch!=NULL) EnQueue(&Q,p->lch);
        if(p->rch!=NULL) EnQueue(&Q,p->rch);
    }
}
```
{% endraw %}

预期输出

```text
ABDECF
DBEACF
DEBFCA
ABDECF
ABCDEF
3
```

## 把递归先序改写成 preOrder2

第一行和第四行应当完全相同。实录中用了指针数组 s[30]，top 从 −1 开始。这里补全循环，用 q 表示即将访问的结点。

|当前动作|栈底到栈顶|已输出|
|---|---|---|
|沿左链一路访问并压栈|A B D|ABD|
|D 没有右孩子，继续弹出 B|A|ABD|
|走 B 的右边 E，访问后入栈|A E|ABDE|
|弹 E，再弹 A，转去右边 C|空|ABDE|
|访问 C，左空，弹 C 转向 F，访问 F|F|ABDECF|

q 为空时，栈里可能还有没处理右子树的祖先。反过来，A 弹出时栈已空，但 q 正要走向 C。故外层循环用“或”。若要改成非递归中序，把打印移到弹出之后、走向右孩子之前即可。

## 层序为什么要保存指针

12 月 4 日第 3 段约 43:19 的入队操作先移动 rear，再保存 p。这里让 DeQueue 返回结点指针，取出后才能沿 lch、rch 找到孩子。队列依次为 [A] → [B,C] → [C,D,E] → [D,E,F] → [E,F] → [F] → 空。队头指针的下标要先加一取余才是待读位置。

depthOrder 从根的第 1 层出发，每深入一层把 h 加一，见到更大层号便更新 depth。空树不更新。若要在同一次运行里测第二棵树，要先将 depth 重置为 0。

每种遍历的时间均为 O(n)。深度优先需要 O(h) 个栈位置，层序所需队列空间为 O(w)，h 为高度，w 为最大层宽。这里数组固定，栈可放 30 个指针，循环队列可放 29 个，超出会终止。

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
