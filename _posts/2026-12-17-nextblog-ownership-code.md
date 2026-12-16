---
layout: post
title: "NextBlog 作者管理（三）完整改动、源码包与双管理员测试"
date: 2026-12-17 07:32:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/作者权限实战
description: "按文件对照数据库迁移、TypeORM、Express、React、集成测试和接口文档的全部改动。"
keywords: NextBlog, 作者权限, TypeORM, Express, Next.js, PostgreSQL
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

[设计思路]({% post_url 2026-12-17-nextblog-ownership-design %}) · [动手练习]({% post_url 2026-12-17-nextblog-ownership-workshop %}) · **完整参考代码**

## 先确定从哪一行接着写

这份参考实现对应 [NextBlog 的 a4fd6c6 版本](https://github.com/DKomorebi/NextBlog/tree/a4fd6c63a6b6dc66c79f8fe22306a4de089be631)。如果只有十分钟，先看第 1、5、6 节，沿着“文章归谁、服务器怎么查、页面请求谁”读一遍。想先自己练习，可以先回第二篇。

如果你已在 Article 接口加了 `author: string` 和 `authorId: string`，请从这里接着写。只保留一个持久化的 `authorId: string | null`，让旧文暂时没有作者。给 ArticleEntity.columns 增加同名 uuid 列，再登记迁移。署名有展示需求时按用户 ID 读取用户名，避免改名后两份姓名不一致。不要把已经写好的文件整份覆盖。

[下载 14 个改动后的完整文件](/assets/downloads/nextblog-ownership/ownership-files.zip) · [下载统一差异补丁](/assets/downloads/nextblog-ownership/ownership.patch)

源码包按项目目录排列，只包含本次涉及的文件。对照学习时解压到单独的文件夹，选取同名文件比较。下面每个 diff 里，减号是原有行，加号是新行，空格开头保留上下文。复制单个函数请从源码包取，避免把行首标记也复制进编辑器。

### 可选的复现实验

在单独的干净副本中，把下载的补丁放在项目根目录。先确认 HEAD 和工作区，再检查补丁。不要在已有未提交修改的目录直接应用。

```powershell
git rev-parse --short HEAD
git status --short
git apply --check ownership.patch
```

若基线是 a4fd6c6、没有待保留的改动且检查成功，可在这个练习副本中应用。先安装项目依赖，按 .env.example 配置本地测试数据库。不要连接生产库。

```powershell
git apply ownership.patch
pnpm install --frozen-lockfile
pnpm typecheck
pnpm test:api
```

手动联调时在独立开发库执行 `pnpm db:migrate`，启动 `pnpm dev`，注册两个测试账号，再分别运行 `pnpm admin 测试邮箱`。可用 `pnpm db:seed 管理员邮箱` 导入样例。已经存在的 slug 会跳过，不能用 seed 认领旧文。若要测试旧数据，先在旧版创建文章再迁移。

### 旧文怎么处理

默认迁移不猜作者。下面的补充 SQL 只适用于已经人工确认的一篇历史文章。把两个占位符替换成练习库中的真实 UUID。先在事务里检查返回值，示例以回滚结束。确认无误后才考虑在授权的数据库中提交对应映射。

```sql
BEGIN;
UPDATE articles AS a
SET "authorId" = u.id
FROM users AS u
WHERE a.id = '<文章UUID>'::uuid
  AND u.id = '<作者UUID>'::uuid
  AND a."authorId" IS NULL
RETURNING a.id, a.title, a."authorId";
ROLLBACK;
```

## 按文件核对

### 1. `server/entities.ts`

同步 TypeScript 类型和实体列。可空状态只用于尚未确认作者的历史记录。

{% raw %}
```diff
diff --git a/server/entities.ts b/server/entities.ts
index af4aac1..d1739e4 100644
--- a/server/entities.ts
+++ b/server/entities.ts
@@ -9,6 +9,7 @@ export interface User {
 }
 export interface Article {
   id: string;
+  authorId: string | null;
   slug: string;
   title: string;
   excerpt: string;
@@ -43,6 +44,7 @@ export const ArticleEntity = new EntitySchema<Article>({
   tableName: "articles",
   columns: {
     id,
+    authorId: { type: "uuid", nullable: true },
     slug: { type: String, unique: true },
     title: { type: String },
     excerpt: { type: String },
```
{% endraw %}

### 2. `server/article-author-migration.ts`

新建迁移，先加列再建外键和索引。down 会删除归属信息，勿在有价值的数据上试回退。

{% raw %}
```diff
diff --git a/server/article-author-migration.ts b/server/article-author-migration.ts
new file mode 100644
index 0000000..de6c21c
--- /dev/null
+++ b/server/article-author-migration.ts
@@ -0,0 +1,15 @@
+import type { MigrationInterface, QueryRunner } from "typeorm";
+
+export class ArticleAuthor1797408000000 implements MigrationInterface {
+  async up(q: QueryRunner) {
+    await q.query('ALTER TABLE articles ADD COLUMN "authorId" uuid');
+    await q.query('ALTER TABLE articles ADD CONSTRAINT articles_author_fk FOREIGN KEY ("authorId") REFERENCES users(id) ON DELETE RESTRICT');
+    await q.query('CREATE INDEX articles_author_page_idx ON articles ("authorId", "createdAt" DESC, id ASC)');
+  }
+
+  async down(q: QueryRunner) {
+    await q.query("DROP INDEX articles_author_page_idx");
+    await q.query("ALTER TABLE articles DROP CONSTRAINT articles_author_fk");
+    await q.query('ALTER TABLE articles DROP COLUMN "authorId"');
+  }
+}
```
{% endraw %}

### 3. `server/db.ts`

把迁移加入显式列表。仅创建文件不会触发迁移。

{% raw %}
```diff
diff --git a/server/db.ts b/server/db.ts
index 54cc3db..b556239 100644
--- a/server/db.ts
+++ b/server/db.ts
@@ -4,13 +4,14 @@ import { DataSource } from "typeorm";
 import { UserEntity, ArticleEntity, CommentEntity } from "./entities";
 import { Initial1795000000000 } from "./migration";
 import { RegistrationCodes1795392000000 } from "./registration-migration";
+import { ArticleAuthor1797408000000 } from "./article-author-migration";
 export function createDatabase(url = process.env.DATABASE_URL) {
   if (!url) throw new Error("请在 .env 中设置 DATABASE_URL");
   return new DataSource({
     type: "postgres",
     url,
     entities: [UserEntity, ArticleEntity, CommentEntity],
-    migrations: [Initial1795000000000, RegistrationCodes1795392000000],
+    migrations: [Initial1795000000000, RegistrationCodes1795392000000, ArticleAuthor1797408000000],
     synchronize: false,
     logging: false,
   });
```
{% endraw %}

### 4. `server/manage.ts`

seed 没有会话，先校验指定的管理员邮箱，再写入该账号 ID。

{% raw %}
```diff
diff --git a/server/manage.ts b/server/manage.ts
index c554fe7..639af9c 100644
--- a/server/manage.ts
+++ b/server/manage.ts
@@ -18,10 +18,15 @@ async function main() {
       if (!result.affected) throw new Error("该邮箱未注册");
       console.log("Admin role granted");
     } else if (command === "seed") {
+      const email = process.argv[3]?.trim().toLowerCase();
+      if (!email) throw new Error("用法：pnpm db:seed 管理员邮箱");
+      const author = await db.getRepository(UserEntity).findOneBy({ email, role: "admin" });
+      if (!author) throw new Error("指定的种子作者必须是已存在的管理员");
       const repo = db.getRepository(ArticleEntity);
       for (const p of posts) {
         if (await repo.existsBy({ slug: p.slug })) continue;
         await repo.save({
+          authorId: author.id,
           slug: p.slug,
           title: p.title,
           excerpt: p.excerpt,
```
{% endraw %}

### 5. `server/app.ts`

按创建、管理列表、分类、编辑详情、更新、删除六个入口追踪同一个作者 ID。个人列表先限作者再分页，更新把作者和版本放进同一条数据库语句。

{% raw %}
```diff
diff --git a/server/app.ts b/server/app.ts
index 81c1385..f8f0108 100644
--- a/server/app.ts
+++ b/server/app.ts
@@ -23,6 +23,7 @@ import {
   UserEntity,
   ArticleEntity,
   CommentEntity,
+  type Article,
   type User,
 } from "./entities";
 declare module "express-session" {
@@ -283,7 +284,20 @@ export function createApp(
       res.status(204).end();
     });
   });
-  app.get("/api/articles", async (req, res) => {
+  type Scope = { kind: "public" } | { kind: "mine"; authorId: string };
+  function articles(scope: Scope) {
+    const qb = db.getRepository(ArticleEntity).createQueryBuilder("a");
+    if (scope.kind === "mine")
+      qb.andWhere("a.authorId = :authorId", { authorId: scope.authorId });
+    return qb;
+  }
+
+  function articleView(a: Article) {
+    const { id, slug, title, excerpt, category, content, createdAt, updatedAt, version } = a;
+    return { id, slug, title, excerpt, category, content, createdAt, updatedAt, version };
+  }
+
+  async function list(req: Request, res: Response, scope: Scope) {
     const input = z
       .object({
         q: z.string().max(100).default(""),
@@ -291,7 +305,7 @@ export function createApp(
         page: z.coerce.number().int().min(1).default(1),
       })
       .parse(req.query);
-    const qb = db.getRepository(ArticleEntity).createQueryBuilder("a");
+    const qb = articles(scope);
     if (input.q)
       qb.andWhere(
         "(a.title ILIKE :q OR a.excerpt ILIKE :q OR a.content ILIKE :q)",
@@ -316,18 +330,36 @@ export function createApp(
       .take(10)
       .getManyAndCount();
     res.json({ items, total, page: input.page, pageSize: 10 });
-  });
+  }
+
+  function categories(scope: Scope) {
+    return articles(scope)
+      .select("a.category", "name")
+      .addSelect("COUNT(*)::int", "count")
+      .groupBy("a.category")
+      .orderBy("a.category")
+      .getRawMany();
+  }
+
+  app.get("/api/articles", (req, res) => list(req, res, { kind: "public" }));
   app.get("/api/categories", async (_req, res) => {
-    res.json(
-      await db
-        .getRepository(ArticleEntity)
-        .createQueryBuilder("a")
-        .select("a.category", "name")
-        .addSelect("COUNT(*)::int", "count")
-        .groupBy("a.category")
-        .orderBy("a.category")
-        .getRawMany(),
-    );
+    res.json(await categories({ kind: "public" }));
+  });
+  app.get("/api/admin/articles", requireAdmin, (req, res) =>
+    list(req, res, { kind: "mine", authorId: req.account!.id }),
+  );
+  app.get("/api/admin/categories", requireAdmin, async (req, res) => {
+    res.json(await categories({ kind: "mine", authorId: req.account!.id }));
+  });
+  app.get("/api/admin/articles/:id", requireAdmin, async (req, res) => {
+    const id = uuid.parse(req.params.id);
+    const article = await db.getRepository(ArticleEntity)
+      .findOneBy({ id, authorId: req.account!.id });
+    if (!article) {
+      res.status(404).json({ message: "文章不存在或无权编辑" });
+      return;
+    }
+    res.json(articleView(article));
   });
   app.get("/api/articles/:slug", async (req, res) => {
     const article = await db
@@ -337,11 +369,13 @@ export function createApp(
       res.status(404).json({ message: "文章不存在" });
       return;
     }
-    res.json(article);
+    res.json(articleView(article));
   });
   app.post("/api/articles", requireAdmin, async (req, res) => {
     const input = articleInput.parse(req.body);
-    res.status(201).json(await db.getRepository(ArticleEntity).save(input));
+    const article = await db.getRepository(ArticleEntity)
+      .save({ ...input, authorId: req.account!.id });
+    res.status(201).json(articleView(article));
   });
   app.put("/api/articles/:id", requireAdmin, async (req, res) => {
     const id = uuid.parse(req.params.id);
@@ -354,18 +388,25 @@ export function createApp(
       .update()
       .set({ ...input, version: () => "version + 1" })
       .where("id = :id AND version = :version", { id, version })
+      .andWhere('"authorId" = :authorId', { authorId: req.account!.id })
       .returning("*")
       .execute();
     if (!result.affected) {
-      res.status(409).json({ message: "文章已被修改或删除，请重新加载后编辑" });
+      const mine = await db.getRepository(ArticleEntity)
+        .existsBy({ id, authorId: req.account!.id });
+      if (!mine) {
+        res.status(404).json({ message: "文章不存在或无权编辑" });
+        return;
+      }
+      res.status(409).json({ message: "版本已过期，请先复制草稿，再重新加载比对" });
       return;
     }
-    res.json(result.raw[0]);
+    res.json(articleView(result.raw[0]));
   });
   app.delete("/api/articles/:id", requireAdmin, async (req, res) => {
     const result = await db
       .getRepository(ArticleEntity)
-      .delete(uuid.parse(req.params.id));
+      .delete({ id: uuid.parse(req.params.id), authorId: req.account!.id });
     if (!result.affected) {
       res.status(404).json({ message: "文章不存在" });
       return;
```
{% endraw %}

### 6. `src/components/full-blog.tsx`

父组件先判断身份，子组件才请求数据。用账号和文章 ID 作为 key 重建表单，阅读页仍用 slug。保存沿用原 save 和 CSRF 流程。

{% raw %}
```diff
diff --git a/src/components/full-blog.tsx b/src/components/full-blog.tsx
index b3d8210..bc40843 100644
--- a/src/components/full-blog.tsx
+++ b/src/components/full-blog.tsx
@@ -258,6 +258,21 @@ export function ArticleList({
   manage?: boolean;
 }) {
   const { session, loading } = useContext(Context);
+  if (manage && loading) return <p>正在验证身份…</p>;
+  if (manage && session.user?.role !== "admin")
+    return (
+      <section className={panelCardClass}>
+        <h1>仅管理员可管理文章</h1>
+        <Link href="/login">登录账号</Link>
+      </section>
+    );
+  const owner = manage ? session.user!.id : "public";
+  return <ArticleRows key={owner} manage={manage} archive={archive} />;
+}
+
+function ArticleRows({ manage, archive }: { manage: boolean; archive: boolean }) {
+  const { session } = useContext(Context);
+  const prefix = manage ? "/admin" : "";
   const [{ q, category, page: rawPage }, setQuery] = useQueryStates(
     articleListParsers,
     {
@@ -287,7 +302,7 @@ export function ArticleList({
     let alive = true;
     setBusy(true);
     api<{ items: Article[]; total: number }>(
-      `/articles?q=${encodeURIComponent(q)}&category=${encodeURIComponent(category)}&page=${page}`,
+      `${prefix}/articles?q=${encodeURIComponent(q)}&category=${encodeURIComponent(category)}&page=${page}`,
     )
       .then((r) => {
         if (alive) {
@@ -305,30 +320,24 @@ export function ArticleList({
     return () => {
       alive = false;
     };
-  }, [q, category, page, revision]);
+  }, [q, category, page, revision, prefix]);
   useEffect(() => {
-    api<{ name: string }[]>("/categories")
-      .then(setCategories)
-      .catch(() => {});
-  }, [revision]);
+    let alive = true;
+    api<{ name: string }[]>(prefix + "/categories")
+      .then((rows) => { if (alive) setCategories(rows); })
+      .catch(() => { if (alive) setCategories([]); });
+    return () => { alive = false; };
+  }, [revision, prefix]);
   async function remove(a: Article) {
     if (!confirm(`确定删除「${a.title}」及其评论？`)) return;
     try {
       await api("/articles/" + a.id, "DELETE", undefined, session.csrf);
-      await setQuery({ page: 1 });
+      await setQuery({ page: items.length === 1 ? Math.max(1, page - 1) : page });
       setRevision((n) => n + 1);
     } catch (e) {
       setError((e as Error).message);
     }
   }
-  if (manage && loading) return <p>正在验证身份…</p>;
-  if (manage && session.user?.role !== "admin")
-    return (
-      <section className={panelCardClass}>
-        <h1>仅管理员可管理文章</h1>
-        <Link href="/login">登录账号</Link>
-      </section>
-    );
   return (
     <>
       {!manage && !archive ? (
@@ -346,7 +355,7 @@ export function ArticleList({
       )}
       <div id="articles" className="mb-5 scroll-mt-36 md:mb-6 md:scroll-mt-28">
         <h2 className="m-0 text-2xl">
-          {manage ? "所有文章" : archive ? "全部文章" : "最新文章"}
+          {manage ? "我的文章" : archive ? "全部文章" : "最新文章"}
         </h2>
       </div>
       <div className="mb-[30px] flex flex-wrap items-center gap-3.5 md:flex-nowrap">
@@ -451,7 +460,7 @@ export function ArticleList({
                   <div className="flex items-center gap-4 text-sm">
                     <Link
                       className="btn btn-ghost btn-sm -ml-3 gap-2 font-normal"
-                      href={`/admin/${a.id}?slug=${encodeURIComponent(a.slug)}`}
+                      href={`/admin/${a.id}`}
                     >
                       <Pencil size={15} aria-hidden="true" />
                       编辑
@@ -970,7 +979,19 @@ const blank = {

 export function Editor({ id }: { id?: string }) {
   const { session, loading } = useContext(Context);
-  const [slug] = useQueryState("slug", parseAsString);
+  if (loading) return <p>正在验证身份…</p>;
+  if (session.user?.role !== "admin")
+    return (
+      <section className={panelCardClass}>
+        <h1>仅管理员可编辑文章</h1>
+        <Link href="/login">登录账号</Link>
+      </section>
+    );
+  return <EditorForm key={session.user.id + ":" + (id ?? "new")} id={id} />;
+}
+
+function EditorForm({ id }: { id?: string }) {
+  const { session } = useContext(Context);
   const router = useRouter();
   const [nextPath] = useQueryState("next", parseAsString);
   const redirectTarget = safeRedirectTarget(nextPath);
@@ -984,11 +1005,7 @@ export function Editor({ id }: { id?: string }) {
   useEffect(() => {
     let alive = true;
     if (!id) return;
-    if (!slug) {
-      setError("请从管理列表进入编辑");
-      return;
-    }
-    api<Article>("/articles/" + encodeURIComponent(slug))
+    api<Article>("/admin/articles/" + encodeURIComponent(id))
       .then((a) => {
         if (a.id !== id) throw new Error("文章地址不匹配");
         if (alive) {
@@ -1010,7 +1027,7 @@ export function Editor({ id }: { id?: string }) {
     return () => {
       alive = false;
     };
-  }, [id, slug]);
+  }, [id]);
   useEffect(() => {
     const listener = (e: BeforeUnloadEvent) => {
       if (dirty.current) e.preventDefault();
@@ -1045,14 +1062,6 @@ export function Editor({ id }: { id?: string }) {
       setBusy(false);
     }
   }
-  if (loading) return <p>正在验证身份…</p>;
-  if (session.user?.role !== "admin")
-    return (
-      <section className={panelCardClass}>
-        <h1>仅管理员可编辑文章</h1>
-        <Link href="/login">登录账号</Link>
-      </section>
-    );
   return (
     <div className="mx-auto max-w-[1080px] pb-16">
       <div className="mb-8">
@@ -1064,6 +1073,7 @@ export function Editor({ id }: { id?: string }) {
         </div>
       </div>
       <ErrorMessage message={error} />
+      {!ready && !error && <p>正在加载文章…</p>}
       {ready && (
         <form onSubmit={save} className="space-y-6">
           <section className="rounded-[24px] border border-base-300 bg-surface px-5 py-6 shadow-[0_12px_40px_#203b3008] sm:px-8 sm:py-8">
```
{% endraw %}

### 7. `server/app.test.ts`

先保留普通用户的拒绝断言，再提升第二个测试账号。让 B 带正确版本号修改 A 的文章，才能排除版本冲突造成的假通过。

{% raw %}
```diff
diff --git a/server/app.test.ts b/server/app.test.ts
index a99dad7..7ea6078 100644
--- a/server/app.test.ts
+++ b/server/app.test.ts
@@ -5,7 +5,7 @@ import { Client, Pool } from "pg";
 import request from "supertest";
 import { createDatabase } from "./db";
 import { createApp } from "./app";
-import { UserEntity } from "./entities";
+import { ArticleEntity, UserEntity } from "./entities";

 test("PostgreSQL integration: authentication, session, CSRF, RBAC, CRUD and comments", async () => {
   const base = new URL(process.env.DATABASE_URL!);
@@ -182,6 +182,67 @@ test("PostgreSQL integration: authentication, session, CSRF, RBAC, CRUD and comm
       .set("Origin", origin)
       .set("X-CSRF-Token", otherToken)
       .expect(204);
+    // 保留前面普通用户的拒绝断言，再验证两名管理员之间的边界。
+    const mine = "/api/admin/articles";
+    const articles = db.getRepository(ArticleEntity);
+    const users = db.getRepository(UserEntity);
+    const owner = await users.findOneByOrFail({ email: "reader@example.com" });
+    const second = await users.findOneByOrFail({ email: "other@example.com" });
+    const target = mine + "/" + article.id;
+    const write = "/api/articles/" + article.id;
+    await anonymous.get(mine).expect(401);
+    await other.get(target).expect(403);
+    await users.update({ id: second.id }, { role: "admin" });
+    const headersA = { Origin: origin, "X-CSRF-Token": token };
+    const headersB = { Origin: origin, "X-CSRF-Token": otherToken };
+    const check = await user.get(target).expect(200);
+    assert.equal(check.body.version, 2);
+    assert.equal(check.body.content, payload.content);
+    assert.equal((await articles.findOneByOrFail({ id: article.id })).authorId, owner.id);
+    const secondPost = { ...payload, slug: "second-post", category: "其他", content: "唯一词春雪" };
+    await other.post("/api/articles").set(headersB)
+      .send({ ...secondPost, authorId: owner.id }).expect(400);
+    const created = await other.post("/api/articles").set(headersB)
+      .send(secondPost).expect(201);
+    assert.equal((await articles.findOneByOrFail({ id: created.body.id })).authorId, second.id);
+    await other.get(mine + "/" + created.body.id).expect(200);
+    await other.get(target).expect(404);
+    await other.get(mine + "/invalid").expect(400);
+    await other.put(write).set(headersB)
+      .send({ ...payload, title: "不应写入", version: 2 }).expect(404);
+    await other.delete(write).set(headersB).expect(404);
+    await user.put(write).set(headersA)
+      .send({ ...payload, authorId: second.id, version: 2 }).expect(400);
+    const saved = await articles.findOneByOrFail({ id: article.id });
+    assert.equal(saved.title, "已修改");
+    assert.equal(saved.version, 2);
+    assert.equal(saved.authorId, owner.id);
+    assert.equal((await anonymous.get(write + "/comments")).body.total, 1);
+    const publicPost = await anonymous.get("/api/articles/second-post").expect(200);
+    assert.equal(publicPost.body.authorId, undefined);
+    assert.equal((await user.get(mine).query({ q: "唯一词春雪" })).body.total, 0);
+    assert.equal((await other.get(mine).query({ q: "唯一词春雪" })).body.total, 1);
+    assert.equal((await user.get(mine).query({ category: "其他" })).body.total, 0);
+    assert.deepEqual((await user.get("/api/admin/categories")).body,
+      [{ name: payload.category, count: 1 }]);
+    const old = await articles.save({ ...payload, slug: "legacy", authorId: null });
+    await anonymous.get("/api/articles/legacy").expect(200);
+    await user.get(mine + "/" + old.id).expect(404);
+    await other.get(mine + "/" + old.id).expect(404);
+    const firstPage = await user.get(mine).expect(200);
+    assert.equal(firstPage.body.total, 1);
+    assert.equal(firstPage.body.items[0].id, article.id);
+    assert.equal(firstPage.body.items[0].content, undefined);
+    for (let i = 0; i < 10; i++)
+      await articles.save({ ...payload, slug: "extra-" + i, authorId: owner.id });
+    const page2 = await user.get(mine + "?page=2").expect(200);
+    assert.equal(page2.body.total, 11);
+    assert.equal(page2.body.items.length, 1);
+    assert.equal((await other.get(mine)).body.total, 1);
+    assert.equal((await anonymous.get("/api/articles")).body.total, 13);
+    await other.delete("/api/articles/" + created.body.id).set(headersB).expect(204);
+    await other.get(mine + "/" + created.body.id).expect(404);
+
     r = await user.get("/api/auth/session");
     const savedCookie = r.headers["set-cookie"][0].split(";")[0];
     await service.close();
```
{% endraw %}

### 8. `docs/api-docs/openapi.json`

完整 JSON 增加三条管理读取接口，更新写入契约。

{% raw %}
```diff
diff --git a/docs/api-docs/openapi.json b/docs/api-docs/openapi.json
index dfc1c33..7b2a2d9 100644
--- a/docs/api-docs/openapi.json
+++ b/docs/api-docs/openapi.json
@@ -2,7 +2,7 @@
   "openapi": "3.0.3",
   "info": {
     "title": "NextBlog API",
-    "version": "2026-11-30",
+    "version": "2026-12-17",
     "description": "对应当前Express源码；认证使用Session Cookie，不使用Bearer JWT。写请求需同源Origin及匿名/已登录Session对应的CSRF。"
   },
   "servers": [
@@ -521,7 +521,7 @@
       "post": {
         "operationId": "createArticle",
         "summary": "管理员发布文章",
-        "description": "必须已登录且role=admin；注册用户默认无此权限。",
+        "description": "管理员创建，服务端写入当前账号 ID。请求不能指定作者。",
         "tags": [
           "文章与评论"
         ],
@@ -704,7 +704,7 @@
       "put": {
         "operationId": "updateArticle",
         "summary": "管理员按id和version修改文章",
-        "description": "version为读取时版本；条件更新失败返回409，成功version递增。",
+        "description": "仅限本人。版本过期返回409，文章不存在或非本人返回404。",
         "tags": [
           "文章与评论"
         ],
@@ -784,6 +784,16 @@
                 }
               }
             }
+          },
+          "404": {
+            "description": "资源不存在",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
           }
         },
         "parameters": [
@@ -812,7 +822,7 @@
       "delete": {
         "operationId": "deleteArticle",
         "summary": "管理员按id删除文章及评论",
-        "description": "",
+        "description": "仅限本人。非本人或不存在返回404。",
         "tags": [
           "文章与评论"
         ],
@@ -1173,6 +1183,250 @@
           }
         ]
       }
+    },
+    "/admin/articles": {
+      "get": {
+        "operationId": "myArticles",
+        "summary": "本人的文章列表",
+        "description": "仅管理员访问，仅返回当前作者的数据。",
+        "tags": [
+          "文章与评论"
+        ],
+        "security": [
+          {
+            "sessionCookie": []
+          }
+        ],
+        "responses": {
+          "200": {
+            "description": "成功",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Articles"
+                }
+              }
+            }
+          },
+          "500": {
+            "description": "服务异常",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          },
+          "400": {
+            "description": "输入格式、字段或验证码错误",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          },
+          "401": {
+            "description": "未登录或邮箱密码错误",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          },
+          "403": {
+            "description": "Origin/CSRF错误或无权限",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          }
+        },
+        "parameters": [
+          {
+            "name": "q",
+            "in": "query",
+            "required": false,
+            "schema": {
+              "type": "string",
+              "maxLength": 100,
+              "default": ""
+            }
+          },
+          {
+            "name": "category",
+            "in": "query",
+            "required": false,
+            "schema": {
+              "type": "string",
+              "maxLength": 40,
+              "default": ""
+            }
+          },
+          {
+            "name": "page",
+            "in": "query",
+            "required": false,
+            "schema": {
+              "type": "integer",
+              "minimum": 1,
+              "default": 1
+            }
+          }
+        ]
+      }
+    },
+    "/admin/categories": {
+      "get": {
+        "operationId": "myCategories",
+        "summary": "本人的分类计数",
+        "description": "仅管理员访问，仅返回当前作者的数据。",
+        "tags": [
+          "文章与评论"
+        ],
+        "security": [
+          {
+            "sessionCookie": []
+          }
+        ],
+        "responses": {
+          "200": {
+            "description": "成功",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Categories"
+                }
+              }
+            }
+          },
+          "500": {
+            "description": "服务异常",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          },
+          "401": {
+            "description": "未登录或邮箱密码错误",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          },
+          "403": {
+            "description": "Origin/CSRF错误或无权限",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          }
+        }
+      }
+    },
+    "/admin/articles/{id}": {
+      "get": {
+        "operationId": "myArticle",
+        "summary": "本人文章编辑详情",
+        "description": "仅管理员访问，仅返回当前作者的数据。",
+        "tags": [
+          "文章与评论"
+        ],
+        "security": [
+          {
+            "sessionCookie": []
+          }
+        ],
+        "responses": {
+          "200": {
+            "description": "成功",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Article"
+                }
+              }
+            }
+          },
+          "500": {
+            "description": "服务异常",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          },
+          "404": {
+            "description": "资源不存在",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          },
+          "400": {
+            "description": "输入格式、字段或验证码错误",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          },
+          "401": {
+            "description": "未登录或邮箱密码错误",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          },
+          "403": {
+            "description": "Origin/CSRF错误或无权限",
+            "content": {
+              "application/json": {
+                "schema": {
+                  "$ref": "#/components/schemas/Error"
+                }
+              }
+            }
+          }
+        },
+        "parameters": [
+          {
+            "name": "id",
+            "in": "path",
+            "required": true,
+            "schema": {
+              "type": "string",
+              "format": "uuid"
+            }
+          }
+        ]
+      }
     }
   },
   "components": {
```
{% endraw %}

### 9. `docs/api-docs/openapi.yaml`

教学 YAML 仍属于节选，加入管理读取和版本冲突的区分。

{% raw %}
```diff
diff --git a/docs/api-docs/openapi.yaml b/docs/api-docs/openapi.yaml
index 54c1660..f298d9f 100644
--- a/docs/api-docs/openapi.yaml
+++ b/docs/api-docs/openapi.yaml
@@ -1,12 +1,12 @@
 openapi: 3.0.3
 info:
   title: NextBlog API（契约优先 YAML 教学版）
-  version: 2026-12-01
+  version: "2026-12-17"
   description: |
     基于 NextBlog Express + TypeORM 后端的核心业务契约示例。
     - 认证方式：HttpOnly Session Cookie（fieldnotes.sid），不使用 Bearer JWT。
     - 写请求保护：所有非 GET/HEAD/OPTIONS 请求必须同源，并携带 X-CSRF-Token。
-    - 完整 15 个接口定义见 /assets/downloads/nextblog-api-quality/openapi.json。
+    - 完整契约见同目录 openapi.json。

 servers:
   - url: http://localhost:3000/api
@@ -161,7 +161,7 @@ paths:
       summary: 管理员更新文章（乐观锁版本控制）
       description: |
         仅管理员可调用。请求体必须携带当前读到的 version。
-        若数据库中的 version 已变化或文章已被删除，返回 409 冲突，前端应保留用户草稿并提示重新加载。
+        仅作者可修改。版本过期返回 409 并保留草稿，非本人或不存在返回 404。
       tags: [文章]
       security:
         - sessionCookie: []
@@ -193,9 +193,114 @@ paths:
           $ref: '#/components/responses/UnauthorizedError'
         '403':
           $ref: '#/components/responses/ForbiddenError'
+        '404':
+          description: 非本人或不存在
         '409':
           $ref: '#/components/responses/ConflictError'

+  /admin/articles:
+    get:
+      operationId: myArticles
+      summary: 本人的文章列表
+      description: 仅管理员访问，仅返回当前作者的数据。
+      tags:
+      - 文章与评论
+      security:
+      - sessionCookie: []
+      responses:
+        '200':
+          description: 本人的文章列表
+          content:
+            application/json:
+              schema:
+                $ref: '#/components/schemas/ArticleListResponse'
+        '401':
+          description: 未登录
+        '403':
+          description: 非管理员
+        '400':
+          description: 参数错误
+      parameters:
+      - name: q
+        in: query
+        description: 关键词模糊匹配标题、摘要或正文
+        schema:
+          type: string
+          maxLength: 100
+          default: ''
+      - name: category
+        in: query
+        description: 按分类精确筛选
+        schema:
+          type: string
+          maxLength: 40
+          default: ''
+      - name: page
+        in: query
+        description: 页码，从 1 开始
+        schema:
+          type: integer
+          minimum: 1
+          default: 1
+  /admin/categories:
+    get:
+      operationId: myCategories
+      summary: 本人的分类计数
+      description: 仅管理员访问，仅返回当前作者的数据。
+      tags:
+      - 文章与评论
+      security:
+      - sessionCookie: []
+      responses:
+        '200':
+          description: 本人的分类计数
+          content:
+            application/json:
+              schema:
+                type: array
+                items:
+                  type: object
+                  properties:
+                    name:
+                      type: string
+                    count:
+                      type: integer
+        '401':
+          description: 未登录
+        '403':
+          description: 非管理员
+  /admin/articles/{id}:
+    get:
+      operationId: myArticle
+      summary: 本人文章编辑详情
+      description: 仅管理员访问，仅返回当前作者的数据。
+      tags:
+      - 文章与评论
+      security:
+      - sessionCookie: []
+      responses:
+        '200':
+          description: 本人文章编辑详情
+          content:
+            application/json:
+              schema:
+                $ref: '#/components/schemas/Article'
+        '401':
+          description: 未登录
+        '403':
+          description: 非管理员
+        '404':
+          description: 非本人或不存在
+        '400':
+          description: 参数错误
+      parameters:
+      - name: id
+        in: path
+        required: true
+        schema:
+          type: string
+          format: uuid
+
 components:
   securitySchemes:
     sessionCookie:
```
{% endraw %}

### 10. `docs/api-docs/markdown-api-handbook.md`

在手册中区分 404 与 409。

{% raw %}
```diff
diff --git a/docs/api-docs/markdown-api-handbook.md b/docs/api-docs/markdown-api-handbook.md
index b10e7c6..d16ff4a 100644
--- a/docs/api-docs/markdown-api-handbook.md
+++ b/docs/api-docs/markdown-api-handbook.md
@@ -16,7 +16,7 @@
 - **严格输入校验**：写接口使用 Zod `.strict()`，多传未定义字段将返回 `400`。
 - **错误响应格式**：统一为 `{ "message": "说明文案" }`；仅 `400` Zod 校验失败时附带 `details: string[]`。

-## 2. 全部 15 个接口总览
+## 2. 全部 18 个接口总览

 | 分组 | 方法与路径 | 身份要求 | 成功状态码 | 核心说明 |
 | --- | --- | --- | --- | --- |
@@ -29,9 +29,12 @@
 | 文章 | `GET /api/articles` | 公开 | `200` | 分页检索文章摘要（每页 10 条，不含 `content`） |
 | 文章 | `GET /api/categories` | 公开 | `200` | 按分类统计文章数量，返回 `{ name, count }[]` |
 | 文章 | `GET /api/articles/:slug` | 公开 | `200` | 按 `slug` 获取完整文章详情（含 `content`） |
-| 文章 | `POST /api/articles` | 管理员 + CSRF | `201` | 创建新文章 |
-| 文章 | `PUT /api/articles/:id` | 管理员 + CSRF | `200` | 按 UUID 乐观锁更新文章，需携带旧 `version`，冲突返回 `409` |
-| 文章 | `DELETE /api/articles/:id` | 管理员 + CSRF | `204` | 按 UUID 删除文章 |
+| 管理 | `GET /api/admin/articles` | 管理员 | `200` | 本人分页列表 |
+| 管理 | `GET /api/admin/categories` | 管理员 | `200` | 本人分类计数 |
+| 管理 | `GET /api/admin/articles/:id` | 管理员 | `200` | 本人编辑详情，非本人或不存在返回 404 |
+| 文章 | `POST /api/articles` | 管理员 + CSRF | `201` | 创建文章，服务端指定当前作者 |
+| 文章 | `PUT /api/articles/:id` | 管理员 + CSRF | `200` | 仅按本人 UUID 和文章 ID 更新，非本人或不存在返回 404，需携带旧 `version`，冲突返回 `409` |
+| 文章 | `DELETE /api/articles/:id` | 管理员 + CSRF | `204` | 仅允许删除本人文章，非本人或不存在返回 404 |
 | 评论 | `GET /api/articles/:id/comments` | 公开 | `200` | 按文章 UUID 分页获取评论（每页 30 条，附带 `username`） |
 | 评论 | `POST /api/articles/:id/comments` | 已登录用户 + CSRF | `201` | 发表评论（每分钟最多 10 次），返回不含 `username` 的评论实体 |
 | 评论 | `DELETE /api/comments/:id` | 作者或管理员 + CSRF | `204` | 删除评论 |
@@ -55,8 +58,8 @@
 ### 3.3 管理员编辑乐观锁（409 冲突约定）

 - `PUT /api/articles/:id` 路径参数使用文章 **UUID**（区别于详情接口的 `slug`），请求体除文章表单外必须附带读取时的 `version`。
-- 后端以原子条件 `WHERE id = :id AND version = :version` 执行更新并将 `version + 1`。
-- 若返回 `409`，说明期间已有其他人修改或删除该文章；前端必须保留管理员当前编辑框里的草稿内容并提示重新加载比对，**不可自动重试覆盖**。
+- 后端以原子条件 `WHERE id = :id AND "authorId" = :authorId AND version = :version` 执行更新并将 `version + 1`。
+- 若返回 `409`，先区分版本过期和 slug 重复，非本人或已删除返回 404；前端必须保留管理员当前编辑框里的草稿内容并提示重新加载比对，**不可自动重试覆盖**。

 ### 3.4 评论列表与发表响应差异

```
{% endraw %}

### 11. `public/api-docs/openapi.json`

运行时 Swagger 和 Scalar 读取这一份，与第 8 节完全相同。

完整文件和补丁均已包含这份副本。手写时可以在项目根目录执行下面的同步命令。

```powershell
Copy-Item -LiteralPath docs/api-docs/openapi.json -Destination public/api-docs/openapi.json
```

### 12. `public/api-docs/openapi.yaml`

公开下载的 YAML 与第 9 节完全相同。

完整文件和补丁均已包含这份副本。手写时可以在项目根目录执行下面的同步命令。

```powershell
Copy-Item -LiteralPath docs/api-docs/openapi.yaml -Destination public/api-docs/openapi.yaml
```

### 13. `public/api-docs/index.html`

更新接口总数。

{% raw %}
```diff
diff --git a/public/api-docs/index.html b/public/api-docs/index.html
index 61984c1..22dee13 100644
--- a/public/api-docs/index.html
+++ b/public/api-docs/index.html
@@ -90,7 +90,7 @@
   <div class="wrap">
     <h1>NextBlog 接口文档中心（3 种写法演示）</h1>
     <p class="sub">
-      与 NextBlog 本地服务（<code>http://localhost:3000</code>）同源运行，可直接浏览全部 15 个接口契约或使用内置 CSRF 拦截器进行同源联调。
+      与 NextBlog 本地服务（<code>http://localhost:3000</code>）同源运行，可直接浏览全部 18 个接口契约或使用内置 CSRF 拦截器进行同源联调。
     </p>

     <div class="grid">
@@ -131,7 +131,7 @@

     <div class="foot">
       <strong>原始规范文件：</strong>
-      <a href="./openapi.json" target="_blank" rel="noopener">完整 openapi.json（15 个接口）</a> ·
+      <a href="./openapi.json" target="_blank" rel="noopener">完整 openapi.json（18 个接口）</a> ·
       <a href="./openapi.yaml" target="_blank" rel="noopener">教学版 openapi.yaml</a><br />
       <strong>配套文档目录：</strong>仓库内 <code>docs/api-docs/</code>（包含 5 篇分章节教程与完整 Markdown 接口手册）。
     </div>
```
{% endraw %}

### 14. `public/api-docs/way3-markdown-portal.html`

修正交互手册里对越权、删除和过期版本的提示。

{% raw %}
```diff
diff --git a/public/api-docs/way3-markdown-portal.html b/public/api-docs/way3-markdown-portal.html
index 42b729e..4f13b69 100644
--- a/public/api-docs/way3-markdown-portal.html
+++ b/public/api-docs/way3-markdown-portal.html
@@ -439,7 +439,8 @@
           errors: [
             { code: '401', reason: '未登录', action: '跳转登录页' },
             { code: '403', reason: '非管理员角色，或 Origin/CSRF 校验失败', action: '区分提示权限不足或刷新令牌' },
-            { code: '409', reason: 'version 已过期、文章已删除或 slug 与其他文章重复', action: '保留用户草稿，提示重新加载文章比对差异' }
+            { code: '404', reason: '文章不存在或非本人创作', action: '返回个人管理列表' },
+            { code: '409', reason: 'version 已过期或 slug 与其他文章重复', action: '保留用户草稿，提示重新加载文章比对差异' }
           ],
           examples: {
             curl: "curl -X PUT http://localhost:3000/api/articles/4e6f2c10-1111-4222-8333-444455556666 \\\n  -b cookies.txt \\\n  -H 'Origin: http://localhost:3000' \\\n  -H 'Content-Type: application/json' \\\n  -H 'X-CSRF-Token: <ADMIN_CSRF>' \\\n  -d '{\"title\":\"新标题\",\"slug\":\"learning-typeorm\",\"excerpt\":\"新摘要\",\"category\":\"后端工程\",\"content\":\"# 正文\",\"version\":2}'",
```
{% endraw %}

## 哪些结果已经验证

在独立副本完成 TypeScript 类型检查，并运行 server/app.test.ts 的 PostgreSQL 集成测试。补丁在干净基线上通过 git apply --check，应用后逐文件与源码包一致。以上验证不包含真实浏览器换号、完整生产构建或真实旧文章回填。

建议最后打开两个独立浏览器配置，分别登录两位管理员。先让 A 和 B 的文章都包含同一个词，再用只出现在 B 正文中的词搜索。A 应先看到自己的文章，第二次得到空列表。最后试一次 A 在两个标签页保存同一篇，第二次应保留草稿并提示版本冲突。

---

[设计思路]({% post_url 2026-12-17-nextblog-ownership-design %}) · [动手练习]({% post_url 2026-12-17-nextblog-ownership-workshop %}) · **完整参考代码**
