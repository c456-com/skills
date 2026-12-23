# 端到端示例与封面截图操作

## 完整端到端示例

用户说：「收录 https://www.shoplazza.cn/ 到 c456 并且对外发布，配图用 https://www.shoplazza.cn/why-choose-shoplazza」

```
1. 调研 → 电商独立站建站平台 SaaS，tool 类型
2. 调研信息写入 c456-sync/tool/shoplazza.md
3. c456 browser start（如未运行）
4. c456 screenshot https://www.shoplazza.cn/why-choose-shoplazza -o .tmp/shoplazza-hero.png
5. c456 asset upload -f .tmp/shoplazza-hero.png → 得到 asset:N
6. 拼接 body：第一行 ![店匠官网](https://c456.com/our-assets/N/... "c456:asset:N")
   后接正文（## 起，符合 c456-sync 格式）
7. 写净稿到 .tmp/shoplazza-净稿.md
8. c456 tool new -u https://www.shoplazza.cn/ --auto-resolve-url -t "店匠 | 独立站建站" --body-file .tmp/shoplazza-净稿.md
   → 输出 ID: N（此时是草稿，仅自己可见）
9. c456 tool update N --publish  ← 对外发布！
10. 回填本地 c456-sync + wiki 元数据
```

## 封面截图步骤（§1）

适用范围：tool / channel 类型收录必须配封面截图。

```bash
# 1. 启动 CDP（如未运行）
c456 browser start

# 2. 截取官网首屏（视口截图，不加 -f）
c456 screenshot <官网URL> -o .tmp/<name>-hero.png

# 3. 上传到素材库
c456 asset upload -f .tmp/<name>-hero.png
# 输出：id: <asset_id>, previewUrl: https://c456.com/our-assets/...

# 4. 正文开头写入配图
# ![标题-hero](c456:asset/<asset_id>)

# 5. 清理
rm .tmp/<name>-hero.png
```
