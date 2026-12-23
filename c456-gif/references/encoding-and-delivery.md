# GIF：工具依赖、路线细节、编码参数与交付约定

## 工具依赖（已验证版本）

| 工具 | 路径 | 用途 |
|---|---|---|
| ffmpeg 8.x | `ffmpeg`（PATH 中） | 编码 GIF（palettegen/paletteuse） |
| ImageMagick 7 | `magick` / `convert` | 帧处理、尺寸批改 |
| Pillow 11 | python3 | 程序化画帧 / 像素校验 |
| playwright-core | 项目或全局 `node_modules` | 逐帧截屏（先 `npm i playwright-core`，或用 `PLAYWRIGHT_MODULE` 指定模块路径） |
| Chrome | `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome` | headless 渲染 |

## 先选路线（动手前按这个判断）

| 需求 | 走哪条 |
|---|---|
| 一张示意图/流程/数据动起来，公众号配图，几秒循环 | 路线 A/B（本技能）—— 直出 GIF，一版 200KB 级 |
| 讲一个概念/一篇文章的科普短片（一屏一个想法、有字幕、像样片） | **`c456-video` 技能** —— 用 HyperFrames 出 MP4，再走路线 C 转 GIF |
| 宣传片质感：多镜头、转场、文字有重量、音轨字幕 | `hyperframes` 技能（HTML→MP4/WebM）渲完再走路线 C 转 GIF |

判据：**要一张会动的图 → 本技能；要一段能看的片子 → `c456-video`。**
hyperframes 输出 MP4/WebM，微信只吃 GIF/PNG/JPG，所以末尾必须补 ffmpeg 转码 + 压体积（见「公众号尺寸与体积红线」）。

## 路线 A：HTML 逐帧渲染（默认，视觉质量最高）

核心原则：**HTML 逐帧渲染 > CSS 动画录屏**，因为确定性、可重跑、零掉帧。

1. 写 `index.html`，动画状态由**纯函数** `window.render(t)` 控制（t∈[0,1]），用内联 style 赋值，**不要用 CSS animation / 时间轴**——逐帧截图时 CSS 时钟不可控。
2. `grab.js`：playwright-core 打开页面 → 循环 `page.evaluate(t => render(t))` → `page.screenshot()`，`deviceScaleFactor: 2` 取高清帧，末尾多截 4-6 帧静帧让循环回环不突兀。**直接用 `scripts/grab.js`**（参数化，一份脚本跑多个动画）：

   ```bash
   node grab.js 01-kitchen.html frames1 4 15        # html / 输出目录 / 秒 / fps
   node grab.js 02-pipeline.html frames2 5 15
   ```

3. 编码见「高质量编码命令」。

示例：临时目录如 `$TMPDIR/gif-demo/`（index.html + grab.js，暖橙 #fa9704 卡片流水线动图，720x405/15fps/214KB）。

## 路线 B：Pillow 直接画帧

纯几何/文字动画、需要逐像素控制时用。中文字体用开源的 Noto Sans SC（见「字体」），**不要用 `/System/Library/Fonts/PingFang.ttc`**（苹果专有字体，不能用于对外物料）。适合图表增长、数字滚动、进度类。

## 路线 C：视频/素材转 GIF

- 视频：`ffmpeg -ss 0 -t 5 -i in.mp4 -vf "fps=12,scale=720:-1:flags=lanczos,..." out.gif`
- 网络 GIF：用 `gif-search` 技能搜 Tenor
- 视频转 ASCII 动图：用 `ascii-video` 技能
- 公众号成片转 GIF 的参数见 SKILL.md「视频转 GIF（公众号参数）」。

## 高质量编码命令（关键）

两遍调色板，不要直接 `-i %d.png out.gif`（会掉色、有噪点）：

```bash
ffmpeg -framerate 15 -i frames/f%04d.png -vf \
 "scale=720:-1:flags=lanczos,split[a][b];\
  [a]palettegen=max_colors=192:stats_mode=diff[p];\
  [b]paletteuse=dither=sierra2_4a:diff_mode=rectangle" \
 -loop 0 -y out.gif
```

`diff_mode=rectangle` 让 ffmpeg 只重绘变化区域，体积能砍 30-50%。

## 公众号尺寸与体积红线

- **画幅：公众号正文一律 3:4**（810×1080 或 1080×1440），正文里渲染成 677×903，一屏内能看全。
- **选 3:4 是因为字号可读性**：显示字号 = 设计字号 × 677 / 设计宽度。1920 宽只有 0.35 倍（48px 说明字变 17px，糊）；1080 宽有 0.63 倍（变 30px，清楚）。16:9 只适合纯图表。
- 3:4 字号下限（按 1080 宽）：主词 150–170px / 说明 46–50px / 字幕 38–42px；说明文字每行 8–14 个汉字，超了手机上会碎行拆词组。
- **GIF ≤300 帧**（公众号硬上限）。30s×10fps = 300 帧卡顶格；长内容压节奏而不是降帧率（八屏×3.75s 比八屏×5s 后再降到 7fps 好看）。转完必须 `ffprobe` 验帧数。
- 宽 720–1080；GIF 源文件比显示宽度大一点，缩放时更清晰。
- 帧率 10–12fps（低于 10 会卡，高于 15 体积暴涨收益低）。
- 色数 160-192；如需更小降到 128 + `dither=bayer:bayer_scale=3`。
- **体积 ≤5MB 稳妥，微信硬上限 10MB**。超限就降分辨率（600px）→ 降帧率（12）→ 降色数（128）→ 减时长。
- 时长：几张示意图 2.5–4s 循环；讲一件事的分镜式短片 15–40s（见 `references/svg-short-film.md`）。长片体积靠降帧率和色数控，不靠拉长时长。

## 公众号配图的交付约定（辉哥口径）

- **先文章，后动画。** 动画是为文中某个论点服务的，不是先做完动画再凑文案。
- 正文里留位点：`［动画 N：主题一句话］`，不要写成图注或草稿旁注。
- 文末附「动画设计稿」：每张写清时长、尺寸、分镜顺序、配色、收尾字 —— 这份稿子给制作环节看，不进正文。
- 动画严格按位点的叙事任务做，不做与论点无关的炫技动效。
- 微信只吃 GIF/PNG/JPG，不吃 MP4。
- **GIF 传不上去就降级成静态图**：公众号动图除了 300 帧上限，实际上传还常失败。降级路：从成品视频按屏抽帧（`ffmpeg -ss <屏中段> -i out.mp4 -vframes 1 -q:v 3`），按 `01-` `02-` 顺序命名，插在**对应的那段之后**（宽度 82%），**不要做左右滑动图集**——手机上滑不动。
- 文章本体的层级、重点、配图规范见技能 `c456-wechat-layout`；视频母版制作见 `c456-video`。

## 验证（必须做，不要只凭“应该没问题”）

```bash
ffprobe -v error -show_entries stream=width,height,nb_frames,avg_frame_rate -of default=nw=1 out.gif
ffmpeg -y -i out.gif -vf "select=eq(n\,40)" -vframes 1 check.png   # 抽中间帧看
```

一张文章配多张动画时，拼一张对照表一次看完（比逐张开省事）：

```bash
magick montage chk1-mid.png chk1.png chk2.png -tile 3x1 -geometry +6+6 -background '#dddddd' preview-sheet.png
```

**验收默认走程序化像素校验**（确定性、可重跑）：Pillow 抽样统计品牌色占比、深色占比、标题区域 ink ratio —— 文字区 ink>1% 说明字形已渲染、不是空白帧。

要判断整体观感（构图、留白、气质）就用具备看图能力的视觉模型审图（把帧图片传给它，问具体问题：「文字有没有溢出、帽子到脚是否都在画面内」），不要问「好不好看」。视觉模型会给出错的审美评价，描述位置可靠、结论自己裁。

## 字体（硬性）

**只能用开源字体：Noto Sans SC（思源黑体，SIL OFL）。** PingFang SC / Songti SC 是苹果专有字体，不能用于对外物料。

- HTML 路线：`npm pack @fontsource-variable/noto-sans-sc`，把 `package/files/*.woff2` 拷进项目，`@font-face` 指向本地文件（完整做法见 `c456-video` 技能「字体必须是开源字体」）。
- Pillow 路线：用 Noto Sans SC 的 ttf/otf，不用 `/System/Library/Fonts/PingFang.ttc`。
- **不要用 `src: local("X")` 糊过 lint**：只声明不嵌入，渲染机上 fallback，问题到别人机器才炸。

## 坑

- 开始截帧前先 `await page.evaluate(() => document.fonts.ready)` 并 `render(0)` 截一帧验字体 —— 字体没加载完就开截，前几帧是回退字体，GIF 开头会跳一下。
- 交付时用 `open out.gif` 直接让辉哥看到效果，不要只报路径 —— 他的习惯是先看效果再提意见。
- 先报帧数再报体积：公众号只收 300 帧以下，体积过关但帧数超了照样传不上去。
- 文件、脚本、文案跟正文同目录交付，不要散落在 `_archive` 里让人找不到成品。
- `deviceScaleFactor:2` 得到 1440px 帧，编码前必须 `scale=720`，否则体积翻 4 倍。
- 帧文件名补零（`f%04d`），否则 ffmpeg 排序错乱。
- 别用 `convert -delay 6 -loop 0 *.png` 出 GIF：抖色质量差、体积大。
- GIF 只有 256 色，避免大面积平滑渐变（会出带状），改用纯色/点阵/细分层。
