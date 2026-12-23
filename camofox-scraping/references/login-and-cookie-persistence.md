# 登录流程与 Cookie 持久化

**Do NOT script credential entry.** The user enters credentials manually in the visible browser:

```
1. Agent: Create tab, navigate to login page
2. User:  Enter username/password in the visible window
3. User:  Tell agent "done"
4. Agent: Export that tab's cookies, append to the combined file
5. Agent: Close visible window, continue without CAMOFOX_INTERACTIVE
```

Cookies are kept in a **single combined file** per userId at `~/.camofox/{userId}-cookies.json`（agent 侧累积：一个文件里同时含多个已登录站点的 cookie）。v1.17 **没有** `save-cookies` / `restore-cookies` 端点，导出与导入都是 agent 侧行为：

```bash
# 导出（agent 侧）：从该 tab 取 cookies，追加进合并文件
curl -s "http://localhost:9377/tabs/$TAB_ID" -H "Content-Type: application/json"
# → data 里含该 tab 的 cookies；agent 追加写 ~/.camofox/researcher-cookies.json

# 导入（新浏览器实例、需要已登录态时）：
# ⛔ 旧写法 /tabs/$TAB_ID/restore-cookies 已不存在
curl -s -X POST "http://localhost:9377/sessions/researcher/cookies" \
  -H "Content-Type: application/json" \
  -d "{\"cookies\": $(cat ~/.camofox/researcher-cookies.json)}"
# 约束：数组；每条必含 name/value/domain；单次上限 500；未配 CAMOFOX_API_KEY 时仅 loopback+非生产
# 导入后刷新页面，cookie 生效
```

**Key details:**

- `document.cookie` cannot read httpOnly cookies — always use the API endpoints
- `launchPersistentContext()` does NOT work with Camoufox binary on macOS — manual export/import is required
- 合并文件方案意味着**一次导入**即可同时恢复所有已登录站点
