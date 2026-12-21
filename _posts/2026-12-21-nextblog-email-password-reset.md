---
layout: post
title: "NextBlog 实战：忘记密码后，怎样通过邮箱重置并让旧设备退出？"
date: 2026-12-21 16:00:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/项目汇报与详设
description: "从登录页的忘记密码入口开始，逐步读懂邮件验证码、手动 SQL、事务、并发验证和 sessionVersion，附两台设备的验收方法。"
keywords: NextBlog, 忘记密码, 邮箱验证, Session, PostgreSQL, Express, TypeORM
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

接着[上一篇关于复制 Cookie 的讨论](/2026/12/21/nextblog-session-and-sql-safety/)，想一个很实际的问题。我在公司的电脑上登录了博客，回家后忘了密码，在手机上通过邮箱设了新密码。第二天，公司的电脑还能直接发文章吗？

**这次修改后，旧登录不能再通过后续请求的身份检查。** 如果电脑上的页面一直没刷新，头像可能还在。等它重新查询身份或提交修改时，服务器会要求重新登录。只申请验证码不会让任何设备退出，必须完成重置才会撤销登录。

本文对应 [NextBlog 提交 9cee492](https://github.com/DKomorebi/NextBlog/commit/9cee492db1adfebf2a1f9ce08e78084bd377ca92)。可以打开提交查看每个文件具体增加、删除了哪些行。

## 一、先以读者身份走一遍

1. 从登录页点“忘记密码？”，来到 `/forgot-password`。
2. 填写注册时的邮箱，点击“发送验证码”。这个按钮只检查邮箱，其他字段可以稍后填写。
3. 在收件箱里找标题为“滴墨 · 重置密码验证码”的邮件。输入六位数字，开头的零也要保留。注册验证码不能用来改密码。
4. 输入两遍新密码，点击“确认重置密码”。密码至少 10 个字符，按 UTF-8 编码后最多 72 字节。
5. 成功后点“去登录”，用新密码重新登录。若最初是从博客文章的留言区进入登录页，站内返回目标会继续保留。

没有收到邮件时，先检查邮箱拼写、垃圾邮件和邮件标题。页面提示“若邮箱已注册”代表请求已受理，并不证明邮件已送达。重新发送后请用最新有效的一批验证码。

## 二、先看数据库，为什么这次多了一张表和一个字段

在已具备 `users`、`sessions` 和 `registration_codes` 的项目数据库上，可以直接打开 [server/password-reset.sql](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/server/password-reset.sql)，在数据库工具里执行以下两句。本地开发库已经应用，其他环境部署前也要更新表结构。

```sql
ALTER TABLE users ADD COLUMN IF NOT EXISTS "sessionVersion" integer NOT NULL DEFAULT 0;
CREATE TABLE IF NOT EXISTS password_reset_codes (LIKE registration_codes INCLUDING ALL);
```

第一句给每个账号增加一个登录版本号。默认值是 0，旧用户无需重新注册。双引号要保留，PostgreSQL 会把没有引号的标识符转成小写，而实体中使用的是驼峰字段名。

第二句按注册验证码表的结构创建一张空表。它会带上现有字段定义、默认值与索引等，**不会复制注册验证码数据**。两张表以后各自维护，修改注册表的定义也不会自动同步到重置表。

| 字段 | 何时用到 |
| --- | --- |
| email | 每个邮箱在重置表中有自己的一条当前记录 |
| nonce | 区分不同批次，防止慢到的旧邮件回调覆盖新记录 |
| digest | 保存验证码摘要，验证时重新计算并比较 |
| expires_at | 判断这次验证码是否过期 |
| attempts | 保存当前批次输错的次数 |
| sent_at | 判断距离上次发送是否满 60 秒 |
| window_at、sends | 记录当前一小时发送窗口及已占用次数 |

这里不直接共用原来的记录。假如注册请求和重置请求都按邮箱覆盖同一行，点一次注册页的发送按钮就可能使正在使用的重置码失效。现在两类用途各有一张表，计算摘要时也会加上用途标记。

项目还有一条自动初始化路径。[数据库配置](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/server/db.ts)注册了[新的迁移类](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/server/password-reset-migration.ts)，它直接读取同一份 SQL。使用项目迁移管理的环境在仓库根目录运行 `pnpm db:migrate` 即可。手动维护旧库时只执行上面的增量脚本，不要在没有核对迁移历史的情况下让初始化脚本重建已有表。

可以执行下面的只读查询确认结果，不需要查看任何人的验证码和会话内容。

```sql
SELECT column_name, data_type, column_default
FROM information_schema.columns
WHERE table_schema = current_schema()
  AND table_name = 'users' AND column_name = 'sessionVersion';

SELECT to_regclass('password_reset_codes');
```

第一条应查到一个整数列，默认值为 0。第二条应返回表名。只传新代码却没有更新数据库，连普通登录查询也可能因为缺少版本字段而失败。

## 三、前端从哪个方法开始读

[新页面](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/src/app/forgot-password/page.tsx)只负责选择表单模式。真正要读的是 [AuthForm](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/src/components/full-blog.tsx#L525-L790)。它原来负责登录和注册，现在有第三种用法。

```tsx
<AuthForm />
<AuthForm register />
<AuthForm reset />
```

上面依次对应登录、注册和重置，分别用在三个路由中。组件里 `verify = register || reset` 决定是否需要确认密码、显示邮件验证码和运行倒计时。昵称只有注册时才需要。中日文按钮与说明在 [i18n.ts](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/src/lib/i18n.ts) 中维护。

### 点“发送验证码”触发 sendCode

这个按钮的 `type="button"` 让它只触发点击事件，不会顺带提交整张表单。`formRef` 找到邮箱输入框，`reportValidity()` 检查格式。通过后才决定发往注册接口还是重置接口。

发送过程中，`sendingRef` 立即阻止快速重复点击，`sending` 负责更新按钮文字。成功后根据接口返回的 `retryAfter` 计算截止时间。修改邮箱会清空已填验证码，避免拿着旧地址的验证码提交到新邮箱。

倒计时只是交互提示。即使页面关闭又打开，数据库中仍有上次发送时间，服务端会继续执行冷却规则。

### 点“确认重置密码”触发 submit

表单事件先停止浏览器默认提交，再读取表单并比较两次密码。若不相同，页面提示并把焦点移到确认框。重置分支的核心代码如下。

```ts
await api<void>("/auth/reset-password", "POST", {
  email: f.get("email"), password,
  confirmPassword: f.get("confirmPassword"),
  verificationCode: f.get("verificationCode"),
}, session.csrf);
setDone(true);
await refresh();
return;
```

`api` 会自动补上 `/api` 前缀。成功时接口返回 204，没有用户对象可供写入，所以这里用 `void`。`setDone(true)` 负责把表单换成成功提示，`refresh()` 重新获取当前会话信息。最后的 `return` 很重要，避免继续走下面的登录或注册逻辑。

## 四、Express 收到请求后怎么处理

[server/app.ts](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/server/app.ts) 注册了两个 POST 接口。两者都允许还没有登录的访客使用，但仍检查请求来源和当前会话的页面令牌。页面打开时先取得匿名会话，就能提交这两个表单。

| 接口 | 需要的字段 | 成功时的含义 |
| --- | --- | --- |
| `/api/auth/reset-password/code` | email | 200，受理请求并返回 60 秒冷却时间 |
| `/api/auth/reset-password` | email、password、confirmPassword、verificationCode | 204，密码和会话状态已更新 |

后端先把邮箱去掉首尾空格并转为小写。新密码和确认密码要一致，验证码按六位数字字符串处理，额外字段会被拒绝。服务端自己检查这些条件，不能只依赖前端。

### 为什么未知邮箱也返回同样的提示？

如果输入一个邮箱就能得到“此人有账号”或“查无此人”，找回密码页就会公开注册情况。现在正常受理时回复相同，只有已注册的邮箱会收到重置邮件。后台异步处理投递，接口不等待邮件服务器完成发送。这种设计参考了 [OWASP 找回密码指南](https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html)。

这也有代价。当前使用进程内异步任务，服务器突然重启时，尚未完成的邮件可能无法送达。邮件配置完全缺失时接口返回 503，受理后的投递失败则只记录简短错误，不向浏览器返回 SMTP 诊断信息。后续可以增加持久化投递队列和失败告警。

### issue 如何保证验证码有使用边界

打开 [server/registration.ts](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/server/registration.ts)，先找 `issue`，再看里面的 `deliver`。同一个方法复用注册与重置的发送逻辑，表名只能在后端预设的两个名字中选择。

1. 先用一条数据库语句预留本次发送名额。相同用途、同一邮箱至少间隔 60 秒，每个一小时窗口最多 5 次。两个发码接口共用每个来源 IP 每小时 10 次的限制。
2. 新批次先清除旧摘要并生成新的随机批次号。即使新邮件投递失败，旧码也不会恢复。
3. [邮件模块](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/server/mail.ts)按用途生成不同标题和正文。邮件服务接受投递后，系统才保存摘要并设置 5 分钟有效期，写入时还要核对当前批次号。
4. 摘要计算包含用途、邮箱、批次和验证码。验证码不以明文保存在验证码表里。不要把收到的邮件或页面令牌截图贴到公开问题中。

## 五、为什么改密码的同时还要改会话版本

假设小陈在电脑和手机上分别登录，两个会话都记录版本 0。随后他在第三台设备完成重置。

| 时刻 | 账号版本 | 电脑与手机的登录状态 |
| --- | --- | --- |
| 刚发出验证码 | 0 | 继续有效 |
| 验证码错误或过期 | 0 | 继续有效 |
| 验证通过，事务成功提交 | 1 | 删除原有会话，旧版本也不再被接受 |
| 用新密码重新登录 | 1 | 新会话记录版本 1 |

读 `consume` 时注意它会在事务中锁住当前邮箱的验证码记录。两次提交同时到达时，第二次需要等第一次完成。第一次成功清空摘要后，第二次就没有有效凭证可用了。当前批次输错 5 次后，即使下一次输入正确也无法再用。错误次数需要真的写进数据库，所以代码先让计数提交，再在事务外抛出验证错误。

通过校验后，`resetPassword` 传给 `consume` 的回调执行以下操作。

```ts
await repo.update(user.id, {
  passwordHash: await bcrypt.hash(input.password, 12),
  sessionVersion: () => '"sessionVersion" + 1',
});
await manager.query("DELETE FROM sessions WHERE sess->>'userId' = $1", [user.id]);
```

`sess->>'userId'` 从会话 JSON 中取出用户编号。`$1` 绑定的是验证通过后查到的账号编号。删除范围只覆盖这个账号，其他人的会话不受影响。更新密码、提升版本、删除旧会话、清空验证码在同一事务里完成。

**既然已经删除旧会话，为什么还要版本号？** 想象某个登录请求在密码改变前已经读到旧密码哈希，却在重置结束后才把会话写回数据库。单纯删除当时已有的行，覆盖不到稍后写回的记录。现在登录时会把当时账号的版本记进会话，后续请求按以下规则比对。

```ts
if (account && account.sessionVersion === (req.session.sessionVersion ?? 0))
  req.account = account;
```

旧请求写回的是版本 0，账号已经升到 1，所以后续请求不会得到登录身份。`?? 0` 让升级前没有这个字段的旧会话在第一次重置之前仍可继续使用。已经通过权限检查、正在执行中的请求不会被这段代码自动中断。

这项改动覆盖了**重置密码后撤销全部旧会话**。日常退出仍只影响当前会话，项目没有新增独立的“退出所有设备”按钮。若刚写了未保存的长文，准备重置前请先保留草稿。

## 六、部署和验收时看什么

注册和重置使用相同的 SMTP 配置。检查 `SMTP_HOST`、`SMTP_PORT`、`SMTP_USER`、`SMTP_PASS` 和 `SMTP_FROM`，配置值只放在受控环境中。手动部署时先更新数据库，再把所有 API 实例切换到新版本，最后更新前端。旧实例不会执行新版本检查。接口契约同步在 [OpenAPI JSON](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/docs/api-docs/openapi.json) 和 [YAML 教学版](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/docs/api-docs/openapi.yaml)。

在本机开发环境，测试数据库账号需要有创建和清理临时库的权限。项目的测试命令如下。

```powershell
pnpm typecheck
pnpm test:api
pnpm build
```

本次用等价的本地 Node 命令执行，类型检查和生产构建通过，17 项测试全部通过。[新增集成测试](https://github.com/DKomorebi/NextBlog/blob/9cee492db1adfebf2a1f9ce08e78084bd377ca92/server/registration.test.ts)用临时 PostgreSQL 数据库和模拟邮箱执行。它检查了匿名请求校验、未知邮箱统一响应、验证码过期、错误次数、重复提交、两台设备会话撤销，以及新旧密码的登录结果。

浏览器另行检查了登录页入口、两次密码不一致提示和保留站内返回目标。没有使用真实邮箱投递，也没有替真实账号修改密码。部署环境仍需用专用测试账号确认邮件实际到达、发件人正确、重置完成后其他设备重新查询身份会变成访客。
