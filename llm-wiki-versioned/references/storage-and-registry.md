# 存储结构、快照与检索规则

## 存储结构

历史快照集中放在当前 wiki 根目录的 `.versioned/` 下，不放在每个页面旁边。

```text
wiki/
├── .versioned/
│   ├── _registry.yml
│   ├── entities/
│   │   └── baklib-overview.md/
│   │       ├── v1-2026-07-04.md
│   │       ├── v2-2026-07-10.md
│   │       └── INDEX.md
│   └── concepts/
├── entities/
│   └── baklib-overview.md
├── concepts/
├── index.md
└── log.md
```

集中式 `.versioned/` 的目的：

- 删除 `entities/`、`concepts/` 等目录时，历史快照仍可保留。
- 搜索当前知识时可以稳定排除 `.versioned/`。
- 文件和目录的创建、重命名、删除事件统一记录在 `_registry.yml`。

不要使用 `entities/.page-name.md/` 这类同级隐藏目录。它会跟随原目录一起被删除，不利于恢复。

## 当前页 frontmatter

当前有效页面继续保存在正常 wiki 目录中，并增加版本字段。

```yaml
---
title: Baklib 产品概览
created: 2026-07-04
updated: 2026-07-10
version: 2
type: entity
tags: [baklib, product-overview]
confidence: medium
---
```

规则：

- `version` 从 `1` 开始，每次实质更新递增。
- `updated` 写当前更新日期。
- 如果新资料削弱旧结论，更新 `confidence`，不要静默覆盖。
- raw 原始材料不做版本管理，只保留来源和可选 `sha256`。

## 快照格式

更新页面前，把当前页面完整复制到 `.versioned/<relative-path>/<file-name>/vN-YYYY-MM-DD.md`。

```yaml
---
title: Baklib 产品概览
version: 1
snapshot_reason: update
snapshot_date: 2026-07-10
superseded: 2026-07-10
superseded_by: v2
summary: 更新 HelpLook 定价数据，旧价格判断保留为历史版本。
---

这里是被替换前的完整页面内容。
```

`snapshot_reason` 可用值：

| 值 | 场景 |
|----|------|
| `create` | 初始化历史版本 |
| `update` | 普通内容更新 |
| `confidence_change` | 可信度调整 |
| `contradiction` | 新资料与旧结论冲突 |
| `rewrite` | 页面结构或核心论点大幅重写 |
| `archive` | 当前页归档或迁移 |
| `restore` | 从历史版本恢复 |

## 版本索引

每个页面的历史目录下维护一个 `INDEX.md`：

```markdown
# baklib-overview.md 版本历史

| 版本 | 日期 | 原因 | 摘要 |
|------|------|------|------|
| v1 | 2026-07-04 | create | 初始创建 |
| v2 当前 | 2026-07-10 | update | 更新 HelpLook 定价 |
```

当单个 `INDEX.md` 超过 50 条时，可以按年份拆分，例如 `INDEX-2026.md`，主 `INDEX.md` 保留最近版本和归档链接。

## `_registry.yml`

`.versioned/_registry.yml` 记录文件和目录级元数据。保持简单、人工可读，不要求依赖专用工具。

```yaml
version: "1.0"
wiki_root: wiki
created: 2026-07-04

directories:
  entities:
    created: 2026-07-04
    renamed: ~
    deleted: ~
    rename_history: []
    files:
      baklib-overview.md:
        created: 2026-07-04
        deleted: ~
```

需要记录的事件：

| 事件 | 操作 |
|------|------|
| 新建目录 | 在 `directories` 下增加条目 |
| 重命名目录 | 追加 `rename_history` |
| 删除目录 | 设置 `deleted` 日期，必要时移到 `_deleted` |
| 新建页面 | 在对应目录的 `files` 下增加条目 |
| 删除页面 | 设置文件的 `deleted` 日期 |
| 恢复页面 | 记录 `restore` 快照，并清理 deleted 标记 |

## 搜索规则

默认搜索当前 wiki，不搜索 `.versioned/`。

```bash
rg "HelpLook" wiki --glob "*.md" --glob "!.versioned/**"
```

只有在以下情况才搜索历史：

- 用户明确说要查旧版本、历史版本、以前的判断、之前怎么写。
- 当前 wiki 没找到，且用户确认要追溯历史。
- 正在执行版本对比、恢复、provenance 检查。

历史搜索：

```bash
rg "HelpLook" wiki/.versioned --glob "*.md"
```

不要在普通查询中自动 fallback 到 `.versioned/`。这会把过时结论混进当前答案。
