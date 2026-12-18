---
layout: post
title: 在滴墨（dimo）Next.js 16 博客中实现零依赖中日语言切换：架构取舍、防冲突水合与完整源码
date: 2026-12-18 16:25:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/前端工程化实践
description: 结合滴墨（dimo）全栈博客真实源码（提交 262abfe），详解如何在不拆分 /zh、/ja 路由前缀、不改动任何后端接口的前提下，用零外部依赖实现类型安全的中日双语界面切换、CJK 字形同步、跨标签联动、Tiptap 无损刷新与离线单测。
keywords: 国际化, i18n, 中日双语, Next.js 16, React Context, TypeScript, Hydration, Tiptap, 滴墨, dimo
cover: null
mermaid: true
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

配套阅读：[引入 nuqs 管理 URL 状态实战]({% post_url 2026-12-09-dimo-blog-nuqs-url-state-guide %}) · [全站 Tailwind CSS v4 样式重构]({% post_url 2026-12-02-nextblog-tailwind-v4-full-refactor %})

给一个已经跑通登录鉴权、富文本编辑、天气查询与 `nuqs` URL 状态管理的全栈博客加上**「中 / 日」语言切换按钮（放在右上角主题切换按钮旁边）**，如果一上来就照搬大型门户教程去装重型 i18n 框架、把所有目录挪进 `src/app/[locale]/...`，往往会引发一连串连锁事故：原有文章链接全部失效、后端 `APP_ORIGIN` 重定向错位、打包体积平白多出几十 KB。

本篇对应 `NextBlog` 仓库提交 `262abfe`，记录我们如何遵循 **第一性原理与 KISS 原则**，用 **零第三方依赖** 实现了一套覆盖全站 11 个页面/组件、100% TypeScript 编译期防漏翻、零 SSR 水合报错的中日双语切换方案。

---

## 1. 先定架构边界：为什么选“客户端偏好态”而不拆 `/ja` 路由？

在上一篇 [`nuqs` URL 状态指南]({% post_url 2026-12-09-dimo-blog-nuqs-url-state-guide %}) 里我们画过一张状态归属决策树：**跨页面的个人长期阅读偏好（如深浅主题、界面语言）最适合放进 `localStorage` + 全局 Context**，而不是塞进 URL 路径前缀。原因有三点：

1. **明确翻译边界**：数据库中用户自己撰写的博客文章与读者评论属于 UGC 原创内容，不应由前端静态词典篡改；语言切换的职责非常纯粹——**切换全站静态界面 UI 文案、无障碍标签（`aria-label`）以及日期/时间/星期的本地化展示格式**，后端 Express 与和风天气接口保持零改动。
2. **保护既有 URL 与 `nuqs` 状态**：文章固定链接 `/posts/[slug]`、登录回跳 `?next=...`、列表筛选 `/?q=...&page=2` 全部原封不动，分享链接不会因为阅读者的界面语言偏好不同而分裂成两套地址。
3. **编译期强类型优于 JSON 字符串拼装**：传统 i18n 库用 `t("articles.pageOf")` 字符串路径取值，拼错一个字母只有运行时才发现；直接用 TypeScript 对象推导类型 `type Messages = typeof zhMessages`，**日语词典漏翻任何一个字段或参数类型对不上，`pnpm typecheck` 当场报错拦截**。

### 语言初始化与切换全链路流程图

{% raw %}
```mermaid
flowchart LR
    Head["1. head 同步执行 localeInitScript
按 localStorage 预设 html lang (zh-CN / ja)
首帧激活正确的中/日汉字字形"] --> SSR["2. SSR 与客户端首帧 Hydration
统一按默认 zh 渲染文本
保证服务端与客户端 DOM 100% 一致"]
    SSR --> Mount["3. LanguageProvider useEffect 挂载
读取 dimo-locale 切换至用户偏好语言
监听 window.storage 实现多标签页秒级同步"]
    Mount --> Toggle["4. 点击右上角「中 / 日」按钮
更新 Context + 写入 localStorage
同步更新 document.documentElement.lang"]
```
{% endraw %}

> **为什么一定要同步改 `<html lang="ja">`？**
> 中日共用许多统一编码的汉字（CJK Han Unification），例如 `直`、`骨`、`曜`、`過`。当 `<html lang="zh-CN">` 切换为 `<html lang="ja">` 时，现代浏览器会自动把这些汉字切换为符合日本工业标准（JIS）的日文字形，同时让屏幕阅读器切换为日语发音引擎！

---

## 2. 核心模块一：类型安全词典与本地化纯函数（`src/lib/i18n.ts`）

我们将所有与 React 无关的语言归一化、安全存储读写、`<head>` 首帧脚本、日期/星期格式化与双语词典全部收敛在纯 TypeScript 模块 `src/lib/i18n.ts` 中，这样不仅结构清晰，还能在 Node 环境下直接跑离线单测。

核心架构与关键辅助函数如下（完整双语词典见仓库 `src/lib/i18n.ts`）：

{% raw %}
```ts
export type Locale = "zh" | "ja";

export const LOCALE_KEY = "dimo-locale";
export const DEFAULT_LOCALE: Locale = "zh";

export interface StorageReader {
  getItem(key: string): string | null;
}

export interface StorageWriter {
  setItem(key: string, value: string): void;
}

export function normalizeLocale(value: string | null | undefined): Locale {
  if (!value) return DEFAULT_LOCALE;
  const cleaned = value.trim().toLowerCase();
  if (cleaned === "ja" || cleaned.startsWith("ja-")) return "ja";
  return "zh";
}

export function toHtmlLang(locale: Locale): "zh-CN" | "ja" {
  return locale === "ja" ? "ja" : "zh-CN";
}

export function toIntlLocale(locale: Locale): "zh-CN" | "ja-JP" {
  return locale === "ja" ? "ja-JP" : "zh-CN";
}

export function readStoredLocale(storage?: StorageReader | null): Locale {
  try {
    const target = storage ?? (typeof localStorage !== "undefined" ? localStorage : null);
    if (!target) return DEFAULT_LOCALE;
    return normalizeLocale(target.getItem(LOCALE_KEY));
  } catch {
    return DEFAULT_LOCALE;
  }
}

export function writeStoredLocale(locale: Locale, storage?: StorageWriter | null): void {
  try {
    const target = storage ?? (typeof localStorage !== "undefined" ? localStorage : null);
    target?.setItem(LOCALE_KEY, locale);
  } catch {
    // 忽略隐私模式或受限存储异常
  }
}

// 首帧绘制前同步设置 <html lang>，仅含静态常量，零 XSS 风险
export const localeInitScript = `(()=>{let raw;try{raw=localStorage.getItem('${LOCALE_KEY}')}catch{}let lang=raw==='ja'?'ja':'zh-CN';document.documentElement.lang=lang})()`;

export function formatLocaleDate(iso: string, locale: Locale): string {
  const d = new Date(iso);
  if (Number.isNaN(d.getTime())) return iso;
  return d.toLocaleDateString(toIntlLocale(locale), {
    year: "numeric",
    month: "long",
    day: "numeric",
  });
}

const ZH_WEEKDAYS = ["周日", "周一", "周二", "周三", "周四", "周五", "周六"] as const;
const JA_WEEKDAYS = ["日曜", "月曜", "火曜", "水曜", "木曜", "金曜", "土曜"] as const;

export function formatLocaleWeekday(ymd: string, index: number, locale: Locale): string {
  if (index === 0) return locale === "ja" ? "今日" : "今天";
  if (index === 1) return locale === "ja" ? "明日" : "明天";
  const d = new Date(`${ymd}T00:00:00+08:00`);
  if (Number.isNaN(d.getTime())) return ymd;
  const table = locale === "ja" ? JA_WEEKDAYS : ZH_WEEKDAYS;
  return table[d.getDay()] ?? ymd;
}
```
{% endraw %}

### 词典的强类型约束与天气热门城市“零后端侵入”技巧

在定义词典时，先写完整的 `zhMessages`（包含带参函数，如 `pageOf: (page: number, totalPages: number) => ...`），然后令 `export type Messages = typeof zhMessages`，再用 `const jaMessages: Messages = { ... }` 约束日语翻译：

{% raw %}
```ts
// 天气页热门城市：按钮在日语下展示地道日文表记（深セン / 広州 / 武漢），
// 但点击发起查询时仍向后端传递原 query（深圳 / 广州 / 武汉），无需改动任何后端接口！
export const HOT_CITY_ITEMS: ReadonlyArray<{ query: string; zh: string; ja: string }> = [
  { query: "杭州", zh: "杭州", ja: "杭州" },
  { query: "北京", zh: "北京", ja: "北京" },
  { query: "上海", zh: "上海", ja: "上海" },
  { query: "深圳", zh: "深圳", ja: "深セン" },
  { query: "成都", zh: "成都", ja: "成都" },
  { query: "广州", zh: "广州", ja: "広州" },
  { query: "西安", zh: "西安", ja: "西安" },
  { query: "武汉", zh: "武汉", ja: "武漢" },
];
```
{% endraw %}

首页诗句也同样保留了水墨对仗感：
- 中文：**落笔成文， / 滴墨成光。**（`dimo · 记录技术与生活。`）
- 日语：**筆を執りて文と成し、 / 墨を滴らせて光と成す。**（`dimo · 技術と日々の記録。`）

---

## 3. 核心模块二：状态提供者与「中 / 日」切换按钮（`src/components/language-provider.tsx`）

`LanguageProvider` 的关键设计在于：**`useState` 初始值固定为 `DEFAULT_LOCALE ("zh")`**，等客户端 `useEffect` 挂载后再读取 `localStorage` 切换。这样无论用户在本地存了什么语言，Next.js 静态预渲染出的 HTML 与 React 首帧水合树永远一致，彻底杜绝 Hydration Mismatch 警告。

完整 `src/components/language-provider.tsx` 源码如下：

{% raw %}
```tsx
"use client";

import {
  createContext,
  useCallback,
  useContext,
  useEffect,
  useMemo,
  useState,
  type ReactNode,
} from "react";
import { Languages } from "lucide-react";
import {
  DEFAULT_LOCALE,
  LOCALE_KEY,
  getMessages,
  readStoredLocale,
  toHtmlLang,
  writeStoredLocale,
  type Locale,
  type Messages,
} from "@/lib/i18n";

type LanguageContextValue = {
  locale: Locale;
  t: Messages;
  setLocale: (next: Locale) => void;
  toggleLocale: () => void;
};

const LanguageContext = createContext<LanguageContextValue>({
  locale: DEFAULT_LOCALE,
  t: getMessages(DEFAULT_LOCALE),
  setLocale: () => {},
  toggleLocale: () => {},
});

export function LanguageProvider({ children }: { children: ReactNode }) {
  const [locale, setLocaleState] = useState<Locale>(DEFAULT_LOCALE);

  const applyLocale = useCallback((next: Locale, persist: boolean) => {
    setLocaleState(next);
    if (typeof document !== "undefined") {
      document.documentElement.lang = toHtmlLang(next);
      document.documentElement.dataset.locale = next;
    }
    if (persist) {
      writeStoredLocale(next);
    }
  }, []);

  useEffect(() => {
    applyLocale(readStoredLocale(), false);

    const onStorage = (event: StorageEvent) => {
      if (event.key === LOCALE_KEY || event.key === null) {
        applyLocale(readStoredLocale(), false);
      }
    };
    window.addEventListener("storage", onStorage);
    return () => window.removeEventListener("storage", onStorage);
  }, [applyLocale]);

  const setLocale = useCallback(
    (next: Locale) => applyLocale(next, true),
    [applyLocale],
  );

  const toggleLocale = useCallback(() => {
    setLocaleState((prev) => {
      const next: Locale = prev === "zh" ? "ja" : "zh";
      if (typeof document !== "undefined") {
        document.documentElement.lang = toHtmlLang(next);
        document.documentElement.dataset.locale = next;
      }
      writeStoredLocale(next);
      return next;
    });
  }, []);

  const value = useMemo<LanguageContextValue>(
    () => ({ locale, t: getMessages(locale), setLocale, toggleLocale }),
    [locale, setLocale, toggleLocale],
  );

  return (
    <LanguageContext.Provider value={value}>
      {children}
    </LanguageContext.Provider>
  );
}

export function useI18n(): LanguageContextValue {
  return useContext(LanguageContext);
}

export function LanguageToggle() {
  const { locale, t, toggleLocale } = useI18n();
  const isJa = locale === "ja";
  const label = isJa ? t.nav.switchToZh : t.nav.switchToJa;

  return (
    <button
      type="button"
      onClick={toggleLocale}
      aria-label={label}
      title={label}
      className="btn btn-ghost btn-sm h-9 min-h-9 shrink-0 gap-1 rounded-full px-2.5 font-normal text-base-content transition-all duration-300 ease-out hover:bg-white/50 hover:text-primary group-data-[theme=dimo-dark]/theme:hover:bg-base-100/50"
    >
      <Languages size={15} className="opacity-75" aria-hidden="true" />
      <span className="inline-flex items-center gap-0.5 font-mono text-xs tracking-tight">
        <span className={!isJa ? "font-semibold text-primary" : "text-muted"}>中</span>
        <span className="text-muted/50" aria-hidden="true">/</span>
        <span className={isJa ? "font-semibold text-primary" : "text-muted"}>日</span>
      </span>
    </button>
  );
}
```
{% endraw %}

随后在 `src/app/layout.tsx` 中注入 `localeInitScript` 并用 `<LanguageProvider>` 包裹 `<SessionProvider>`，全站所有客户端组件即可随时调用 `const { locale, t } = useI18n()`。

---

## 4. 实战中最容易踩坑的 3 个 UI 工程细节

### 细节 1：放在主题按钮旁时，如何防止移动端绝对定位重叠？

查看原来的 `ThemeToggle` 样式会发现，为了让移动端顶部第一行左对齐“滴墨 dimo”Logo、右对齐主题按钮，原本在单个 `ThemeToggle` 按钮上写了 `max-md:absolute max-md:top-[22px] max-md:right-[22px]`（以及向下滚动收缩成毛玻璃悬浮胶囊时的 `max-md:group-data-[scrolled]/header:top-2`）。

如果直接把 `<LanguageToggle />` 塞在 `<ThemeToggle />` 前面而不改定位，移动端就会出现“主题按钮飘在右上角、语言按钮掉在第二行菜单末尾”或者两个按钮叠在同一个坐标上的尴尬情况。

**解法**：去掉 `ThemeToggle` 自身的 `max-md:absolute`，在 `Header`（`src/components/full-blog.tsx`）里用一个紧凑的 `inline-flex` 工具组容器同时包裹两个按钮，统一接管响应式定位与滚动胶囊过渡：

{% raw %}
```tsx
<div className="inline-flex items-center gap-0.5 transition-all duration-300 ease-out max-md:absolute max-md:top-[22px] max-md:right-[18px] max-md:group-data-[scrolled]/header:top-2 max-md:group-data-[scrolled]/header:right-2.5 md:gap-1">
  <LanguageToggle />
  <ThemeToggle />
</div>
```
{% endraw %}

这样无论在桌面宽屏、手机竖屏还是向下滚动后的悬浮胶囊态，「中/日」切换按钮与「深/浅」主题按钮始终并排对齐在右上角。

### 细节 2：Tiptap 富文本编辑器切换语言时，如何刷新空白占位符而不丢光标？

在 `src/components/markdown-composer.tsx` 中，Tiptap 的 `Placeholder` 扩展是在编辑器初始化时注册的。如果因为语言变化就把 `useEditor` 销毁重建，作者正在写的半篇文章光标位置和 Undo 撤销栈都会瞬间丢失！

**解法**：用 `placeholderRef` 保存当前语言的占位文案，向 `Placeholder.configure` 传入**动态取值函数** `placeholder: () => placeholderRef.current`，并在语言切换时只派发一次空事务 `editor.view.dispatch(editor.state.tr)` 触发装饰层重绘：

{% raw %}
```tsx
const placeholderRef = useRef(t.composer.placeholder);
placeholderRef.current = t.composer.placeholder;

const extensions = useMemo(
  () => [
    // ...其余扩展保持稳定引用，不随语言重建
    Placeholder.configure({ placeholder: () => placeholderRef.current }),
    MarkdownExtension.configure({ markedOptions: { gfm: true } }),
  ],
  [],
);

useEffect(() => {
  if (!editor || editor.isDestroyed) return;
  editor.setOptions({
    editorProps: {
      attributes: {
        "aria-label": t.composer.editorAria,
        class: "min-h-[500px] px-5 py-7 outline-none sm:px-9 sm:py-9 lg:px-14 lg:py-12",
      },
    },
  });
  editor.view.dispatch(editor.state.tr);
}, [editor, t.composer.editorAria, t.composer.placeholder]);
```
{% endraw %}

### 细节 3：如何在 Server Component 页面保留 `metadata` 的同时接入双语？

在 Next.js App Router 中，`src/app/about/page.tsx` 导出了静态 `export const metadata = { title: "关于滴墨" }`，而加了 `"use client"` 的文件不允许导出 `metadata`。

**解法**：保持 `src/app/about/page.tsx` 为极简 Server Component 负责导出 `metadata`，把正文 UI 抽进客户端组件 `src/components/about-content.tsx` 调用 `useI18n()`，职责干净分离，`next build` 静态预渲染一次通过。

---

## 5. 离线单元测试与本地验收清单

### 5.1 自动化单元测试（`src/lib/i18n.test.ts`）

我们在 `src/lib/i18n.test.ts` 中新增了 4 组零浏览器依赖的单元测试，并接入 `pnpm test:weather` 与 `pnpm test:api`：

1. 验证 `normalizeLocale` 与 `toHtmlLang` 对大小写、`ja-JP`、空值及未知语种的安全回退；
2. 验证 `readStoredLocale` / `writeStoredLocale` 在正常存储与 `QuotaExceeded` 异常存储下的容错能力；
3. 验证 `formatLocaleWeekday` 与 `formatLocaleDate` 在 `zh` / `ja` 下的输出（`今天/明天/周日` ↔ `今日/明日/日曜`）；
4. 递归比对 `MESSAGES.zh` 与 `MESSAGES.ja` 的所有分组键名与动态插值输出，确保双语词典永久对齐。

运行验证命令：

{% raw %}
```powershell
pnpm typecheck
pnpm test:weather
pnpm build
```
{% endraw %}

### 5.2 浏览器 5 步手工验收

1. 启动服务打开首页，确认右上角主题切换月亮/太阳图标左侧出现 **`中 / 日`** 胶囊按钮；
2. 点击切换为 **`日`**，观察导航栏（`記事 / アーカイブ / 天気 / 概要`）、首页诗句（`筆を執りて文と成し、墨を滴らせて光と成す。`）、搜索框与文章卡片日期立即无刷新切换为日语；
3. 打开 F12 检查根节点 `<html>`，确认 `lang="ja"` 且 `data-locale="ja"` 已同步更新，刷新页面后日语偏好保持不变；
4. 同时打开两个浏览器标签页（例如首页和 `/weather` 天气页），在其中一个标签页点击 `中 / 日`，观察另一个标签页无需刷新即自动同步切换语言；
5. 进入后台写文章页 `/admin/new`，在编辑器空白状态下点击 `中 / 日`，确认占位提示与工具栏悬浮说明即时切换，输入文字后再切换语言确认正文与光标位置毫发无损。
