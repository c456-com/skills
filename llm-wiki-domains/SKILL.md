---
name: llm-wiki-domains
description: "多领域 LLM Wiki：为多个主题建立彼此隔离的知识库，维护根层导航、跨领域路由与资料归属；当用户要搭建多领域知识库、决定资料归哪个领域或做跨领域检索与健康检查时使用。"
version: 0.5.1
tags:
  - wiki
  - knowledge-base
  - domains
  - multi-domain
  - meta-wiki
  - llm-wiki
  - ingest
  - search
  - query
related_skills:
  - llm-wiki
---

# LLM Wiki Domains — 多领域知识库导航

> **构建跨领域知识库：每个领域都是独立的 `llm-wiki` 实例，并通过根索引互相连接。**

本技能在标准 llm-wiki 模式之上增加一个**多领域容器层**：根层是 meta-wiki，负责跨领域目的、领域注册表、共享概念和查询路由；`domains/<name>/` 下每个领域都是完全独立的 llm-wiki 实例。

## 前置条件

- 必须安装本仓库的 **`llm-wiki`** 技能。本技能负责多领域导航层；实际的摄取、查询、检查操作委托给各领域内的 llm-wiki 方法论。
- **Obsidian**（可选）— wiki 目录可直接作为 Obsidian vault 使用。`[[wikilinks]]` 会渲染为可点击链接，Graph View 可用，YAML frontmatter 可供 Dataview 查询。

## 读取索引

| 需要什么 | 读取 |
|---|---|
| 双层架构、完整目录布局、目录命名标准、跨领域检索协议 | `references/architecture.md` |
| 初始化步骤、预览表、添加新领域、Git 工作流与提交格式 | `references/init-workflow.md` |
| 根级 schema 模板 | `references/root-AGENTS.md` |
| 领域级 schema 模板 | `references/domain-AGENTS.md` |
| 带领域注册表的根索引模板 | `references/root-index.md` |
| 领域级索引模板 | `references/domain-index.md` |
| wiki 项目的 .gitignore 内容 | `references/gitignore-snippet.md` |

**读取深度**：初始化按 `references/init-workflow.md` 全流程执行；领域内读写直接使用 `llm-wiki`；目录命名/检索不确定时再读 `references/architecture.md`。

## 结构速览

```text
{{PROJECT_NAME}}/
├── AGENTS.md                 ← 根级 schema
├── raw/                      ← 跨领域源材料（子目录按需创建）
├── wiki/                     ← 根层 meta-wiki（purpose / overview / index / log）
├── domains/
│   └── <domain-name>/        ← 独立 llm-wiki 实例
│       ├── AGENTS.md
│       ├── raw/
│       └── wiki/
└── .tmp/
```

- 根层 `wiki/index.md` 维护**领域注册表**（领域 → 路径）。
- 子目录（`raw/articles/`、`wiki/concepts/` 等）**按需创建**，不预先建空目录；目录命名先按 `references/architecture.md` 的命名表登记再创建。
- **跨领域检索协议**：先读根层 `purpose/overview/index` → 判断领域 → 读取目标领域 `purpose/overview/index/recent log` → 跨领域查询分别查相关领域并写回根层 `queries/comparisons/overview` → 摄取默认只作用于一个明确领域，跨领域材料先放根层 `raw/work/` 记录待路由。

## 初始化（Init）要点

1. 确认项目路径（默认当前目录）、项目名（kebab-case）、全局目标、初始领域列表（名称/显示名/范围边界/一句话描述）。
2. 扫描现有状态：空目录 `fresh`、部分存在 `merge`。
3. **先展示预览表并获用户确认**，再创建文件；从 `references/` 模板创建并替换 `{{PROJECT_NAME}}` / `{{DATE}}` / `{{DOMAIN_NAME}}` / `{{DOMAIN_DISPLAY_NAME}}` / `{{DOMAIN_DESCRIPTION}}` / `{{DOMAIN_ROWS}}`。
4. 每个领域创建 AGENTS.md + `raw/` + `wiki/`；默认不创建 `output/`。
5. Git：属仓库内先询问是否提交，否则建议但不自动 `git init`；提交范围与格式见 `references/init-workflow.md`。
6. 添加新领域（add-domain）：问领域信息 → 检查已存在 → 展示预览 → 确认创建 → 更新根层 `wiki/index.md` 注册表与 `wiki/overview.md` → 追加 `wiki/log.md`。

## 领域内操作（委托 `llm-wiki`）

- **摄取（单领域）**：读根层 purpose 和领域注册表判断归属 → 进入领域按 `llm-wiki` 定位流程 → 两阶段摄取（先分析再生成）→ 更新领域 `sources/entities/concepts/comparisons/threads/queries` → 更新领域 `index/overview/log` → 影响跨领域时再更新根层 `overview` 或 `queries`。
- **查询（单/跨领域）**：读根层 purpose/overview/index → 判断范围 → 单领域按 `llm-wiki` 查询；跨领域分别查询并汇总共享概念、差异、冲突与知识空白 → 有保存价值的结果写入领域 `queries/` 或根层 `queries/`、`comparisons/`。
- **检查（单/跨领域）**：孤立页、断链、索引完整性、frontmatter、purpose 对齐与 overview 时效、过期/低置信/来源漂移/矛盾、领域边界重叠与注册表准确性；输出 Markdown 报告并追加对应 `wiki/log.md`。

## 硬规则

- **一个实例一个领域**：不要为同一主题创建重叠领域。如果两个领域覆盖范围相同，考虑合并，或在注册表中写清边界。
- **注册表必须准确**：每次新增领域都必须更新根层 `wiki/index.md` 的领域注册表。过期注册表会造成检索盲区。
- **跨领域 wikilink 限制**：`[[domain-page]]` 链接只在同一领域内有效。跨领域导航应使用注册表。
- **不要嵌套领域**：不支持 `domains/<name>/domains/`。每个领域都应是叶子节点。
- **根层用于片段**：根层 `raw/` 与 `wiki/` 用于跨领域或尚未归类的材料。若材料明显属于某个领域，应放入该领域。
- **根层不是 shared/wiki 的替身**：默认不创建 `shared/wiki/`。跨领域综合写在根层 `wiki/`；只有用户明确需要可独立发布的专题集时，才创建额外目录。
- **默认不创建 output/**：产出物目录属于项目工作流，不是 llm-wiki 核心结构。需要时按项目约定单独添加。
- **初始化预览是强制步骤**：展示预览表并获得用户确认前，不要创建文件。

## 模板文件

本技能在 `references/` 中提供根级/领域级 schema、索引模板与 gitignore 片段，见上方「读取索引」表。替换占位符后再写入项目。
