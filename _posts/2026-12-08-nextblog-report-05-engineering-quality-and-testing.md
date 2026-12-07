---
layout: post
title: NextBlog 项目汇报（五）：Tailwind v4 双主题视觉系统、安全加固清单与自动化测试体系
date: 2026-12-08 09:05:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/项目汇报与详设
description: 汇总 NextBlog 的宣纸墨青/夜墨青碧双主题设计 Token、全站 Tailwind CSS v4 迁移成果、面向 OWASP 维度的 10 项 Web 安全加固核对表、4 套自动化测试套件覆盖解析以及后续架构演进 Roadmap。
keywords: Tailwind CSS v4, DaisyUI v5, 设计系统, Web 安全, OWASP, 自动化测试, Roadmap, NextBlog
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

一个能经得起评审拷问的工程项目，不仅要“功能跑得通”，还要在**视觉一致性、安全纵深、自动化验证与未来演进规划**四个维度形成闭环。本篇整理 NextBlog 在这些非功能性质量维度上的落地细节。

---

## 1. 宣纸墨青 × 夜墨青碧：双主题视觉系统（Tailwind CSS v4 + DaisyUI v5）

NextBlog 通过 `src/app/globals.css` 完成了全站定制样式向 **Tailwind CSS v4 原子类 + DaisyUI v5 主题插件** 的全面迁移。`globals.css` 仅保留 248 行，清晰划分为四段：双主题 Token 定义、`@theme` 字体与动效变量、`@layer base` 基础排版与 `.markdown` 渲染排版，以及 `::view-transition` 过渡规则。

### 1.1 双主题语义色板对照表

| 语义 Token | 浅色 `fieldnotes`（宣纸墨青） | 深色 `fieldnotes-dark`（夜墨青碧） | 设计用途 |
| --- | --- | --- | --- |
| `--color-base-100` | `#faf9f6` | `#111a19` | 页面主画布底色 |
| `--color-base-200` | `#efeee8` | `#192423` | 次级容器、工具栏、骨架屏底色 |
| `--color-base-300` | `#dedfd7` | `#30403c` | 1px 精细边框与分隔线 |
| `--color-base-content` | `#252c2a` | `#e3eae5` | 主正文墨色 |
| `--color-primary` | `#2f7068` | `#83c5b3` | 品牌主色、链接、高亮边框、图表线条 |
| `--color-secondary` | `#62756d` | `#a4bcb1` | 次级强调色 |
| `--color-info` | `#326f93` | `#82b9dd` | 温差条低温端与水墨次层光晕 |
| `--color-success` | `#357257` | `#8cc9a3` | 成功反馈色 |
| `--color-warning` | `#d8ac53` | `#d8ac53` | 暖色点缀与水墨底光 |
| `--color-error` | `#a33131` | `#f0a4a4` | 警告、删除操作与错误提示 |
| `--surface` / `--muted` | `#ffffff` / `#64716a` | `#192423` / `#a7bab0` | 卡片浮起面与辅助说明文字 |

### 1.2 排版与无障碍（A11y）规范

- **字体层级**：正文使用清晰的无衬线字体（`Arial, "Microsoft YaHei", sans-serif`），标题（`h1/h2/h3`）、站点名「拾页」、页脚与温度大数字统一使用衬线字体（`"Noto Serif SC", "Songti SC", "STSong", serif`），代码与时间数字使用等宽字体（`--font-mono`）。
- **无障碍兜底**：全局配置 `:focus-visible` 2px 主题色焦点环；搜索结果播报使用 `aria-live="polite"`；按钮与删除动作均提供明确 `aria-label`；全局 `@media (prefers-reduced-motion: reduce)` 强制关闭平滑滚动与 CSS 动画，`PageAtmosphere` 与 `ThemeToggle` 的 JS 动效亦同步监听该媒体查询即时退化。

---

## 2. OWASP 维度 10 项 Web 安全加固核对清单

| # | 安全风险 | NextBlog 防护落地位置 | 具体工程实现 |
| --- | --- | --- | --- |
| 1 | **CSRF 跨站请求伪造** | `server/app.ts`（L119–135） | 全部 `POST/PUT/DELETE` 强制校验 `Origin === APP_ORIGIN` + `crypto.timingSafeEqual(X-CSRF-Token, session.csrf)` |
| 2 | **会话劫持与固定攻击** | `server/app.ts`（L102–118, L220–229） | Cookie 启用 `httpOnly: true`、`sameSite: "lax"`、生产 `secure: true`；登录/注册成功调用 `session.regenerate` 更换 `sid` 与 `csrf` |
| 3 | **XSS 跨站脚本注入** | `markdown-renderer.tsx` / `mermaid-diagram.tsx` / `markdown-composer.tsx` | `ReactMarkdown` 开启 `skipHtml`；图片地址正则白名单；链接拒绝 `javascript:`；Mermaid 启用 `securityLevel: "strict"` + `htmlLabels: false`；评论纯文本渲染 |
| 4 | **SQL 注入** | `server/app.ts` / `server/registration.ts` | 全部数据库读写均走 TypeORM QueryBuilder 命名参数或 PostgreSQL `$1/$2` 参数化占位符；`ILIKE` 搜索前转义 `%`、`_`、`\` |
| 5 | **邮箱账号枚举与时序侧信道** | `server/app.ts`（L262–266） / `server/registration.ts`（L51） | 登录不存在用户时仍执行虚拟 `bcrypt.compare` 拉平耗时；发码接口对已注册与未注册邮箱返回完全一致的脱敏文案 |
| 6 | **密码与验证码暴力破解** | `server/app.ts` / `server/registration.ts` | `bcryptjs` 12 轮哈希 + 限制 UTF-8 ≤ 72 字节；认证接口 15 分钟 30 次限流；发码 IP 10 次/时 + 原子 SQL 邮箱 60 秒冷却 & 5 次/时；单码 HMAC 摘要存储、5 分钟过期、输错 5 次即锁定（失败计数提交不回滚） |
| 7 | **越权访问（Broken Access Control）** | `server/app.ts`（L143–160, L437） | 公开注册写死 `role: "user"`；文章写接口强制 `requireAdmin`；评论删除校验 `role === "admin" \|\| comment.userId === req.account.id` |
| 8 | **并发覆盖（Lost Update）** | `server/app.ts`（L346–364） | 文章更新强制 `WHERE id = :id AND version = :version`，冲突返回 `409` 且前端保留草稿 |
| 9 | **第三方密钥与内部信息泄露** | `server/weather.ts` / `server/mail.ts` / `server/app.ts` | `QWEATHER_API_KEY` 与 SMTP 密码仅留服务端 `.env`；接口响应绝不打印异常堆栈；Nodemailer 禁用 `file/url` 访问 |
| 10 | **DoS 大包与资源耗尽** | `server/app.ts` / `server/weather.ts` / `mermaid-diagram.tsx` | JSON 请求体限 `256kb`；文章正文与导入 `.md` 限 `200,000` 字符/字节；和风天气上游 8 秒超时 + 60 次/分限流 + 内存缓存 64 条上限；Mermaid 单图限 20,000 字符 |

---

## 3. 自动化测试体系与验证矩阵

项目采用 Node.js 原生测试运行器 `tsx --test` 配合 `supertest`，分为 **无外网/无数据库离线单测** 与 **PostgreSQL 真库端到端集成测试** 两层：

| 测试套件 | 文件路径 | 依赖环境 | 核心验证场景 |
| --- | --- | --- | --- |
| **全栈核心集成测试** | `server/app.test.ts` | PostgreSQL（独立测试库/事务） | 登录/注册会话轮换、CSRF 拦截、RBAC 越权防护、文章 CRUD、乐观锁 409 冲突、评论分页与权限删除 |
| **邮箱注册安全测试** | `server/registration.test.ts` | PostgreSQL + Mock Mailer + 可控时钟 `now` | 邮箱归属校验、5 分钟过期、一次消费防重放、5 次试错锁定、60 秒冷却与并发原子限流、SMTP 失败不落有效码 |
| **和风天气代理单测** | `server/weather.test.ts` | **零外网 / 零 DB**（注入 `fetchImpl` & `now`） | 4 项用例：离线演示模式脱敏、关闭回退返回 503、`X-QW-Api-Key` 聚合与 10 分钟 TTL 缓存/强制刷新、24h 无权限降级与上游 401 映射 502 |
| **天气历史记录单测** | `src/lib/weather-history.test.ts` | **零浏览器 / 零 DB**（注入内存 `StorageLike`） | 4 项用例：去重置顶与快照更新、10 条上限裁剪与删除清空、损坏 JSON 与受限存储降级、优先按 `locationId` 恢复及旧 `lastCity` 兼容 |

### 标准化验收命令清单

{% raw %}
```powershell
# 1. 全量 TypeScript 静态类型检查
pnpm typecheck

# 2. 快速离线测试（无需启动数据库，约 0.4s 完成 8 项测试）
pnpm test:weather

# 3. 全量前后端自动化测试（需本地 PostgreSQL 就绪）
pnpm test:api

# 4. Next.js 生产构建与路由静态预渲染验证
pnpm build
```
{% endraw %}

---

## 4. 现存技术债与下一步演进 Roadmap（答辩加分视角）

在项目汇报中，主动坦诚地指出当前架构的边界与下一阶段演进思路，往往比“只说完美”更能获得评审认可：

{% raw %}
```mermaid
flowchart LR
    P1["当前版本 v1.x<br/>单实例全栈闭环<br/>内存缓存 / 本地存储 / 基础全文 ILIKE"] --> P2["短期演进 v1.5<br/>1. 评论 N+1 改为 SQL JOIN 联查<br/>2. 登录用户天气历史云端同步<br/>3. 文章草稿箱与自动本地暂存"]
    P2 --> P3["中期演进 v2.0<br/>1. 缓存与限流迁移至 Redis 支撑多实例<br/>2. PostgreSQL GIN 索引/全文检索替代 ILIKE<br/>3. 对象存储(OSS/S3)支持图片安全上传"]
    P3 --> P4["长期演进 v2.5<br/>1. SSR/ISR 文章详情直出优化 SEO<br/>2. CI/CD GitHub Actions 自动测试部署<br/>3. 可观测性：结构化日志与 Prometheus 指标"]
```
{% endraw %}

具体可落地的 4 个高频优化点：
1. **评论作者查询 N+1 优化**：目前 `GET /api/articles/:id/comments` 对每页最多 30 条评论循环执行 `findOneBy({ id: c.userId })`，可改写为单条 `LEFT JOIN users` 查询，将数据库往返从 31 次降至 1 次。
2. **多实例水平扩展**：当前天气缓存（`Map`）与 `express-rate-limit` 均驻留单进程内存，未来若水平扩容多节点，只需替换为 Redis 存储即可平滑演进。
3. **文章全文检索性能**：当前 `ILIKE '%keyword%'` 在万级文章规模下会退化为全表扫描，可引入 PostgreSQL `pg_trgm` GIN 索引或专用搜索引擎提升查询性能。
4. **阅读页 SEO 增强**：目前文章详情与首页由客户端组件请求 `/api/articles` 渲染，后续可在 Server Component 中直接读取同源数据输出首屏 HTML，大幅提升搜索引擎收录与首屏 LCP。

---

## 5. 下一篇导览

全部 6 篇技术详设文档已经闭环，最后一篇将把上述所有技术成果提炼为一份可直接用于答辩/评审的 **18 页 PPT 制作思路、视觉排版、逐页大纲、讲者话术与 Q&A 应答全案**：[项目汇报 PPT 全案]({% post_url 2026-12-08-nextblog-report-06-ppt-presentation-guide %})。
