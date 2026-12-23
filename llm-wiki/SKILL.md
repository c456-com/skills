---
name: llm-wiki
description: "LLM Wiki 知识库：用互联 Markdown 摄取资料、建立概念/实体页、搜索查询并维护知识库；当用户要建知识库、归档资料或查询已有 wiki 时使用（多领域用 llm-wiki-domains）。"
version: 1.3.1
tags:
  - wiki
  - knowledge-base
  - research
  - notes
  - markdown
  - llm-wiki
  - ingest
  - search
  - query
  - rag-alternative
---

# LLM Wiki — 卡帕西知识库方法论

本技能将 Andrej Karpathy 提出的 LLM Wiki 思路蒸馏为平台无关的知识库工作流：用一组互联 Markdown 文件沉淀长期知识，而不是每次查询时临时重新检索、重新总结。

它不依赖 Hermes Agent 的命令、环境变量或运行时约定。它只定义一套适合任意 AI Agent 执行的知识摄取、搜索、整理和维护协议。

## 何时使用

当用户出现以下意图时使用本技能：

- 要创建、启动或维护个人/团队知识库
- 要把文章、论文、书籍、访谈、网页、会议记录等资料摄取进知识库
- 要基于已有 wiki 查询、综合、对比或追溯来源
- 要检查 wiki 的健康度，例如孤立页面、断链、索引缺失、矛盾内容
- 提到 Karpathy LLM Wiki、Markdown 知识库、互联笔记、长期研究笔记

## 读取索引

| 需要什么 | 读取 |
|---|---|
| `SCHEMA.md`、`purpose.md` 模板，raw frontmatter、日志格式 | `references/templates.md` |
| 定位流程、新建 wiki、摄取、查询、检查、归档删除、索引规模化、可选工具 | `references/workflows.md` |

## 核心思想

传统 RAG 常在每次提问时临时找资料、临时总结。LLM Wiki 的思路是：资料只被深度处理一次，之后沉淀为可持续更新的 Markdown 知识网络。关键原则：

- **人负责选择方向与资料**：用户决定哪些资料值得纳入、哪些问题值得追踪。
- **AI 负责整理和维护一致性**：AI 摘要、抽取实体/概念、建立链接、更新索引、记录日志。
- **wiki 是持久产物，不是聊天记录**：有价值的综合、对比和洞察要写回页面，让后续查询继续复利。
- **raw 不改，wiki 常改**：原始资料保持不可变；综合后的 wiki 页面持续演化。
- **链接优先于文件堆叠**：用 `[[wikilinks]]` 连接实体、概念、比较和查询结果。
- **来源可追溯**：重要结论必须能回到 raw 文件或来源摘要。
- **新知识不静默覆盖旧知识**：冲突内容要显式标记、保留上下文，并等待复核。
- **Schema 管方法，Purpose 管方向**：`SCHEMA.md` 约束结构和规则；`purpose.md` 说明目标、范围、关键问题和演进中的判断。

## 推荐目录结构

```text
wiki/
├── SCHEMA.md           # 结构规则、领域边界、标签体系
├── purpose.md          # 目标、范围、关键问题、演进中的论点
├── index.md            # 内容目录：每页一行摘要
├── log.md              # 仅追加操作日志
├── overview.md         # 全局概要：当前知识地图、重要主题、主要空白
├── raw/                # 第一层：不可变源材料
│   ├── articles/  books/  papers/  transcripts/  assets/
├── sources/            # 第二层：来源摘要页，连接 raw 与 wiki 综合页
├── entities/           # 第二层：实体页（人、组织、产品、模型等）
├── concepts/           # 第二层：概念页、专业词条页、可复用方法页
├── comparisons/        # 第二层：横向对比页
├── threads/            # 第二层：持续追踪的线索页
├── queries/            # 第二层：值得保存的查询结果
└── _meta/              # 大规模 wiki 的主题地图、检查报告、维护辅助文件
```

三层职责：

| 层级 | 内容 | 规则 |
|------|------|------|
| Layer 1 | `raw/` 原始材料 | 只读、不可变，保留来源和摄取日期 |
| Layer 2 | wiki 页面 | AI 可创建和更新，必须链接、索引、记录来源 |
| Layer 3 | `SCHEMA.md` + `purpose.md` | `SCHEMA.md` 定义结构规则，`purpose.md` 定义目标、范围和关键问题 |

## 硬规则（先记住）

- **先定位再动手**：wiki 已存在时，任何摄取/查询/检查前先读 `SCHEMA.md`、`purpose.md`、`index.md`、`overview.md`（如有）、近期 `log.md`，并关键词搜索相关页面；未定位不新增/合并/查询/检查。
- **新建先问范围和目标**：领域范围要具体到可判断"纳入/不纳入"；按 `references/templates.md` 写 `SCHEMA.md`、`purpose.md`、`index.md`、`overview.md`、`log.md`。
- **两阶段摄取**：先只读分析并列出实体/概念/矛盾/建议页面/待用户判断问题，再生成/更新页面；批量摄取先通读全部输入统一抽取，再一次性更新，避免同一页反复改写。
- **不把单篇资料机械拆页**：优先沉淀可复用知识——实体、概念、比较、线索和明确查询结果；建页前先搜索，已有页面优先追加或合并。
- **raw 不可变、可追溯**：保存来源、日期、原文和 `sha256`（正文部分）；重复摄取 hash 未变则跳过，变化则标记 drift；`sources: []` 要指向真实 raw/来源摘要，重要结论标来源。
- **冲突显式保留**：新资料削弱或矛盾旧结论时比较来源日期和可信度，保留双方说法与日期，记 `contested: true` / `contradictions`，不静默覆盖。
- **每页至少 2 个出站 wikilink**（临时查询页除外）；页面超约 200 行拆分；废弃内容移到 `_archive/` 并更新索引与反链。
- **导航三件套分工**：`index.md` 是导航入口（每页一行摘要，不是全文目录）解决"有哪些页面"；`overview.md` 解决"现在知道了什么"；`purpose.md` 解决"为什么继续维护"；每次新增/更新/归档都要更新 `index.md` 并追加 `log.md`（只追加，格式见 `references/templates.md`）。
- **查询先读已有综合再回 raw 验证**；中文尝试同义词/缩写/别名；跨主题沿 wikilink 做 1-2 跳扩展；回答引用页面或 raw，不凭记忆补；有长期价值的答案保存到 `queries/`/`comparisons/`/`threads/`。
- **lint 要出报告并落日志**：按 `references/workflows.md` 检查孤立页、断链、索引完整性、frontmatter/标签、来源漂移、过期/低置信、矛盾、知识空白、图谱结构、`purpose.md` 对齐度；报告按"必须修复 / 建议优化 / 可观察"分级并给出文件路径，追加 `## [YYYY-MM-DD] lint | N issues found`。

## 质量标准

- 不把 raw 当 wiki：raw 是材料，wiki 是经过综合的知识。
- 不重复建页：创建前先搜索。
- 不隐藏冲突：矛盾内容显式标记。
- 不写无来源断言：重要结论必须能追溯。
- 不把索引当全文目录：`index.md` 是导航入口，每页一行摘要即可。
- 不让好答案消失在聊天里：值得复用的查询结果要写回 wiki。
- 不让知识库失焦：定期用 `purpose.md` 检查主题是否偏离。
- 不追求一次完美：知识库应该可持续演化，每次摄取都让它更连贯一点。
