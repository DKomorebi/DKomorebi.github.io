---
layout: post
title: "数据结构分章精讲｜7.1 遍历篇｜DFS、BFS 与最少边数路径"
date: 2026-12-16 10:13:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "逐步追踪递归回退和队列变化，解释访问标记、连通分量与路径还原。"
keywords: "数据结构, C, 7.1 遍历篇｜DFS、BFS 与最少边数路径"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

这是配套自写的遍历练习，按课件 7.3 的主题组织。先写清题设。无向图的邻接表为 A→BC，B→ADE，C→AE，D→B，E→BC，F→空。箭头只表示列出邻居。每行按字母升序，起点 A，一块访问结束后从最小的未访问顶点重新开始。

## 深度优先 DFS 怎样回头

像走迷宫一样，先沿一条路走到底。进入顶点就涂色，只递归进入还没有颜色的邻居。递归调用保留了上一个路口和查到哪个邻居，因此返回后可以接着查。

1. 访问 A，选 B。B 先看到 A，跳过，再进入 D。
2. D 只有来路 B，返回 B。B 还有 E 没有试，进入 E。
3. E 跳过 B，进入 C。C 的邻居 A、E 都见过，依次退回 E、B、A。
4. A 接下来检查 C，它已经从 E 被访问过。外层循环最后发现孤立点 F，单独访问。

第一次到达的次序是 ABDECF。回退时不能再写一次。发现新顶点的边为 AB、BD、BE、EC，AC 没有成为树边。两个连通分量合计有 6−2=4 条森林边。

## 广度优先 BFS 怎样分层

|取出|新发现|出队处理完的队列|新距离|
|---|---|---|---|
|初始化|A|A|0|
|A|B、C|B C|1、1|
|B|D、E|C D E|2、2|
|C|无|D E|E 已经入队|
|D|无|E|无|
|E|无|空|无|

A 的搜索到此结束，F 不可达。完整遍历还要单独访问 F。**入队时立即标记**，否则 C 处理时 E 还没出队，可能再把 E 放进去。

{% raw %}
```c
#include <stdio.h>

#define N 6
/* 每行以 -1 结束，顶点编号从 0 开始 */
const int g[N][4] = {
    {1,2,-1}, {0,3,4,-1}, {0,4,-1},
    {1,-1}, {1,2,-1}, {-1}
};
int seen[N] = {0}, dist[N], parent[N];

void dfs(int u) {
    seen[u] = 1;
    putchar('A'+u);
    for (int i = 0; g[u][i] != -1; ++i) {
        int v = g[u][i];
        if (!seen[v]) dfs(v);
    }
}

void bfs(int start) {
    int q[N], front = -1, rear = -1;
    for (int i = 0; i < N; ++i) dist[i] = parent[i] = -1;
    dist[start] = 0;
    q[++rear] = start;
    while (front < rear) {
        int u = q[++front];
        putchar('A'+u);
        for (int i = 0; g[u][i] != -1; ++i) {
            int v = g[u][i];
            if (dist[v] != -1) continue;
            dist[v] = dist[u] + 1;
            parent[v] = u;
            q[++rear] = v;
        }
    }
}

int main(void) {
    int components = 0;
    for (int u = 0; u < N; ++u) {
        if (!seen[u]) {
            ++components;
            dfs(u);
        }
    }
    printf(" %d\n", components);
    bfs(0);
    putchar('\n');
    for (int i = 0; i < N; ++i) printf("%d ", dist[i]);
    putchar('\n');
    int goal = 4, path[N], len = 0;
    if (dist[goal] == -1) { puts("unreachable"); return 0; }
    for (int p = goal; p != -1; p = parent[p]) path[len++] = p;
    while (len) putchar('A'+path[--len]);
    return 0;
}
```
{% endraw %}

预期输出

```text
ABDECF 2
ABCDE
0 1 1 2 2 -1
ABE
```

每行邻居用 −1 结束，编号 0 留给 A。这里最多有三个邻居，故每行留四格。换图时要为最长一行和结束标记留足空间。这里沿用第三章普通顺序队列，front 和 rear 初值均为 −1。`q[++rear]` 先前进再写，`q[++front]` 先前进再读，每个顶点最多入队一次，N 格就够。最后把从终点往回找到的编号依次放入 path，再从尾到头打印。

## 为什么程序第二行没有 F

第一行做全图 DFS，外层每次启动新搜索就数出一个无向连通分量。第二行只问从 A 能走到哪里。若继续拿 F 当新起点并把它的距离设成 0，原来“距 A 多远”的含义就变了。做全图 BFS 时可以另用访问数组，或先保存单源结果。

BFS 按距离从小到大取出顶点。若第一次发现 E 时距离为 2，却有更短的路，那么 E 应该在处理 A 时已被发现，矛盾。parent 只记第一次发现 E 的 B，沿 E、B、A 回去再反转就得到 ABE。ACE 也是最短路，改变邻居顺序会改变选中的路线。边权不同时，边数最少不保证费用最低。

## 复杂度与练习

完整遍历邻接表时每个顶点展开一次，无向边检查两次，时间 O(V+E)。改用矩阵则每个顶点扫一行，时间 O(V²)。访问数组、递归栈或队列最坏都需要 O(V) 辅助空间。链形大图递归可能过深，可以显式存储待处理的顶点和邻居进度。

**把每行倒序再做一遍。** DFS 从 A 到 C、E、B、D，最后 F，得到 ACEBDF。BFS 先排 C、B，再由 C 发现 E，B 发现 D，从 A 得 ACBED，E 的父亲改为 C，距离仍为 2。题目若指定头插法建立邻接表，实际顺序可能与边的输入顺序相反。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-12-graph %}) · [下一篇]({% post_url 2026-12-16-ds-course-14-practice %})
