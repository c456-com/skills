---
name: c456-gif
category: c456
tags: [c456, gif, ffmpeg, animation, wechat, short-video]
description: "GIF 动图制作：把视频转成公众号可用的 GIF（≤300 帧）或手写 SVG 小动图；当用户要做公众号配图动效、视频转 GIF 时使用。讲解短视频用 c456-video。"
version: 1.1.1
related_skills:
  - c456-video
  - c456-wechat-layout
---

# GIF 动图制作

> **路径说明**：主路径是「HyperFrames 出 MP4 → ffmpeg 转 GIF」，视频侧的做法见 `c456-video`。本技能下半部分「手写 SVG 逐帧」是**备用方案**，只在没装 HyperFrames、或只要三五秒小动图时用。
>
> **公众号硬限制：GIF ≤ 300 帧。** 30s@10fps 恰好 300；超了只能降帧率或压叙事，不能硬生生截断。另外公众号上传 GIF 经常失败，稳妥做法是改成静态图按段落配（见 `c456-wechat-layout`）。

## 先选路线（动手前按这个判断）

| 需求 | 走哪条 |
|---|---|
| 一张示意图/流程/数据动起来，公众号配图，几秒循环 | 路线 A/B（本技能）—— 直出 GIF，一版 200KB 级 |
| 讲一个概念/一篇文章的科普短片 | **`c456-video` 技能** —— HyperFrames 出 MP4，再转 GIF |
| 宣传片质感：多镜头、转场、音轨字幕 | `hyperframes` 技能渲完再转 GIF |

判据：**要一张会动的图 → 本技能；要一段能看的片子 → `c456-video`。** 微信只吃 GIF/PNG/JPG，不吃 MP4。

## 视频转 GIF（公众号参数）

```bash
ffmpeg -i in.mp4 -vf "fps=10,scale=810:-1:flags=lanczos,split[a][b];\
  [a]palettegen=max_colors=160:stats_mode=diff[p];\
  [b]paletteuse=dither=sierra2_4a:diff_mode=rectangle" -loop 0 out.gif
ffprobe -v error -show_entries stream=width,height,nb_frames -of csv=p=0 out.gif
```

- 宽度取 **810**（3:4 源）而不是 720：公众号正文 677px，810 留一点余量，不糊
- 帧率 **10fps** + 时长 ≤30s = ≤300 帧
- 颜色 **160**、`diff_mode=rectangle` 只重绘变化区域，体积能砍一半

## 三条路线（默认顺序）

| 路线 | 做法 | 何时用 |
|---|---|---|
| **A HTML 逐帧渲染（默认）** | 写 `index.html`，动画状态由纯函数 `window.render(t)` 控制；用 `scripts/grab.js` 逐帧截图；两遍调色板编码 | 视觉质量要求最高，确定性、可重跑 |
| **B Pillow 直接画帧** | 纯几何/文字动画、逐像素控制；字体用 Noto Sans SC | 图表增长、数字滚动、进度类 |
| **C 视频/素材转 GIF** | ffmpeg 转码，或来自 `c456-video` / `hyperframes` 的 MP4 | 已有成片或网络 GIF |

```bash
# 路线 A：node scripts/grab.js <input.html> <outDir> [durationSec=4] [fps=15] [width=750] [height=420]
node scripts/grab.js 01-kitchen.html frames1 4 15
```

路线细节、编码命令、工具依赖见 [`references/encoding-and-delivery.md`](references/encoding-and-delivery.md)。

## 公众号尺寸与体积红线

- **画幅 3:4**（810×1080 或 1080×1440）；选 3:4 是为可读性（1080 宽缩 0.63 倍，48px 说明字显示 30px；1920 宽只缩 0.35 倍，显示 17px 全糊）。
- 3:4 字号下限（按 1080 宽）：主词 150–170px / 说明 46–50px / 字幕 38–42px；说明文字每行 8–14 个汉字。
- **GIF ≤300 帧**：30s×10fps 卡顶格；长内容压节奏而不是降帧率。转完必须 `ffprobe` 验帧数。
- 宽 720–1080；帧率 10–12fps；色数 160-192（更小降到 128 + `dither=bayer:bayer_scale=3`）。
- **体积 ≤5MB 稳妥，微信硬上限 10MB**；超限依次降分辨率 → 帧率 → 色数 → 时长。
- **GIF 传不上去就降级成静态图**：从成品视频按屏抽帧（`ffmpeg -ss <屏中段> -i out.mp4 -vframes 1 -q:v 3`），按 `01-` `02-` 顺序命名，插在它解释的段落之后（宽度 82%），**不做左右滑动图集**。
- 公众号配图交付：先文章后动画；正文留位点 `［动画 N：主题一句话］`；文末附动画设计稿（时长/尺寸/分镜顺序/配色/收尾字）。文章本体排版见 `c456-wechat-layout`。

## 备用：手写 SVG 逐帧短片（不合规判据先看）

**判据：静态元素淡入、图标变个色、整体挪一下 —— 不合格。** 要当短视频做：15–25 秒、10–12fps、≤300 帧、纯 SVG 矢量（禁 emoji/位图）、场景从空地搭起来 → 角色入场 → 道具飞入落位 → 动作 → 收尾。

- 两种范式：分镜式（「一间后厨」）与流程型（一个传送物走完全程，每站变形；参考 `templates/pipeline-svg.html`）。
- 六条纪律：每个物件出场方式不同 / 有物理感 squash 与回弹 / 先建主体再放东西 / 落位后要“活起来” / 文字后置 / 缓动用 outC、outBack、inOut、sin。
- 完整分镜模板、实现骨架、四个坑、验证方法与两个参考实现见 [`references/svg-short-film.md`](references/svg-short-film.md)。
  - `templates/short-film-svg.html` — 20 秒「一间后厨」完整可跑代码。
  - `templates/bbox-inspect.js` — `getBBox()+getCTM()` 逐时间点几何校验脚本（先跑几何再渲染全片）。

## 字体（硬性）

**只能用开源字体：Noto Sans SC（思源黑体，SIL OFL）。** PingFang SC / Songti SC 是苹果专有字体，不能用于对外物料。

- HTML 路线：`npm pack @fontsource-variable/noto-sans-sc`，把 woff2 拷进项目，`@font-face` 指向本地文件（完整做法见 `c456-video`「字体必须是开源字体」）。
- Pillow 路线：用 Noto Sans SC 的 ttf/otf，不用 `/System/Library/Fonts/PingFang.ttc`。
- **不要用 `src: local("X")` 糊过 lint**：只声明不嵌入，渲染机上 fallback，问题到别人机器才炸。

## 验证（必须做）

```bash
ffprobe -v error -show_entries stream=width,height,nb_frames,avg_frame_rate -of default=nw=1 out.gif
ffmpeg -y -i out.gif -vf "select=eq(n\,40)" -vframes 1 check.png   # 抽中间帧看
magick montage chk1-mid.png chk1.png chk2.png -tile 3x1 -geometry +6+6 -background '#dddddd' preview-sheet.png
```

- 程序化像素校验（确定性、可重跑）：Pillow 统计品牌色占比、深色占比、标题区 ink ratio（文字区 ink>1% 说明字形已渲染、不是空白帧）。
- 整体观感用具备看图能力的视觉模型审图，问具体问题（「文字有没有溢出、帽子到脚是否在画面内」），不要问「好不好看」；描述位置可信，审美结论自己裁。
- 开始截帧前先 `document.fonts.ready` 并 `render(0)` 截一帧验字体。
- 先报帧数再报体积；交付时用 `open out.gif` 让用户直接看效果。

## 参考文件（按需读取）

| 需要什么 | 读取 |
|---|---|
| 工具依赖、路线细节、编码命令、公众号尺寸体积红线、交付约定、字体与坑清单 | [`references/encoding-and-delivery.md`](references/encoding-and-delivery.md) |
| 手写 SVG 短片标准、流程型范式、分镜模板、动效纪律、实现骨架与坑 | [`references/svg-short-film.md`](references/svg-short-film.md) |
