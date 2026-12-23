# 架构、目录布局与跨领域检索

## 双层结构

| 层级 | 路径 | 职责 |
|-------|------|----------------|
| **根层** | `./` | 跨领域目标、领域注册表、共享概念、待路由材料、全局 health-check |
| **领域层** | `domains/<name>/` | 自包含的 llm-wiki 实例（raw + wiki + schema/purpose） |

根层在 `wiki/index.md` 中维护**领域注册表**，用于把领域名称映射到路径。每个领域都是完全独立的知识库，遵循标准 llm-wiki 三层架构（raw → wiki → schema/purpose）。根层自身也是一个轻量 meta-wiki，负责跨领域导航、共享概念和知识空白。

## 目录布局

```text
{{PROJECT_NAME}}/
├── AGENTS.md                    ← 根级 schema（本导航层）
├── .gitignore                   ← 包含 .config/ 规则
├── .config/                     ← 技能专用配置（不提交 Git）
├── raw/                         ← 跨领域源材料（子目录按需创建）
├── wiki/                        ← 全局知识层（根层）
│   ├── purpose.md               ← 全局目标、领域边界、关键问题
│   ├── overview.md              ← 跨领域概要、共享主题、知识空白
│   ├── index.md                 ← 全局索引 + 领域注册表
│   └── log.md                   ← 仅追加操作日志
├── domains/                     ← 领域容器
│   └── <domain-name>/
│       ├── AGENTS.md            ← 领域专用 schema
│       ├── raw/                 ← 领域源材料（子目录按需创建）
│       └── wiki/                ← 领域 wiki
│           ├── purpose.md  overview.md  index.md  log.md
└── .tmp/                        ← 临时文件
```

> **子目录按需创建原则**：`raw/articles/`、`raw/books/`、`wiki/concepts/`、`wiki/entities/` 等子目录不在初始化时创建。只有当首次写入对应类型的内容时，才创建对应目录。这样避免了大量空目录占用视野。

## 目录命名标准

按需创建子目录时，使用以下统一命名规则：

| 目录 | 中文名 | 用途 | 所属父目录 |
|------|--------|------|-----------|
| `concepts/` | 概念 | 理论、方法、策略、定义 | `wiki/` |
| `entities/` | 实体 | 人、机构、组织 | `wiki/` |
| `threads/` | 线索 | 多页串联的方法论、全书脉络 | `wiki/` |
| `sources/` | 来源 | 书籍/文章/PDF 摘要 | `wiki/` |
| `products/` | 产品 | 工厂型号、规格参数 | `wiki/` |
| `substances/` | 物质 | 化学元素、化合物、分子 | `wiki/` |
| `cases/` | 案卷 | 法律案卷、判例 | `wiki/` |
| `articles/` | 文章 | 外部文章、报告 | `raw/` |
| `books/` | 书籍 | 书籍逐页提取 | `raw/` |
| `papers/` | 论文 | 学术论文 | `raw/` |
| `quotes/` | 语录 | 引述摘录 | `raw/` |
| `resources/` | 资源 | 链接合集 | `raw/` |
| `tools/` | 工具 | 工具笔记 | `raw/` |
| `work/` | 工作 | 未整理的碎片素材 | `raw/` |

> 所有目录名使用英文小写复数。新类型出现时先在此登记再创建。

## 跨领域检索协议

1. **先读根层**：读取 `wiki/purpose.md`、`wiki/overview.md`、`wiki/index.md`
2. **判断领域**：从领域注册表和全局目的判断问题属于单领域、跨领域，还是待路由
3. **领域内定位**：进入相关 `domains/<name>/`，读取该领域 `wiki/purpose.md`、`wiki/overview.md`、`wiki/index.md`、近期 `wiki/log.md`
4. **跨领域查询**：分别查询相关领域，再把可复用综合写回根层 `wiki/queries/`、`wiki/comparisons/` 或 `wiki/overview.md`
5. **范围隔离**：摄取默认只作用于一个明确领域；跨领域材料先放根层 `raw/work/` 并记录待路由
