# 环境变量与视口/窗口控制

## v1.17 现行配置（`lib/config.js` 实读的环境变量）

| 变量 | 作用 |
|---|---|
| `CAMOFOX_INTERACTIVE` | `off`（默认）· `desktop`（本机可见窗口）· `novnc` · `auto` —— **控制有无窗口的唯一开关** |
| `CAMOFOX_PORT` | 监听端口，默认 `9377` |
| `CAMOFOX_WINDOW_SIZE` | 外层窗口尺寸，如 `1280,860` |
| `CAMOFOX_DEVICE_SCALE_FACTOR` | 截图 DPR（走 `layout.css.devPixelsPerPx`） |
| `CAMOFOX_HUMANIZE` | 真人化输入时长：`true` / 秒数上限 / `false` |
| `CAMOFOX_SHOWCURSOR` | `1`/`true` 显示合成光标 |
| `BROWSER_IDLE_TIMEOUT_MS` | 浏览器空闲自动关闭阈值，**`0` = 永不自动关** |
| `CAMOFOX_API_KEY` | 开启后 cookie 导入等敏感端点需要 `Authorization: Bearer` |
| `CAMOFOX_PROFILE_DIR` / `CAMOFOX_COOKIES_DIR` / `CAMOFOX_TRACES_DIR` | 各类数据落盘目录 |

**⛔ 不再存在的变量**：`CAMOFOX_HEADLESS`（传了不报错，但窗口不会出来）。

## Viewport & Window Size Control

⚠️ **`CAMOFOX_DEVICE_SCALE_FACTOR` 只管截图清晰度，不改变 CSS 布局**（实码 `lib/config.js:194` 注释原文
`Device pixel ratio for screenshots (CSS layout remains unchanged)`）。所以：

- **CSS 视口 = `CAMOFOX_WINDOW_SIZE` 原值**，不会除以 DPR。`1920,1080` + DPR2 ⇒ 页面按 1920 宽排版、截图 3840 物理像素。
- 想「字大」不是调 DPR，而是**调小 `CAMOFOX_WINDOW_SIZE`**。
- 2x Retina 屏上 DPR=1 会让字看起来被压小一半（把半屏 CSS 内容塞进一个物理窗口）。
- 实测参照：3456,2230+DPR2（盖满 16" 屏，CSS 1728，偏大）→ 2880,1620+DPR1.5（仍偏大）→ 1920,1080+DPR2（字大小合适）→ **1600,840+DPR2（窗口更小、字仍合适，2026-09-25 实测选定）**。
- 拍「窄容器」场景**不要缩浏览器窗口**（会连带改掉其它图的版式）；用页面内 CSS 把该容器宽度调到 480–560px，并在对照文档写明造法。

**v1.17 事实（实测 server.js:911 / 1403 `viewport: null`）**：session context 用 `viewport: null`，页面布局**服从外层 Camoufox/Firefox 窗口**。所以：

- `CAMOFOX_WINDOW_SIZE` 控制**外层窗口尺寸**（每维 100..4000），是可靠手段。
- `CAMOFOX_DEVICE_SCALE_FACTOR` 走 Firefox 偏好 `layout.css.devPixelsPerPx`（server.js:1188），只改物理像素，**不改 CSS 布局**。
- 工具栏会使内部页面高度小于外层窗口高度，**这是正常现象**。
- 需要改尺寸 ⇒ **改环境变量并完整重启**（配置只在启动时读），不在已有进程上临时修。
- `window.resizeTo()` / `page.setViewportSize()` 在创建 context 后**静默无效**（反检测锁定）。
- 另有 `POST /tabs/:tabId/viewport` 可按 tab 调；它同样是「改配置式」而非拉伸已有 context。

```bash
CAMOFOX_WINDOW_SIZE=390,844 CAMOFOX_INTERACTIVE=desktop node server.js   # mobile-sized
CAMOFOX_WINDOW_SIZE=1920,1080 node server.js                            # full HD
```

内容提取时默认桌面视口（1280x720）已足够——页面内容与视口大小无关地渲染。
