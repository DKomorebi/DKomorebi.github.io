---
layout: post
title: 空白 WSL 从零安装 Docker 并跑起 NextBlog 服务端（公司电脑无 Desktop 保姆级实操手册）
date: 2026-12-17 16:20:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/工程化与部署
description: 针对全新空白 Windows / WSL 环境（尤其是公司电脑不宜安装商业受限的 Docker Desktop 场景），从启用虚拟机平台、安装 Ubuntu 24.04、通过国内源安装原生 Docker Engine、配置镜像拉取到一键启动 NextBlog PostgreSQL 18 + Express 服务端全流程复制即用指南。
keywords: WSL2, 从零安装 Docker, Docker Engine, Ubuntu 24.04, 公司电脑部署, NextBlog, 滴墨, Docker Compose
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

配套阅读：[Docker 核心原理与入门]({% post_url 2026-12-10-docker-from-zero-to-fullstack-guide %}) · [服务端部署到 Docker 架构详解]({% post_url 2026-12-17-nextblog-backend-docker-deployment %}) · [全套 Docker 配置文件源码与下载包]({% post_url 2026-12-17-nextblog-docker-configs-reference %})

当你在公司电脑或一台全新的 Windows 机器上准备把项目跑起来，敲下 `wsl` 却提示**“没有已安装的发行版”**甚至**“请启用虚拟机平台”**，而且公司电脑通常**不允许安装商业授权受限的 Docker Desktop**——这篇手册就是专门为此准备的。

全程不装 Docker Desktop，直接在 **WSL 2（Ubuntu 24.04）内部安装免费开源的原生 Linux Docker Engine（`docker-ce`）**，更省内存、无商业合规风险，每一步命令直接按顺序复制执行即可。

{% raw %}
```mermaid
flowchart LR
    S1["1. 管理员 PowerShell 开启 WSL2 与虚拟机平台"] --> S2["2. 安装 Ubuntu 24.04 并重启电脑"]
    S2 --> S3["3. Ubuntu 内用国内源装原生 Docker Engine"]
    S3 --> S4["4. 配置镜像加速或代理确保能拉镜像"]
    S4 --> S5["5. git clone NextBlog 并一键启动服务端"]
    S5 --> S6["6. Windows 浏览器打开 localhost:3000 联调"]
```
{% endraw %}

---

## 第一阶段：从零开启 WSL 2 并安装 Ubuntu（Windows 端操作）

### 1.1 先确认 CPU 虚拟化已开启

按 `Ctrl + Shift + Esc` 打开 **任务管理器 → 性能 → CPU**，看右下角 **“虚拟化”** 是否显示 **“已启用”**（办公电脑 99% 默认已启用；若显示已禁用，需重启进 BIOS 打开 `Intel VT-x` 或 `AMD SVM`）。

### 1.2 用管理员 PowerShell 开启系统功能并安装 Ubuntu

右键 Windows 开始菜单，点击 **“终端 (管理员)”** 或 **“Windows PowerShell (管理员)”**，整段复制执行：

{% raw %}
```powershell
# 1. 开启「适用于 Linux 的 Windows 子系统」与「虚拟机平台」两项底层功能
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart

# 2. 升级 WSL 内核并将默认架构设为 WSL 2
wsl --update
wsl --set-default-version 2

# 3. 安装 Ubuntu 24.04（加 --web-download 直接走官方 Web 下载，绕过公司电脑 Microsoft Store 受限问题！）
wsl --install -d Ubuntu-24.04 --web-download
```
{% endraw %}

> **提示**：执行完上面命令后，**必须重启一次 Windows 电脑**，`VirtualMachinePlatform` 才会真正生效！

### 1.3 首次进入 Ubuntu 初始化账号

重启电脑后，会自动弹出一个黑底终端窗口正在安装 Ubuntu（若没自动弹出，打开普通 PowerShell 输入 `wsl --install -d Ubuntu-24.04 --web-download` 或直接输入 `wsl`）：

1. 提示 `Enter new UNIX username:` 时，输入一个简短的小写英文用户名（例如 `dimo`）并回车；
2. 提示 `New password:` 和 `Retype new password:` 时，输入你的 Linux 密码并回车（**注意：Linux 终端输密码时屏幕不会显示任何星号或字符，盲输完直接回车即可**）。

看到绿色的 `dimo@xxx:~$` 提示符，说明 WSL Ubuntu 已经装好了！

---

## 第二阶段：在 WSL Ubuntu 内安装原生 Docker Engine

下面所有命令都在 **`wsl`（Ubuntu 终端）** 里执行。

### 2.1 开启 WSL 的 `systemd` 支持（让 Docker 能开机自启）

{% raw %}
```bash
sudo tee /etc/wsl.conf >/dev/null <<'EOF'
[boot]
systemd=true
EOF
```
{% endraw %}

写完这四行后，先输入 `exit` 退回 Windows PowerShell，执行一次重启 WSL 让 `systemd` 立即生效，然后再进 `wsl`：

{% raw %}
```powershell
wsl --shutdown
wsl
```
{% endraw %}

验证 `systemd` 是否生效（输出 `running` 或 `degraded` 即为成功）：

{% raw %}
```bash
systemctl is-system-running
```
{% endraw %}

### 2.2 一键安装 Docker Engine 与 Docker Compose（已切换阿里云国内源，公司网直连高速）

在 Ubuntu 终端整段复制执行（如果曾装过残缺旧版会自动先清理）：

{% raw %}
```bash
# 1. 清理可能冲突的旧包并安装基础证书工具
for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do
  sudo apt-get remove -y $pkg 2>/dev/null || true
done

sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

# 2. 添加阿里云 Docker 官方 GPG 公钥与 APT 软件源（避免官方 download.docker.com 在国内超时）
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://mirrors.aliyun.com/docker-ce/linux/ubuntu/gpg | sudo gpg --dearmor --yes -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://mirrors.aliyun.com/docker-ce/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 3. 安装 Docker Engine 核心组件与官方 docker compose 插件
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# 4. 把当前用户加入 docker 用户组（以后敲 docker 不用每次加 sudo）并设为自启
sudo usermod -aG docker $USER
sudo systemctl enable --now docker
```
{% endraw %}

让用户组权限立即在当前终端生效，并验证版本号：

{% raw %}
```bash
newgrp docker
docker --version
docker compose version
```
{% endraw %}

只要上面两条命令都打印出了版本号（如 `Docker version 27.x`、`Docker Compose version v2.x`），Docker 引擎本身就已经彻底装好了！

---

## 第三阶段：配置镜像拉取（防国内/公司网络 `docker pull` 超时）

装好 Docker 后最容易卡住的一步，是构建时拉不下 Docker Hub 上的 `postgres:18` 和 `node:22-alpine`。按你在公司的网络环境二选一配置：

### 情况 A：公司直连国内公网（配置镜像加速源 + 日志轮转）

在 Ubuntu 终端执行：

{% raw %}
```bash
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json >/dev/null <<'EOF'
{
  "registry-mirrors": [
    "https://docker.1ms.run",
    "https://docker.xuanyuan.me"
  ],
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "10m",
    "max-file": "3"
  }
}
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```
{% endraw %}

### 情况 B：如果你在公司电脑配了本地 HTTP 代理（例如宿主机端口 `7890` 或公司网关代理）

如果上面镜像源被公司防火墙拦截、而你有可用的 HTTP 代理（如 `http://公司代理IP:端口`），给 Docker Daemon 配上代理最稳：

{% raw %}
```bash
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf >/dev/null <<'EOF'
[Service]
Environment="HTTP_PROXY=http://你的代理地址:端口"
Environment="HTTPS_PROXY=http://你的代理地址:端口"
Environment="NO_PROXY=localhost,127.0.0.1,db,api"
EOF

sudo systemctl daemon-reload
sudo systemctl restart docker
```
{% endraw %}

### 先做 10 秒拉取测试

在正式构建项目前，先测试能否拉下基础小镜像：

{% raw %}
```bash
docker pull node:22-alpine
docker pull postgres:18
```
{% endraw %}

看到两个镜像都 `Pull complete` 后，后面的项目启动就是纯本地极速流程了！

---

## 第四阶段：拉取 `NextBlog` 代码并一键跑起服务端

> **黄金习惯**：在 WSL 里跑项目时，**一定要把代码放在 Linux 自己的家目录 `~/blog` 下**，尽量不要直接去 `/mnt/c/...` 或 `/mnt/e/...` 跨文件系统跑容器构建，Linux 原生分区读写速度快 5~10 倍且不会有权限问题。

在 Ubuntu 终端依次执行：

{% raw %}
```bash
# 1. 从 GitHub 克隆已包含全套 Docker 配置的最新代码
cd ~
git clone https://github.com/DKomorebi/NextBlog.git ~/blog
cd ~/blog

# 2. 复制 Docker 环境变量模板为 .env.docker，并自动填入强密码与 64 位随机 SESSION_SECRET
cp .env.docker.example .env.docker
sed -i "s/^POSTGRES_PASSWORD=.*/POSTGRES_PASSWORD=DimoPg_2026_Company!/" .env.docker
sed -i "s/^SESSION_SECRET=.*/SESSION_SECRET=$(openssl rand -hex 32)/" .env.docker
```
{% endraw %}

> **端口冲突提醒**：如果公司电脑 Windows 上本身已经装了本地 PostgreSQL 占用了 `5432` 端口，先执行下面这行把宿主机暴露端口从 `5432` 改成 `5433`（容器内部仍然是 `db:5432`，完全不影响服务端连接）：
> ```bash
> sed -i 's/127.0.0.1:5432:5432/127.0.0.1:5433:5432/' compose.api.yaml
> ```

现在一键构建并后台启动 **PostgreSQL 18 + Express 服务端**（镜像内置的 `entrypoint-api.sh` 会在启动时**自动执行 TypeORM 数据库建表迁移**，无需手敲建表）：

{% raw %}
```bash
docker compose -f compose.api.yaml --env-file .env.docker up -d --build
```
{% endraw %}

等待约 15~30 秒后，检查两个容器状态与服务端日志：

{% raw %}
```bash
# 查看状态：dimo-db 和 dimo-api 的 STATUS 都变成 Up ... (healthy) 即大功告成
docker compose -f compose.api.yaml --env-file .env.docker ps

# 查看服务端启动与自动迁移日志
docker compose -f compose.api.yaml --env-file .env.docker logs --tail 50 api
```
{% endraw %}

日志里看到 `[entrypoint] Running TypeORM database migrations...`、`Migrations applied` 和 `API ready: http://0.0.0.0:4000` 就说明服务端已经完美就绪！

紧接着可选导入 6 篇初始示例文章，并用 `curl` 做冒烟验证：

{% raw %}
```bash
# 导入初始示例文章
docker compose -f compose.api.yaml --env-file .env.docker exec api pnpm db:seed

# 验证健康检查接口（预期返回 {"ok":true}）
curl -i http://127.0.0.1:4000/api/health

# 验证文章列表接口（预期返回包含 items 数组的 JSON）
curl http://127.0.0.1:4000/api/articles
```
{% endraw %}

---

## 第五阶段：把前端页面也连上来（两种姿势任选）

现在服务端已经在 `4000` 端口跑起来了，看你想怎么跑前端界面：

### 姿势 A（连 Node.js 都不用在电脑装）：直接用 Docker 一键跑全栈（前端 + 后端 + 数据库）

如果你在公司电脑连 Node / pnpm 环境都不想配，直接把刚才的 `api` 停掉，改起 `compose.fullstack.yaml`：

{% raw %}
```bash
cd ~/blog
docker compose -f compose.api.yaml --env-file .env.docker down
docker compose -f compose.fullstack.yaml --env-file .env.docker up -d --build
```
{% endraw %}

等 `dimo-fullstack` 状态变为 `Up`，直接在 **Windows 浏览器**打开 **`http://localhost:3000`** 就能完整浏览、注册、写文章、看天气了！

### 姿势 B（适合改前端代码热更新）：Docker 跑服务端 + 本地跑 `pnpm dev:web`

WSL 2 默认支持 `localhost` 自动互通：
- 如果你在 **Windows 上已经有代码和 Node/pnpm**：在 Windows 终端进入项目目录，**只运行 `pnpm dev:web`**（注意不要运行 `pnpm dev`，因为后端已经在 WSL Docker 的 `4000` 端口跑着了），然后浏览器打开 `http://localhost:3000`。
- 如果你想连 Node 都在 **WSL Ubuntu** 里跑：
  {% raw %}
  ```bash
  # 在 Ubuntu 内用官方脚本装 Node 22 并启用 pnpm
  curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
  sudo apt-get install -y nodejs
  sudo corepack enable

  cd ~/blog
  pnpm install --frozen-lockfile
  pnpm dev:web
  ```
  {% endraw %}
  同样直接在 Windows 浏览器打开 `http://localhost:3000` 即可访问！

### 附：把自己提升为管理员账号

在网页 `http://localhost:3000/register`（若未配 SMTP 邮箱，也可在开发测试或配好 `.env.docker` 的 `SMTP_*` 后注册）注册完你的账号后，在 Ubuntu 终端执行一行命令即可授予管理员权限：

{% raw %}
```bash
# 若跑的是 compose.api.yaml：
docker compose -f compose.api.yaml --env-file .env.docker exec api pnpm admin 你的邮箱@example.com

# 若跑的是 compose.fullstack.yaml：
docker compose -f compose.fullstack.yaml --env-file .env.docker exec app pnpm admin 你的邮箱@example.com
```
{% endraw %}

---

## 第六阶段：每天在公司电脑开关机的日常 3 条命令

第二天早上打开公司电脑后，只需要打开终端敲 `wsl` 唤醒子系统，因为我们配了 `restart: unless-stopped` 和 `systemd=true`，**PostgreSQL 和服务端容器会自动恢复运行，所有文章数据保存在 `blog_pg` 卷里不会丢失**！

日常最常用的维护口令：

{% raw %}
```bash
cd ~/blog

# 1. 查看容器是否健康运行
docker compose -f compose.api.yaml --env-file .env.docker ps

# 2. 从 GitHub 拉取你在家推送的新代码并热更新服务端容器
git pull origin main
docker compose -f compose.api.yaml --env-file .env.docker up -d --build api

# 3. 下班前如果想手动关停容器释放内存（数据卷依然保留）
docker compose -f compose.api.yaml --env-file .env.docker stop
```
{% endraw %}
