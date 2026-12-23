# 净稿处理、描述与 CLI 命令

## 净稿脚本（剥离 frontmatter 与顶部 `#` 标题）

在 `.tmp/` 下生成不含 frontmatter 和顶部 `#` 标题的干净正文：

```bash
cd <wiki-repo>
python3 << 'PYEOF'
import re
with open("c456-sync/<type>/<你的文件>.md") as f:
    content = f.read()
# 去掉 YAML frontmatter
content = re.sub(r'^---\n.*?\n---\n', '', content, count=1, flags=re.DOTALL)
content = content.lstrip('\n')
# 去掉第一个 # 标题行及其后的空行
lines = content.split('\n')
if lines and lines[0].startswith('# '):
    lines = lines[1:]
    while lines and lines[0].strip() == '':
        lines.pop(0)
clean = '\n'.join(lines)
with open(".tmp/<你的文件>-净稿.md", "w") as f:
    f.write(clean)
print(f"净稿：{len(clean)} 字符")
print("第一行:", clean[:80])
PYEOF
```

## 描述参数命令（§2.5）

新版本 CLI 支持 `--description` / `--description-file` 参数优先设置描述（v0.10.0+）：

```bash
# 新建时直接传入
c456 signal new -t "标题" --description "精炼的卡片描述" --body-file body.md
c456 playbook new -t "标题" --description "精炼的卡片描述" --body-file body.md

# 单独更新描述（无需重新传正文）
c456 signal update <id> --description "新的精炼描述"
c456 playbook update <id> --description "新的描述"

# 从文件读取
c456 signal update <id> --description-file .tmp/summary.md
```

## 发布新内容（§3 new）

```bash
# tool（手动指定）
c456 tool new -u <URL> -t "标题" [--auto-resolve-url] --body-file .tmp/<文件>-净稿.md

# signal（手动指定）
c456 signal new -t "标题" --body-file .tmp/<文件>-净稿.md

# channel（手动指定）
c456 channel new -u <URL> -t "标题" [--auto-resolve-url] --body-file .tmp/<文件>-净稿.md

# playbook（长文）
c456 playbook new -t "标题（≤80字符）" --body-file .tmp/<文件>-净稿.md

# walkthrough
c456 walkthrough new -t "标题" --body-file .tmp/<文件>-净稿.md
```

## 更新已有内容（§3 update）

```bash
c456 intake update <id> --body-file .tmp/<类型>-净稿.md
# 或按类型指定：
c456 tool update <id> --body-file .tmp/净稿.md
c456 signal update <id> --body-file .tmp/净稿.md
c456 playbook update <id> --body-file .tmp/净稿.md
```

## 验证线上内容

```bash
c456 intake show <id> | head -10
```

- **合格**：正文第一行是 `##`、导语段落、配图 markdown 或 `>` 引语。
- **不合格**：第一行是 `---`、`c456-*` 元数据 → frontmatter 未剥离，用 `update` 修正。
