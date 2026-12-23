# 同步工作流展开：发布、版本化、拉回与双向同步

## 发布工作流（上行，完整步骤）

1. 扫描带 `c456-kind` 但缺 `c456-id` 或 `status: draft` 的页面
2. 读取对应 `c456-sync/<kind>/<slug>.md`，判断 `sync-mode`。
3. 若为 `reference`，从 `source-wiki-path` 读取源 wiki 页面生成发布正文；若为 `body`，直接使用镜像文件正文。
4. **格式自检**：发布正文前，先加载 `c456-sync` 技能。正文必须符合对外格式规范——无 `#` 一级标题、无制作备忘（仓库路径/截图命令/asset ID 解释）、无 `## 总结` / `## TL;DR` 等标签式二级标题；核心判断写在首节正文段落中。
5. 转换 Markdown 为 C456 富文本格式（移除 Wikilink、Frontmatter）
6. 选择命令：signal/tool/channel → `c456 intake new -k <kind>`；playbook/walkthrough → `c456 playbook new`
7. 正文写入 `.tmp/`，通过 `--body-file` 传入 CLI
8. 回填 ID 到 Frontmatter `c456-id`，改 `c456-status: published`，并记录发布时的源 wiki 版本或 checksum
9. 记录日志到 `wiki/log.md`

更新已有内容：用 `c456 intake update <id>` 或 `c456 playbook update <id>`，不重复新建。

## 引用型镜像规则

- `c456-sync/` 的目录和文件名跟随 C456 线上类型与 slug，而不是 wiki 页面分类。
- `source-wiki-path` 使用相对当前知识库根目录的路径。
- 引用型镜像不复制正文；只保存发布元数据、远端状态、引用关系和必要说明。
- 若需要对 C456 正文做与 wiki 不同的营销化改写、组合多页或删减敏感内容，改用 `sync-mode: body`。
- 发布时记录源 wiki 版本。若启用了 `llm-wiki-versioned`，优先记录 `source-wiki-version`，必要时记录 `source-wiki-snapshot`；否则计算并记录 `source-wiki-sha256`。
- 后续源 wiki 变化但 C456 未更新时，标记 `c456-status: outdated`，并提示用户是否同步到线上。

## 版本化引用（配合 llm-wiki-versioned，可选/未安装）

- `source-wiki-version` 表示 C456 线上内容对应的 wiki 页面版本。
- `source-wiki-snapshot` 可选；当发布内容必须严格追溯到某次历史快照时填写。
- 如果当前 `source-wiki-path` 的 frontmatter `version` 大于 `source-wiki-version`，或当前文件 hash 与 `source-wiki-sha256` 不一致，说明本地知识已更新而 C456 线上仍是旧内容。
- 发现版本漂移时，不自动更新线上；先向用户提示差异，并询问是否执行 `c456 intake update <id>` / `c456 playbook update <id>`。
- 用户确认同步后，从当前 wiki 页面重新生成正文，发布成功后更新 `source-wiki-version`、`source-wiki-snapshot`、`source-wiki-sha256`、`c456-status: published` 和 `c456-sync/meta.yml`。
- 如果用户选择暂不同步，保留 `c456-status: outdated`，并在 `wiki/log.md` 记录“本地版本已领先线上”。

### 与 `llm-wiki-versioned` 配合（可选/未安装）

- 未启用版本化时：引用型镜像用 `source-wiki-sha256` 判断源 wiki 是否变化。
- 已启用版本化时：引用型镜像优先用 `source-wiki-version` 判断线上内容对应哪个 wiki 版本，必要时用 `source-wiki-snapshot` 指向发布时的快照。
- 普通查询仍只看当前 wiki；只有用户要追溯“发布时的旧版本”或做 C456 线上差异检查时，才读取 `.versioned/`。
- 发现当前 wiki 版本领先线上版本时，先提示“本地已有新版本，C456 线上仍是 vN”，再让用户选择同步、保持线上旧版或查看 diff。

## 后接入同步（从 C456 拉回本地）

当本地已经有 `llm-wiki`，用户之后才决定接入 C456，或用户已经在 C456 上发布过内容，需要拉回本地时：

1. **初始化插件层**：只创建 `c456-sync/`、`c456-sync/meta.yml` 和五类镜像目录；不要改动既有 `wiki/` 结构。
2. **拉取远端清单**：通过 `c456-cli` 获取 C456 线上 signal/tool/channel/playbook/walkthrough 列表和详情。
3. **先写镜像**：把远端正文保存为 `c456-sync/<kind>/<slug>.md`，Frontmatter 记录 `c456-id`、`c456-kind`、`remote-updated-at`、`checksum`、`sync-direction: pull`、`sync-mode: body`。
4. **匹配既有 wiki**：用标题、URL、实体名、来源链接和正文关键词搜索 `wiki/`，找到可能的 `local-wiki-source`、`local-wiki-entities`、`local-wiki-concepts`。
5. **更新 meta**：在 `c456-sync/meta.yml` 记录远端 ID、镜像路径、候选 wiki 页面、匹配置信度、同步方向和时间戳。
6. **用户确认关联**：低置信度或一对多匹配时，先列出候选关系让用户确认，避免把线上内容误并入错误知识页。
7. **按 llm-wiki 摄取**：若远端内容包含本地 wiki 还没有的知识，再按 `llm-wiki` 的 ingest 流程生成来源摘要、实体、概念、线索或查询页。
8. **记录日志**：在 `wiki/log.md` 追加 `c456-down-ingest`，说明拉回了哪些远端内容、建立了哪些映射、哪些条目仍待确认。

**原则**：下行同步先保护本地知识库。远端内容先进入 `c456-sync/` 镜像层，不直接覆盖 `wiki/` 页面；是否摄取进知识层由 `llm-wiki` 流程和用户确认决定。

## 双向同步

**c456-sync/ 目录**：作为 C456 镜像层，按五类型分目录存储。`reference` 模式保持线上目录与元数据，正文来自 wiki；`body` 模式保存独立对外正文。从线上拉回后的内容默认是 `body` 模式，之后可在用户确认后改为引用某个 wiki 页面。

## 远程已删、本地仍存（orphan_local）

见仓库根 **`AGENTS.md` §6.5**：须先向用户输出 **待删除/待处理清单** 并取得 **明确确认** 后，方可删除 `c456-sync/` 或调整 `wiki/` 与 `c456-sync/meta.yml`；可选路径含删镜像、wiki 归档、`meta` 去幽灵 id、或 `intake new` 重发。
