---
layout: post
title: NextBlog / 滴墨 Docker 部署全套配置文件源码与逐项精讲（附一键下载包）
date: 2026-12-17 14:45:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/工程化与部署
description: 汇总已落地到仓库的全套 Docker 生产配置文件（.dockerignore、.gitattributes、.env.docker.example、entrypoint-api.sh、Dockerfile.api、全栈 Dockerfile、compose.api.yaml、compose.fullstack.yaml 与 nginx.example.conf），提供完整源码、下载包与逐项设计说明。
keywords: Docker 配置文件, Dockerfile.api, Docker Compose, entrypoint.sh, LF 换行符, PostgreSQL 18, Nginx 反向代理, NextBlog, 滴墨
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

配套阅读：[Docker 从入门到全栈部署实战]({% post_url 2026-12-10-docker-from-zero-to-fullstack-guide %}) · [服务端部署到 Docker 全流程教程]({% post_url 2026-12-17-nextblog-backend-docker-deployment %})

为了避免手工从教程里一段段复制拼贴容易漏掉隐藏文件或踩到 Windows 换行符报错，这套服务端与全栈 Docker 部署所需的 **9 个完整配置文件** 已经全部写入 `NextBlog` 主仓库（提交 `da3125b`），同时打包放进了本博客静态资源目录，在公司可直接下载或在线对照。

---

## 1. 一键下载与目录结构总览

- **整套配置一键下载（解压到项目根目录即用）**：[下载 nextblog-docker-configs.zip](/assets/downloads/nextblog-docker/nextblog-docker-configs.zip)
- **单文件在线查看**：
  - [Dockerfile.api](/assets/downloads/nextblog-docker/Dockerfile.api)（服务端独立生产镜像）
  - [Dockerfile](/assets/downloads/nextblog-docker/Dockerfile)（前后端一体全栈镜像）
  - [compose.api.yaml](/assets/downloads/nextblog-docker/compose.api.yaml)（服务端 + PostgreSQL 18 编排）
  - [compose.fullstack.yaml](/assets/downloads/nextblog-docker/compose.fullstack.yaml)（全栈 + PostgreSQL 18 编排）
  - [entrypoint-api.sh](/assets/downloads/nextblog-docker/entrypoint-api.sh)（自动迁移与 PID 1 信号转发入口脚本）
  - [env.docker.example](/assets/downloads/nextblog-docker/env.docker.example)（环境变量模板，落地时重命名为 `.env.docker`）
  - [dockerignore.txt](/assets/downloads/nextblog-docker/dockerignore.txt)（落地时重命名为 `.dockerignore`）
  - [gitattributes.txt](/assets/downloads/nextblog-docker/gitattributes.txt)（落地时重命名为 `.gitattributes`）
  - [nginx.example.conf](/assets/downloads/nextblog-docker/nginx.example.conf)（线上 HTTPS Nginx 反向代理模板）

落盘到项目根目录后的文件树如下：

{% raw %}
```text
blog/
├── .dockerignore              # 隔离 node_modules、.next* 与本地敏感 .env
├── .gitattributes             # 强制锁定 *.sh 与 Dockerfile* 为 LF 换行符
├── .gitignore                 # 新增 !.env.docker.example 白名单
├── .env.docker.example        # Docker 专用环境变量模板（复制为 .env.docker 使用）
├── Dockerfile.api             # 方案 A：仅部署 Express + TypeORM 服务端镜像
├── Dockerfile                 # 方案 B：Next.js 16 + Express 全栈一体镜像
├── compose.api.yaml           # 方案 A 编排：PostgreSQL 18 + api 容器
├── compose.fullstack.yaml     # 方案 B 编排：PostgreSQL 18 + app 全栈容器
├── docker/
│   ├── entrypoint-api.sh      # 容器启动前自动执行 db:migrate 并用 exec 移交 PID 1
│   └── nginx.example.conf     # 云服务器 HTTPS 同源反向代理配置
└── package.json               # 新增 pnpm docker:api:* 与 docker:fullstack:* 快捷脚本
```
{% endraw %}

### 30 秒极速启动步骤

{% raw %}
```powershell
# 1. 复制环境变量模板并填入你的数据库密码与 64 位随机 SESSION_SECRET
Copy-Item .env.docker.example .env.docker
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# 2A. 仅将服务端 + PostgreSQL 18 部署进 Docker（推荐本地前端 pnpm dev:web 联调或后端独立部署）
pnpm docker:api:up

# 2B. 或者将 Next.js 前端 + Express 后端 + PostgreSQL 18 全量部署进 Docker
pnpm docker:fullstack:up
```
{% endraw %}

---

## 2. 逐个配置文件源码与关键设计精讲

### 2.1 `.gitattributes` —— 根治 Windows 写 Shell 脚本进 Linux 容器必踩的 `CRLF` 坑

在 Windows 上默认用 Git 拉取代码时，Git 的 `core.autocrlf=true` 会把 `.sh` 脚本末尾的 `\n` 偷偷改成 `\r\n`。一旦拷进 Alpine Linux 容器执行 `ENTRYPOINT ["./docker/entrypoint-api.sh"]`，Linux 内核会把第一行识别成 `#!/bin/sh\r`，直接报错 `exec ./docker/entrypoint-api.sh: no such file or directory`！

通过 `.gitattributes` 从版本库源头锁死 `LF`：

{% raw %}
```gitattributes
# 确保容器入口 Shell 脚本在 Windows 检出时始终保持 LF 换行符，防止 Alpine 容器报 exec 格式错误
*.sh text eol=lf
Dockerfile* text eol=lf
```
{% endraw %}

> **额外注意 `.gitignore` 白名单**：项目原有的 `.gitignore` 写了 `.env*`，如果不加白名单，`.env.docker.example` 也会被 Git 忽略无法推送。因此 `.gitignore` 中同步加上了一行 `!.env.docker.example`。

---

### 2.2 `.dockerignore` —— 把构建上下文从几百 MB 降到几百 KB

{% raw %}
```gitignore
# 依赖与构建缓存
node_modules
.next
.next-fullstack
out
.pnpm-store
*.tsbuildinfo
*.log

# 版本控制与编辑器配置
.git
.gitignore
.idea
.vscode
.codex-attachments

# 本地敏感环境变量（仅保留示例模板）
.env
.env.*
!.env.example
!.env.docker.example

# 非运行期文档与演示材料
docs
presentations
README.md
```
{% endraw %}

**关键点**：
1. 排除宿主机 Windows 架构的 `node_modules`，防止把 Windows 原生二进制包拷进 Alpine Linux 导致报错；
2. 排除 `.env` 与 `.env.*`，确保本机开发库密码、SMTP 授权码与和风天气 Key 绝不会被意外烤进镜像层里。

---

### 2.3 `docker/entrypoint-api.sh` —— 自动迁移与 `exec` PID 1 优雅停机

很多同学部署好容器后忘了跑 `pnpm db:migrate`，结果访问接口直接报 `500 (relation "users" does not exist)`。我们专门写了一个 11 行的入口脚本：

{% raw %}
```sh
#!/bin/sh
set -eu

if [ "${AUTO_MIGRATE:-true}" = "true" ]; then
  echo "[entrypoint] Running TypeORM database migrations..."
  ./node_modules/.bin/tsx server/manage.ts migrate
fi

echo "[entrypoint] Starting Express API server on ${API_HOST:-0.0.0.0}:${API_PORT:-4000}..."
exec ./node_modules/.bin/tsx server/production.ts
```
{% endraw %}

**3 个细节**：
1. `set -eu`：如果数据库迁移报错失败，容器立即以非 0 状态码退出告警，绝不带着残缺表结构带病启动；
2. `AUTO_MIGRATE` 默认开启：TypeORM 的 `runMigrations()` 天然幂等（已跑过的迁移记录在 `migrations` 表中会自动跳过），首次启动自动建表，后续重启零副作用；若多副本部署想关闭自动迁移，只需在 `.env.docker` 设 `AUTO_MIGRATE=false`；
3. 最后一行 **`exec`**：用 Node/tsx 进程**替换**当前 `sh` 进程成为容器主进程，使得 `docker stop` 发出的 `SIGTERM` 能直接触发 `server/index.ts` 中的连接池优雅关闭逻辑。

---

### 2.4 `Dockerfile.api` —— 服务端独立生产镜像

{% raw %}
```dockerfile
# syntax=docker/dockerfile:1
# ==============================================================================
# 滴墨（NextBlog）服务端专用镜像 Dockerfile.api
# 仅打包 Express + TypeORM 服务端与管理脚本所需最小文件集，不含庞大的前端页面源码
# ==============================================================================

# ---------- 阶段 1：安装锁定依赖（充分利用镜像分层缓存） ----------
FROM node:22-alpine AS deps
WORKDIR /app

RUN corepack enable

COPY package.json pnpm-lock.yaml pnpm-workspace.yaml* .npmrc* ./
RUN pnpm install --frozen-lockfile

# ---------- 阶段 2：组装非 root 轻量运行镜像 ----------
FROM node:22-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV API_HOST=0.0.0.0
ENV API_PORT=4000
ENV AUTO_MIGRATE=true
ENV TZ=Asia/Shanghai

RUN apk add --no-cache tzdata && corepack enable

# 1. 拷贝依赖与 TypeScript 路径别名配置
COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --chown=node:node package.json tsconfig.json ./

# 2. 拷贝服务端源码及 manage.ts seed 跨目录引用的初始文章数据与类型
COPY --chown=node:node server ./server
COPY --chown=node:node src/lib/posts.ts ./src/lib/posts.ts
COPY --chown=node:node src/types/post.ts ./src/types/post.ts
COPY --chown=node:node docker/entrypoint-api.sh ./docker/entrypoint-api.sh

# 规范化脚本换行符（防 Windows CRLF 污染）并赋予可执行权限
RUN sed -i 's/\r$//' ./docker/entrypoint-api.sh && chmod +x ./docker/entrypoint-api.sh

USER node

EXPOSE 4000

# 健康检查：请求服务端真实的 /api/health 接口（内部验证 PostgreSQL SELECT 1）
HEALTHCHECK --interval=20s --timeout=5s --start-period=15s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.API_PORT||4000)+'/api/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

ENTRYPOINT ["./docker/entrypoint-api.sh"]
```
{% endraw %}

**关键点**：
- `RUN sed -i 's/\r$//' ./docker/entrypoint-api.sh && chmod +x ...`：即使有人没通过 Git 而是直接在 Windows 记事本里新建保存了脚本，镜像构建期也会自动剥离 `\r` 回车符，实现双保险；
- 精确拷入 `src/lib/posts.ts`、`src/types/post.ts` 与 `tsconfig.json`，确保容器内执行 `pnpm db:seed` 和 `pnpm admin` 不会报跨目录模块缺失。

---

### 2.5 `compose.api.yaml` —— 服务端 + PostgreSQL 18 编排

{% raw %}
```yaml
services:
  db:
    image: postgres:18
    container_name: dimo-db
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-fieldnotes}
      POSTGRES_USER: ${POSTGRES_USER:-blog}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?请在 .env.docker 中设置 POSTGRES_PASSWORD}
      TZ: Asia/Shanghai
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - blog_pg:/var/lib/postgresql
    networks:
      - backend_net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER:-blog} -d $${POSTGRES_DB:-fieldnotes}"]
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
      AUTO_MIGRATE: ${AUTO_MIGRATE:-true}
      API_HOST: 0.0.0.0
      API_PORT: 4000
      DATABASE_URL: postgresql://${POSTGRES_USER:-blog}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB:-fieldnotes}
      SESSION_SECRET: ${SESSION_SECRET:?请在 .env.docker 中设置至少 32 位的 SESSION_SECRET}
      APP_ORIGIN: ${APP_ORIGIN:-http://localhost:3000}
      SMTP_HOST: ${SMTP_HOST:-}
      SMTP_PORT: ${SMTP_PORT:-587}
      SMTP_USER: ${SMTP_USER:-}
      SMTP_PASS: ${SMTP_PASS:-}
      SMTP_FROM: ${SMTP_FROM:-}
      QWEATHER_API_HOST: ${QWEATHER_API_HOST:-}
      QWEATHER_API_KEY: ${QWEATHER_API_KEY:-}
      QWEATHER_GEO_HOST: ${QWEATHER_GEO_HOST:-}
      WEATHER_MOCK_FALLBACK: ${WEATHER_MOCK_FALLBACK:-true}
      WEATHER_CACHE_TTL_MS: ${WEATHER_CACHE_TTL_MS:-600000}
    ports:
      - "127.0.0.1:${API_PORT:-4000}:4000"
    networks:
      - backend_net

volumes:
  blog_pg:

networks:
  backend_net:
    driver: bridge
```
{% endraw %}

> **Compose 转义小细节**：注意 `db.healthcheck.test` 里写的是 **`$${POSTGRES_USER:-blog}`**（双美元符号 `$$`）。在 Compose 文件中，单个 `$` 会在宿主机解析 `.env.docker` 时替换，而写成 `$$` 则会把原生的 `${POSTGRES_USER}` 传给容器内部的 Shell 读取容器自身环境变量，即使只单独运行 `db` 容器也照样稳健。

---

### 2.6 `Dockerfile` 与 `compose.fullstack.yaml` —— 全栈一体交付备选方案

当你希望在服务器上连宿主机 Node 环境都不装、直接一键把 Next.js 前端和 Express 后端一起跑起来时，使用这套三阶段构建的 `Dockerfile` + `compose.fullstack.yaml`：

{% raw %}
```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS deps
WORKDIR /app
RUN corepack enable
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml* .npmrc* ./
RUN pnpm install --frozen-lockfile

FROM node:22-alpine AS builder
WORKDIR /app
RUN corepack enable
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ARG API_ORIGIN=http://127.0.0.1:4000
ENV API_ORIGIN=${API_ORIGIN}
ENV NEXT_TELEMETRY_DISABLED=1
RUN pnpm build

FROM node:22-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV API_HOST=127.0.0.1
ENV API_PORT=4000
ENV PORT=3000
ENV TZ=Asia/Shanghai
RUN apk add --no-cache tzdata && corepack enable

COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --from=builder --chown=node:node /app/.next-fullstack ./.next-fullstack
COPY --from=builder --chown=node:node /app/public ./public
COPY --from=builder --chown=node:node /app/server ./server
COPY --from=builder --chown=node:node /app/src/lib/posts.ts ./src/lib/posts.ts
COPY --from=builder --chown=node:node /app/src/types/post.ts ./src/types/post.ts
COPY --from=builder --chown=node:node /app/package.json /app/next.config.ts /app/tsconfig.json ./

USER node
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD node -e "fetch('http://127.0.0.1:'+(process.env.PORT||3000)+'/api/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"

CMD ["sh", "-c", "if [ \"${AUTO_MIGRATE:-true}\" = \"true\" ]; then ./node_modules/.bin/tsx server/manage.ts migrate; fi && exec pnpm start"]
```
{% endraw %}

对应的 `compose.fullstack.yaml` 仅对外向宿主机回环暴露 `127.0.0.1:3000:3000`，Express 在容器内部走 `127.0.0.1:4000` 闭环通信，连后端端口都无需映射出容器。

---

### 2.7 `.env.docker.example`、`docker/nginx.example.conf` 与 `package.json` 快捷脚本

`.env.docker.example`：

{% raw %}
```env
POSTGRES_DB=fieldnotes
POSTGRES_USER=blog
POSTGRES_PASSWORD=change-to-a-strong-db-password-2026
SESSION_SECRET=replace-with-64-char-hex-secret-generated-by-node-crypto-module
APP_ORIGIN=http://localhost:3000
NODE_ENV=production
AUTO_MIGRATE=true
API_PORT=4000
WEB_PORT=3000

SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
SMTP_FROM=

QWEATHER_API_HOST=
QWEATHER_API_KEY=
QWEATHER_GEO_HOST=
WEATHER_MOCK_FALLBACK=true
WEATHER_CACHE_TTL_MS=600000
```
{% endraw %}

`package.json` 中已配好的 6 条快捷运维命令：

{% raw %}
```json
{
  "scripts": {
    "docker:api:up": "docker compose -f compose.api.yaml --env-file .env.docker up -d --build",
    "docker:api:down": "docker compose -f compose.api.yaml --env-file .env.docker down",
    "docker:api:logs": "docker compose -f compose.api.yaml --env-file .env.docker logs -f --tail 100 api",
    "docker:api:migrate": "docker compose -f compose.api.yaml --env-file .env.docker exec api pnpm db:migrate",
    "docker:fullstack:up": "docker compose -f compose.fullstack.yaml --env-file .env.docker up -d --build",
    "docker:fullstack:down": "docker compose -f compose.fullstack.yaml --env-file .env.docker down"
  }
}
```
{% endraw %}

线上 HTTPS Nginx 反向代理模板 `docker/nginx.example.conf`：

{% raw %}
```nginx
server {
    listen 80;
    server_name blog.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl http2;
    server_name blog.example.com;

    ssl_certificate     /etc/letsencrypt/live/blog.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/blog.example.com/privkey.pem;

    client_max_body_size 1m;

    location /api/ {
        proxy_pass http://127.0.0.1:4000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header Origin $http_origin;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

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
