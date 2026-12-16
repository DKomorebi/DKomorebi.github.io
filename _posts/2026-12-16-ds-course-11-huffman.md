---
layout: post
title: "数据结构分章精讲｜6.2 哈夫曼树、带权路径长度与编码"
date: 2026-12-16 10:11:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "逐轮合并最小权值，用两种算法验算 WPL，并完成一轮编码和译码。"
keywords: "数据结构, C, 6.2 哈夫曼树、带权路径长度与编码"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

一段消息里 A、B、C、D 分别出现 5、7、10、15 次。四个字符若统一用两位二进制表示，需要 37×2=74 位。出现 15 次的 D 如果能少写一位，就省下 15 位。代价是某些低频字符要多写一位。怎样安排才划算？

## 先明确要最小化的量

把字符放在叶子，左边写 0，右边写 1，从根走到叶子得到编码。叶子下面没有别的字符，所以任何一个完整编码都不会成为另一个的前缀。遇到叶子就能输出字符并回到根。若 A 编为 0、B 编为 01，读到 0 时就不能这样立即判断。

路径长按边数计，权值乘以路径长是这个字符对总位数的贡献。所有叶子的贡献相加叫带权路径长度 WPL。根在第 1 层时，路径长比层号少 1。

## 每次都从当前集合中选两个最小的

|轮次|拿走|合成|重新排序后|
|---|---|---|---|
|1|A5、B7|12|10、12、15|
|2|C10、12|22|15、22|
|3|D15、22|37|37|

第二轮必须让新结点 12 也参与比较。若把原来的 10、15 直接配成一对，就错过了更小的 12。

```text
          37
       0 /  \ 1
       D15   22
          0 /  \ 1
          C10   12
             0 /  \ 1
             A5    B7
```

D=0，C=10，A=110，B=111。按叶子算 15×1+10×2+5×3+7×3=71，按合并算 12+22+37=71。每合并一次，两棵子树的每个叶子都增加一层，增加的代价恰好是新权重，因此两种算法相等。这里节省 3 位，只计算正文，没有计入传送码表的开销。

## 为什么可以放心合并

若较重的叶子比轻的更深，交换后总代价不会增加。选一对最深的兄弟叶子，就可以把两个最轻的放在那里。把它们收缩成权值之和的一个叶子，原问题的代价等于缩小后的代价加上这次合并值。反复应用，就得到每次选最小两项的策略。相同权值可以产生不同树，交换左右也会改变码字，但最小代价相同。

{% raw %}
```c
#include <stdio.h>

#define N 4
typedef struct {
    int w, left, right, parent;
    char ch;
} Node;

int smallest(const Node a[], int end, int skip) {
    int best = -1;
    for (int i = 0; i < end; ++i) {
        if (a[i].parent != -1 || i == skip) continue;
        if (best == -1 || a[i].w < a[best].w) best = i;
    }
    return best;
}

void printCode(const Node a[], int i, char path[], int depth) {
    if (a[i].left == -1) {
        path[depth] = '\0';
        printf("%c %s\n", a[i].ch, path);
        return;
    }
    path[depth] = '0';
    printCode(a, a[i].left, path, depth+1);
    path[depth] = '1';
    printCode(a, a[i].right, path, depth+1);
}

int main(void) {
    Node a[2*N-1] = {
        {5,-1,-1,-1,'A'}, {7,-1,-1,-1,'B'},
        {10,-1,-1,-1,'C'}, {15,-1,-1,-1,'D'}
    };
    int cost = 0;
    for (int k = N; k < 2*N-1; ++k) {
        int i = smallest(a, k, -1);
        int j = smallest(a, k, i);
        a[k].w = a[i].w + a[j].w;
        a[k].left = i;
        a[k].right = j;
        a[k].parent = -1;
        a[i].parent = a[j].parent = k;
        cost += a[k].w;
    }
    int root = 2*N-2, p = root;
    char path[N];
    printf("%d\n", cost);
    printCode(a, root, path, 0);
    const char bits[] = "011010111";
    for (int i = 0; bits[i]; ++i) {
        p = bits[i] == '0' ? a[p].left : a[p].right;
        if (a[p].left == -1) {
            putchar(a[p].ch);
            p = root;
        }
    }
    if (p != root) puts(" incomplete");
    return 0;
}
```
{% endraw %}

预期输出

```text
71
D 0
C 10
A 110
B 111
DACB
```

## 用两遍扫描选出两个结点

数组下标 0 到 3 存叶子，4 到 6 依次存新建的父结点。parent 为 −1 表示还可以参加合并。第一遍调用 smallest 找最小权值的下标 i，第二遍把 i 传给 skip，防止重复选中同一个结点。比较时只在严格更小时更新，所以遇到相同权值会先取下标小的结点。

第一轮 i=0、j=1，把权重 12 写进第 4 号格，再把 0 和 1 的 parent 都改成 4。下一轮只剩编号 2、3、4 有资格参加。每合并一次可选结点少一个，n 个叶子要合并 n−1 轮，总结点 2n−1。每轮扫描两遍已有结点，建树时间为 O(n²)，数组空间为 O(n)。

printCode 用 depth 表示已经写入多少位。左边写 0，右边覆盖同一位置写 1，到达叶子就补上字符串结束符。最长路径至多有 n−1 条边，所以 path 留 n 格就够了。输出码字的时间另计。

译码输入假定只含 0 和 1。按叶子分段为 0 / 110 / 10 / 111。若最后少一位，指针停在内部结点，提示编码不完整。只有一种字符时树高一层，理论 WPL 为 0，实际存储可约定每次写 0 或单独记录重复次数。

**练习** 权值 2、3、4、9。先得 5，再取 4 和 5 得 9，最后合并两个 9 得 18。WPL 为 5+9+18=32。只写根的权值 18 漏掉了前两轮的贡献。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-10-traverse %}) · [下一篇]({% post_url 2026-12-16-ds-course-12-graph %})
