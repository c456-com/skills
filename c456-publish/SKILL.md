---
name: c456-publish
category: c456
tags: [c456, publish, cli, intake, playbook, seo, distribution]
description: "C456 发布上线：把净稿发布到 c456.com、回填元数据并做发布后 SEO 分发；当用户要上传并对外发布或更新已发布内容时使用。正文格式先用 c456-sync。"
version: 1.4.1
related_skills:
  - c456-sync
  - c456-cli
  - c456-write
---

# c456-publish：C456 发布上线流程

> 数据发布层技能：把 `c456-sync/` 里的内容推到 C456 线上，并完成元数据回填与 SEO 分发。

**前置条件**：① 内容已按 `c456-sync` 写好；② `c456` CLI 已安装并配置 API Key；③ 需配封面截图时 Chrome CDP 可用。

### 关键词速查

| 用户说 | 你要做什么 |
|--------|----------|
| 「发布到 c456」/「上传到 c456」 | `c456 <kind> new ...` — 创建草稿，仅自己可见 |
| **「对外发布」/「公开发布」** | **`c456 <kind> update <id> --publish`**（或 `--published` 管理员直发）— 改为公开可见 |
| 「配图用 X」/「截图用这个链接」 | 用用户指定的 URL 截图，**不要**截官网首页 |
| 「收录 XXX 到 c456 并且对外发布，配图用 Y」 | 调研 → 写正文 → `c456 screenshot Y` → `c456 asset upload` → `c456 <kind> new`（草稿）→ `c456 <kind> update <ID> --publish` → 回填 |

完整端到端示例（店匠案例）见 `references/end-to-end-example.md`。

## §1 封面截图

**适用范围**：tool / channel 类型收录必须配封面截图（正文第一张图）。

- **截图目标**：收录 GitHub 等代码仓库时，先查官网（repo `homepage` 或 README 品牌链接）——**有官网就截官网首页**，无官网才用仓库页；用户指定 URL 则按用户 URL。
- **例外**：用户明确说不需要截图、URL 无法访问、或类型为 signal / playbook / walkthrough。
- **流程**：`c456 browser start` → `c456 screenshot <URL> -o .tmp/<name>-hero.png` → `c456 asset upload -f ...` → 正文开头写 `![标题-hero](c456:asset/<asset_id>)` → 清理临时文件。完整命令见 `references/end-to-end-example.md`。

## §2 净稿处理

**c456 API 的 body 直接存 Markdown，不接收 YAML frontmatter。** 本地 `c456-sync/` 的 frontmatter 只服务本地 wiki，上行前必须剥离；顶部 `#` 一级标题也去掉。剥离脚本见 `references/clean-body-cli.md`。

**净稿验证**：
- 第一行**不应**是 `---`、`c456-id:` / `c456-kind:` / `c456-title:` 等元数据、或 `# `。
- 正确第一行：`## `、导语段落、配图 markdown、或 `>` 引语。
- **末尾检查**：最后一行必须是品牌署名 `*本文由「策思路 C456」（c456.com）团队撰稿。*`（规则见 `c456-sync` §1.6）。缺署名 → 用 `update --body-file` 补上再发布。

### §2.5 描述（必选）

正文第一段会被 c456 自动提取为列表/卡片描述。

- 第一段（1-3 句，30-100 字）必须是能独立展示的摘要，让人扫一眼判断「跟我有没有关系」。
- 不以「在……的今天」「本文介绍了……」等零信息开头；不加 `##` 标题。
- 新版 CLI（v0.10.0+）优先用 `--description` / `--description-file` 设置（新建或 `update` 均可），命令见 `references/clean-body-cli.md`。

## §3 CLI 发布

**⚠️ 关键：`new` 创建的是草稿（仅创建者可见），不等于对外公开；公开发布要再走 `update <id> --publish`。**

| 你要 | 参数 | 服务端 `publication_status` |
|------|------|---------------------------|
| 仅存草稿（`new` 默认） | —（不写字段，取服务端默认） | 非公开 |
| 申请公开 | `--publish` | `pending_review` |
| 管理员直接公开 | `--published` | `published` |
| 撤回为草稿 | `--draft` | `private` |

- `new` 返回 `ID: <数字>`，立即记录该 ID。
- 类型命令：`c456 signal/tool/channel/playbook/walkthrough new ... --body-file .tmp/<文件>-净稿.md`。
- 更新已有内容用 `update <id> --body-file ...`（同一内容不能 `new` 两次）。发错后也用 `update` 替换正文，不要重新创建。
- 发布后用 `c456 intake show <id> | head -10` 验证首行；不合格说明 frontmatter 未剥离，`update` 修正。
- 全部命令示例见 `references/clean-body-cli.md`。

## §4 回填本地元数据

发布成功后回填本地 wiki 仓库：

1. `c456-sync/<type>/<name>.md` frontmatter：`c456-id`、`c456-url`、`c456-status: published`。
2. `wiki/entities/<name>.md`：`c456-status: published`。
3. `wiki/log.md` 追加发布日志；`wiki/index.md` 实体行加 `[c456:#<id>]`。

URL 模板 `https://c456.com/<type>s/<id>` 会自动 301 到完整 slug URL。模板与示例见 `references/metadata-backfill.md`。

## §5 长文发布（Playbook 专属）

- **首段即摘要**：`playbook update --description` 传参不生效，`list_summary` 始终从正文首段截取，所以第一段（blockquote 或首段文字）必须能独立当摘要（30-100 字，讲清「发生了什么、为什么重要」）。
- **字数**：用户要求「1 万字」时 ≈ 18,000-22,000 字符（含 markdown 标记），`wc -m` 验证。
- **配图**：长文 2-3 张、万字 3-5 张，放在引语后/核心章节。
- **结构**：主标题在 frontmatter，开头 `>` 引语，`##` 分节，表格/代码块标语言，末尾总结 + 延展阅读。

细则与自检见 `references/playbook-publish.md`。

## §6 发布后分发

发完不主动分发就不会被收录：

1. **内部互链**：从已有相关 playbook/signal/tool 页加指向新内容的链接（`c456 search` 找相关 + `update --body-file` 改延展阅读）。
2. **搜索引擎提交**：Google Search Console 请求索引；百度站长平台提交 URL 并启用自动推送。
3. **内容分发矩阵**：知乎（2500-4000 字深度）、掘金（2000-3000 字精华摘要 + 对比表）、CSDN（1500-2500 字技术版）；各平台发不同版本，正文插 2-3 次原文链接，结尾统一引导「点击阅读完整报告 → https://c456.com/<type>s/<id>」。
4. **长尾词矩阵**：一篇内容拆多角度（工具评测 → 知乎 / 场景对比 → 掘金 / 选型指南 → CSDN）。

完整矩阵见 `references/post-publish-distribution.md`。

## §7 避坑速记

- 忘了截图（tool/channel 必须有）；净稿第一行是 frontmatter；用 `new` 修错而不 `update`。
- 忘设 `C456_API_KEY` 报 401；标题超 80 字符被截断；`--body-file` 相对当前目录，先 `cd` 到仓库根。
- 发布后不更新本地元数据 → 丢 `c456-id` 关联、可能重复创建。
- 不同平台发同一篇被判重复；掘金发全文会被当营销文拒审；不做内部互链爬虫找不到入口。
- 漏品牌署名 = 对「策思路 = c456.com」实体建设白做。

完整避坑表见 `references/post-publish-distribution.md`。

## 参考

- 正文格式规范：`c456-sync` 技能
- 内容写作方法：`c456-write` 技能
- CLI 操作：`c456-cli` 技能
- 端到端示例与截图：`references/end-to-end-example.md`
- 净稿脚本、描述参数与 CLI 命令：`references/clean-body-cli.md`
- 元数据回填：`references/metadata-backfill.md`
- Playbook 长文发布：`references/playbook-publish.md`
- 发布后分发与避坑：`references/post-publish-distribution.md`
- 全站 SEO 架构（含 sitemap、JSON-LD、SeoHead 组件）：旧版方案已归档；`c456-playbook-seo-distribution` 未安装、上游也无，仅历史说明、不依赖
