---
layout: post
title: "数据结构分章精讲｜2.1 顺序表的查找、插入与删除"
date: 2026-12-16 10:03:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "手算地址和移动次数，理解位序、下标、表长与容量的区别。"
keywords: "数据结构, C, 2.1 顺序表的查找、插入与删除"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

对照 10 月 9 日第 3 段实录开头。先看老师写的 L->elem[i+1]。循环变量 i 从 0 开始，第一次真正写入的是 elem[1]。这就解释了为什么第 4 位插入可以直接写到 elem[4]。

## 先画格子，再写循环

|下标|0|1|2|3|4|5|6|
|---|---|---|---|---|---|---|---|
|原表|不用|10|20|30|40|空|空|
|先搬末项|不用|10|20|30|40|40|空|
|写入 21|不用|10|20|30|21|40|空|
|再删第 4 位|不用|10|20|30|40|旧值|空|

课堂程序用 SeqList、elem、len，依次调用 printList、ListInsert(L,4,21)、ListDelete(L,4)。这里把有效容量定为 6。C 数组有从 0 到 MAXSIZE 的七个位置，声明时特意多留一格。若只声明六格又从下标 1 开始，第六个元素就会越界。

设 elem[1] 的地址为 1000，每项 4 字节，第 i 项地址就是 1000+4(i−1)。若题目给的是 elem[0] 的地址 1000，则改为 1000+4i。做题先看已知地址指哪一格。

## 完整程序

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>
#define MAXSIZE 6

typedef struct {
    int elem[MAXSIZE+1];
    int len;
} SeqList;

int main(void){
    void printList(SeqList *L);
    void ListInsert(SeqList *L,int i,int x);
    void ListDelete(SeqList *L,int i);
    int ListFind(SeqList *L,int x);
    SeqList *L;
    L=(SeqList *)malloc(sizeof(SeqList));
    if(L==NULL) return 1;
    L->len=4;
    for(int i=0;i<L->len;i++)
        L->elem[i+1]=(i+1)*10;
    printList(L);
    ListInsert(L,4,21);
    printList(L);
    printf("%d\n",ListFind(L,21));
    ListDelete(L,4);
    printList(L);
    free(L);
    return 0;
}

void printList(SeqList *L){
    for(int i=1;i<=L->len;i++)
        printf("%d ",L->elem[i]);
    printf("\n");
}

void ListInsert(SeqList *L,int i,int x){
    if(i<1 || i>L->len+1 || L->len>=MAXSIZE){
        printf("error\n");
        return;
    }
    for(int j=L->len;j>=i;j--)
        L->elem[j+1]=L->elem[j];
    L->elem[i]=x;
    L->len++;
}

void ListDelete(SeqList *L,int i){
    if(i<1 || i>L->len){
        printf("error\n");
        return;
    }
    for(int j=i;j<L->len;j++)
        L->elem[j]=L->elem[j+1];
    L->len--;
}

int ListFind(SeqList *L,int x){
    for(int i=1;i<=L->len;i++)
        if(L->elem[i]==x) return i;
    return 0;
}
```
{% endraw %}

预期输出

```text
10 20 30 40
10 20 30 21 40
4
10 20 30 40
```

## 跟着 main 读

1. main 开头带分号的函数声明只告诉编译器参数和返回类型。真正执行的是后面的调用，函数体写在 main 后面。
2. L 是指向整张表的指针。申请 sizeof(SeqList) 已包含 elem 数组和 len。malloc 不负责初始化表长，先写 len 再填各格。
3. 把课堂中的随机数换成固定数据，便于反复验算。补充的 ListFind 找到就返回位序，失败返回 0。若值重复，只会返回第一处。
4. 插入从尾向前复制。若把 15 插到第 2 位，依次搬 40、30、20。反着做会在读取 30 前用 20 覆盖它。删除从缺口向后读，最后一次读 elem[len]，所以循环条件是 j 小于 len。
5. printList 只访问 1 到 len。删除后尾部即使有旧值，也不再属于表内元素。free(L) 释放整张表。

## 计算移动次数

插入选空隙，长度为 n 时有 n+1 个合法位置，前提是还有容量。第 i 位插入要移动 n−i+1 个元素，等概率平均为 n/2。删除选已有元素，第 i 位删除移动 n−i 个，等概率平均为 (n−1)/2。两者最坏 O(n)，尾部操作在容量足够时 O(1)，辅助空间 O(1)。

**自测** 空表的第 1 位插入，j 初值为 0，循环不执行，直接写 elem[1]。长度 5 时在第 6 位插入也不搬动。再插一次会因表满失败。试把第 4 位改成第 1 位，手算两次操作各搬 4 项。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-02-cost %}) · [下一篇]({% post_url 2026-12-16-ds-course-04-linked %})
