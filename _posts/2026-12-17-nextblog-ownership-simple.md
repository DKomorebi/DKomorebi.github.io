---
layout: post
title: "NextBlog 作者管理（四）手动改 PostgreSQL，只改三个业务文件"
date: 2026-12-17 10:12:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/作者权限实战
description: "沿用现有页面和接口，从 authorId 到 mine=1，逐段解释两位管理员如何只管理自己的文章。"
keywords: NextBlog, PostgreSQL, TypeORM, Express, React, 文章作者
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[设计思路]({% post_url 2026-12-17-nextblog-ownership-design %}) · [动手练习]({% post_url 2026-12-17-nextblog-ownership-workshop %}) · [独立管理接口版]({% post_url 2026-12-17-nextblog-ownership-code %})

假设你和同事都是管理员。首页能看到你们两人的文章，点进“管理”，你只想看到自己的三篇。先把这个需求翻译成一句查询条件，**这篇文章的 authorId 等于我登录后的账号 ID**。保存和删除时也必须满足这一条。

这篇从 [a4fd6c6](https://github.com/DKomorebi/NextBlog/tree/a4fd6c63a6b6dc66c79f8fe22306a4de089be631) 出发，和第三篇是两种可选方案。上一版为管理页新增三条读取接口，还拆了组件，便于公开和管理功能各自扩展。现在只给已有读取请求添加一个可选参数，保留原编辑链接、表单和保存流程。选这一篇时不要再叠加第三篇的补丁。

|位置|只需要弄明白的问题|
|---|---|
|PostgreSQL 和 server/entities.ts|作者 ID 存在哪里？|
|server/app.ts|谁决定作者是谁？哪些记录允许读写？|
|src/components/full-blog.tsx|管理页怎么告诉服务器“只看我的”？|

这里继续沿用管理员写文章的规则。普通注册用户仍然只能阅读、评论。直接操作数据库，不创建 migration 文件，不改 db.ts，不开启 synchronize。

## 1　先查表，再决定要不要加列

在平时使用的数据库工具里，打开项目连接的数据库，先执行这两条只读查询。对照本地 .env 里的 DATABASE_URL，确认数据库名和端口一致。不要把连接串发到群聊里。

```sql
SELECT current_database(), current_schema(), inet_server_port();

SELECT column_name, data_type, is_nullable
FROM information_schema.columns
WHERE table_schema = 'public' AND table_name = 'articles'
ORDER BY ordinal_position;
```

如果已经有可空的 uuid 列 `authorId`，跳过加列。若你建的是 `author_id` 或 `authorid`，也不用再建第二列，下一节告诉你怎么映射。若已有列类型不同或要求非空，先核对已有数据和约束，别直接删列重建。

若确实缺少作者列，在自己的开发库执行一次。

```sql
ALTER TABLE public.articles
ADD COLUMN "authorId" uuid REFERENCES public.users(id) ON DELETE RESTRICT;
```

- PostgreSQL 中未加双引号的 authorId 会被折叠为 authorid。已有的 createdAt、updatedAt 也使用驼峰，所以这里保留双引号。
- users.id 是 UUID，作者列也用 UUID。外键要求填写的编号属于真实用户。RESTRICT 可以阻止直接删掉仍有文章的账号。
- 没加 NOT NULL 是为了兼容旧文。旧记录的作者暂时为空，公开可读，个人管理页查不到。
- 如果另有 author 姓名列，先确认是否有非空约束。若它必填且没有默认值，只写 authorId 会导致新增失败。先决定是否还保留这列的用途，勿直接丢弃旧数据。

**旧文章突然都不见了怎么办？** 先检查这条查询。LEFT JOIN 能把缺少作者的文章也列出来。

```sql
SELECT a.id, a.title, a."authorId", u.username
FROM public.articles a
LEFT JOIN public.users u ON u.id = a."authorId"
ORDER BY a."createdAt" DESC;

SELECT id, username FROM public.users WHERE role = 'admin';
```

确认某篇旧文具体属于谁后，把下面两处占位文字换成查到的 UUID。先预演，检查返回的是不是目标文章。最后一行 ROLLBACK 会撤销本次试写。确认无误后重新运行整段，将最后一行改为 COMMIT 才会保存。

```sql
BEGIN;
UPDATE public.articles
SET "authorId" = '<作者UUID>'::uuid
WHERE id = '<文章UUID>'::uuid AND "authorId" IS NULL
RETURNING id, title, "authorId";
ROLLBACK;
```

不要把所有旧文章一次性归给当前管理员。项目的 seed 直接写库，没有当前登录者。这一版不改 seed，因此以后导入的样例也需要按实际情况分配作者。

## 2　让 TypeORM 认识这一列

打开 [server/entities.ts](https://github.com/DKomorebi/NextBlog/blob/a4fd6c63a6b6dc66c79f8fe22306a4de089be631/server/entities.ts)。如果你已经写下 `author: string` 和 `authorId: string`，先想一想，用户改名后要不要逐篇更新他的旧文章？这次只用账号 ID 判断归属，姓名依旧在 users 表里。下面是两处**各自需要添加的行**。

```ts
// 第一处，在 export interface Article 的大括号里
authorId: string | null; // 新文章有账号编号，旧文可能尚未分配
```

```ts
// 第二处，在 ArticleEntity 的 columns 里，与 slug 同级
    // 留空给尚未确认归属的旧文章。普通查询默认不把作者编号发给读者。
    authorId: { type: "uuid", nullable: true, select: false },
```

第一处给 TypeScript 看，第二处给 TypeORM 看，SQL 才真正改变数据库。select: false 让普通查找不返回这个内部字段，仍能用它做过滤。默认查询拿不到该属性，不能指望把实体读出来再用它做权限判断。需要读取时显式选择该列。前端 Article 类型无须添加这个字段。

如果使用的是数据库列 author_id，把第二处写成 `authorId: { name: "author_id", type: "uuid", nullable: true, select: false },`。下文原生 SQL 的双引号列名也要跟着改，包括更新条件。TypeORM 对象属性和带别名的 a.authorId 仍使用代码里的名字。

## 3　让三个 GET 请求共用一个开关

先读懂这两行地址。浏览器只负责表达想看什么，服务器从 session 中认出是谁。

```text
GET /api/articles?q=雪          搜全站
GET /api/articles?q=雪&mine=1   只搜自己写的
```

打开 [server/app.ts](https://github.com/DKomorebi/NextBlog/blob/a4fd6c63a6b6dc66c79f8fe22306a4de089be631/server/app.ts)，搜索 `app.get("/api/articles"`，把下面两个函数写在它的**前面**，仍然位于 createApp 内部。现有的 db、requireAdmin、Request、Response 和 NextFunction 都能直接使用。

{% raw %}
```ts
  // 公开请求照旧放行。只有请求个人范围时才需要管理员身份。
  function checkMine(req: Request, res: Response, next: NextFunction) {
    if (req.query.mine === undefined) return next();
    if (req.query.mine !== "1") {
      res.status(400).json({ message: "mine 只能传 1 或省略" });
      return;
    }
    // 复用已有的 401、403 判断。通过后 req.account 一定存在。
    return requireAdmin(req, res, next);
  }

  // 列表和分类共用同一条作者限制，避免两个地方漏改一个。
  function articleQuery(req: Request) {
    const qb = db.getRepository(ArticleEntity).createQueryBuilder("a");
    if (req.query.mine === "1") {
      qb.andWhere("a.authorId = :authorId", { authorId: req.account!.id });
    }
    return qb;
  }
```
{% endraw %}

把函数按调用顺序读一遍。没有 mine 时，checkMine 调用 next，查询不会额外限制作者。传了 mine=1 时，先由 requireAdmin 判断登录和角色，通过后才执行查询。其他值一律报错，避免写错参数时悄悄拿到全站数据。

`req.account!.id` 的感叹号只是在告诉 TypeScript，此处账号已经存在。真正检查身份的是前面的中间件。下面三条 GET 路由都要挂上 checkMine。只在一个地方写校验，另外两处就可能在没有账号时读取 id。

## 4　替换现有六条文章路由

从原来的 GET /api/articles 开始，到 DELETE /api/articles/:id 结束。**把原来这一段替换掉，后面的评论路由保留。** 同一路径再注册一次，先命中的旧处理函数可能已经返回响应。

先看读取部分。搜索、分类、排序和分页原样保留。注意详情里用 andWhere 继续加 slug 条件，如果改成 where 就可能把之前的作者条件覆盖掉。

{% raw %}
```ts
  app.get("/api/articles", checkMine, async (req, res) => {
    const input = z
      .object({
        q: z.string().max(100).default(""),
        category: z.string().max(40).default(""),
        page: z.coerce.number().int().min(1).default(1),
      })
      .parse(req.query);
    // 先限定作者，再沿用下面的关键词、分类和分页。
    const qb = articleQuery(req);
    if (input.q)
      qb.andWhere(
        "(a.title ILIKE :q OR a.excerpt ILIKE :q OR a.content ILIKE :q)",
        { q: `%${input.q.replace(/[\\%_]/g, "\\$&")}%` },
      );
    if (input.category)
      qb.andWhere("a.category = :category", { category: input.category });
    qb.select([
      "a.id",
      "a.slug",
      "a.title",
      "a.excerpt",
      "a.category",
      "a.createdAt",
      "a.updatedAt",
      "a.version",
    ]);
    const [items, total] = await qb
      .orderBy("a.createdAt", "DESC")
      .addOrderBy("a.id", "ASC")
      .skip((input.page - 1) * 10)
      .take(10)
      .getManyAndCount();
    res.json({ items, total, page: input.page, pageSize: 10 });
  });
  app.get("/api/categories", checkMine, async (req, res) => {
    // 先限定范围再分组，管理页才不会显示别人的分类和篇数。
    res.json(
      await articleQuery(req)
        .select("a.category", "name")
        .addSelect("COUNT(*)::int", "count")
        .groupBy("a.category")
        .orderBy("a.category")
        .getRawMany(),
    );
  });
  app.get("/api/articles/:slug", checkMine, async (req, res) => {
    // 公开阅读只匹配 slug。编辑时还要求文章属于当前账号。
    const article = await articleQuery(req)
      .andWhere("a.slug = :slug", { slug: String(req.params.slug) })
      .getOne();
    if (!article) {
      res.status(404).json({ message: "文章不存在" });
      return;
    }
    res.json(article);
  });
```
{% endraw %}

再看创建、保存和删除。创建时把文章和账号绑定起来。保存时同时核对 id、version、authorId。删除也加归属条件，因为删除文章会连带删除评论。

{% raw %}
```ts
  app.post("/api/articles", requireAdmin, async (req, res) => {
    const input = articleInput.parse(req.body);
    // 表单只提供内容，作者只能从服务端会话取得。
    const saved = await db.getRepository(ArticleEntity).save({
      ...input,
      authorId: req.account!.id,
    });
    // save 返回的对象仍可能带有写入的字段，主动移除。
    const { authorId: _authorId, ...article } = saved;
    res.status(201).json(article);
  });
  app.put("/api/articles/:id", requireAdmin, async (req, res) => {
    const id = uuid.parse(req.params.id);
    const { version, ...input } = articleInput
      .extend({ version: z.number().int().positive() })
      .parse(req.body);
    const result = await db
      .getRepository(ArticleEntity)
      .createQueryBuilder()
      .update()
      .set({ ...input, version: () => "version + 1" })
      .where("id = :id AND version = :version", { id, version })
      // 追加条件，保留前一行的文章 ID 和版本判断。
      .andWhere('"authorId" = :authorId', { authorId: req.account!.id })
      .returning("*")
      .execute();
    if (!result.affected) {
      // 只在更新失败时多查一次，用于区分无权编辑和版本过期。
      const mine = await db.getRepository(ArticleEntity)
        .existsBy({ id, authorId: req.account!.id });
      if (!mine) {
        res.status(404).json({ message: "文章不存在或无权编辑" });
        return;
      }
      res.status(409).json({ message: "版本已过期，请保留草稿并重新加载" });
      return;
    }
    // RETURNING * 是原始数据库结果，不受 select: false 限制。
    const { authorId: _authorId, ...article } = result.raw[0];
    res.json(article);
  });
  app.delete("/api/articles/:id", requireAdmin, async (req, res) => {
    const result = await db
      .getRepository(ArticleEntity)
      .delete({
        id: uuid.parse(req.params.id),
        authorId: req.account!.id, // 两项同时匹配才删除
      });
    if (!result.affected) {
      res.status(404).json({ message: "文章不存在" });
      return;
    }
    res.status(204).end();
  });
```
{% endraw %}

### 为什么保存时还要再查作者

假设 A 的文章版本是 3，B 通过公开页也能读到版本 3。只匹配文章 ID 和版本，B 的请求就可能成功。加上作者条件后，B 的请求匹配不到任何行。此时再查一次，仅用于解释失败原因。

|谁发请求|是否还能找到属于自己的文章|响应|
|---|---|---|
|B 修改 A 的文章|否|404|
|A 的旧标签页提交版本 2|是|409，保留草稿|
|A 提交版本 3|更新成功，不用再查|200，版本变成 4|

不要给 articleInput 增加 authorId。现有的 strict 会拒绝多余字段，所以客户端不能通过表单指定别人为作者。也不要从 PUT 或 DELETE 删除 requireAdmin。即使有人把地址中的 mine=1 去掉，也只能读到原本公开的内容，写操作始终检查归属。

## 5　页面只改三个请求

打开 [full-blog.tsx](https://github.com/DKomorebi/NextBlog/blob/a4fd6c63a6b6dc66c79f8fe22306a4de089be631/src/components/full-blog.tsx)。api 方法会自动拼上 /api。管理页原本就在用 ArticleList manage，所以不必改页面文件。

### 5.1 管理列表和分类

在 ArticleList 里找到 `const [draftQ, setDraftQ]`，在它前面加下面三行。

{% raw %}
```tsx
  // 公开页不传 mine，管理页等到身份确认后再查。
  const canLoad = !manage || (!loading && session.user?.role === "admin");
  const accountId = manage ? session.user?.id : undefined;
```
{% endraw %}

找到包含 setBusy(true) 的列表 effect，连同紧跟着的分类 effect 一起替换成下面两段。前面的搜索防抖和后面的 remove 不动。把管理标题里的“所有文章”换成“我的文章”。

{% raw %}
```tsx
  useEffect(() => {
    if (!canLoad) return;
    let alive = true;
    const mine = manage ? "&mine=1" : ""; // 前面已经有 ?q=
    setItems([]);
    setTotal(0);
    setBusy(true);
    api<{ items: Article[]; total: number }>(
      `/articles?q=${encodeURIComponent(q)}&category=${encodeURIComponent(category)}&page=${page}${mine}`,
    )
      .then((r) => {
        if (alive) {
          setItems(r.items);
          setTotal(r.total);
          setError("");
        }
      })
      .catch((e) => {
        if (alive) setError(e.message);
      })
      .finally(() => {
        if (alive) setBusy(false);
      });
    return () => {
      alive = false;
    };
  }, [q, category, page, revision, manage, canLoad, accountId]);
  useEffect(() => {
    if (!canLoad) return;
    let alive = true;
    setCategories([]);
    // 这里没有其他查询参数，第一个参数用问号。
    api<{ name: string }[]>(manage ? "/categories?mine=1" : "/categories")
      .then((rows) => { if (alive) setCategories(rows); })
      .catch(() => { if (alive) setCategories([]); });
    return () => { alive = false; };
  }, [revision, manage, canLoad, accountId]);
```
{% endraw %}

列表地址已有 ?q=，追加参数用 &。分类原地址没有问号，所以用 ?mine=1。accountId 放入依赖数组是为了在当前会话账号变化时重查，不必把编号写进请求。alive 用于阻止上一次请求晚回来后覆盖当前结果。

### 5.2 编辑器

搜索 export function Editor。在 dirty 声明之后，替换第一个加载正文的 effect。保留 ?slug= 的编辑链接和原来的 id 对比。不要改 ArticleReader，那是给普通读者用的。

{% raw %}
```tsx
  useEffect(() => {
    if (!id) return; // 新建页不需要加载旧文章
    setReady(false);
    setError("");
    if (loading || session.user?.role !== "admin") return;
    let alive = true;
    if (!slug) {
      setError("请从管理列表进入编辑");
      return;
    }
    api<Article>("/articles/" + encodeURIComponent(slug) + "?mine=1")
      .then((a) => {
        if (a.id !== id) throw new Error("文章地址不匹配");
        if (alive) {
          setForm({
            title: a.title,
            slug: a.slug,
            excerpt: a.excerpt,
            category: a.category,
            content: a.content,
          });
          setVersion(a.version);
          setContentRevision((current) => current + 1);
          setReady(true);
        }
      })
      .catch((e) => {
        if (alive) setError(e.message);
      });
    return () => {
      alive = false;
    };
  }, [id, slug, loading, session.user?.id, session.user?.role]);
```
{% endraw %}

这里最容易漏的是 setReady(false)。如果下一篇加载失败，应当收起上一份表单。没有 id 代表新建，原来的 ready 初值已经允许写作，直接返回即可。原来的 save 继续发送表单、版本和 CSRF，作者由服务器决定。

## 6　动手验证

重启开发服务，打开两个不同的浏览器配置文件，分别登录管理员 A、B。两个普通标签页常常共享 Cookie，适合测试版本冲突，却不适合扮演两个不同的人。

1. A 和 B 各发布一篇文章，同一个分类、不同的 slug。数据库中两行的作者编号应不同。首页能读到两篇。
2. 打开管理页，在 Network 中检查列表和分类都有 mine=1。只看这两篇新文造成的变化，每个人的管理分类计数应各增加 1。
3. 在 A 的管理页搜索只存在于 B 正文的词，应得到零条。把 A 的编辑链接交给 B，管理详情请求应返回 404，公开链接仍可读。
4. 在测试库用 B 的有效会话、Origin 和 CSRF 提交修改 A 的请求，哪怕版本正确也应得到 404。再验证删除同样失败，A 的文章和评论都还在。若得到 403，先检查管理员身份或请求令牌。
5. A 用两个标签页编辑同一篇，先保存一个，再保存另一个。后者应得到 409，输入内容仍在。
6. 如果管理页一篇都没有，先用第一节的查询检查历史文章是不是全为 NULL，再看浏览器的请求参数。

### 手动改库要记住的一件事

开发库里手动加列只影响这个库。换电脑、重建库或运行 server/app.test.ts 时，新库不会自动拥有 authorId。现有集成测试会创建临时库，因此需要在测试文件里、紧接着 `await db.runMigrations();` 后执行同一条建列语句。下面只放在测试初始化中，不要放到每次启动的服务里。

```ts
// 临时库的初始表由原有测试创建，随后补上手动维护的列
await db.query(
  'ALTER TABLE public.articles ADD COLUMN "authorId" uuid REFERENCES public.users(id) ON DELETE RESTRICT'
);
```

这是独立练习方案。三个业务文件的示例已在基线副本中通过 TypeScript 类型检查，尚未做数据库集成或浏览器联调。原测试只验证了普通用户不能改管理员的文章，还需要按上面第 4 条专门验证两名管理员之间的权限。第三篇的测试使用独立的管理接口，不能直接照搬地址。
