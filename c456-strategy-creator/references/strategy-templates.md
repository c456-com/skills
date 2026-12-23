# 策略 / 定时技能 / cron / 多客户模板

## §3.1 策略文档结构

```yaml
strategy:
  client_name: "客户名称"
  
  # 采集关键词（动态，根据画像生成）
  keywords:
    primary: ["核心关键词1", "核心关键词2"]
    secondary: ["辅助关键词1", "辅助关键词2"]
    competitor: ["竞品关键词1"]
    
  # 渠道配置（从 25 个 RSS 源中筛选）
  sources:
    tier1_authoritative: ["TechCrunch", "Ars Technica", "GitHub Blog", ...]
    tier2_industry: ["Latent Space", "Pragmatic Engineer", "TLDR AI", ...]
    tier3_signal: ["Hacker News", "Product Hunt", ...]
    tier4_local: ["36kr", "sspai", "机器之心"]
    
  # 来源优先级规则
  source_rules:
    - "如果 HN 上某个话题 100+ 票 → 搜索该话题的官方源引用"
    - "V2EX/Reddit 的讨论帖只提取话题方向，不直接引用"
    - "X/Twitter 帖子降级为信号提示，不直接收录"
    
  # 打法方向（预定义的「信号+工具→打法」模板）
  playbook_directions:
    - direction: "降本增效"
      signal_pattern: "AI 工具降价/开源替代崛起"
      tool_pattern: "自动化工具/BYOK 模型"
    - direction: "获客增长"
      signal_pattern: "平台算法变化/新渠道崛起"
      tool_pattern: "营销自动化/内容生成工具"
```

---

## §4.1 技能生成模板

每个客户生成一个专属的定时技能 `c456-<client>-curation`，其 SKILL.md 结构如下：

```yaml
---
name: c456-<client>-curation
description: "为 <客户名> 定制的每日信息策展技能。采集策略基于 <画像日期> 的客户画像生成。"
version: 1.0.0
---
```

技能正文包含：
1. 客户画像摘要（关键维度）
2. 采集关键词列表
3. 渠道配置（从 25 个源中筛选）
4. 筛选规则（什么采、什么不采）
5. 打法组合建议（根据画像预定义的方向）
6. 执行流程（步骤化）

## §4.2 Cron 配置

生成的 cronjob 参数：

```yaml
schedule: "0 7 * * *"       # 每天 7:00
skills: ["c456-<client>-curation"]  # c456-voice-journalist 未安装、上游也无，不再写入
deliver: "<客户接收渠道>"
enabled_toolsets: ["terminal", "file", "web"]
```

## §4.3 多客户管理

每个客户独立：
- 一个定时技能（`c456-<client>-curation`）
- 一个 cronjob（`c456-<client>-daily`）
- 一个投递渠道（元宝 DM / Telegram / Email）
- 一个画像 JSON（`c456-sync/clients/<client>/profile.json`）

管理目录结构：

```
c456-sync/clients/
  ├── <client-a>/
  │   ├── profile.json        # 客户画像
  │   ├── curation-strategy.yaml  # 采集策略
  │   └── logs/               # 每日输出日志
  └── <client-b>/
      └── ...
```

---

## §6 迭代优化

### 6.1 反馈循环

客户对每日推送的反馈是迭代策略的关键信号：

| 客户反馈 | 策略调整 |
|---------|---------|
| 「这个方向不对」 | 调整关键词/渠道权重 |
| 「这个打法有用」 | 强化该方向的信号采集 |
| 「这个工具不错」 | 加入工具层的深度调研队列 |
| 「太技术了，看不懂」 | 降低技术源的权重，增加教程/产品评测 |

### 6.2 版本管理

每次策略迭代，更新 `curation-strategy.yaml` 的版本号，记录变更日志：

```yaml
version: 1.2.0
changelog:
  - date: "2026-07-16"
    change: "增加 TechCrunch 源权重，降低 arXiv 权重"
    reason: "客户反馈论文太多，需要更多产品新闻"
```
