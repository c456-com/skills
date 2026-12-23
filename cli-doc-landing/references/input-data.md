# 输入数据字段

| Field | Required | Description |
|-------|----------|-------------|
| `cli_name` | ✅ | The CLI command name (e.g. `yxer`, `c456`, `hermes`) |
| `cli_subtitle` | ✅ | One-line value proposition |
| `cli_description` | ✅ | 1-2 sentence description of what the CLI does |
| `badge_text` | ✅ | Badge label (e.g. "蚁小二 CLI for Agent", "c456 CLI") |
| `install_code` | ✅ | The primary install command to show in the terminal window |
| `install_instructions` | ✅ | Text explaining how/when to install |
| `links` | ✅ | Array of `{label, url}` — e.g. API Key, Download, Source |
| `features` | ✅ | Array of `{icon: 'lucide-icon-name', title, description}` (4 recommended) |
| `agent_tools` | ✅ | Array of tool names (e.g. Codex, Cursor, Claude Code) |
| `domains` | ✅ | Array of `{icon, title, description}` — business domain cards (9 recommended) |
| `steps` | ✅ | Array of `{number, command}` — the numbered workflow steps (7 recommended) |
| `commands` | ✅ | Array of `{label, command}` — command reference table |
| `faq` | ✅ | Array of `{question, answer}` — FAQ items |
| `cta_heading` | ✅ | CTA section heading |
| `cta_description` | ✅ | CTA section description |
| `cta_buttons` | ✅ | Array of `{label, url, primary: bool}` |
| `color_theme` | Optional | Override color scheme (see `templates.md` §2) |
