# 讲解型短视频：技术要点、验证与排查

## 虚拟相机要 seek 安全

GSAP 在 `tl.seek()` 时不触发 `onUpdate`，所以相机不能用回调驱动，要**属性 setter**：

```js
const camera = { _u:0, get u(){return this._u;}, set u(v){ this._u=v; applyCamera(v); } };
tl.to(camera, { u: 1, duration: 4, ease: "power2.inOut" }, 0);
```

## SVG 里 transformOrigin 用 bbox 相对值

GSAP 对 SVG 元素的 `transformOrigin` 是**相对元素 bbox 的**，不是用户坐标。手臂/腿的轴心：

- 从左上角开始的路径（右臂）→ `"0px 0px"`
- 从右上角开始的路径（左臂）→ `"100% 0px"`

写错的表现：整条手臂飞出去/脱节。用 `y` 位移代替旋转也不行——肩膀连接点会一起移走。

## 配件必须放进角色组

帽子、手里的道具如果是角色的兄弟节点，角色位移时它们不跟随（踩过：厨师走进来了，帽子和手臂留在原地）。配件要放进角色 `<g>` 内，用局部坐标。

## 缓动

- 入场：`power3.out` / `expo.out` / `back.out(1.4)`
- 出场：`power2.in` / `expo.in`
- 同一场景内至少 **3 种不同缓动**
- 落地要 squash（scaleY 压缩再回弹）、掉落到弹两下
- 不用 `repeat: -1`（破坏捕获引擎），要循环就算有限次数

## 时间统一

外面传 0–1 进度、内部按秒算，忘了乘 DURATION 会让动画停在第一帧且不报错。

## 字体必须是开源字体（硬性，不是建议）

PingFang SC、Songti SC 是苹果专有字体，不能用于对外发布的物料。**出片一律用 Noto Sans SC（思源黑体，SIL OFL）**，而且必须把字体文件放进项目，不靠系统字体。

```bash
npm pack @fontsource-variable/noto-sans-sc     # 4.4MB，variable 字重 100–900
mkdir -p assets/fonts && cp package/files/*.woff2 assets/fonts/   # 101 个 unicode-range 分片
```

> 上面命令里的 assets/fonts 是用户动画项目里的字体目录，不是本技能自带的资源。技能目录不打包字体。

把包里的 `index.css` 全量内联进 `<style>`，两处改写：

- `url(./files/` → `url(assets/fonts/`
- `'Noto Sans SC Variable'` → `'Noto Sans SC'`

CSS 栈写 `font-family: "Noto Sans SC", "Helvetica Neue", Arial, sans-serif;`

**不要用 `src: local("X")` 糊过 lint**：`local()` 只声明不嵌入，`check` 照样通过，但渲染机没有这个字体就直接 fallback，问题到别人机器上才炸。中文按 unicode-range 分 101 片是为了按需加载，不是体积问题——全量放进 assets 即可，渲染时浏览器自己只取用到的片。

## 元素默认不要写 opacity: 0

CSS 里 `.cap { opacity: 0 }` 配 `gsap.from("#cap", { opacity: 0 })` → `from` 的目标值取自 CSS 当前值（0），动画跑完还是透明。**元素永远不出现，`check` 也不报错**，只能靠抽帧看才发现。想让入场从透明开始，只用 `gsap.from`，CSS 保持默认（不写 opacity 或写 1）。

## 改画幅或屏数时，选择器必须跟着改

从竖屏版改横屏版、或从 8 屏砍到 6 屏时，样式里的 `#s8 .row` / `#s6 .row` 会对不上新 id。CSS 静默不生效、`check` 不报错，表现是整屏元素塌回左上角按文档流堆叠（图标变成一列小方块）。改完立刻跑一次 bbox，确认收尾屏的图标是水平排列、宽度铺满容器。

## check 常见报错（都要修）

- `font_family_without_font_face` → 按「字体必须是开源字体」装 Noto Sans SC，别用 PingFang 糊过去
- `multiple_root_compositions` → 备份的 html 不能留在项目目录
- `line_unread` → 结尾字幕停留 <2s，延长时长或提前出现
- `overlapping_gsap_tweens` → 两个 tween 抢同一个属性

## 验证流程（不要跳）

```bash
npm run check                                   # lint + layout + motion + contrast
npx hyperframes snapshot --at 1,3,5,8            # 抽帧
# 用具备看图能力的视觉模型审图，问：构图、主体、有没有切头切脚
npm run render -- --output ../final.mp4
# 转公众号 GIF：10fps + 810 宽 + 160 色，恰好 ≤300 帧
ffmpeg -i final.mp4 -vf "fps=10,scale=810:-1:flags=lanczos,split[a][b];[a]palettegen=max_colors=160:stats_mode=diff[p];[b][p]paletteuse=dither=sierra2_4a:diff_mode=rectangle" -loop 0 out.gif
ffprobe -v error -show_entries stream=width,height,nb_frames -of csv=p=0 out.gif   # 确认 ≤300
```

**视觉模型看图**：用具备看图能力的视觉模型审图，给它具体问题（「帽子到脚是否都在画面内」），不要问「好不好看」。它也会把居中构图说成「重心偏左上」，描述位置可以信、审美判断要自己裁。

**静态 bbox 检查会误报**：不经过 HyperFrames 运行时直接打开页面时，所有 `.scene` 同时可见，测出来的重叠/出界全是假的。要测布局就先手动只显示当前屏：

```js
document.querySelectorAll('.scene').forEach(el => {
  el.style.display = (el.id === cur) ? 'block' : 'none';
});
```
