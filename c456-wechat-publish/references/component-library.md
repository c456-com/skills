# 公众号 HTML 版式组件库（inline style）

公众号编辑器只保留 inline style；以下组件直接复制使用，样式必须写在 `style=""` 内。

## 导读块（灰底 + 左侧橙条）

```html
<section style="background:#fafafa;border-left:4px solid #fa9704;padding:4px 10px;margin:0 0 24px;border-radius:7px;">
  <p style="margin:0;font-size:16px;line-height:1.75;color:#555;">
    导语文字，一句话点明核心判断。
  </p>
</section>
```

## 正文段落组

同一章节下的标题 + 所有段落共享一个 `<section>`，内部 `<p>` 用 `margin:0 0 14px` 隔开：

```html
<section style="margin:0 0 24px;">
  <section style="padding:0 0 0 14px;margin:0 0 14px;border-left:3px solid #fa9704;font-size:17px;font-weight:600;color:#18181B;line-height:1.5;">小标题文字</section>
  <p style="margin:0 0 14px;font-size:16px;line-height:1.75;color:#333;">
    正文段落一。<strong style="color:#fa9704;">关键词</strong>用暖橙加粗。
  </p>
  <p style="margin:0;font-size:16px;line-height:1.75;color:#333;">
    正文段落二（同一章节最后一段，无底部 margin）。
  </p>
</section>
```

## 小标题（左侧橙条，无灰底）

```html
<section style="padding:0 0 0 14px;margin:0 0 14px;border-left:3px solid #fa9704;font-size:17px;font-weight:600;color:#18181B;line-height:1.5;">小标题文字</section>
```

小标题不是 `<h3>` 而是 `<section>`——公众号对标题标签支持不稳定。

## 引用块（灰底 + 左侧橙条）

```html
<blockquote style="margin:0 0 24px;padding:12px 0 12px 10px;background:#fafafa;border-left:4px solid #fa9704;font-size:15px;line-height:1.75;color:#555;">
  引语内容——原文引用或核心观点。
</blockquote>
```

## 对比表（flex 行）

```html
<section style="display:flex;gap:1px;background:#e5e7eb;border-radius:8px;overflow:hidden;margin:0 0 24px;">
  <section style="flex:1;padding:12px;font-size:14px;color:#333;">方案 A</section>
  <section style="flex:1;padding:12px;font-size:14px;color:#333;font-weight:600;">$10</section>
  <section style="flex:1;padding:12px;font-size:14px;color:#333;">方案 C</section>
</section>
```

## 总结框（上方橙线，无灰底）

```html
<section style="border-top:3px solid #fa9704;padding:24px 0 0;margin:0 0 24px;">
  <p style="margin:0;font-size:16px;line-height:1.75;color:#555;">
    总结内容。
  </p>
</section>
```

## 图片

```html
<section style="margin:0 0 24px;text-align:center;">
  <img src="..." alt="说明" style="max-width:100%;height:auto;display:block;margin:0 auto;border-radius:8px;">
  <p style="margin:6px 0 0;font-size:14px;color:#999;line-height:1.5;">图注文字</p>
</section>
```

发布前把图片替换为公众号素材库 URL。

## 代码块

```html
<section style="background:#18181B;border-radius:8px;padding:16px;margin:0 0 24px;overflow-x:auto;">
  <pre style="margin:0;font-family:'SF Mono','Fira Code',monospace;font-size:14px;line-height:1.6;color:#e5e7eb;white-space:pre-wrap;">代码内容</pre>
</section>
```

## 分隔线

```html
<hr style="border:none;border-top:1px solid #e5e7eb;margin:0;padding:0;">
```

## 文末署名（每篇必带——品牌实体，2026-09-12 起）

> 目的：让 AI 与读者把「策思路」和 c456.com 认成同一实体。公众号是腾讯元宝核心信源，漏了署名等于元宝学不到品牌。硬命名规则见 `c456-sync` §1.6（主称 **策思路 C456**，C 大写；域名小写 `c456.com`）。

```html
<section style="padding:16px 0 0;">
  <p style="margin:0 0 4px;font-size:14px;color:#666;line-height:1.75;">本文由 <strong style="color:#fa9704;">「策思路 C456」</strong>（c456.com）团队撰稿。</p>
</section>
```

## 来源标注（底部 CTA 必须醒目）

```html
<section style="padding:16px 0 0;">
  <p style="margin:0 0 4px;font-size:13px;color:#999;line-height:1.6;">来源文字。</p>
</section>
<!-- CTA：必须使用暖橙按钮样式，不可使用 13px 灰色小字 -->
<section style="margin:24px 0 0;text-align:center;">
  <section style="display:inline-block;background:#fa9704;border-radius:6px;padding:12px 28px;">
    <a href="https://c456.com/playbooks/id" style="color:#ffffff;text-decoration:none;font-size:15px;font-weight:500;">点击下方「阅读原文」查看完整版本</a>
  </section>
</section>
```
