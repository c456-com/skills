---
name: using-c456
description: "C456 平台技能入口与路由：当用户要写、发布、排版、同步或管理 C456 内容（c456.com、公众号、wiki 同步、CLI 操作等），或输入 /using-c456、不确定用哪个 C456 技能时使用。"
version: 2.2.0
related_skills:
  - c456-sync
  - c456-write
  - c456-publish
  - c456-cli
  - c456-llm-wiki
---

# C456 平台技能入口

> 用于 `/using-c456` 显式触发。输入你想做的事，Agent 把任务路由到对应技能；目标技能不在本地时，按「按需安装缺失技能」从 GitHub 直接安装后再执行。

## 场景 → 技能映射

| 场景 | 描述 | 主技能 | 辅技能 |
|------|------|--------|--------|
| 对外正文 | 按 c456-sync 格式撰写、配图策略（截图 vs 概念图）、格式自检 | `c456-sync` | — |
| 内容写作 | 信号（快讯）、产品对比、工具/渠道文章、每日策展稿 | `c456-write` | `c456-sync`（格式） |
| 资讯策展 | 什么信息值得采、四轨筛选、每日 AI 简报选稿 | `c456-curation-philosophy` | `c456-write` |
| 客户采访 | 结构化提问了解客户产品、受众、目标与边界，产出客户画像 JSON | `c456-client-interview` | `c456-strategy-creator`（后续策略） |
| 定制采集策略 | 按客户画像设计关键词、渠道、筛选规则与来源优先级 | `c456-strategy-creator` | `c456-client-interview`（先采访） |
| 发布上线 | 净稿发布到 c456.com、回填元数据、发布后 SEO 分发 | `c456-publish` | `c456-sync`、`c456-cli` |
| 公众号发布 | 把 C456 内容转成可粘贴到公众号后台的 inline-style HTML | `c456-wechat-publish` | `c456-wechat-layout`、`c456-wechat-cover` |
| 公众号排版 | 标题层级、重点分级、深色模式与按段落配图 | `c456-wechat-layout` | `c456-wechat-cover` |
| 公众号封面 | 固定版式与风格库（presets/）生成 2.35:1 封面图 | `c456-wechat-cover` | — |
| 动图 / 视频 | 视频转 GIF（≤300 帧）或 SVG 小动图；讲解型短视频渲染 MP4 | `c456-gif` / `c456-video` | `c456-sync` |
| Wiki 同步 | llm-wiki ↔ C456 双向同步、引用型镜像、版本绑定、拉回 | `c456-llm-wiki` | `c456-sync` |
| CLI 操作 | intake、CDP、截图、assets、搜索与命令排查 | `c456-cli` | — |
| 知识库与书籍 | 建 wiki、多领域导航、版本历史、书籍提取与编译 | `llm-wiki` / `llm-wiki-domains` / `llm-wiki-versioned` / `book-extract` / `llm-wiki-book` | — |
| 产品与增长 | 产品方向论证、赛道发现、爆款短视频文案 | `ceo-product-argumentation` / `product-niche-discovery` / `short-viral-content` | — |
| 开发交付 | Rails 脚手架、RubyLLM、软件开发 SOP、CLI 产品页 | `c456-rails-startup` / `c456-ruby-llm` / `c456-software-dev-sop` / `cli-doc-landing` | — |
| 技能仓库维护 | 维护 c456-com/skills 的 README 分类、submodule 与 registry | `c456-skills-repo` | — |

## 复合流程

| 目标 | 执行顺序 |
|------|---------|
| 写内容 → 发布 | `c456-write` → `c456-sync`（格式自检）→ `c456-publish` |
| 从 wiki 同步到 C456 | `c456-llm-wiki` → `c456-sync` → `c456-publish` |
| 截图 → 收录 | `c456-cli`（screenshot）→ `c456-publish`（发布） |
| 写产品对比 → 发布 | `c456-write` → `c456-publish` |
| 公众号文章 | `c456-wechat-layout` → `c456-wechat-publish`（HTML）→ `c456-wechat-cover` |
| 客户定制采集策略 | `c456-client-interview` → `c456-strategy-creator` → `c456-curation-philosophy` |
| 讲解短视频 | `c456-video` → `c456-gif`（需要动图时） |
| 书籍入库 | `book-extract` → `llm-wiki-book` → `llm-wiki` |

## 技能目录（全量）

### 基础与内容生产

| 技能 ID | 什么时候用 |
|---------|------------|
| `c456-cli` | 运行或排查 C456 CLI 命令：收录、素材、搜索、截图、CDP、鉴权 |
| `c456-sync` | 写或检查对外正文格式、选择配图方式（截图 vs 概念图） |
| `c456-write` | 写信号、产品对比、工具/渠道文章与每日策展稿 |
| `c456-curation-philosophy` | 设计或调整采集策略、判断一条信息该不该收、做每日选稿 |
| `c456-client-interview` | 采访客户、为定制策略准备客户画像 |
| `c456-strategy-creator` | 按客户画像生成专属定时采集策略技能 |
| `c456-publish` | 发布到 c456.com、回填元数据与发布后 SEO 分发 |
| `c456-wechat-publish` | 把 C456 内容转成可粘贴的公众号 inline-style HTML |
| `c456-wechat-layout` | 排版公众号文章、解决难读/层级乱/配图问题 |
| `c456-wechat-cover` | 生成公众号 2.35:1 封面图、统一栏目封面风格 |
| `c456-gif` | 做公众号配图动效、视频转 GIF、手写 SVG 小动图 |
| `c456-video` | 把概念/文章/笔记做成讲解型短视频（HyperFrames 渲染 MP4） |
| `c456-llm-wiki` | 同步 wiki 与 c456.com：发布页面、引用型镜像、版本绑定、拉回 |

### 通用与开发交付

| 技能 ID | 什么时候用 |
|---------|------------|
| `using-c456` | 本入口：不确定用哪个 C456 技能或输入 `/using-c456` 时 |
| `llm-wiki` | 建知识库、摄取资料、建概念/实体页、搜索查询 |
| `llm-wiki-domains` | 建多领域知识库、决定资料归属、跨领域检索与健康检查 |
| `llm-wiki-versioned` | 更新前保存快照、查旧版本、版本对比与恢复 |
| `book-extract` | 把 PDF/扫描件/拍照书页提取为 Markdown 与图片 |
| `llm-wiki-book` | 把整本书编译进 llm-wiki 或基于已录入书籍查询 |
| `ceo-product-argumentation` | 对新产品方向或商业假设做正反论证，输出 GO/NO-GO |
| `product-niche-discovery` | 找产品方向、挖用户痛点、做市场调研采集 |
| `short-viral-content` | 小红书/抖音/视频号的爆款标题、关键词、描述与话题标签 |
| `camofox-scraping` | 用 CamoFox 真实浏览器打开、交互或采集网页（登录态与 Cloudflare） |
| `cli-doc-landing` | 为 CLI 工具生成单文件 HTML 官网/产品介绍页 |
| `c456-rails-startup` | 从零搭建 Rails + Inertia + React + shadcn/ui + Tailwind v4 |
| `c456-ruby-llm` | 在 Rails 应用中接入 ruby_llm、Agent/Workflow 与测试 |
| `c456-software-dev-sop` | 按需求理解→调研→兼容性评估→编码→测试→文档交付变更 |
| `c456-skills-repo` | 维护 c456-com/skills 仓库的 README 分类、submodule 与 registry |

## 按需安装缺失技能（关键）

目标技能不在本地时，不要放弃、不要假装已加载，也不要编造未安装技能的内容或路径；按下面流程从 GitHub 安装后再执行：

1. 先检查是否已安装：`npx skills list -g --json`（只看当前项目时在项目目录运行 `npx skills list --json`）。
2. 缺失则全局安装：`npx skills add c456-com/skills --skill <skill-id> -g -y`。可一次装多个：`--skill a --skill b`；只给当前项目安装时去掉 `-g`。
3. 从 `npx skills list -g --json` 找到该技能的 `path`，读取该目录下的 SKILL.md、references 目录和 scripts 目录后再按技能要求执行；若当前会话的技能工具尚未刷新，直接读该文件即可。
4. 安装完成后向用户一句话说明新装了哪个技能。
5. `npx` 不可用或离线时降级：`git clone https://github.com/c456-com/skills.git <临时目录>`，再读 `<临时目录>/<skill-id>/SKILL.md` 以及同目录的 references、scripts。不要只用 WebFetch 抓取单个 SKILL.md，那样会缺少脚本与参考文件。

## 路由逻辑

若用户输入不明确的 C456 任务，用此映射判断：

1. 主技能 = 最匹配的场景技能
2. 辅技能 = 可能同时需要的技能（建议加载但非必须）
3. 目标技能不在本地 → 先按「按需安装缺失技能」安装，再加载执行
4. 复合流程按表内顺序执行；技能 ID 可精确加载
