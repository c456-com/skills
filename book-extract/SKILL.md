---
name: book-extract
description: "书籍素材提取：把 PDF、扫描件或拍照书页提取为可入库的 Markdown 与图片；当用户要把书页/PDF 提取成书籍素材时使用，不用于后续的书籍编译（用 llm-wiki-book）。"
version: 3.2.2
---

# Book Extract（书籍素材提取）

将 **PDF** 或 **拍照书页** 提取为 `raw/books/` 下的 Markdown + 图片，供后续 **llm-wiki-book** 编译。

技能目录：<https://github.com/c456-com/skills/tree/main/book-extract>

## 技能安装（执行前必做）

按 [`references/skill-install.md`](references/skill-install.md)：**检测 → 缺则安装 → 已装则 update → 从 path 加载**。

1. 检测 `book-extract` 是否已安装（`npx skills list --json`）
2. **未安装** → `npx skills add c456-com/skills --skill book-extract -y`（新装后不必再 update）
3. 书籍流水线还需 `llm-wiki-book`、`llm-wiki-domains` — 缺则 `add`；**早已安装**的 → `npx skills update llm-wiki-domains book-extract llm-wiki-book -y`（勿 `check` 全量）
4. 从安装目录的 `path` 读 `SKILL.md`、`references/`、`scripts/` — **禁止** `../llm-wiki-book/...` 相对路径

## 输出目标

```
domains/<domain>/raw/books/<book-name>/
├── images/              # 页图
├── pages/               # page-NNN.md（视觉路径）
│   └── page-001.md      # 1 张图片 = 1 个 page-*.md（不含 .png/.jpg 源图）
└── book.md              # MinerU 路径或合并后的全书 MD（可选）
```

并写 `.extract-meta.yml`（用户选择的 `extract_method`、`vision_mode`、页数）。

### 输出格式（v3.0+）

每个 `page-NNN.md` 的 frontmatter 包含结构化字段：

```yaml
---
type: book-page
extract-backend: openai_compatible
image-index: 1               # 图片序号（1-based），对应 page-001.jpg
book-pages: [iii]           # 印刷书籍页码（可选，模型识别）
chapter: 序                  # 章节标题（可选）
header-text: 全部生命系列    # 页眉文字（可选）
footer-text: 003            # 页脚文字（可选）
---
```

- **核心变更 v3.0**：不再使用文本标记解析。模型直接输出 JSON `{"header_text":..., "footer_text":..., "book_pages":..., "chapter":..., "body":...}`，脚本解析 JSON 写入 frontmatter。
- 1 张图片 = 1 个 page-*.md
- 正文 CJK 空格自动清理
- 附有 `validate_raw_book()` 函数验证整本书的页面质量（缺页/空正文/格式异常）

## 硬性约束

1. **直接问、不试跑、不自动判断** — 收到 PDF 后**立刻**请用户选 A/B（或说明方式）；**禁止**先跑 MinerU、读 PDF 元数据/文字层、拆页抽样、`Read` 识图等任何形式的「探测」再询问或代选
2. **识别方式必须由用户明确确认** — MinerU / 视觉、`agent_native` / `external_api` 均须用户**亲口选定**后方可执行；**禁止**默认、推断或代选
3. **可提示用户自行判断，不可替用户判断** — 可同时附上 [`references/method-choice-guide.md`](references/method-choice-guide.md) 里的**自问表**，教用户**自己**对照特点选型；**禁止**「你的 PDF 是扫描件，建议用视觉」「我看了一下应该用 MinerU」等 Agent 下结论的话术
4. **先预览、用户确认、再执行**；用户未明确回答识别方式前，**不得**写入 `raw/` 或调用 MinerU / 视觉脚本
5. **`external_api` 禁止 Agent 临时写 HTTP/API 代码** — 只能 Shell 调用 `scripts/vision_*.py`
6. **拍照录入禁止 Tesseract / 传统 OCR** — 仅视觉（`vision_mode` 仍须用户确认）
7. 配置读 `.config/book-extract.json`；`defaults.extract_method` 保持 `user_choice`，**禁止**改成 `auto` 或预填路径
8. **临时文件只放 `.tmp/`** — PDF 拆页、拍照预处理、MinerU 中间产出等写入 **`.tmp/book-extract/<book-name>/`**（如 `pages/`、`photos/`、`mineru/`）；**禁止**在项目根创建 `work/`、`out/` 等目录（`.tmp/` 已在 llm-wiki-domains gitignore）

---

## 执行流程（Phases 0–4）

完整命令、话术与示例见 [`references/extraction-workflow.md`](references/extraction-workflow.md)。

| Phase | 要做什么 | 关键门禁 |
|---|---|---|
| **0 确认输入** | 确认输入（PDF 路径或照片目录）、输出域 `domains/<domain>/`、书名（kebab-case + 中文显示名） | 缺项先问清 |
| **1 询问识别方式** | PDF：**立即**问用户选 `A MinerU (mineru)` 或 `B 视觉大模型 (vision)`，可附 [`references/method-choice-guide.md`](references/method-choice-guide.md) 自问表；拍照只有视觉 | 收到用户明确答复前不提取、不探测、不试跑 |
| **2 确认视觉子模式** | 选 `vision` 或拍照后，请用户选 `agent_native`（Agent Read 读图，按 [`references/vision-extract-prompt.md`](references/vision-extract-prompt.md) 写页）或 `external_api`（只调 `scripts/vision_*.py`；本地千问配置示例 [`references/book-extract.example-qwen-local.json`](references/book-extract.example-qwen-local.json)） | 禁止默认；用户确认后写 `.extract-meta.yml` 的 `vision_mode`；记录 `user_confirmed: true` |
| **3 预览与确认** | 展示已确认的 `extract_method`、`vision_mode`、页范围、将创建的路径 | 用户再次确认后才执行提取（识别方式与页范围可合并一轮确认，但不得跳过识别方式确认） |
| **4 验收** | 检查 `raw/books/<book>/` 有 Markdown 与 `images/`；`.extract-meta.yml` 记录用户确认；提示下一步 **llm-wiki-book**（先按 [`references/skill-install.md`](references/skill-install.md) 确保已安装，再读其 `SKILL.md`） | 用户确认项齐全 |

## 脚本文件

| 文件 | 用途 |
|------|------|
| [`scripts/vision_openai_compatible.py`](scripts/vision_openai_compatible.py) | OpenAI 兼容（含本地千问 / LM Studio） |
| [`scripts/vision_anthropic.py`](scripts/vision_anthropic.py) | Anthropic |
| [`scripts/vision_common.py`](scripts/vision_common.py) | 共享配置加载 |

脚本路径以 `npx skills list` 中 **book-extract** 的 `path` 为准。

## 相关技能

- 下一步编译：**llm-wiki-book**（[`references/skill-install.md`](references/skill-install.md) 缺则安装）
- 知识库结构：**llm-wiki-domains**
- MinerU：pdf-converter（仅用户选 `mineru` 时参考）
