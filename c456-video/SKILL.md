---
name: c456-video
category: c456
tags: [c456, video, explainer, short-video, hyperframes, storyboard, gsap]
description: "讲解型短视频：把概念、文章或笔记做成教学主线清晰的科普动画并用 HyperFrames 渲染 MP4；当用户要制作讲解短片、视频号/抖音内容时使用；GIF 动图用 c456-gif。"
version: 1.1.1
related_skills:
  - c456-wechat-layout
  - c456-wechat-cover
  - c456-gif
---

# 讲解型短视频（Explainer Video）

把一个概念、一篇文章、一堆笔记变成能看懂的短视频。技术底座是 HyperFrames（HTML + GSAP + 逐帧渲染成 MP4）。

## 前置条件

| 依赖 | 用途 | 安装 |
|---|---|---|
| Node ≥ 22 | 渲染 | — |
| HyperFrames CLI | HTML + GSAP → MP4 | 先装官方技能：`hermes skills install official/creative/hyperframes`；`npx hyperframes@latest doctor` 自检 |
| ffmpeg | MP4 → GIF、按秒抽帧 | `brew install ffmpeg` |
| playwright / playwright-core | 逐帧截屏、bbox 几何校验 | `npm i -D playwright`，或设 `PLAYWRIGHT_MODULE` 指向已装模块 |

字体 Noto Sans SC（OFL）不随技能打包，按下方「开局先定三件事」里的 `npm pack` 命令拉取到动画项目内。**PingFang SC 是苹果专有字体，不能用于对外发布。**

## When to Use

做科普动画、概念讲解、产品说明、流程演示视频时。要 GIF 短图用 `c456-gif`；要真正的视频文件用本技能 + `hyperframes`。

## 开局先定三件事（公众号/视频号场景）

| 项 | 定成什么 | 为什么 |
|---|---|---|
| 画幅 | **3:4（1080×1440）** | 公众号正文宽 677px，3:4 缩 0.63 倍，48px 说明字显示 30px；16:9 只缩 0.35 倍，同样字号显示 17px，全糊 |
| 字体 | **Noto Sans SC**（OFL） | PingFang SC 是苹果专有字体，不能用于对外发布。做法：`npm pack @fontsource-variable/noto-sans-sc`，把 `files/*.woff2`（101 分片）放动画项目的 assets/fonts 目录，把包里的 index.css 改路径后内联进 `<style>` |
| 时长 | **≤300 帧** | 公众号 GIF 硬限制 300 帧。30s@10fps = 300，恰好卡上限 |

交付三件套：`xxx.mp4`（1080×1920 竖屏发视频号）、`xxx.gif`（810×1080 给公众号）、以及从视频按屏抽出的**静态帧**（公众号传图更可靠，见 `references/storyboard-and-delivery.md`）。

## 工作流

1. **找教学主线**：不要按段落切场景。先答清「要记住的一句话 / 他现在的误解与“哦”一下 / 结尾落在哪」，再从四种落地方式（理解想法、跟随过程、三个要点、故事）里选一个，写进分镜表头部。详解见 `references/filmmaking-rules.md`。
2. **写分镜表**：一个场景一个想法 + 一个可动焦点；一个场景 3–6 秒，总长写“约 N 秒”不写死。模板见 `references/storyboard-and-delivery.md`。
3. **写代码**：默认固定机位；动效发生在画面内部；转场 60–70% 用一种主转场；素材优先 Lottie/Iconify/HyperFrames registry。写法细节见 `references/technical-recipes.md`。
4. **验证**：`npm run check` → 抽帧 → 视觉模型审图 → 渲染 MP4 → 转 GIF 并 `ffprobe` 确认尺寸与 ≤300 帧。
5. **交付**：MP4 母版 + GIF + 每屏静态图；静态图按 `01-`…`0N-` 顺序插到对应段落之后。公众号排版规范见 `c456-wechat-layout`。

## 硬规则（先记住）

- **每屏只有三样东西**：一句核心文案 + 一个视觉主体（图/数字/色块）+ 一个底部字幕；约 5 秒一个知识点，硬切为主。
- **镜头默认固定**；要强调就聚光/压暗、元素放大、数据生长、局部卡片。镜头真要动，先把场景画布扩到 1.4 倍，防露白。
- **转场**：60–70% 一种主转场 + 1–2 种点缀；禁止跳切、禁止每屏换转场。
- **配色极简**：浅米白底 + 黑字 + 一个强强调色（只给动词/数字/结论）；层级靠字重和字号。
- **字体硬性**：出片一律 Noto Sans SC（SIL OFL），字体文件放进动画项目，不靠系统字体；禁用 PingFang SC / Songti SC 等苹果专有字体；不要用 `src: local("X")` 糊过 lint。
- **不要给元素写 CSS `opacity: 0`** 再 `gsap.from`（动画跑完还是不出现）；入场只用 `gsap.from`。
- **改画幅或屏数时同步改选择器**，改完立刻跑 bbox；静态 bbox 检查不经过运行时会有假重叠，先只显示当前屏。
- **GIF ≤300 帧、3:4**；GIF 传不上去就按屏抽静态帧，宽度 82% 一图一段，不做左右滑动图集。
- **分母版与派生交付物**：视频是母版，GIF 和静态图都从它派生。
- **素材不要什么都自己画**：角色/动作优先 Lottie，图标用 Iconify duotone，现成动效用 HyperFrames registry；场景插画当前先用 `c456-gif` 的纯矢量方案。
- **节奏与停留**：每屏要有一句字幕说清这一屏在讲什么；结尾字幕停留 ≥2 秒；不用 `repeat: -1` 无限循环。
- **先几何后渲染**：抽 6–9 个时间点用 `getBBox()+getCTM()` 查越界/重叠，再渲全片；拆参考片用“每 5 秒抽帧拼联络表”，问规律不问好不好看。

## 基础验证命令

```bash
npm run check                                   # lint + layout + motion + contrast
npx hyperframes snapshot --at 1,3,5,8            # 抽帧（用视觉模型审图）
npm run render -- --output ../final.mp4
ffmpeg -i final.mp4 -vf "fps=10,scale=810:-1:flags=lanczos,split[a][b];[a]palettegen=max_colors=160:stats_mode=diff[p];[b][p]paletteuse=dither=sierra2_4a:diff_mode=rectangle" -loop 0 out.gif
ffprobe -v error -show_entries stream=width,height,nb_frames -of csv=p=0 out.gif   # 确认 ≤300 帧
```

## 参考文件（按需读取）

| 需要什么 | 读取 |
|---|---|
| 标杆六条规律、拆参考片方法、教学主线四方式、镜头/转场/素材、反面清单 | [`references/filmmaking-rules.md`](references/filmmaking-rules.md) |
| 虚拟相机 seek 安全、SVG transformOrigin、配件分组、缓动、字体、opacity 坑、check 报错与验证细节 | [`references/technical-recipes.md`](references/technical-recipes.md) |
| 画幅与字号下限、GIF 300 帧推导、静态帧降级、16:9 堆叠、分镜表模板 | [`references/storyboard-and-delivery.md`](references/storyboard-and-delivery.md) |
