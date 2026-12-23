---
name: llm-wiki-versioned
description: "LLM Wiki 版本历史：更新知识页前保存快照、查旧版本、做版本对比与恢复，并追踪事实漂移；当用户要保留旧结论、回溯历史或检查页面 provenance 时使用（普通读写用 llm-wiki）。"
version: 3.1.1
author: c456-com
license: MIT
platforms: [linux, macos, windows]
tags:
  - wiki
  - llm-wiki
  - knowledge-base
  - versioning
  - history
  - provenance
  - snapshot
  - search
related_skills:
  - llm-wiki
  - llm-wiki-domains
---

# llm-wiki-versioned

给 `llm-wiki` 增加页面级版本历史。它不是替代 `llm-wiki`，而是在标准知识库读写流程上增加三条约束：

1. 更新知识页前，先保存当前版本的完整快照。
2. 当前 wiki 搜索默认只看最新页面，不混入历史版本。
3. 只有用户明确要查旧结论，或当前 wiki 找不到且用户确认追溯时，才搜索历史快照。

适合快速变化的知识库，例如市场情报、竞品分析、产品判断、研究结论、客户洞察和长期决策记录。

## 何时使用

当用户表达以下意图时触发本技能：

- “查一下以前怎么写的”“旧版本是什么”“历史结论是什么”
- “更新这个知识页，但保留旧判断”
- “对比当前版本和之前版本”
- “这个事实变了，记录一下变化”
- “做一次知识库版本 / provenance / history / snapshot 检查”
- “恢复误删的 wiki 页面”

如果用户只是普通摄取、查询或整理知识库，优先使用 `llm-wiki`。只有涉及历史、追溯、版本、恢复、变更记录时，再叠加本技能。

## 读取索引

| 需要什么 | 读取 |
|---|---|
| 存储结构、当前页 frontmatter、快照格式、版本索引、`_registry.yml`、搜索规则 | `references/storage-and-registry.md` |
| 更新流程、对比与恢复、Health-Check、与其他技能配合、维护原则 | `references/workflows-and-check.md` |

## 硬规则（先记住）

- **快照集中放**：历史版本放在 wiki 根目录 `.versioned/` 下，不用 `entities/.page-name.md/` 这类同级隐藏目录（原目录删除后会跟着丢）。
- **先快照再更新**：实质更新前先把当前页完整复制为 `.versioned/<relative-path>/<file-name>/vN-YYYY-MM-DD.md`；只改错别字、链接、排版可不生成快照。
- **版本字段**：当前页 `version` 从 `1` 开始，每次实质更新递增；更新 `updated`；新资料削弱旧结论时更新 `confidence`，不要静默覆盖。
- **raw 不做版本管理**：raw 只保留来源和可选 `sha256`，不放进 `.versioned/`。
- **默认不搜历史**：默认搜索当前 wiki 并排除 `.versioned/`（`rg "..." wiki --glob "*.md" --glob "!.versioned/**"`）；仅用户明确要查旧版本、确认追溯、或正在做对比/恢复/检查时，才搜 `.versioned/`。
- **历史只读**：历史快照不要直接修改；`.versioned/` 通常不提交 Git。
- **检查有据**：Health-Check 至少核对当前页版本字段、对应历史目录、`INDEX.md`、`_registry.yml`、已删页面历史、搜索排除规则和过时结论标记。

## 更新流程速览

1. 读取当前页面、相关来源、`index.md` 和近期 `log.md`。
2. 判断是否实质更新（只改错别字、链接、排版可不生成快照）。
3. 实质更新前，先把当前页面复制为历史快照。
4. 更新当前页内容、`version`、`updated`、`confidence`。
5. 更新该页的 `.versioned/.../INDEX.md`、`.versioned/_registry.yml`，并追加 `wiki/log.md`。

## 对比、恢复与检查

- **对比**：读取当前页与目标历史版本，比较事实、判断、置信度、来源、结构变化，明确哪些结论已过时、哪些仍可复用。
- **恢复**：确认目标版本 → 当前页保存为 `restore` 或 `archive` 快照 → 复制目标历史版本为当前页 → 递增 `version` 并更新 `updated` → 更新 `INDEX.md`、`_registry.yml`、`log.md`。
- **Health-Check**：检查当前页版本字段、对应 `.versioned/` 历史目录、`INDEX.md` 当前版本记录、`_registry.yml` 记录、已删页面历史、普通搜索是否排除 `.versioned/`、过时结论是否标低置信或迁移说明。完整流程见 `references/workflows-and-check.md`。

## 组合使用

本技能只定义版本历史的附加规则；常规摄取、查询、lint、索引与日志维护仍按 `llm-wiki` 执行。多领域项目中，先按 `llm-wiki-domains` 判断领域，再在对应领域 wiki 根下启用 `.versioned/`。不要把本技能当作独立知识库实现，也不要用它替代 `llm-wiki` 的建页阈值和索引规则。

## 多领域位置

每个领域可独立启用版本历史，`.versioned/` 放在对应 wiki 根下：`domains/<domain>/wiki/.versioned/`；根层 meta-wiki 用 `wiki/.versioned/`。详细配合方式见 `references/workflows-and-check.md`。
