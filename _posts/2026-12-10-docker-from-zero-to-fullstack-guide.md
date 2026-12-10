---
layout: post
title: Docker 从入门到全栈部署实战：核心原理、高频命令与滴墨（dimo）容器化指南
date: 2026-12-10 11:20:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/工程化与部署
description: 从第一性原理讲透镜像、容器、数据卷与网络，提供日常高频 Docker 命令速查表，并结合滴墨（dimo）Next.js 16 + Express + PostgreSQL 18 真实源码演示多阶段 Dockerfile 与 Docker Compose 全栈编排及避坑指南。
keywords: Docker, Docker Compose, Dockerfile, 多阶段构建, PostgreSQL 18, Next.js 16, Express, 容器化部署, 滴墨
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

在团队协作和项目上线时，最让人头疼的一句话莫过于：**“这段代码在我电脑上明明是好的，怎么到你那儿就跑不起来？”**

Node.js 版本差了一个大版本、PostgreSQL 本地装的是 15 而队友装的是 18、Windows 路径大小写不敏感而 Linux 服务器区分大小写、卸载数据库没卸干净把注册表和端口占死……这些“环境漂移”问题消耗了大量无意义的排查时间。

**Docker 的本质，就是把“应用程序 + 运行依赖 + 系统环境配置”一起打包成一个标准化的只读快照（镜像），让它在任何安装了 Docker 的机器上都能以完全一致的方式秒级启动。**

本篇从零开始，先用最直白的语言讲清 Docker 核心概念与日常必背命令，再结合 **滴墨（dimo）全栈博客（Next.js 16 + Express 5 + PostgreSQL 18 + pnpm）** 的真实源码，手把手完成数据库容器、多阶段构建 `Dockerfile` 与 `Docker Compose` 全栈编排。

---

## 1. 第一性原理：容器到底是什么？和虚拟机有什么区别？

很多初学者把 Docker 容器理解成“轻量级虚拟机”，这个比喻有助于入门，但不够准确：

- **传统虚拟机（VM）**：在宿主机上模拟出一整套虚拟硬件，再安装一个完整的客户机操作系统（Guest OS，动辄几个 GB），启动需要几十秒到几分钟，内存开销大。
- **Docker 容器（Container）**：**没有独立的操作系统内核，容器本质上只是宿主机上的一个受隔离的普通进程**。它借助 Linux 内核的三项原生能力实现“像独立机器一样”的体验：
  1. **Namespace（命名空间）**：隔离“看得到什么”——让进程拥有自己独立的 PID 进程树、网络端口、文件系统挂载点和主机名；
  2. **Cgroups（控制组）**：限制“能用多少资源”——限制该进程最多只能用多少 CPU 和内存，防止把宿主机拖垮；
  3. **UnionFS（联合文件系统）**：实现“分层镜像复用”——多个容器共享同一份只读基础层（如 Alpine Linux + Node 22），只在最顶层挂载薄薄一层可写层，体积小、启动只需几百毫秒。

### 核心五要素关系图

使用 Docker 时，你打交道的所有命令都围绕下面五个概念展开：

{% raw %}
```mermaid
flowchart LR
    Dockerfile["Dockerfile (构建食谱)"] -- "docker build" --> Image["镜像 Image (只读安装包/分层模板)"]
    Registry["镜像仓库 Registry (Docker Hub / GHCR)"] -- "docker pull" --> Image
    Image -- "docker push" --> Registry
    Image -- "docker run / compose up" --> Container["容器 Container (运行中的隔离进程)"]
    Volume["数据卷 Volume (宿主机持久化目录)"] <--> Container
    Network["虚拟网络 Network (容器间 DNS 互通)"] <--> Container
```
{% endraw %}

| 核心概念 | 通俗类比 | 关键特性 |
| --- | --- | --- |
| **镜像（Image）** | 游戏安装包 / 面向对象里的「类（Class）」 | **只读、分层存储**；由 `Dockerfile` 构建或从仓库拉取 |
| **容器（Container）** | 启动后的游戏进程 / 类的「实例（Instance）」 | 在镜像顶部加了一层**临时可写层**；销毁容器后临时层随之消失 |
| **仓库（Registry）** | 应用商店 / Git 远程仓库（如 Docker Hub） | 按 `仓库名:标签`（如 `postgres:18`、`node:22-alpine`）分发镜像 |
| **数据卷（Volume）** | 外接移动硬盘 | 生命周期独立于容器；**数据库文件必须放进数据卷**，否则删容器即删库 |
| **网络（Network）** | 虚拟路由器 / 局域网交换机 | 同一个自定义网络内的容器可以直接用**服务名**（如 `http://db:5432`）互相访问 |

---

## 2. 环境准备与快速自检

- **Windows 10/11**：推荐开启 **WSL 2** 后安装 **Docker Desktop**（在 Settings → Resources → WSL Integration 中勾选你常用的发行版）。
- **macOS**：安装 Docker Desktop 或更轻量的 **OrbStack**。
- **Linux 服务器**：直接通过官方软件源安装 `docker-ce` 与 `docker-compose-plugin`（注意现代版本命令是带空格的 **`docker compose`**，不再是旧版 Python 写的带连字符 `docker-compose`）。

打开终端运行下面三条命令，确认守护进程（Docker Daemon）已就绪：

{% raw %}
```powershell
docker --version
docker compose version
docker info
```
{% endraw %}

---

## 3. 高频命令速查手册（覆盖 90% 日常工作）

不需要死记几百个冷门参数，把下面这组按生命周期整理的命令练熟即可应付绝大多数开发与部署场景。

### 3.1 镜像管理（Image）

{% raw %}
```powershell
# 拉取指定版本的官方镜像（强烈建议写明版本号，不要无脑用 :latest）
docker pull postgres:18
docker pull node:22-alpine

# 查看本机已缓存的所有镜像与体积
docker images

# 根据当前目录的 Dockerfile 构建镜像，命名为 dimo-blog:1.0.0（注意末尾有个点 . 表示构建上下文）
docker build -t dimo-blog:1.0.0 .

# 清理所有未被任何容器引用的悬空（dangling）构建缓存镜像，释放磁盘
docker image prune -f
```
{% endraw %}

### 3.2 容器启停与核心参数拆解（Container）

先看一条启动开发数据库的完整命令，把每个高频旗标一次认清：

{% raw %}
```powershell
docker run -d `
  --name dimo-pg `
  --restart unless-stopped `
  -p 127.0.0.1:5432:5432 `
  -e POSTGRES_DB=fieldnotes `
  -e POSTGRES_USER=blog `
  -e POSTGRES_PASSWORD=replace-with-strong-password `
  -v dimo_pg_data:/var/lib/postgresql `
  postgres:18
```
{% endraw %}

逐项拆解这条命令里的关键细节：

1. **`-d`（Detached）**：后台守护运行，不占用当前终端窗口。
2. **`--name dimo-pg`**：给容器起一个好记的唯一名字；后续启停、看日志直接写 `dimo-pg`，不用去抄随机哈希 ID。
3. **`--restart unless-stopped`**：机器重启或进程意外退出时自动拉起，直到你手动 `docker stop`。
4. **`-p 127.0.0.1:5432:5432`（安全重点！）**：语法是 `宿主机监听IP:宿主机端口:容器端口`。
   - 如果裸写 `-p 5432:5432`，默认绑定 `0.0.0.0:5432`（在 Linux 云服务器上甚至可能绕过 `ufw` 防火墙直接把数据库暴露到公网！）；
   - 加上 **`127.0.0.1:`** 后，仅允许本机进程连接数据库，阻断外部扫描风险。
5. **`-e KEY=VALUE`（或 `--env-file .env`）**：向容器注入环境变量。
6. **`-v dimo_pg_data:/var/lib/postgresql`**：把名为 `dimo_pg_data` 的持久化数据卷挂载到容器内部数据目录。

容器生命周期日常操作：

{% raw %}
```powershell
docker ps                  # 查看正在运行的容器
docker ps -a               # 查看所有容器（包含启动失败秒退的容器，排错必用）
docker stop dimo-pg        # 优雅停止容器（发送 SIGTERM）
docker start dimo-pg       # 重新启动已停止的容器
docker rm -f dimo-pg       # 强制停止并删除容器（不会删除命名数据卷）
```
{% endraw %}

### 3.3 运维排错四板斧

当容器状态显示 `Exited (1)` 或接口连不上时，按以下顺序排查：

{% raw %}
```powershell
# 1. 看日志：实时追踪最后 100 行标准输出与报错栈
docker logs -f --tail 100 dimo-pg

# 2. 进容器：在运行中的容器内打开交互式终端（Alpine 镜像用 sh，Debian/Ubuntu 用 bash）
docker exec -it dimo-pg sh
# 或直接执行单条命令，例如进入 psql 命令行：
docker exec -it dimo-pg psql -U blog -d fieldnotes

# 3. 查配置：查看容器真实挂载路径、IP 地址、环境变量与退出码
docker inspect dimo-pg

# 4. 看资源：实时监控各容器的 CPU、内存、网络 I/O 占用
docker stats
```
{% endraw %}

---

## 4. 数据持久化与网络模型：读懂项目的 `compose.yaml`

### 4.1 三种挂载方式的边界

| 挂载类型 | 语法示例 | 谁管理目录 | 典型用途 |
| --- | --- | --- | --- |
| **命名卷（Named Volume）** | `-v blog_pg:/var/lib/postgresql` | Docker 自动管理 | **数据库存储首选**，跨平台性能最好（尤其在 WSL2/macOS 下无文件权限坑） |
| **绑定挂载（Bind Mount）** | `-v ./nginx.conf:/etc/nginx/nginx.conf:ro` | 宿主机指定路径 | 挂载配置文件、或本地开发时把源码实时映射进容器热更新 |
| **内存挂载（tmpfs）** | `--tmpfs /tmp` | 宿主机内存 | 存放临时缓存或敏感一次性令牌，停止容器即彻底擦除 |

### 4.2 逐行解读滴墨（dimo）项目的 `compose.yaml`

打开我们项目根目录现有的 `compose.yaml`：

{% raw %}
```yaml
services:
  db:
    image: postgres:18
    environment:
      POSTGRES_DB: fieldnotes
      POSTGRES_USER: blog
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
    ports:
      - "127.0.0.1:5432:5432"
    volumes:
      - blog_pg:/var/lib/postgresql
volumes:
  blog_pg:
```
{% endraw %}

这份看似只有 13 行的配置里藏着 **3 个非常讲究的工程细节**：

1. **PostgreSQL 18 官方镜像挂载路径新规**：
   在 PostgreSQL 17 及更早版本中，大家习惯挂载 `/var/lib/postgresql/data`。从 **`postgres:18`** 官方镜像开始，镜像将 `PGDATA` 调整为按主版本号划分子目录（`/var/lib/postgresql/18/docker`），并把 `VOLUME` 声明在父目录 **`/var/lib/postgresql`**，以便未来大版本 `pg_upgrade` 就地升级更加顺滑。照抄旧教程挂错路径会导致数据未进入预期卷结构。
2. **环境变量强制校验语法 `${VAR:?错误提示}`**：
   `${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}` 表示：如果根目录 `.env` 中没有设置 `POSTGRES_PASSWORD` 或值为空，`docker compose up` 会立刻报错拒绝启动，**绝不允许空密码或弱默认密码溜进运行环境**。
3. **仅绑定回环地址 `127.0.0.1:5432:5432`**：
   本地运行 `pnpm dev` 时，宿主机上的 Express 通过 `127.0.0.1:5432` 访问容器内的 PostgreSQL，而局域网其他机器无法直接探测你的数据库端口。

日常启动和销毁这套开发数据库只需：

{% raw %}
```powershell
# 读取同目录 .env 并后台启动数据库
docker compose up -d

# 查看服务状态与日志
docker compose ps
docker compose logs -f db

# 停止并移除容器（保留 blog_pg 数据卷，下次 up 数据仍在）
docker compose down

# 危险操作：停止容器并连同 blog_pg 数据卷一起彻底清空（仅重置测试环境时使用！）
docker compose down -v
```
{% endraw %}

---

## 5. 编写生产级多阶段 `Dockerfile`：打包滴墨全栈应用

如果只想在本地开发，只把数据库放进 Docker、前后端在宿主机跑 `pnpm dev` 是最舒服的模式。但如果要部署到 Linux 服务器，我们就需要把 **Next.js 16 前端 + Express 5 后端** 也打包成标准镜像。

### 第一步：先写 `.dockerignore`（90% 新手会忘的关键文件）

执行 `docker build` 时，Docker 会把当前目录下的所有文件打包作为“构建上下文”发给守护进程。如果不写 `.dockerignore`，Windows 上几百 MB 的 `node_modules`、编译产物以及包含密钥的 `.env` 都会被塞进构建上下文，既慢又不安全！

在项目根目录创建 `.dockerignore`：

{% raw %}
```gitignore
node_modules
.next
.next-fullstack
out
.pnpm-store
.git
.idea
.env
.env.*
!.env.example
*.log
*.tsbuildinfo
docs
presentations
```
{% endraw %}

### 第二步：多阶段构建 `Dockerfile`（缓存友好 + 最小体积 + 非 root 运行）

为什么要用**多阶段构建（Multi-stage Build）**？
- 构建 Next.js 需要完整的源码和构建缓存，但如果直接把构建阶段拿来运行，镜像体积臃肿且暴露构建工具；
- 拆成 **`deps`（装依赖）→ `builder`（跑构建）→ `runner`（最小运行层）** 三阶段后，只要 `package.json` 和 `pnpm-lock.yaml` 没变，改业务代码重新构建时 `pnpm install` 这一层会 **100% 命中 Docker 缓存**，几秒钟就能出包！

结合滴墨（dimo）项目的 `package.json`（构建产物目录为 `.next-fullstack`，启动命令为 `pnpm start` 同时拉起 `tsx server/production.ts` 与 `next start`），完整的 `Dockerfile` 如下：

{% raw %}
```dockerfile
# syntax=docker/dockerfile:1

# ---------- 阶段 1：安装依赖（最大化利用层缓存） ----------
FROM node:22-alpine AS deps
WORKDIR /app

# 启用 Node 22 内置 Corepack 管理 pnpm 版本
RUN corepack enable

# 先只拷贝依赖清单文件；只要它们没变，下面这层就会直接复用缓存
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml* .npmrc* ./
RUN pnpm install --frozen-lockfile

# ---------- 阶段 2：编译 Next.js 前端与校验 TypeScript ----------
FROM node:22-alpine AS builder
WORKDIR /app
RUN corepack enable

COPY --from=deps /app/node_modules ./node_modules
COPY . .

# Next.js rewrites 会在构建期读取 API_ORIGIN；同容器部署默认回环 127.0.0.1:4000
ARG API_ORIGIN=http://127.0.0.1:4000
ENV API_ORIGIN=${API_ORIGIN}
ENV NEXT_TELEMETRY_DISABLED=1

RUN pnpm build

# ---------- 阶段 3：生产运行镜像（非 root 安全运行） ----------
FROM node:22-alpine AS runner
WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV TZ=Asia/Shanghai

RUN corepack enable

# 拷贝运行所需的依赖、构建产物与服务端源码
COPY --from=deps --chown=node:node /app/node_modules ./node_modules
COPY --from=builder --chown=node:node /app/.next-fullstack ./.next-fullstack
COPY --from=builder --chown=node:node /app/public ./public
COPY --from=builder --chown=node:node /app/server ./server
COPY --from=builder --chown=node:node /app/package.json /app/next.config.ts /app/tsconfig.json ./

# 切换到镜像内置的低权限非 root 用户运行
USER node

EXPOSE 3000

# 容器健康检查：验证 Next 同源代理与 Express -> PostgreSQL 链路均正常
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD wget -qO- http://127.0.0.1:3000/api/health || exit 1

CMD ["pnpm", "start"]
```
{% endraw %}

---

## 6. Docker Compose 全栈编排与 4 大实战避坑指南

有了 `Dockerfile` 后，我们可以写一份完整的 `compose.prod.yaml`，实现**一条命令同时拉起 PostgreSQL 18、等待数据库就绪、自动执行迁移并启动全栈博客**：

{% raw %}
```yaml
services:
  db:
    image: postgres:18
    restart: unless-stopped
    environment:
      POSTGRES_DB: fieldnotes
      POSTGRES_USER: blog
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?请在 .env 中设置 POSTGRES_PASSWORD}
      TZ: Asia/Shanghai
    volumes:
      - blog_pg:/var/lib/postgresql
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U blog -d fieldnotes"]
      interval: 5s
      timeout: 3s
      retries: 10

  app:
    build:
      context: .
      dockerfile: Dockerfile
    restart: unless-stopped
    depends_on:
      db:
        condition: service_healthy
    environment:
      NODE_ENV: production
      # 注意：容器之间通过服务名 db 通信，不能写 127.0.0.1！
      DATABASE_URL: postgresql://blog:${POSTGRES_PASSWORD}@db:5432/fieldnotes
      SESSION_SECRET: ${SESSION_SECRET:?请在 .env 中设置至少 32 位的 SESSION_SECRET}
      APP_ORIGIN: ${APP_ORIGIN:-http://localhost:3000}
      API_PORT: 4000
      API_ORIGIN: http://127.0.0.1:4000
      QWEATHER_API_HOST: ${QWEATHER_API_HOST:-}
      QWEATHER_API_KEY: ${QWEATHER_API_KEY:-}
    ports:
      - "127.0.0.1:3000:3000"
    command: >
      sh -c "pnpm db:migrate && pnpm start"

volumes:
  blog_pg:
```
{% endraw %}

启动全栈生产容器只需一条命令：

{% raw %}
```powershell
docker compose -f compose.prod.yaml up -d --build
```
{% endraw %}

### 必读：全栈容器化最常踩的 4 个深坑

#### 坑 1：容器里写 `127.0.0.1:5432` 连不上数据库（`ECONNREFUSED`）
- **原因**：每个容器都有自己独立的网络命名空间。在 `app` 容器内部，`127.0.0.1` 指的是 **`app` 容器自己**，不是宿主机，也不是 `db` 容器！
- **解法**：
  - 同一个 `compose.yaml` 里的容器互访，直接把主机名写成**服务名**（如 `postgresql://blog:xxx@db:5432/fieldnotes`），Docker 内置 DNS 会自动解析 `db` 到数据库容器的内网 IP；
  - 如果容器内的程序确需访问**宿主机**上跑的某个服务，主机名写 **`host.docker.internal`**。

#### 坑 2：为什么上面的 `API_ORIGIN` 却能写 `http://127.0.0.1:4000`？如果拆成 `web` 和 `api` 两个容器呢？
- **原因**：在上面的 `Dockerfile` 中，`pnpm start` 在**同一个 `app` 容器内**同时启动了 Next.js（`3000`）和 Express（`server/index.ts` 绑定了 `"127.0.0.1"` 的 `4000` 端口），同容器内共享回环网卡，因此既安全又能直接互通。
- **若你要拆分为独立的 `web` 容器和 `api` 容器**：
  1. 必须把 `server/index.ts` 中的 `app.listen(port, "127.0.0.1")` 改为支持环境变量 `process.env.API_HOST ?? "127.0.0.1"`，并在 `api` 容器中设为 `0.0.0.0`（否则 `api` 容器拒绝来自外部容器网卡的连接）；
  2. `next.config.ts` 的 `rewrites()` 会在 `next build` 编译期固化 `process.env.API_ORIGIN`，因此构建 `web` 镜像时必须传入 `--build-arg API_ORIGIN=http://api:4000`！

#### 坑 3：只写 `depends_on: [db]`，后端启动依然报数据库连接失败
- **原因**：普通的 `depends_on` 只保证“PostgreSQL 容器进程启动了”，不保证“PostgreSQL 已经完成初始化并准备好接收 TCP 连接”（首次建库通常需要 2~5 秒）。
- **解法**：像上方 `compose.prod.yaml` 一样，给 `db` 配上 `pg_isready` 的 `healthcheck`，并在 `app` 中声明 `condition: service_healthy`，确保数据库真正可读写后再执行 `pnpm db:migrate`。

#### 坑 4：生产环境下 Session Cookie 无法写入导致一直掉登录
- **原因**：在 `server/app.ts` 中，当 `NODE_ENV=production` 时启用了 `cookie.secure = true` 与 `trust proxy = 1`；而现代浏览器要求 `Secure` Cookie 只能在 HTTPS（或本机 `http://localhost` 回环例外）下保存，且反向代理（如 Nginx / Caddy）必须正确传递 `X-Forwarded-Proto: https` 且 `APP_ORIGIN` 与浏览器地址栏协议域名完全一致。
- **解法**：线上部署在 Nginx / Caddy 后方开启 HTTPS，将 `APP_ORIGIN` 设为 `https://你的域名`，并在反向代理中添加 `proxy_set_header X-Forwarded-Proto $scheme;`。

---

## 7. 30 分钟动手实操练习清单

学习 Docker 最快的方式是在终端亲手敲一遍下面 5 步闭环：

1. **跑通开发数据库**：在项目根目录配置好 `.env` 中的 `POSTGRES_PASSWORD`，执行 `docker compose up -d`，用 `docker compose ps` 和 `docker logs dimo-pg`（或对应容器名）观察 PostgreSQL 18 启动日志。
2. **进容器看数据**：宿主机运行 `pnpm db:migrate && pnpm db:seed` 后，执行 `docker exec -it <db容器名> psql -U blog -d fieldnotes -c "SELECT slug, title FROM articles;"` 亲眼确认表和数据已写入容器。
3. **验证持久化能力**：执行 `docker compose down` 删掉数据库容器，再执行 `docker compose up -d` 重新建一个新容器，再次查询 `articles` 表，验证命名数据卷 `blog_pg` 中的数据毫发无损。
4. **体验镜像层缓存**：创建 `.dockerignore` 与 `Dockerfile`，连续执行两次 `docker build -t dimo-blog:test .`，观察第二次构建中 `pnpm install` 阶段出现 `CACHED` 并在 1 秒内跳过的效果。
5. **善后清理**：练习结束后执行 `docker image rm dimo-blog:test` 与 `docker image prune -f`，养成保持本机磁盘干净的好习惯。
