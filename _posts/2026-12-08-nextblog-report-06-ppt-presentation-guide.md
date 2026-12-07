---
layout: post
title: NextBlog 项目汇报 PPT 制作思路、逐页大纲、视觉排版与答辩话术全案
date: 2026-12-08 09:06:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/项目汇报与详设
description: 面向技术评审、实习转正与项目结项答辩的 NextBlog（拾页）汇报 PPT 全案：包含叙事策略、宣纸墨青视觉规范、18 页逐页版式与讲者口述话术、5 分钟 Live Demo 演示剧本与 10 大评委高频 Q&A 应答库。
keywords: 项目汇报, PPT 制作思路, 技术答辩, 讲者话术, Live Demo, Q&A, NextBlog
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

写好代码只是上半场，**把工程思考、架构权衡与技术深度在 12–15 分钟内清晰地讲给评审听懂，才是项目汇报的决胜点**。

本篇为 NextBlog（拾页）全栈博客量身定制了一套可直接落地的 **18 页汇报 PPT 制作全案**，涵盖叙事结构、与站点一脉相承的「宣纸墨青」PPT 视觉规范、逐页排版/文案/口述话术、Live Demo 演示剧本，以及 10 个评审高频追问的标准应答。

---

## 1. 汇报核心策略：避免“功能截图流水账”

大多数初级技术汇报的通病是“按菜单逐页贴截图：这是首页、这是登录、这是后台”，评委听完只会觉得“做了个普通 CRUD”。

NextBlog 汇报应当采用 **「背景痛点 → 架构边界 → 硬核深潜 → 工程质量 → 演进反思」** 的金字塔叙事结构，重点突出 4 个差异化工程价值：

1. **架构边界意识**：为什么采用 Next.js 同源反代 + Express 回环后端 + PostgreSQL 独立数据层，而不是一锅炖。
2. **安全与并发闭环**：Session 轮换 + `timingSafeEqual` CSRF + 验证码原子 SQL 防刷与 `FOR UPDATE` 行锁 + 文章 `version` 乐观锁。
3. **体验与性能细节**：Tiptap v3 双模写作防脏写、Mermaid v12 串行渲染队列防竞态、View Transitions 圆形扩散切主题、和风天气 BFF 缓存降级与本地历史跨标签同步。
4. **可验证与自省意识**：离线/真库双层自动化测试体系 + 坦诚剖析现有 N+1/单机缓存边界与后续 Roadmap。

### 推荐时间分配（总计 15 分钟）

{% raw %}
```mermaid
flowchart LR
    S1["01 项目与架构<br/>2.5 分钟 (P1-P4)"] --> S2["02 数据与接口安全<br/>3.5 分钟 (P5-P8)"]
    S2 --> S3["03 核心亮点深潜<br/>4.0 分钟 (P9-P12)"]
    S3 --> S4["04 质量与体验<br/>2.0 分钟 (P13-P15)"]
    S4 --> S5["05 Demo 与展望<br/>3.0 分钟 (P16-P18)"]
```
{% endraw %}

---

## 2. PPT 视觉设计规范（延续「宣纸墨青」气质）

切忌套用花哨的科技蓝渐变模板！直接复用 NextBlog 自身的视觉设计系统，能让 PPT 与现场 Live Demo 浑然一体，瞬间拉高质感：

| 视觉要素 | 推荐规格 | 使用建议 |
| --- | --- | --- |
| **画布比例** | `16:9` 宽屏（`1920 × 1080`） | 适合横向展示架构图与时序图 |
| **背景底色** | 宣纸米白 `#FAF9F6`（封面/过渡页可用夜墨 `#111A19` 形成节奏反差） | 久看不刺眼，会议室投影对比度极佳 |
| **卡片容器** | 浅灰宣纸 `#EFEEE8` + 1px 细边框 `#DEDFD7` + 12px 圆角 | 代替传统 PPT 粗边框与厚重阴影 |
| **主题强调色** | 墨青 `#2F7068`（浅底主强调）/ 青碧 `#83C5B3`（深底强调） | 用于关键数字、箭头、核心结论高亮 |
| **警示 / 冲突色** | 绛红 `#A33131` / 琥珀 `#D8AC53` | 仅用于标记 `409` 冲突、`429` 限流、安全拦截 |
| **字体搭配** | 大标题：**思源宋体 / 宋体**；正文：**思源黑体 / 微软雅黑**；代码/接口：**Consolas / JetBrains Mono** | 正文字号 ≥ 16pt，代码 ≥ 13pt，每页文字不超过 80 字 |
| **矢量图复用技巧** | 直接打开本系列文档或 NextBlog 文章页中的 Mermaid 图表，点击 **「下载 SVG」** 拖入 PowerPoint / Keynote | 放大 400% 依然锐利无锯齿，且自动与墨青配色一致 |

---

## 3. 18 页 PPT 逐页设计蓝图与讲者话术

### 第一章：项目概览与总体架构（P1–P4）

#### P1 · 封面页
- **版式**：夜墨深底 `#111A19` 居中偏左排布，右上角点缀淡青碧水墨晕染圆环。
- **核心文案**：
  - 主标题：`拾页 · NextBlog 全栈博客系统架构设计与工程实践`
  - 副标题：`Next.js 16 + Express 5 + PostgreSQL 18 · 从原型到生产级安全全栈演进`
  - 底部信息：`汇报人 / 部门 / 2026 年 12 月`
- **口述话术**：“各位老师好，今天汇报的是全栈博客项目 NextBlog（拾页）。这不是一个简单的静态模板站，而是一个历经 6 轮迭代、完整打通认证安全、并发一致性、富文本图表渲染与第三方 BFF 代理的全栈工程实践。”

#### P2 · 项目定位与核心能力全景
- **版式**：左侧一句话定位 + 右侧 2×2 能力卡片矩阵（内容阅读、后台创作、账号安全、第三方扩展）。
- **核心要点**：
  - 11 个前端路由 × 18 个 REST 接口 × 5 张 PostgreSQL 数据表
  - 4 大核心支柱：Tiptap v3 + Mermaid v12 写作阅读体验 / 邮箱验证码 + RBAC 安全认证 / 乐观锁后台管理 / 和风天气 BFF 代理与历史记录
- **口述话术**：“先用 4 组数字概括项目规模：前端 11 个页面、后端 18 个接口、数据库 5 张表、4 套自动化测试。它围绕写作、阅读、安全与外部服务接入 4 条主线展开。”

#### P3 · 六阶段工程演进时间线
- **版式**：横向 6 节点时间轴（对应 Git 真实演进里程碑）。
- **核心要点**：
  1. 全栈筑基（Session / CRUD / 乐观锁）
  2. 邮箱验证码注册闭环（HMAC / 行锁事务）
  3. 三种风格交互式 API 契约文档（OpenAPI / Scalar / Markdown）
  4. 和风天气 BFF 代理与本地历史持久化
  5. 全站 Tailwind CSS v4 原子化与水墨动效重构
  6. 双主题 Mermaid 渲染器与 Tiptap v3 双模写作体验
- **口述话术**：“项目没有一步到位过度设计，而是沿着真实需求做了 6 轮渐进演进——从最初打通全栈安全底座，到补齐契约文档、引入第三方天气 BFF，再到近期完成样式原子化与 Tiptap/Mermaid 写作阅读升级。”

#### P4 · 总体分层架构与同源 BFF 设计
- **版式**：整页居中放置[总览篇]({% post_url 2026-12-08-nextblog-report-00-architecture-overview %})的「系统总体架构 Mermaid SVG」，底部 3 个墨青徽章提炼核心决策。
- **核心要点**：
  - **网络收敛**：Express 仅绑 `127.0.0.1:4000`，PG 仅绑 `127.0.0.1:5432`
  - **同源反代**：Next.js `rewrites` 转发 `/api/*`，彻底免除 CORS 暴露与跨域 Cookie 难题
  - **密钥隔离**：SMTP 与和风天气 Key 严格留驻服务端 `.env`
- **口述话术**：“在架构边界上，浏览器永远只和 3000 端口的 Next.js 同源通信，由 `rewrites` 转发到仅监听回环地址的 Express 后端。这样既免去了跨域配置隐患，又把数据库、SMTP 和天气密钥完全隔离在内网边界之后。”

---

### 第二章：数据底层与并发一致性（P5–P6）

#### P5 · 数据库 5 表 ER 模型与显式迁移
- **版式**：左侧放[数据库设计篇]({% post_url 2026-12-08-nextblog-report-01-database-design %})的「ER 关系图 SVG」，右侧 3 条关键设计原则。
- **核心要点**：
  - 5 张表：`users` / `articles` / `comments` / `sessions` / `registration_codes`
  - `synchronize: false` 禁用自动同步，全部通过 2 个 TypeORM 显式迁移管理
  - 精准索引：`comments(articleId, createdAt)`、`sessions(expire)`、`registration_codes(sent_at)` + `ON DELETE CASCADE` 自动清理孤儿数据
- **口述话术**：“数据层基于 PostgreSQL 18 与 TypeORM，严格关闭 `synchronize` 避免线上误改表。5 张表中，主业务三表使用 UUID 主键与级联外键，会话与验证码表独立解耦，支撑匿名访客的安全令牌与限流记录。”

#### P6 · 两大并发一致性难题攻克
- **版式**：左右双栏对比卡片（左：文章编辑乐观锁；右：注册验证码行锁与原子限流）。
- **核心要点**：
  - **防静默覆盖（Lost Update）**：`UPDATE articles SET ..., version=version+1 WHERE id=$1 AND version=$2 RETURNING *`，未命中返回 `409` 并保留前端草稿
  - **防并发刷码 & 爆破**：单 SQL `INSERT ... ON CONFLICT DO UPDATE ... WHERE` 原子扣冷却与小时配额；注册事务使用 `SELECT ... FOR UPDATE`，**输错时先提交 `attempts+1` 再在事务外抛 `400`**，避免回滚清零失败次数
- **口述话术**：“这里分享两个最能体现数据库功底的细节。一是文章编辑用 `version` 乐观锁防止双窗口互盖；二是注册校验输错验证码时，我们刻意先正常返回提交 `attempts+1` 事务，再在事务外抛错，如果直接在事务里 throw，错误计数会被回滚导致爆破防护失效。”

---

### 第三章：后端接口与安全纵深（P7–P8）

#### P7 · Express 5 中间件流水线与 18 个 REST 接口全景
- **版式**：顶部放置[后端与接口篇]({% post_url 2026-12-08-nextblog-report-02-api-design-and-backend %})的「中间件流水线流程图」，下方 5 分组精简接口表（健康 1 / 天气 3 / 认证 5 / 文章 6 / 评论 3）。
- **核心要点**：
  - Express 5 原生捕获 `async` 异常，统一错误中间件按 `RegistrationError / WeatherError / ZodError / PG 23505` 分层映射
  - Zod `.strict()` 拒绝多余未定义字段；列表接口刻意投影省略 `content` 大字段
- **口述话术**：“后端 18 个接口全部穿过同一条 Express 5 安全管道：Helmet 安全头、256KB 包体上限、强制 `no-store` 禁缓存、PostgreSQL Session、Origin+CSRF 校验与统一异常脱敏，确保任何未预期异常都不会泄露堆栈。”

#### P8 · 五道纵深安全防线（OWASP 对照）
- **版式**：5 层横向盾牌/阶梯图，每层配 1 句源码级落地证据。
- **核心要点**：
  1. **防 CSRF**：`Origin === APP_ORIGIN` + `crypto.timingSafeEqual` 比对 32 字节 CSRF
  2. **防会话固定**：登录/注册强制 `session.regenerate` 更换 `sid` 与 `csrf`
  3. **防枚举与暴力**：虚拟 `bcrypt.compare` 拉平耗时 + 脱敏发码文案 + 多级 `rateLimit`
  4. **防 XSS 注入**：Markdown `skipHtml` + 图片/链接白名单 + Mermaid `securityLevel: strict`
  5. **防密钥与资源耗尽**：第三方密钥后端驻留 + 200KB 正文上限 + 8s 上游超时
- **口述话术**：“我们在安全上遵循纵深防御原则，覆盖了 OWASP 常见高频风险。比如登录时即便邮箱不存在也会执行一次虚拟 bcrypt 比对拉平时序，发码接口对已注册邮箱也返回一致提示，彻底堵死账号枚举。”

---

### 第四章：核心功能深度拆解（P9–P12）

#### P9 · 邮箱验证码注册闭环设计
- **版式**：左侧放[页面详设篇]({% post_url 2026-12-08-nextblog-report-03-pages-and-sequence-diagrams %})的「时序图 5（精简版）」，右侧列 4 个防坑点。
- **核心要点**：
  - 验证码仅落 `HMAC-SHA256(secret, ["registration", email, nonce, code])` 摘要，数据库零明文
  - SMTP 587 STARTTLS / 465 隐式 TLS + `disableFileAccess/disableUrlAccess`
  - 前端绝对时间戳倒计时 + 改邮箱自动清码 + 失败自动刷新 CSRF
- **口述话术**：“邮箱注册看起来常见，但要把安全边界做严并不容易。我们做到了数据库不存明文码、发信失败不留有效码、同邮箱并发无法突破 60 秒冷却、前端用绝对时间戳计算倒计时杜绝漂移。”

#### P10 · Tiptap v3 所见即所得与 Markdown 双模写作
- **版式**：左图（`/admin/new` 编辑器双模实拍截图）+ 右文（3 个核心工程细节）。
- **核心要点**：
  - 集成 StarterKit、Table、TaskList、Image（禁用 Base64 防撑爆 200KB）、`@tiptap/markdown`
  - `immediatelyRender: false` 兼容 Next.js SSR；`visualDirtyRef` 防止未修改源码在切模式时被二次序列化破坏
  - 一键插入 `mermaid` 代码块、支持本地 `.md` 文件导入与未保存 `beforeunload` 离开拦截
- **口述话术**：“写作体验上，我们引入了 Tiptap v3 实现所见即所得与 Markdown 源码自由切换。这里专门加了 `visualDirtyRef` 脏标记——如果管理员只是打开文章核对一眼就切去源码模式，不会触发二次序列化破坏原有缩进格式。”

#### P11 · 双主题 Mermaid 图表与安全 Markdown 渲染管线
- **版式**：左侧管线流程图（`ReactMarkdown -> rehypeHighlight(plainText: mermaid) -> MermaidDiagram / CodeBlock`），右侧展示宣纸浅色 vs 夜墨深色同一张 SVG 的双图对比截图。
- **核心要点**：
  - 模块级 `Promise` 链 `renderQueue` 串行化渲染，解决单页多图并发调用 `mermaid.initialize` 的主题竞态
  - `MutationObserver` 监听 `html[data-theme]` 变化，自动读取 CSS 变量重绘 SVG
  - 内置 50%–250% 缩放、源码切换、复制源码、复制 SVG 图像、下载 `.svg` 五合一工具栏
- **口述话术**：“技术博客离不开架构图和时序图。我们在文章阅读页实现了双主题 Mermaid 渲染器，通过模块级串行队列消灭了多图并发渲染竞态，并且监听主题属性自动重绘 SVG，还支持直接把矢量图复制到剪贴板或下载做 PPT。”

#### P12 · 和风天气 BFF 代理、缓存降级与本地历史持久化
- **版式**：上方放「时序图 8（天气查询与缓存）」，下方 3 张并列亮点卡片。
- **核心要点**：
  - **聚合与降级**：`Promise.allSettled` 并行拉取 `now/24h/7d`，子接口无权限时保留实时天气并提示；无 Key 自动回退演示数据
  - **省额与精准错误映射**：10 分钟 TTL 双键缓存（上限 64 条）；上游 `401/403` 映射为 `502`，不与博客登录态 `401` 混淆
  - **本地历史记录**：独立纯函数模块 `weather-history.ts`，按 `locationId` 去重置顶（上限 10 条）、`historyRef` 隔离 StrictMode 副作用、`storage` 事件跨标签实时同步
- **口述话术**：“天气页展示了如何规范接入外部第三方 API。后端聚合 4 个和风接口并用 10 分钟缓存省配额；前端采用双重防竞态，并将查询历史抽离成可独立单测的纯函数模块，兼顾游客免登录体验与跨标签同步。”

---

### 第五章：交互视觉与工程质量（P13–P15）

#### P13 · 全站 11 页路由地图与典型交互时序
- **版式**：精简版「页面 × 接口矩阵」+ 突出 3 个跨页面交互设计亮点。
- **核心要点**：
  - `ArticleList` 一套组件复用首页、归档与后台三大视图，配合 200ms 防抖与 `alive` 竞态清理
  - `Editor` URL `slug` 与路径 `id` 强一致性校验防串改
  - 配套 `public/api-docs/` 提供 OpenAPI 3.1 / Scalar / Markdown 三种交互式接口文档门户
- **口述话术**：“全站 11 个页面都有清晰的权限与接口边界，我们还同步维护了 OpenAPI、Scalar 和 Markdown 三种接口文档，方便前后端协作与新人上手。”

#### P14 · Tailwind CSS v4 双主题与水墨交互氛围
- **版式**：左右分屏展示浅色「宣纸墨青」与深色「夜墨青碧」整页实拍截图，中部叠加色卡条。
- **核心要点**：
  - 仅 248 行 `globals.css` 统一管理双主题语义 Token，消除零散自定义 CSS
  - 首帧内联同步脚本 `themeInitScript` 杜绝暗色刷新闪屏；`View Transitions` 实现点击点圆形扩散切主题
  - `PageAtmosphere` 用 Web Animations API + `rAF` 阻尼柔光，收敛即停零空转，并全面响应 `prefers-reduced-motion`
- **口述话术**：“视觉上我们完成了全站 Tailwind CSS v4 迁移，克制地克制住了动效性能开销——水墨漂浮走 GPU 合成层，光标柔光静止时自动停止帧循环，并尊重系统的减少动态效果无障碍设置。”

#### P15 · 自动化测试矩阵与可测性设计
- **版式**：左侧 4 套测试覆盖表，右侧高亮「依赖注入可测性」设计图。
- **核心要点**：
  - **可测性设计**：`createApp`、`createRegistration`、`createWeatherService`、`weather-history.ts` 均支持注入 `now / mailer / fetchImpl / StorageLike`
  - **双层验证**：离线单测（8 项，0.4s 极速运行，零 DB/外网依赖）+ PostgreSQL 真库端到端集成测试
  - 每次变更必过：`pnpm typecheck` + `pnpm test:weather` / `test:api` + `pnpm build`
- **口述话术**：“为了保证每次重构都不回退，我们在所有核心工厂函数上都预留了时钟、发信器、Fetch 和存储的依赖注入点。目前天气与历史模块 8 项单测无需数据库和外网 0.4 秒即可跑完，核心业务也有真库集成测试兜底。”

---

### 第六章：现场演示、技术反思与 Q&A（P16–P18）

#### P16 · 5 分钟 Live Demo 演示动线
- **版式**：5 步编号路径图（带每步耗时与亮点标注）。
- **核心要点**：
  1. 首页阅读 & 圆形扩散切深色主题（0.5 min）
  2. 文章详情页展示 Mermaid 图表双主题自适应 + 缩放/下载 SVG（1.0 min）
  3. 天气页搜索“西湖”区县消歧 + 历史记录回查/删条/跨标签同步（1.0 min）
  4. 后台 `/admin/new` 用 Tiptap 排版并切换源码 + 演示编辑页双窗口乐观锁 `409` 拦截（1.5 min）
  5. 终端一键运行 `pnpm test:weather` 现场绿灯验收（1.0 min）
- **口述话术**：“理论讲完，下面我用 5 分钟现场演示核心流程，重点请各位关注主题切换、Mermaid 双主题图表、天气历史跨标签同步以及双窗口编辑乐观锁拦截。”

#### P17 · 现存技术债与后续演进 Roadmap
- **版式**：放[视觉安全与测试篇]({% post_url 2026-12-08-nextblog-report-05-engineering-quality-and-testing %})的「演进路线 Mermaid 图」+ 4 条具体技术债拆解。
- **核心要点**：
  - 短期：修复评论列表 `N+1` 查询为单条 `LEFT JOIN`、文章草稿本地暂存
  - 中期：天气缓存与限流迁至 Redis 支撑多实例、PostgreSQL `pg_trgm` GIN 索引替代 `ILIKE`、OSS 图片上传
  - 长期：文章详情 SSR/ISR 提升 SEO、CI/CD 自动化流水线与结构化可观测监控
- **口述话术**：“最后也汇报一下我自查出的 4 个技术债与后续演进计划。比如目前评论页查作者存在 N+1 查询、天气缓存在单机内存里，下一步计划优先用 SQL JOIN 优化评论查询，并在多实例部署前把缓存与限流切到 Redis。”

#### P18 · 封底与 Q&A
- **版式**：呼应 P1 夜墨深底，居中 `感谢聆听 · 欢迎各位老师批评指正`，下方附仓库地址与完整 7 篇在线文档入口。

---

## 4. Live Demo 现场兜底预案（防翻车清单）

1. **演示前 10 分钟必查**：确认 PostgreSQL 容器已启动、`pnpm dev` 双端口（`3000` & `4000`）正常响应、提前在本地数据库导入种子文章并准备一个测试管理员账号和一个普通用户账号。
2. **断网 / 无和风天气 Key 兜底**：由于天气后端内置了 `WEATHER_MOCK_FALLBACK=true` 离线演示模式，即使现场会议室断网或未配置真实 Key，`/weather` 依然能流畅演示城市切换、24h/7d 预报和历史记录跨标签同步，无需慌张，反而可以顺势介绍“优雅降级设计”。
3. **备用录屏**：将 5 分钟演示流程提前录成一段 1080P MP4 嵌入隐藏备用页，万一现场网络或投屏异常可无缝切视频讲解。

---

## 5. 评委高频 Q&A 刁钻追问标准应答库（10 问）

1. **Q：Next.js 本身支持 Route Handlers，为什么还要单独写一个 Express 5 后端？**
   > **答**：出于三点考虑：第一，清晰的前后端解耦，Express 服务可独立做进程运维、单元测试（Supertest）和未来对接小程序/CLI；第二，Express 生态下 `express-session + connect-pg-simple`、`helmet`、`express-rate-limit` 与全局错误中间件组合非常成熟且可控；第三，通过 Next.js `rewrites` 同源转发，既享受了同源 Cookie 的安全性，又保留了独立后端的架构弹性。
2. **Q：认证为什么选 Session Cookie 而不是现在更流行的 JWT？**
   > **答**：博客场景下登录态需要支持**服务端即时吊销**（退出即刻销毁会话、管理员降权立刻生效），且同源 Web 应用使用 `HttpOnly + SameSite=Lax` Cookie 天然防 JS 窃取，规避了 JWT 存 `localStorage` 遇 XSS 即失守以及无法主动失效的痛点；配合 `Origin + X-CSRF-Token` 双重校验，安全边界非常严密。
3. **Q：注册验证码如果两个请求同时打进来，会不会绕过 60 秒冷却？**
   > **答**：不会。我们没有用“先查再写”的业务代码逻辑，而是把冷却检查与每小时 5 次上限直接写进了 PostgreSQL 的单条 `INSERT ... ON CONFLICT DO UPDATE ... WHERE ... RETURNING` 语句，依靠数据库行级写锁天然串行化同邮箱并发。
4. **Q：验证码输错次数为什么不能在事务里直接 `throw` 报错？**
   > **答**：因为 PostgreSQL 事务一旦抛出异常就会回滚，刚执行的 `attempts = attempts + 1` 也会被撤销，攻击者就能无限试错。所以我们先正常返回 `null` 让事务提交错误计数，出事务后再统一抛 `400` 异常。
5. **Q：后台编辑文章遇到 `409` 乐观锁冲突后，前端怎么处理的？为什么不自动重试？**
   > **答**：自动重试覆盖会直接抹掉别人刚保存的修改，违背乐观锁初衷。前端收到 `409` 后会展示明确冲突提示并**保留管理员当前编辑框中的草稿**，由人工决定是否复制留存后重新加载合并。
6. **Q：一篇文章里放 5 张 Mermaid 图表时，同时渲染会出什么问题？怎么解决的？**
   > **答**：Mermaid 的 `initialize` 会修改全局配置，多张图并发初始化和渲染容易引发样式串味或 ID 冲突。我们在 `mermaid-diagram.tsx` 中维护了模块级递增 ID 和串行 Promise 链 `renderQueue`，加上 180ms 防抖与主题 `MutationObserver`，保证了多图稳定渲染与双主题同步重绘。
7. **Q：天气的历史查询记录为什么存前端 `localStorage`，而不是建 PostgreSQL 表存后端？**
   > **答**：`/weather` 是免登录公开页面，强行入库会迫使系统为匿名游客创建持久化 Session 并处理 CSRF 与垃圾数据清理，属于过度设计。存 `localStorage` 能让游客开箱即用、刷新不丢、通过 `storage` 事件跨标签同步，同时通过抽离 `weather-history.ts` 纯函数模块做到了 100% 离线单测覆盖；未来在 Roadmap 中可以为已登录用户增加云端同步。
8. **Q：如果和风天气的 24h 接口过期或 401，你的天气页面会白屏吗？**
   > **答**：不会。我们用 `Promise.allSettled` 并行拉取实时、24h 和 7d，其中 24h 和 7d 是弱依赖，失败时自动降级保留实时天气并给用户展示提示条；如果是 API Key 失效触发上游 `401/403`，后端会将其映射为 `502`，绝不原样透传 `401` 误导前端以为博客用户掉登录态。
9. **Q：你觉得当前项目里最值得马上优化的性能点是什么？**
   > **答**：第一是 `GET /api/articles/:id/comments` 里每页最多 30 条评论逐条查作者昵称的 N+1 问题，改为单条 `LEFT JOIN users` 即可把查询次数降到 1 次；第二是如果未来横向扩多节点，需要把内存天气缓存和内存限流迁移到 Redis。
10. **Q：项目从零到目前经过多次大改动（如全站迁移 Tailwind v4、接入 Tiptap），怎么保证不改坏已有功能？**
    > **答**：靠三层保障：静态层面 `pnpm typecheck` 与 `pnpm build` 兜底类型和路由预渲染；业务层面有 PostgreSQL 端到端集成测试（覆盖鉴权、CSRF、乐观锁、发码限流）和离线单测；接口层面同步维护 OpenAPI 与 Markdown 契约文档，确保前后端字段变更全程受控。

---

## 6. 全系列文档回溯

- [总览篇：全栈技术架构、目录拓扑、安全边界与演进路线]({% post_url 2026-12-08-nextblog-report-00-architecture-overview %})
- [一、数据库设计：PostgreSQL 5 表 ER 模型、迁移与并发事务]({% post_url 2026-12-08-nextblog-report-01-database-design %})
- [二、后端与接口：Express 5 流水线、18 个接口契约与核心实现]({% post_url 2026-12-08-nextblog-report-02-api-design-and-backend %})
- [三、页面详设：全站 11 个页面、接口矩阵与 10+ 张交互时序图]({% post_url 2026-12-08-nextblog-report-03-pages-and-sequence-diagrams %})
- [四、组件与函数：Tiptap/Mermaid 渲染管线与全栈功能函数手册]({% post_url 2026-12-08-nextblog-report-04-components-and-functions %})
- [五、工程质量：Tailwind v4 双主题、OWASP 安全清单与测试体系]({% post_url 2026-12-08-nextblog-report-05-engineering-quality-and-testing %})
