# 启动、健康检查与排障

## 启动与健康检查（每次用之前先过一遍）

**Hermes 自己的 browser 工具会走这个服务**：`browser.cloud_provider: camofox` + `.env` 里 `CAMOFOX_URL=http://localhost:9377` 时，`browser_navigate/snapshot/click/type/screenshot` 全部由 camofox 服务转发（服务日志里能看到 `POST /tabs`、userId=`hermes_<hash>`）。需要精确控制（fullPage 截图、Cookie 保存/恢复、视口、复用登录态）时才直接打 REST API。

```bash
# 启动（v1.17 现行写法：以 CAMOFOX_INTERACTIVE 控制有无窗口，⛔ 不再有 CAMOFOX_HEADLESS）
cd "$(cat ~/.camofox/camofox-local-root.txt)"   # CAMOFOX_LOCAL_ROOT
BROWSER_IDLE_TIMEOUT_MS=0 node server.js                    # 无窗口（默认 off）
CAMOFOX_INTERACTIVE=desktop BROWSER_IDLE_TIMEOUT_MS=0 node server.js   # 显示真实窗口
#    其它可选：CAMOFOX_PORT（默认 9377）· CAMOFOX_WINDOW_SIZE=1280,860
#              CAMOFOX_DEVICE_SCALE_FACTOR=2 · CAMOFOX_HUMANIZE=0.5 · CAMOFOX_SHOWCURSOR=1

# 就绪判据：/health 必须三项同时成立 —— HTTP 200 + ok:true + browserConnected:true
# （⛔ 只看 ok:true 不够：fork 有 idle 自动关，浏览器可能已关而服务进程还活着）
curl -s http://127.0.0.1:9377/health
```

**⛔ `CAMOFOX_HEADLESS` 已是死变量**（v1.17 的 `lib/config.js` 不再读取它）。传它不会报错，但**窗口不会出来**——因为 `server.js` 只看 `CONFIG.interactiveMode === 'desktop'`。合法值：`off`（默认）· `desktop`（本机窗口）· `novnc` · `auto`。

## 症状排障表

| 症状 | 真因 | 处理 |
|------|------|------|
| `health` 返 `ok:true` 但 `browserConnected:false` | **不是挂了** —— fork 有 idle 自动关（`BROWSER_IDLE_TIMEOUT_MS` 默认 300000）：最后一个 tab 关掉 5 分钟后自动关浏览器省内存。服务进程还活着，只是浏览器被关了 | **用 `BROWSER_IDLE_TIMEOUT_MS=0` 启动**（0 = 永不自动关）。本技能不依赖外部启动脚本 |
| 传了 `CAMOFOX_HEADLESS=false` 但**没窗口** | ⛔ v1.17 已不读该变量；`server.js` 只看 `interactiveMode === 'desktop'` | 改用 `CAMOFOX_INTERACTIVE=desktop` |
| 启动即退，日志 `port in use` | 旧进程还占着 9377，新进程静默死掉（**你以为重启了，其实跑的还是旧代码**） | `lsof -ti:9377 \| xargs kill`；要保留旧实例（不影响别的用途）就换端口 `CAMOFOX_PORT=9378` |
| 浏览器起不来，日志 `NODE_MODULE_VERSION ... 127 ... 147` | Node 升级后 native 模块（better-sqlite3）不匹配 | `cd "$(cat ~/.camofox/camofox-local-root.txt)" && npm rebuild better-sqlite3` |
| `POST /tabs` 返回 400 | `userId and sessionKey required` | body 必带两者（`userId` 放 query 无效；`listItemId` 是 legacy 别名） |
| `POST /sessions/:userId/cookies` 返回 403 | 未配 `CAMOFOX_API_KEY` 时**仅放行非生产的 loopback 请求** | 本机自用加 `CAMOFOX_API_KEY`，或确认不是从非 loopback 地址调用 |
| **测身份保持时自建 oracle 服务反复卡死** | Python `HTTPServer`（单线程）被 CamoFox 的 keep-alive 连接占住 → 进程还在（`lsof` 看得到）但 `curl` 全部超时 | 改 `ThreadingHTTPServer` + `protocol_version='HTTP/1.0'`（不开 keep-alive）+ `daemon_threads=True`。**症状是「进程在但不响应」，别误判成浏览器或功能问题** |
| 偶发 503 `session_expired` | session 回收与建 tab 撞车（fork 已加在飞保护 + 每 tick 限 3 个串行关） | 重试一次即可，不要判定为「服务坏了」 |

## 登录态自检（⛔ 别用 `document.cookie` 判断）

会话 cookie 是 **HttpOnly**，`document.cookie` 只能看到 CSRF 那一个（如 `csrf_token`），**看不到会话 cookie**。据此判「没登录」是错的（2026-09-25 实测踩过）。正确判据任选其一：

- 页面内带会话请求 API：`fetch('/api/xxx').then(r=>r.status)` ⇒ 200 才是真登录；
- 看 UI 有无「退出登录 / 当前用户」；
- 看服务端日志 `POST .../login` 是否 `Completed 200`。

**停服务一律按端口**（`lsof -ti:9377 | xargs kill`）：进程命令行是 `node server.js`，不含目录名，`pkill -f ".../camofox-browser-fork/server.js"` 匹配不上。

## ⛔⛔ 起新实例前先查旧实例；收工必须把「自己开的」全部收掉

**2026-09-25 反复踩到的习惯性错误**：要对比多档窗口尺寸时，在 9378/9379/9380 起了三个新实例，**却没关掉之前那个还在跑的 9377** ⇒ 屏幕上出现 4 个窗口，其中一个是空的（0 tab）。「开了新窗口却留着旧的空窗」= 看着像重复访问、实际是收尾没做干净。

| 纪律 | 怎么做 |
|------|--------|
| **起之前查** | `lsof -ti:9377,9378,9379,9380` + 对每个端口看 `activeTabs`；已有能用的就别再起 |
| **要对比多档尺寸就换端口** | `CAMOFOX_PORT=9378/9379/9380` 各自独立，同时记住「这些也是我开的」 |
| **收工逐个收** | 关掉**自己起的每一个** tab（`DELETE /tabs/:tabId`）与实例（`lsof -ti:<port> \| xargs kill -9`） |
| **⛔ 不动不是自己起的** | 预先存在的实例（如用户的 9377）**不擅自关**——但要在汇报里点明「还有一个空窗口，是你原有的，要关说一声」 |
| **收工自检** | 把你开过的每个端口列一遍，逐个确认 `activeTabs=0` 且端口已释放 |

**判据**：用户屏幕上不该出现「我没打算让他看的」窗口；每个窗口要么有用途，要么已关。

## 轮询等待就绪

不要用固定 `sleep`。每秒轮询健康端点：

```bash
for i in $(seq 1 30); do
  STATUS=$(curl -s http://localhost:9377/ 2>/dev/null)
  echo "$STATUS" | grep -q '"connected":true' && echo "✅ ${i}s" && break
  sleep 1
done
```

macOS 典型启动时间：1–3 秒。
