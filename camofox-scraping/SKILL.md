---
name: camofox-scraping
description: "真实浏览器抓取：用 CamoFox 打开、交互或采集网页，支持无头/有头、登录态与 Cloudflare；当需要真实浏览器访问网页、截图或抓取时使用（需 fork 版 v1.17）。"
version: 3.1.1
author: Hermes Agent
license: MIT
platforms: [macos, linux, windows]
metadata:
  hermes:
    tags: [scraping, camofox, browser-automation, research, cloudflare, anti-detection]
references:
  - references/fork-v1.17-contract.md
  - references/rest-workflow.md
  - references/persistence-and-login.md
  - references/camofox-api-cheatsheet.md
  - references/ui-automation-pitfalls.md
  - references/startup-and-troubleshooting.md
  - references/viewport-and-window.md
  - references/account-inventory-workflow.md
  - references/login-and-cookie-persistence.md
  - references/api-usage.md
  - references/runtime-pitfalls.md
---

# CamoFox v1.17.0 抓取与可见登录

> ⚠️ **必须使用 fork 版本**：官方 npm 包 `@askjo/camofox-browser` 在 macOS 上有两个阻断性 bug（viewport 协议不兼容、headless 锁死），导致无法显示窗口、无法持久化登录。实现 v1.17 契约的 fork 修复了这些问题（clone 地址由使用者通过 `CAMOFOX_REPO_URL` 指定）。不要用 `npx @askjo/camofox-browser` 安装或运行。

Scrape sites using CamoFox anti-detection browser. Camoufox is a patched Firefox binary that resists bot detection.

## 核心契约

- **唯一来源：** 一个实现本契约 v1.17 的 CamoFox fork 仓库，clone 地址通过 `CAMOFOX_REPO_URL` 指定（HTTPS 或 SSH 均可）。
- **clone 目录：** 任选一个绝对路径记为 `CAMOFOX_LOCAL_ROOT`，并写入 `~/.camofox/camofox-local-root.txt`；后续所有命令使用同一个值。
- **版本门禁：** fork 当前契约为 CamoFox `1.17.0`；安装后先确认版本，再继续。
- **禁止绕过：** 不从其他仓库、发布包、全局安装或临时安装器取得 CamoFox，也不修改 fork 业务源码来适配当前任务。仓内唯一允许的 `npx` 用法是 `npx tsc -p .` 严格 TypeScript 编译门禁。

完整的来源、安装、编译、启动和健康检查契约见 [fork v1.17 契约](references/fork-v1.17-contract.md)。安装、编译、启动或健康检查任一步失败，都停止；不拿已有进程或其他服务代替通过。

## 安装与构建（fail-closed 顺序）

每次安装或更新 fork 都从全新 clone 开始；已有目录必须先由用户决定保留或移走，不能直接复用：

1. 记录并验证唯一来源和 clone 根目录。
2. 进入仓根执行 `npm ci`。
3. 执行严格 `npx tsc -p .`，确认退出码为 `0`。
4. 执行 `npm run build`，确认退出码为 `0` 且 `dist/plugin.js` 存在。
5. 仍在仓根设置 v1.17 配置并用 `npm start` 启动。
6. 只以 `GET /health` 的 HTTP `200`、`ok: true` 和 `browserConnected: true` 三项同时成立作为就绪证据。

健康检查不通过时，不创建 tab、不登录、不抓取，也不把 `ok: true` 单独当成浏览器已经连接。

## 启动与健康检查（每次用之前先过一遍）

```bash
cd "$(cat ~/.camofox/camofox-local-root.txt)"   # CAMOFOX_LOCAL_ROOT
BROWSER_IDLE_TIMEOUT_MS=0 node server.js                              # 无窗口（默认 off）
CAMOFOX_INTERACTIVE=desktop BROWSER_IDLE_TIMEOUT_MS=0 node server.js   # 显示真实窗口
curl -s http://127.0.0.1:9377/health   # 必须 HTTP 200 + ok:true + browserConnected:true
```

- **Hermes browser 工具**：`browser.cloud_provider: camofox` + `CAMOFOX_URL=http://localhost:9377` 时 `browser_navigate/snapshot/click/type/screenshot` 走本服务；需要 fullPage 截图、Cookie 保存/恢复、视口、复用登录态时直接打 REST API。
- **⛔ `CAMOFOX_HEADLESS` 已是死变量**（v1.17 `lib/config.js` 不再读取）。窗口开关只有 `CAMOFOX_INTERACTIVE`：`off`（默认）/ `desktop` / `novnc` / `auto`。
- **idle 自动关**：`BROWSER_IDLE_TIMEOUT_MS` 默认 300000，最后一个 tab 关掉 5 分钟后浏览器自动关，服务进程仍活着（`ok:true` 但 `browserConnected:false`）。本技能启动时加 `BROWSER_IDLE_TIMEOUT_MS=0`。
- **停服务按端口**：`lsof -ti:9377 | xargs kill`（进程命令行只含 `node server.js`，`pkill -f` 匹配不上目录名）。
- **起新实例前先查旧实例**：`lsof -ti:9377,9378,9379,9380` 并看各端口 `activeTabs`；已有可用实例不再起，多尺寸对比用不同 `CAMOFOX_PORT`；收工把自己的 tab 和实例全部收掉（`DELETE /tabs/:tabId`、按端口 kill），**不要动不是自己起的实例**（如用户原有 9377），并在汇报里点明。
- **登录态自检别用 `document.cookie`**（HttpOnly 会话 cookie 读不到）：用页面内带会话请求的 API（200 才算）、UI 的退出登录/当前用户、或服务端日志 `POST .../login Completed 200`。

症状排障表（port in use、idle、native 模块不匹配、`/tabs` 400、cookies 403、oracle 卡死、503 session_expired 等）与启动轮询脚本见 [`references/startup-and-troubleshooting.md`](references/startup-and-troubleshooting.md)。

## 多站点账号盘点工作流

多站点研究按四步：评估各站是否需要登录（内容门禁 vs 只读/API 可访问）→ 与用户确认哪些站点有账号 → 在同一个可见窗口中逐个登录（每站新建 tab 交给用户手输凭据，导出 cookie 追加到合并文件，不在登录之间关浏览器）→ 全部保存后切回无窗口继续自动研究（导入合并 cookie 到 `/sessions/:userId/cookies` 并刷新页面）。详细步骤与 curl 示例见 [`references/account-inventory-workflow.md`](references/account-inventory-workflow.md)。

## 登录与 Cookie 持久化

**不要脚本化输入凭据**：用户自己在可见窗口输入账号/密码/验证码，Agent 只负责建 tab、导航、导出与导入 cookie。v1.17 没有 `save-cookies` / `restore-cookies` 端点：

- 导出：agent 侧从 `GET /tabs/:tabId` 取 cookies，追加到每 userId 一个的合并文件 `~/.camofox/{userId}-cookies.json`。
- 导入：`POST /sessions/:userId/cookies`，body 为数组，每条含 `name`/`value`/`domain`，单次上限 500 条；未配 `CAMOFOX_API_KEY` 时仅放行非生产 loopback；导入后刷新页面生效。
- `launchPersistentContext()` 在 macOS Camoufox 上不可用；完整流程与约束见 [`references/login-and-cookie-persistence.md`](references/login-and-cookie-persistence.md)，profile 自动持久化边界见 [`references/persistence-and-login.md`](references/persistence-and-login.md)。

## API 使用（原始端点）

- **`userId` 放请求 BODY**，不放 query（`POST /tabs` 必带 `userId` + `sessionKey`；`listItemId` 是 legacy 别名）。**例外**：`screenshot` 与其它 GET 端点（`/tabs`、`/stats`、`/links`、`/images`、`/downloads`）把 `userId` 放 query。
- **截图** `GET /tabs/:tabId/screenshot?userId=...`（可选 `fullPage=true`）。
- **交互前先 snapshot** 拿 ref；**click 只支持 ref**（用 selector 返 422），ref 每次 snapshot 后会变，用前重新 snapshot。
- **type 必须带 ref 或 selector**（只给 text 返 400）；字段：`ref | selector`、`text`、`mode(fill|keyboard)`、`delay`、`submit`。优先使用 `mode: fill`；需要真实键盘事件时用 `keyboard`。
- **禁止自写鼠标/键盘模拟**：用内置 humanization 的 `/type`、`/click`；不要用 `page.evaluate()` 改 `input.value` 或派发合成事件绕过 humanization。若必须降级到无 humanization 的直连 Playwright，见 [`references/runtime-pitfalls.md`](references/runtime-pitfalls.md) 的 Direct Playwright Fallback。
- 故障处理与红线：REST 错误时停止重试风暴，按 `references/rest-workflow.md` 记录并在必要时回退 `web_search`。端点速查见 [`references/camofox-api-cheatsheet.md`](references/camofox-api-cheatsheet.md)，完整示例见 [`references/api-usage.md`](references/api-usage.md)。

## 视口与窗口控制

- `CAMOFOX_DEVICE_SCALE_FACTOR` **只改截图物理像素，不改 CSS 布局**；CSS 视口等于 `CAMOFOX_WINDOW_SIZE` 原值。想字大就调小 `CAMOFOX_WINDOW_SIZE`，不要只调 DPR。
- `window.resizeTo()` / `page.setViewportSize()` 创建 context 后静默无效；要改尺寸就改环境变量并**完整重启**（配置只在启动时读）。`POST /tabs/:tabId/viewport` 也属于改配置式。
- 拍「窄容器」不要缩窗口，用页面内 CSS 把容器调到 480–560px 并在对照文档写明造法；截图必须实际打开核。
- 环境变量表、实测尺寸参考与 v1.17 viewport 事实见 [`references/viewport-and-window.md`](references/viewport-and-window.md)。

## 运行时坑

`page.fill()/click()` 挂起、登录 URL 跳错页先回首页、tab 410 重建、`userId required`、`launchPersistentContext` 不持久、禁止自写鼠标模拟等，见 [`references/runtime-pitfalls.md`](references/runtime-pitfalls.md)；现代前端（Radix/shadcn）交互实测坑见 [`references/ui-automation-pitfalls.md`](references/ui-automation-pitfalls.md)；身份持久化实测结论与 oracle 自检见 [`references/identity-persistence-verified.md`](references/identity-persistence-verified.md)。

## CamoFox 失败时的回退

```python
from hermes_tools import web_search
results = web_search(query="site:reddit.com keyword")
```

记录缺口并告知用户漏了什么。

## 参考文件

| 文件 | 用途 |
|------|------|
| `scripts/camofox.py` | **浏览器操作首选入口**。12 个命令的 REST 封装：`health / open / list / wait / snapshot / click / type / press / scroll / navigate / evaluate`。纯 stdlib，无外部依赖。`python3 scripts/camofox.py health --base http://127.0.0.1:9377` |
| `references/fork-v1.17-contract.md` | fork 来源、安装、编译、启动、健康检查完整契约 |
| `references/startup-and-troubleshooting.md` | 启动/健康检查、症状排障表、登录态自检、实例收尾纪律、轮询就绪 |
| `references/viewport-and-window.md` | v1.17 环境变量表、视口/窗口尺寸控制与实测参考 |
| `references/rest-workflow.md` | REST 工作流请求模板与失败处理 |
| `references/camofox-api-cheatsheet.md` | REST 端点速查（路径、参数、body、ref 时序、userId/sessionKey） |
| `references/api-usage.md` | API 用法完整 curl 示例（含 click/type 约束） |
| `references/account-inventory-workflow.md` | 多站点账号盘点与登录四步工作流 |
| `references/login-and-cookie-persistence.md` | 可见登录流程与合并 cookie 文件导入/导出 |
| `references/persistence-and-login.md` | profile 持久化路径、会话清理与登录边界 |
| `references/identity-persistence-verified.md` | 身份持久化（cookie/localStorage/IndexedDB）实测结论 |
| `references/runtime-pitfalls.md` | 运行时坑表与 Direct Playwright Fallback |
| `references/ui-automation-pitfalls.md` | 驱动现代前端（Radix/shadcn 等）的实测坑 |
| `references/camofox-direct-server.js` | Minimal Playwright-direct API server（降级用） |
| `scripts/identity_harness.py` / `scripts/oracle_server.py` | 身份持久化验证 harness 与本地 oracle 服务 |
| `references/macos-headful-patcher.js` / `references/viewport-mobile-init.js` | macOS 有头窗口与移动视口补丁脚本 |
