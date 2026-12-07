---
layout: post
title: NextBlog 项目汇报（三）：全站 11 个页面详细设计、接口调用矩阵与交互时序图
date: 2026-12-08 09:03:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/项目汇报与详设
description: 逐一拆解 NextBlog 全站 11 个前端路由与根布局的页面详细设计、权限守卫、交互状态机、接口调用矩阵，并附带 10 张覆盖全站所有业务流程的 Mermaid 时序图。
keywords: 页面详设, 时序图, Mermaid, Next.js App Router, 前后端联调, 乐观锁, 竞态防抖, NextBlog
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

本篇从“用户视角 + 网络通信视角”完整拆解 NextBlog 全站 **1 个全局根布局 + 11 个页面路由** 的详细设计。每一类页面均列出其渲染组件、权限边界、所调用的后端接口以及完整的 **Mermaid 时序图**，便于项目评审、接口联调与现场答辩直接展示。

---

## 1. 全站页面 × 接口调用总矩阵

| 页面路由 | 页面文件 | 核心业务组件 | 访问权限 | 调用的后端接口 | 本地状态 / 存储 |
| --- | --- | --- | --- | --- | --- |
| **全局外壳** | `src/app/layout.tsx` | `PageAtmosphere`、`SessionProvider`、`Header`、`ThemeToggle` | 全部路由共享 | `GET /api/auth/session`、`POST /api/auth/logout` | `localStorage: fieldnotes-theme` |
| `/` 首页 | `src/app/page.tsx` | `ArticleList` + `HomeHero` | 公开 | `GET /api/articles`、`GET /api/categories` | 无 |
| `/archive` 归档页 | `src/app/archive/page.tsx` | `ArticleList archive` | 公开 | `GET /api/articles`、`GET /api/categories` | 无 |
| `/posts/[slug]` 详情页 | `src/app/posts/[slug]/page.tsx` | `ArticleReader`、`Markdown`、`MermaidDiagram`、`Comments` | 阅读公开；留言需登录；删评需作者/管理员 | `GET /api/articles/:slug`、`GET /api/articles/:id/comments`、`POST /api/articles/:id/comments`、`DELETE /api/comments/:id` | 滚动位置（回到顶部） |
| `/login` 登录页 | `src/app/login/page.tsx` | `AuthForm` | 公开（已登录提示返回） | `POST /api/auth/login`、失败时 `GET /api/auth/session` | 无 |
| `/register` 注册页 | `src/app/register/page.tsx` | `AuthForm register` | 公开（已登录提示返回） | `POST /api/auth/register/code`、`POST /api/auth/register`、失败时 `GET /api/auth/session` | 60s 冷却倒计时（内存 Ref） |
| `/admin` 管理列表 | `src/app/admin/page.tsx` | `ArticleList manage` | 仅 `admin` | `GET /api/articles`、`GET /api/categories`、`DELETE /api/articles/:id` | 无 |
| `/admin/new` 新建文章 | `src/app/admin/new/page.tsx` | `Editor` + `MarkdownComposer` | 仅 `admin` | `POST /api/articles` | `dirty` 离开拦截、本地 `.md` 读取 |
| `/admin/[id]` 编辑文章 | `src/app/admin/[id]/page.tsx` | `Editor id` + `MarkdownComposer` | 仅 `admin` | `GET /api/articles/:slug`、`PUT /api/articles/:id` | `version` 乐观锁、`dirty` 拦截 |
| `/weather` 天气页 | `src/app/weather/page.tsx` | `WeatherPage` + `weather-history.ts` | 公开 | `GET /api/weather/cities`、`GET /api/weather` | `localStorage: fieldnotes.weather.history` & `lastCity` |
| `/about` 关于页 | `src/app/about/page.tsx` | 纯静态展示 | 公开 | 仅继承全局 `GET /api/auth/session` | 无 |
| `404` 兜底页 | `src/app/not-found.tsx` | `NotFound` | 公开 | 仅继承全局 `GET /api/auth/session` | 无 |

---

## 2. 全局外壳 `RootLayout` 与退出登录流程

### 页面设计要点
- **首帧零闪屏**：`<head>` 中注入同步脚本 `themeInitScript`，在 React 水合与样式绘制前读取 `localStorage["fieldnotes-theme"]` 或系统 `prefers-color-scheme` 并设置 `html[data-theme]`。
- **浮动导航与水墨氛围**：`PageAtmosphere` 驱动背景三层墨晕、桌面光标柔光、顶部阅读进度条（`--page-progress`），并在滚动超过 `36px` 时给 `header[data-site-header]` 切换 `data-scrolled` 属性，使顶栏平滑收缩为毛玻璃悬浮胶囊。
- **全局会话上下文**：`SessionProvider` 挂载即请求 `GET /api/auth/session`，向全站提供 `{ session: { user, csrf }, loading, error, refresh, setSession }`。

### 时序图 1：应用启动、主题初始化与退出登录

{% raw %}
```mermaid
sequenceDiagram
    autonumber
    actor User as 用户浏览器
    participant Head as head 同步脚本(themeInitScript)
    participant Root as SessionProvider / Header
    participant API as Express (/api)
    participant DB as PostgreSQL

    User->>Head: 首次加载任意页面
    Head->>Head: 读取 localStorage(fieldnotes-theme) 或系统偏好
    Head-->>User: 同步写入 html[data-theme] (避免深色闪屏)

    Root->>API: GET /api/auth/session (携带 Cookie)
    API->>DB: 查询 sessions 表 + 若有 userId 查 users 表
    DB-->>API: 会话数据与用户信息
    API-->>Root: 200 { user: User|null, csrf: hex64 }
    Root-->>User: 渲染导航栏 (访客/普通用户/管理员入口)

    opt 用户点击导航栏「退出」
        User->>Root: 点击退出按钮
        Root->>API: POST /api/auth/logout (Origin + X-CSRF-Token)
        API->>DB: DELETE sessions 行
        API-->>Root: 204 No Content (Clear-Cookie: fieldnotes.sid)
        Root->>API: GET /api/auth/session (重新获取匿名 csrf)
        API-->>Root: 200 { user: null, csrf: newHex64 }
        Root-->>User: 导航栏恢复「登录 / 注册」
    end
```
{% endraw %}

---

## 3. 首页 `/` 与归档页 `/archive`

### 页面设计要点
- 两者复用同一个业务组件 `ArticleList`：首页 `manage=false, archive=false` 展示 `HomeHero`（纯 CSS 错落入场动效）与**双列卡片网格（含三行摘要）**；归档页 `archive=true` 隐藏 Hero 与摘要，展示紧凑**单列时间线列表**。
- **200ms 输入防抖与竞态清理**：搜索框与分类下拉改变时重置 `page = 1`，通过 `setTimeout(..., 200)` 节流请求，并用 `alive` 标记在组件卸载或参数变更时丢弃过期响应。
- **无障碍体验**：使用 `sr-only` + `aria-live="polite"` 向屏幕阅读器播报当前加载态与文章总数。

### 时序图 2：首页/归档页加载、防抖搜索与分类翻页

{% raw %}
```mermaid
sequenceDiagram
    autonumber
    actor User as 访客
    participant List as ArticleList (首页/归档)
    participant API as Express (/api)
    participant DB as PostgreSQL (articles)

    par 页面初始并行请求
        List->>API: GET /api/categories
        API->>DB: SELECT category, COUNT(*) GROUP BY category
        DB-->>API: 分类统计数组
        API-->>List: 200 [{ name, count }]
    and
        Note over List: 200ms 防抖定时器到期
        List->>API: GET /api/articles?q=&category=&page=1
        API->>DB: 查询摘要列(不含 content), LIMIT 10
        DB-->>API: [items, total]
        API-->>List: 200 { items, total, page: 1, pageSize: 10 }
    end
    List-->>User: 渲染文章卡片与分页器

    User->>List: 输入关键词 "Mermaid" 或选择分类
    List->>List: 重置 page=1，取消上一次定时器，等待 200ms
    List->>API: GET /api/articles?q=Mermaid&category=&page=1
    API->>DB: 转义通配符 + ILIKE 检索 title/excerpt/content
    DB-->>API: 匹配结果
    API-->>List: 200 { items, total, page: 1, pageSize: 10 }
    List-->>User: 刷新筛选结果或展示「清空筛选」空态
```
{% endraw %}

---

## 4. 文章详情页 `/posts/[slug]`

### 页面设计要点
- **动态路由参数**：`src/app/posts/[slug]/page.tsx` 为 Next.js 16 异步 `params` Server Component，解包 `slug` 后交由客户端组件 `ArticleReader` 渲染。
- **安全 Markdown 与图表管线**：`Markdown` 组件启用 `remarkGfm`、`rehypeHighlight({ plainText: ["mermaid"] })` 与 `skipHtml`；遇到 `language-mermaid` 代码块时自动移交 `MermaidDiagram` 异步绘制主题化 SVG，普通代码块则封装 `CodeBlock` 提供语言标签与 `CopyButton`。
- **滚动返回顶部**：监听 `scrollY > 120` 显示右下角浮动圆形回到顶部按钮，遵循 `prefers-reduced-motion`。
- **分页留言区（`Comments`）**：未登录展示登录/注册引导；已登录可发表 1..2000 字留言（每分钟限流 10 次）；评论作者或管理员可见「删除」按钮。

### 时序图 3：文章阅读、Mermaid 图表渲染与评论增删

{% raw %}
```mermaid
sequenceDiagram
    autonumber
    actor User as 读者
    participant Reader as ArticleReader / Markdown
    participant Mermaid as MermaidDiagram
    participant Cmt as Comments
    participant API as Express (/api)
    participant DB as PostgreSQL

    User->>Reader: 访问 /posts/:slug
    Reader->>API: GET /api/articles/:slug
    API->>DB: SELECT * FROM articles WHERE slug = $1
    alt 文章存在
        DB-->>API: 完整 Article (含 content)
        API-->>Reader: 200 Article
        Reader->>Mermaid: 若正文含 mermaid 块，入队串行渲染
        Mermaid-->>User: 输出双主题 SVG + 缩放/复制/下载工具栏
        Reader->>Cmt: 挂载 Comments(articleId)
        Cmt->>API: GET /api/articles/:id/comments?page=1
        API->>DB: 分页查 comments (30条) 并拼装 users.username
        API-->>Cmt: 200 { items, total, page, pageSize: 30 }
        Cmt-->>User: 展示评论列表
    else 文章不存在
        API-->>Reader: 404 { message: "文章不存在" }
        Reader-->>User: 展示错误提示与「重试」按钮
    end

    opt 已登录用户发表评论
        User->>Cmt: 输入留言并提交
        Cmt->>API: POST /api/articles/:id/comments (CSRF + content)
        API->>DB: 校验文章存在 -> INSERT comments
        API-->>Cmt: 201 CommentEntity
        Cmt->>API: GET /api/articles/:id/comments?page=1 (刷新含 username)
        API-->>Cmt: 200 最新评论列表
    end

    opt 作者或管理员删除评论
        User->>Cmt: 点击「删除」并确认弹窗
        Cmt->>API: DELETE /api/comments/:id (CSRF)
        API->>DB: 校验 role===admin 或 userId 归属 -> DELETE
        API-->>Cmt: 204 No Content
        Cmt->>API: GET /api/articles/:id/comments?page=1
    end
```
{% endraw %}

---

## 5. 登录页 `/login` 与邮箱验证码注册页 `/register`

### 页面设计要点
- 两者共享 `AuthForm` 组件（`register?: boolean` 切换模式），密码输入区明确提示 `至少 10 个字符，最多 72 字节`。
- **注册防错细节**：
  - 点击「发送验证码」时锁定邮箱输入框为 `readOnly`，并用 `sendingRef` 防双击并发；
  - 收到后端 `retryAfter: 60` 后记录绝对时间戳 `retryAt.current = Date.now() + retryAfter * 1000` 并每秒差值计算剩余秒数（杜绝累计计时漂移）；
  - 修改邮箱时自动清空已填验证码与提示文案；
  - 提交前前端即时校验 `password === confirmPassword`，后端 Zod 仍独立二次校验；
  - 任意请求失败时自动调用 `refresh()` 刷新 `csrf`，避免令牌过期导致用户卡死。

### 时序图 4：登录认证与会话轮换流程（`/login`）

{% raw %}
```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant Form as AuthForm (/login)
    participant API as Express (/api)
    participant DB as PostgreSQL

    User->>Form: 输入邮箱与密码并点击「登录」
    Form->>API: POST /api/auth/login (Origin + X-CSRF-Token + email/password)
    API->>DB: 查询 users(email)
    API->>API: bcrypt.compare (无用户时也比对虚拟哈希防计时枚举)
    alt 凭据正确
        API->>DB: session.regenerate 销毁旧 sid 并写入新 { userId, newCsrf }
        API-->>Form: 200 { user, csrf: newCsrf } (Set-Cookie: 新 sid)
        Form->>Form: setSession(新会话) -> router.push("/")
        Form-->>User: 跳转首页并显示已登录用户名
    else 邮箱或密码错误
        API-->>Form: 401 { message: "邮箱或密码错误" }
        Form->>API: GET /api/auth/session (刷新安全令牌)
        Form-->>User: 展示错误提示
    end
```
{% endraw %}

### 时序图 5：邮箱验证码发送与事务注册流程（`/register`）

{% raw %}
```mermaid
sequenceDiagram
    autonumber
    actor User as 新用户
    participant Form as AuthForm (/register)
    participant API as Express (/api)
    participant Reg as registration.ts + mail.ts
    participant DB as PostgreSQL
    participant SMTP as SMTP 邮件服务

    User->>Form: 填写邮箱并点击「发送验证码」
    Form->>API: POST /api/auth/register/code (Origin + CSRF + email)
    API->>Reg: sendCode(email)
    Reg->>DB: DELETE 24h 前旧记录
    Reg->>DB: 原子 INSERT...ON CONFLICT DO UPDATE WHERE 60s冷却且小时<5
    alt 超过限流
        DB-->>Reg: 返回空行
        Reg-->>API: 抛出 RegistrationError(429)
        API-->>Form: 429 冷却提示
    else 名额预留成功
        Reg->>DB: 检查 users 是否已存在该邮箱
        opt 邮箱尚未注册
            Reg->>SMTP: 发送 6 位随机验证码邮件 (587 STARTTLS / 465 TLS)
            SMTP-->>Reg: accepted
            Reg->>DB: UPDATE registration_codes SET digest=HMAC, expires_at=+5m
        end
        API-->>Form: 200 { message: 脱敏提示, retryAfter: 60 }
        Form-->>User: 启动 60 秒倒计时
    end

    User->>Form: 填昵称、密码、确认密码、6 位验证码并提交
    Form->>Form: 前端校验两次密码一致
    Form->>API: POST /api/auth/register (Origin + CSRF + 表单)
    API->>Reg: register(input)
    Reg->>DB: BEGIN -> SELECT * FROM registration_codes WHERE email=$1 FOR UPDATE
    alt 验证码正确且未过期、试错<5
        Reg->>DB: INSERT users(role='user', bcrypt12) + 清空 digest/expires_at -> COMMIT
        API->>DB: loginSession 轮换 sid 与 csrf
        API-->>Form: 201 { user, csrf: newCsrf }
        Form-->>User: 自动登录并跳转首页 /
    else 验证码错误
        Reg->>DB: UPDATE attempts = attempts + 1 -> COMMIT (保留错误计数!)
        Reg-->>API: 抛出 RegistrationError(400)
        API-->>Form: 400 验证码错误或已失效
    end
```
{% endraw %}

---

## 6. 后台管理体系：`/admin`、`/admin/new`、`/admin/[id]`

### 页面设计要点
- **三级权限防线**：导航栏仅向 `admin` 展示「管理」入口 → 页面组件检查 `session.user?.role === "admin"`（非管理员展示拦截卡片） → 后端写接口均挂载 `requireAdmin` 中间件独立鉴权。
- **新建与编辑复用 `Editor` + `MarkdownComposer`**：
  - 支持 Tiptap 所见即所得排版与 Markdown 源码双模式无缝切换；
  - 支持直接导入本地 `.md` / `.markdown` / `.txt` 文件（校验 `file.size <= 200000`），通过递增 `contentRevision` 强制重挂 `MarkdownComposer` 同步外部内容；
  - 表单发生任何编辑即标记 `dirty.current = true`，触发浏览器 `beforeunload` 防误关拦截；
  - 编辑页 `/admin/[id]` 从 URL query 读取 `slug`，拉取详情后严格校验 `article.id === id`，并记录 `version` 用于提交时乐观锁比对。

### 时序图 6：后台管理列表与删除文章（`/admin`）

{% raw %}
```mermaid
sequenceDiagram
    autonumber
    actor Admin as 管理员
    participant Page as ArticleList(manage)
    participant API as Express (/api)
    participant DB as PostgreSQL

    Admin->>Page: 访问 /admin
    Page->>Page: 检查 SessionProvider.user.role === "admin"
    Page->>API: GET /api/articles + GET /api/categories
    API-->>Page: 返回文章列表（带编辑/删除操作）

    Admin->>Page: 点击某文章「删除」并确认弹窗
    Page->>API: DELETE /api/articles/:id (Origin + CSRF)
    API->>API: requireAdmin + UUID 校验
    API->>DB: DELETE FROM articles WHERE id = $1 (级联删除 comments)
    API-->>Page: 204 No Content
    Page->>Page: page=1, revision+1 触发列表与分类重拉
```
{% endraw %}

### 时序图 7：新建文章（`/admin/new`）与编辑文章乐观锁（`/admin/[id]`）

{% raw %}
```mermaid
sequenceDiagram
    autonumber
    actor Admin as 管理员
    participant Editor as Editor + MarkdownComposer
    participant API as Express (/api)
    participant DB as PostgreSQL (articles)

    alt 场景 A：新建文章 (/admin/new)
        Admin->>Editor: 填写标题/分类/slug/摘要，在 Tiptap 排版或导入 .md (<=200KB)
        Admin->>Editor: 点击「发布文章」
        Editor->>API: POST /api/articles (Origin + CSRF + 表单)
        API->>DB: INSERT articles (version=1)
        alt slug 唯一
            API-->>Editor: 201 Article
            Editor->>Editor: dirty=false -> router.push("/posts/" + slug)
        else slug 已存在 (PG 23505)
            API-->>Editor: 409 { message: "邮箱或文章标识已存在" }
            Editor-->>Admin: 保留草稿并提示修改文章地址
        end
    else 场景 B：编辑文章 (/admin/:id?slug=xxx)
        Admin->>Editor: 进入编辑页
        Editor->>API: GET /api/articles/:slug
        API-->>Editor: 200 Article (含 id 与 version=V)
        Editor->>Editor: 核验 article.id === id，填充表单并记录 version=V
        Admin->>Editor: 修改正文并点击「保存修改」
        Editor->>API: PUT /api/articles/:id (Origin + CSRF + 表单 + version=V)
        API->>DB: UPDATE articles SET ..., version=version+1 WHERE id=$1 AND version=V RETURNING *
        alt 版本匹配 (affected = 1)
            DB-->>API: 返回 version=V+1 新文章
            API-->>Editor: 200 Article
            Editor->>Editor: dirty=false -> router.push("/posts/" + slug)
        else 期间被他人修改或删除 (affected = 0)
            API-->>Editor: 409 { message: "文章已被修改或删除，请重新加载后编辑" }
            Editor-->>Admin: 保留当前草稿并提示冲突，不自动覆盖
        end
    end
```
{% endraw %}

---

## 7. 天气预报页 `/weather`

### 页面设计要点
- **完整交互闭环**：包含页头模式徽章（实时 / 离线演示）、强制刷新按钮、城市搜索框、8 大热门城市胶囊、同名区县候选消歧区、**本地持久化历史查询记录面板**（最多 10 条，支持点击回查 / 单条删除 / 一键清空 / 跨标签页同步）、主天气概览卡、6 项核心气象指标、12 小时逐小时滚动条、7 日归一化温差条与可折叠开发调试参考。
- **双重防竞态**：`AbortController` 主动中断在途旧请求 + 递增 `requestIdRef` 丢弃迟到响应。
- **SSR 水合与 StrictMode 安全**：历史记录在 `useEffect` 客户端挂载后再恢复（`historyReady` 控制），通过 `historyRef` + `commitHistory` 避免把写存储副作用放进 React `setState` updater。

### 时序图 8：天气页首屏恢复、搜索消歧、缓存与历史记录同步

{% raw %}
```mermaid
sequenceDiagram
    autonumber
    actor User as 访客
    participant Page as WeatherPage
    participant Hist as weather-history.ts (localStorage)
    participant API as Express (/api/weather*)
    participant QW as QWeather v7 API

    User->>Page: 打开 /weather
    Page->>Hist: readWeatherHistory() + resolveInitialWeatherQuery()
    Hist-->>Page: 返回已有历史记录 + 初始 { city, locationId } (兼容旧 lastCity)
    Page->>API: GET /api/weather?city=...&locationId=...
    API-->>Page: 200 WeatherReport (实时或演示降级)
    Page->>Hist: upsertWeatherHistory() 去重置顶并写入 localStorage

    User->>Page: 输入 "西湖" 并点击「查询天气」
    Page->>API: GET /api/weather/cities?q=西湖
    API->>QW: GET /geo/v2/city/lookup (X-QW-Api-Key)
    QW-->>API: 多个同名区县候选
    API-->>Page: 200 { mode, items: [杭州西湖, 南昌西湖, ...] }
    Page-->>User: 展示候选消歧胶囊并默认加载第 1 项

    User->>Page: 点选「浙江省 · 杭州 · 西湖」或点击历史卡片
    Page->>Page: abort 上一次请求 + requestId++
    Page->>API: GET /api/weather?locationId=101210113&city=西湖
    alt 命中 10 分钟内存缓存 (且未带 refresh=1)
        API-->>Page: 200 WeatherReport (cached: true)
    else 缓存未命中或点击「刷新数据」(refresh=1)
        par 并行拉取三路预报
            API->>QW: GET /v7/weather/now
        and
            API->>QW: GET /v7/weather/24h (失败则优雅降级)
        and
            API->>QW: GET /v7/weather/7d (失败则优雅降级)
        end
        API->>API: 双键写入缓存 (上限 64 条)
        API-->>Page: 200 WeatherReport (cached: false)
    end
    Page->>Hist: 更新历史快照并置顶 (其他标签页通过 storage 事件自动同步)
```
{% endraw %}

---

## 8. 静态介绍页 `/about` 与 `404` 兜底页

- **`/about`**（`src/app/about/page.tsx`）：静态展示站点理念与留言约定，不发起额外业务 API 请求，仅继承 `RootLayout` 的会话与主题能力；
- **`not-found.tsx`**（`src/app/not-found.tsx`）：未匹配任何路由时呈现「404 / PAGE NOT FOUND · 这一页，还没有写下。」并提供返回首页引导。

---

## 9. 下一篇导览

下一篇将深入前端 **16 个组件的实现剖析**（特别是 Tiptap v3、Mermaid v12、水墨氛围层与 View Transitions 主题切换）以及**前后端全部核心功能函数速查手册**：[组件与功能函数篇]({% post_url 2026-12-08-nextblog-report-04-components-and-functions %})。
