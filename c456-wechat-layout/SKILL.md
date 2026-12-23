---
name: c456-wechat-layout
category: c456
tags: [c456, wechat, 公众号, layout, typography, darkmode, typography]
description: "公众号图文排版：按标题层级、重点分级、深色模式与按段落配图规则排版并自检；当用户要排版公众号文章，或要解决难读、层级乱与配图问题时使用。"
version: 1.1.1
related_skills:
  - c456-wechat-publish
  - c456-wechat-cover
  - c456-video
---

# 公众号图文排版

把一篇写好稿子的文章排成手机上读得下去的图文。只管**层级、节奏、配图、交付**；c456 品牌组件（导读块/CTA/署名）另见 c456 profile 里的 `c456-wechat-publish`。

## When to Use

要把文章发公众号、或用户抱怨“读起来很困难/没有层级/字太小”时。做配图动效见 `c456-video`。

## 一、先定层级，再填内容

排版难读的根因不是缺样式，是**所有文字一样大、一样重、一样间距**。动笔前把这四层定死，全文只允许用这四层。HTML 模板见 [`references/layout-components.md`](references/layout-components.md)。

| 层级 | 规格 | 要点 |
|---|---|---|
| 一级标题（章节） | 橙底序号块 26×26 + 20px/700 + 1px 浅灰线，上方 margin 44px | 每章一个，编号两位；全文唯一用色块的地方 |
| 二级标题（小节） | 左侧 3px 橙条 + 17px/600，上方 margin 28px | 用 `<section>` 模拟，不用 `<h3>` |
| 正文 | 16px / 行高 1.9 / 段间 18px | 一节最后一段 margin 归 0 |
| 重点 | 三档：判断句黑粗 / 术语橙粗 / 荧光笔（见下） | 三档混用才有节奏，全篇一种等于没强调 |

### 重点三档

| 档 | 样式 | 用在哪 |
|---|---|---|
| 判断句 | `<strong style="font-weight:600;color:#18181B;">` | 全文论点、结论句 |
| 关键概念 | `<strong style="font-weight:600;color:#fa9704;">` | 术语、反常识点，一节最多 2 处 |
| 荧光笔 | `<span style="background:linear-gradient(transparent 58%, rgba(250,151,4,0.38) 58%);">` | 金句、要读者记住的短语 |

**荧光笔颜色必须用 rgba 半透明**（`rgba(250,151,4,0.38)`）：浅色底透出浅橙、深色底透出暗橙；写死 `#ffe9c6` 在深色模式下会变成浅橙块，字就糊了。

### 金句块 / 结尾块

- **金句块**：上下两条细线夹住的居中大字，一节最多一次。
- **结尾块**：浅底 + 三行（「写在最后」+ 两行金句 + 橙色收尾）。

模板见 [`references/layout-components.md`](references/layout-components.md)。

## 二、配图：按段落配，不做横滑图集

- 图跟着段落走，读完一段看一张；**不要做左右滑动图集**（手机上滑不动、看不全）。
- 宽度 **82%** 居中：3:4 图占满 100% 会占掉一屏多；一张图只配一段，图注写“这张图在讲什么”不写“图 1”。
- 图放在**它解释的那段之后**，不是章节开头。
- 配图一律 **3:4**（1080×1440 或 810×1080）：横屏 1920 在正文里只缩 0.35 倍，48px 说明字变 17px 全糊；3:4 是 0.63 倍，显示 30px。

## 三、图床：c456 素材库不能直接给公众号用

实测（2026-11）：`asset upload` 会把 JPG/PNG 转成 `image/webp`。微信能显示 WebP 外链，但 `previewUrl` 带时间戳会过期，文章发出去后图片会成片失效。

- 当前最稳路径：**本地 `01-xx.jpg / 02-xx.jpg` 顺序命名 → 后台逐张上传素材库 → 插到对应段落**。
- 要自动化需另接真图床（七牛 / 阿里 OSS / Cloudflare R2），或等 c456 提供稳定链接。
- 细节见 [`references/checklist-and-workflow.md`](references/checklist-and-workflow.md)。

## 四、深色模式：背景和正文颜色都交还微信

深色模式看不见，不是“暗色文字要改成亮色”，而是**根本不该写死颜色**。

- 正文 `<p>`、一级/二级标题、判断句加粗：**不写 `color`**（微信自动反色）。
- 正文根容器：**不写 `background`**（写死白底配自动反色文字 = 白底白字）。
- 强调色保留 `color:#fa9704`。
- 有底色的块（导读/结尾）：底色改**半透明** `rgba(128,128,128,0.10)` / `rgba(250,151,4,0.07)`，块内文字也不写色。
- 预览页必须带**深色预览开关**（`body.dark #js_content { background:#1b1b1b; color:#e8e8e8 }`），交付前切一遍。

## 五、交付格式

- 只保留 inline style：公众号编辑器会剥离 `<style>` 和 class。
- 一律用 `<section>`，不用 `<div>`；小标题也不用 `<h2>/<h3>`。
- 正文**不含 H1**：标题在编辑器单独填。
- 交完整 HTML 预览页（含工具栏 + 一键复制），不要只给正文片段。

## 六、定稿参数表（直接照抄，不要再试错）

| 项 | 值 |
|---|---|
| 一级标题 | 橙底序号块 26×26 + 20px/700 + 1px 浅灰线，上方 margin 44px |
| 二级标题 | 左边 3px 橙条 + 17px/600 |
| 正文 | 16px / 行高 1.9 / 段间 18px / **不写 color** |
| 重点一（判断句） | `<strong style="font-weight:600">` |
| 重点二（术语） | `<strong style="color:#fa9704;font-weight:600">` |
| 重点三（荧光笔） | `linear-gradient(transparent 58%, rgba(250,151,4,0.38) 58%)` |
| 导读块 / 结尾块 | 底色 `rgba(128,128,128,0.10)` / `rgba(250,151,4,0.07)`，文字不写色 |
| 配图 | 3:4、宽 82%、图注 12px 灰、放在它解释的段落**之后** |
| 正文根容器 | 不写 background、不写 color |

## 七、交付前自检（每篇都跑）

```bash
grep -o 'color:#[0-9A-Fa-f]*' article.html | sort | uniq -c | sort -rn
grep -c 'background:#' article.html      # 应为 0，有底块全部用 rgba(
grep -c 'linear-gradient' article.html   # 有就要确认里面是 rgba(...) 不是实色
```

1. 正文段落不该有写死 color，只允许橙色强调/图注灰/橙底白字。
2. 有底块全部用 `rgba(`，高亮渐变里是 rgba 不是实色。
3. 预览页切**深色预览**：文字、高亮、导读块、结尾块都看得见。
4. 粘到公众号后无 `darkmode-no-gradient` 警告。
5. 配图接在它解释的那段之后，编号 01…N 按顺序。

## 八、发布流程（封面、排版、配图串起来）

```
1. 排版正文（本技能）
2. 出封面 → 用 c456-wechat-cover（风格自动匹配文章主题；命中多个或零个才问用户）
3. 配图 → 从视频按屏抽帧，按 01…N 命名，插到它解释的段落之后
4. 上传公众号 → 后台逐张传图，粘贴正文，填标题摘要
5. 验收 → 深色模式切一遍，看有无 darkmode 警告
```

封面和正文必须共用一套配色（米底 #F6F3ED / 墨 #1A1A1A / 橙 #FA9704），封面是同一栏目的门面，不能与正文视觉脱节。

## 九、技能职责划分（别串错）

| 要做什么 | 用哪个 |
|---|---|
| 写视频、分镜、音乐、渲 MP4 | `c456-video` |
| MP4 转 GIF、手写 SVG 小动图 | `c456-gif` |
| **出公众号封面** | **`c456-wechat-cover`** |
| 公众号排版、深色模式、配图、交付 | 本技能 |

## 参考文件（按需读取）

| 需要什么 | 读取 |
|---|---|
| 四层 HTML 模板、重点三档、金句块/结尾块、配图 HTML、深色模式规则表与自检命令 | [`references/layout-components.md`](references/layout-components.md) |
| 图床说明、交付格式、常见陷阱表、交付前自检、发布流程、职责划分 | [`references/checklist-and-workflow.md`](references/checklist-and-workflow.md) |
