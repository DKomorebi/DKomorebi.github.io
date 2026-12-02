---
layout: post
title: NextBlog 新增天气页（一）：和风天气第三方 API 后端代理、预留接口与缓存设计
date: 2026-12-02 09:00:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/第三方API天气页面
description: 讲解 NextBlog 如何通过 Express 后端代理（BFF）安全接入和风天气 QWeather v7 接口，完成城市查询、实时天气、24h/7d 预报聚合、TTL 缓存、优雅降级与无外网单元测试。
keywords: 和风天气, QWeather, 第三方 API, BFF 代理, Express, Zod, 缓存, NextBlog
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

给全栈博客新增一个“天气状况”页面，表面上看只是发一个 HTTP 请求把温度画到页面上；但在工程实战里，**调用第三方 API 最容易踩坑的地方恰恰在架构边界、密钥安全、错误码映射和额度控制**。

本系列分两篇拆解 NextBlog 新增的 `/weather` 天气页面（选用 **和风天气 QWeather v7 API**）：

1. **本篇（后端与契约）**：为什么必须走后端代理、和风天气专属 API Host 与 `X-QW-Api-Key` 规范、预留内部接口设计、TTL 缓存、优雅降级与单元测试。
2. [下篇（前端页面与联调）]({% post_url 2026-12-02-nextblog-weather-02-frontend-ui %})：宣纸墨青风格天气页组件源码、竞态请求保护、7 日温差条可视化以及公司环境拉取验收清单。

对应真实源码已推送到 `NextBlog` 仓库：`server/weather.ts`、`server/app.ts`、`server/weather.test.ts`、`.env.example`。

## 1. 为什么不让浏览器直接调用和风天气？

很多初学者写天气页面时，会直接在 React 组件里写 `fetch("https://xxx.qweatherapi.com/v7/weather/now?key=...")`。这样会立刻带来 4 个严重问题：

1. **API Key 彻底泄露**：浏览器 F12 的 Network 面板和打包后的前端 JS 都能直接看到密钥，别人拿走你的 Key 几分钟就能刷光免费额度。
2. **多接口瀑布流与强耦合**：和风天气查一个完整城市天气，需要先调 GeoAPI 查 `locationId`，再分别调 `now`、`24h`、`7d` 四个接口。如果把这些拼装写在前端，未来更换供应商时前端要大面积重写。
3. **缺少统一缓存与限流**：10 个访客同时打开 `/weather` 查“杭州”，浏览器直连会发 40 次第三方请求；而后端做 10 分钟内存缓存，10 分钟内只需要请求和风天气 1 轮（4 次）。
4. **离线/内网无法开发**：未申请 Key 或处于受限网络时页面直接报错白屏。

因此我们采用 **Express BFF（Backend For Frontend）后端代理模式**：

{% raw %}
```text
浏览器 (/weather 页面)
  │  只调用同源接口：GET /api/weather?city=杭州
  ▼
Next.js 同源代理 (next.config.ts rewrites /api/* -> 127.0.0.1:4000)
  ▼
Express 后端代理 (server/app.ts -> server/weather.ts)
  ├── 1. Zod 参数校验 + 每分钟 60 次 IP 限流
  ├── 2. 命中 10 分钟 TTL 内存缓存？直接返回（cached: true）
  ├── 3. 未配置 Key？默认返回符合相同契约的离线演示数据（mode: "mock"）
  └── 4. 已配置 Key？携带 Header "X-QW-Api-Key" 调用和风天气：
          ├── GET /geo/v2/city/lookup   （城市名 -> locationId）
          └── Promise.allSettled 并行：
                ├── GET /v7/weather/now （实时天气，必须成功）
                ├── GET /v7/weather/24h （24 小时预报，无权限时降级）
                └── GET /v7/weather/7d  （7 天预报，无权限时降级）
```
{% endraw %}

## 2. 和风天气最新配置要点（`.env`）

和风天气在控制台为开发者分配了**专属 API Host**（在“控制台 → 设置 → API Host”查看，形如 `https://xxxx.re.qweatherapi.com`），并推荐把 API Key 放在 HTTP 请求头 `X-QW-Api-Key` 中，避免密钥出现在 URL 和代理日志里。

项目根目录 `.env.example` 已预留好以下环境变量：

{% raw %}
```env
# 和风天气（QWeather）第三方 API 代理配置
QWEATHER_API_HOST=https://your-host.re.qweatherapi.com
QWEATHER_API_KEY=replace-with-your-qweather-api-key
# 若使用旧版分离 GeoAPI 域名可单独指定；使用专属 API Host 时留空即可
# QWEATHER_GEO_HOST=https://geoapi.qweather.com
# 未配置 Key 时默认返回离线演示数据（true），设为 false 则严格返回 503
WEATHER_MOCK_FALLBACK=true
# 服务端天气缓存有效期（毫秒），默认 600000（10 分钟）
WEATHER_CACHE_TTL_MS=600000
```
{% endraw %}

> 注意：`.env` 已被 `.gitignore` 忽略，真实 `QWEATHER_API_KEY` 只保存在本机 `.env` 中，严禁提交到 Git 仓库。

## 3. 预留的 3 个后端内部接口契约

| 方法与路径 | 查询参数 | 成功响应 | 说明 |
| --- | --- | --- | --- |
| `GET /api/weather/status` | 无 | `{ provider, mode, configured, hostConfigured, mockFallback, cacheTtlMs, endpoints }` | 查看接入状态，**绝不返回 Key 明文** |
| `GET /api/weather/cities` | `q`（必填，1..60 字） | `{ mode, items: WeatherCity[] }` | 城市模糊检索，返回区县列表与和风 `id` |
| `GET /api/weather` | `city`（默认杭州）、`locationId`（可选）、`refresh`（`0`/`1`） | `WeatherReport`（`location`、`now`、`hourly`、`daily`、`cached`、`warnings`） | 一次返回全量天气数据；`refresh=1` 绕过缓存 |

### 为什么要专门映射和风天气错误码？

新手常犯的一个隐蔽错误是“把上游状态码原封不动透传给前端”。比如和风天气 API Key 填错时返回 `401`，如果你直接给浏览器返回 `401`，前端很容易误以为“博客账号登录失效”而把用户踢回登录页！

因此在 `server/weather.ts` 里我们建立了清晰的语义映射：

| 和风天气 `code` / 场景 | 后端返回的 HTTP 状态码 | 含义与排查方向 |
| --- | --- | --- |
| `204` / `404` | `404` | 未找到匹配城市或该地区暂无数据 |
| `400` | `400` | 查询参数格式错误 |
| `401` / `403` | `502` | 上游鉴权或订阅权限异常，检查 `.env` 中的 Key 与 Host |
| `402` / `429` | `429` | 超过和风调用额度或 QPM 限流 |
| 未配 Key 且 `WEATHER_MOCK_FALLBACK=false` | `503` | 天气服务尚未配置 |
| `AbortController` 8 秒超时 | `504` | 上游请求超时 |

## 4. 核心后端源码解析（`server/weather.ts`）

`server/weather.ts` 采用了**依赖注入**写法（支持传入 `env`、`fetchImpl` 和 `now` 时钟函数），这样既能让生产代码直接读取 `process.env` 和原生 `fetch`，又能让单元测试零网络、零延迟地验证缓存过期和错误分支。

下面节选最核心的代理请求、错误映射与聚合逻辑（完整源码可在 `NextBlog` 仓库 `server/weather.ts` 查看）：

{% raw %}
```ts
const DEFAULT_CACHE_TTL_MS = 10 * 60 * 1000;
const REQUEST_TIMEOUT_MS = 8000;
const MAX_CACHE_ENTRIES = 64;

export class WeatherError extends Error {
  constructor(
    public status: number,
    message: string,
  ) {
    super(message);
  }
}

function normalizeHost(raw?: string): string {
  const trimmed = (raw ?? "").trim().replace(/\/+$/, "");
  if (!trimmed) return "";
  return /^https?:\/\//i.test(trimmed) ? trimmed : `https://${trimmed}`;
}

export function createWeatherService(options?: {
  env?: Record<string, string | undefined>;
  fetchImpl?: typeof fetch;
  now?: () => Date;
}): WeatherService {
  const env = options?.env ?? process.env;
  const fetchImpl = options?.fetchImpl ?? fetch;
  const now = options?.now ?? (() => new Date());

  const apiKey = (env.QWEATHER_API_KEY ?? "").trim();
  const apiHost = normalizeHost(env.QWEATHER_API_HOST);
  const geoHost = normalizeHost(env.QWEATHER_GEO_HOST) || apiHost;
  const mockFallback = (env.WEATHER_MOCK_FALLBACK ?? "true").toLowerCase() !== "false";
  const cacheTtlMs = parsePositiveInt(env.WEATHER_CACHE_TTL_MS, DEFAULT_CACHE_TTL_MS);
  const configured = Boolean(apiKey && apiHost);
  const cache = new Map<string, { expiresAtMs: number; report: WeatherReport }>();

  async function requestJson<T>(url: string): Promise<T> {
    const controller = new AbortController();
    const timer = setTimeout(() => controller.abort(), REQUEST_TIMEOUT_MS);
    try {
      const response = await fetchImpl(url, {
        method: "GET",
        headers: {
          "X-QW-Api-Key": apiKey,
          Accept: "application/json",
        },
        signal: controller.signal,
      });
      const text = await response.text();
      const payload = JSON.parse(text) as T;
      if (!response.ok) {
        const code = (payload as { code?: string }).code;
        if (code) throw mapQWeatherCode(code, "天气");
        throw new WeatherError(502, `和风天气服务响应异常（HTTP ${response.status}）`);
      }
      return payload;
    } catch (error) {
      if (error instanceof WeatherError) throw error;
      if ((error as { name?: string })?.name === "AbortError") {
        throw new WeatherError(504, "请求和风天气超时，请稍后重试");
      }
      throw new WeatherError(502, "无法连接到和风天气服务，请检查网络或 API Host 配置");
    } finally {
      clearTimeout(timer);
    }
  }
```
{% endraw %}

而在 `getWeather` 内部，我们用 `Promise.allSettled` 并行请求 3 个接口，确保主数据 `now` 成功即可渲染页面，即使 `24h` 或 `7d` 某一项受订阅等级限制也能优雅降级并把提示写入 `warnings` 数组：

{% raw %}
```ts
const targetLoc = encodeURIComponent(resolvedCity.id);
const [nowRes, hourlyRes, dailyRes] = await Promise.allSettled([
  requestJson<QWeatherNowResponse>(`${apiHost}/v7/weather/now?location=${targetLoc}&lang=zh`),
  requestJson<QWeatherHourlyResponse>(`${apiHost}/v7/weather/24h?location=${targetLoc}&lang=zh`),
  requestJson<QWeatherDailyResponse>(`${apiHost}/v7/weather/7d?location=${targetLoc}&lang=zh`),
]);

if (nowRes.status === "rejected") throw nowRes.reason;
if (nowRes.value.code !== "200" || !nowRes.value.now) {
  throw mapQWeatherCode(nowRes.value.code, "实时天气");
}
```
{% endraw %}

## 5. 在 Express 中挂载路由与限流（`server/app.ts`）

在 `server/app.ts` 中，只需挂载独立限流器、3 条只读路由，并在统一错误中间件中识别 `WeatherError`：

{% raw %}
```ts
const weatherLimit = rateLimit({
  windowMs: 60 * 1000,
  limit: 60,
  standardHeaders: "draft-7",
  legacyHeaders: false,
  message: { message: "天气查询过于频繁，请稍后重试" },
});

app.get("/api/weather/status", (_req, res) => {
  res.json(weather.getStatus());
});

app.get("/api/weather/cities", weatherLimit, async (req, res) => {
  const { q } = z
    .object({ q: z.string().trim().min(1, "请输入城市关键词").max(60) })
    .parse(req.query);
  res.json(await weather.searchCities(q));
});

app.get("/api/weather", weatherLimit, async (req, res) => {
  const query = z
    .object({
      city: z.string().trim().max(60).optional(),
      locationId: z
        .string()
        .trim()
        .regex(/^(?:\d{6,12}|-?\d+(?:\.\d+)?,-?\d+(?:\.\d+)?)$/, "locationId 格式不正确")
        .optional(),
      refresh: z.enum(["0", "1"]).optional(),
    })
    .parse(req.query);
  res.json(
    await weather.getWeather({
      city: query.city,
      locationId: query.locationId,
      refresh: query.refresh === "1",
    }),
  );
});
```
{% endraw %}

在全局错误处理中间件中补充 `WeatherError` 分支，保持与现有 `RegistrationError`、`ZodError` 完全一致的 JSON 错误格式 `{ message }`：

{% raw %}
```ts
if (error instanceof WeatherError) {
  res.status(error.status).json({ message: error.message });
  return;
}
```
{% endraw %}

## 6. 零外部依赖的单元测试（`server/weather.test.ts`）

为了在没有外网或没有 PostgreSQL 的机器上也能秒级验证后端逻辑，我们在 `package.json` 中增加了独立脚本 `pnpm test:weather`，通过注入模拟 `fetchImpl` 与可控时钟 `now()` 验证了 4 组关键行为：

1. 未配置 Key 时自动返回离线演示数据，且 `getStatus()` 不包含任何密钥信息；
2. 关闭 `WEATHER_MOCK_FALLBACK=false` 且未配 Key 时严格抛出 `503`；
3. 配置和风 Key 与 Host 后，验证每次请求都携带 `X-QW-Api-Key` 请求头、TTL 内命中缓存不重复请求、`refresh=1` 强制穿透、超过 TTL 后自动失效；
4. 模拟 `/v7/weather/24h` 返回 `403` 时优雅降级并保留 `now` + `7d`，以及模拟 `401` 鉴权失败正确映射为 `502`。

下一篇我们来看如何用宣纸与墨青主题实现 `/weather` 前端页面并完成全链路验收：[NextBlog 新增天气页（二）：宣纸墨青风格页面设计、竞态防抖与完整前端源码]({% post_url 2026-12-02-nextblog-weather-02-frontend-ui %})。
