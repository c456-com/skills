# §D 每日信息策展（Daily Curation）展开

每日信息采集与精选流程。可由 cron 自动执行（每天早上 7:00），产出每日信号精选（草稿）并推送清单给用户。当前四轨框架与检验标准以 `c456-curation-philosophy` 技能 §1.4 / §5 为准。

## §D.0 策展哲学：不为信息而信息

c456 不是新闻媒体。策展的终极目的是 **为用户出可执行的方案**，不是报道行业动态。

**核心检验（每条收录前必问）：**
```
1. 这个信息能帮目标用户出什么具体的方案？
2. 这个方案需要用户花多少钱/多少时间实施？
3. 用户看了方案后能直接动手做什么？
```
三条都答不出的信息不采。宁可每天 0 条，不凑 15 条没用的。（轨道 A/B 按 `c456-curation-philosophy` §5.2 判定，不套此门槛。）

**打法三段论：**
```
信号（从信息中提取趋势） + 工具（具体产品/方法） → 打法（可执行的方案）
```

采集信息时，脑子里必须同时想两件事：
- 这条信息背后是什么**信号**？
- 这个信号可以和哪个**已有的工具/方法**结合，打出什么**打法**？

**GEO/AIO 方向（2026-07 更新）：**
策展的核心领域聚焦**中小品牌的 GEO/AIO（AI 搜索优化）**。每条信息必须能回答「这个信息能帮中小品牌做什么？」。客户画像从「小企业主/自由职业者」更新为「中小品牌负责人、市场运营人员、独立站站长」。详见参考文件中的 cron prompt 版本历史和品类分类。

**AISO（AI Search Optimization）方向：**
策展必须服务于「让目标用户在豆包/元宝/DeepSeek 等 AI 搜索中能找到你」这个终极目标。每条信息都要考虑：这个信息可以怎么转化成在 AI 引用的平台（公众号/知乎/百家号）上分发的内容。详见 `c456-strategy-creator` §7（AISO 模块）。

**客户画像驱动：** 策展前必须先有客户画像（产品/受众/目标/能力）。画像是动态的，每次迭代调整。画像采集使用 `c456-client-interview` 技能，策略生成使用 `c456-strategy-creator` 技能。

**技能自我进化：** 如果客户连续指出策展方向不对，**不是客户的问题，是你的筛选策略有问题**。不要问客户「要不要加新来源」——你是专家，你自己去判断哪里出了问题、需要加什么源、调什么权重，然后立即调整。详见 `c456-strategy-creator` §8（自我进化）。

详见 `c456-curation-philosophy` 技能（哲学层）。

## §D.01 来源多样化规则（2026-07-28 新增）

策展的 RSS 源按品类分为 A-G 七类（品类 G 专用于轨道 2 和轨道 3；四轨化后轨道名以 `c456-curation-philosophy` §1.4 为准）。cron prompt 必须包含以下规则并用品类标注每条条目：

**强制规则：**
1. **每天至少覆盖 2 个不同品类**
2. **单个域名不超过 4 条**
3. 如果某个品类当天无合适信息，可以不选
4. 如果大部分内容来自同一品类，选该品类最有价值的 3-4 条，其余从其他品类补充

**品类分类：**
- **A — GEO / AI 搜索优化**：Search Engine Land、Moz、SEJ、Google Search Central、Perplexity
- **B — 品牌营销 / 内容策略**：CMI、HubSpot、Animalz、SparkToro、Neil Patel
- **C — AI 行业动态**：TechCrunch、VentureBeat、Ars Technica、Latent Space、Simon Willison、TLDR
- **D — 中国生态**：36kr（只取 AI/创业/品牌相关）、机器之心、sspai、ChineseSEO
- **E — 商业 / 策略**：SaaStr、DHH、Jason Fried、Smart Passive Income、GitHub Blog、LangChain
- **F — 工具发现**：Product Hunt（不定期）
- **G — 格局/储备**（需标注「轨道2」或「轨道3」）：不限来源，任何领域的信息，只要符合轨道 2（格局信号）或轨道 3（材料储备）的检验标准即可收录

**blogwatcher 失败时的 fallback 源（必须覆盖 ≥3 个品类）：** Search Engine Land、Content Marketing Institute、TechCrunch AI、Moz Blog、HubSpot Marketing、TLDR AI、36kr、Simon Willison。

**cron prompt 变动风险：** cron job 的 prompt 可能在另一会话中被覆盖。每次修改后应 `cronjob action='list'` 确认 `prompt_preview` 与写入的一致。参见 `daily-curation-cron.md` 的踩坑记录。

**⚠️ 禁止 [SILENT]**：策展 cron 的最终输出不能是 `[SILENT]`。如果当天没有值得策展的信息，也要输出一句说明。用户需要知道 cron 在正常运转。

## §D.02 三轨并行（旧版记录，现行四轨见 c456-curation-philosophy §1.4）

> 为解决「信息面变窄」，2026-07-30 引入三轨；2026-09-12 已升级为四轨并取消固定配额。以下为历史版本，仅用于理解旧 cron prompt：

- **轨道 1：GEO/AIO 实操（原核心轨道）**：检验标准「能帮中小品牌直接动手做什么」；5-8 条/天；格式「→ 价值 + 📌 可组合打法」；进入每日精选信号正文
- **轨道 2：行业格局信号（可选）**：检验标准「如果成立，我们之前的什么假设会变化」；0-5 条/天；不需要打法建议，写「值得关注的原因」和「挑战的假设」；纯列表推送，不进入信号正文
- **轨道 3：材料储备（可选）**：检验标准「能成为未来哪个主题的来源」；0-3 条/天；只进 raw/素材库，不进信号
- **推送格式**：每日推送用分隔线分为三段（轨道 1 / 轨道 2 / 轨道 3）。

## §D.03 品类 G — 格局/储备

在 A-F 六类基础上新增品类 G，专用于轨道 2 和轨道 3，不限来源领域。聚焦：改变前提的格局信号、未来主题的素材储备。

## 双层信源策略

RSS 源分为两层，处理方式不同：

**Tier 1 — 权威源（直接作为内容来源）**
官方博客（GitHub/Google AI/LangChain/AWS 等）、科技媒体（TechCrunch/Ars Technica/VentureBeat/36kr/机器之心等）、arXiv 论文。
→ 这些源的条目可直接收录，内容作为引用来源。

**Tier 2 — 信号雷达（只检测热点，不直接引用）**
Hacker News、V2EX、Product Hunt、Indie Hackers、X/Twitter 转链。
→ 如果某个话题在这些源上出现热度（高票/高赞/多帖讨论），不要直接引用社区帖子本身。改为：搜索该话题的官方来源（官方博客、权威媒体报道），引用官方源。

## 来源质量优先级

按以下优先级选择引用来源：
1. **官方公告**（公司博客、官方新闻稿）— 最高优先级
2. **权威科技媒体**（TechCrunch/Ars/36kr/The Register 等）— 第二优先
3. **行业分析/深度博客**（Simon Willison/Pragmatic Engineer/SaaStr 等）— 第三优先
4. **X/Twitter 转链、社区讨论帖、V2EX/Reddit 帖子** — 仅当找不到官方源且内容本身有价值时才用，且需标注来源类型

## blogwatcher 运维

blogwatcher 数据库位于 `~/.blogwatcher-cli/blogwatcher-cli.db`（SQLite）。检查源是否正常：

```bash
# 检查 feed_url 缺失
sqlite3 ~/.blogwatcher-cli/blogwatcher-cli.db "SELECT id,name,feed_url FROM blogs WHERE feed_url IS NULL OR feed_url='';"

# 查看各源近期文章数
sqlite3 ~/.blogwatcher-cli/blogwatcher-cli.db "SELECT b.name,COUNT(a.id) FROM articles a JOIN blogs b ON a.blog_id=b.id WHERE a.published_date>='7天前日期' GROUP BY b.name ORDER BY COUNT(a.id) DESC;"

# 新增源
sqlite3 ~/.blogwatcher-cli/blogwatcher-cli.db "INSERT INTO blogs (name,url,feed_url) VALUES ('名称','首页URL','RSS URL');"
```

常见问题：**feed_url 为空时 blogwatcher 无法抓取 RSS 内容**（它会尝试 scrape 首页 HTML 但产出通常为零）。新增源或发现某源长期无产出时，首先检查 feed_url 是否正确设置。

## 流程

1. **采集**：`BLOGWATCHER_SILENT=1 BLOGWATCHER_WORKERS=6 blogwatcher-cli scan` 扫所有 RSS 源。如果当天已有 cron 执行过的文章会被标记已读，scan 只产出新文章。

   **如果 blogwatcher 失败或无输出：** 不要停下来。用 `curl -sL` 从以下源直接抓取最新文章（注意覆盖 ≥3 个品类）：
   - Search Engine Land: `https://searchengineland.com/feed`
   - Content Marketing Institute: `https://contentmarketinginstitute.com/feed/`
   - TechCrunch AI: `https://techcrunch.com/category/artificial-intelligence/feed/`
   - Moz Blog: `https://moz.com/blog/feed`
   - HubSpot Marketing: `https://blog.hubspot.com/marketing/feed`
   - TLDR AI: `https://tldr.tech/api/rss/ai`
   - 36kr: `https://36kr.com/feed-newsflash`
   - Simon Willison: `https://simonwillison.net/atom/entries/`

2. **精选**：选出与客户画像匹配的**最多 20 条**
   - 必须通过「出方案」检验（见 §D.0）
   - 宁可每天 0 条，不凑 15 条没用的
   - 来源多样化，三个层级都有覆盖
   - 排除纯娱乐、消费电子、金融行情等无关内容

3. **阅读原文 + 溯源**：对**每一条**精选条目：
   - 如果是 Tier 2 社区源发现的热点 → 确认话题方向
   - 用 `curl -sL <URL>` 获取原文内容，提取核心事实
   - 必须实际阅读正文后写摘要，禁止仅凭标题臆断

4. **撰写条目**：每条写 2-3 句内容简介 + `→ 价值：` 开头的一句话价值点评，必须标注引用来源类型（如「官方博客」「TechCrunch 报道」「arXiv 论文」）

5. **创建信号**：将全部条目合并到**一条**信号（草稿），用 `npx c456-cli signal new -t "c456 每日信号精选 | YYYY-MM-DD" --body-file .tmp/daily-digest.md`。当天已有则用 `signal update` 更新。不可一条一信号。`new` 成功输出 ID 后，把当天 digest 正文存档到 `.tmp/daily-digest-YYYY-MM-DD.md`（供下次查重：先读上一天 digest，避免重复收录同源文章）。

6. **回填 wiki/c456-meta.yml**：把新 signal ID 登记进 `wiki/c456-meta.yml`（每日信号 `sync_path: null`），并追加 `wiki/log.md`。
   - **⚠️ 坑：`patch` 工具编辑不了 c456-meta.yml** —— 该文件是 markdown（内含 ```yaml 代码块），整体不是合法 YAML，patch 工具做 YAML 校验会拒绝写入（报 `candidate content fails .yml syntax validation`）。**不要用 patch 工具改这个文件**。正确做法是 python 字符串插入：读文件 → 以最后一个 entry 的 `    wiki_pages: []\n\n\n---` 为锚点 replace（新 entry + `\n---`）→ 写回。锚点必须唯一，找不到就报错别硬写。完整脚本见 `daily-curation-backfill.md`。

7. **推送清单**：以纯列表格式（不带分类标题）推送给用户，让其选择哪些需要公开发布。

## 当面选稿格式（用户已确认 2026-07-28）

当用户从每日精选清单中当面选稿并要求展示时，每条独立成块：

```
**N — 中文提炼标题** — 品类 X
[原文标题](https://example.com/article)
描述说明（2-3 句，含具体数据点或引语）
→ 采纳建议：这个信息可以直接用来做什么（GEO 实操、内容素材、策略论据、产品方案素材等）
```

与 cron 自动推送格式的区别：

| 场景 | 格式 | 说明 |
|------|------|------|
| cron 自动推送 | 「→ 价值 + 📌 可组合打法」 | 方便用户批选，偏策展视角 |
| **当面选稿** | 「N. 标题 + 原文链接 + 描述 + → 采纳建议」 | 用户已确认此格式（2026-07-28），更直接，突出可操作性 |

当面选稿时数量可到 20 条，不硬性限制 15 条。

## 信号内容格式规则

| 规则 | 说明 |
|------|------|
| **列表格式** | 纯数字列表，不用分段标题、不用分类区块 |
| **标题链接** | 每条标题必须是 `[标题](URL)` 格式，可点击跳转 |
| **数量上限** | 最多 **20 条**（用户当面选稿时可到 20；cron 自动推送建议 ≤15） |
| **阅读要求** | 必须阅读原文后写摘要，不可凭标题臆断 |
| **价值格式** | 以 `→ 价值：` 开头，一句话，从目标客户角度写 |
| **来源标注** | 每条必须标注来源类型（官方博客/科技媒体/行业分析/论文） |
| **打法建议** | 每条末尾加 `📌 可组合打法：` 提示可以和什么工具/方法结合 |

## 注意事项

- 用户从清单中选要公开发布的条目，不要预设哪些会被选中
- 信号创建为草稿（`raw/approved`），不执行 `--publish`
- 每日只创建一条信号（全部条目合并在内），不要一天多条
- 标题用 `c456 每日信号精选 | YYYY-MM-DD` 格式
- 正文第一段会被 c456 自动提取为列表卡片描述，所以第一条的简介就是当天浓缩摘要
- **必须使用 `--description` 参数**设置一条精炼的卡片描述（用第 1 条简介即可）——这样描述可控，不被正文截断污染
- **必须阅读每篇原文**再写简介和判断，禁止仅凭标题/摘要臆断内容价值
- **自我进化**：如果客户说「这消息没用」或连续拒绝你的推送，**不是客户的问题**。立即检查：来源是否匹配画像？关键词是否过时？筛选规则是否太宽？然后自己调整，不问客户「要不要加这个源」

## 自检清单

- [ ] 轨道 1 有 5-8 条（[旧版三轨清单，四轨后按 curation-philosophy §1.4：无配额，无合格即 0]）
- [ ] 轨道 1 覆盖 ≥2 个品类
- [ ] 轨道 1 条目标题是 `[标题](URL)` 可点击链接
- [ ] 轨道 1 每条都实际阅读了原文才写简介
- [ ] 轨道 1 每条有 `→ 价值：` 点评（从目标客户角度写）
- [ ] 轨道 1 每条有 `来源：` 标注（标注类型：官方博客/科技媒体/行业分析/论文）
- [ ] 轨道 1 每条有 `📌 可组合打法：` 建议
- [ ] 轨道 2 条目（如有）标注「格局」标签
- [ ] 轨道 2 条目写明了「挑战了什么假设」
- [ ] 轨道 3 条目（如有）写明了入库路径
- [ ] 轨道 1 信号正文用 `--description` 设了卡片描述
- [ ] 轨道 1 纯数字列表，无 `##` 分类标题
- [ ] 单个域名 ≤4 条
- [ ] 每一条轨道 1 条目都通过了「出方案」检验
- [ ] 最终输出不是 `[SILENT]` — 永远有输出
- [ ] blogwatcher 失败时用 `curl -sL` 直接抓取了关键源（≥3 个品类）
- [ ] **cron prompt 未被意外覆盖**：用 `cronjob action='list'` 确认 `prompt_preview` 正确

## 常见错误

| 错误做法 | 正确做法 |
|---------|---------|
| 一篇博客发多条信号 | 每日只建一条 |
| 忘记 `--description` 参数 | 卡片描述从正文截断，显示不友好 |
| 未阅读原文就写简介 | 内容空洞，被用户退回 |
| 凑满 15 条，不管有没有用 | 宁可 0 条，不凑数 |
| 向客户「要不要加这个源」 | 你是专家，自己判断调整 |
| 写行业价值而不是客户价值 | 每条 `→ 价值：` 从目标客户角度写 |
| 最终输出 `[SILENT]` | 永远有输出——没内容也要告知用户今日无匹配信号 |
| blogwatcher 失败就停下 | 用 `curl -sL` 直接抓取关键源（Search Engine Land / TechCrunch / Moz / TLDR / 36kr / CMI / HubSpot / Simon Willison）|
| **来源单一化** | 所有条目来自同一域名 → 强制按品类分类选源，每天 ≥2 品类，单域名 ≤4 条 |
| **cron prompt 被意外覆盖** | cron job 的 prompt 可能在另一会话中被覆盖。修改后必须 `cronjob action='list'` 确认 `prompt_preview` 正确 |
