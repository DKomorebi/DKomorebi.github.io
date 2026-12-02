---
layout: post
title: NextBlog 全站样式重构：从 1193 行手写 globals.css 迁移到 Tailwind CSS v4
date: 2026-12-02 14:15:00 +0800
categories:
- 实习项目
category_path: 开发/实习项目/博客系统/第三方API天气页面
description: 记录如何将 NextBlog 全站 1193 行传统手写全局 CSS 彻底重构为 Tailwind CSS v4 + DaisyUI 原子类架构，详解 @theme 令牌、深浅双主题、动画与响应式迁移技巧。
keywords: Tailwind CSS v4, DaisyUI, CSS 重构, Next.js, 宣纸墨青, 深浅主题, NextBlog
cover: null
mermaid: false
sequence: false
flow: false
mathjax: false
mindmap: false
mindmap2: false
---

随着 NextBlog 陆续新增了文章阅读、评论、注册验证、管理后台和[和风天气页面]({% post_url 2026-12-02-nextblog-weather-02-frontend-ui %})，`src/app/globals.css` 逐渐膨胀到了 **1,193 行**。项目本来已经安装了 Tailwind CSS v4 和 DaisyUI v5，却同时在维护一大份传统手写全局样式表，带来了典型的工程痛点：

- 改一个组件样式要先在组件和 `globals.css` 之间来回跳转；
- 多个媒体查询 `@media (max-width: 700px)` 散落在文件不同位置，容易相互覆盖；
- 删除或重构某个区块时，根本不敢轻易删除 `globals.css` 里的旧类名。

本次重构（`NextBlog` 提交 `6c8938c`）将全站所有页面与组件彻底迁移到 **Tailwind CSS v4 原子类**，把 `src/app/globals.css` 从 **1,193 行精简至 235 行**（全站 7 个文件共净删 **768 行**冗余代码），同时 100% 保留了原有的宣纸与墨青视觉、深浅主题圆形扩散切换和移动端适配。

## 1. 第一性原理：重构时什么该删，什么必须留在 `globals.css`？

很多同学用 Tailwind 重构时会陷入两个极端：要么把一切都塞进 `@apply`（换汤不换药），要么试图连 `@keyframes` 都硬写进 JS。正确的工程边界非常清晰：

### 全部删除并迁移进组件 JSX 的部分（约 950 行）

- 页面级容器与导航（`.site-header`、`.header-inner`、`.site-main`、`.site-footer`、`.nav-item`）
- 首页 Hero 布局与动效类（`.home-hero`、`.hero-line`、`.hero-read`）
- 列表、卡片、分页、登录表单与编辑器布局（`.article-list`、`.article-card`、`.auth`、`.editor-columns`）
- 天气页面全部手写类（`.weather-*` 共约 400 行）

### 必须保留在 `globals.css` 的 4 类最小基座（约 235 行）

1. **DaisyUI 双主题定义**：`fieldnotes`（浅色宣纸）与 `fieldnotes-dark`（深色夜墨），提供 `bg-base-100`、`bg-base-200`、`border-base-300`、`text-primary` 等全站语义色。
2. **Tailwind CSS v4 `@theme` 令牌注册**：把自定义的字体、卡片底色、柔和灰字和入场动画注册为原生 Tailwind 工具类。
3. **`@layer base` 基础标签默认样式 + View Transition 伪元素**：如 `body` 字体、`a:not(.btn):hover` 下划线、`:focus-visible` 无障碍焦点框、`::view-transition-new(root)` 主题切换伪元素与 `prefers-reduced-motion` 兜底。
4. **`@layer components` 下的 `.markdown` 排版与 `.hljs-*` 代码高亮**：因为 `react-markdown` 动态渲染出的裸标签（`h2`、`p`、`blockquote`、`table`、`pre`）无法逐个手写 `className`，放在 `@layer components` 中既整洁又不抢占 Tailwind 工具类优先级。

## 2. 核心基座：`globals.css` 的 Tailwind v4 `@theme` 写法

在 Tailwind CSS v4 中，不再需要笨重的 `tailwind.config.js`，直接在 CSS 中用 `@theme` 就能把 CSS 变量变成标准原子类：

{% raw %}
```css
:root {
  --surface: #ffffff;
  --muted: #64716a;
}

[data-theme="fieldnotes-dark"] {
  --surface: #192423;
  --muted: #a7bab0;
}

@theme {
  --font-sans: Arial, "Microsoft YaHei", sans-serif;
  --font-serif: "Noto Serif SC", "Songti SC", "STSong", serif;
  --font-mono: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  --color-surface: var(--surface);
  --color-muted: var(--muted);
  --animate-hero-reveal: hero-reveal 1.1s cubic-bezier(0.2, 0.7, 0.25, 1) both;
}
```
{% endraw %}

注册完成后，全站任何组件都可以直接写：

- `bg-surface`：浅色自动纯白 `#ffffff`，深色自动墨绿 `#192423`；
- `text-muted`：浅色 `#64716a`，深色 `#a7bab0`；
- `font-serif`：自动切换宣纸衬线字体；
- `animate-hero-reveal`：直接复用首页逐行上浮入场动画。

## 3. 5 个典型场景的迁移对照

### 场景一：首页 `HomeHero` 的伪元素光晕与延时入场

过去需要在 `globals.css` 里写 `.home-hero:before` 和 `.hero-line:nth-child(2) > span`。现在直接写在 `src/components/home-hero.tsx`：

{% raw %}
```tsx
<section
  className="hero relative isolate min-h-[460px] place-items-center justify-items-start pt-[60px] pb-16 before:pointer-events-none before:absolute before:-top-[70px] before:-left-[160px] before:-z-10 before:h-[440px] before:w-[min(640px,95vw)] before:bg-[radial-gradient(ellipse,#2f70680b,transparent_68%)] before:content-[''] md:min-h-[570px] md:pt-16 md:pb-24"
  aria-labelledby="home-title"
>
  <div className="hero-content block max-w-none p-0 text-left">
    <h1
      id="home-title"
      className="m-0 text-[clamp(42px,10vw,58px)] leading-[1.35] font-medium tracking-[0.035em] md:text-[clamp(42px,5.6vw,76px)]"
    >
      <span className="block overflow-hidden pb-[0.08em]">
        <span className="block animate-hero-reveal">落笔成文，</span>
      </span>
      <span className="block overflow-hidden pb-[0.08em]">
        <span className="block animate-hero-reveal [animation-delay:160ms]">
          拾页<span className="text-primary">成光。</span>
        </span>
      </span>
    </h1>
  </div>
</section>
```
{% endraw %}

### 场景二：文章卡片悬浮动效与响应式网格

在 `src/components/full-blog.tsx` 中，一行容器类名替代了原来的 `.article-list`、`.archive-list` 和媒体查询：

{% raw %}
```tsx
<div className={archive ? "grid gap-[18px]" : "grid grid-cols-1 gap-6 md:grid-cols-2"}>
  {items.map((a) => (
    <article
      key={a.id}
      className="card gap-0 rounded-[var(--radius-box)] border border-base-300 bg-surface p-6 shadow-none transition-[border-color,transform,box-shadow] duration-200 hover:-translate-y-[3px] hover:border-primary hover:shadow-[0_12px_32px_#00000008] md:p-7"
    >
      ...
    </article>
  ))}
</div>
```
{% endraw %}

### 场景三：天气页面的复杂布局（零手写 CSS）

在 `src/components/weather-page.tsx` 中，400 行 `.weather-*` 全部消失，复杂排版均用标准 Tailwind 网格表达：

- **6 项自适应指标网格**：`grid grid-cols-[repeat(auto-fit,minmax(150px,1fr))] gap-3.5`
- **未来逐小时横向滚动条**：`grid auto-cols-[minmax(92px,1fr)] grid-flow-col gap-2.5 overflow-x-auto pb-1.5`
- **未来 7 日桌面四列 / 移动两列自适应行**：
  `grid grid-cols-2 items-center gap-2.5 px-[18px] py-3.5 md:grid-cols-[96px_minmax(120px,1.2fr)_minmax(130px,1fr)_minmax(170px,1.4fr)] md:gap-3.5`
- **主天气卡宣纸微光背景**：
  `bg-base-200 bg-[radial-gradient(circle_at_90%_10%,color-mix(in_srgb,var(--color-primary)_12%,transparent),transparent_48%)]`

### 场景四：重复原子类的 KISS 复用方式

对于同一个组件里重复出现 4~6 次的样式（如导航链接、输入框 label、热门城市胶囊按钮），**不要为了省事退回全局 `@apply`**，直接在组件顶部抽成简短的 TypeScript 常量或纯函数即可：

{% raw %}
```ts
const navLinkClass =
  "inline-flex items-center gap-[5px] text-muted md:gap-2 [&_svg]:opacity-75";

const chipClass = (active: boolean) =>
  `cursor-pointer rounded-full border px-3.5 py-1.5 text-[13px] transition-colors ${
    active
      ? "border-primary bg-primary text-primary-content"
      : "border-base-300 bg-base-100 text-base-content hover:border-primary hover:text-primary"
  }`;
```
{% endraw %}

既保持样式与组件共置（删除组件时样式自然跟着消失），又避免在 JSX 中反复粘贴长串类名。

### 场景五：避免 `a:hover` 给按钮加上下划线

在 `@layer base` 中把全局链接悬浮规则写成：

{% raw %}
```css
a:not(.btn):hover {
  text-decoration: underline;
}
```
{% endraw %}

这样正文与导航里的普通文字链接悬浮时仍有清晰下划线反馈，而 `<Link className="btn btn-primary">` 这类按钮链接不会意外冒出下划线。

## 4. 全站重构验收清单

重构完成后，建议执行以下 3 项自动化检查确认无死类名与构建回归：

{% raw %}
```powershell
# 1. 检索确认 src/ 下不再引用已删除的旧自定义类名
Select-String -Path "src\**\*.tsx" -Pattern '\b(weather-[a-z-]+|home-hero|article-card|list-toolbar|site-header|editor-columns)\b'

# 2. 类型检查 + 天气接口单元测试 + Next.js 生产构建
pnpm typecheck
pnpm test:weather
pnpm build
```
{% endraw %}

启动 `pnpm dev` 后，依次切换**浅色（宣纸）/ 深色（夜墨）主题**并缩放浏览器宽度至移动端，抽查 `/`、`/archive`、`/weather`、`/about`、`/login`、`/register` 和文章详情页即可完成视觉验收。
