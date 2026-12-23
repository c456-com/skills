# C456 CLI 命令速查

> 从 c456-cli SKILL.md 拆出的完整命令清单；按需查阅。

## 配置

- `c456 config set-key <token> [-g]` / `set-url <url> [-g]` / `show [-g]` / `reset [-g] [-f]`（`-g` = 仅全局 `~/.config/c456`；默认 = 项目 `.c456-cli`）

## 技能 `skill`

- `c456 skill install [[skillIds...]] [--with-wiki] [-C <cwd>] [-g] [-a <agent>] [--copy]`（仅 `npx skills add`；无参数且为 TTY 时多选菜单；传 `skillIds` 免交互；`--with-wiki` 时装 llm-wiki-domains、c456-llm-wiki 与 c456-cli）

## 浏览器（系统 Chrome + CDP）

- `c456 browser start [-p 端口]` · `stop` · `status`（持久 profile 默认 `~/.cache/c456-cli/chrome-profile`）
- `c456 screenshot <url> [-o <path>] [--full-page] [--viewport 1280x720] [--wait-after-load ms] [--no-reuse] [--keep-github-files-table]`（默认 **`--wait-after-load 3000`**；**github.com** 默认隐藏 README 上方文件表格；**产品官网介绍勿加 `--full-page`**）

## 收录 `intake`

- 新建（AI 自动识别）：`c456 intake new [-u <url>] [--hint signal|tool|channel|playbook] [-t 标题] [--body-file <path>]`
- 新建工具（手动指定）：`c456 tool new -u <url> -t <标题> [--auto-resolve-url] [--body-file <path>]`（profile_data 结构见 [intake-profile-data-quickref.md](intake-profile-data-quickref.md)）
- 新建信号（手动指定）：`c456 signal new -t "标题" [--description "摘要"] --body-file <path>`
- 新建渠道（手动指定）：`c456 channel new ...`（渠道同上支持 `--description`）
- 查看 / 更新 / 删除 / 列表：`c456 intake show <id>` · `c456 intake update <id> …` · `c456 intake delete <id> [-f]` · `c456 intake list [-k] [-q] [-p 页] [-n 每页]`

## 搜索 `search`

- `c456 search signals -q "..." [-k kind] [-l n]`
- `c456 search playbooks -q "..." [-l n]`

## 打法 `playbook`

- 新建：`c456 playbook new -t "标题" [--description "摘要"] --body-file <path> [--ref-intake id …] [--ref-playbook id …]`
- 更新：`c456 playbook update <id> [-t 新标题] [--description "摘要"] [--body-file <path>]`（也支持 `--publish` / `--published` / `--featured` / `--favorited`）

## 讲解 `walkthrough`

- 新建：`c456 walkthrough new …` · 更新：`c456 walkthrough update <id> --body-file <path> [--summary-file <path>]` · 另有 `show` / `list` / `delete`

## 素材库 `asset`

- `c456 asset upload -f <path>` · `list` · `show <id>` · `update <id> --filename <名>` · `delete <id>` · `refresh-markdown` · `fingerprint`

## 资料 `fetch`

- `c456 fetch profile -u <url> -p <profile_id>`（`profile_id` 必填）

`profile_id` 类型含义：
- `link_product`：产品/官网等普通链接页
- `package_registry`：软件包页（npm、RubyGems 等）
- `github_origin`：代码仓库（GitHub/GitLab/Gitee）
- `social_account`：社交账号主页/频道
