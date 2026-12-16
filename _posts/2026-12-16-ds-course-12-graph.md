---
layout: post
title: "数据结构分章精讲｜7.1 图的基本概念、邻接矩阵和邻接表"
date: 2026-12-16 10:12:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "用六个顶点画无向图，从边表生成两种存储，检查度数和孤立点。"
keywords: "数据结构, C, 7.1 图的基本概念、邻接矩阵和邻接表"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

从 A 到 E 有两条路，一条经过 B，一条经过 C。若把 E 当成两个人分别挂到 B、C 下面，就改变了问题。图可以让两条边到达同一个顶点。下一篇会用同一幅图做两种搜索。

```text
      A             F
     / \
    B   C
   / \ /
  D   E
```

顶点集合 V={A,B,C,D,E,F}，无向边集合 E 为 AB、AC、BD、BE、CE。这里字母 E 既用作一个顶点的名字，也常表示边集，读公式时看上下文。顶点数 6，边数 5。F 没有任何边，但依然是顶点。

## 把常见术语放回图上

- A 和 B 相邻。A、B、E 是一条路径，长度为 2 条边。若每条边附带路程，路径总权值要把边权相加。
- A→B→E→C→A 回到了起点，形成环。无向边允许沿两个方向走。有向边 A→B 则不能推出 B→A。
- 任意两点间都有路径的无向图叫连通图。这里有两个极大连通部分，即 {A,B,C,D,E} 和 {F}。有向图要求任意两点互相可达时称强连通。
- n−1 条边并不能单独证明是树。本图恰有 5 条边，却既有环又不连通。无向简单图有 n−1 条边且连通才可据此判为树。

## 两种记法

矩阵行代表出发点，列代表到达点。简单无权图用 1 表示边，0 表示无边。无向图沿主对角线对称。邻接表只列出每行出现 1 的列号。

```text
    A B C D E F      邻接表
A   0 1 1 0 0 0      B C
B   1 0 0 1 1 0      A D E
C   1 0 0 0 1 0      A E
D   0 1 0 0 0 0      B
E   0 1 1 0 0 0      B C
F   0 0 0 0 0 0      空
```

B 的度为 3。各度相加 2+3+2+1+2+0=10，每条无向边被两端各数一次。若只存有向弧，矩阵行和为出度，列和为入度，各自加总都等于弧数。带权图允许零权边时，请用独立标志或特殊哨兵表示无边。

{% raw %}
```c
#include <stdio.h>

#define N 6
#define M 5
typedef struct { int v, next; } Edge;
Edge edges[2*M];
int head[N], used = 0;

void add(int u, int v) {
    edges[used].v = v;
    edges[used].next = head[u];
    head[u] = used++;
}

int main(void) {
    int input[M][2] = {{0,1},{0,2},{1,3},{1,4},{2,4}};
    int mat[N][N] = {0};
    for (int i = 0; i < N; ++i) head[i] = -1;
    for (int i = M-1; i >= 0; --i) {
        int u = input[i][0], v = input[i][1];
        mat[u][v] = mat[v][u] = 1;
        add(u, v);
        add(v, u);
    }
    int sum = 0;
    for (int u = 0; u < N; ++u) {
        printf("%c ", 'A'+u);
        for (int v = 0; v < N; ++v) printf("%d", mat[u][v]);
        int degree = 0;
        for (int i = head[u]; i != -1; i = edges[i].next) ++degree;
        printf(" %d\n", degree);
        sum += degree;
    }
    printf("%d\n", sum / 2);
    return 0;
}
```
{% endraw %}

预期输出

```text
A 011000 2
B 100110 3
C 100010 2
D 010000 1
E 011000 2
F 000000 0
5
```

`head[u]` 存第一条邻接记录的数组下标，−1 代表链尾。add 先把旧表头存入新记录的 next，再更新表头。每条无向边要调用两次 add，所以准备 2M 格。头插会反转顺序，本例倒着读取边，让邻居按表中顺序出现。

程序输入假定没有自环和重复边。若重复读入 AB，矩阵同一格仍为 1，邻接表却会追加一次，两个结构就不一致。建图前先问清楚题目是否允许重边。顶点数量也要单独指定，否则只从边端点推断会漏掉 F。

## 什么时候选哪一个

|操作|矩阵|本例未建额外索引的邻接表|
|---|---|---|
|存储空间|Θ(V²)|Θ(V+E)|
|查 u 与 v 是否相邻|O(1)|最坏扫描 u 的邻居|
|枚举 u 的邻居|扫描 V 格|只读实际邻居|
|无向边占用|两个对称位置|两条邻接记录|

这里 V、E 在复杂度里表示数量。若有 1000 个点、1200 条无向边，矩阵有一百万个单元，邻接表只有 2400 条邻接记录和 1000 个表头。单元和记录的字节大小不一定相同。

**练习** 6 个点的无自环简单图最多几条边？无向图每对只取一次，6×5/2=15。有向图区分首尾，最多 6×5=30。若把本例的边全部按书写顺序改成有向弧，E 的入度为 2，出度为 0，从 E 已不能沿原路回到 A。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-11-huffman %}) · [下一篇]({% post_url 2026-12-16-ds-course-13-search %})
