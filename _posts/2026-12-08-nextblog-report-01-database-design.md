---
layout: post
title: NextBlog 项目汇报（一）：PostgreSQL 数据库表设计、ER 模型、迁移与并发事务
date: 2026-12-08 09:01:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/项目汇报与详设
description: 详尽拆解 NextBlog 的 PostgreSQL 18 数据库设计：5 张表的 ER 关系图、逐列类型与约束规范、索引策略、TypeORM 迁移管理、乐观锁与行锁事务机制，以及浏览器端 localStorage 状态契约。
keywords: PostgreSQL, TypeORM, 数据库设计, ER图, 乐观锁, 行锁事务, 迁移脚本, NextBlog
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

数据层是全栈应用一致性的最后一道底线。NextBlog 后端使用 **PostgreSQL 18** 配合 **TypeORM（`synchronize: false` 显式迁移模式）**，共设计 **5 张数据表**，所有表结构变更均通过幂等可回滚的迁移脚本管控，杜绝生产环境自动改表风险。

同时，对于无需强登录态的客户端偏好与高频浏览辅助状态，项目采用浏览器端 `localStorage` 作为轻量状态层，实现职责清晰的数据分层。

---

## 1. 数据库整体 ER 关系图

{% raw %}
```mermaid
erDiagram
    USERS ||--o{ COMMENTS : "发表 (userId -> id, ON DELETE CASCADE)"
    ARTICLES ||--o{ COMMENTS : "包含 (articleId -> id, ON DELETE CASCADE)"
    USERS {
        uuid id PK "gen_random_uuid()"
        varchar_40 username "NOT NULL, 昵称 2..40"
        varchar_255 email UK "NOT NULL, 小写唯一邮箱"
        varchar_255 passwordHash "NOT NULL, bcrypt(12)"
        varchar_10 role "DEFAULT user, CHECK(user|admin)"
        timestamptz createdAt "DEFAULT now()"
    }
    ARTICLES {
        uuid id PK "gen_random_uuid()"
        varchar_120 slug UK "NOT NULL, URL 唯一标识"
        varchar_160 title "NOT NULL, 文章标题"
        varchar_500 excerpt "NOT NULL, 摘要"
        text content "NOT NULL, Markdown 正文"
        varchar_40 category "NOT NULL, 分类名"
        timestamptz createdAt "DEFAULT now()"
        timestamptz updatedAt "DEFAULT now()"
        integer version "DEFAULT 1, 乐观锁版本号"
    }
    COMMENTS {
        uuid id PK "gen_random_uuid()"
        uuid articleId FK "NOT NULL, 关联 articles.id"
        uuid userId FK "NOT NULL, 关联 users.id"
        text content "NOT NULL, 评论内容"
        timestamptz createdAt "DEFAULT now()"
    }
    SESSIONS {
        varchar sid PK "express-session 会话 ID"
        json sess "NOT NULL, userId + csrf + cookie"
        timestamp_6 expire "NOT NULL, 过期时间(索引)"
    }
    REGISTRATION_CODES {
        varchar_255 email PK "注册邮箱主键"
        uuid nonce "NOT NULL, 本次发送随机盐"
        varchar_64 digest "NULL, HMAC-SHA256 摘要"
        timestamptz expires_at "NULL, 5 分钟过期时间"
        integer attempts "DEFAULT 0, 试错次数上限 5"
        timestamptz sent_at "NOT NULL, 最近发送时间(索引)"
        timestamptz window_at "NOT NULL, 1 小时滑动窗口起点"
        integer sends "DEFAULT 1, 窗口内累计发码次数"
    }
```
{% endraw %}

> **说明**：`sessions` 与 `registration_codes` 为独立安全和会话支撑表，刻意不与 `users` 建立外键约束——匿名访客尚未注册时也需要持有 Session（用于获取初始 `csrf` 令牌）与注册验证码记录。

---

## 2. 逐表详细设计规格

### 2.1 `users`（用户表）

对应实体：`UserEntity`（`server/entities.ts`）；迁移来源：`Initial1795000000000`（`server/migration.ts`）。

| 字段名 | PostgreSQL 类型 | 约束与默认值 | 业务语义与安全设计 |
| --- | --- | --- | --- |
| `id` | `uuid` | `PRIMARY KEY DEFAULT gen_random_uuid()` | 全局不可预测主键，避免自增 ID 暴露用户规模 |
| `username` | `varchar(40)` | `NOT NULL` | 显示昵称，注册时由 Zod 限制 2..40 字符 |
| `email` | `varchar(255)` | `NOT NULL UNIQUE` | 登录与注册唯一凭证，入库前统一 `trim().toLowerCase()` |
| `"passwordHash"` | `varchar(255)` | `NOT NULL` | `bcryptjs` 12 轮加盐哈希，密码入口限制 UTF-8 ≤ 72 字节防截断 |
| `role` | `varchar(10)` | `NOT NULL DEFAULT 'user' CHECK (role IN ('user','admin'))` | 数据库级枚举守卫；所有公开注册固定写死 `'user'`，管理员仅由 CLI `pnpm admin <email>` 提权 |
| `"createdAt"` | `timestamptz` | `NOT NULL DEFAULT now()` | 带时区的注册创建时间 |

---

### 2.2 `articles`（文章表）

对应实体：`ArticleEntity`（`server/entities.ts`）；迁移来源：`Initial1795000000000`。

| 字段名 | PostgreSQL 类型 | 约束与默认值 | 业务语义与工程设计 |
| --- | --- | --- | --- |
| `id` | `uuid` | `PRIMARY KEY DEFAULT gen_random_uuid()` | 后台编辑/删除/评论外键引用的稳定主键，改 `slug` 不影响关联 |
| `slug` | `varchar(120)` | `NOT NULL UNIQUE` | 面向读者的语义化 URL 标识，正则强制 `^[a-z0-9]+(?:-[a-z0-9]+)*$` |
| `title` | `varchar(160)` | `NOT NULL` | 文章标题，支持列表 `ILIKE` 模糊搜索 |
| `excerpt` | `varchar(500)` | `NOT NULL` | 列表卡片摘要（允许空字符串，最大 500 字） |
| `content` | `text` | `NOT NULL` | Markdown 正文（含 GFM 表格与 Mermaid 块，入口上限 200,000 字符） |
| `category` | `varchar(40)` | `NOT NULL` | 单一分类名，`GET /api/categories` 按此字段 `GROUP BY` 聚合统计 |
| `"createdAt"` | `timestamptz` | `NOT NULL DEFAULT now()` | 文章发布时间，列表查询按 `"createdAt" DESC, id ASC` 稳定排序 |
| `"updatedAt"` | `timestamptz` | `NOT NULL DEFAULT now()` | 最近更新时间（TypeORM `updateDate: true`） |
| `version` | `integer` | `NOT NULL DEFAULT 1` | **乐观锁版本号**：每次 `PUT /api/articles/:id` 原子递增 `version + 1` |

---

### 2.3 `comments`（评论表）

对应实体：`CommentEntity`（`server/entities.ts`）；迁移来源：`Initial1795000000000`。

| 字段名 | PostgreSQL 类型 | 约束与默认值 | 业务语义与工程设计 |
| --- | --- | --- | --- |
| `id` | `uuid` | `PRIMARY KEY DEFAULT gen_random_uuid()` | 评论主键，用于删除鉴权定位 |
| `"articleId"` | `uuid` | `NOT NULL REFERENCES articles(id) ON DELETE CASCADE` | 所属文章外键，删除文章时自动级联清理全部评论 |
| `"userId"` | `uuid` | `NOT NULL REFERENCES users(id) ON DELETE CASCADE` | 评论作者外键，删除用户时自动级联清理 |
| `content` | `text` | `NOT NULL` | 纯文本评论内容（1..2000 字符，前端 `whitespace-pre-wrap` 安全渲染防 XSS） |
| `"createdAt"` | `timestamptz` | `NOT NULL DEFAULT now()` | 发表时间，按倒序分页展示（每页 30 条） |

**索引设计**：
- `comments_article_idx ON comments("articleId", "createdAt")`：精准覆盖详情页按文章拉取并按时间排序的分页查询，避免全表扫描。

---

### 2.4 `sessions`（服务端持久化会话表）

维护组件：`connect-pg-simple`（配置 `createTableIfMissing: false`，严格由迁移脚本建表）；迁移来源：`Initial1795000000000`。

| 字段名 | PostgreSQL 类型 | 约束与默认值 | 业务语义与工程设计 |
| --- | --- | --- | --- |
| `sid` | `varchar` | `NOT NULL PRIMARY KEY` | 对应 Cookie `fieldnotes.sid` 中的签名会话标识 |
| `sess` | `json` | `NOT NULL` | 存储 `{ cookie, csrf, userId? }`；匿名访问时也保存 `csrf` 令牌 |
| `expire` | `timestamp(6)` | `NOT NULL` | 会话绝对过期时间（配置 `rolling: true` + `maxAge: 7 天`） |

**索引设计**：
- `sessions_expire_idx ON sessions(expire)`：加速 `connect-pg-simple` 后台定期清理过期会话。

---

### 2.5 `registration_codes`（邮箱验证码与限流状态表）

操作模块：`server/registration.ts`（原生参数化 SQL 操作）；迁移来源：`RegistrationCodes1795392000000`（`server/registration-migration.ts`）。

| 字段名 | PostgreSQL 类型 | 约束与默认值 | 业务语义与安全设计 |
| --- | --- | --- | --- |
| `email` | `varchar(255)` | `PRIMARY KEY` | 以邮箱为主键，天然保证同邮箱只有一条有效配额/验证记录，便于行锁控制 |
| `nonce` | `uuid` | `NOT NULL` | 每次重新发码生成的随机 UUID，防止旧码摘要碰撞与跨请求篡改 |
| `digest` | `varchar(64)` | `NULL` | `HMAC-SHA256` 64 位十六进制摘要；发码前与消费后置 `NULL`，**数据库永不落明文验证码** |
| `expires_at` | `timestamptz` | `NULL` | 验证码有效期（发码成功后写入 `now + 5 分钟`） |
| `attempts` | `integer` | `NOT NULL DEFAULT 0` | 当前验证码连续输错次数，达到 `5` 次即锁定失效 |
| `sent_at` | `timestamptz` | `NOT NULL` | 最近一次发码时间，用于 `60 秒` 冷却检查与 24 小时历史清理 |
| `window_at` | `timestamptz` | `NOT NULL` | 每小时限额的滑动窗口起点时间 |
| `sends` | `integer` | `NOT NULL DEFAULT 1` | 当前 1 小时窗口内已发送次数（上限 `5` 次） |

**索引设计**：
- `registration_codes_cleanup_idx ON registration_codes(sent_at)`：加速发码前清理超过 24 小时记录的 `DELETE FROM registration_codes WHERE sent_at < $1`。

---

## 3. 数据库迁移与数据源配置（`server/db.ts`）

NextBlog 显式关闭了 `synchronize: false`，所有表结构通过 `DataSource` 显式注册迁移类执行：

{% raw %}
```ts
// server/db.ts
export function createDatabase(url = process.env.DATABASE_URL) {
  if (!url) throw new Error("请在 .env 中设置 DATABASE_URL");
  return new DataSource({
    type: "postgres",
    url,
    entities: [UserEntity, ArticleEntity, CommentEntity],
    migrations: [Initial1795000000000, RegistrationCodes1795392000000],
    synchronize: false,
    logging: false,
  });
}
```
{% endraw %}

运维命令（`server/manage.ts`）：
- `pnpm db:migrate`：执行所有未应用的 TypeORM 迁移；
- `pnpm db:seed`：幂等导入 `src/lib/posts.ts` 中的示例文章（通过 `existsBy({ slug })` 防重复）；
- `pnpm admin <email>`：将指定已注册用户提权为 `admin`。

---

## 4. 三大核心并发与一致性设计

### 4.1 文章编辑乐观锁（Lost Update 防护）

当两个管理员标签页同时打开同一篇文章编辑时，后提交者若直接覆盖会静默丢失前者修改。NextBlog 在 `PUT /api/articles/:id` 中使用单条原子条件更新：

{% raw %}
```ts
const result = await db
  .getRepository(ArticleEntity)
  .createQueryBuilder()
  .update()
  .set({ ...input, version: () => "version + 1" })
  .where("id = :id AND version = :version", { id, version })
  .returning("*")
  .execute();
if (!result.affected) {
  res.status(409).json({ message: "文章已被修改或删除，请重新加载后编辑" });
  return;
}
```
{% endraw %}

- 更新成功时直接通过 PostgreSQL `RETURNING *` 返回包含新 `version` 的完整实体，省去二次查询；
- `affected === 0` 时返回 `409 Conflict`，前端保留当前草稿，提示管理员重新加载比对。

### 4.2 验证码发码：单 SQL 原子预留配额

若采用“先 `SELECT` 判断冷却时间，再 `UPDATE`”的两步写法，同邮箱在毫秒级并发请求下会绕过 60 秒冷却与每小时 5 次上限。`server/registration.ts` 将检查与写入合并为一条原子 `INSERT ... ON CONFLICT DO UPDATE ... WHERE ... RETURNING` 语句：

{% raw %}
```sql
INSERT INTO registration_codes(email, nonce, sent_at, window_at)
VALUES ($1, $2, $3, $3)
ON CONFLICT(email) DO UPDATE SET
  nonce = $2, digest = NULL, expires_at = NULL, attempts = 0, sent_at = $3,
  window_at = CASE WHEN registration_codes.window_at <= $3::timestamptz - interval '1 hour'
    THEN $3 ELSE registration_codes.window_at END,
  sends = CASE WHEN registration_codes.window_at <= $3::timestamptz - interval '1 hour'
    THEN 1 ELSE registration_codes.sends + 1 END
WHERE registration_codes.sent_at <= $3::timestamptz - interval '60 seconds'
  AND (registration_codes.sends < 5 OR registration_codes.window_at <= $3::timestamptz - interval '1 hour')
RETURNING email;
```
{% endraw %}

- **并发互斥**：PostgreSQL 行级写锁天然串行化同邮箱竞争，未满足冷却或小时配额时 `RETURNING` 返回空数组，直接抛出 `429`；
- **防凭据泄露与半成功态**：先将 `digest` 与 `expires_at` 置 `NULL` 预占名额，待 SMTP 真实发送成功后，再凭 `WHERE email = $1 AND nonce = $2` 回填摘要；若 SMTP 发送失败，名额已扣除且不留有效验证码。

### 4.3 验证码校验注册：`FOR UPDATE` 行锁事务

注册接口将“加锁读取验证码 → 校验过期/试错次数/摘要 → 创建用户 → 销毁摘要”封装在同一个数据库事务中：

- 通过 `SELECT * FROM registration_codes WHERE email = $1 FOR UPDATE` 锁定当前邮箱行，阻断并发重放同一验证码；
- **关键工程细节**：验证码输错时执行 `attempts = attempts + 1` 后**正常返回 `null` 提交事务**，待事务提交完毕后再在外部抛出 `RegistrationError(400)`！如果直接在事务内 `throw`，PostgreSQL 会回滚事务导致 `attempts` 计数失效，攻击者将获得无限爆破机会。

---

## 5. 浏览器端 `localStorage` 状态存储契约

对于跨刷新保持体验但不涉及服务端权限的数据，项目规范了 3 个 `localStorage` 键，并统一做了异常捕获与容错清洗：

| 存储键名 | 维护模块 | 数据结构 | 用途与容错策略 |
| --- | --- | --- | --- |
| `fieldnotes-theme` | `src/lib/theme.ts` / `theme-toggle.tsx` | `"fieldnotes"` \| `"fieldnotes-dark"` | 持久化深浅主题；首帧同步脚本先于 React 读取避免暗色闪屏，监听 `storage` 事件实现跨标签同步 |
| `fieldnotes.weather.history` | `src/lib/weather-history.ts` | `WeatherHistoryItem[]`（JSON 数组，上限 10 条） | 按 `locationId` 去重置顶保存最近查询的城市快照、温度与时间戳；解析时过滤脏项，监听 `storage` 跨标签同步 |
| `fieldnotes.weather.lastCity` | `src/components/weather-page.tsx` | 纯字符串城市名 | 旧版兼容键；新历史记录为空时自动回退读取该键，平滑升级无感迁移 |

---

## 6. 下一篇导览

数据层脉络已清晰，下一篇深入 Express 5 中间件流水线、全部 18 个 REST API 接口契约与后端服务模块实现：[后端与接口篇]({% post_url 2026-12-08-nextblog-report-02-api-design-and-backend %})。
