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

对照 10 月 16 日第 2 段实录开头和约 26 分 42 秒。先把纸分成两行，上面画链表，下面只写 p、q、s 指向哪个结点。老师的 insertI 用两个指针一起走，insertI2 则只保留前驱。

## 头指针和第一个人

~~~text
head → H → 10 → 20 → 30 → NULL
       q    p
~~~

head 保存头结点 H 的地址。H 不算数据，第一项是 head->next 指向的 10。空表里 H 依然存在，只需要 head->next 为空。实录把 struct node 简写成 lnode，小写 l 是字母。下面用标准 NULL 表示课上定义的 null。

## 建表为什么有两种顺序

输入 10、20、30，头插时每次都把新结点接在 H 后，结果依次为 10、20→10、30→20→10。尾插时让 r 一直指向最后一个，第一轮 r 指 H，结果与输入同序。下面用一组固定数据代替键盘输入。

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>
typedef struct node{
    int data;
    struct node *next;
}lnode;

int main(void){
    void createFromHead(lnode *head);
    void createFromTail(lnode *head);
    void printList(lnode *head);
    void insertI(lnode *head,int i);
    void insertI2(lnode *head,int i);
    void deleteI(lnode *head,int i);
    void reverseList(lnode *head);
    lnode *head;
    head=(lnode *)malloc(sizeof(lnode));
    if(head==NULL) return 1;
    head->next=NULL;
    createFromHead(head);
    printList(head);
    while(head->next) deleteI(head,1);
    createFromTail(head);
    printList(head);
    insertI(head,2);
    printList(head);
    deleteI(head,2);
    insertI2(head,4);
    printList(head);
    reverseList(head);
    printList(head);
    while(head->next) deleteI(head,1);
    free(head);
    return 0;
}

lnode *newNode(int x){
    lnode *s=(lnode *)malloc(sizeof(lnode));
    if(s==NULL) exit(EXIT_FAILURE);
    s->data=x;
    s->next=NULL;
    return s;
}

void createFromHead(lnode *head){
    for(int x=10;x<=30;x+=10){
        lnode *s=newNode(x);
        s->next=head->next;
        head->next=s;
    }
}

void createFromTail(lnode *head){
    lnode *r=head;
    for(int x=10;x<=30;x+=10){
        lnode *s=newNode(x);
        r->next=s;
        r=s;
    }
}

void printList(lnode *head){
    lnode *p=head->next;
    while(p){
        printf("%d ",p->data);
        p=p->next;
    }
    printf("\n");
}

void insertI(lnode *head,int i){
    lnode *p,*q,*s;
    int x=11,k=1;
    if(i<1) return;
    p=head->next;
    q=head;
    while(p && k<i){
        q=p;
        p=p->next;
        k++;
    }
    if(p){
        s=newNode(x);
        s->next=p;
        q->next=s;
    }
}

void insertI2(lnode *head,int i){
    lnode *q=head,*s;
    int k=1,x=11;
    if(i<1) return;
    while(q->next && k<i){
        q=q->next;
        k++;
    }
    if(k==i){
        s=newNode(x);
        s->next=q->next;
        q->next=s;
    }
}

void deleteI(lnode *head,int i){
    lnode *q=head,*p;
    if(i<1) return;
    for(int k=1;q->next && k<i;k++) q=q->next;
    if(q->next){
        p=q->next;
        q->next=p->next;
        free(p);
    }
}

void reverseList(lnode *head){
    lnode *p=head->next,*q;
    head->next=NULL;
    while(p){
        q=p->next;
        p->next=head->next;
        head->next=p;
        p=q;
    }
}
```
{% endraw %}

预期输出

```text
30 20 10
10 20 30
10 11 20 30
10 20 30 11
11 30 20 10
```

## 两种插入的关键差别

|插到第 2 位|k|q|p|
|---|---|---|---|
|出发|1|H|10|
|走一次|2|10|20|
|接入后|2|10|20|

现在 s 指向新申请的 11。先让 s 指向 p，再让 q 指向 s。第一种写法保留实录里的 if(p)，需要原来第 i 项存在。当 i=4 时 p 已为空，无法追加。第二种只看前驱能否找到，这里补上 k==i 的判断，让它能处理空表首插和表尾追加。i=5 时 k 停在 4，拒绝越界。

## 删除、反转和释放

deleteI 先保留被删结点 p，再让 q 绕过它，最后 free(p)。先释放再读 p->next 会访问失效内存。newNode 是为减少重复而抽出的辅助函数。两种建表函数都从空表开始，示例先删净原数据才再次建表。头结点也是 malloc 申请的，所以最后单独 free(head)。

反转可以看成把每个旧结点重新头插。第一次把 10 接到空表，第二次把 20 放到 10 前，旧表剩 30→11。每次必须先用 q 保留后继。只改变指针，无需申请第二批结点。

**自测** 若每次尾插都重新从 head 找最后一个结点，建表总时间为 O(n²)。保留 r 后只要 O(n)。按位插删最坏 O(n)，找到前驱后改链 O(1)。整表反转 O(n)，辅助空间 O(1)。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-03-array %}) · [下一篇]({% post_url 2026-12-16-ds-course-05-ring %})
