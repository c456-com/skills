# 回填本地元数据（§4）

发布成功后，更新本地 c456-wiki 仓库文件以保持同步。

## 4.1 c456-sync 文件

在 `c456-sync/<type>/<name>.md` 的 frontmatter 中回填：

```yaml
c456-id: <id>
c456-url: https://c456.com/<type>s/<id>
c456-status: published
```

> **URL 说明**：模板中的 `/<type>s/<id>` 会自动 301 到完整 slug URL（如 `https://c456.com/playbooks/29-why-many-companies-refuse-feishu-docs-yuque-product-help-center`）。无需手工拼接 slug。类型对照：`tools`、`signals`、`channels`、`playbooks`、`walkthroughs`。

## 4.2 wiki 实体页

在 `wiki/entities/<name>.md` 的 frontmatter 中标记为已发布：

```yaml
c456-status: published
```

## 4.3 wiki/log.md

追加发布日志：

```markdown
## [YYYY-MM-DD] c456-publish | <标题> → C456

- **操作**：`c456 <type> new ...` → ID: **<id>**
- **URL**：https://c456.com/<type>s/<id>（自动 301 到完整 slug URL）
- **回填**：`c456-sync/<type>/<file>.md`、`wiki/entities/<file>.md`
- **状态**：published
```

## 4.4 wiki/index.md

在对应实体行添加 `[c456:#<id>]` 标记。
