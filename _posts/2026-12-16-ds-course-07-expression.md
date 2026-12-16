---
layout: post
title: "数据结构分章精讲｜3.1 应用篇｜中缀转后缀与表达式求值"
date: 2026-12-16 10:07:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "把同一条算式做两遍，分别跟踪运算符栈和操作数栈。"
keywords: "数据结构, C++, 3.1 应用篇｜中缀转后缀与表达式求值"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

读 1113-linkstack.c 这类表达式作业时，可以先问“此刻还缺哪个操作数”。看到 8−3 时不能急着减，下一个符号可能是乘号。把暂时不能执行的运算符压栈，就能等到右边的范围确定。

## 为什么后缀表达式不用括号

中缀 (8−3)×2 把符号写在中间，后缀 8 3 − 2 × 把符号放在它负责的两个结果后面。若改成 8−3×2，后缀就变成 8 3 2 × −。每见一个二元运算符，最近形成的两个结果正好位于栈顶。

## 第一遍只安排运算顺序

以 8−(3+1)×2 为例。数字直接输出，左括号入栈，右括号弹到左括号为止并丢弃这一对括号。遇到新运算符时，栈顶优先级更高或相等就先输出栈顶。这里四则运算都按左结合处理。

|当前输入|运算符栈，右边为顶|累计输出|
|---|---|---|
|8|空|8|
|−|−|8|
|(|− (|8|
|3|− (|8 3|
|+|− ( +|8 3|
|1|− ( +|8 3 1|
|)|−|8 3 1 +|
|×|− ×|8 3 1 +|
|2|− ×|8 3 1 + 2|
|结束|空|8 3 1 + 2 × −|

## 第二遍计算数值

先压 8、3、1。加号弹 1 作右数，再弹 3 作左数，把 4 压回，栈变成 [8,4]。压 2 后乘法得到 [8,8]。最后 8−8=0。这个例子最后两数相等，无法测出左右颠倒，另用 9−3−2 验证。

{% raw %}
```cpp
#include <iostream>
#include <stack>
#include <string>
#include <stdexcept>
using namespace std;
int prec(char c) {
    if (c == '+' || c == '-') return 1;
    if (c == '*' || c == '/') return 2;
    return 0;
}
string convert(const string& s) {
    string out;
    stack<char> ops;
    auto emit = [&]() { out += ops.top(); ops.pop(); };
    for (char c : s) {
        if ('0' <= c && c <= '9') out += c;
        else if (c == '(') ops.push(c);
        else if (c == ')') {
            while (!ops.empty() && ops.top() != '(') emit();
            if (ops.empty()) throw invalid_argument("missing (");
            ops.pop();
        } else if (prec(c)) {
            while (!ops.empty() && prec(ops.top()) >= prec(c)) emit();
            ops.push(c);
        } else throw invalid_argument("token");
    }
    while (!ops.empty()) {
        if (ops.top() == '(') throw invalid_argument("missing )");
        emit();
    }
    return out;
}
int eval(const string& s) {
    stack<int> nums;
    for (char c : s) {
        if ('0' <= c && c <= '9') { nums.push(c - '0'); continue; }
        if (nums.size() < 2) throw invalid_argument("operand");
        int b = nums.top(); nums.pop();
        int a = nums.top(); nums.pop();
        if (c == '+') nums.push(a+b);
        else if (c == '-') nums.push(a-b);
        else if (c == '*') nums.push(a*b);
        else if (c == '/' && b != 0) nums.push(a/b);
        else throw invalid_argument("operator or division by zero");
    }
    if (nums.size() != 1) throw invalid_argument("expression");
    return nums.top();
}
int main() {
    for (string s : {"8-(3+1)*2","9-3-2","8/(2+2)"}) {
        string p = convert(s);
        cout << p << ' ' << eval(p) << endl;
    }
}
```
{% endraw %}

预期输出

```text
831+2*- 0
93-2- 4
822+/ 2
```

## 从程序反推容易丢分的地方

- emit 是在函数内部定义的小函数，按引用使用外面的 out 和 ops。C++ 的 pop 只删除，先取 top 才能保留内容。
- 左括号优先级在这里记作 0，普通运算符不会越过它。遇右括号时单独处理。
- 对 9−3−2，读到第二个减号必须先弹出第一个，否则会算成 9−(3−2)=8。若加入右结合的乘方，等优先级时就要重新判断结合性。
- 输入约定是合法的无空格中缀式，只有一位非负整数和二元四则，除法按整数处理，中间结果在 int 范围内。异常检查只覆盖部分错误。多位数需要先把连续数字合成一个记号，输出也要用空格分隔。

**复杂度练习** 内层 while 会不会让总时间变成平方阶？每个符号至多入栈一次、出栈一次。把所有轮次的弹出次数加起来仍不超过输入长度。两遍总时间 O(n)，额外空间 O(n)。

**动手** 把 6/(3−1)+2 转成后缀。括号结束先输出减号，遇到加号再输出除号，得到 631−/2+，结果 5。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-06-stack %}) · [下一篇]({% post_url 2026-12-16-ds-course-08-queue %})
