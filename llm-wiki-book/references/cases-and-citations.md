# 故事、案例与来源出处规范

## 故事和案例是一等知识对象

故事和案例不是摘要中的可选点缀。只要它们展示问题背景、行动过程、变化机制、结果、失败原因或适用边界，就应作为可查询知识对象处理。

案例页建议结构：

```markdown
# 案例名称

---
type: case
source: [[书籍来源页]]
book_location: "chapter/page/window"
confidence: medium
---

## 背景

## 问题

## 行动

## 过程

## 结果

## 启发

## 适用边界

## 来源位置
```

案例页或案例条目必须链接到相关 `[[概念]]`、`[[方法]]`、`[[场景]]`、`[[来源页]]`。如果一个故事支撑某方法，应在方法页回链该案例；如果故事显示方法失败，应链接到边界或反例段落。

抽取案例时要区分：

- 书中明确发生的真实案例。
- 作者构造的假设场景。
- 研究、实验或统计材料。
- 用户要求时临时类比出的说明。

前三类可入库，但必须标注类型；第四类不能伪装成书中案例。

## 来源出处规范

所有从书籍编译的 wiki 页面都必须有标准化的出处信息，确保"事实→raw 页面→PDF 页码"双向可追溯。

### 统一出处格式

每个衍生页（concept / entity / thread / source / case 等）页尾必须包含"来源"章节：

```markdown
## 来源

- **书籍**: [[source-page-name]] — 第 X 章：章节名
- **页码范围**: 第 XX-YY 页（PDF 页码约第 XX-YY 页）
- **PDF**: {{PDF_FILENAME}}（完整路径在 `.extract-meta.yml`）
```

出处信息来自 raw/books/ 的 `.extract-meta.yml`（PDF 路径）和各 page-*.md 的内容分析（章节标题、页码）。

### 行级溯源 `^[page-NNN.md]`

概念页中每个关键事实、定义、结论后面用 `^[page-NNN.md]` 标注来源的 raw 页面：

1. 读取 raw 页面的内容 + frontmatter（含 `page-indices` → PDF 页码）。
2. 提取该页的核心论据，写入概念页后立即追加 `^[page-NNN.md]`。
3. 1 张图片 = 1 个 page-*.md（book-extract 产出已是 1:1），不存在"两页合一份"的情况。

### 来源摘要页

`wiki/sources/<book>.md` 是本书知识的入口页：

- 命名与 raw 呼应；frontmatter 含 `raw:` 字段溯源到 raw/books/ 路径。
- frontmatter 必须维护 `derived:` 字段，记录本来源衍生的所有概念/线索/案例/实体/查询页（随 ingest 自动更新）。
- 页内"衍生知识"章节，列出所有从本来源编译的 wiki 页，每页一行 Wikilink。
