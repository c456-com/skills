---
name: c456-llm-wiki
description: "C456 LLM Wiki 同步：把 llm-wiki 页面发布到 C456、维护引用型镜像与版本绑定、拉回内容或处理 orphan_local；当用户要同步 wiki 与 c456.com 时使用。"
version: 1.5.2
related_skills:
  - llm-wiki
  - c456-cli
  - c456-sync
  - llm-wiki-domains
---

# C456 LLM Wiki — C456 双向同步

## 架构依赖

本技能是仓库 `llm-wiki` 的 **C456 同步扩展层**，不提供新的知识库方法论；标准摄取、查询、索引、日志、health-check 仍遵循 `llm-wiki`。多领域项目可再叠加 `llm-wiki-domains`。

**前置依赖：**
- 必须安装 `llm-wiki`；本技能只负责 C456 特有功能。
- 使用 `domains/<name>/` 多领域结构时，配合 `llm-wiki-domains` 做领域路由。
- 发布、更新、拉取线上内容时配合 `c456-cli`；准备对外正文或 `--body-file` 前配合 `c456-sync`。
- （可选/未安装：`llm-wiki-versioned` 上游有源但本机未安装）引用型镜像可绑定具体 wiki 版本或 snapshot，判断线上内容是否落后；不启用不影响本技能。

## 核心思想

在 `llm-wiki` 知识库旁增加 `c456-sync/` 镜像层，处理本地 wiki 与 c456.com 之间的发布、拉取、更新和冲突。`wiki/` 承担长期知识网络，`c456-sync/` 承担线上目录、名称、远端 ID、同步状态和必要正文。

`c456-sync/` 是可插拔插件层：已有 `llm-wiki` 可之后再接入；不需要时整个忽略/移除也不污染核心 `wiki/` schema。多领域项目中每个领域可独立拥有自己的 `c456-sync/` 与映射，根层只做跨领域导航。

## 必读：仓库根 `AGENTS.md`

- **§1.2**：c456-wiki 定位、目的、受众（收集整理 → 对外分享 → 帮互联网读者选择高价值工具与方案）。
- **§1.3**：`c456-sync/` 与 C456 上行正文的六条原则——**准确性、可读性、整洁性、逻辑性、推荐性、推广性**（与 `wiki/` 分工：镜像层单篇自洽、面向陌生读者）。
- **§6.5**：远端记录已删、本地 `c456-sync` / `meta` / `wiki` 仍在（**orphan_local**）——**先列清单、用户确认后再删或归档**，禁止自动删除。

**冷启动 / 初始化目录时**：先打开仓库根 `AGENTS.md`，确认已含 §1.2–1.3 与 §6.5（缺失先补全再建 `c456-sync/` 或首次 Ingest）；旧模板仅有 §1.2–1.3 时至少补 §6.5。可在首条 `wiki/log.md` 注明「已对齐 §1.2–1.3 / §6.5」。

任何写入 `c456-sync/`、或组装将交给 `c456 intake` / `c456 playbook` / `c456 walkthrough` 的正文前，重读 **§1.3** 自检；Walkthrough 另见 `c456-sync` 与 `c456-cli` 的 content-syntax §3（正文勿嵌本页录屏）。

## 扩展结构

```
raw/                  ← llm-wiki 原始素材层，保持可追溯
wiki/                 ← llm-wiki 知识层，长期维护和互联
c456-sync/            ← C456 镜像层，面向线上读者的单篇正文
c456-sync/meta.yml    ← C456 ID 与本地文件的映射索引
AGENTS.md / SCHEMA.md ← 本地 schema 与同步规则
```

```
.
├── raw/
│   ├── articles/  books/  papers/  transcripts/
│   ├── assets/  work/
├── c456-sync/
│   ├── meta.yml
│   ├── signal/  tool/  channel/  playbook/  walkthrough/
├── wiki/
│   ├── purpose.md  overview.md  index.md  log.md
│   ├── sources/  entities/  concepts/  comparisons/
│   ├── threads/  queries/  _meta/
└── AGENTS.md
```

多领域项目里上述结构可出现在 `domains/<domain-name>/` 下，各自独立。

| 层级 | 谁维护 | 用途 | 与 C456 关系 |
| --- | --- | --- | --- |
| `raw/` | 用户放入 | 原始素材 | 上行时作为内容来源 |
| `c456-sync/` | AI 同步 | C456 镜像或引用描述 | 与线上目录和名称一一对应 |
| `wiki/` | AI 生成 | 提炼后的知识库 | 多对多映射 |

**关键原则**：`c456-sync/` 与 `wiki/` 之间不用 symlink，关联靠 Frontmatter 引用 + `c456-sync/meta.yml`；同步状态属于插件层，不属于核心 wiki schema。

## 镜像模式：reference 与 body

- **引用模式 `sync-mode: reference`**：内容直接来自某个 wiki 页面时，`c456-sync/<kind>/<slug>.md` 只保存 C456 frontmatter、线上路径/名称和 `source-wiki-path`，正文写简短引用说明。发布时从 `source-wiki-path` 读取并转换正文。
- **正文模式 `sync-mode: body`**：需要面向外部读者单独改写、拼接多页、或从线上拉回尚未进 wiki 的内容时，镜像保存完整对外正文。

正文模式视同**对外读者可读版本**：事实可核对、结构清晰、有推荐结论与诚实边界、CTA 明确（细节见 `AGENTS.md` §1.3）。引用模式则检查源 wiki 页面能否转换为合格对外正文。

## 页面类型与 C456 Frontmatter

页面类型遵循 `llm-wiki`（`sources/`、`entities/`、`concepts/`、`comparisons/`、`threads/`、`queries/`、`_meta/`）。准备上行或拉回的页面可补充 `c456-kind`、`c456-title`、`c456-summary`、`c456-id`、`c456-status`、`c456-sync-path`、`c456-sync-mode`、`c456-source-version` 字段；**上行必须写 `c456-title` 与 `c456-summary`**。

字段定义、示例、引用型镜像与版本化 YAML、`wiki/index.md` / `wiki/log.md` / `c456-sync/meta.yml` 规范见 `references/schema-fields.md`。

**链接规范**：Obsidian Wikilink `[[page-name]]`（不带 `.md`），页面标题用 `# Title`。

## 知识提取边界

摄取、查询、检查、书籍逐章提取、图片理解、wiki 页面维护优先交给 `llm-wiki`、`book-extract`、`llm-wiki-book`。本技能只在以下环节介入：

- 判定资料对应的 C456 类型（介绍工具用法 → `tool`；作者/频道 → `channel`；step-by-step → `walkthrough`；策略/框架 → `playbook`；其余 → `signal`）
- 生成/更新 `c456-sync/` 镜像正文或引用型镜像描述
- 补充 `c456-title`、`c456-summary`、`c456-kind`、`c456-status`
- 维护 `c456-sync/meta.yml`
- 调用 `c456-cli` 发布、更新或拉取远端内容
- 处理冲突、远端删除和 `orphan_local`

### Ingest 后的 C456 扩展

先按 `llm-wiki` 完成定位、分析、写入、索引、日志；需要进入 C456 发布或镜像时再执行：

1. **验证基础信息**：用户给的仓库名/账号/URL 可能不准（如 `lan` 实际是 `ian`），用 GitHub API 或访问候选 URL 验证后再用。
2. 判定 C456 类型。
3. 选择或创建对应 `c456-sync/<kind>/...md`，保持线上目录和 slug。
4. 判断镜像模式：内容直接来自单页 → 优先 `reference`；需外部化改写、组合多页或下行拉回 → `body`。
5. 在来源摘要页或目标 wiki 页补 `c456-title`、`c456-summary`、`c456-kind`、`c456-status`、`c456-sync-mode`。
6. 维护 `c456-sync/meta.yml`：本地 wiki 页、镜像文件、远端 ID、checksum、模式和状态。
7. 更新 `wiki/index.md` 与 `wiki/log.md`，说明本次 C456 同步关系。

### Query 中的 C456 信息

查询按 `llm-wiki` 执行；涉及线上状态时额外读 `c456-sync/meta.yml`、相关 wiki 页的 `c456-*` frontmatter、对应 `c456-sync/<kind>/...md`，必要时用 `c456-cli` 取远端最新状态。

### Lint / Health-check 中的 C456 检查

通用检查交给 `llm-wiki`；本技能额外查：① `c456-sync/` 孤立镜像（无对应 wiki 页或远端 ID）；② `meta.yml` 指向不存在的本地文件；③ 已发布内容缺 `c456-id` / `c456-kind` / `c456-title` / `c456-summary`；④ 远端删除形成 `orphan_local` 且等待确认；⑤ `reference` 模式有有效 `source-wiki-path` 且源文件存在；⑥ 启用 `llm-wiki-versioned` 时 `source-wiki-version` / `source-wiki-snapshot` 是否落后当前 wiki 版本；⑦ `body` 正文是否符合 `c456-sync`。

## 内容类型映射

| C456 类型 | 含义 | 常见 raw 来源 | 常见 wiki 映射 | `c456-sync/` 路径 |
| --- | --- | --- | --- | --- |
| **signal** | 信息片段 | articles/, papers/, transcripts/, work/ | wiki/sources/, wiki/threads/ | c456-sync/signal/ |
| **tool** | 工具/软件 | articles/, work/ | wiki/entities/, wiki/comparisons/ | c456-sync/tool/ |
| **channel** | 频道/账号 | articles/, transcripts/, work/ | wiki/entities/, wiki/sources/ | c456-sync/channel/ |
| **playbook** | 方法论/框架 | books/, papers/, work/ | wiki/concepts/, wiki/threads/ | c456-sync/playbook/ |
| **walkthrough** | 教程 | articles/, transcripts/, work/ | wiki/threads/, wiki/queries/ | c456-sync/walkthrough/ |

## 发布工作流（上行）

1. 扫描带 `c456-kind` 但缺 `c456-id` 或 `status: draft` 的页面。
2. 读对应 `c456-sync/<kind>/<slug>.md` 判断 `sync-mode`：`reference` 从 `source-wiki-path` 读源页生成正文，`body` 直接用镜像正文。
3. **格式自检**：加载 `c456-sync`，确保无 `#` 一级标题、无制作备忘（仓库路径/截图命令/asset ID 解释）、无 `## 总结` / `## TL;DR` 标签式二级标题；核心判断写首节正文段落。
4. 转 Markdown 为 C456 线上正文（移除 Wikilink、Frontmatter），写 `.tmp/` 经 `--body-file` 传入。
5. 选命令：signal/tool/channel → `c456 intake new -k <kind>`；playbook/walkthrough → `c456 playbook new`。
6. 回填 `c456-id`、`c456-status: published` 与源版本/checksum，记 `wiki/log.md`。
7. 更新已有内容用 `c456 intake update <id>` / `c456 playbook update <id>`，不重复新建。

## 引用、版本与拉回

- **引用型镜像**只存元数据、远端状态、引用关系和必要说明，正文来自源 wiki 页（除需改写/组页改用 `body`）。发布时记录源版本：启用 `llm-wiki-versioned` 优先 `source-wiki-version`（必要时 `source-wiki-snapshot`），否则记 `source-wiki-sha256`。
- **版本漂移**：发现当前 wiki 版本领先线上或 hash 不一致时，**不自动更新线上**；先提示差异，用户确认后再 `update` 并回填版本/hash；暂不同步保留 `c456-status: outdated` 并记日志。
- **后接入拉回**：只建 `c456-sync/` 插件层不动 `wiki/`；先拉远端清单写入镜像（`sync-direction: pull`、`sync-mode: body`），再匹配既有 wiki 页、更新 meta、低置信度由用户确认关联，最后按 `llm-wiki` ingest 并记 `c456-down-ingest`。远端内容先进镜像层，不直接覆盖 `wiki/`。
- **orphan_local**：见 `AGENTS.md` §6.5——先列清单、用户明确确认后再删/归档/去幽灵 id/重发。

完整步骤、字段示例与规则见 `references/sync-workflows.md` 与 `references/schema-fields.md`。

### 状态流转

```
draft → publishing → published → outdated → published
                                    ↘ conflict
```

## 产品录入调研（Enrichment）

录入 tool 产品时信息不完整（如仅给 GitHub URL）→ 主动上网调研补充官网、包管理器、GitHub 元数据（stars/license/语言）、产品描述、核心功能、安装方式；交叉验证官网与 GitHub 对应关系，再填入 raw / c456-sync / wiki 并按标准 Ingest 发布。调研来源表、数据填充规则、Rails 示例见 `references/enrichment.md`。

## 产品方案讨论

本地 Wiki 与 C456 SaaS 前端仓库的统一演进讨论主本：`wiki/threads/c456-llm-wiki-产品方案讨论.md`。续写时 append 该文件 §10「讨论记录」并更新 `wiki/log.md`。详见 `references/enrichment.md`。

## 参考

- 字段、镜像示例、特殊文件：`references/schema-fields.md`
- 上行/版本化/拉回/双向同步细则：`references/sync-workflows.md`
- 产品调研与数据补充：`references/enrichment.md`
- 通用知识库协议：`llm-wiki` 技能；多领域路由：`llm-wiki-domains` 技能
- 对外正文格式：`c456-sync` 技能；线上操作：`c456-cli` 技能
