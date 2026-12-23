---
name: c456-strategy-creator
category: c456
tags: [c456, strategy, generator, curation, cron, automation]
description: "定制采集策略：根据客户画像设计关键词、渠道、筛选规则与来源优先级，生成专属定时策展技能；当用户要为客户配置自动采集策略时使用（采访用 c456-client-interview）。"
version: 1.1.1
related_skills:
  - c456-curation-philosophy
  - c456-client-interview
  - c456-write
  - c456-cli
---

# c456 策略生成技能

> 生成层技能。输入客户画像，输出定制化采集策略 + 定时执行技能。

---

## §1 核心逻辑

### 1.1 输入 → 输出

```
输入：客户画像 JSON（来自 c456-client-interview）
输出1：采集策略文档（关键词/渠道/筛选规则/来源优先级/打法方向）
输出2：定时技能文档（c456-<client>-curation/SKILL.md）
输出3：cronjob 配置（部署为每日定时任务）
```

### 1.2 策略生成四步法

```
① 拆解画像 → 提取关键维度（产品/受众/目的/能力）
② 设计采集 → 关键词/渠道/来源层级/筛选规则
③ 设计组合 → 根据画像预定义「信号+工具→打法」的模板方向
④ 输出技能 → 生成可执行的定时技能文档 + cron 配置
```

---

## §2 拆解画像（Strategy Decomposition）

按「产品 / 受众 / 目的 / 能力」四个维度从画像推导策略；完整推导表见 `references/decomposition-and-generation-rules.md` §2。

## §3 生成采集策略

- 策略文档结构（`strategy` YAML：`keywords` / `sources` 四层 / `source_rules` / `playbook_directions`）见 `references/strategy-templates.md` §3.1
- 关键词提取（3-5 产品词 + 2-3 受众词 + 2-3 竞品词 → 三元组）、渠道筛选、打法方向生成规则见 `references/decomposition-and-generation-rules.md` §3.2

## §4 生成定时技能

每个客户生成专属定时技能 `c456-<client>-curation`（含画像摘要、关键词、渠道配置、筛选规则、打法组合、执行流程），并配套 cronjob（默认 `0 7 * * *`，投递渠道按客户配置）与客户目录（`c456-sync/clients/<client>/` 存 `profile.json` / `curation-strategy.yaml` / `logs/`）。技能模板、cron 参数与多客户目录结构见 `references/strategy-templates.md` §4。

## §5 执行流程

```
① 加载本技能（c456-strategy-creator）
② 获取客户画像 JSON（来自 c456-client-interview）
③ 执行 §3 策略生成 → 输出采集策略文档
④ 执行 §4 技能生成：
   a. 创建 c456-<client>-curation SKILL.md
   b. 创建 c456-sync/clients/<client>/profile.json
   c. 创建 cronjob
⑤ 告知客户：「您的定制化信息采集已就绪，明早 7:00 开始推送」
⑥ 每天 cron 执行后，收集客户反馈，迭代策略
```

## §6 迭代优化

- 根据客户反馈调整关键词 / 渠道权重 / 打法方向（反馈→调整对照表见 `references/strategy-templates.md` §6.1）
- 每次策略迭代更新 `curation-strategy.yaml` 的 `version` 与 `changelog`（格式见 `references/strategy-templates.md` §6.2）

## §7 AISO 与 §8 技能自我进化

- **AISO（AI 搜索源优化）**：按客户地域/语言加入 `aiso` 配置（目标 AI APP、引用源优化、监控）；主流 AI APP 引用来源表与配置模板见 `references/aiso-and-self-evolution.md` §7
- **自我进化**：客户反馈信号 → 自动调整来源权重/关键词；连续 3 天选中率 <30% 触发调整；内置常识库与启动自检清单见 `references/aiso-and-self-evolution.md` §8

## 参考文件

| 内容 | 文件 |
|---|---|
| 画像拆解表 + 关键词/渠道/打法生成规则 | `references/decomposition-and-generation-rules.md` |
| 策略 YAML / 定时技能模板 / cron / 多客户 / 版本管理 | `references/strategy-templates.md` |
| AISO 模块 + 自我进化 / 常识库 / 自检清单 | `references/aiso-and-self-evolution.md` |
