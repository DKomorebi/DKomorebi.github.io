---
layout: post
title: 将 NextBlog / 滴墨服务端部署到 Docker：从源码适配、Dockerfile.api 到数据库迁移与反向代理全流程
date: 2026-12-17 13:45:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/工程化与部署
description: 结合滴墨（NextBlog）Express 5 + TypeScript + TypeORM + PostgreSQL 18 真实服务端源码，手把手讲解 API_HOST 网卡绑定、跨目录依赖裁剪、Dockerfile.api、Compose 健康检查编排、数据库迁移与管理员授权、以及生产 HTTPS Cookie 反向代理避坑。
keywords: Docker 部署, Express 服务端, Dockerfile, Docker Compose, PostgreSQL 18, TypeORM 迁移, Nginx 反向代理, Session Cookie, NextBlog, 滴墨
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

在上一篇 [Docker 从入门到全栈部署实战]({% post_url 2026-12-10-docker-from-zero-to-fullstack-guide %}) 中，我们梳理了容器化底层原理与“前后端同容器”的基础概念。而在真实研发与上线场景里，更常见的需求是**把后端服务端（`server/` 下的 Express + TypeORM API）与 PostgreSQL 数据库独立部署到 Docker 中**：

> **配套配置包直达**：本文涉及的全套配置文件已落地到项目仓库并提供在线查看与一键下载，详见 [Docker 部署全套配置文件源码与逐项精讲]({% post_url 2026-12-17-nextblog-docker-configs-reference %}) 或直接下载 [nextblog-docker-configs.zip](/assets/downloads/nextblog-docker/nextblog-docker-configs.zip)。

- **本地开发联调时**：后端与数据库在 Docker 里稳定常驻，前端在宿主机只跑 `pnpm dev:web`，热更新更快、环境零污染；
- **云服务器生产部署时**：服务端 API 容器独立扩缩容、独立重启与备份，前端可由独立 Next.js 容器或反向代理统一接入。

本篇完全基于当前仓库真实的 `server/` 源码（包含 Session + CSRF、SMTP 邮箱注册、和风天气代理以及最新的 `authorId` 作者归属脚本），按**“源码前置检查 → 镜像构建 → Compose 编排 → 迁移与初始化 → 反向代理上线 → 故障排查”**六个步骤，给出可直接复制落地的完整方案。

---

## 1. 服务端独立容器化拓扑图

先把网络流向看明白，后面配端口和环境变量就不会迷糊：

{% raw %}
```mermaid
flowchart LR
    Browser["浏览器客户端"] -- "HTTPS 443 / 本地 3000" --> Entry["入口层 (宿主机 Next.js 或 Nginx / Caddy)"]
    Entry -- "同源转发 /api/* -> 127.0.0.1:4000" --> HostPort["宿主机回环端口 127.0.0.1:4000"]

    subgraph DockerNet["Docker 内部隔离网络 (backend_net)"]
        HostPort -- "端口映射 4000:4000" --> Api["api 容器 (Express 监听 0.0.0.0:4000)"]
        Api -- "内部 DNS: db:5432" --> Db["db 容器 (PostgreSQL 18)"]
    end

    Db <--> Vol["命名数据卷 (blog_pg:/var/lib/postgresql)"]
```
{% endraw %}

请特别记住图中最关键的一组内外分工：
- **`db` 数据库容器**：甚至不需要向宿主机暴露 `5432` 端口（或者仅在本地调试时暴露给 `127.0.0.1:5432`），`api` 容器在 Docker 内部网络直接通过主机名 **`db:5432`** 访问它；
- **`api` 服务端容器**：容器内部监听 **`0.0.0.0:4000`**（允许来自 Docker 虚拟网桥的流量进入），而在宿主机侧映射为 **`127.0.0.1:4000:4000`**（只允许宿主机上的 Next.js 或 Nginx 转发访问，禁止公网直接扫 `4000` 端口）。

---

## 2. 动手前的 3 个服务端源码前置检查

直接拿裸代码写 `Dockerfile` 最容易在启动那一刻翻车。先核对我们项目 `server/` 里的 3 处关键代码：

### 检查点 1：`server/index.ts` 的监听网卡不能写死 `127.0.0.1`

在本机裸跑 Express 时，监听 `127.0.0.1` 最安全；但进入 Docker 容器后，每个容器拥有独立的网络命名空间——**容器里的 `127.0.0.1` 只代表该容器自己**。如果 Express 仍绑死 `127.0.0.1`，宿主机访问映射出来的 `4000` 端口会直接收到 `Empty reply from server` 或 `Connection reset by peer`。

打开 `server/index.ts`，确认监听地址支持从环境变量 `API_HOST` 读取（默认仍回退 `127.0.0.1`，兼顾本地安全与容器兼容）：

{% raw %}
```ts
// server/index.ts（第 12~20 行）
const host = process.env.API_HOST || "127.0.0.1";
const server = app.listen(
  Number(process.env.API_PORT ?? 4000),
  host,
  () =>
    console.log(
      "API ready: http://" + host + ":" + (process.env.API_PORT ?? 4000),
    ),
);
```
{% endraw %}

这样本地跑 `pnpm dev:api` 时默认仍是 `127.0.0.1`，而在 Docker 容器里只需注入 `API_HOST=0.0.0.0` 即可打通容器网桥。

### 检查点 2：`server/manage.ts` 跨目录引用了 `src/` 下的文件

很多同学写服务端镜像时只写了 `COPY server ./server`，结果一运行数据库迁移 `pnpm db:migrate` 或导入种子数据 `pnpm db:seed` 就报 `Cannot find module '../src/lib/posts'`。

原因就在 `server/manage.ts` 顶部：

{% raw %}
```ts
// server/manage.ts（第 1~3 行）
import { createDatabase } from "./db";
import { UserEntity, ArticleEntity } from "./entities";
import { posts } from "../src/lib/posts"; // <-- 跨目录引用了初始示例文章数据
```
{% endraw %}

而 `src/lib/posts.ts` 第一行又写了 `import type { Post } from "@/types/post"`（路径别名 `@/*` 定义在根目录 `tsconfig.json` 中）。因此构建服务端镜像时，除了 `server/` 目录，还必须同步拷入 **`src/lib/posts.ts`**、**`src/types/post.ts`** 和 **`tsconfig.json`**，既不需要拷入庞大的前端页面组件，又能保证 `migrate`、`seed`、`admin` 三个运维子命令全部可用。

### 检查点 3：`tsx` 位于 `devDependencies`

查看 `package.json` 中的服务端脚本：

{% raw %}
```json
{
  "scripts": {
    "start:api": "tsx server/production.ts",
    "db:migrate": "tsx server/manage.ts migrate",
    "db:seed": "tsx server/manage.ts seed",
    "admin": "tsx server/manage.ts admin"
  }
}
```
{% endraw %}

`server/production.ts` 与 `server/manage.ts` 都是直接由 **`tsx`** 执行 `.ts` 源码的，而 `tsx` 在 `package.json` 中声明在 `devDependencies` 下。这意味着：
- 如果在镜像里直接复用 `pnpm start:api`，安装依赖时不能用 `--prod` 把 `tsx` 裁掉；
- 或者可以在构建阶段先把 `server/` 编译成纯 `.js` 再用 `node` 启动。下面第 4 节我们把这两种方案都给出，推荐先用与本地脚本完全一致的标准 `Dockerfile.api`，零额外改造即可上线。

---

## 3. 第一步：创建 `.dockerignore`

在项目根目录新建 `.dockerignore`，阻止宿主机上几百 MB 的 `node_modules`、前端构建缓存和含真实密码的 `.env` 被打包进构建上下文：

{% raw %}
```gitignore
node_modules
.next
.next-fullstack
out
.pnpm-store
.git
.idea
.codex-attachments
.env
.env.*
!.env.example
*.log
*.tsbuildinfo
docs
presentations
```
{% endraw %}

---

## 4. 第二步：编写服务端专用 `Dockerfile.api`

在项目根目录新建 `Dockerfile.api`。采用分层构建：先单独拷贝 `package.json` 与 `pnpm-lock.yaml` 安装依赖（只要依赖没变，改服务端代码重打镜像只需 1~2 秒），再拷入服务端运行所需的最小文件集，并切换到非 `root` 的 `node` 用户运行：

{% raw %}
```dockerfile
# syntax=docker/dockerfile:1

# ---------- 阶段 1：安装固定锁文件依赖 ----------
FROM node:22-alpine AS deps
WORKDIR /app

RUN corepack enable

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml* .npmrc* ./
RUN pnpm install --frozen-lockfile

# ---------- 阶段 2：组装轻量服务端运行镜像 ----------
FROM node:22-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV API_HOST=0.0.0.0
ENV API_PORT=4000
ENV TZ=Asia/Shanghai

# 安装 tzdata 以支持 Asia/Shanghai 日志与数据库会话时区（可选但推荐）
RUN apk add --no-cache tzdata && corepack enable

# 1. 拷贝依赖与基础配置
COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node package.json tsconfig.json ./

# 2. 拷贝服务端源码（含 SQL 升级脚本）与 manage.ts 依赖的种子数据文件
COPY --chown=node:node server ./server
COPY --chown=node:node src/lib/posts.ts ./src/lib/posts.ts
COPY --chown=node:node src/types/post.ts ./src/types/post.ts

# 使用内置低权限账号运行，避免容器逃逸后直接获取 root 权限
USER node

EXPOSE 4000

# 健康检查：调用服务端真实的 /api/health 接口（内部会执行数据库 SELECT 1）
HEALTHCHECK --interval=20s --timeout=5s --start-period=15s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.API_PORT||4000)+'/api/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

# 直接以 exec 形式启动 tsx，确保 SIGTERM 信号能传达到 server/index.ts 触发优雅关闭
CMD ["./node_modules/.bin/tsx", "server/production.ts"]
```
{% endraw %}

### 为什么最后一行 `CMD` 不写 `["pnpm", "start:api"]`？

这是一个非常实用的容器生产技巧：
- 如果用 `pnpm start:api` 启动，容器内的 `PID 1` 进程是 `pnpm` 包管理器，当执行 `docker stop` 发送 `SIGTERM` 信号时，多一层包装可能延迟或阻碍信号传递；
- 直接运行 `["./node_modules/.bin/tsx", "server/production.ts"]`（配合 Compose 中的 `init: true`），`docker stop` 发出信号时，`server/index.ts` 里的 `process.once("SIGTERM", ...)` 会立刻捕获并依序关闭 HTTP Server、PostgreSQL Session 连接池和 TypeORM 数据源，不会留下半截断开的数据库连接。
- 同理，健康检查使用 `node -e "fetch(...)"` 而不是 `curl` 或 `wget`，不需要额外装工具包，还能跨各种精简镜像稳定工作。

---

## 5. 第三步：编写 `compose.api.yaml` 与环境变量配置

### 5.1 创建服务端部署环境变量 `.env.docker`

先生成一段高强度随机字符串作为 `SESSION_SECRET`（`server/app.ts` 强制校验长度必须 **≥ 32 个字符**，否则启动直接报错退出）：

{% raw %}
```powershell
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```
{% endraw %}

在项目根目录创建 `.env.docker`（注意 `.env.*` 已在 `.gitignore` 和 `.dockerignore` 中忽略，不会泄露到仓库）：

{% raw %}
```env
# 1. PostgreSQL 数据库密码（必填）
POSTGRES_PASSWORD=change-to-a-strong-db-password-2026

# 2. Session 签名密钥（必填，至少 32 个字符，建议用上方命令生成 64 位 hex）
SESSION_SECRET=9f1c2e7b4a0d8f3c6e1b2a9d4c7f0e8a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e

# 3. 允许发起写请求的浏览器前端同源地址（无尾斜杠！）
# 本地联调填 http://localhost:3000；线上 HTTPS 域名填 https://blog.example.com
APP_ORIGIN=http://localhost:3000

# 4. 运行模式：本地无 HTTPS 调试若遇到非 localhost 域名 Cookie 限制可暂设 development；线上 HTTPS 必须为 production
NODE_ENV=production

# 5. 可选：SMTP 注册验证码邮件（未配置时普通登录/阅读正常，点发送注册验证码会明确提示 503）
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=sender@example.com
SMTP_PASS=replace-with-smtp-authorization-code
SMTP_FROM=sender@example.com

# 6. 可选：和风天气第三方 API 代理（未配置时自动回退离线演示数据）
QWEATHER_API_HOST=https://your-host.re.qweatherapi.com
QWEATHER_API_KEY=replace-with-your-qweather-api-key
WEATHER_MOCK_FALLBACK=true
WEATHER_CACHE_TTL_MS=600000
```
{% endraw %}

### 5.2 创建 `compose.api.yaml`

在项目根目录新建 `compose.api.yaml`，将 `PostgreSQL 18` 与 `api` 服务端编排进同一私有网络：

{% raw %}
```yaml
services:
  db:
    image: postgres:18
    container_name: dimo-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: fieldnotes
      POSTGRES_USER: blog
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?请在 .env.docker 中设置 POSTGRES_PASSWORD}
      TZ: Asia/Shanghai
    # 如需在宿主机用 DataGrip / DBeaver 查看数据可保留下面这行；纯线上服务器可注释掉彻底隐藏数据库端口
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      # PostgreSQL 18 官方镜像规范：挂载到 /var/lib/postgresql 父目录
      - blog_pg:/var/lib/postgresql
    networks:
      - backend_net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U blog -d fieldnotes"]
      interval: 5s
      timeout: 3s
      retries: 12

  api:
    build:
      context: .
      dockerfile: Dockerfile.api
    image: dimo-api:latest
    container_name: dimo-api
    init: true
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      NODE_ENV: ${NODE_ENV:-production}
      API_HOST: 0.0.0.0
      API_PORT: 4000
      # 容器间通过服务名 db 访问数据库，切勿写成 127.0.0.1
      DATABASE_URL: postgresql://blog:${POSTGRES_PASSWORD}@db:5432/fieldnotes
      SESSION_SECRET: ${SESSION_SECRET:?请在 .env.docker 中设置至少 32 位的 SESSION_SECRET}
      APP_ORIGIN: ${APP_ORIGIN:-http://localhost:3000}
      SMTP_HOST: ${SMTP_HOST:-}
      SMTP_PORT: ${SMTP_PORT:-587}
      SMTP_USER: ${SMTP_USER:-}
      SMTP_PASS: ${SMTP_PASS:-}
      SMTP_FROM: ${SMTP_FROM:-}
      QWEATHER_API_HOST: ${QWEATHER_API_HOST:-}
      QWEATHER_API_KEY: ${QWEATHER_API_KEY:-}
      WEATHER_MOCK_FALLBACK: ${WEATHER_MOCK_FALLBACK:-true}
      WEATHER_CACHE_TTL_MS: ${WEATHER_CACHE_TTL_MS:-600000}
    ports:
      # 仅绑定宿主机回环网卡，供同机 Next.js 或 Nginx 反向代理安全调用
      - "127.0.0.1:4000:4000"
    networks:
      - backend_net

volumes:
  blog_pg:

networks:
  backend_net:
    driver: bridge
```
{% endraw %}

---

## 6. 第四步：构建、启动、数据库迁移与初始化全流程

下面所有命令都在项目根目录执行。建议把 `-f compose.api.yaml --env-file .env.docker` 固定带上，清晰隔离配置。

### 6.1 构建镜像并后台拉起数据库与服务端

{% raw %}
```powershell
docker compose -f compose.api.yaml --env-file .env.docker up -d --build
```
{% endraw %}

查看两个容器是否都进入了 `healthy` 状态：

{% raw %}
```powershell
docker compose -f compose.api.yaml --env-file .env.docker ps
```
{% endraw %}

正常输出中 `dimo-db` 和 `dimo-api` 的 `STATUS` 均应显示 `Up ... (healthy)`。如果 `dimo-api` 显示 `Restarting`，立即执行 `docker logs dimo-api` 查看是哪个环境变量没填对。

### 6.2 执行 TypeORM 数据库建表迁移（首次部署必做！）

注意 `server/db.ts` 中显式设置了 `synchronize: false`（生产级好习惯，防止 ORM 自动改表误删线上字段），因此**首次部署后必须手动执行一次迁移**来创建 `users`、`articles`、`comments`、`sessions`、`registration_codes` 五张核心表：

{% raw %}
```powershell
docker compose -f compose.api.yaml --env-file .env.docker exec api pnpm db:migrate
```
{% endraw %}

看到终端输出 `Migrations applied` 即代表基础表结构创建完成。

### 6.3 若代码包含“文章作者管理”功能，执行附加 SQL

如果你部署的分支已经合入了 [文章作者管理（`authorId`）]({% post_url 2026-12-17-nextblog-ownership-simple %}) 改动，再执行一次幂等的 `server/article-author.sql` 为 `articles` 表补上 `"authorId"` 外键列与复合索引：

{% raw %}
```powershell
Get-Content server/article-author.sql | docker compose -f compose.api.yaml --env-file .env.docker exec -T db psql -U blog -d fieldnotes
```
{% endraw %}

（在 Linux 服务器 bash 下写法更短：`docker compose -f compose.api.yaml --env-file .env.docker exec -T db psql -U blog -d fieldnotes < server/article-author.sql`。）

### 6.4 导入初始示例文章与授予管理员角色

{% raw %}
```powershell
# 1. 导入示例文章（可选；若已有指定管理员也可在末尾追加管理员邮箱）
docker compose -f compose.api.yaml --env-file .env.docker exec api pnpm db:seed

# 2. 先在网页注册你自己的普通账号，随后执行以下命令将其提升为 admin 管理员：
docker compose -f compose.api.yaml --env-file .env.docker exec api pnpm admin 你的注册邮箱@example.com
```
{% endraw %}

### 6.5 服务端接口三步冒烟验收

不用启动前端，先在宿主机终端直接验证 Docker 里的服务端是否完全正常工作：

{% raw %}
```powershell
# 1. 验证健康检查与 PostgreSQL 连通性（预期返回 {"ok":true}）
curl.exe -i http://127.0.0.1:4000/api/health

# 2. 验证 Session 初始化与 CSRF 令牌签发（预期返回 Set-Cookie: fieldnotes.sid=... 与 {"user":null,"csrf":"..."}）
curl.exe -i http://127.0.0.1:4000/api/auth/session

# 3. 验证文章分页查询与天气代理接口（预期返回 200 JSON）
curl.exe http://127.0.0.1:4000/api/articles
curl.exe http://127.0.0.1:4000/api/weather/status
```
{% endraw %}

四条请求全部返回 `HTTP/1.1 200 OK`，说明你的服务端已经在 Docker 容器里稳稳跑起来了！

---

## 7. 第五步：对接前端与生产 HTTPS 反向代理

服务端在 `127.0.0.1:4000` 就绪后，按你的运行场景二选一接入前端：

### 场景 A：本机开发（前端宿主机运行 + 后端 Docker 运行）

宿主机 `.env` 中保持 `API_ORIGIN=http://127.0.0.1:4000`，现在你不再需要运行 `pnpm dev`（它会同时起宿主机 Express 导致 `4000` 端口冲突），**只需单独启动前端**：

{% raw %}
```powershell
pnpm dev:web
```
{% endraw %}

打开浏览器访问 `http://localhost:3000`，Next.js 的 `rewrites` 会把所有 `/api/*` 请求无缝转发进刚才启动的 `dimo-api` Docker 容器！

### 场景 B：云服务器上线（Nginx / Caddy HTTPS 反向代理）

在云服务器上部署时，**请务必阅读 `server/app.ts` 的这两处生产安全规则**，否则上线后登录和发评论一定会卡在 Cookie 与 `403` 上：

1. 当 `NODE_ENV=production` 时，`server/app.ts` 会自动开启 `app.set("trust proxy", 1)` 与 `cookie.secure = true`；
2. 所有非 `GET` 写请求都会严格比对请求头 `Origin === APP_ORIGIN` 以及 Cookie 中的 Session `csrf === X-CSRF-Token`。

这意味着线上反向代理必须满足 **3 个硬条件**：
- `.env.docker` 中的 `APP_ORIGIN` 必须写成带 `https://` 的真实公网域名（如 `https://blog.example.com`，末尾不要带 `/`）；
- 反向代理必须透传 **`Host`**、**`X-Real-IP`**、**`X-Forwarded-For`** 和 **`X-Forwarded-Proto $scheme`**（否则 Express 认为当前不是 HTTPS 连接，不会下发 `Secure` Session Cookie！）；
- 前后端必须挂在**同一个域名下**（例如 `/api/` 转给 `127.0.0.1:4000`，其余路径转给前端 `127.0.0.1:3000`）。

参考 **Nginx** 标准配置片段：

{% raw %}
```nginx
server {
    listen 443 ssl http2;
    server_name blog.example.com;

    ssl_certificate     /etc/letsencrypt/live/blog.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/blog.example.com/privkey.pem;

    # 后端 API 流量直接转发给 Docker 服务端容器
    location /api/ {
        proxy_pass http://127.0.0.1:4000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Origin $http_origin;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 前端页面流量转发给 Next.js 服务
    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```
{% endraw %}

如果你用的是自动签发证书的 **Caddy**，配置只需 8 行（Caddy 默认自动透传 `X-Forwarded-Proto` 与 `X-Forwarded-For`）：

{% raw %}
```caddyfile
blog.example.com {
    handle /api/* {
        reverse_proxy 127.0.0.1:4000
    }
    handle {
        reverse_proxy 127.0.0.1:3000
    }
}
```
{% endraw %}

---

## 8. 常见报错速查与日常运维清单

### 8.1 常见故障速查表

| 现象 / 报错信息 | 根因定位 | 解决方法 |
| --- | --- | --- |
| `SESSION_SECRET 至少需要 32 个字符` | `.env.docker` 未传或密钥太短 | 生成 64 位随机 hex 填入 `.env.docker` 并重启 |
| 宿主机 `curl 127.0.0.1:4000/api/health` 报 `Connection reset` / `Empty reply` | 容器内 Express 绑在了 `127.0.0.1` 而非 `0.0.0.0` | 检查 `server/index.ts` 已读取 `process.env.API_HOST` 且容器环境变量 `API_HOST=0.0.0.0` |
| 登录/注册报 `403 请求来源不被允许` | 浏览器发出的 `Origin` 头与容器 `APP_ORIGIN` 不一致（例如 `127.0.0.1:3000` vs `localhost:3000`，或 `http` vs `https`） | 确保浏览器访问地址与 `.env.docker` 中的 `APP_ORIGIN` 协议、域名、端口一字不差 |
| 登录返回 200 但紧接着刷新掉登录、写请求报 `403 页面验证已过期` | `NODE_ENV=production` 开启了 `Secure` Cookie，但你用非 `localhost` 的纯 HTTP 访问，或 Nginx 漏传了 `X-Forwarded-Proto` | 线上配齐 HTTPS + `X-Forwarded-Proto $scheme`；内网纯 HTTP 测试时将 `NODE_ENV` 设为 `development` |
| `relation "users" does not exist` | 数据库容器刚建好，还没跑迁移 | 执行 `docker compose -f compose.api.yaml --env-file .env.docker exec api pnpm db:migrate` |
| 宿主机跑 `pnpm dev` 报 `EADDRINUSE :::4000` | Docker 里的 `dimo-api` 已经占用了 `127.0.0.1:4000` | 宿主机改用 `pnpm dev:web` 只起前端，不要重复起两份后端 |

### 8.2 日常发版更新与数据库备份命令

{% raw %}
```powershell
# 1. 拉取最新服务端代码后重新构建并无缝替换 api 容器（db 数据卷不受影响）
git pull origin main
docker compose -f compose.api.yaml --env-file .env.docker up -d --build api

# 2. 实时查看服务端运行日志
docker compose -f compose.api.yaml --env-file .env.docker logs -f --tail 100 api

# 3. 备份容器内的 PostgreSQL 数据库到宿主机 SQL 文件
docker compose -f compose.api.yaml --env-file .env.docker exec -T db pg_dump -U blog -d fieldnotes > backup-fieldnotes.sql

# 4. 从备份 SQL 文件恢复数据库
Get-Content backup-fieldnotes.sql | docker compose -f compose.api.yaml --env-file .env.docker exec -T db psql -U blog -d fieldnotes
```
{% endraw %}
