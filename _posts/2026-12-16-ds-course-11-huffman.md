---
layout: post
title: "数据结构分章精讲｜6.2 哈夫曼树、带权路径长度与编码"
date: 2026-12-16 10:11:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "逐轮合并最小权值，用两种算法验算 WPL，并完成一轮编码和译码。"
keywords: "数据结构, C++, 6.2 哈夫曼树、带权路径长度与编码"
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
```cpp
#include <iostream>
#include <queue>
#include <vector>
#include <functional>
#include <string>
using namespace std;
struct Node { int w, l, r; char ch; };
void printCode(const vector<Node>& a, int i, string path) {
    if (a[i].l == -1) {
        cout << a[i].ch << ' ' << path << endl;
        return;
    }
    printCode(a, a[i].l, path + '0');
    printCode(a, a[i].r, path + '1');
}
int main() {
    vector<Node> a = {{5,-1,-1,'A'}, {7,-1,-1,'B'},
                      {10,-1,-1,'C'}, {15,-1,-1,'D'}};
    using Item = pair<int,int>;
    priority_queue<Item, vector<Item>, greater<Item>> q;
    for (int i = 0; i < 4; ++i) q.push({a[i].w, i});
    int cost = 0;
    while (q.size() > 1) {
        auto [x, i] = q.top(); q.pop();
        auto [y, j] = q.top(); q.pop();
        a.push_back({x+y, i, j, '-'});
        cost += x+y;
        q.push({x+y, static_cast<int>(a.size())-1});
    }
    int root = q.top().second;
    cout << cost << endl;
    printCode(a, root, "");
    int p = root;
    for (char bit : string("011010111")) {
        p = bit == '0' ? a[p].l : a[p].r;
        if (a[p].l == -1) { cout << a[p].ch; p = root; }
    }
    if (p != root) cout << " incomplete";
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

## 逐句看最小堆

普通队列按到达先后取人，优先队列按优先级取人。greater 让最小的二元组在顶部，先比权值，平局再比下标。结点数组用下标记录孩子，扩容不会改变已有编号。每次弹两项、加一项，n 个叶子要做 n−1 轮，总结点 2n−1，建树耗时 O(n log n)，存储 O(n)。输出码字另计，本例递归会复制路径。

译码输入假定只含 0 和 1。按叶子分段为 0 / 110 / 10 / 111。若最后少一位，指针停在内部结点，提示编码不完整。只有一种字符时树高一层，理论 WPL 为 0，实际存储可约定每次写 0 或单独记录重复次数。

**练习** 权值 2、3、4、9。先得 5，再取 4 和 5 得 9，最后合并两个 9 得 18。WPL 为 5+9+18=32。只写根的权值 18 漏掉了前两轮的贡献。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-10-traverse %}) · [下一篇]({% post_url 2026-12-16-ds-course-12-graph %})
