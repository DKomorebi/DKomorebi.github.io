---
layout: post
title: NextBlog 项目汇报（二）：Express 后端架构、18 个接口契约与核心业务实现
date: 2026-12-08 09:02:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/项目汇报与详设
description: 全面拆解 NextBlog Express 5 后端的中间件执行流水线、全局安全与错误映射规则、全部 18 个 REST API 详细契约（入参/鉴权/限流/响应/异常），以及注册邮件、和风天气 BFF 与运维启动模块的实现细节。
keywords: Express 5, REST API, Zod, CSRF, Session, 和风天气 BFF, Nodemailer, NextBlog
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

NextBlog 的后端独立部署于 `server/` 目录，以 Express 5 作为 HTTP 引擎，仅监听回环地址 `127.0.0.1:4000`，由 Next.js `next.config.ts` 的 `rewrites()` 负责同源转发 `/api/:path*`。

全后端共提供 **18 个 REST API 接口**，分为 5 大业务域：**系统健康（1）、和风天气代理（3）、认证与注册（5）、文章管理与阅读（6）、评论互动（3）**。

---

## 1. Express 5 中间件执行流水线

所有进入 `/api/*` 的请求严格按照以下顺序穿过安全、解析、会话与鉴权管道：

{% raw %}
```mermaid
flowchart LR
    Req["同源请求 /api/*"] --> Helmet["1. helmet() 安全响应头<br/>禁用 x-powered-by"]
    Helmet --> Json["2. express.json<br/>请求体上限 256kb"]
    Json --> NoStore["3. Cache-Control: no-store<br/>防止隐私接口被代理缓存"]
    NoStore --> Sess["4. express-session<br/>PostgreSQL Store (fieldnotes.sid)"]
    Sess --> Guard{"5. 非 GET/HEAD/OPTIONS?"}
    Guard -- "是(写请求)" --> Csrf["校验 Origin === APP_ORIGIN<br/>+ timingSafeEqual(X-CSRF-Token)"]
    Guard -- "否(读请求)" --> LoadUser["6. 若 session.userId 存在<br/>查询 users 挂载 req.account"]
    Csrf -- "通过" --> LoadUser
    Csrf -- "失败" --> E403["403 拒绝请求"]
    LoadUser --> Route["7. 路由级限流 / RBAC 守卫<br/>+ Zod 校验 + 业务逻辑"]
    Route -- "抛出异常" --> ErrMW["8. 统一错误处理中间件<br/>Registration/Weather/Zod/PG"]
    Route -- "成功" --> Res["JSON / 204 响应"]
```
{% endraw %}

### 全局约定与统一错误映射（`server/app.ts`）

- **响应格式统一**：错误统一返回 `{ "message": "中文提示" }`；仅 `400` Zod 参数校验失败附带 `details: string[]`。
- **异常映射优先级**（`server/app.ts` 第 445–478 行）：
  1. `RegistrationError` → 按业务状态码返回（`400` / `429` / `503`）；
  2. `WeatherError` → 按上游映射状态码返回（`400` / `404` / `429` / `502` / `503` / `504`）；
  3. `z.ZodError` → `400`，附加 `details: error.issues.map(i => path: message)`；
  4. PostgreSQL `23505`（唯一约束冲突）→ `409`（`"邮箱或文章标识已存在"`）；
  5. Express 解析 `status === 400 || 413` → 原状态码返回（`"请求格式错误或内容过大"`）；
  6. 其余未捕获异常 → 仅向控制台打印 `e.code ?? "internal"`（**绝不向客户端暴露堆栈或敏感凭据**），统一返回 `500`。

---

## 2. 全部 18 个 API 接口总览矩阵

| # | 分组 | 方法与路径 | 身份与安全要求 | 限流策略 | 成功码 | 核心职责 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 健康检查 | `GET /api/health` | 公开 | 无 | `200` | 执行 `SELECT 1` 验证 PostgreSQL 连通性 |
| 2 | 天气 BFF | `GET /api/weather/status` | 公开 | 无 | `200` | 返回和风天气配置状态与模式（不含密钥） |
| 3 | 天气 BFF | `GET /api/weather/cities` | 公开 | 60 次 / 1 分钟 | `200` | 按关键词检索匹配城市/区县及 `locationId` |
| 4 | 天气 BFF | `GET /api/weather` | 公开 | 60 次 / 1 分钟 | `200` | 聚合实时、24h 与 7d 预报，支持缓存与强制刷新 |
| 5 | 认证 | `GET /api/auth/session` | 公开 | 无 | `200` | 初始化/返回 `{ user, csrf }` |
| 6 | 认证 | `POST /api/auth/register/code` | Origin + CSRF | IP 10 次/时 + 邮箱 60s 冷却/5 次每时 | `200` | 发送 6 位邮箱验证码（5 分钟有效） |
| 7 | 认证 | `POST /api/auth/register` | Origin + CSRF | 30 次 / 15 分钟 | `201` | 事务校验验证码、建用户、轮换会话并登录 |
| 8 | 认证 | `POST /api/auth/login` | Origin + CSRF | 30 次 / 15 分钟 | `200` | 校验邮箱密码、防计时枚举、轮换会话 |
| 9 | 认证 | `POST /api/auth/logout` | Origin + CSRF | 无 | `204` | 销毁服务端会话并清除 `fieldnotes.sid` |
| 10 | 文章 | `GET /api/articles` | 公开 | 无 | `200` | 搜索 + 分类 + 分页（每页 10 条摘要，不含正文） |
| 11 | 文章 | `GET /api/categories` | 公开 | 无 | `200` | 按分类聚合文章数量 |
| 12 | 文章 | `GET /api/articles/:slug` | 公开 | 无 | `200` | 按 `slug` 获取单篇完整文章（含 `content`、`version`） |
| 13 | 文章 | `POST /api/articles` | 管理员 + Origin + CSRF | 无 | `201` | 发布新文章（Zod `.strict()` 校验） |
| 14 | 文章 | `PUT /api/articles/:id` | 管理员 + Origin + CSRF | 无 | `200` | 按 UUID + 乐观锁 `version` 更新文章 |
| 15 | 文章 | `DELETE /api/articles/:id` | 管理员 + Origin + CSRF | 无 | `204` | 按 UUID 删除文章（数据库级联删除评论） |
| 16 | 评论 | `GET /api/articles/:id/comments` | 公开 | 无 | `200` | 按文章 UUID 分页获取评论（每页 30 条，拼装作者昵称） |
| 17 | 评论 | `POST /api/articles/:id/comments` | 登录用户 + Origin + CSRF | 10 次 / 1 分钟 | `201` | 发表评论（1..2000 字符） |
| 18 | 评论 | `DELETE /api/comments/:id` | 作者或管理员 + Origin + CSRF | 无 | `204` | 删除单条评论 |

---

## 3. 分模块接口实现详设

### 3.1 健康检查与会话认证（6 个接口）

1. **`GET /api/health`**
   - 实现：`await db.query("SELECT 1")`，成功返回 `{ ok: true }`，数据库不可达时由全局错误中间件捕获并返回 `500`。
2. **`GET /api/auth/session`**
   - 实现：使用 `req.session.csrf ??= randomBytes(32).toString("hex")` 懒生成 64 位十六进制 CSRF 令牌。因 `saveUninitialized: false`，仅当 `req.session.csrf` 首次写入发生变更时才会持久化到 PostgreSQL `sessions` 表并下发 `fieldnotes.sid` Cookie。
   - 响应：`{ user: publicUser(req.account) | null, csrf: string }`（`publicUser` 严格裁剪只返回 `id/username/email/role`，永不暴露 `passwordHash`）。
3. **`POST /api/auth/register/code`**
   - 入参：`{ email }`（Zod `.strict()`，`trim().toLowerCase().email().max(255)`）。
   - 逻辑：调用 `registration.sendCode(email)`。若邮箱已注册，仍扣除配额但**不发邮件**且返回完全相同的脱敏成功文案，防止通过发码接口枚举已注册账号。
   - 响应：`200` `{ message: "若邮箱尚未注册，验证码将发送到该邮箱，5 分钟内有效；已有账号请直接登录。", retryAfter: 60 }`。
4. **`POST /api/auth/register`**
   - 入参（`.strict()`）：`email`、`username`（2..40）、`password`（10..72 且 UTF-8 ≤ 72 字节）、`confirmPassword`（与 `password` 相等）、`verificationCode`（`/^\d{6}$/`，保留前导零）。
   - 逻辑：`registration.register(input)` 行锁事务校验通过后，调用 `loginSession(req, user)` 重新生成 `sid` 与 `csrf`。
   - 响应：`201` `{ user, csrf }`。
5. **`POST /api/auth/login`**
   - 入参（`.strict()`）：`email`、`password`。
   - 防时序攻击设计：即使 `user` 不存在，仍使用一个固定合法的 12 轮占位哈希执行 `bcrypt.compare(input.password, dummyHash)`，拉平“邮箱不存在”与“密码错误”的响应时间差异。
   - 响应：`200` `{ user, csrf }`（新会话与新 `csrf`）；失败统一返回 `401` `{ message: "邮箱或密码错误" }`。
6. **`POST /api/auth/logout`**
   - 实现：`req.session.destroy(...)` 删除数据库会话行，并显式 `res.clearCookie("fieldnotes.sid", { httpOnly: true, sameSite: "lax", secure: !!options.production, path: "/" })`，返回 `204 No Content`。

---

### 3.2 文章管理与阅读（6 个接口）

1. **`GET /api/articles`**
   - 查询参数：`q`（默认 `""`，max 100）、`category`（默认 `""`，max 40）、`page`（正整数，默认 `1`）。
   - SQL 关键点：
     - 对 `q` 中的 LIKE 通配符进行转义：`q.replace(/[\\%_]/g, "\\$&")`，使用参数化 `ILIKE :q` 检索 `title`、`excerpt`、`content`；
     - 通过 `.select([...])` **刻意省略 `content` 正文字段**，大幅降低首页列表载荷体积；
     - 排序固定为 `ORDER BY a."createdAt" DESC, a.id ASC`，杜绝同秒发布文章翻页抖动；
     - 固定分页大小 `pageSize: 10`。
2. **`GET /api/categories`**
   - 实现：`SELECT a.category AS name, COUNT(*)::int AS count FROM articles a GROUP BY a.category ORDER BY a.category`。
3. **`GET /api/articles/:slug`**
   - 实现：按 `slug` 精确查找完整 `Article`（含 `content`、`version`），未找到返回 `404`。
4. **`POST /api/articles`**（`requireAdmin`）
   - 入参（`articleInput.strict()`）：`title`（1..160）、`slug`（`/^[a-z0-9]+(?:-[a-z0-9]+)*$/`，max 120）、`excerpt`（0..500）、`category`（1..40）、`content`（1..200000）。
   - 响应：`201` 返回已入库实体；`slug` 重复时 PostgreSQL `23505` 自动转为 `409`。
5. **`PUT /api/articles/:id`**（`requireAdmin`）
   - 路径参数：`id` 需通过 `z.string().uuid()` 校验；请求体为 `articleInput.extend({ version: z.number().int().positive() })`。
   - 乐观锁实现：`WHERE id = :id AND version = :version`，原子执行 `version = version + 1` 并 `RETURNING *`；未命中返回 `409`。
6. **`DELETE /api/articles/:id`**（`requireAdmin`）
   - 实现：校验 UUID 后执行删除，未命中返回 `404`，成功返回 `204`（评论由数据库外键 `ON DELETE CASCADE` 自动级联删除）。

---

### 3.3 评论互动（3 个接口）

1. **`GET /api/articles/:id/comments`**
   - 校验文章 UUID 与 `page`（默认 1，每页 30 条），按 `createdAt DESC` 分页查询后关联读取对应用户的 `username`（若用户记录缺失则安全回退 `"已注销用户"`）。
   - 响应：`{ items, total, page, pageSize: 30 }`。
2. **`POST /api/articles/:id/comments`**（`requireUser` + 单 IP 每分钟 10 次限流）
   - 校验文章 UUID、`content`（`trim().min(1).max(2000)`）以及文章是否存在（不存在返回 `404`），以 `req.account!.id` 落库，返回 `201`。
3. **`DELETE /api/comments/:id`**（`requireUser`）
   - 校验评论 UUID 与归属权限：`req.account!.role !== "admin" && comment.userId !== req.account!.id` 时返回 `403`（`"只能删除自己的评论"`），通过则删除并返回 `204`。

---

### 3.4 和风天气 BFF 代理（3 个接口，核心在 `server/weather.ts`）

1. **`GET /api/weather/status`**
   - 返回 `{ provider: "qweather", mode: "qweather" | "mock", configured, hostConfigured, mockFallback, cacheTtlMs, endpoints }`，彻底脱敏不返回任何密钥。
2. **`GET /api/weather/cities?q=<keyword>`**（60 次/分限流）
   - `q` 必填（1..60 字）。
   - 未配置 Key 且 `WEATHER_MOCK_FALLBACK !== "false"` 时检索内置 8 城演示数据；关闭回退则返回 `503`。
   - 已配置时请求 `${geoHost}/geo/v2/city/lookup?location=<q>&number=8&lang=zh`（请求头携带 `X-QW-Api-Key`），将和风 `204/404` 友好归并为空数组 `items: []`。
3. **`GET /api/weather?city=<name>&locationId=<id>&refresh=<0|1>`**（60 次/分限流）
   - Zod 校验：`locationId` 支持 6..12 位和风城市数字 ID 或 `经度,纬度` 坐标正则。
   - **缓存层**：内存 `Map`（容量上限 `MAX_CACHE_ENTRIES = 64`，满额 FIFO 淘汰最旧键，默认 TTL `600000ms` 即 10 分钟），同时按 `cacheKey`（`city:...` 或 `id:...`）与 `id:${resolvedCity.id}` 双键写入提升命中率；`refresh=1` 强制绕过缓存。
   - **并发聚合与优雅降级**：
     - 先确定 `resolvedCity`（无 `locationId` 时调 GeoAPI 查首项；有 `locationId` 时尝试补全元数据，补全失败不阻塞天气主流程）；
     - 通过 `Promise.allSettled` 并行请求 `/v7/weather/now`、`/v7/weather/24h`（截取前 12 小时）与 `/v7/weather/7d`（截取前 7 天）；
     - 仅实时天气 `now` 为强依赖；若 `24h` 或 `7d` 因订阅权限/网络失败，**自动降级保留实时天气并在 `warnings[]` 写入中文提示**。
   - **上游错误码精准映射（`mapQWeatherCode`）**：
     - `204/404` → `404`；`400` → `400`；`402/429` → `429`；
     - `401/403` → **`502`**（刻意不返回 `401`，避免前端误判为博客用户未登录）；
     - 请求超 8 秒（`AbortController`）→ `504`。

---

## 4. 关键基础服务实现细节

### 4.1 邮件投递安全配置（`server/mail.ts`）

- 未配置 `SMTP_HOST / SMTP_USER / SMTP_PASS / SMTP_FROM` 时返回 `undefined`，上层拒绝伪造成功并明确返回 `503`；
- 端口 `465` 自动启用隐式 TLS（`secure: true`），其他端口（如 `587`）强制 `requireTLS: true`（STARTTLS）；
- 显式禁用危险特性：`disableFileAccess: true`、`disableUrlAccess: true`，防止邮件内容触发 SSRF 或本地文件读取；
- 严格校验 `result.accepted.length > 0 && result.rejected.length === 0`，拒绝静默丢信。

### 4.2 服务启动与优雅停机（`server/index.ts` & `server/production.ts`）

- 生产环境通过 `server/production.ts` 统一注入 `NODE_ENV = "production"`，激活 `app.set("trust proxy", 1)` 与 `cookie.secure = true`；
- 监听 `SIGINT` 与 `SIGTERM` 信号，按顺序执行 `server.close()` → 停止接收新请求 → `close()` 关闭 Session Store 与 PostgreSQL Pool → `db.destroy()` 释放 TypeORM 连接 → `process.exit(0)`，杜绝连接泄漏与事务中断。

---

## 5. 下一篇导览

理解了全部 18 个后端接口之后，下一篇将逐一拆解前端 **11 个页面路由的详细设计、接口调用矩阵与 10+ 张交互时序图**：[页面详设与时序图篇]({% post_url 2026-12-08-nextblog-report-03-pages-and-sequence-diagrams %})。
