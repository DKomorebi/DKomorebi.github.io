---
layout: post
title: NextBlog 新增天气页（三）：查询历史记录持久化、跨标签同步与组件改造
date: 2026-12-04 13:20:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/第三方API天气页面
description: 拆解 NextBlog 天气页新增历史查询记录功能的方案选型、纯函数存储模块设计、Next.js SSR 水合安全、React StrictMode 副作用隔离、跨标签页同步与单元测试实践。
keywords: Next.js, React, TypeScript, localStorage, 天气历史记录, 单元测试, NextBlog
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

在前两篇中，我们先后完成了和风天气 BFF 后端代理（[上篇：后端代理与缓存设计]({% post_url 2026-12-02-nextblog-weather-01-qweather-backend %})）和宣纸墨青风格天气页（[中篇：前端页面与竞态防抖]({% post_url 2026-12-02-nextblog-weather-02-frontend-ui %})）。实际使用中很快会遇到一个高频需求：**查询过多个城市后，希望页面直接显示历史查询记录，方便回看刚才查过的温度与时间，并支持一键回查、单条删除与清空**。

本篇记录这项功能的完整设计与改造过程，对应源码文件如下：

- 类型定义：`src/types/weather.ts`
- 历史记录纯函数与存储模块：`src/lib/weather-history.ts`
- 单元测试：`src/lib/weather-history.test.ts`
- 天气页面组件：`src/components/weather-page.tsx`

## 1. 方案权衡：为什么选用前端持久化 + 独立纯函数模块？

在动手写代码前，先对比两种实现路径：

1. **写入后端 PostgreSQL**：需要新增数据库表与 TypeORM 迁移脚本；但 `/weather` 是**免登录公开页面**，未登录游客并没有 `userId`，匿名会话默认开启 `saveUninitialized: false` 且所有写接口均受 CSRF 中间件保护。为了一个轻量浏览历史强行建表、为游客创建持久化 Session 并引入清理任务，属于明显的过度设计，也会破坏 `pnpm test:weather` 无需数据库即可离线测试的优点。
2. **前端 `localStorage` 持久化 + 抽离纯函数模块**：游客和登录用户开箱即用，刷新页面与重启浏览器均不丢失；同时把去重、置顶、上限裁剪、脏数据清洗、旧键兼容全部抽离到独立模块 `src/lib/weather-history.ts`，通过注入 `StorageLike` 接口即可在 Node.js 中直接跑完所有单元测试。

综合 KISS 原则与实际体验，我们选择第二种方案，并让每条历史记录不仅保存城市名，还保存**查询时的天气快照与精确 `locationId`**，回查同名区县时不会再触发歧义漂移。

## 2. 数据结构与核心模块设计

### 2.1 历史记录契约（`src/types/weather.ts`）

在 `WeatherReport` 旁新增 `WeatherHistoryItem`：

{% raw %}
```ts
export type WeatherHistoryItem = {
  id: string;            // 去重主键：优先 id:<locationId>，否则 city:<规范化城市名>
  locationId: string;    // 和风城市 ID，回查时精准定位区县
  cityName: string;      // 展示用城市名
  locationLabel: string; // 归属地全称，如 "浙江省 · 杭州"
  temp: string;          // 查询时的实时温度快照
  text: string;          // 查询时的天气描述，如 "多云"
  icon: string;          // 和风天气图标码
  mode: "qweather" | "mock";
  queriedAt: string;     // ISO 8601 查询时间戳
};
```
{% endraw %}

### 2.2 纯函数与容错存储（`src/lib/weather-history.ts`）

模块设计聚焦 5 个工程细节：

1. **按 `locationId` 去重并置顶**：连续查询“杭州 → 北京 → 杭州”时，不会在列表里堆积多条“杭州”，而是把最新一次查询更新为最新温度、天气描述与时间并置顶到第 0 位；总条数上限为 `MAX_WEATHER_HISTORY = 10`，超出自动裁剪最早的记录。
2. **仅记录成功查询**：历史写入发生在 `loadWeather` 接口返回 `200` 且通过竞态序号校验之后，输入不存在的城市导致 `404` 或网络异常时不会污染历史列表。
3. **损坏数据清洗与受限环境兜底**：`parseWeatherHistory` 捕获非法 JSON、过滤缺失 `cityName` 的脏对象并去重；`readWeatherHistory` / `writeWeatherHistory` / `clearWeatherHistory` 均包裹 `try/catch`，在浏览器隐私模式或存储配额受限时安全降级。
4. **向下兼容旧版 `lastCity` 键**：旧版天气页只在 `localStorage` 存了 `fieldnotes.weather.lastCity`。新增的 `resolveInitialWeatherQuery` 优先读取最新历史记录的 `{ city, locationId }`，若历史为空则自动兼容读取旧键，两者皆无时回退 `"杭州"`。
5. **可注入的 `StorageLike` 接口**：默认在浏览器端绑定 `window.localStorage`，在测试中传入内存 `Map` 即可零浏览器依赖完成测试。

核心逻辑节选：

{% raw %}
```ts
export const WEATHER_HISTORY_STORAGE_KEY = "fieldnotes.weather.history";
export const LEGACY_LAST_CITY_STORAGE_KEY = "fieldnotes.weather.lastCity";
export const MAX_WEATHER_HISTORY = 10;

export type StorageLike = Pick<Storage, "getItem" | "setItem" | "removeItem">;

export function upsertWeatherHistory(
  history: WeatherHistoryItem[],
  report: WeatherReport,
  options?: { maxItems?: number; queriedAt?: Date },
): WeatherHistoryItem[] {
  const maxItems = options?.maxItems ?? MAX_WEATHER_HISTORY;
  const nextItem = createWeatherHistoryItem(report, options?.queriedAt);
  const filtered = history.filter(
    (item) =>
      item.id !== nextItem.id &&
      !(nextItem.locationId && item.locationId === nextItem.locationId),
  );
  return [nextItem, ...filtered].slice(0, Math.max(1, maxItems));
}

export function resolveInitialWeatherQuery(
  storage: StorageLike | null = getDefaultStorage(),
  fallbackCity: string = "杭州",
): { city: string; locationId?: string } {
  const history = readWeatherHistory(storage);
  if (history.length > 0) {
    const latest = history[0];
    return {
      city: latest.cityName,
      locationId: latest.locationId || undefined,
    };
  }
  if (storage) {
    try {
      const legacy = storage.getItem(LEGACY_LAST_CITY_STORAGE_KEY)?.trim();
      if (legacy) return { city: legacy };
    } catch {
      // 忽略受限存储环境
    }
  }
  return { city: fallbackCity };
}
```
{% endraw %}

## 3. 前端组件改造的 4 个关键细节（`src/components/weather-page.tsx`）

### 3.1 Next.js SSR 水合安全（避免 Hydration Mismatch）

App Router 的客户端组件在服务端预渲染阶段无法访问 `localStorage`。如果直接在 `useState(() => readWeatherHistory())` 里读本地存储，服务端产出空列表而客户端首次水合读出历史记录，就会触发 React Hydration 报错。

正确做法是：**初始状态保持 `history = []` 与 `historyReady = false`，在 `useEffect` 客户端挂载后再恢复本地数据并置 `historyReady = true`**。

### 3.2 React StrictMode 副作用隔离（`historyRef` + `commitHistory`）

Next.js 开发模式默认开启 StrictMode，会把 `setState((prev) => ...)` 的 updater 函数执行两次以检测不纯副作用。如果把 `localStorage.setItem` 塞进 updater 回调，不仅破坏函数纯度，连续快速删除/查询时也容易产生状态错位。

因此我们用 `historyRef` 持有最新列表，并通过单一出口 `commitHistory` 同步更新 Ref、React State 与 `localStorage`：

{% raw %}
```ts
const historyRef = useRef<WeatherHistoryItem[]>([]);

function commitHistory(next: WeatherHistoryItem[]) {
  historyRef.current = next;
  setHistory(next);
  writeWeatherHistory(next);
}
```
{% endraw %}

在 `loadWeather` 成功分支中只需一行即可覆盖所有查询入口（搜索提交、热门城市点击、同名区县点选、历史回查、手动刷新）：

{% raw %}
```ts
commitHistory(upsertWeatherHistory(historyRef.current, typed));
```
{% endraw %}

### 3.3 跨标签页自动同步

当用户同时打开了两个博客标签页，在标签页 A 查询了新城市或清空了历史记录，标签页 B 可以通过监听 `window` 的 `storage` 事件即时同步：

{% raw %}
```ts
const handleStorage = (event: StorageEvent) => {
  if (event.key === null || event.key === WEATHER_HISTORY_STORAGE_KEY) {
    const latest = readWeatherHistory();
    historyRef.current = latest;
    setHistory(latest);
  }
};
window.addEventListener("storage", handleStorage);
```
{% endraw %}

### 3.4 无障碍卡片结构：杜绝 `<button>` 嵌套 `<button>`

每条历史记录既要支持“点击整卡快速回查”，又要支持“点击右侧 `×` 删除单条记录”。初学者容易把删除按钮直接嵌套在整张卡片 `<button>` 内部，这在 HTML 规范中是非法的，也会触发 React 警告。

改造方案是外层使用语义化 `<div>` 承担卡片边框与当前城市高亮态（`border-primary bg-primary/10`），内部并列放置左侧 `flex-1` 查询 `<button>` 与右侧独立删除 `<button>`：

{% raw %}
```tsx
<div
  key={item.id}
  className={`flex items-stretch overflow-hidden rounded-xl border transition-colors ${
    isActive
      ? "border-primary bg-primary/10"
      : "border-base-300 bg-base-100 hover:border-primary/60"
  }`}
>
  <button
    type="button"
    onClick={() => handleSelectHistory(item)}
    className="flex min-w-0 flex-1 cursor-pointer items-center justify-between gap-2.5 px-3 py-2.5 text-left"
  >
    {/* 天气图标、城市名、地区标签、查询时间、温度与天气现象 */}
  </button>
  <button
    type="button"
    onClick={() => handleRemoveHistory(item.id)}
    aria-label={`删除 ${item.cityName} 的历史记录`}
    title="删除此条记录"
    className="flex shrink-0 cursor-pointer items-center border-l border-base-300/70 px-2.5 text-muted transition-colors hover:bg-error/10 hover:text-error"
  >
    <X size={14} aria-hidden="true" />
  </button>
</div>
```
{% endraw %}

卡片区直接放置在“热门城市快捷切换”下方、主天气概览卡上方，用户刚完成查询就能立即看到新增的历史卡片，且沿用全站 Tailwind CSS v4 语义变量，天然适配宣纸浅色与夜墨深色主题。

## 4. 单元测试与验证结果

在 `src/lib/weather-history.test.ts` 中新增 4 组自动化测试，并合并到 `package.json` 的 `pnpm test:weather` 与 `pnpm test:api` 命令中：

1. **去重置顶与快照更新**：连续查询“杭州 → 北京 → 杭州”，验证总数保持 2 条、杭州置顶且温度与时间戳更新。
2. **上限裁剪、单条删除与清空**：写入 13 个城市，验证自动保留最新 10 条，删除单条与清空后读写结果准确。
3. **异常数据与受限存储兜底**：测试非法 JSON、非数组 JSON、空城市名脏项、重复 ID 以及抛 `SecurityError` / `QuotaExceededError` 的存储对象。
4. **初始恢复与旧键兼容**：验证新历史记录优先恢复精确 `locationId`，无新历史时自动兼容旧键 `fieldnotes.weather.lastCity`，皆空时回退 `"杭州"`。

本地完整验证命令：

{% raw %}
```powershell
pnpm typecheck
pnpm test:weather
pnpm build
```
{% endraw %}

运行结果：

- `pnpm typecheck`：零 TypeScript 类型错误；
- `pnpm test:weather`：8 项测试全部通过（后端代理 4 项 + 历史记录 4 项）；
- `pnpm build`：Next.js 16 生产构建与 `/weather` 预渲染全部通过。

## 5. 延伸阅读

- [上篇：和风天气第三方 API 后端代理、预留接口与缓存设计]({% post_url 2026-12-02-nextblog-weather-01-qweather-backend %})
- [中篇：宣纸墨青风格页面设计、竞态防抖与完整前端源码]({% post_url 2026-12-02-nextblog-weather-02-frontend-ui %})
- [NextBlog 全站 Tailwind CSS v4 重构笔记]({% post_url 2026-12-02-nextblog-tailwind-v4-full-refactor %})
