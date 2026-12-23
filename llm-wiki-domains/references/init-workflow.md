# 初始化与 Git 工作流

## 初始化（Init）

### 步骤 1 — 确认需求

- 询问项目路径（默认：当前工作目录）
- 询问项目名（kebab-case，例如 `my-brain`）
- 询问全局知识库目标：这个多领域 wiki 要长期回答哪些问题
- 询问初始领域列表：每个领域需要名称（kebab-case）、显示名称、范围边界和一句话描述

### 步骤 2 — 扫描现有状态

```bash
ls -la <path>                    # 检查目录是否存在
git rev-parse --is-inside-work-tree  # 检查是否位于 Git 仓库内
```

- 空目录 → `fresh` 模式（创建全部内容）
- 部分存在 → `merge` 模式（补齐缺失内容，跳过已有内容）

### 步骤 3 — 展示预览表

| 类别 | 路径 | 操作 |
|----------|------|--------|
| 新目录 | `raw/` | 创建 |
| 新文件 | `AGENTS.md` | 从模板创建 |
| 新文件 | `wiki/purpose.md` | 从模板创建 |
| 新文件 | `wiki/overview.md` | 从模板创建 |
| 新文件 | `wiki/index.md` | 从模板创建 |
| 跳过 | `wiki/log.md` | 若已存在则跳过 |
| 新目录 | `domains/<name>/` | 创建 |
| 新文件 | `domains/<name>/AGENTS.md` | 从模板创建 |

> **不预先创建子目录**（如 `raw/articles/`、`wiki/concepts/` 等）。在首次写入内容时按需创建。

### 步骤 4 — 创建脚手架

从 `references/` 模板创建文件，并替换占位符：
- `{{PROJECT_NAME}}` — 项目目录名
- `{{DATE}}` — 今天日期（YYYY-MM-DD）
- `{{DOMAIN_NAME}}` — kebab-case 领域名
- `{{DOMAIN_DISPLAY_NAME}}` — 人类可读的领域名
- `{{DOMAIN_DESCRIPTION}}` — 一句话领域描述
- `{{DOMAIN_ROWS}}` — 注册表行（`| name | path | description |`）

先创建目录，再创建文件。对每个领域创建完整领域脚手架，包括 AGENTS.md + raw/ + wiki/。默认不创建 `output/`；若用户需要产出物目录，再单独添加。

### 步骤 5 — Git 检测

如果项目位于 Git 仓库内，询问用户是否要提交初始脚手架。如果不是 Git 仓库，建议执行 `git init`，但不要自动执行。

提交信息规范见下方[Git 工作流](#git-工作流)。

## 添加新领域（add-domain）

流程与初始化相同，但范围更小：
1. 询问领域名、显示名称和描述
2. 扫描是否已存在（已存在则跳过）
3. 展示预览（单个领域脚手架）
4. 确认 → 创建 → 更新根层 `wiki/index.md` 注册表和 `wiki/overview.md` → 追加 `wiki/log.md`

## Git 工作流

### 重要里程碑后的提交建议

完成初始化、整本书摄取或大批量更新后：

1. 检查 `git rev-parse --is-inside-work-tree`
2. 如果位于 Git 仓库内，提供建议提交信息并询问是否提交
3. 默认提交范围：`wiki/`、`AGENTS.md`、`domains/*/AGENTS.md`、`domains/*/wiki/`
4. **暂存 `raw/` 前必须询问**（可能很大）— 若超过 50MB，建议加入 gitignore

### 建议提交格式

```
ingest: <domain> <topic> — N concepts, M sources

- 已更新 wiki/index.md、wiki/log.md
- raw: 已包含 / 已忽略（仅本地）
```

### .gitignore

```gitignore
.config/
.tmp/
```

配置目录默认不提交 Git（包含技能专用配置、API key 等）。
