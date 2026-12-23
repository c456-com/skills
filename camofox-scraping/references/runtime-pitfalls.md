# 运行时坑与 Playwright 降级

## Pitfalls

| Pitfall | Symptom | Fix |
|---------|---------|-----|
| `window.resizeTo()` / `page.setViewportSize()` has no effect after launch | Window stays same size | Camoufox locks viewport for anti-detection after creation. **Fix: set `CAMOFOX_WINDOW_SIZE` at launch** — our fork passes it via `launchOptions.window` + `newContext({viewport})`. |
| 手动 `node server.js` 启动后 5 分钟，`/health` 从 `browserConnected:true` 变 `false` | fork 默认 `BROWSER_IDLE_TIMEOUT_MS=300000`（`lib/config.js:149`），最后一个 tab 关掉 5 分钟后自动关浏览器 | 启动时加 `BROWSER_IDLE_TIMEOUT_MS=0`（0 = disables idle browser shutdown）。本技能**不依赖任何外部启动脚本**，直接用上文启动块即可 |
| `page.fill()` / `page.click()` hangs | Playwright method times out | Camoufox Playwright bindings don't support these reliably. Use original API's `/type`/`/click` endpoints, or fall back to `page.evaluate()` with JS DOM manipulation. |
| Login URL redirects to error/404 page (e.g. `sspai.com/auth/signin` → `/whoops`) | Page shows "whoops" or blank, user can't log in | Some sites have non-standard login URL paths. **Fix: navigate to homepage first**, let the user click the sign-in button themselves in the visible window. The page's own JS will send them to the correct URL. |
| Tab "no longer exists (browser was restarted)" | API returns 410 | Camofox may restart the browser under load. Create a fresh tab. |
| `userId required` | API returns 400 | Include `userId` in the **request body**, not the query string. |
| `launchPersistentContext()` doesn't persist | Login lost on restart | Camoufox binary doesn't support persistent contexts on macOS. Save/restore cookies manually. |
| ❌ Never write custom mouse/keyboard simulation | User complains "that looks fake — the cursor jumps then wiggles in place" | Use the original API's built-in humanization (`/type`, `/click`). Formula-generated mouse movement (linear interpolation steps with random delay added) is instantly detectable — real human motion is continuous and non-linear. The browser contributors already solved this. Never use `page.evaluate()` to set input.value or dispatch synthetic events for login flows — that bypasses ALL humanization. If the original `/type`/`/click` fail for a specific element, accept the limitation and fall back to `web_search` rather than writing fake-looking simulation. |

## Direct Playwright Fallback (No Humanization)

If the original API fails for a specific site, use the direct server from `references/camofox-direct-server.js`:

```bash
cp <本技能目录>/references/camofox-direct-server.js .
NODE_PATH=$(npm root -g)/@askjo/camofox-browser/node_modules node camofox-direct-server.js
```

This provides a minimal API (`/tabs`, `/navigate`, `/evaluate`) using raw Playwright + `page.evaluate()` for all interactions. No humanization — use only when the original API's `/type`/`/click` fail.
