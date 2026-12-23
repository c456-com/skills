# 多站点账号盘点与登录工作流

For multi-site research, follow this four-step process:

## Step 1: Assess Login Requirement

For each target site, determine if login is needed:

- **Content gated** (知乎评论区、小红书正文) → need login
- **Read-only accessible** (V2EX、GitHub Issues、G2) → no login needed
- **API accessible** (X/Twitter via xurl) → no login needed for search

Group sites into: `must login` / `no login needed` / `unknown`.

## Step 2: Review Accounts with User

Present the `must login` list to the user. Ask which they have accounts for.

## Step 3: Guide Login One by One (Keep Same Window)

For each site the user has an account for:

1. Tab already open on previous login? Create a **new tab** (`POST /tabs`) in the same visible browser instance
2. Navigate to login page (`POST /tabs/:tabId/navigate`)
3. User enters credentials manually in the visible Firefox window (passwords never touch agent)
4. User says "done"
5. Agent exports that tab's cookies and appends them to `~/.camofox/{userId}-cookies.json`（agent 侧自管累积）
6. Create next tab → repeat until all sites logged in

**Do NOT close the browser between logins.** A single visible CamoFox window handles all login sessions. Closing and reopening forces a new browser launch.

## Step 4: Automated Research

Once all cookies are saved, switch to headless mode and begin automated research:

**Close the visible window:**

1. Close all login tabs via `DELETE /tabs/:tabId`
2. Kill the visible-window server: `process(action='kill')` (or Ctrl-C)
3. Restart without `CAMOFOX_INTERACTIVE=desktop`（回到默认 `off`）
4. 导出的 cookie 文件 persists at `~/.camofox/researcher-cookies.json` across restarts

**Create logged-in tabs:**

```bash
# Create tab
TAB=$(curl -s -X POST http://localhost:9377/tabs \
  -H "Content-Type: application/json" \
  -d '{"userId":"researcher","sessionKey":"s1"}')
TAB_ID=$(echo "$TAB" | python3 -c "import sys,json;print(json.load(sys.stdin).get('tabId',''))")

# Navigate to target domain (must match the domain where cookies were saved)
curl -s -X POST "http://localhost:9377/tabs/$TAB_ID/navigate" \
  -H "Content-Type: application/json" \
  -d '{"userId":"researcher","url":"https://www.xiaohongshu.com/explore"}'

# Restore saved cookies
# ⛔ v1.17 已无 /tabs/:tabId/restore-cookies（该端点不存在）；改为导入 session
curl -s -X POST "http://localhost:9377/sessions/researcher/cookies" \
  -H "Content-Type: application/json" \
  -d "{\"cookies\": $(cat ~/.camofox/researcher-cookies.json)}"
# 约束：cookies 必须是数组；每条必含 name / value / domain；单次上限 500 条。
#       未配 CAMOFOX_API_KEY 时仅放行「非生产 + loopback」，否则 403。

# Refresh page to apply cookies
curl -s -X POST "http://localhost:9377/tabs/$TAB_ID/navigate" \
  -H "Content-Type: application/json" \
  -d '{"userId":"researcher","url":"https://www.xiaohongshu.com/explore"}'
```

Then run full channel traversal with original API endpoints for each site.
