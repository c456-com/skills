# REST API 用法示例

Always pass `userId` in the **request BODY**, not query string:

```bash
# Create tab
TAB=$(curl -s -X POST http://localhost:9377/tabs \
  -H "Content-Type: application/json" \
  -d '{"userId":"researcher","sessionKey":"s1"}')
TAB_ID=$(echo "$TAB" | python3 -c "import sys,json;print(json.load(sys.stdin).get('tabId',''))")

# Navigate (userId in body)
curl -s -X POST http://localhost:9377/tabs/$TAB_ID/navigate \
  -H "Content-Type: application/json" \
  -d '{"userId":"researcher","url":"https://example.com"}'

# ⛔ Screenshot 是例外：GET + userId 走 QUERY（不是 body），可选 fullPage
curl -s -o shot.png "http://localhost:9377/tabs/$TAB_ID/screenshot?userId=researcher"
curl -s -o full.png "http://localhost:9377/tabs/$TAB_ID/screenshot?userId=researcher&fullPage=true"
# 实测：viewport 1280x799 ≈ 105KB；fullPage 1280x2086 ≈ 277KB
# 其它 GET 端点同样把 userId 放 query：/tabs · /tabs/:tabId/stats · /links · /images · /downloads

# Read structure（拿到可点元素的 ref 编号，click 用它）
curl -s "http://localhost:9377/tabs/$TAB_ID/snapshot?userId=researcher"

# Type — uses Playwright's humanized input (character-by-character with latency)
curl -s -X POST "http://localhost:9377/tabs/$TAB_ID/type" \
  -H "Content-Type: application/json" \
  -d '{"userId":"researcher","selector":"#sign_in_form_login","text":"user@example.com"}'

# Click — uses Playwright's humanized mouse movement
# ⛔ 实测（2026-09-25）：click **只支持 ref**，用 selector 会返 HTTP 422。
# ref 来自 snapshot，且**每次 snapshot 后会变**——用前先重新 snapshot。
curl -s -X POST "http://localhost:9377/tabs/$TAB_ID/click" \
  -H "Content-Type: application/json" \
  -d '{"userId":"researcher","ref":"e4"}'

# Type — ⛔ 必须带 ref 或 selector，只给 text 会返 HTTP 400
curl -s -X POST "http://localhost:9377/tabs/$TAB_ID/type" \
  -H "Content-Type: application/json" \
  -d '{"userId":"researcher","selector":"input[type=password]","text":"...","submit":true}'
#   字段：ref | selector（二选一必填）、text、mode(fill|keyboard)、delay、submit

# Close tab
curl -s -X DELETE "http://localhost:9377/tabs/$TAB_ID" \
  -H "Content-Type: application/json" \
  -d '{"userId":"researcher"}'
```
