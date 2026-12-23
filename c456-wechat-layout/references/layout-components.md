# 公众号排版：层级 HTML 模板、配图与深色模式

## 一、四层 HTML 模板

### 一级标题（章节）—— 橙色序号块 + 粗黑 + 细线

每章一个，编号两位。全文唯一用“色块”的地方：

```html
<section style="margin:44px 0 14px;">
  <section style="display:flex;align-items:center;gap:10px;">
    <section style="width:26px;height:26px;border-radius:8px;background:#fa9704;color:#ffffff;font-size:13px;font-weight:700;text-align:center;line-height:26px;">01</section>
    <section style="font-size:20px;font-weight:700;color:#18181B;letter-spacing:.01em;line-height:1.4;">章节标题</section>
  </section>
  <section style="height:1px;background:#e8e4dd;margin:14px 0 0;"></section>
</section>
```

上方 44px 把上一章彻底断开；1px 浅灰线是章节分界符。

### 二级标题（小节）—— 左侧橙条

```html
<section style="margin:28px 0 12px;padding:0 0 0 12px;border-left:3px solid #fa9704;font-size:17px;font-weight:600;color:#18181B;line-height:1.5;">小节标题</section>
```

### 正文 —— 16px / 行高 1.9 / 段间 18px

```html
<p style="margin:0 0 18px;font-size:16px;line-height:1.9;color:#333;">…</p>
```

行高用 1.9 而不是 1.75：手机屏上更松，长文不易串行。一节最后一段 margin 归 0。

### 重点：三档，不要只用一种

| 档 | 样式 | 用在哪 |
|---|---|---|
| 判断句 | `<strong style="font-weight:600;color:#18181B;">` | 全文论点、结论句 |
| 关键概念 | `<strong style="font-weight:600;color:#fa9704;">` | 术语、反常识点，一节最多 2 处 |
| 荧光笔 | `<span style="background:linear-gradient(transparent 58%, rgba(250,151,4,0.38) 58%);">` | 金句、要读者记住的短语 |

**荧光笔用渐变没问题，关键是颜色用 rgba 半透明**（`rgba(250,151,4,0.38)`）：浅色底上透出浅橙、深色底上透出暗橙，两种模式都看得见。写死 `#ffe9c6` 这种实色底就相反——深色模式下会变成一块浅橙底，字就糊了。

三档混用才有节奏；全篇一种橙色加粗等于没强调。

### 金句块（一节一个呼吸口）

上下两条细线夹住的居中大字，一节最多一次：

```html
<section style="margin:0 0 34px;padding:26px 0;border-top:1px solid #efece6;border-bottom:1px solid #efece6;text-align:center;">
  <p style="margin:0;font-size:19px;font-weight:600;color:#18181B;line-height:1.75;">一句话<br>分两行</p>
</section>
```

### 结尾块（浅底 + 三行）

```html
<section style="margin:34px 0 0;padding:30px 22px;background:#faf8f4;border-radius:12px;text-align:center;">
  <p style="margin:0 0 10px;font-size:12px;letter-spacing:.22em;color:#b0aaa3;font-weight:600;">写在最后</p>
  <p style="margin:0;font-size:18px;font-weight:600;color:#18181B;line-height:1.85;">第一行<br>第二行<br><span style="color:#fa9704;">收尾金句</span></p>
</section>
```

> 深色模式优先：结尾块/导读块底色改成半透明 `rgba(128,128,128,0.10)` / `rgba(250,151,4,0.07)`，块内文字不写色（见下文「深色模式」）。

## 二、配图 HTML

图跟着段落走，读完一段看一张。**不要做左右滑动图集**——手机上滑不动、看不全，用户会直接否掉。

```html
<section style="margin:8px 0 24px;text-align:center;">
  <img src="..." style="width:82%;height:auto;display:inline-block;border-radius:10px;">
  <p style="margin:9px 0 0;font-size:12px;color:#a8a29e;line-height:1.55;">图注：一句话说明这张图在讲什么</p>
</section>
```

- 宽度 **82%** 居中：100% 的 3:4 图会占掉一屏多，82% 让图文交替得动
- 一张图只配一段，图注写“这张图在讲什么”，不写“图 1”
- 图放在**它解释的那段之后**，不是章节开头
- 配图一律 **3:4**（1080×1440 或 810×1080）：横屏 1920 在正文里只缩到 0.35 倍，48px 说明字显示成 17px，全糊。3:4 是 0.63 倍，同样 48px 显示 30px

## 四、深色模式：背景和正文颜色都交还微信

这是踩过两次坑才想明白的一条。深色模式看不见，不是“暗色文字要改成亮色”，而是**根本不该写死颜色**。

| 元素 | 做法 | 原因 |
|---|---|---|
| 正文 `<p>` | **不写 `color`** | 微信自动反色，浅色模式黑字、深色模式白字 |
| 一级/二级标题 | **不写 `color`** | 层级靠字号 + 字重 + 间距，不靠颜色 |
| 判断句加粗 | `font-weight:600`，不写色 | 同上 |
| 正文根容器 | **不写 `background`** | 写死白底搭配自动反色文字 = 白白抵消 |
| 强调色 | 保留 `color:#fa9704` | 橙色在两种底色上都够对比度 |
| 有底色的块（导读/结尾） | 底色改半透明：`rgba(128,128,128,0.10)` 或 `rgba(250,151,4,0.07)`，块内文字也不写色 | 半透明灰/橙叠在什么底色上都协调；写死 `#fafafa` 在深色页面里就是一块刺眼的白纸 |

自检命令（交付前跑一遍）：

```bash
# 正文段落不应该有写死的 color，只允许强调色/图注/带底块
grep -o 'color:#[0-9A-Fa-f]*' article.html | sort | uniq -c | sort -rn
```

预览页一定要带一个**深色预览开关**（`body.dark #js_content { background:#1b1b1b; color:#e8e8e8 }`），交付前自己先切一遍看。
