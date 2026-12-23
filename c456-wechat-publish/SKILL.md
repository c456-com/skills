---
name: c456-wechat-publish
description: "公众号 HTML：把 C456 信号/指南转成可粘贴到公众号后台的 inline-style HTML（纯白底、暖橙点缀）；当用户要把 C456 内容排成公众号文章或套用品牌组件时使用。"
version: 2.4.1
related_skills:
  - c456-write
  - c456-publish
---

# c456 公众号发布模板

> **Voice 层**: 声线以 `c456-write` 正文为准（`c456-voice-journalist` 未安装、上游也无，不强制）
> **Visual 层**: 本技能（公众号 HTML 排版）
>
> 先确定文章内容与调性，再用本技能的组件排版。公众号编辑器只保留 inline style，所有样式必须写在 `style=""` 内。

## c456 视觉风格

取自 c456.com 的 CSS 变量与 logo SVG：

| 元素 | 色值 | 用途 |
|------|------|------|
| **品牌色** | `#fa9704`（暖橙） | **唯一的品牌色**——标记、强调、左侧条、上框线 |
| **正文** | `#333333` | 正文文字 |
| **浅灰边框** | `#e5e7eb` | 分隔线、表格边框 |
| **辅文** | `#666666` / `#555555` | 图注、次要信息、导读文字 |
| **深色标题** | `#18181B` | 小标题字色 |
| **字体** | `-apple-system, "PingFang SC", "Microsoft YaHei", sans-serif` | 系统原生字体 |
| **行高** | `1.75` | 宽松排版 |

c456 的视觉设计是**极度克制的单色系 + 唯一的暖橙点缀**。公众号排版应延续这一气质。

## 布局原则

1. **纯白底，无背景**：正文所有内容区块不设 `background` 属性。视觉区分靠**间距**和**橙色装饰线**（左侧条、上框线）。`background:` 只用于导读/引用块的灰底 `#fafafa` 和代码块深底 `#18181B`。
2. **无左右 padding**：正文区块不设左右 padding，文字从页面左侧开始。只有带橙色左边条的元素设 `padding-left:10px`（导读）或 `14px`（小标题）。
3. **间距用 margin，段落自身无底部 padding**：区块之间的间距用 `margin-bottom:24px`。段落自身不设底部的 `padding`。
4. **有框无框搭配**：导读/引用块用 `border-left:4px solid #fa9704` + `background:#fafafa`；小标题用 `border-left:3px solid #fa9704` 无灰底；总结用 `border-top:3px solid #fa9704` 无灰底。
5. **正文不含标题**：公众号标题在编辑器中单独填写，正文 `<section id="js_content">` 内**不要**包含 `<h1>`。
6. **内容不精简**：公众号 HTML 应包含文章的**完整正文内容**，不得删减段落或压缩案例细节。
7. **零嵌套**：直接用 `<section>`、`<p>`、`<blockquote>`、`<hr>`、`<table>`，不用多层 `section > section > section`。

## 版式组件（直接复制）

完整 HTML 片段见 [`references/component-library.md`](references/component-library.md)：

| 组件 | 用途 / 要点 |
|---|---|
| 导读块 | 灰底 + 左侧橙条，`border-radius:7px` |
| 正文段落组 | 同一章节标题 + 段落共享一个 `<section>`；段间 `margin:0 0 14px`，最后一段 margin 归 0 |
| 小标题 | `<section>` 模拟（不用 `h3`）：左侧 3px 橙条 + 17px/600 |
| 引用块 | `<blockquote>` 灰底 + 左侧橙条 |
| 对比表 | flex 行 + 父级 `gap:1px` + `#e5e7eb` 做列分隔线 |
| 总结框 | 上方 3px 橙线，无灰底 |
| 图片 | 居中 + 8px 圆角；发布前替换为公众号素材库 URL |
| 代码块 | 深底 `#18181B` + 等宽字体 `pre-wrap` |
| 分隔线 | 1px 浅灰 `<hr>` |
| 文末署名（必带） | 品牌实体：`本文由「策思路 C456」（c456.com）团队撰稿。`（命名规则见 `c456-sync` §1.6） |
| 来源标注 + CTA | 底部「阅读原文」必须是暖橙按钮（橙底白字圆角），不可用 13px 灰色小字 |

## 交付硬要求

- **交完整 HTML 文档**（含预览壳 `<style>` + toolbar + 一键复制脚本），不要只输出 `#js_content` 片段；骨架模板见 `references/shell-template.html`。
- 正文**不含 H1**；一律用 `<section>`，不用 `<div>`，小标题不用 `<h2>/<h3>`。
- 纯白底、无左右 padding、段落无底部 padding、间距用 margin；`background` 只用于导读/引用块 `#fafafa` 与代码块 `#18181B`。
- 每篇必带**文末署名**；底部 CTA 用暖橙按钮样式。
- 保留**完整正文内容**，不得删减段落或案例细节。

## 文章类型与工作流

- **打法类 → 公众号深度**：导读 → 章节小标题 + 段落 → 总结框 → 分隔线 → 来源标注 → 文末署名。
- **信号类 → 公众号快讯**：导读 → 正文段落组 → 关键数据/对比表 → 价值判断（上橙线）→ 分隔线 + 来源标注 → 文末署名。
- **双平台发布**：`c456-write` 撰写 → `c456-publish` 发 c456.com → 本技能生成公众号 HTML（去 h1、重排纯白版式）→ 复制到公众号后台发布。
- 从 c456 markdown 到公众号 HTML 的**转换规则表**、完整模板与**常见陷阱表**见 [`references/workflow-and-pitfalls.md`](references/workflow-and-pitfalls.md)。

## 参考文件（按需读取）

| 需要什么 | 读取 |
|---|---|
| 全套版式组件 HTML 代码（导读/段落组/小标题/引用/对比表/总结/图片/代码块/署名/CTA） | [`references/component-library.md`](references/component-library.md) |
| 可预览 + 一键复制的基础 HTML 骨架 | [`references/shell-template.html`](references/shell-template.html) |
| 文章类型模板、双平台工作流、markdown 转换规则、常见陷阱表、来源 | [`references/workflow-and-pitfalls.md`](references/workflow-and-pitfalls.md) |
