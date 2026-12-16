---
layout: post
title: "数据结构分章精讲｜3.1 应用篇｜中缀转后缀与表达式求值"
date: 2026-12-16 10:07:00 +0800
categories:
- 数据结构
category_path: 课程学习/数据结构/分章精讲
description: "把同一条算式做两遍，分别跟踪运算符栈和操作数栈。"
keywords: "数据结构, C, 3.1 应用篇｜中缀转后缀与表达式求值"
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

## 把课堂链栈用到表达式里

11 月 13 日第 1 段约 22:10 和 35:29，代码中的 sqStack 是单个结点类型。注意大小写，前一篇 SqStack 表示整张顺序栈。这里 top 指向固定的头结点，top->next 才是第一个数据结点。判空检查 top->next 是否为 NULL。

假设栈里已有 8，压入 3 时，先把新结点 p 接到原来的 8，再让 top->next 指向 p。弹出时用 p 保存 3，取出数据，让头结点重新指向 8，再释放 p。每次只改表头附近的指针。

实录用 0 结束键盘输入，并在 popStackTop 内打印删除值。表达式中数字 0 也要入栈，所以在这里改成逐个传值，并让出栈返回整数给调用者计算。getTop 和 popStackTop 都要求调用前判空。

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>
#define MAXSIZE 100

typedef struct node{
    int data;
    struct node *next;
}sqStack;

void initStack(sqStack *top){
    top->next=NULL;
}

int isEmpty(sqStack *top){
    return top->next==NULL;
}

void pushStack1(sqStack *top,int x){
    sqStack *p;
    p=(sqStack *)malloc(sizeof(sqStack));
    if(p==NULL) exit(EXIT_FAILURE);
    p->data=x;
    p->next=top->next;
    top->next=p;
}

int getTop(sqStack *top){
    return top->next->data;
}

int popStackTop(sqStack *top){
    sqStack *p;
    int x;
    p=top->next;
    x=p->data;
    top->next=p->next;
    free(p);
    return x;
}

void destroyStack(sqStack *top){
    while(!isEmpty(top)) popStackTop(top);
    free(top);
}

int Precedence(int op)
{
    if (op == '*' || op == '/') return 2;
    if (op == '+' || op == '-') return 1;
    return 0;
}

int Convert(const char *str, char out[])
{
    sqStack *top=(sqStack *)malloc(sizeof(sqStack));
    if(top==NULL) exit(EXIT_FAILURE);
    initStack(top);
    int k = 0, ok = 1;
    for (int i = 0; str[i]; ++i) {
        int c = str[i];
        if (i >= MAXSIZE-1) { ok = 0; break; }
        if ('0' <= c && c <= '9') out[k++] = c;
        else if (c == '(') pushStack1(top, c);
        else if (c == ')') {
            while (!isEmpty(top) && getTop(top) != '(')
                out[k++] = popStackTop(top);
            if (isEmpty(top)) { ok = 0; break; }
            popStackTop(top);
        } else if (Precedence(c)) {
            while (!isEmpty(top) && Precedence(getTop(top)) >= Precedence(c))
                out[k++] = popStackTop(top);
            pushStack1(top, c);
        } else { ok = 0; break; }
    }
    while (ok && !isEmpty(top)) {
        if (getTop(top) == '(') { ok = 0; break; }
        out[k++] = popStackTop(top);
    }
    out[k] = '\0';
    destroyStack(top);
    return ok;
}

int Eval(const char *str, int *result)
{
    sqStack *top=(sqStack *)malloc(sizeof(sqStack));
    if(top==NULL) exit(EXIT_FAILURE);
    initStack(top);
    int ok = 1;
    for (int i = 0; str[i]; ++i) {
        int c = str[i];
        if ('0' <= c && c <= '9') {
            pushStack1(top, c-'0');
            continue;
        }
        if (isEmpty(top)) { ok = 0; break; }
        int b = popStackTop(top);
        if (isEmpty(top)) { ok = 0; break; }
        int a = popStackTop(top);
        if (c == '+') pushStack1(top, a+b);
        else if (c == '-') pushStack1(top, a-b);
        else if (c == '*') pushStack1(top, a*b);
        else if (c == '/' && b != 0) pushStack1(top, a/b);
        else { ok = 0; break; }
    }
    if (!ok || isEmpty(top)) ok = 0;
    else {
        int e = popStackTop(top);
        if (!isEmpty(top)) ok = 0;
        else *result = e;
    }
    destroyStack(top);
    return ok;
}

int main(void)
{
    const char *tests[] = {"8-(3+1)*2","9-3-2","8/(2+2)"};
    char out[MAXSIZE];
    int result;
    for (int i = 0; i < 3; ++i) {
        if (Convert(tests[i], out) && Eval(out, &result))
            printf("%s %d\n", out, result);
        else puts("error");
    }
    return 0;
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

- getTop 只读取栈顶，popStackTop 会摘链并释放结点。Convert 在输出末尾补 `\0`，所以长度上限是 99。Eval 遇到运算符时先弹右操作数，再弹左操作数，每次弹出前都得判空。
- 左括号优先级在这里记作 0，普通运算符不会越过它。遇右括号时单独处理。
- 对 9−3−2，读到第二个减号必须先弹出第一个，否则会算成 9−(3−2)=8。若加入右结合的乘方，等优先级时就要重新判断结合性。
- 输入约定是合法的无空格中缀式，只有一位非负整数和二元四则，除法按整数处理，中间结果在 int 范围内。返回值检查只覆盖部分错误。多位数需要先把连续数字合成一个记号，输出也要用空格分隔。

**复杂度练习** 内层 while 会不会让总时间变成平方阶？每个符号至多入栈一次、出栈一次。把所有轮次的弹出次数加起来仍不超过输入长度。两遍总时间 O(n)，额外空间 O(n)。

**动手** 把 6/(3−1)+2 转成后缀。括号结束先输出减号，遇到加号再输出除号，得到 631−/2+，结果 5。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-06-stack %}) · [下一篇]({% post_url 2026-12-16-ds-course-08-queue %})
