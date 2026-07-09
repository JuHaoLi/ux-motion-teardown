---
title: 通用「滚动叙事沉浸页」设计手册模板（UI · UX · 设计系统 · 滚动 timeline）
source: 通用滚动叙事沉浸页设计模板（数值为参考示例，套用目标站时按需替换）
date: 2026-06-30
tags: [前端动效, scrollytelling, webgl, lenis, gsap, 视差, 设计手册, 设计系统, 模板]
---

# 通用「滚动叙事沉浸页」设计手册模板

> 一套可复用的 **全屏滚动电影（scrollytelling）** 设计系统骨架。提炼自奢侈品类全屏滚动叙事页的通用范式——**所有具体数值/坐标/色值/资产名均为参考示例**，套用到你的目标站时按实际数据替换。按需求把重心压在 **§6 滚动 Timeline 配方**、**§5 素材排版坐标**、**§12 可跑复刻骨架** 三章。
> 复刻工具：GSAP + Three.js(可跑骨架见 §12)。
> **标注约定**：**【实测】**=确定值(可直接采用);**【判读】**=据画面判读的近似值;**【估】**=推断值(需按你的目标站自测校准)。
> **置信度提醒**：硬锚点(视差系数、进入/离开 scrollTop、缩放倍数与其线性、字号、颜色、坐标、canvas 定位)为确定值;**缓动函数名、lerp 阻尼、stagger 时长为【估】**(需自测校准);**巨标题字体名未定,身份【估】**。

---

## 0 · 一句话定位

> 嵌在标准产品页里的**全屏滚动电影**:一个 360° 可环视的 **主角** 钉在全屏 WebGL 舞台上,前景的工艺特写**入场即满屏微距、随滚动线性缩回原寸**,再叠 5 张图做**多层视差画廊**,巨号细体大写标题**逐字符渐显**。气质＝奢侈品的「克制张力」:统一 light 字重、巨字号、大留白、#f5f5f5 中性底、让材质当颜色。

---

## 1 · 设计原则(先记这 5 条)

1. **一个 3D 主角钉全程**:WebGL 主角 canvas 贴屏不随内层滚动(视差系数 0),滚动只驱动**镜头/前景**——主角恒在,叙事在它周围发生。
2. **多层视差造景深**:同屏元素给**不同滚动速度**(实测 0.51–1.06),慢的当后景、快的当前景,廉价却高级。
3. **入场即微距、再拉远**:头图入场就是满屏 2.5× 微距,随滚动**线性**缩回原寸——"先怼脸看材质,再退后看全貌"。
4. **克制即奢侈**:近乎无强调色,视觉重量交给字号与留白;材质本身即"色板"。
5. **每屏一件事**:一屏一主角/一句话,慢揭示、逐字符渐显、强节奏。

---

## 2 · 色彩系统

| Token | 值 | 用途 | 来源 |
|---|---|---|---|
| **Stage 近白** | `#F5F5F5`(rgb 245,245,245) | 沉浸内容主舞台底(每个 block 底色) | 【实测】 |
| **Ink 墨黑** | `#000000` | 正文 / 标题 / 图标主色 | 【实测】 |
| **Taupe 陶土棕** | `#7C6758`(rgb 124,103,88) | `<body>` 底 / 加载页底 / 深色兜底 | 【实测】body bg |
| **Button 黑** | `#000` 底 + `#FFF` 字 | CONTACT US / 实心 CTA | 【实测】 |
| **主材质蓝**(材质色) | ~`#26346B` 钢蓝 | 主角材质细节/刻度 | 【判读】 |
| **金 / 钢**(材质色) | 金 `#C9A24B`→`#F0DCA0`;钢 `#C8CDD2` | 主角材质 | 【判读】 |

**用色规则**:主舞台统一 `#F5F5F5`、文字恒黑;强调色几乎不用;金属/皮革材质即唯一的"颜色";深色仅底层兜底。
> 材质色 hex 为单点判读,随光照变化不可靠;做色板时对材质区域多点取色更稳。

---

## 3 · 字体系统

> ⚠️ 自有字以 **base64 内嵌**,巨标题/副标题**字体名未定**——身份标【估】,给出复刻替代;正文与按钮字体名已知(见下)。

| 角色 | 实测规格(示例) | 字体名 | 复刻替代 |
|---|---|---|---|
| Hero 巨标题(全大写) | **71px / 行高 71px(1.0) / w300 / 字距 normal** | 未定【估:几何细体无衬线】 | **Jost 300**(待验) |
| 区块大标题 | Continue 57px · Instagram 43px · More-info 36px,皆 w300 大写 行高≈1.0 | 未定【估】同上 | Jost 300 |
| 副标题(如 "产品名") | 24px / 27.6px / w300 | 未定【估】 | Jost / Cormorant |
| 正文 / 导语 | 21–32px / 行高≈1.2 / w300(可斜体) | **«正文衬线字体»**【实测】 | **Cormorant Garamond** |
| 按钮 / 标签 / CTA | 18px / 28px / w400 / 字距~0.5px | **«按钮字体»**【实测】 | Cormorant / Jost |

> 字体族参考(套用时据目标站填):衬线体 / 无衬线体。要点:统一 light 字重 + 巨字号 + 大留白;标题全大写几何无衬线、正文衬线 → 现代×古典对撞。

---

## 4 · 页面骨架 · 分段地图(虚拟滚动空间 0–10747px · 示例)

> `<body>` `overflow:hidden`,真实滚动在内层 `div.page__scrollWrapper.lenis`(视口 `587`)。y 为各段在该滚动空间位置【实测】;标 ~ 者为【估】。

| § | class | y 起 | 高度 | 媒体 | 角色 |
|---|---|---|---|---|---|
| 0 | `heroBlock` | 0 | 613 | WebGL 主角 | 360° 主视觉 hero + 逐字符巨标题 |
| 1 | `scrollMediasBlock` | 677 | **3177** | 5 img | **入场微距拉远 + 多层视差画廊**(核心,见 §6) |
| — | interstitial | ~3854 | — | WebGL/文字 | 镜头回到主角 + 说明段 |
| 2 | `videoBlock` | 5228 | 664 | 1 video | 全出血主视频 |
| — | `productsBlock`(gridWrapper + 2×`parallaxMediaElt`) | **6105**【实测】 | ~1116 | 2 img | 两张产品/设计稿图(也是视差元素) |
| 3 | `textBlock` | 8417 | 207 | — | Instagram 社群召集文字 |
| 4 | `sliderBlock` / sliderProducts | 8837 | 523 | 16+6 img | 横向轮播(`trackOuter` 宽 5116px) |
| 5 | `textBlock--contact` | 9573 | 960 | 1 img | 双图背景 + 居中白卡 + 黑 CTA |
| 6 | `pushPageBlock` | 10747 | 587 | — | "CONTINUE THE STORY" + BACK |

> 布局栈实锤 **Bootstrap 栅格**(`col-6` / `d-flex` / `gridWrapper`)。

---

## 5 · 素材排版坐标【实测 · 重点 · 示例值】

> 按 **DOM 文件名身份**建档:**同名 = 同一资产**(被放大/复用绝不算两张)。全部 `object-fit:cover`。下表 `w 范围` 为入场→离开的**动态显示宽**(非静态);`h` 按自然比等比反推【估】;`x`/`yAbs` 为 scrollTop0 时滚动空间坐标【实测】;父级 `position:relative`=**文档流**(非 absolute)。

**§1 scrollMediasBlock(5 张不同媒体图,文档流左右交错)**

| 资产 | 自然尺寸 | 显示 w 范围 | 初始 x | 初始 yAbs | 备注 |
|---|---|---|---|---|---|
| `scrollMediasBlock1.webp` | 2160×2883 | **1408↔563(2.5×)** | -64(全出血左) | 514 | 入场满屏微距→线性缩回(见 §6.2) |
| `scrollMediasBlock2.webp` | 1596×2121 | 211→232 | 324 | 2477 | 小图·实拍 |
| `scrollMediasBlock3.webp` | 896×1194 | 438→482 | 741 | 2598 | 陈列图 |
| `scrollMediasBlock4.webp` | 2252×1688 | 550→606 | 96 | 2897 | 生活方式横图 |
| `scrollMediasBlock5.webp` | 864×1160 | 211→232 | 843 | 3418 | 小图 |

**其余段**

| 资产 | 自然 | 显示 | 排布 |
|---|---|---|---|
| `videoBlock.mp4` | 1920×1080 | 2112×1096 @x-416 | 全出血 cover,溢出两侧居中 |
| `productsBlock1-2.webp` | 894×1192 | 526×699 | `parallaxMediaElt` 竖排(yAbs 6079 / 6665) |
| `sliderProductsBlock1-6.webp` | 996×1329 | 360×462 | 横排 6 图(x 12→1727,部分出屏右) |
| `sliderBlock1.webp` | 882×1176 | ~470 宽 | `trackOuter`(5116px 宽)内横排,复制多轮 |
| `sliderBlock2.webp` | 600×800 | ~320 宽 | 同上 |
| `sliderBlock3.webp` | 800×600 | ~427 宽 | 同上 |
| `sliderBlock4.webp` | 724×964 | ~386 宽 | 同上 |
| WebGL 大 canvas | 1920×880(backing) | 1280×587 | **`position:absolute` top0 left0**【实测】,视差系数 0(不随内层滚动) |
| 小 canvas(品牌字标) | 335×105 | 168×52 | 在 `navbar-brand`(顶部居中),canvas 渲染字标 |

> **复刻所需真实素材清单(去重)**:5 主图 + 1 视频 + 2 产品图 + 6 slider产品图 + 4 slider图 ＝ **~18 个独立资产**。原站大量 `img` / `picture` 节点是 srcset+懒加载+轮播复制的产物,**不必照搬**。

---

## 6 · 滚动 Timeline 配方【核心】

> 自变量 = `scrollTop`(0→10747)。全部 **scrub 跟手**(无 `.pin-spacer`,纯 transform/opacity)。**视差系数**=`Δ(元素viewportY)/Δ(scrollTop)`:`1.0`随内容锁定、`<1`慢于滚动(后景)、`>1`快于滚动(前景)。

### 6.1 主角:absolute 钉屏 WebGL + 镜头推近
- 大 canvas **`position:absolute` top0 left0、transform:none**,但**视差系数 0**(滚动 0–4600 视口 y 恒为 0)【实测】→ 其容器不随内层内容滚动(疑似 fixed/sticky 包层),DOM 不位移、靠 3D 相机变化。
- 滚动 0→~1300:主角**镜头推近成巨幅微距**【判读】。相机 dolly,非 CSS scale。
- hero 下 `360°` 圆框 = 可拖拽环视。

### 6.2 §1 五图:头图微距拉远 + 多层视差(可照抄参数)
**头图 scrollMediasBlock1**(宽度曲线示例,scrollTop:宽):
`≤800:1408(满屏微距,clamp)` → `1000:1354 · 1200:1240 · 1400:1125 · 1600:1011 · 1800:896 · 2000:782 · 2200:667 · 2400:563(原寸,clamp)`。
→ **每 200px 滚动均匀掉 ~114px = 线性**;故 **`ease:'none'` 纯线性 scrub、两端 clamp**【实测】。方向:**随滚动从 2.5×(1408)线性缩回 1×(563)**(拉远,不是放大)。视差系数 0.51(慢移),但因满屏而是**视觉主体**——复刻时 z 轴应在其余小图之上。

| 资产 | 缩放(随滚动) | 进入→离开 scrollTop | 视差系数 | 缓动 |
|---|---|---|---|---|
| scrollMediasBlock1 | **1408→563(2.5×→1×)** | 800→2400(可见 200–2600) | 0.51 慢后景 | `none` 线性【实测】 |
| scrollMediasBlock2 | 211→232(**1.10×**) | 2200→3000 | 0.87 | 【估】 |
| scrollMediasBlock3 | 438→482(1.10×) | 2400→3200 | 1.05 | 【估】 |
| scrollMediasBlock4 | 550→606(1.10×) | 2600→3600 | 0.81 | 【估】 |
| scrollMediasBlock5 | 211→232(1.10×) | 3200→3800 | 1.06 | 【估】 |

**配方**:5 图按 scrollTop **200/2200/2400/2600/3200 错峰进场**,各给不同视差速度造景深;头图入场满屏微距、线性缩回;其余四张统一 **~1.10× 微缩放**点缀。**这 5 张图 `opacity` 全程恒 1——靠位移+缩放进场,不淡入**。

### 6.3 文字:逐字符 stagger 淡入【实测】+ 段落 scrub 淡入
- hero 标题在 scrollTop **896→1343(跨度 447px)** 做**逐字符渐显**:~10–11 个单字符元素(各 8–10px 宽×28px 高)起始 opacity 呈**递减阶梯**(0.845→0.797→0.733→0.645→0.516→0.323→0.145→0.057→0…),同一帧从左到右依次到 1 = 典型 **SplitText 逐字 stagger**;出现两行(对应巨标题两行)。
- **与 §1 图区分**:**5 张主图 opacity 恒 1(只位移+缩放)**;**文字段落/字幕**才做 `opacity 0→1` scrub 淡入(随各自进入视口触发,**边界为近似**)。

### 6.4 组件级
- **ALL PICTURES 按钮**:宽 **0→166px**、高 0→40px 在 scrollTop **0→1343** 展开揭示,仅 hero/§1 出现,离开即收【实测】。
- **横向轮播**(`sliderBlock__trackOuter`,宽 5116px,**`animation:none`、transform 静止**):**非 CSS autoplay**;无内联动画 → 由 JS 驱动,**推断为 scroll-linked 横向 scrub**(随 scrollTop translateX),复刻可二选一(见 §12.5)。

---

## 7 · 组件库

| 组件 | 规格(示例) |
|---|---|
| **头部 Chrome(沉浸态)** | `fixed top` 透明底;左 `SOUND`(默认**带删除线＝关**,hit ~88×68 @x8 y10)· 中 `品牌` **canvas 字标**(navbar-brand,过 hero 后居中常驻)· 右 `✕`(浅色细框圆角方钮,~x1231)。 |
| **进度线** | 左边缘 `left≈28px` 细竖线贯穿全程;顶部一段加深＝进度【判读】。 |
| **360° 控件** | hero 主角下圆框 + `360°` → 拖拽环视 3D 主角。 |
| **导语块** | 居中大衬线段落,超大上下留白。 |
| **视差影像** | §1 多层错位图(左右交错、不同速度),全 `object-fit:cover`,文档流定位。 |
| **ALL PICTURES** | 白胶囊 + 画廊图标 + 全大写字距标签;宽度展开式揭示。 |
| **编辑式两列** | 大图 + 偏移小图 + 左对齐全大写小标题。 |
| **联系卡** | 双图全出血背景 + 居中**白卡** + `CONTACT US` **黑实心按钮**。 |
| **结尾 CTA** | `CONTINUE THE STORY` 巨标题 + `BACK` 下划线小链接。 |

---

## 8 · 分镜(scrollTop → 视觉)【近似锚点,非逐像素触发点 · 示例】

| scrollTop | 画面 |
|---|---|
| 0 | 主角居中 + "产品名" + "SECTION TITLE / SUBTITLE LINE" + 360° |
| 700 | 导语段淡出、微距图自底升起(头图此时仍满屏 1408 区间) |
| 1300 | `scrollMediasBlock1` 满屏微距(此刻宽 ~1240,正线性缩小中)+ ALL PICTURES |
| 2300 | 头图缩回退场、小图进场(实拍) |
| 3100 | 编辑式两列:左陈列 + 右生活方式(全大写小标题) |
| 3900 | 说明段 + 主角镜头回归 |
| 5500 | videoBlock 全屏主视频 |
| 6600 | 设计稿桌面大图 |
| 8200 | "JOIN OUR COMMUNITY ON INSTAGRAM" + @handle |
| 9050 | 横向轮播:实拍并排 |
| 9700 | "MORE INFORMATION ABOUT THE PRODUCT" 白卡 + CONTACT US 黑钮 |
| 10747 | "CONTINUE THE STORY" + BACK |

---

## 9 · 文案 · 语气

简洁、传承导向、克制优雅;句短、名词重、不堆形容词。**占位原文(套用时替换为目标站真实文案)**:
- 标题:`SECTION TITLE SERVING SUBTITLE LINE` ／ 副 `产品名`
- 导语:`"Lorem ipsum dolor sit amet — an introductory lead sentence describing the brand or product in one or two evocative lines."`
- 小标题:`SHORT ALL-CAPS CAPTION HIGHLIGHTING A KEY FEATURE OR VARIANT` ／ `SECONDARY CAPTION LINE FOR A SUPPORTING DETAIL`
- 段落:`"Lorem ipsum dolor sit amet, consectetur adipiscing elit — a descriptive paragraph outlining the product's distinctive design cues and character."`
- 区块/钮:`JOIN OUR COMMUNITY ON INSTAGRAM` · `@YOURHANDLE` · `MORE INFORMATION ABOUT THE PRODUCT` · `CONTACT US` · `CONTINUE THE STORY` · `BACK` · `ALL PICTURES` · `360°` · `SOUND`

---

## 10 · Do / Don't

**Do**　·一个 3D 主角钉全程、滚动只驱动镜头/前景　·多层视差给不同速度造景深　·头图入场微距、线性缩回更有质感　·进场靠位移+缩放(而非纯淡入)　·标题逐字符 stagger　·统一 light 字重+巨字号+大留白　·SOUND 默认关。

**Don't**　·别把所有元素同速滚(扁平无景深)　·别堆强调色/厚重字　·别 `overflow:hidden`+`wheel`-hijack 砸无障碍(用原生滚动容器 + Lenis,保留键盘/滚动条)　·别忘 `prefers-reduced-motion` 降级(关视差/缩放/镜头)　·别把内容只塞进 canvas(兜底 SEO/可达性)　·移动端别硬上全屏 WebGL。

---

## 11 · 技术栈速记(参考示例)

| 层 | 是什么 | 识别特征 |
|---|---|---|
| 外壳 | AEM CMS + **Bootstrap 栅格** | body class `newspage/abstractpage`;`col-6`/`d-flex`/`gridWrapper` |
| 体验 | **Nuxt(Vue)单页** | `window.__NUXT__` |
| 平滑滚动 | **Lenis** | 滚动容器 `div.page__scrollWrapper.lenis`、`overflowY:auto` |
| 渲染 | **WebGL + webp + 视频** | `canvas×2`(大块 absolute 钉屏 / 小块=字标)、`video×1` |
| 动效 | **GSAP** | scrub transform(**无 `.pin-spacer`**,非 pin) |
| 滚动模型 | scroll-hijack | `<body> overflow:hidden`、真滚在内层滚动容器 |

> **timeline 精确拓扑**(哪个 trigger 驱动哪些元素、是否同一条 timeline)较难完整还原,§6 给出的是**等效可跑配方**;3D 主角内参未列(你会换成自己的模型)。

---

## 12 · 复刻配方(可跑骨架)

> 基于 GSAP + Three.js。**头号坑先说**:Lenis 不是原生滚动,**ScrollTrigger 必须用 `scrollerProxy` 桥接 + ticker 接线,否则所有 scrub 纹丝不动**。

### 12.1 Lenis ↔ ScrollTrigger 接线(必做,否则全废)
```js
import Lenis from 'lenis'
import gsap from 'gsap'
import { ScrollTrigger } from 'gsap/ScrollTrigger'
gsap.registerPlugin(ScrollTrigger)

const wrap = document.querySelector('.scrollWrapper')   // 你的滚动容器(对应 .page__scrollWrapper)
const lenis = new Lenis({ wrapper: wrap, content: wrap.firstElementChild, lerp: 0.08 /*【估】*/ })
lenis.on('scroll', ScrollTrigger.update)
gsap.ticker.add((t) => lenis.raf(t * 1000))
gsap.ticker.lagSmoothing(0)
ScrollTrigger.scrollerProxy(wrap, {
  scrollTop(v){ return arguments.length ? lenis.scrollTo(v,{immediate:true}) : lenis.scroll },
  getBoundingClientRect(){ return {top:0,left:0,width:innerWidth,height:innerHeight} },
})
ScrollTrigger.defaults({ scroller: wrap })
```

### 12.2 主角 3D(你换自己的 mesh)
- 你的 mesh 放满屏 canvas;**原站为 `position:absolute` 钉容器顶 + 视差系数 0**(你也可用 `position:fixed` 简化,但定位策略与原站不同,需自测)。
- `gsap.timeline({scrollTrigger:{trigger:'.heroBlock', start:'top top', end:'+=1300', scrub:true}})` 把**相机 dolly**(camera.position.z)绑滚动,0→~1300 推近成微距。`Draggable`/`Observer` 做 360° 拖转。

### 12.3 §1 多层视差 + 头图缩回(视差系数→tween 换算)
> 视差系数 `k` **不是** translateY 像素。对某段行程 `ΔS=exit-enter`,元素相对内容的净漂移 ≈ `(1-k)·ΔS`(k<1 → 慢、向下漂)。
```js
// 头图:入场满屏微距→线性缩回(实测 ease:none + 两端 clamp)
gsap.fromTo('.media1', { scale: 2.5 }, {
  scale: 1, ease: 'none',
  scrollTrigger:{ trigger:'.scrollMediasBlock', start:'top top', end:'+=1600', scrub:true }
})
// 其余 4 张:不同视差速度 + ~1.10× 微缩放(进入点错峰)
const layers=[{s:'.media2',k:0.87},{s:'.media3',k:1.05},{s:'.media4',k:0.81},{s:'.media5',k:1.06}]
layers.forEach(({s,k})=>{
  const range=800 // 该图可见行程,按版面调
  gsap.fromTo(s,{ y:0, scale:1 },{ y:(1-k)*range, scale:1.10, ease:'none',
    scrollTrigger:{ trigger:s, start:'top bottom', end:'bottom top', scrub:true }})
})
```
> **可移植性**:别用绝对 `scrollTop` 像素(换视口就失效),用 `start:'top bottom'`/`end:'bottom top'` 相对锚点。本手册的 200/2400 等绝对值仅供对照参考站。

### 12.4 逐字标题(scrub 模式 SplitText)
```js
const split = new SplitText('.heroTitle', { type:'chars' })
gsap.timeline({ scrollTrigger:{ trigger:'.heroTitle', start:'top 80%', end:'+=447', scrub:true }})
  .from(split.chars, { opacity:0, stagger:{ each:0.04 /*相对时间轴比例,非秒;按 447px 行程肉眼调*/ } })
```
> 注意:`scrub` 下 timeline 被映射到滚动进度,`stagger.each` 是**相对时间轴的比例**而非真实秒;~10 字符在 447px 里渐次到 1,每字符约占行程 1/N,把 each 调到肉眼合适即可。

### 12.5 横向轮播(二选一)
- 滚动驱动(更贴原站,原站 `animation:none`):`gsap.to('.trackOuter',{ xPercent:-75, ease:'none', scrollTrigger:{trigger:'.sliderBlock', scrub:true} })`(`-75%` 因复制 4 轮)。
- 自走 autoplay:`gsap.to('.trackOuter',{ xPercent:-50, repeat:-1, duration:20, ease:'none' })` + 复制一份做 seamless loop。

### 12.6 降级 & 字体/材质
- `gsap.matchMedia()` 做 `prefers-reduced-motion`(关视差/缩放/镜头);移动端降 WebGL。
- 自有字 → **正文 Cormorant Garamond(衬线)+ 巨标题 Jost 300(几何大写,待验)**;底色 `#F5F5F5`、文字纯黑、CTA 黑底白字;材质金/钢/蓝当材质色不当 UI 色。

---

## 13 · 置信度与局限

- **确定值 vs 推断值**:视差系数、进入/离开 scrollTop、缩放倍数与线性、字号、颜色、坐标、canvas 定位为确定值,可直接采用;**缓动函数名、lerp 阻尼、stagger 时长为推断值**,需按你的目标站自测校准。
- **字体**:自有字以 base64 内嵌,巨标题字体名未定(身份【估】),已给复刻替代(Jost 300 / Cormorant Garamond,待验)。
- **素材**:图片以坐标 / 尺寸 / 层级 + 占位描述表达,不含原始像素字节;套用时替换为你的资产。
- **timeline 拓扑**(哪个 trigger 驱动哪些元素、是否同一条 timeline)较难精确还原,§6 给出的是**等效可跑配方**。
- 配套结构示意图:[interactive-diagram.html](./interactive-diagram.html)。
