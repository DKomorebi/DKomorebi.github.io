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

栈只在同一端插入和删除，所以最后进入的先离开。对照 11 月 13 日第 1 段实录开头，SqStack 的两个成员为 elem[MAXSIZE] 和 top，MAXSIZE 为 6。top 表示当前栈顶元素的下标，空栈为 −1，满栈为 5。元素个数始终是 top+1。申请一次 sizeof(SqStack) 就已经有了六格空间。

|动作|操作前 top|访问的格子|操作后 top|
|---|---|---|---|
|压入 7|−1|先加到 0，写 elem[0]|0|
|压入 9|0|先加到 1，写 elem[1]|1|
|弹出|1|先读 elem[1] 得 9|0|
|弹出|0|先读 elem[0] 得 7|−1|

把先后顺序记反，第一次入栈就会写到 elem[−1]。到第六个元素时 top 为 5，所以判满不能等到 6。

## 先做进制转换，再看行编辑

沿用实录中的函数名 convention 和带参数的 pushStack1。这里用固定的 13 演示十进制转二进制。13 除以 2 商 6 余 1，6 除以 2 商 3 余 0，3 除以 2 商 1 余 1，1 除以 2 商 0 余 1。余数按 1、0、1、1 压入，弹出得到 1101。用 do 循环能让输入 0 时也压入一次。六格只够转换 0 到 63，若改大数字应先扩大容量。

课堂还声明了从输入读取数据的 pushStack。为了便于核对输出，下面用 pushStack1 逐个传值。popStack 把取出的数字打印出来，后面两个应用只需丢弃字符，所以直接减 top。

链栈可用单链表首元充当栈顶，入栈做头插，出栈做头删，均为 O(1)。选尾端作栈顶又没有前驱指针时，出栈会退化为线性查找。

{% raw %}
```c
#include <stdio.h>
#include <stdlib.h>
#define MAXSIZE 6

typedef struct{
    int elem[MAXSIZE];
    int top;
}SqStack;

int main(void){
    void initStack(SqStack *s);
    void pushStack1(SqStack *s,int x);
    void popStack(SqStack *s);
    void convention(SqStack *s);
    void LineEdit(SqStack *s,const char *line);
    int Match(SqStack *s,const char *line);
    SqStack *s;
    s=(SqStack *)malloc(sizeof(SqStack));
    if(s==NULL) return 1;
    initStack(s);
    convention(s);
    LineEdit(s,"ab#cd@ef#g");
    const char *test[]={"([])","([)]","]","(("};
    for(int i=0;i<4;i++) printf("%d",Match(s,test[i]));
    free(s);
    return 0;
}

void initStack(SqStack *s){
    s->top=-1;
}

void pushStack1(SqStack *s,int x){
    if(s->top<MAXSIZE-1){
        s->top++;
        s->elem[s->top]=x;
    }else printf("error\n");
}

void popStack(SqStack *s){
    if(s->top!=-1){
        printf("%d",s->elem[s->top]);
        s->top--;
    }else printf("error\n");
}

void convention(SqStack *s){
    int n=13;
    do{
        pushStack1(s,n%2);
        n=n/2;
    }while(n>0);
    while(s->top!=-1) popStack(s);
    printf("\n");
}

void LineEdit(SqStack *s,const char *line){
    initStack(s);
    for(int i=0;line[i];i++){
        int x=line[i];
        if(x=='#'){
            if(s->top!=-1) s->top--;
        }else if(x=='@') initStack(s);
        else if(s->top==MAXSIZE-1){ puts("overflow"); return; }
        else pushStack1(s,x);
    }
    for(int i=0;i<=s->top;i++) putchar(s->elem[i]);
    printf("\n");
}

int Match(SqStack *s,const char *line){
    initStack(s);
    for(int i=0;line[i];i++){
        int c=line[i];
        if(c=='(' || c=='['){
            if(s->top==MAXSIZE-1) return 0;
            pushStack1(s,c);
        }else if(c==')' || c==']'){
            if(s->top==-1) return 0;
            if(s->elem[s->top]!=(c==')'?'(':'[')) return 0;
            s->top--;
        }
    }
    return s->top==-1;
}
```
{% endraw %}

预期输出

```text
1101
eg
1000
```

`for(int i=0;line[i];i++)` 逐个检查字符，遇到字符串末尾的 `\0` 就停止。栈内的字符没有专门追加结束符，所以输出时要从 0 打印到 top，包含 top。

## 两种应用共用同一个栈，空栈的含义不同

退格遇到空行可以忽略。匹配右括号时栈空，说明没有可配对的左括号，必须判错。遇到 ([)] 时，前两步依次压入 ( 和 [，第三步读到 )，它必须与最近的 [ 比较，类型不匹配。仅统计左右括号数量无法发现交叉。

扫描完仍有左括号也失败。程序只处理两类括号，假设同时未闭合的括号不超过 6 个，超限会返回失败。实际处理任意长表达式可改用动态栈并区分容量错误。扫描 n 个字符的时间为 O(n)，所需栈容量由最大嵌套深度决定。行编辑输出从底到顶读取，连续弹栈会把正文倒过来。

## 判断出栈次序的通用做法

输入固定 1、2、3、4。目标为 3、1、2、4 时，先压 1、2、3，弹出 3。此时 1 被 2 压着，继续压 4 也没有帮助，因此不可能。

换成 2、4、3、1。先压 1、2 弹 2，再压 3、4 弹 4，余下依次弹 3、1。最高同时保存 1、3、4，最小容量为 3。每次只在栈顶不等于目标时继续压入，若输入耗尽仍不匹配，就能判定失败。

**再练一次** 输入 1、2、3，哪一种排列不可能？只有 3、1、2。要先输出 3 必须先把三个都压入，剩下两个只能先出 2。其余四种以 1 或 2 开头的排列，加上 3、2、1，都能构造。

---

[系列目录]({% post_url 2026-12-16-ds-course-00-guide %}) · [上一篇]({% post_url 2026-12-16-ds-course-05-ring %}) · [下一篇]({% post_url 2026-12-16-ds-course-07-expression %})
