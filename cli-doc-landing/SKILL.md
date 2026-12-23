---
name: cli-doc-landing
tags: [cli, landing-page, html, documentation, website]
description: "CLI 文档介绍页：为命令行工具生成单文件自包含 HTML 产品页（安装、特性、工作流、命令参考、FAQ）；当用户要为 CLI 工具做官网、产品介绍页或命令参考页面时使用。"
version: 1.1.1
related_skills: []
---

# CLI Documentation Landing Page Generator

> 生成单文件、可独立打开的 CLI 工具介绍页 HTML。结构提炼自 [yixiaoer.cn/cli](https://www.yixiaoer.cn/cli)。

## 何时触发

用户要为 CLI 工具做官网、产品介绍页、命令参考页，或要求把某个 CLI 页面设计拆成可复用模板时。

## 输入数据

必填：`cli_name`、`cli_subtitle`、`cli_description`、`badge_text`、`install_code`、`install_instructions`、`links`、`features`、`agent_tools`、`domains`、`steps`、`commands`、`faq`、`cta_heading`、`cta_description`、`cta_buttons`；可选 `color_theme` 覆盖配色。字段类型与字段说明见 `references/input-data.md`。

## 输出要求

- 单个自包含 HTML：Tailwind CDN + Lucide CDN + 内联样式，无其它外部依赖
- 响应式（mobile-first）；浅色为主，需要深色时加 `prefers-color-scheme` 覆盖
- 区块顺序固定，空区块省略：

1. NAV（吸顶导航条：logo + 锚点链接）
2. HERO（badge → 标题 → 描述 → 安装卡片 → 操作链接）
3. VIDEO（可选）
4. FEATURES（4 列价值卡片）
5. AGENT TOOLS（支持的 Agent 工具）
6. BUSINESS DOMAINS（3 列能力卡片）
7. STANDARD WORKFLOW（编号步骤）
8. AGENT EXAMPLE（一句话 skill → 自动执行轨迹）
9. COMMAND REFERENCE（label + command 网格）
10. PUBLISHING DISCIPLINE（可选侧边规则列表）
11. FAQ（2 列 Q&A 卡片）
12. CTA（深色区 + 按钮）
13. FOOTER

## 执行流程

1. **收集输入**：缺字段时向用户询问；只给少量信息时按 `references/input-data.md` 的约定补默认值
2. **映射图标**：为 features / domains 选择 Lucide 图标名（映射表见 `references/templates.md` §3）
3. **组装 HTML**：按 `references/templates.md` §1 / §4 的区块结构与完整骨架替换占位符
4. **验证**：单文件自包含、无断链；响应式无障碍（标题层级、alt）；视觉一致（间距/圆角/阴影）
5. **落盘**：保存为 `{cli_name}-cli-landing.html`（当前目录或 `output/`）

## 硬规则与常见坑

- Lucide 图标不渲染：`lucide.createIcons()` 放在 `<body>` 末尾、DOM 就绪后执行
- Tailwind 类不生效：使用 Tailwind CDN，避免 CDN 不支持的自定义配置
- 复制按钮：静态页省略或做成禁用态
- CDN 请求只有 Tailwind + Lucide 两条；生产环境可预打包本地化
- 配色 token 表与 `color_theme` 覆盖示例见 `references/templates.md` §2
- 样例：<https://www.yixiaoer.cn/cli>（结构来源）、<https://c456.com/cli>（用本技能生成的案例）

## 参考文件

| 内容 | 文件 |
|---|---|
| 输入字段表 | `references/input-data.md` |
| 区块 HTML 模板 / 配色 / 图标映射 / 完整骨架 | `references/templates.md` |
