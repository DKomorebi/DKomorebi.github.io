---
layout: post
title: "数据结构分章精讲｜3.1 堆栈、行编辑与括号匹配"
date: 2026-12-16 10:06:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "用退格和清行演示栈顶变化，手推合法出栈序列与嵌套匹配。"
keywords: "数据结构, C, 3.1 堆栈、行编辑与括号匹配"
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[返回系列目录]({% post_url 2026-12-16-ds-course-00-guide %})

在行编辑练习 correct-sqstack.c 中，LineEdit 的关键是撤销最近一次输入。约定 # 退一个字符，@ 清空当前行。输入 ab#cd@ef#g，最终保留什么？先把纸的右端当成栈顶。

|读到|动作|从底到顶|
|---|---|---|
|a、b|依次压入|ab|
|#|弹出 b|a|
|c、d|依次压入|acd|
|@|清空|空|
|e、f|压入|ef|
|#、g|弹出 f，再压入 g|eg|

## 栈顶到底指哪一格

栈只在同一端插入和删除，所以最后进入的先离开。下面 top 记下一空位，初值 0，满时为容量，栈顶元素在 top−1。若教材把 top 定义为最后一个有效下标，初值改为 −1，满时为容量减一。把两个版本的空表条件和自增顺序混用，就会漏掉第一个格子。

链栈可用单链表首元充当栈顶，入栈做头插，出栈做头删，均为 O(1)。选尾端作栈顶又没有前驱指针时，出栈会退化为线性查找。

{% raw %}
```c
#include <stdio.h>

#define CAP 64
typedef struct { char a[CAP]; int top; } Stack;

int push(Stack *s, char c) {
    if (s->top == CAP) return 0;
    s->a[s->top++] = c;
    return 1;
}

int pop(Stack *s, char *c) {
    if (!s->top) return 0;
    *c = s->a[--s->top];
    return 1;
}

void edit(const char *line) {
    Stack s = {0};
    char old;
    for (int i = 0; line[i]; ++i) {
        char c = line[i];
        if (c == '#') pop(&s, &old);
        else if (c == '@') s.top = 0;
        else if (!push(&s, c)) { puts("overflow"); return; }
    }
    for (int i = 0; i < s.top; ++i) putchar(s.a[i]);
    putchar('\n');
}

int balanced(const char *line) {
    Stack s = {0};
    for (int i = 0; line[i]; ++i) {
        char c = line[i], x;
        if (c == '(' || c == '[') {
            if (!push(&s, c)) return 0;
        } else if (c == ')' || c == ']') {
            if (!pop(&s, &x)) return 0;
            if (x != (c == ')' ? '(' : '[')) return 0;
        }
    }
    return s.top == 0;
}

int main(void) {
    edit("ab#cd@ef#g");
    const char *tests[] = {"([])", "([)]", "]", "(("};
    for (int i = 0; i < 4; ++i) printf("%d", balanced(tests[i]));
    return 0;
}
```
{% endraw %}

预期输出

```text
eg
1000
```

`for (int i = 0; line[i]; ++i)` 逐个检查字符，遇到字符串末尾的 `\0` 就停止。栈内的字符没有专门追加结束符，所以输出时要按 top 计数逐个打印。

## 两种应用共用同一个栈，空栈的含义不同

退格遇到空行可以忽略。匹配右括号时栈空，说明没有可配对的左括号，必须判错。遇到 ([)] 时，前两步依次压入 ( 和 [，第三步读到 )，它必须与最近的 [ 比较，类型不匹配。仅统计左右括号数量无法发现交叉。

扫描完仍有左括号也失败。程序只处理两类括号，假设同时未闭合的括号不超过 64 个，超限会返回失败。实际处理任意长表达式可改用动态栈并区分容量错误。扫描 n 个字符的时间为 O(n)，所需栈容量由最大嵌套深度决定。行编辑输出从底到顶读取，连续 pop 会把正文倒过来。

## 判断出栈次序的通用做法

输入固定 1、2、3、4。目标为 3、1、2、4 时，先压 1、2、3，弹出 3。此时 1 被 2 压着，继续压 4 也没有帮助，因此不可能。

换成 2、4、3、1。先压 1、2 弹 2，再压 3、4 弹 4，余下依次弹 3、1。最高同时保存 1、3、4，最小容量为 3。每次只在栈顶不等于目标时继续压入，若输入耗尽仍不匹配，就能判定失败。

**再练一次** 输入 1、2、3，哪一种排列不可能？只有 3、1、2。要先输出 3 必须先把三个都压入，剩下两个只能先出 2。其余四种以 1 或 2 开头的排列，加上 3、2、1，都能构造。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-05-ring %}) · [下一篇]({% post_url 2026-12-16-ds-course-07-expression %})
