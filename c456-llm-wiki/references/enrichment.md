# 产品录入调研与数据自动补充（Enrichment）+ 产品方案讨论

## 产品录入调研与数据自动补充（Enrichment）

录入产品（tool 类型）时，若提供的信息不完整（如仅给 GitHub 仓库 URL），AI 应主动上网调研并自动补充多种数据类型。

### 调研来源

| 信息类型 | 调研方法 | 示例 |
|---|---|---|
| **官网** | 从 GitHub README 或组织页提取 | `github.com/rails/rails` → `rubyonrails.org` |
| **包管理器** | 搜索 npm / RubyGems / PyPI / Crates.io / Homebrew | `github.com/rails/rails` → `gem rails` |
| **GitHub 元数据** | 读取仓库页（stars、license、语言、最新发布） | 自动记录 stars 数、许可证、主要语言 |
| **产品描述** | 从官网首页或 README 提炼一句话简介 | 用于 `c456-summary` |
| **核心功能** | 从官网 Features 页或 README 提取 | 用于正文 |
| **安装方式** | 从 README 或官网提取 | apt / brew / npm / Docker 等 |

### 调研流程

1. **输入**：用户提供任意信息（官网 URL、GitHub URL、产品名等）
2. **调研**：AI 使用 WebFetch 工具获取官网、GitHub、包管理器页面
3. **交叉验证**：确认官网与 GitHub 的对应关系
4. **补充**：将调研结果填入 raw 素材、`c456-sync/` 镜像、wiki 页面
5. **发布**：按标准 Ingest 流程创建/更新所有页面

### 数据填充规则

- **c456-title**：`品牌名 | 定位 · 特色后缀`
- **c456-summary**：一句话概括核心价值
- **正文**：包含核心功能模块表、安装方式、适用场景；并自检 **`AGENTS.md` §1.3**（对外可读、可推荐、不夸大）。
- **实体页**：包含关键属性表（官网、GitHub、stars、许可证、语言）、核心功能、差异化亮点、竞品对比
- **来源摘要**：包含核心信息、关键功能、开源信息

### 示例：GitHub URL → 多类型数据

给定 `github.com/rails/rails`，AI 应自动：
1. 读取 GitHub README → 提取官网 `rubyonrails.org`
2. 搜索 RubyGems → 找到 `gem rails`
3. 记录 GitHub stars、许可证（MIT）、主要语言（Ruby）
4. 访问官网 → 提取产品描述、核心功能
5. 创建完整 raw / c456-sync / wiki 页面
6. 发布到 C456

## 产品方案讨论（持续更新）

本地 Wiki 与 **C456 SaaS 前端仓库**统一演进的产品讨论主本：

- **`wiki/threads/c456-llm-wiki-产品方案讨论.md`** — 类型映射、双轨笔记本、Ruby 学习场景、Public+Personal 共创、演进阶段与 Open Questions

续写讨论时 **append** 该文件 §10「讨论记录」，并更新 `wiki/log.md`。
