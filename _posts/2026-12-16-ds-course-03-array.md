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

从顺序表通讯录作业中的 SeqListFind、SeqListInsert、SeqListDelete 出发，先把一整条联系人记录简化成整数编号。这样每次搬动哪个元素都能在纸上画出来。

## 先在纸上画六个格子

|下标|0|1|2|3|4|5|
|---|---|---|---|---|---|---|
|内容|10|20|30|40|空|空|
|位序|1|2|3|4|无|无|

容量 6，表长 n=4，只有前 n 个格子属于逻辑表。若首地址是 1000，每个元素占 4 字节，第 i 个元素的起始地址为 1000+4(i−1)。第 3 个是 1008。直接算出地址只需常数步，但按值查找无序表仍要逐个比较。

**插入选空隙，删除选元素。** 四个元素周围有五个空隙，所以插入位序为 1 到 n+1，还要确认有容量。删除只允许 1 到 n。空表唯一可插位置就是 1。

## 在第 2 位插入 15

目标下标 k=1。先把 40 移到空格，再搬 30、20。表中暂时出现重复值很正常。

```text
下标       0   1   2   3   4
原表      10  20  30  40   _
a[4]=a[3] 10  20  30  40  40
a[3]=a[2] 10  20  30  30  40
a[2]=a[1] 10  20  20  30  40
写入      10  15  20  30  40
```

如果第一步直接把 20 复制到下标 2，原来的 30 就消失了。所以右移从尾部开始，左移从缺口开始。判断方向时，先看看写入位置有没有尚未读出的原数据。

{% raw %}
```c
#include <stdio.h>

#define CAP 6
typedef struct {
    int a[CAP];
    int n;
} List;

int find(const List *l, int x) {
    for (int i = 0; i < l->n; ++i)
        if (l->a[i] == x) return i + 1;
    return 0;
}

int insert(List *l, int pos, int x) {
    if (l->n == CAP || pos < 1 || pos > l->n + 1) return 0;
    int k = pos - 1;
    for (int j = l->n; j > k; --j) l->a[j] = l->a[j-1];
    l->a[k] = x;
    ++l->n;
    return 1;
}

int erase(List *l, int pos, int *old) {
    if (pos < 1 || pos > l->n || !old) return 0;
    int k = pos - 1;
    *old = l->a[k];
    for (int j = k; j + 1 < l->n; ++j) l->a[j] = l->a[j+1];
    --l->n;
    return 1;
}

int main(void) {
    List l = {0};
    for (int x = 10; x <= 40; x += 10) insert(&l, l.n+1, x);
    insert(&l, 2, 15);
    int old = 0;
    erase(&l, 3, &old);
    int pos = find(&l, 30);
    int ok = insert(&l, 0, 5);
    printf("%d %d %d\n", old, pos, ok);
    for (int i = 0; i < l.n; ++i) printf("%d ", l.a[i]);
    return 0;
}
```
{% endraw %}

预期输出

```text
20 3 0
10 15 30 40
```

## 对照运行过程

insert 从 j=n 开始，因为下标 n 恰好是第一个备用位置。若在末尾插入，k=n，循环一次也不执行。erase 先把被删的 20 交给 old，再把 30、40 前移。条件 j+1 小于 n 保证右邻居存在。末尾可能还存着 40，遍历只到新表长就不会多读。调用 `erase(&l, 3, &old)` 时传入两个地址，一个让函数更新表长，另一个让函数把删掉的编号写回 old。

## 测验里怎样算平均移动次数

原长 n，在第 i 位插入需移动 n−i+1 个旧元素。所有空隙等可能，次数从 n 到 0，平均 n/2。删除第 i 位移动 n−i 个，位置等可能时平均 (n−1)/2。两者最坏 O(n)，表未满时尾插和删尾 O(1)，固定数组原地移动只需 O(1) 辅助空间。

**练习** 长度 5，容量 6，在第 6 位连续插两次会怎样？第一次不搬移，长度变成 6。第二次虽然位序合法，但表满，返回失败。再删第 1 位要移动 5 个元素。若改成动态扩容，扩容时还要把旧元素复制或移动到新空间，不能把每次尾插都算作常数时间。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-02-cost %}) · [下一篇]({% post_url 2026-12-16-ds-course-04-linked %})
