---
name: short-viral-content
category: social-media
tags: [short-video, marketing, content-strategy, keywords, xiaohongshu, douyin, wechat]
description: "短视频爆款内容：基于真实搜索长尾词与人群偏好，为小红书、抖音、视频号生成标题、关键词、描述与话题标签；当用户要做短视频平台的内容包装或爆款标题调研时使用。"
version: 1.2.1
author: c456-com
license: MIT
platforms: [macos, linux]
metadata:
  hermes:
    tags: [short-video, marketing, content-strategy, keywords, xiaohongshu, douyin, wechat]
    related_skills: [product-niche-discovery, web-research-scraping]
---

# Short Viral Content — 短视频爆款内容引擎

> **每个关键词、每个标题，必须有真实数据支撑。** 不靠 AI 脑补。

## 输入

| 字段 | 说明 | 示例 |
|------|------|------|
| **中心思想** | 视频核心信息 | "知识库对外部署市场有个零竞争空白" |
| **受众人群** | 目标用户 | 创业者、产品经理 |
| **人群偏好** | 痛点/兴趣 | AI焦虑、找方向、真实案例 |

## 两步数据采集（实测可用）

### Step 1: 百度联想词 → 真实搜索长尾

唯一经过实测确认可用的公开中文关键词数据源。

```bash
curl -s "https://www.baidu.com/sugrec?prod=pc&wd=你的种子词"
```

示例输出（搜索"知识库"）：
```
知识库官网入口, 知识库ai, 知识库是什么,
知识库搭建实施步骤, 知识库工具, 知识库怎么建立,
知识库与RAG的区别, 知识库 obsidian
```

**用法**：百度用户每天都在搜这些词 → 直接反映真实需求 → 用作标题/标签。

**评估法则：**
- 联想词越具体 = 长尾流量越大
- 含工具名/场景名 = 高价值流量入口
- 对比类词（"X vs Y"）= 竞品截流

### Step 2: web_search 平台索引 → 真实标题模式

```python
from hermes_tools import web_search

# 用 site: 搜索看平台标题长什么样
r = web_search("site:zhihu.com 知识库 自部署 推荐")
for item in r["data"]["web"]:
    print(item["title"], item["description"][:100])
```

**看什么：**
- 标题结构：数字开头？问句？情绪词？
- 哪些关键词反复出现
- 描述中有没有"万赞""爆款"信号

更多接口命令与可靠度对比见 `references/keyword-api-commands.md`。

## 标题生成

按平台差异化产标题（不要三平台复制粘贴）：

| 平台 | 字数 | 主打钩子 | 详细公式 / 数据 |
|------|------|---------|----------------|
| 小红书 | 15-25 字 + emoji | 数字开头 / 情绪词 / 身份标签 | `references/title-formulas.md` |
| 抖音 | 10-20 字，前 3 字钩子 | 反常识 / 第一人称 / 数字+对比 | `references/title-formulas.md` |
| 微信视频号 | 20-30 字，价值前置 | 价值前置 / 身份标签 | `references/title-formulas.md` |

三大平台人群、标题与标签策略对比见 `references/platform-differences.md`。

## 完整输出格式

每轮输出：种子词 → 百度联想词发现 → 三平台推荐标题（含标签与数据依据）→ 核心标签 / 辅助标签。完整 YAML 样例见 `references/output-template.md`。

## 实测无效的方法（不要用）

小红书/知乎 API、抖音搜索接口、5118、微信指数、千瓜/新红/灰豚、百度搜索结果数、Google Suggest 等均不可编程或缺数据；完整原因表见 `references/keyword-api-commands.md` 末尾。

## 验证原则

- 每个关键词来自百度联想词 API（唯一可靠的数据源）
- 每个标题标注了钩子类型和参考数据
- 三个平台的标题做了差异化，不是复制粘贴

## 参考文件

- `references/title-formulas.md` — 标题公式库 + 各平台高互动结构数据
- `references/platform-differences.md` — 三大平台对比
- `references/keyword-api-commands.md` — 百度联想词 API 命令、可靠度总结与无效方法
- `references/output-template.md` — 完整输出 YAML 样例
