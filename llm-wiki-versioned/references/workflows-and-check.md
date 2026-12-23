# 更新、对比、恢复与检查流程

## 更新流程

更新任意 wiki 页面时执行：

1. 读取当前页面、相关来源、`index.md` 和近期 `log.md`。
2. 判断是否是实质更新。只改错别字、链接或排版，可不生成快照。
3. 若是实质更新，先把当前页面复制为历史快照。
4. 更新当前页面内容、`version`、`updated`、`confidence`。
5. 更新该页面的 `.versioned/.../INDEX.md`。
6. 更新 `.versioned/_registry.yml` 中的文件记录。
7. 追加 `wiki/log.md`，说明更新原因和新旧版本关系。

## 对比与恢复

对比版本时：

1. 读取当前页面。
2. 读取目标历史版本。
3. 比较事实、判断、置信度、来源、结构变化。
4. 明确哪些结论已过时，哪些仍可复用。

恢复页面时：

1. 先确认用户要恢复的版本。
2. 将当前页面保存为 `snapshot_reason: restore` 或 `archive`。
3. 复制目标历史版本为当前页面。
4. 递增当前页面 `version`，更新 `updated`。
5. 更新 `INDEX.md`、`_registry.yml` 和 `log.md`。

## Health-Check

执行版本化知识库检查时，至少检查：

- 当前页面是否有 `version`、`created`、`updated`。
- 每个当前页面是否有对应 `.versioned/` 历史目录。
- `.versioned/.../INDEX.md` 是否包含当前版本记录。
- `_registry.yml` 是否包含当前目录和文件。
- 已删除页面是否仍可在 `.versioned/` 中找到历史。
- 普通搜索命令是否排除了 `.versioned/`。
- 过时结论是否标记了低置信度或迁移说明。

## 与其他技能配合

| 技能 | 配合方式 |
|------|----------|
| `llm-wiki` | 基础知识库方法：ingest、query、lint、purpose、overview、index、log |
| `llm-wiki-domains` | 多领域容器；每个领域可以独立启用 `.versioned/` |

在多领域项目中，`.versioned/` 应放在对应 wiki 根下：

```text
domains/<domain>/wiki/.versioned/
```

根层 meta-wiki 如果也需要保留历史，则使用：

```text
wiki/.versioned/
```

## 维护原则

- `.versioned/` 通常不提交 Git，可在 `.gitignore` 中排除。
- 历史快照只读，不要直接修改。
- 不要把 raw 原始材料放入 `.versioned/`。
- 不要让历史版本参与默认查询答案。
- 对重大事实变化，优先保留旧判断并解释变化，不要静默覆盖。
