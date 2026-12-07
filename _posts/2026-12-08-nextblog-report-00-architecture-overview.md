---
layout: post
title: NextBlog 项目汇报（总览）：全栈技术架构、目录拓扑、安全边界与演进路线
date: 2026-12-08 09:00:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/项目汇报与详设
description: 面向技术评审与项目答辩的 NextBlog（拾页）全栈博客系统总览文档，涵盖技术选型矩阵、分层与同源反代架构图、源码目录拓扑、纵深安全边界与全系列 7 篇阅读导航。
keywords: NextBlog, 全栈架构, Next.js 16, Express 5, PostgreSQL, TypeORM, Tailwind CSS v4, 项目汇报
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

**NextBlog（站点名「拾页 · 落笔成文，拾页成光」）** 是一个以工程规范、安全闭环与东方宣纸美学为核心的全栈博客系统。项目从静态原型起步，经过多轮真实业务迭代，现已演进为包含 **用户邮箱验证码注册与 RBAC 鉴权、文章乐观锁 CRUD、Tiptap 所见即所得 Markdown 编辑器、双主题 Mermaid 图表渲染、和风天气 BFF 代理与历史记录持久化、全站 Tailwind CSS v4 双主题与水墨交互氛围** 的完整生产级全栈应用。

本组汇报文档共 7 篇，严格对照当前最新源码逐行核验编写，覆盖技术详设与答辩汇报全链路：

1. **总览篇（本篇）**：全栈技术架构、目录拓扑、同源代理与纵深安全边界
2. [数据库设计篇]({% post_url 2026-12-08-nextblog-report-01-database-design %})：PostgreSQL 5 张表 ER 模型、字段约束、索引、迁移脚本、并发事务与本地存储
3. [后端与接口篇]({% post_url 2026-12-08-nextblog-report-02-api-design-and-backend %})：Express 5 中间件流水线、18 个 REST API 详细契约与核心服务实现
4. [页面详设与时序图篇]({% post_url 2026-12-08-nextblog-report-03-pages-and-sequence-diagrams %})：全站 11 个页面结构、接口调用矩阵与 10+ 张 Mermaid 交互时序图
5. [组件与功能函数篇]({% post_url 2026-12-08-nextblog-report-04-components-and-functions %})：前端 16 个组件剖析（Tiptap / Mermaid / 氛围层 / 主题动效）与全栈函数速查手册
6. [视觉、安全与测试篇]({% post_url 2026-12-08-nextblog-report-05-engineering-quality-and-testing %})：Tailwind CSS v4 双主题体系、OWASP 安全核对清单、自动化测试与 Roadmap
7. [项目汇报 PPT 全案]({% post_url 2026-12-08-nextblog-report-06-ppt-presentation-guide %})：以「学习历程 × 问题解决能力」为主线的 16 页答辩蓝图、6 大排障案例、讲者话术、问题导向型 Demo 与 Q&A 应答库

---

## 1. 核心业务能力与项目亮点

| 业务域 | 核心能力 | 工程亮点 |
| --- | --- | --- |
| **阅读与内容渲染** | 首页双列卡片、归档紧凑视图、关键词防抖搜索、分类筛选、分页浏览、详情阅读、代码一键复制 | `react-markdown` + `remark-gfm` + `rehype-highlight`（禁用原始 HTML 防 XSS）；内置 **Mermaid v12** 双主题渲染器（串行渲染队列 + 缩放/源码切换/SVG 复制与下载） |
| **后台写作与管理** | 管理员文章列表、新建/编辑/删除文章、`.md` 文件导入（≤200KB）、未保存离开拦截 | 基于 **Tiptap v3** 实现所见即所得与 Markdown 源码双模式切换（`visualDirtyRef` 防脏覆盖）；更新采用数据库 `version` **乐观锁**，并发冲突返回 `409` 并保留草稿 |
| **账号认证与互动** | 邮箱 6 位验证码注册、登录/退出、角色权限（`user` / `admin`）、文章分页留言与删除 | PostgreSQL 持久化 Session + `HttpOnly/SameSite=Lax` Cookie + `timingSafeEqual` CSRF 防护；验证码仅存 **HMAC-SHA256 摘要**，原子 SQL 防并发刷码 + `FOR UPDATE` 行锁事务消费 |
| **第三方服务（天气）** | `/weather` 实时天气、逐小时预报、未来 7 日温差条、城市搜索与同名区县消歧、历史查询记录 | Express **BFF 后端代理**隐藏 `QWEATHER_API_KEY`；10 分钟内存 TTL 缓存 + 优雅降级演示模式；前端 `localStorage` 持久化最近 10 条历史并支持跨标签页 `storage` 同步 |
| **视觉与交互体验** | 「宣纸墨青 / 夜墨青碧」双主题、View Transitions 圆形扩散切换、滚动浮动导航、水墨背景氛围与光标柔光 | 全站迁移至 **Tailwind CSS v4 + DaisyUI v5**；首帧同步脚本杜绝暗色闪屏；全面适配 `prefers-reduced-motion` 减少动态效果无障碍偏好 |

---

## 2. 技术栈与版本矩阵

| 分层 | 技术选型 | 实际版本（`package.json`） | 选型理由 |
| --- | --- | --- | --- |
| 前端框架 | Next.js (App Router) + React | `next ^16.0.0` / `react ^19.2.0` | 原生路由文件系统、静态预渲染与 `rewrites` 同源反代 |
| 类型系统 | TypeScript | `typescript ^5.9.0` | 前后端共享契约思维，`tsc --noEmit` 静态把关 |
| 样式与主题 | Tailwind CSS v4 + DaisyUI v5 | `tailwindcss ^4.1.0` / `daisyui ^5.8.1` | 语义化 CSS Token 定义双主题，零冗余全局样式表 |
| 富文本与渲染 | Tiptap v3 + React Markdown + Mermaid | `@tiptap/* ^3.35.1` / `react-markdown ^10.1.0` / `mermaid ^12.4.1` | 所见即所得写作与安全只读渲染职责分离 |
| 图标库 | Lucide React | `lucide-react ^0.468.0` | 轻量化树摇 SVG 图标，线条克制契合东方审美 |
| 后端框架 | Express 5 | `express ^5.3.0` | 原生捕获 `async` 路由异常，中间件管道清晰可控 |
| 数据持久化 | PostgreSQL 18 + TypeORM | `postgres:18` / `typeorm ~0.3.31` / `pg ^8.23.1` | 强事务、行级锁、`ON CONFLICT` 原子语句与显式迁移可控 |
| 校验与安全 | Zod v4 + Helmet + RateLimit + Bcryptjs | `zod ^4.6.7` / `helmet ^8.3.0` / `bcryptjs ^3.0.3` | 严格输入白名单、安全头、多级限流与抗暴力哈希 |
| 会话与邮件 | `express-session` + `connect-pg-simple` + `nodemailer` | `^1.19.0` / `^10.0.0` / `^10.6.1` | 服务端有状态可控吊销会话 + 标准 STARTTLS/TLS 发信 |
| 工程与测试 | pnpm + tsx + `node:test` + Supertest | `tsx ^4.23.15` / `supertest ^7.3.2` | 零重量级测试框架负担，支持离线单测与真库集成测试 |

---

## 3. 系统总体架构与请求拓扑

系统采用 **「Next.js 同源反代 + Express 回环后端 + PostgreSQL 持久化 + 外部服务后端隔离」** 的经典 BFF 分层架构：

- 浏览器只与 `http://localhost:3000`（`APP_ORIGIN`）通信；
- `next.config.ts` 通过 `rewrites()` 将 `/api/:path*` 转发至仅绑定 `127.0.0.1:4000` 的 Express API 进程；
- Express 后端统一负责会话、CSRF、RBAC、PostgreSQL 事务、SMTP 邮件投递以及和风天气 API 聚合与缓存；
- 浏览器永不直接接触数据库、SMTP 凭据或 `QWEATHER_API_KEY`。

{% raw %}
```mermaid
flowchart TB
    subgraph Client["浏览器客户端 (Browser)"]
        UI["Next.js App Router 页面<br/>11 个路由 / 16 个组件"]
        LS["localStorage 状态层<br/>主题 / 天气历史记录"]
        MermaidC["Mermaid v12 渲染队列<br/>双主题 SVG + 缩放导出"]
        TiptapC["Tiptap v3 编辑器<br/>所见即所得 / 源码双模"]
        UI <--> LS
        UI --> MermaidC
        UI --> TiptapC
    end

    subgraph WebServer["Next.js 服务层 (:3000)"]
        NextApp["页面渲染与静态资源<br/>distDir: .next-fullstack"]
        Rewrite["同源反向代理<br/>/api/:path* -> 127.0.0.1:4000/api/:path*"]
    end

    subgraph ApiServer["Express 5 后端服务 (127.0.0.1:4000)"]
        MW["安全中间件链<br/>Helmet / JSON 256KB / No-Store<br/>Session / Origin+CSRF / RateLimit"]
        AuthMod["认证与注册服务<br/>server/registration.ts + mail.ts"]
        BlogMod["文章与评论服务<br/>server/app.ts + entities.ts"]
        WeatherMod["天气 BFF 代理与缓存<br/>server/weather.ts (10min TTL)"]
        MW --> AuthMod
        MW --> BlogMod
        MW --> WeatherMod
    end

    subgraph Infra["数据与外部服务"]
        PG[("PostgreSQL 18<br/>users / articles / comments<br/>sessions / registration_codes")]
        SMTP["SMTP 邮件服务器<br/>587 STARTTLS / 465 TLS"]
        QW["和风天气 QWeather v7<br/>GeoAPI + now / 24h / 7d"]
    end

    Client -- "同源 HTTP + Cookie" --> NextApp
    Client -- "同源 /api/* + X-CSRF-Token" --> Rewrite
    Rewrite -- "回环转发" --> MW
    AuthMod --> PG
    BlogMod --> PG
    AuthMod -- "Nodemailer" --> SMTP
    WeatherMod -- "X-QW-Api-Key" --> QW
```
{% endraw %}

---

## 4. 代码目录拓扑与职责边界

项目结构保持高度扁平与模块化，杜绝过度封装：

{% raw %}
```text
blog/
├── next.config.ts                   # distDir (.next-fullstack) 与 /api/* 同源反代
├── compose.yaml                     # PostgreSQL 18 本地容器编排（仅暴露 127.0.0.1:5432）
├── package.json                     # 全栈开发、迁移、种子、类型检查、测试与构建脚本
├── .env.example                     # 数据库、会话密钥、SMTP 与和风天气配置模板
├── server/                          # Express 5 + TypeORM 独立后端目录
│   ├── index.ts                     # 开发/主入口：初始化 DB、监听 127.0.0.1:4000、优雅停机
│   ├── production.ts                # 生产入口：强制设置 NODE_ENV=production
│   ├── db.ts                        # TypeORM DataSource 工厂（显式注册实体与迁移）
│   ├── entities.ts                  # User / Article / Comment 实体 Schema 定义
│   ├── migration.ts                 # 迁移 1：users / articles / comments / sessions
│   ├── registration-migration.ts    # 迁移 2：registration_codes 表与清理索引
│   ├── manage.ts                    # 运维 CLI：migrate / seed / admin 提权
│   ├── app.ts                       # Express 应用工厂：安全中间件、18 个 API 与错误处理
│   ├── registration.ts              # 邮箱验证码发送（原子限额）与注册（行锁事务）
│   ├── mail.ts                      # Nodemailer 传输器（587 STARTTLS / 465 TLS）
│   ├── weather.ts                   # 和风天气代理服务（聚合 / 缓存 / 降级 / 错误映射）
│   ├── app.test.ts                  # PostgreSQL 真库端到端集成测试
│   ├── registration.test.ts         # 注册发码、重放、并发限流与故障测试
│   └── weather.test.ts              # 和风天气代理与缓存离线单元测试
├── src/                             # Next.js App Router 前端源码目录
│   ├── app/                         # 11 个页面路由 + 根布局 + Tailwind v4 全局样式
│   │   ├── layout.tsx               # 根布局：防闪屏脚本、水墨氛围层、SessionProvider、Header
│   │   ├── globals.css              # Tailwind v4 + DaisyUI v5 双主题 Token 与 Markdown 样式
│   │   ├── page.tsx                 # 首页 /
│   │   ├── archive/page.tsx         # 归档页 /archive
│   │   ├── posts/[slug]/page.tsx    # 文章详情页 /posts/:slug
│   │   ├── login/page.tsx           # 登录页 /login
│   │   ├── register/page.tsx        # 注册页 /register
│   │   ├── admin/page.tsx           # 后台管理页 /admin
│   │   ├── admin/new/page.tsx       # 新建文章页 /admin/new
│   │   ├── admin/[id]/page.tsx      # 编辑文章页 /admin/:id
│   │   ├── weather/page.tsx         # 天气页 /weather
│   │   ├── about/page.tsx           # 关于页 /about
│   │   └── not-found.tsx            # 404 兜底页
│   ├── components/                  # 前端功能与 UI 组件层
│   │   ├── full-blog.tsx            # 核心业务组件集：SessionProvider/Header/ArticleList/AuthForm/ArticleReader/Comments/Editor
│   │   ├── home-hero.tsx            # 首页宣纸入场 Hero 区块
│   │   ├── page-atmosphere.tsx      # 水墨漂浮背景、顶部阅读进度条与光标柔光
│   │   ├── theme-toggle.tsx         # 双主题切换按钮（View Transitions 圆形扩散）
│   │   ├── markdown-composer.tsx    # Tiptap v3 所见即所得与源码双模 Markdown 编辑器
│   │   ├── markdown-renderer.tsx    # 安全 Markdown 渲染器（GFM + 代码高亮 + 复制 + Mermaid）
│   │   ├── mermaid-diagram.tsx      # 主题感知 Mermaid 渲染器（队列/缩放/复制/下载 SVG）
│   │   ├── copy-button.tsx          # 剪贴板复制按钮（Clipboard API + execCommand 降级）
│   │   └── weather-page.tsx         # 天气查询、区县消歧、历史记录与多日预报页面
│   ├── lib/                         # 前端纯函数工具与静态种子
│   │   ├── theme.ts                 # 主题常量与首帧防闪屏同步脚本
│   │   ├── posts.ts                 # 初始示例文章种子数据
│   │   ├── weather-history.ts       # 天气历史记录去重/裁剪/校验/存储兼容模块
│   │   └── weather-history.test.ts  # 历史记录离线单元测试
│   └── types/                       # 前端 TypeScript 类型定义
│       ├── post.ts                  # 种子文章类型
│       └── weather.ts               # 天气与历史记录共享类型契约
└── public/api-docs/                 # OpenAPI / Scalar / Markdown 三种本地交互式 API 文档
```
{% endraw %}

---

## 5. 五道纵深安全防线设计

在项目汇报中，安全架构是最能体现工程素养的亮点。NextBlog 并非在功能完成后“打补丁”，而是自底层贯通了 5 道安全边界：

1. **网络隔离与同源收敛**：PostgreSQL 仅映射 `127.0.0.1:5432`，Express 仅监听 `127.0.0.1:4000`，仅通过 Next.js 同源反代对外暴露 `/api/*`；全局响应附加 `Helmet` 安全头与 `Cache-Control: no-store`。
2. **有状态 Session + 双重防 CSRF**：使用 PostgreSQL 存储的 `HttpOnly`、`SameSite=Lax` Cookie（`fieldnotes.sid`，7 天滚动续期）；所有非幂等写请求（`POST/PUT/DELETE`）强制校验 `Origin === APP_ORIGIN` 且 `X-CSRF-Token` 与 `session.csrf` 经 `crypto.timingSafeEqual` 常量时间比对；登录和注册成功后强制执行 `session.regenerate` 与令牌轮换，阻断会话固定攻击。
3. **防枚举、防暴力、防重放认证**：登录密码缺失时仍执行虚拟 `bcrypt.compare` 拉平响应耗时；注册验证码采用 `HMAC-SHA256(secret, ["registration", email, nonce, code])` 存储摘要，配合单 SQL 原子冷却限流与 `FOR UPDATE` 行锁事务，单码最多试错 5 次且一次消费即销毁。
4. **内容渲染零 XSS 注入**：Markdown 渲染开启 `skipHtml` 禁用内嵌原生 HTML；图片仅允许 `https://`、`http://` 或站内单斜杠路径并强制 `referrerPolicy="no-referrer"`；Mermaid 开启 `securityLevel: "strict"` 与 `flowchart: { htmlLabels: false }` 阻断 SVG 脚本注入。
5. **第三方密钥隔离与额度保护**：和风天气密钥仅存于服务端 `.env`，经由 `X-QW-Api-Key` 请求头发送；接口限流（60 次/分）+ 10 分钟内存 TTL 缓存 + 8 秒上游超时控制 + 清晰状态码映射，避免上游 401/403 与博客自身登录态混淆。

---

## 6. 演进里程碑回顾（Git 真实脉络）

从仓库提交记录可以清晰看到 NextBlog 的 6 个阶段演进轨迹，也适合作为汇报 PPT 的“项目演进时间线”：

1. **全栈筑基（`e0f8b52`）**：完成 Next.js + Express + PostgreSQL + TypeORM 全栈博客主体、会话安全、乐观锁 CRUD 与深浅主题。
2. **注册闭环（`cfdb040`）**：上线 SMTP 邮箱验证码注册（原子限流 + 行锁事务 + 防枚举 + 端到端单测）。
3. **契约规范（`23cf95c`）**：补齐 OpenAPI 3.1 / Scalar / Markdown 三种风格的交互式 API 文档。
4. **第三方 BFF 接入（`02a5e9c` → `b40d222`）**：接入和风天气 v7 后端代理、`/weather` 预报页、本地持久化历史查询记录与浮动导航。
5. **样式架构升级（`6c8938c` → `4bb98fb`）**：全站重构迁移至 Tailwind CSS v4 原子类 + 水墨氛围层与 View Transitions 动效。
6. **写作体验跃升（`7bd9bbf` → `6523697`）**：新增双主题 Mermaid 图表渲染器、代码一键复制与 Tiptap v3 行内所见即所得 Markdown 编辑器。

---

## 7. 下一篇导览

接下来进入数据底层，详解 PostgreSQL 5 张核心表的字段定义、约束、索引、迁移脚本与并发一致性机制：[数据库设计篇]({% post_url 2026-12-08-nextblog-report-01-database-design %})。
