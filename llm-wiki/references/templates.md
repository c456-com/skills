# SCHEMA、Purpose 与日志模板

## `SCHEMA.md` 建议模板

````markdown
# Wiki Schema

## 领域

[说明本 wiki 覆盖什么、不覆盖什么。]

## 约定

- 文件名使用小写 kebab-case，例如 `transformer-architecture.md`
- 页面之间使用 `[[page-name]]` wikilink，不带 `.md` 后缀
- 每个 wiki 页面至少有 2 个出站链接，除非是临时查询页
- 新建或更新页面后，必须更新 `index.md`
- 每次摄取、查询保存、检查、归档都必须追加 `log.md`
- 重要结论要标注来源；综合 3 个以上来源的段落，应在段末添加来源标记，例如 `^[raw/articles/source.md]`
- `purpose.md` 变化时要追加日志，并检查 `overview.md` 是否需要同步更新

## Frontmatter

```yaml
---
title: 页面标题
created: YYYY-MM-DD
updated: YYYY-MM-DD
type: entity | concept | comparison | thread | query | summary
tags: []
sources: []
confidence: high | medium | low
term_origin: standard | author_original | source_usage | uncertain  # concept 页可选
contested: false
contradictions: []
---
```

## 原始资料 Frontmatter

```yaml
---
source_url:
ingested: YYYY-MM-DD
sha256:
---
```

`sha256` 用于增量摄取和来源漂移检查。计算范围应是 frontmatter 之后的正文，而不是整个文件。

## 标签体系

[列出 10-20 个顶层标签。使用新标签前，先把标签加入这里。]

## 建页阈值

- 某实体或概念出现在 2 个以上来源中，或是单个来源的核心主题，则建页
- 非原创但属于领域内通用、知名、可复用的专业词条，如果对理解来源的论证、方法、案例或后续查询很关键，也可以建概念页
- 单本书、单篇文章或单一来源的整体概览、章节摘要、核心观点汇总不属于概念页；应写入 `sources/`，或在确有跨章节观点演化时写入 `threads/`
- 已有页面覆盖的内容，优先追加或合并，不重复建页
- 过路提及、细枝末节、领域外内容不建页
- 页面超过约 200 行时，拆分为子主题并互相链接
- 内容被完全替代时，移动到 `_archive/` 并从索引移除
- 某个查询结果如果包含新的综合判断、对比表或可复用洞察，应保存到 `queries/` 或合并进相关页面

## 更新策略

1. 新信息与旧信息冲突时，先比较来源日期和可信度
2. 若确实矛盾，保留双方说法、日期和来源
3. 在 frontmatter 中标记 `contested: true` 和 `contradictions`
4. 在检查报告中提醒用户复核
````

## `purpose.md` 建议模板

```markdown
# Wiki Purpose

## 目标

[这个知识库持续服务什么目标？]

## 关键问题

- [当前最重要的问题 1]
- [当前最重要的问题 2]

## 范围边界

- 纳入：[什么资料、主题、场景应该进入 wiki]
- 不纳入：[什么内容应跳过，避免知识库发散]

## 当前论点

[随着摄取推进而更新的阶段性综合判断。]

## 待验证假设

- [需要更多资料支持或反驳的假设]
```

## 日志格式

`log.md` 只追加，不重写历史：

```markdown
# Wiki Log

> Chronological record of all wiki actions.
> Format: `## [YYYY-MM-DD] action | subject`
> Actions: init, ingest, query, lint, update, archive, delete

## [YYYY-MM-DD] ingest | 主题或来源

- 输入：raw/articles/example.md
- 更新：[[concept-a]]、[[entity-b]]
- 结论：一句话说明本次新增了什么
- 待办：需要用户复核或后续摄取的事项
```

日志条目标题保持统一格式，方便用 `rg "^## \\[" log.md` 或脚本解析最近动作。若 `log.md` 超过约 500 条，轮转为 `log-YYYY.md`，并新建当前 `log.md`。
