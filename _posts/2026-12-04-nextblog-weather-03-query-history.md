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

## 5. 本次全部改动完整源码

以下附上本次改动涉及的全部 6 个文件完整源码（与当前 NextBlog 工作区逐字一致），方便直接对照审阅或完整复现。

### 5.1 src/types/weather.ts（修改：新增 WeatherHistoryItem）

{% raw %}
```ts
export type WeatherCity = {
  id: string;
  name: string;
  adm1: string;
  adm2: string;
  country: string;
  lat: string;
  lon: string;
};

export type WeatherNow = {
  obsTime: string;
  temp: string;
  feelsLike: string;
  icon: string;
  text: string;
  windDir: string;
  windScale: string;
  windSpeed: string;
  humidity: string;
  precip: string;
  pressure: string;
  vis: string;
  cloud: string;
};

export type WeatherHourly = {
  fxTime: string;
  temp: string;
  icon: string;
  text: string;
  windDir: string;
  windScale: string;
  pop: string;
  humidity: string;
};

export type WeatherDaily = {
  fxDate: string;
  sunrise: string;
  sunset: string;
  tempMax: string;
  tempMin: string;
  iconDay: string;
  textDay: string;
  iconNight: string;
  textNight: string;
  windDirDay: string;
  windScaleDay: string;
  humidity: string;
  precip: string;
  uvIndex: string;
};

export type WeatherReport = {
  mode: "qweather" | "mock";
  provider: "qweather";
  configured: boolean;
  cached: boolean;
  fetchedAt: string;
  expiresAt: string;
  warnings: string[];
  location: WeatherCity;
  now: WeatherNow;
  hourly: WeatherHourly[];
  daily: WeatherDaily[];
  fxLink?: string;
};

export type WeatherHistoryItem = {
  id: string;
  locationId: string;
  cityName: string;
  locationLabel: string;
  temp: string;
  text: string;
  icon: string;
  mode: "qweather" | "mock";
  queriedAt: string;
};
```
{% endraw %}

### 5.2 src/lib/weather-history.ts（新增：历史查询记录核心模块）

{% raw %}
```ts
import type { WeatherCity, WeatherHistoryItem, WeatherReport } from "@/types/weather";

export const WEATHER_HISTORY_STORAGE_KEY = "fieldnotes.weather.history";
export const LEGACY_LAST_CITY_STORAGE_KEY = "fieldnotes.weather.lastCity";
export const MAX_WEATHER_HISTORY = 10;

export type StorageLike = Pick<Storage, "getItem" | "setItem" | "removeItem">;

export function formatWeatherLocationLabel(
  city: Pick<WeatherCity, "adm1" | "adm2" | "name">,
): string {
  const parts = [city.adm1, city.adm2, city.name]
    .map((part) => part.trim())
    .filter(Boolean);
  return Array.from(new Set(parts)).join(" · ");
}

export function buildWeatherHistoryKey(
  location: Pick<WeatherCity, "id" | "name">,
): string {
  const id = location.id.trim();
  if (id) return `id:${id}`;
  return `city:${location.name.trim().toLowerCase()}`;
}

export function createWeatherHistoryItem(
  report: WeatherReport,
  queriedAt: Date = new Date(),
): WeatherHistoryItem {
  const locationId = report.location.id.trim();
  const cityName = report.location.name.trim() || "未知城市";
  const label = formatWeatherLocationLabel(report.location) || cityName;

  return {
    id: buildWeatherHistoryKey({ id: locationId, name: cityName }),
    locationId,
    cityName,
    locationLabel: label,
    temp: report.now.temp,
    text: report.now.text,
    icon: report.now.icon,
    mode: report.mode,
    queriedAt: queriedAt.toISOString(),
  };
}

function isRecord(value: unknown): value is Record<string, unknown> {
  return typeof value === "object" && value !== null;
}

function sanitizeHistoryItem(raw: unknown): WeatherHistoryItem | null {
  if (!isRecord(raw)) return null;

  const cityName = typeof raw.cityName === "string" ? raw.cityName.trim() : "";
  if (!cityName) return null;

  const locationId = typeof raw.locationId === "string" ? raw.locationId.trim() : "";
  const id =
    typeof raw.id === "string" && raw.id.trim()
      ? raw.id.trim()
      : buildWeatherHistoryKey({ id: locationId, name: cityName });
  const locationLabel =
    typeof raw.locationLabel === "string" && raw.locationLabel.trim()
      ? raw.locationLabel.trim()
      : cityName;
  const temp = typeof raw.temp === "string" && raw.temp.trim() ? raw.temp.trim() : "--";
  const text = typeof raw.text === "string" && raw.text.trim() ? raw.text.trim() : "未知";
  const icon = typeof raw.icon === "string" && raw.icon.trim() ? raw.icon.trim() : "999";
  const mode = raw.mode === "qweather" ? "qweather" : "mock";
  const queriedAt =
    typeof raw.queriedAt === "string" && !Number.isNaN(Date.parse(raw.queriedAt))
      ? raw.queriedAt
      : new Date(0).toISOString();

  return {
    id,
    locationId,
    cityName,
    locationLabel,
    temp,
    text,
    icon,
    mode,
    queriedAt,
  };
}

export function parseWeatherHistory(
  raw: string | null,
  maxItems: number = MAX_WEATHER_HISTORY,
): WeatherHistoryItem[] {
  if (!raw) return [];
  try {
    const parsed = JSON.parse(raw) as unknown;
    if (!Array.isArray(parsed)) return [];
    const seen = new Set<string>();
    const items: WeatherHistoryItem[] = [];
    for (const entry of parsed) {
      const sanitized = sanitizeHistoryItem(entry);
      if (!sanitized || seen.has(sanitized.id)) continue;
      seen.add(sanitized.id);
      items.push(sanitized);
      if (items.length >= maxItems) break;
    }
    return items;
  } catch {
    return [];
  }
}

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

export function removeWeatherHistoryItem(
  history: WeatherHistoryItem[],
  id: string,
): WeatherHistoryItem[] {
  return history.filter((item) => item.id !== id);
}

function getDefaultStorage(): StorageLike | null {
  if (typeof window === "undefined") return null;
  try {
    return window.localStorage;
  } catch {
    return null;
  }
}

export function readWeatherHistory(
  storage: StorageLike | null = getDefaultStorage(),
): WeatherHistoryItem[] {
  if (!storage) return [];
  try {
    return parseWeatherHistory(storage.getItem(WEATHER_HISTORY_STORAGE_KEY));
  } catch {
    return [];
  }
}

export function writeWeatherHistory(
  items: WeatherHistoryItem[],
  storage: StorageLike | null = getDefaultStorage(),
): boolean {
  if (!storage) return false;
  try {
    const normalized = items.slice(0, MAX_WEATHER_HISTORY);
    storage.setItem(WEATHER_HISTORY_STORAGE_KEY, JSON.stringify(normalized));
    return true;
  } catch {
    return false;
  }
}

export function clearWeatherHistory(
  storage: StorageLike | null = getDefaultStorage(),
): boolean {
  if (!storage) return false;
  try {
    storage.removeItem(WEATHER_HISTORY_STORAGE_KEY);
    return true;
  } catch {
    return false;
  }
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

### 5.3 src/lib/weather-history.test.ts（新增：历史记录单元测试）

{% raw %}
```ts
import { test } from "node:test";
import assert from "node:assert/strict";
import type { WeatherReport } from "../types/weather";
import {
  LEGACY_LAST_CITY_STORAGE_KEY,
  MAX_WEATHER_HISTORY,
  WEATHER_HISTORY_STORAGE_KEY,
  clearWeatherHistory,
  parseWeatherHistory,
  readWeatherHistory,
  removeWeatherHistoryItem,
  resolveInitialWeatherQuery,
  upsertWeatherHistory,
  writeWeatherHistory,
  type StorageLike,
} from "./weather-history";

function makeMemoryStorage(initial?: Record<string, string>): StorageLike {
  const store = new Map<string, string>(Object.entries(initial ?? {}));
  return {
    getItem: (key) => store.get(key) ?? null,
    setItem: (key, value) => {
      store.set(key, value);
    },
    removeItem: (key) => {
      store.delete(key);
    },
  };
}

function makeReport(overrides: {
  id: string;
  name: string;
  adm1?: string;
  adm2?: string;
  temp?: string;
  text?: string;
  icon?: string;
  mode?: "qweather" | "mock";
}): WeatherReport {
  return {
    mode: overrides.mode ?? "qweather",
    provider: "qweather",
    configured: overrides.mode !== "mock",
    cached: false,
    fetchedAt: "2026-12-04T05:00:00.000Z",
    expiresAt: "2026-12-04T05:10:00.000Z",
    warnings: [],
    location: {
      id: overrides.id,
      name: overrides.name,
      adm1: overrides.adm1 ?? overrides.name,
      adm2: overrides.adm2 ?? overrides.name,
      country: "中国",
      lat: "30.28",
      lon: "120.15",
    },
    now: {
      obsTime: "2026-12-04T13:00+08:00",
      temp: overrides.temp ?? "16",
      feelsLike: "15",
      icon: overrides.icon ?? "101",
      text: overrides.text ?? "多云",
      windDir: "东北风",
      windScale: "3",
      windSpeed: "14",
      humidity: "60",
      precip: "0.0",
      pressure: "1018",
      vis: "20",
      cloud: "40",
    },
    hourly: [],
    daily: [],
  };
}

test("weather-history: 查询后自动记录，重复查询同城市时去重置顶并更新快照", () => {
  const t1 = new Date("2026-12-04T05:00:00.000Z");
  const t2 = new Date("2026-12-04T05:05:00.000Z");
  const t3 = new Date("2026-12-04T05:10:00.000Z");

  let list = upsertWeatherHistory([], makeReport({ id: "101210101", name: "杭州", adm1: "浙江省", temp: "16", text: "多云" }), {
    queriedAt: t1,
  });
  list = upsertWeatherHistory(list, makeReport({ id: "101010100", name: "北京", adm1: "北京市", temp: "7", text: "晴" }), {
    queriedAt: t2,
  });
  list = upsertWeatherHistory(list, makeReport({ id: "101210101", name: "杭州", adm1: "浙江省", temp: "19", text: "晴" }), {
    queriedAt: t3,
  });

  assert.equal(list.length, 2);
  assert.equal(list[0]?.cityName, "杭州");
  assert.equal(list[0]?.locationLabel, "浙江省 · 杭州");
  assert.equal(list[0]?.temp, "19");
  assert.equal(list[0]?.text, "晴");
  assert.equal(list[0]?.queriedAt, t3.toISOString());
  assert.equal(list[1]?.cityName, "北京");
});

test("weather-history: 超过上限自动裁剪为最新 10 条，且支持单条删除与清空", () => {
  let list = [] as ReturnType<typeof upsertWeatherHistory>;
  for (let i = 1; i <= MAX_WEATHER_HISTORY + 3; i += 1) {
    list = upsertWeatherHistory(
      list,
      makeReport({ id: `101000${String(i).padStart(3, "0")}`, name: `城市${i}`, temp: String(10 + i) }),
      { queriedAt: new Date(Date.parse("2026-12-04T05:00:00.000Z") + i * 1000) },
    );
  }

  assert.equal(list.length, MAX_WEATHER_HISTORY);
  assert.equal(list[0]?.cityName, `城市${MAX_WEATHER_HISTORY + 3}`);
  assert.equal(list[MAX_WEATHER_HISTORY - 1]?.cityName, "城市4");

  const removed = removeWeatherHistoryItem(list, list[0].id);
  assert.equal(removed.length, MAX_WEATHER_HISTORY - 1);
  assert.equal(removed[0]?.cityName, `城市${MAX_WEATHER_HISTORY + 2}`);

  const storage = makeMemoryStorage();
  assert.equal(writeWeatherHistory(removed, storage), true);
  assert.equal(readWeatherHistory(storage).length, MAX_WEATHER_HISTORY - 1);

  assert.equal(clearWeatherHistory(storage), true);
  assert.deepEqual(readWeatherHistory(storage), []);
});

test("weather-history: 对损坏 JSON、脏数据与受限存储环境保持安全降级", () => {
  assert.deepEqual(parseWeatherHistory("not-json"), []);
  assert.deepEqual(parseWeatherHistory('{"foo":"bar"}'), []);

  const dirty = JSON.stringify([
    null,
    { cityName: "   " },
    { id: "id:101020100", locationId: "101020100", cityName: "上海", temp: "15", text: "阴", icon: "104", mode: "qweather", queriedAt: "2026-12-04T05:00:00.000Z" },
    { id: "id:101020100", locationId: "101020100", cityName: "上海", temp: "14", text: "多云", icon: "101", mode: "qweather", queriedAt: "2026-12-04T04:00:00.000Z" },
  ]);
  const parsed = parseWeatherHistory(dirty);
  assert.equal(parsed.length, 1);
  assert.equal(parsed[0]?.cityName, "上海");
  assert.equal(parsed[0]?.temp, "15");

  const brokenStorage: StorageLike = {
    getItem: () => {
      throw new Error("SecurityError");
    },
    setItem: () => {
      throw new Error("QuotaExceededError");
    },
    removeItem: () => {
      throw new Error("SecurityError");
    },
  };
  assert.deepEqual(readWeatherHistory(brokenStorage), []);
  assert.equal(writeWeatherHistory(parsed, brokenStorage), false);
  assert.equal(clearWeatherHistory(brokenStorage), false);
});

test("weather-history: 优先按历史记录恢复城市与 locationId，兼容旧版 lastCity 键", () => {
  const emptyStorage = makeMemoryStorage();
  assert.deepEqual(resolveInitialWeatherQuery(emptyStorage), { city: "杭州" });

  const legacyStorage = makeMemoryStorage({
    [LEGACY_LAST_CITY_STORAGE_KEY]: "成都",
  });
  assert.deepEqual(resolveInitialWeatherQuery(legacyStorage), { city: "成都" });

  const historyStorage = makeMemoryStorage({
    [LEGACY_LAST_CITY_STORAGE_KEY]: "成都",
    [WEATHER_HISTORY_STORAGE_KEY]: JSON.stringify([
      {
        id: "id:101210113",
        locationId: "101210113",
        cityName: "西湖",
        locationLabel: "浙江省 · 杭州 · 西湖",
        temp: "17",
        text: "晴",
        icon: "100",
        mode: "qweather",
        queriedAt: "2026-12-04T05:00:00.000Z",
      },
    ]),
  });
  assert.deepEqual(resolveInitialWeatherQuery(historyStorage), {
    city: "西湖",
    locationId: "101210113",
  });
});
```
{% endraw %}

### 5.4 src/components/weather-page.tsx（修改：天气页面接入历史查询记录）

{% raw %}
```tsx
"use client";

import { useEffect, useMemo, useRef, useState, type FormEvent } from "react";
import {
  Clock,
  Cloud,
  CloudFog,
  CloudLightning,
  CloudRain,
  CloudSnow,
  CloudSun,
  Compass,
  Droplets,
  Eye,
  Gauge,
  History,
  MapPin,
  Moon,
  RefreshCw,
  Search,
  Sun,
  Sunrise,
  Sunset,
  Thermometer,
  Trash2,
  Umbrella,
  Wind,
  X,
} from "lucide-react";
import {
  LEGACY_LAST_CITY_STORAGE_KEY,
  MAX_WEATHER_HISTORY,
  WEATHER_HISTORY_STORAGE_KEY,
  clearWeatherHistory,
  formatWeatherLocationLabel,
  readWeatherHistory,
  removeWeatherHistoryItem,
  resolveInitialWeatherQuery,
  upsertWeatherHistory,
  writeWeatherHistory,
} from "@/lib/weather-history";
import type { WeatherCity, WeatherHistoryItem, WeatherReport } from "@/types/weather";

const HOT_CITIES = ["杭州", "北京", "上海", "深圳", "成都", "广州", "西安", "武汉"];

const chipClass = (active: boolean) =>
  `cursor-pointer rounded-full border px-3.5 py-1.5 text-[13px] transition-colors ${
    active
      ? "border-primary bg-primary text-primary-content"
      : "border-base-300 bg-base-100 text-base-content hover:border-primary hover:text-primary"
  }`;

const metricCardClass =
  "grid gap-1.5 rounded-[14px] border border-base-300 bg-base-100 px-[18px] py-4";

function WeatherIcon({
  code,
  size = 24,
  className = "",
}: {
  code: string;
  size?: number;
  className?: string;
}) {
  const num = Number(code);
  const props = { size, className, "aria-hidden": true as const };
  if (num === 100) return <Sun {...props} />;
  if (num === 150) return <Moon {...props} />;
  if ((num >= 101 && num <= 103) || (num >= 151 && num <= 153))
    return <CloudSun {...props} />;
  if (num === 104) return <Cloud {...props} />;
  if (num === 302 || num === 303 || num === 304) return <CloudLightning {...props} />;
  if (num >= 300 && num < 400) return <CloudRain {...props} />;
  if (num >= 400 && num < 500) return <CloudSnow {...props} />;
  if (num >= 500 && num < 600) return <CloudFog {...props} />;
  return <CloudSun {...props} />;
}

function formatHour(iso: string): string {
  const match = iso.match(/T(\d{2}:\d{2})/);
  if (match) return match[1];
  const d = new Date(iso);
  if (Number.isNaN(d.getTime())) return iso;
  return d.toLocaleTimeString("zh-CN", { hour: "2-digit", minute: "2-digit", hour12: false });
}

function formatDateTime(iso: string): string {
  const d = new Date(iso);
  if (Number.isNaN(d.getTime())) return iso;
  return d.toLocaleString("zh-CN", {
    month: "2-digit",
    day: "2-digit",
    hour: "2-digit",
    minute: "2-digit",
    hour12: false,
  });
}

function formatWeekday(ymd: string, index: number): string {
  if (index === 0) return "今天";
  if (index === 1) return "明天";
  const d = new Date(`${ymd}T00:00:00+08:00`);
  if (Number.isNaN(d.getTime())) return ymd;
  const names = ["周日", "周一", "周二", "周三", "周四", "周五", "周六"];
  return names[d.getDay()] ?? ymd;
}

export function WeatherPage() {
  const [inputCity, setInputCity] = useState("杭州");
  const [activeCity, setActiveCity] = useState("杭州");
  const [activeLocationId, setActiveLocationId] = useState<string | undefined>(undefined);
  const [report, setReport] = useState<WeatherReport | null>(null);
  const [candidates, setCandidates] = useState<WeatherCity[]>([]);
  const [history, setHistory] = useState<WeatherHistoryItem[]>([]);
  const [historyReady, setHistoryReady] = useState(false);
  const [loading, setLoading] = useState(true);
  const [searching, setSearching] = useState(false);
  const [error, setError] = useState("");
  const abortRef = useRef<AbortController | null>(null);
  const requestIdRef = useRef(0);
  const historyRef = useRef<WeatherHistoryItem[]>([]);

  function commitHistory(next: WeatherHistoryItem[]) {
    historyRef.current = next;
    setHistory(next);
    writeWeatherHistory(next);
  }

  async function loadWeather(options: {
    city?: string;
    locationId?: string;
    refresh?: boolean;
  }) {
    abortRef.current?.abort();
    const controller = new AbortController();
    abortRef.current = controller;
    const reqId = ++requestIdRef.current;

    setLoading(true);
    setError("");
    try {
      const qs = new URLSearchParams();
      if (options.locationId) qs.set("locationId", options.locationId);
      if (options.city) qs.set("city", options.city);
      if (options.refresh) qs.set("refresh", "1");

      const res = await fetch(`/api/weather?${qs.toString()}`, {
        credentials: "same-origin",
        cache: "no-store",
        signal: controller.signal,
      });
      const data = await res.json().catch(() => ({ message: "天气服务响应异常" }));
      if (!res.ok) {
        throw new Error(data.details?.join("；") || data.message || "获取天气失败");
      }
      if (reqId !== requestIdRef.current) return;

      const typed = data as WeatherReport;
      setReport(typed);
      setActiveCity(typed.location.name);
      setActiveLocationId(typed.location.id);
      setInputCity(typed.location.name);
      commitHistory(upsertWeatherHistory(historyRef.current, typed));
      try {
        localStorage.setItem(LEGACY_LAST_CITY_STORAGE_KEY, typed.location.name);
      } catch {
        // 忽略受限存储环境
      }
    } catch (e) {
      if ((e as { name?: string })?.name === "AbortError") return;
      if (reqId !== requestIdRef.current) return;
      setError((e as Error).message || "获取天气失败，请稍后重试");
    } finally {
      if (reqId === requestIdRef.current) setLoading(false);
    }
  }

  useEffect(() => {
    const savedHistory = readWeatherHistory();
    historyRef.current = savedHistory;
    setHistory(savedHistory);
    setHistoryReady(true);

    const initial = resolveInitialWeatherQuery();
    setInputCity(initial.city);
    void loadWeather(initial);

    const handleStorage = (event: StorageEvent) => {
      if (event.key === null || event.key === WEATHER_HISTORY_STORAGE_KEY) {
        const latest = readWeatherHistory();
        historyRef.current = latest;
        setHistory(latest);
      }
    };
    window.addEventListener("storage", handleStorage);
    return () => {
      abortRef.current?.abort();
      window.removeEventListener("storage", handleStorage);
    };
  }, []);

  async function handleSearch(e: FormEvent) {
    e.preventDefault();
    const q = inputCity.trim();
    if (!q) return;
    setSearching(true);
    setCandidates([]);
    try {
      const res = await fetch(`/api/weather/cities?q=${encodeURIComponent(q)}`, {
        credentials: "same-origin",
        cache: "no-store",
      });
      const data = await res.json().catch(() => null);
      if (res.ok && Array.isArray(data?.items) && data.items.length > 1) {
        setCandidates(data.items as WeatherCity[]);
        const first = data.items[0] as WeatherCity;
        await loadWeather({ city: first.name, locationId: first.id });
      } else {
        await loadWeather({ city: q });
      }
    } finally {
      setSearching(false);
    }
  }

  function handleSelectCity(city: WeatherCity) {
    setCandidates([]);
    void loadWeather({ city: city.name, locationId: city.id });
  }

  function handleSelectHistory(item: WeatherHistoryItem) {
    setCandidates([]);
    void loadWeather({
      city: item.cityName,
      locationId: item.locationId || undefined,
    });
  }

  function handleRemoveHistory(id: string) {
    commitHistory(removeWeatherHistoryItem(historyRef.current, id));
  }

  function handleClearHistory() {
    historyRef.current = [];
    setHistory([]);
    clearWeatherHistory();
  }

  const weekRange = useMemo(() => {
    if (!report?.daily.length) return { min: 0, max: 30 };
    const mins = report.daily.map((d) => Number(d.tempMin)).filter(Number.isFinite);
    const maxs = report.daily.map((d) => Number(d.tempMax)).filter(Number.isFinite);
    if (!mins.length || !maxs.length) return { min: 0, max: 30 };
    return { min: Math.min(...mins), max: Math.max(...maxs) };
  }, [report]);

  const todayForecast = report?.daily[0];
  const activeQueryUrl = activeLocationId
    ? `/api/weather?locationId=${encodeURIComponent(activeLocationId)}&city=${encodeURIComponent(activeCity)}`
    : `/api/weather?city=${encodeURIComponent(activeCity)}`;

  return (
    <div className="grid gap-6 pt-2">
      <section className="flex flex-wrap items-end justify-between gap-4 border-b border-base-300 pb-[18px]">
        <div>
          <p className="m-0 mb-1.5 text-xs tracking-[0.14em] text-primary uppercase">
            QWeather · 后端代理接入
          </p>
          <h1 className="m-0">今日天色</h1>
          <p className="mt-2 mb-0 text-[15px] text-muted">
            通过 Express 代理调用和风天气 v7 接口，展示实时气象、逐小时变化与未来七日预报。
          </p>
        </div>
        <div className="flex flex-wrap items-center gap-2.5">
          {report && (
            <span
              className={`badge ${report.mode === "qweather" ? "badge-primary" : "badge-outline"}`}
            >
              {report.mode === "qweather" ? "和风天气实时" : "离线演示模式"}
            </span>
          )}
          <button
            type="button"
            className="btn btn-sm btn-ghost inline-flex items-center gap-1.5 font-medium"
            onClick={() =>
              void loadWeather({
                city: activeCity,
                locationId: activeLocationId,
                refresh: true,
              })
            }
            disabled={loading}
          >
            <RefreshCw size={15} className={loading ? "animate-spin" : ""} aria-hidden="true" />
            刷新数据
          </button>
        </div>
      </section>

      <section className="grid gap-3" aria-label="城市查询">
        <form className="flex flex-wrap gap-2.5" onSubmit={handleSearch}>
          <div className="relative flex-1 basis-[260px]">
            <Search
              size={16}
              className="pointer-events-none absolute top-1/2 left-3.5 z-10 -translate-y-1/2 text-muted"
              aria-hidden="true"
            />
            <input
              type="search"
              className="input input-bordered h-[46px] w-full pl-[42px] text-[15px]"
              value={inputCity}
              onChange={(e) => setInputCity(e.target.value)}
              placeholder="输入城市或区县名称，例如：杭州、西湖、北京..."
              maxLength={60}
              aria-label="城市名称"
            />
          </div>
          <button
            type="submit"
            className="btn btn-primary h-[46px] font-medium"
            disabled={loading || searching || !inputCity.trim()}
          >
            {searching ? "检索中..." : "查询天气"}
          </button>
        </form>

        <div className="flex flex-wrap gap-2" role="group" aria-label="热门城市快捷切换">
          {HOT_CITIES.map((city) => (
            <button
              key={city}
              type="button"
              className={chipClass(activeCity === city)}
              onClick={() => {
                setCandidates([]);
                void loadWeather({ city });
              }}
            >
              {city}
            </button>
          ))}
        </div>

        {candidates.length > 1 && (
          <div
            className="grid gap-2 rounded-xl border border-base-300 bg-base-200 px-3.5 py-3"
            role="region"
            aria-label="匹配城市候选"
          >
            <span className="text-[13px] text-muted">匹配到多个地区，可精确选择：</span>
            <div className="flex flex-wrap gap-2">
              {candidates.map((c) => (
                <button
                  key={c.id}
                  type="button"
                  className={chipClass(activeLocationId === c.id)}
                  onClick={() => handleSelectCity(c)}
                >
                  {formatWeatherLocationLabel(c)}
                </button>
              ))}
            </div>
          </div>
        )}

        {historyReady && (
          <div
            className="grid gap-3 rounded-2xl border border-base-300 bg-base-200/60 p-3.5 sm:p-4"
            role="region"
            aria-label="历史查询记录"
          >
            <div className="flex flex-wrap items-center justify-between gap-2">
              <div className="flex flex-wrap items-center gap-2">
                <span className="inline-flex items-center gap-1.5 text-sm font-semibold text-base-content">
                  <History size={15} className="text-primary" aria-hidden="true" />
                  历史查询记录
                </span>
                <span className="badge badge-sm badge-ghost font-mono text-xs text-muted">
                  {history.length}/{MAX_WEATHER_HISTORY}
                </span>
                <span className="text-xs text-muted">点击任意记录可快速重新查询</span>
              </div>
              {history.length > 0 && (
                <button
                  type="button"
                  className="btn btn-xs btn-ghost inline-flex items-center gap-1 text-muted hover:text-error"
                  onClick={handleClearHistory}
                >
                  <Trash2 size={13} aria-hidden="true" />
                  清空记录
                </button>
              )}
            </div>

            {history.length === 0 ? (
              <p className="m-0 text-[13px] text-muted">
                暂无历史查询记录，查询任意城市后将自动记录在这里。
              </p>
            ) : (
              <div className="grid grid-cols-1 gap-2 sm:grid-cols-2 lg:grid-cols-3">
                {history.map((item) => {
                  const isActive = Boolean(
                    (activeLocationId && item.locationId && activeLocationId === item.locationId) ||
                      (!item.locationId && activeCity === item.cityName),
                  );
                  return (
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
                        <div className="flex min-w-0 items-center gap-2.5">
                          <WeatherIcon
                            code={item.icon}
                            size={20}
                            className="shrink-0 text-primary"
                          />
                          <div className="min-w-0">
                            <div className="flex items-center gap-1.5">
                              <span className="truncate text-sm font-semibold text-base-content">
                                {item.cityName}
                              </span>
                              {item.mode === "mock" && (
                                <span className="rounded bg-base-200 px-1.5 py-0.5 text-[10px] text-muted">
                                  演示
                                </span>
                              )}
                            </div>
                            <div className="mt-0.5 flex flex-wrap items-center gap-x-1.5 gap-y-0.5 text-[11.5px] text-muted">
                              <span className="truncate">{item.locationLabel}</span>
                              <span aria-hidden="true">·</span>
                              <span className="inline-flex shrink-0 items-center gap-1">
                                <Clock size={11} aria-hidden="true" />
                                {formatDateTime(item.queriedAt)}
                              </span>
                            </div>
                          </div>
                        </div>
                        <div className="shrink-0 text-right">
                          <div className="font-serif text-base leading-tight font-semibold text-base-content">
                            {item.temp}°
                          </div>
                          <div className="text-[11.5px] text-muted">{item.text}</div>
                        </div>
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
                  );
                })}
              </div>
            )}
          </div>
        )}
      </section>

      {error && (
        <div className="alert alert-error block text-sm shadow-none" role="alert">
          <span>{error}</span>
        </div>
      )}

      {report?.warnings.map((w, idx) => (
        <div
          key={idx}
          className="rounded-xl border border-primary/30 bg-primary/5 px-4 py-3 text-[13.5px] text-base-content"
          role="status"
        >
          {w}
        </div>
      ))}

      {loading && !report ? (
        <section className="grid gap-[18px]" aria-busy="true" aria-label="正在加载天气数据">
          <div className="h-[176px] animate-pulse rounded-[18px] bg-base-200" />
          <div className="grid grid-cols-[repeat(auto-fit,minmax(150px,1fr))] gap-3.5">
            {Array.from({ length: 6 }).map((_, i) => (
              <div key={i} className="h-[92px] animate-pulse rounded-[14px] bg-base-200" />
            ))}
          </div>
        </section>
      ) : (
        report && (
          <>
            <section className="flex flex-wrap items-stretch justify-between gap-6 rounded-[18px] border border-base-300 bg-base-200 bg-[radial-gradient(circle_at_90%_10%,color-mix(in_srgb,var(--color-primary)_12%,transparent),transparent_48%)] p-5 md:p-7">
              <div className="grid gap-3.5">
                <div className="flex flex-wrap items-center gap-2 text-primary">
                  <MapPin size={16} aria-hidden="true" />
                  <span className="font-serif text-[22px] font-semibold text-base-content">
                    {report.location.name}
                  </span>
                  <span className="text-[13px] text-muted">
                    {formatWeatherLocationLabel(report.location)}
                  </span>
                </div>
                <div className="flex flex-wrap items-center gap-[22px]">
                  <span className="font-serif text-[clamp(54px,7vw,72px)] leading-none font-semibold text-base-content">
                    {report.now.temp}°
                  </span>
                  <div className="flex items-center gap-3">
                    <WeatherIcon code={report.now.icon} size={34} className="text-primary" />
                    <div>
                      <div className="font-serif text-xl font-semibold">{report.now.text}</div>
                      <div className="text-[13.5px] text-muted">
                        体感 {report.now.feelsLike}°C
                        {todayForecast
                          ? ` · 今日 ${todayForecast.tempMin}° ~ ${todayForecast.tempMax}°C`
                          : ""}
                      </div>
                    </div>
                  </div>
                </div>
              </div>

              <div className="flex flex-col justify-end gap-2 text-[13px] text-muted">
                {todayForecast && (
                  <div className="flex flex-wrap gap-4 text-base-content">
                    <span className="inline-flex items-center gap-1.5">
                      <Sunrise size={15} aria-hidden="true" /> 日出 {todayForecast.sunrise}
                    </span>
                    <span className="inline-flex items-center gap-1.5">
                      <Sunset size={15} aria-hidden="true" /> 日落 {todayForecast.sunset}
                    </span>
                  </div>
                )}
                <div>观测时间：{formatDateTime(report.now.obsTime)}</div>
                <div>
                  同步状态：{report.cached ? "命中服务端缓存" : "最新拉取"} · 城市 ID{" "}
                  <code className="font-mono">{report.location.id}</code>
                </div>
                {report.fxLink && (
                  <div>
                    <a href={report.fxLink} target="_blank" rel="noopener noreferrer">
                      在和风天气查看完整详情 →
                    </a>
                  </div>
                )}
              </div>
            </section>

            <section
              className="grid grid-cols-[repeat(auto-fit,minmax(150px,1fr))] gap-3.5"
              aria-label="核心气象指标"
            >
              <article className={metricCardClass}>
                <span className="inline-flex items-center gap-1.5 text-[13px] text-muted">
                  <Droplets size={15} aria-hidden="true" /> 相对湿度
                </span>
                <strong className="font-serif text-xl font-semibold text-base-content">
                  {report.now.humidity}%
                </strong>
              </article>
              <article className={metricCardClass}>
                <span className="inline-flex items-center gap-1.5 text-[13px] text-muted">
                  <Wind size={15} aria-hidden="true" /> 风向风力
                </span>
                <strong className="font-serif text-xl font-semibold text-base-content">
                  {report.now.windDir} {report.now.windScale} 级
                </strong>
                <span className="inline-flex items-center gap-1 text-xs text-muted">
                  风速 {report.now.windSpeed} km/h
                </span>
              </article>
              <article className={metricCardClass}>
                <span className="inline-flex items-center gap-1.5 text-[13px] text-muted">
                  <Umbrella size={15} aria-hidden="true" /> 小时降水
                </span>
                <strong className="font-serif text-xl font-semibold text-base-content">
                  {report.now.precip} mm
                </strong>
              </article>
              <article className={metricCardClass}>
                <span className="inline-flex items-center gap-1.5 text-[13px] text-muted">
                  <Gauge size={15} aria-hidden="true" /> 大气压强
                </span>
                <strong className="font-serif text-xl font-semibold text-base-content">
                  {report.now.pressure} hPa
                </strong>
              </article>
              <article className={metricCardClass}>
                <span className="inline-flex items-center gap-1.5 text-[13px] text-muted">
                  <Eye size={15} aria-hidden="true" /> 能见度
                </span>
                <strong className="font-serif text-xl font-semibold text-base-content">
                  {report.now.vis} km
                </strong>
              </article>
              <article className={metricCardClass}>
                <span className="inline-flex items-center gap-1.5 text-[13px] text-muted">
                  <Thermometer size={15} aria-hidden="true" /> 云量 / 坐标
                </span>
                <strong className="font-serif text-xl font-semibold text-base-content">
                  {report.now.cloud}%
                </strong>
                {report.location.lat && report.location.lon && (
                  <span className="inline-flex items-center gap-1 text-xs text-muted">
                    <Compass size={12} aria-hidden="true" /> {Number(report.location.lat).toFixed(2)},{" "}
                    {Number(report.location.lon).toFixed(2)}
                  </span>
                )}
              </article>
            </section>

            {report.hourly.length > 0 && (
              <section className="grid gap-3.5">
                <div className="flex flex-wrap items-baseline justify-between gap-2">
                  <h2 className="m-0 text-xl">未来逐小时预报</h2>
                  <span className="text-[13px] text-muted">按小时展示温度与降水概率</span>
                </div>
                <div className="grid auto-cols-[minmax(92px,1fr)] grid-flow-col gap-2.5 overflow-x-auto pb-1.5">
                  {report.hourly.map((h) => (
                    <div
                      key={h.fxTime}
                      className="grid justify-items-center gap-1.5 rounded-[14px] border border-base-300 bg-base-100 px-2.5 py-3.5"
                    >
                      <span className="text-[12.5px] text-muted">{formatHour(h.fxTime)}</span>
                      <WeatherIcon code={h.icon} size={22} className="text-primary" />
                      <strong className="font-serif text-lg">{h.temp}°</strong>
                      <span className="text-[12.5px]">{h.text}</span>
                      <span className="text-[11.5px] text-muted">降水 {h.pop}%</span>
                    </div>
                  ))}
                </div>
              </section>
            )}

            {report.daily.length > 0 && (
              <section className="grid gap-3.5">
                <div className="flex flex-wrap items-baseline justify-between gap-2">
                  <h2 className="m-0 text-xl">未来 7 日预报</h2>
                  <span className="text-[13px] text-muted">
                    区间条以本周最低温（{weekRange.min}°）至最高温（{weekRange.max}°）归一化
                  </span>
                </div>
                <div className="grid overflow-hidden rounded-2xl border border-base-300 bg-base-100 divide-y divide-base-300">
                  {report.daily.map((d, idx) => {
                    const span = Math.max(1, weekRange.max - weekRange.min);
                    const minVal = Number(d.tempMin);
                    const maxVal = Number(d.tempMax);
                    const leftPct = Number.isFinite(minVal)
                      ? ((minVal - weekRange.min) / span) * 100
                      : 0;
                    const widthPct =
                      Number.isFinite(minVal) && Number.isFinite(maxVal)
                        ? Math.max(8, ((maxVal - minVal) / span) * 100)
                        : 25;

                    return (
                      <div
                        key={d.fxDate}
                        className="grid grid-cols-2 items-center gap-2.5 px-[18px] py-3.5 md:grid-cols-[96px_minmax(120px,1.2fr)_minmax(130px,1fr)_minmax(170px,1.4fr)] md:gap-3.5"
                      >
                        <div className="grid">
                          <strong>{formatWeekday(d.fxDate, idx)}</strong>
                          <span className="text-xs text-muted">{d.fxDate.slice(5)}</span>
                        </div>
                        <div className="inline-flex items-center gap-2 text-sm">
                          <WeatherIcon
                            code={d.iconDay}
                            size={20}
                            className="shrink-0 text-primary"
                          />
                          <span>
                            {d.textDay}
                            {d.textNight && d.textNight !== d.textDay ? ` 转 ${d.textNight}` : ""}
                          </span>
                        </div>
                        <div className="col-span-full flex flex-wrap gap-2.5 text-[12.5px] text-muted md:col-span-1">
                          <span>
                            {d.windDirDay} {d.windScaleDay} 级
                          </span>
                          <span>紫外线 {d.uvIndex}</span>
                        </div>
                        <div className="col-span-full flex items-center gap-2.5 text-[13px] md:col-span-1">
                          <span className="min-w-[30px] text-right text-muted">{d.tempMin}°</span>
                          <div
                            className="relative h-[7px] flex-1 overflow-hidden rounded-full bg-base-200"
                            aria-hidden="true"
                          >
                            <div
                              className="absolute inset-y-0 rounded-full bg-gradient-to-r from-info to-primary"
                              style={{ left: `${leftPct}%`, width: `${widthPct}%` }}
                            />
                          </div>
                          <span className="min-w-[30px] font-semibold">{d.tempMax}°</span>
                        </div>
                      </div>
                    );
                  })}
                </div>
              </section>
            )}

            <details className="rounded-[14px] border border-base-300 bg-base-200 px-[18px] py-3.5 text-[13.5px]">
              <summary className="cursor-pointer font-semibold text-base-content">
                和风天气预留接口与配置说明（开发调试参考）
              </summary>
              <div className="mt-3 grid gap-2.5 text-muted">
                <p className="m-0">
                  前端只请求同源后端代理接口{" "}
                  <code className="font-mono text-base-content">GET {activeQueryUrl}</code>，由
                  Express 经由 <code className="font-mono text-base-content">X-QW-Api-Key</code>{" "}
                  请求头调用和风天气，不在浏览器暴露密钥。
                </p>
                <p className="m-0">
                  在项目根目录 <code className="font-mono text-base-content">.env</code>{" "}
                  中配置以下两项后重启 <code className="font-mono text-base-content">pnpm dev</code>
                  ，即可自动从离线演示模式切换为真实和风天气数据：
                </p>
                <pre className="m-0 overflow-x-auto rounded-[10px] border border-base-300 bg-base-100 px-3.5 py-3 text-base-content">
                  <code className="font-mono">{`QWEATHER_API_HOST=https://你的专属前缀.re.qweatherapi.com
QWEATHER_API_KEY=你的和风天气API_KEY`}</code>
                </pre>
                <p className="m-0">
                  配套接口：<code className="font-mono">GET /api/weather/status</code> ·{" "}
                  <code className="font-mono">GET /api/weather/cities?q=城市</code> ·{" "}
                  <code className="font-mono">GET /api/weather?city=城市&amp;refresh=1</code>
                </p>
              </div>
            </details>
          </>
        )
      )}
    </div>
  );
}
```
{% endraw %}

### 5.5 package.json（修改：将历史记录单测纳入 	est:weather 与 	est:api）

{% raw %}
```json
{
  "name": "fieldnotes-blog",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "concurrently -k \"pnpm dev:api\" \"pnpm dev:web\"",
    "build": "next build --webpack",
    "typecheck": "tsc --noEmit",
    "dev:web": "next dev --webpack",
    "dev:api": "tsx watch server/index.ts",
    "start": "concurrently -k \"pnpm start:api\" \"pnpm start:web\"",
    "start:api": "tsx server/production.ts",
    "start:web": "next start",
    "db:migrate": "tsx server/manage.ts migrate",
    "db:seed": "tsx server/manage.ts seed",
    "admin": "tsx server/manage.ts admin",
    "test:api": "tsx --test server/app.test.ts server/registration.test.ts server/weather.test.ts src/lib/weather-history.test.ts",
    "test:weather": "tsx --test server/weather.test.ts src/lib/weather-history.test.ts"
  },
  "dependencies": {
    "bcryptjs": "^3.0.3",
    "connect-pg-simple": "^10.0.0",
    "dotenv": "^18.0.10",
    "express": "^5.3.0",
    "express-rate-limit": "^8.7.4",
    "express-session": "^1.19.0",
    "helmet": "^8.3.0",
    "lucide-react": "^0.468.0",
    "next": "^16.0.0",
    "nodemailer": "^10.6.1",
    "pg": "^8.23.1",
    "react": "^19.2.0",
    "react-dom": "^19.2.0",
    "react-markdown": "^10.1.0",
    "reflect-metadata": "^0.2.2",
    "rehype-highlight": "^7.0.2",
    "remark-gfm": "^4.0.1",
    "typeorm": "~0.3.31",
    "zod": "^4.6.7"
  },
  "devDependencies": {
    "@tailwindcss/postcss": "^4.1.0",
    "@types/connect-pg-simple": "^7.0.3",
    "@types/express": "^5.0.6",
    "@types/express-session": "^1.19.0",
    "@types/node": "^22.0.0",
    "@types/nodemailer": "^8.0.2",
    "@types/pg": "^8.23.1",
    "@types/react": "^19.2.0",
    "@types/react-dom": "^19.2.0",
    "@types/supertest": "^7.2.1",
    "concurrently": "^10.0.7",
    "daisyui": "^5.8.1",
    "postcss": "^8.5.0",
    "serve": "^14.2.4",
    "supertest": "^7.3.2",
    "tailwindcss": "^4.1.0",
    "tsx": "^4.23.15",
    "typescript": "^5.9.0"
  }
}
```
{% endraw %}

### 5.6 docs/08-和风天气接入与页面说明.md（修改：补充历史查询记录文档）

{% raw %}
````markdown
# 和风天气接入与天气页面说明

> 新增页面：`/weather`（[src/app/weather/page.tsx](../src/app/weather/page.tsx)、[src/components/weather-page.tsx](../src/components/weather-page.tsx)）
> 历史记录模块：[src/lib/weather-history.ts](../src/lib/weather-history.ts)、[src/types/weather.ts](../src/types/weather.ts)
> 后端代理：[server/weather.ts](../server/weather.ts)、[server/app.ts](../server/app.ts)
> 单元测试：[server/weather.test.ts](../server/weather.test.ts)、[src/lib/weather-history.test.ts](../src/lib/weather-history.test.ts)

## 1. 架构设计：为什么采用 Express 后端代理（BFF）

前端页面 `/weather` **不会直接请求和风天气域名**，而是统一调用同源接口 `/api/weather*`：

1. **保护 API Key**：`QWEATHER_API_KEY` 仅保存在服务器 `.env` 中，由 Express 通过 `X-QW-Api-Key` 请求头发送，浏览器 Network 面板与前端源码完全不可见。
2. **聚合请求与缓存省额**：一次 `GET /api/weather?city=杭州` 在后端串联城市查询（`/geo/v2/city/lookup`）并并行拉取实时天气（`/v7/weather/now`）、24 小时预报（`/v7/weather/24h`）与 7 天预报（`/v7/weather/7d`），同时按 10 分钟 TTL 内存缓存与每分钟 60 次 IP 限流保护免费配额。
3. **优雅降级与离线演示**：未配置 Key 时默认自动返回符合同一契约的演示数据（`mode: "mock"`），拉取代码后无需额外配置即可预览完整界面；若 24h 或 7d 子接口因订阅权限暂不可用，页面仍能正常展示实时天气并给出提示。

## 2. 配置和风天气（`.env`）

在和风天气控制台获取专属 **API Host** 与 **API KEY** 后，写入根目录 `.env`（参考 `.env.example`）：

```env
QWEATHER_API_HOST=https://你的专属前缀.re.qweatherapi.com
QWEATHER_API_KEY=你的和风天气API_KEY
# 使用旧版分离 GeoAPI 域名时可额外指定；专属 API Host 留空即可
# QWEATHER_GEO_HOST=https://geoapi.qweather.com
WEATHER_MOCK_FALLBACK=true
WEATHER_CACHE_TTL_MS=600000
```

保存后重启 `pnpm dev`，访问 `http://localhost:3000/weather` 即可自动切换为“和风天气实时”模式。

## 3. 预留内部接口契约

| 方法与路径 | 参数 | 返回核心字段 | 说明 |
| --- | --- | --- | --- |
| `GET /api/weather/status` | 无 | `provider`、`mode`、`configured`、`hostConfigured`、`cacheTtlMs`、`endpoints` | 查询接入状态（不返回任何密钥） |
| `GET /api/weather/cities` | `q`（必填，1..60 字） | `{ mode, items: WeatherCity[] }` | 城市模糊检索，返回匹配区县与 `id` |
| `GET /api/weather` | `city`（默认杭州）、`locationId`（可选）、`refresh`（`0`/`1`） | `WeatherReport`（`location`、`now`、`hourly`、`daily`、`cached`、`warnings`） | 聚合实时与多日预报；`refresh=1` 强制绕过缓存 |

## 4. 错误码映射

- `400`：城市名或 `locationId` 格式不符合 Zod 校验；
- `404`：和风天气未找到对应城市或暂无数据（`code: 204/404`）；
- `429`：触发本地每分钟 60 次限流或和风天气 QPM / 额度上限（`code: 402/429`）；
- `502`：和风天气 `401/403` 鉴权/权限错误或上游响应异常（不与博客登录态 `401` 混淆）；
- `503`：关闭 `WEATHER_MOCK_FALLBACK=false` 且未配置 Key；
- `504`：上游请求超过 8 秒超时。

## 5. 历史查询记录

`/weather` 页面内置了本地持久化历史查询记录功能（[src/lib/weather-history.ts](../src/lib/weather-history.ts)）：

- **自动记录与去重置顶**：每次查询天气成功（包括关键词搜索、同名候选点选、热门城市切换、历史回查与手动刷新）都会自动写入 `localStorage`（键名 `fieldnotes.weather.history`），保存城市名、完整地区标签、`locationId`、温度、天气描述、图标码、模式与查询时间；重复查询同一城市/区县时自动去重置顶并更新快照，最多保留最近 10 条。
- **快捷交互与跨标签同步**：点击任意历史卡片可携带精确 `locationId` 立即重新查询；支持单条删除与一键清空，并监听浏览器 `storage` 事件实现多标签页状态同步。
- **兼容性与容错**：首次打开页面时优先按最新一条历史记录恢复（保留精确 `locationId`），并向下兼容旧版 `fieldnotes.weather.lastCity` 键；对损坏 JSON 与隐私模式受限存储自动安全降级。

## 6. 本地验证命令

```powershell
pnpm typecheck
pnpm test:weather
pnpm build
```
````
{% endraw %}

## 6. 延伸阅读

- [上篇：和风天气第三方 API 后端代理、预留接口与缓存设计]({% post_url 2026-12-02-nextblog-weather-01-qweather-backend %})
- [中篇：宣纸墨青风格页面设计、竞态防抖与完整前端源码]({% post_url 2026-12-02-nextblog-weather-02-frontend-ui %})
- [NextBlog 全站 Tailwind CSS v4 重构笔记]({% post_url 2026-12-02-nextblog-tailwind-v4-full-refactor %})
