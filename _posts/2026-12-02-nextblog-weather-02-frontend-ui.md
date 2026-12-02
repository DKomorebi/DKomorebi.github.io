---
layout: post
title: NextBlog 新增天气页（二）：宣纸墨青风格页面设计、竞态防抖与完整前端源码
date: 2026-12-02 09:01:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/第三方API天气页面
description: 拆解 NextBlog 天气页面 /weather 的视觉设计、和风图标映射、竞态请求保护、7 日温差进度条实现与完整组件代码，并附公司环境拉取与联调验收清单。
keywords: Next.js, React, TypeScript, 和风天气, DaisyUI, AbortController, 天气页面, NextBlog
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

上一篇我们已经用 Express 搭好了和风天气的后端代理层（[后端代理、预留接口与缓存设计]({% post_url 2026-12-02-nextblog-weather-01-qweather-backend %})）。本篇聚焦前端实现：如何在不破坏“拾页”博客**宣纸与墨青**克制美学的前提下，做出一个同时适配深浅主题、支持城市搜索与区县消歧、展示 24 小时与 7 日温差趋势的实用天气页。

## 1. 页面结构与视觉设计思路

为了让 `/weather` 与文章页、归档页看起来像同一个作者设计的作品，我们没有硬写固定色值，而是全部复用 `src/app/globals.css` 中已有的主题变量：

- 浅色 `fieldnotes`：宣纸底 `#faf9f6`、卡片层 `#efeee8`、墨青主色 `#2f7068`、细线 `#dedfd7`；
- 深色 `fieldnotes-dark`：夜墨底 `#111a19`、卡片层 `#192423`、青碧主色 `#83c5b3`、细线 `#30403c`；
- 温度数字、城市主标题、指标大值统一使用衬线字体 `var(--serif)`，呼应博客正文气质。

页面自上而下分为 6 个清晰区块：

1. **页头与模式徽章**：展示标题“今日天色”、当前处于“和风天气实时”还是“离线演示模式”，以及手动强制刷新按钮（附带 `refresh=1`）。
2. **城市检索与快捷胶囊**：支持输入任意城市/区县名称检索；若同名区县有多个候选（调用 `GET /api/weather/cities?q=...`），展示候选胶囊供用户精确点选 `locationId`；下方附 8 个热门城市一键切换。
3. **主天气概览卡（Hero Card）**：城市全称、大号实时温度、和风天气图标与中文描述、体感温度、今日最高/最低温、日出日落时间、观测时间与缓存命中状态。
4. **6 项核心气象指标网格**：相对湿度、风向风力（含风速 km/h）、小时降水、大气压强、能见度、云量与经纬度。
5. **未来逐小时横向预报条 & 未来 7 日温差列表**：7 日列表以本周最低温到最高温做线性归一化，用墨青渐变区间条直观呈现温差波动。
6. **可折叠开发调试说明（`<details>`）**：展示当前请求的内部代理 URL 与 `.env` 配置模板，方便开发交接或教学演示。

## 2. 4 个值得注意的前端工程细节

### 2.1 `AbortController` + 请求序号双重防竞态

用户快速连续点击“北京 → 上海 → 深圳”时，如果“北京”的网络响应最慢最后才回来，没有防竞态保护的页面就会把屏幕从深圳倒退回北京。我们的做法是双保险：

{% raw %}
```ts
const abortRef = useRef<AbortController | null>(null);
const requestIdRef = useRef(0);

async function loadWeather(options: { city?: string; locationId?: string; refresh?: boolean }) {
  abortRef.current?.abort();
  const controller = new AbortController();
  abortRef.current = controller;
  const reqId = ++requestIdRef.current;
  // ... fetch({ signal: controller.signal })
  if (reqId !== requestIdRef.current) return; // 忽略过期请求
  setReport(typed);
}
```
{% endraw %}

### 2.2 和风天气 `icon` 编码到 Lucide 图标的轻量映射

和风天气的图标代码遵循清晰的数字段规律（`100` 晴、`101-103` 多云、`104` 阴、`150-153` 夜间、`3xx` 雨、`4xx` 雪、`5xx` 雾霾）。复用项目里已安装的 `lucide-react` 图标库即可零新增依赖完成高清晰度矢量渲染：

{% raw %}
```tsx
function WeatherIcon({ code, size = 24, className = "" }: { code: string; size?: number; className?: string }) {
  const num = Number(code);
  const props = { size, className, "aria-hidden": true as const };
  if (num === 100) return <Sun {...props} />;
  if (num === 150) return <Moon {...props} />;
  if ((num >= 101 && num <= 103) || (num >= 151 && num <= 153)) return <CloudSun {...props} />;
  if (num === 104) return <Cloud {...props} />;
  if (num === 302 || num === 303 || num === 304) return <CloudLightning {...props} />;
  if (num >= 300 && num < 400) return <CloudRain {...props} />;
  if (num >= 400 && num < 500) return <CloudSnow {...props} />;
  if (num >= 500 && num < 600) return <CloudFog {...props} />;
  return <CloudSun {...props} />;
}
```
{% endraw %}

### 2.3 未来 7 日温差进度条归一化计算

为了在一周 7 行中一眼看出哪天最冷、哪天温差最大，先用 `useMemo` 求出本周全局最低温 `weekRange.min` 与最高温 `weekRange.max`，再计算每天温度区间条的左偏移 `leftPct` 和宽度 `widthPct`：

{% raw %}
```ts
const span = Math.max(1, weekRange.max - weekRange.min);
const leftPct = ((Number(d.tempMin) - weekRange.min) / span) * 100;
const widthPct = Math.max(8, ((Number(d.tempMax) - Number(d.tempMin)) / span) * 100);
```
{% endraw %}

### 2.4 顶部导航入口与路由注册

在 `src/components/full-blog.tsx` 的 `Header` 导航栏加入“天气”入口：

{% raw %}
```tsx
<Link href="/weather" className="nav-item">
  <CloudSun size={16} aria-hidden="true" />
  天气
</Link>
```
{% endraw %}

在 `src/app/weather/page.tsx` 注册 App Router 路由页面：

{% raw %}
```tsx
import { WeatherPage } from "@/components/weather-page";

export const metadata = {
  title: "天气",
  description: "通过后端代理对接和风天气（QWeather）API 的实时天气与多日预报页面。",
};

export default function WeatherRoute() {
  return <WeatherPage />;
}
```
{% endraw %}

## 3. 核心页面组件源码（`src/components/weather-page.tsx` 节选）

共享类型定义在 `src/types/weather.ts`，与后端 `server/weather.ts` 的 `WeatherReport` 契约完全一致。以下展示页面核心渲染结构（完整代码与样式已提交至 `NextBlog` 仓库）：

{% raw %}
```tsx
<section className="weather-hero-card">
  <div className="weather-hero-main">
    <div className="weather-location-row">
      <MapPin size={16} aria-hidden="true" />
      <span className="weather-city-name">{report.location.name}</span>
      <span className="weather-city-sub">{formatLocationLabel(report.location)}</span>
    </div>
    <div className="weather-temp-row">
      <span className="weather-temp-value">{report.now.temp}°</span>
      <div className="weather-condition">
        <WeatherIcon code={report.now.icon} size={34} className="weather-main-icon" />
        <div>
          <div className="weather-condition-text">{report.now.text}</div>
          <div className="weather-feels">
            体感 {report.now.feelsLike}°C
            {todayForecast ? ` · 今日 ${todayForecast.tempMin}° ~ ${todayForecast.tempMax}°C` : ""}
          </div>
        </div>
      </div>
    </div>
  </div>
  <div className="weather-hero-meta">
    <div className="weather-meta-line">观测时间：{formatDateTime(report.now.obsTime)}</div>
    <div className="weather-meta-line">
      同步状态：{report.cached ? "命中服务端缓存" : "最新拉取"} · 城市 ID <code>{report.location.id}</code>
    </div>
  </div>
</section>
```
{% endraw %}

配套样式已全面重构为 Tailwind CSS v4 原子类（详见[全站 Tailwind CSS v4 重构笔记]({% post_url 2026-12-02-nextblog-tailwind-v4-full-refactor %})），在 `760px` / `md` 断点以下自动切换为移动端自适应布局。

## 4. 拉取代码后的完整验收清单

在公司或其他电脑拉取 `NextBlog` 最新代码后，按以下 4 步即可完成本地验收：

### 第一步：拉取代码并运行离线测试

{% raw %}
```powershell
git pull origin main
pnpm typecheck
pnpm test:weather
pnpm build
```
{% endraw %}

`pnpm test:weather` 不需要 PostgreSQL 也不需要外网，4 项单元测试应全部通过。

### 第二步：先体验“未配置 Key”时的离线演示模式

启动 `pnpm dev` 后打开 `http://localhost:3000/weather`：

- 顶部徽章显示 **“离线演示模式”**；
- 页面完整展示杭州实时天气、6 项指标、12 小时预报与 7 日温差条；
- 点击热门城市胶囊（如北京、深圳、成都）可立即切换不同演示数据，验证页面交互与深浅主题切换。

### 第三步：填入和风天气凭据，切换为真实实时数据

打开根目录 `.env`（不存在则从 `.env.example` 复制），填入你在和风天气控制台获取的专属 Host 与 API Key：

{% raw %}
```env
QWEATHER_API_HOST=https://你的专属前缀.re.qweatherapi.com
QWEATHER_API_KEY=你的和风天气API_KEY
```
{% endraw %}

重启 `pnpm dev`，刷新 `http://localhost:3000/weather`：

1. 顶部徽章自动变为 **“和风天气实时”**；
2. 打开浏览器开发者工具 Network 面板，确认前端只发出了 `GET /api/weather?city=...`，**请求头与 URL 中均不包含 `QWEATHER_API_KEY`**；
3. 再次刷新页面，确认状态变为 **“命中服务端缓存”**（节省额度）；点击右上角 **“刷新数据”** 按钮，确认请求带上 `refresh=1` 并切换为 **“最新拉取”**；
4. 访问 `http://localhost:3000/api/weather/status`，核对 `configured: true` 且响应 JSON 中不含任何密钥明文。

## 5. 延伸阅读

- [上篇：和风天气第三方 API 后端代理、预留接口与缓存设计]({% post_url 2026-12-02-nextblog-weather-01-qweather-backend %})
- [三种写接口文档的方法（总览）]({% post_url 2026-12-01-api-docs-3ways-00-guide %})
- [为什么要写接口文档？用 NextBlog 的 OpenAPI 契约说明]({% post_url 2026-11-30-nextblog-why-api-documentation %})
