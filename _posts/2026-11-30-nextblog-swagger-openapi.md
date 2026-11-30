---
layout: post
title: NextBlog 接口文档：从 Swagger/OpenAPI 到 Session 与 CSRF 调试
date: 2026-11-30 00:00:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/接口文档与测试
description: NextBlog 接口文档：从 Swagger/OpenAPI 到 Session 与 CSRF 调试，结合NextBlog的真实Session、CSRF、邮箱注册与PostgreSQL代码。
keywords: Swagger, OpenAPI, Jest, Supertest, Express, TypeScript, TypeORM
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

## 1. 这篇交付什么，先看哪份代码

本文为当前 NextBlog 编写一份可导入 Swagger 工具的 **OpenAPI 3.0.3 文档**，覆盖 `server/app.ts` 中全部15个接口操作。它是接口契约，不会修改Express的业务实现，也不代表项目已经自动开放了Swagger UI地址。

先下载 [完整 openapi.json](/assets/downloads/nextblog-api-quality/openapi.json)。文章解释结构与接入；JSON文件给出完整请求、响应、错误和安全定义，不需要你从文章手工拼接。与本文配套的[Jest测试教程]({% post_url 2026-11-30-nextblog-jest-supertest %})负责验证真实行为。

对应源码：`server/app.ts`定义路由与Zod校验；`server/registration.ts`定义发码与注册事务；`server/entities.ts`定义数据映射；`src/components/full-blog.tsx`中的api方法定义前端如何发请求；`next.config.ts`将同源/api转发给Express。

## 2. Swagger、OpenAPI和接口实现有什么区别

OpenAPI是一种描述HTTP接口的格式；Swagger UI是把描述渲染为页面、提供调试按钮的工具。JSON不负责保存文章，不负责鉴权；Express才执行操作。给文档写上“只有管理员”不会自动为没有权限检查的路由增加保护。

这次选择手写规范文件，先逐条对照真实路由，比在不了解请求过程时直接堆注释更容易理解。以后可使用生成工具降低重复，但仍需要检查生成内容与运行时逻辑一致。

## 3. 根节点逐个解释

{% raw %}
```json
{
  "openapi": "3.0.3",
  "info": { "title": "NextBlog API", "version": "2026-11-30" },
  "servers": [{ "url": "http://localhost:3000/api" }],
  "paths": {},
  "components": { "schemas": {}, "securitySchemes": {} }
}
```
{% endraw %}

这是结构示意，不是下载文件的全部内容。openapi是规范版本，info.version是本次接口文档版本，两者不是Express版本。servers的/api是前缀，因此paths写/articles而不是再写/api/articles，避免得到/api/api/articles。

使用3000是为了经过Next同源代理。Swagger UI也应由同一源提供，否则Cookie、Origin和CSRF会让“页面能打开但调试失败”。公开的dink文章页面只用于学习，不应在静态博客里保存你的Cookie或SMTP配置。

## 4. 15个操作逐条对照

| 方法与路径（省略/api） | 输入 | 成功返回 | 身份要求/关键错误 |
| --- | --- | --- | --- |
| GET /health | 无 | 200 {ok:true} | 数据库故障500 |
| GET /auth/session | 浏览器已有Cookie可选 | 200 {user,csrf} | 匿名时user=null，也初始化csrf |
| POST /auth/register/code | email | 200 message/retryAfter | 匿名Session+CSRF；429限流，503邮件失败 |
| POST /auth/register | 昵称、邮箱、两次密码、验证码 | 201 {user,csrf} | 400字段/验证码，409冲突，429限流 |
| POST /auth/login | email/password | 200 {user,csrf} | 401密码错误，429限流 |
| POST /auth/logout | 无JSON体 | 204无内容 | 仍检查Origin/CSRF，不要求一定已登录 |
| GET /articles | q/category/page | 200分页摘要 | 400页码或搜索参数错误 |
| GET /categories | 无 | 200 name/count数组 | 无登录要求 |
| GET /articles/{articleKey} | slug | 200完整文章 | 404不存在 |
| POST /articles | ArticleInput | 201文章 | 普通用户403，匿名401，slug冲突409 |
| PUT /articles/{articleKey} | UUID和表单+version | 200新版本文章 | 管理员；版本过期或文章已删409 |
| DELETE /articles/{articleKey} | UUID | 204 | 管理员；不存在404 |
| GET /articles/{id}/comments | 文章UUID/page | 200分页评论 | 无登录要求，不存在文章当前为空列表 |
| POST /articles/{id}/comments | content | 201评论实体 | 已登录；文章不存在404，限流429 |
| DELETE /comments/{id} | 评论UUID | 204 | 作者或管理员，否则403 |

路径参数要写在parameters，搜索参数in=query，JSON体写requestBody；三个入口不能混为一谈。204不应定义JSON响应体，否则读者会误以为可以调用response.json()。

## 5. 为什么文章路径叫articleKey

Express源码里GET是/articles/:slug，PUT和DELETE是/articles/:id。但OpenAPI不应该同时定义同层级的/articles/{slug}和/articles/{id}：它们只是变量名不同，路径模板相同。

文件把它们统一为/articles/{articleKey}，并在每个operation内单独定义参数：GET为普通slug字符串；PUT/DELETE为UUID。它只统一文档名字，**没有改真实接口语义**。例如读文章用/articles/learning-typeorm，删除用/articles/某个UUID。

## 6. 用POST注册读懂requestBody和schema

Registration是object，required列出六个必填字段，additionalProperties=false对应Zod.strict：多传role会被拒绝。email使用format=email；username长度2..40；password字符长度10..72并在description补充UTF-8最多72字节；verificationCode使用字符串和6位数字正则，防止丢失前导零。

{% raw %}
```json
{
  "email": "reader@example.com",
  "username": "读者",
  "password": "example-password-123",
  "confirmPassword": "example-password-123",
  "verificationCode": "123456"
}
```
{% endraw %}

这是请求形状，示例码不是万能密码。OpenAPI 3.0不能靠这里的普通schema直接表达“两个属性完全相等”或“数据库里的验证码未过期”，所以description写清楚，Express的refine和registration事务负责真正执行。

邮箱还会trim并转小写，正文会trim；这些预处理不是format=email自动完成。文档须说明，而不能只抄类型名。

## 7. 响应为什么要分Article和ArticleSummary

GET列表按每页10篇，只返回id、slug、title、excerpt、category、时间和version，不含content；详情和写入成功则返回正文。把所有接口都写成Article会让调用者误读列表的content。

评论也是两种：GET列表额外查询作者名，返回CommentView带username；POST保存返回Comment实体，不带username。前端发表评论后重新拉列表，正是为了拿到完整展示信息。Schemas使用$ref引用公共结构，避免每条接口手写一遍。

分页结构items是array，total是全部匹配数量，page是当前页码，pageSize固定为10或30。version是并发编辑条件，不是文章阅读次数。PUT必须提交读到的旧version，后台成功后递增；失败409应提醒重新读取，而不是无限重试覆盖。

## 8. Session Cookie和CSRF怎样声明

{% raw %}
```json
{
  "securitySchemes": {
    "sessionCookie": { "type": "apiKey", "in": "cookie", "name": "fieldnotes.sid" },
    "csrf": { "type": "apiKey", "in": "header", "name": "X-CSRF-Token" }
  }
}
```
{% endraw %}

写请求的security是`[{"sessionCookie":[],"csrf":[]}]`。同一个对象里的两项表示同时满足；若拆成两个对象，语义会变成二选一。公开GET用空security数组。这里Cookie可承载匿名Session，并不表示注册前必须已登录；管理员身份要结合操作description及后端requireAdmin判断。

不要改成Bearer/JWT：本项目没有返回JWT。浏览器也不允许普通页面JS随意手写Cookie请求头，Swagger UI的Authorize不能绕过浏览器限制。实际做法是同源打开UI，让GET/session或登录响应设置Cookie，再由浏览器自动携带。[Swagger官方Cookie认证说明](https://swagger.io/docs/specification/v3_0/authentication/cookie-authentication/)介绍了规范定义与浏览器调试限制。

Origin同样由浏览器生成，不应要求用户在UI伪造。APP_ORIGIN必须与页面的协议、主机、端口完全一致。

## 9. 可选：将Swagger UI放进本地Next项目

以下是接入步骤，**本次文章发布没有替你更改生产站点**。在NextBlog根目录安装开发资源：

{% raw %}
```powershell
pnpm add -D swagger-ui-dist
```
{% endraw %}

建立public/api-docs目录，复制该包的swagger-ui.css、swagger-ui-bundle.js；把下载的openapi.json放到public/openapi.json。public文件以站点根路径访问，不需要创建Next路由。

创建public/api-docs/index.html：

{% raw %}
```html
<!doctype html>
<html lang="zh-CN">
<head><meta charset="utf-8"><title>NextBlog API</title>
<link rel="stylesheet" href="./swagger-ui.css"></head>
<body><div id="swagger-ui"></div>
<script src="./swagger-ui-bundle.js"></script>
<script src="./init.js"></script></body>
</html>
```
{% endraw %}

创建同目录init.js：

{% raw %}
```js
SwaggerUIBundle({
  url: '/openapi.json', dom_id: '#swagger-ui', withCredentials: true,
  requestInterceptor: async (request) => {
    const target = new URL(request.url, location.origin);
    if (target.origin !== location.origin || !target.pathname.startsWith('/api/'))
      return request;
    request.credentials = 'same-origin';
    if (!['GET', 'HEAD', 'OPTIONS'].includes(request.method.toUpperCase())) {
      const response = await fetch('/api/auth/session', {credentials:'same-origin',cache:'no-store'});
      if (!response.ok) throw new Error('无法获取Session');
      const session = await response.json();
      request.headers['X-CSRF-Token'] = session.csrf;
    }
    return request;
  }
});
```
{% endraw %}

打开http://localhost:3000/api-docs/index.html。每次写请求前刷新csrf，解决登录/注册后Session轮换导致旧token失效的问题。interceptor只给同源/api附加令牌，避免文档servers误配置时向外部地址泄露。若换了开发端口，同时改APP_ORIGIN及文档servers并重启；浏览器以127.0.0.1打开而servers还是localhost也不算同源。

这段UI接入属于教程方案，本次验证的是完整OpenAPI文件与真实后端Jest示例，没有宣称UI已经挂载并完成浏览器验收。生产是否开放调试台、谁可访问，要由部署策略决定。

## 10. 如何校验以及维护

{% raw %}
```powershell
pnpm add -D @apidevtools/swagger-parser
node -e "require('@apidevtools/swagger-parser').validate('public/openapi.json').then(()=>console.log('OpenAPI valid')).catch(e=>{console.error(e.message);process.exit(1)})"
```
{% endraw %}

校验器能发现引用缺失、结构错误等，但不会自动证明Express实际返回这个结构。新增接口时同时修改路由、schema、错误分支、OpenAPI和测试。本文特别对照了不存在文章的评论GET、POST评论不带username、409版本冲突等容易写错的行为。

本次文档校验结果见文末验证记录。详细框架学习继续看[从零到逐方法总导航]({% post_url 2026-11-24-nextblog-zero-00-guide %})。


## 本次验证记录（2026-11-30）

完整openapi.json已通过 @apidevtools/swagger-parser 13.1.0 校验，包含15个操作。已检查当前Express请求字段、响应形状和权限定义。Swagger UI接入片段属于可选教程方案，未宣称当前生产服务已挂载UI。

## 延伸阅读

想结合本项目理解接口文档在需求设计、前后端联调、测试验收和交接中的作用，可以阅读[为什么要写接口文档？]({% post_url 2026-11-30-nextblog-why-api-documentation %})。
