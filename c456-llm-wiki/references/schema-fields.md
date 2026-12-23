# C456 Frontmatter 扩展、镜像示例与特殊文件

## 页面类型

页面类型遵循 `llm-wiki`：`sources/`、`entities/`、`concepts/`、`comparisons/`、`threads/`、`queries/`、`_meta/`。本技能不改变页面分类，只在需要同步 C456 时补充 C456 字段。

## C456 Frontmatter 扩展

准备上行或已从 C456 拉回的 wiki 页面，可补充：

- `c456-kind`: `signal | tool | channel | playbook | walkthrough`
- `c456-title`: 上行 C456 的标题
- `c456-summary`: 上行 C456 的列表/卡片摘要
- `c456-id`: 发布后回填的远端 ID
- `c456-status`: `draft | published | outdated | conflict`
- `c456-sync-path`: 对应 `c456-sync/<kind>/...md`
- `c456-sync-mode`: `reference | body`
- `c456-source-version`: 发布到 C456 时引用的 wiki 当前版本（启用 `llm-wiki-versioned` 时优先写）

来源摘要页 `wiki/sources/` 通常最适合承载 `c456-title` 与 `c456-summary`；实体、概念、线索、比较、查询页也可以在需要直接发布时添加这些字段。

## 上行 frontmatter 示例

收录五种 C456 类型并准备**上行**时，须在 Frontmatter 中写明 **`c456-title`** 与 **`c456-summary`**，作为同步到 C456 的展示标题信息（与页面正文的一级标题 `# Title` 区分，避免与通用 `title` 字段混淆）。

- **`c456-title`**：主标题（单行，对应 CLI/API 的标题字段）。
- **`c456-summary`**：紧跟标题语义的一句简短说明，用于列表/卡片上的补充展示；上行时与 `c456-title` 一并交给 Agent 或写入请求（具体拼接格式以当次 CLI/API 为准）。

**这句简短描述叫什么**：若强调「从属于主标题的补充短语」，中文常用 **副标题**，英文 **subtitle**；若强调「一句话概括、列表摘要」，产品与 API 语境常用 **摘要**，英文 **summary**（C456 Intake 卡片上与标题配对展示的也是 summary）。营销语境也可称 **标语 / tagline**。本规范 Frontmatter 使用字段名 **`c456-summary`**，语义与上述「摘要」对齐。

```yaml
---
type: source
c456-kind: signal      # signal | tool | channel | playbook | walkthrough
c456-title: "主标题"
c456-summary: "一句简短描述，用作上行列表/卡片摘要（副标题语义）"
c456-sync-mode: reference
c456-source-version: 3
c456-id: 42            # 发布后回填
c456-status: draft     # draft | published | outdated | conflict
date: 2026-05-08
---
```

## 引用型镜像示例

当用户要把知识库中的某个页面直接发布到 C456，例如把 `wiki/entities/andrej-karpathy.md` 作为 C456 的 `channel` 发布时，默认使用引用型镜像：

```text
c456-sync/
└── channel/
    └── andrej-karpathy.md
```

`c456-sync/channel/andrej-karpathy.md` 示例：

```yaml
---
c456-kind: channel
c456-title: "Andrej Karpathy"
c456-summary: "AI 研究者、教育者与 LLM Wiki 方法提出者"
c456-id:
c456-status: draft
sync-mode: reference
source-wiki-path: wiki/entities/andrej-karpathy.md
source-wiki-version: 3
source-wiki-snapshot:
source-wiki-sha256:
remote-slug: andrej-karpathy
---

本文发布内容引用自 `wiki/entities/andrej-karpathy.md`。

发布前请从 `source-wiki-path` 读取源页面，按 `c456-sync` 转换为 C456 对外正文。
```

## 版本化引用示例

如果当前知识库启用了 `llm-wiki-versioned`，引用型镜像可以指定发布时绑定的源版本：

```yaml
---
sync-mode: reference
source-wiki-path: wiki/entities/andrej-karpathy.md
source-wiki-version: 3
source-wiki-snapshot: wiki/.versioned/entities/andrej-karpathy.md/v3-2026-07-08.md
source-wiki-sha256: "..."
c456-status: published
---
```

## 特殊文件规范

### `wiki/index.md`

内容导向的目录，每页一行摘要 + 链接。按分类组织。每次 Ingest 后更新。

### `wiki/log.md`

时间导向的追加日志。条目格式：`## [YYYY-MM-DD] 操作类型 | 标题/简述`
操作类型：`ingest`、`query`、`lint`、`update`、`create`、`c456-publish`、`c456-down-ingest`、`c456-conflict`
保持 append-only。

### `c456-sync/meta.yml`

C456 ↔ 本地映射总索引。记录每个 C456 ID 的 `sync_path`、`sync_mode`、`source_wiki_path`、`source_wiki_version`、`source_wiki_snapshot`、`wiki_pages[]`、状态、时间戳、checksum。AI 在同步操作中自动维护。

## 同步关系与双向索引

**关联方式**：`c456-sync/` 文件 Frontmatter 标注 `source-wiki-path`、`source-wiki-version`、`source-wiki-snapshot`、`local-wiki-source`、`local-wiki-entities` 等字段；`wiki/` 页面 Frontmatter 只保留轻量引用，如 `c456-id`、`c456-kind`、`c456-sync-path`、`c456-sync-mode`、`c456-source-version`；`c456-sync/meta.yml` 记录完整总索引。

**双向索引**：`wiki/index.md` 中已发布条目可标注 `[c456:#id]`。C456 正文可保留回链到本地 Wiki 的链接。

**关联方式**：不用 symlink，关联通过 Frontmatter 引用 + `c456-sync/meta.yml` 实现。C456 同步状态属于插件层，不属于核心 wiki schema。
