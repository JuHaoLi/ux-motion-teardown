# 动效站 Spec Schema · 单一真相源

> 这份 schema 是整个 skill 的**心脏**:拆解阶段把网站清洗成一份 `spec.json`,之后**设计手册、交互示意图、以及喂给别的 AI 复刻建站——三个产物全部由它渲染**。
> 一句话定位:**从运行时反推出的、干净可编辑的参数化 spec**(动效站的 terraform-import + 竣工图)。

## 目录
- [三条铁律](#三条铁律)
- [confidence 置信度约定](#confidence-置信度约定)
- [顶层结构总览](#顶层结构总览)
- [逐块字段](#逐块字段) — meta · stack · scrollModel · designTokens · sections · elements · depth · intent · degrade · acceptance · storyboard
- [关键设计:决策 + 理由](#关键设计决策--理由)
- [dom 源填充示例(节选)](#dom-源填充示例节选)
- [三个消费者怎么读它](#三个消费者怎么读它)

---

## 三条铁律

1. **单一真相源**:手册和图**只准从这份 spec 渲染**,禁止在渲染层另填数据(否则两份真相必漂移)。
2. **每条数据带 confidence**:实测的标 `measured`、推断的标 `inferred`,**取不到就标 `unknown`,绝不硬编**。
3. **元素按稳定 ID 寻址**:同一 DOM 元素 = 同一 `id`,无论它被放大/复用/多轨动画——**同图缩放≠两张图**这条规则由此落地。

---

## confidence 置信度约定

每个可疑字段(或整块)带一个 `confidence` 与 `evidence`:

| evidence | 含义 | 对应手册标注 |
|---|---|---|
| `measured` | 扒 DOM/CSS/运行时/逐帧实测 | 【实测】 |
| `screenshot` | 据逐屏截图判读 | 【截图】 |
| `inferred` | 据现象 + 工程经验推断(缓动名/lerp/stagger 时长常在此) | 【估】 |
| `unknown` | 取不到(闭包锁死 / 隐私过滤 BLOCK / CORS) | 明标"未取到" |

`confidence`: 0–1 数值,可选,给渲染层做视觉分层(如手册加标、图上打问号)。

---

## 顶层结构总览

```jsonc
{
  "meta":         { /* 抓取元信息 */ },
  "stack":        { /* 技术栈指纹 */ },
  "scrollModel":  { /* ★决定用哪个渲染模板 */ },
  "designTokens": { /* 色/字/间距 + 复刻替代 */ },
  "sections":     [ /* 滚动分段地图(骨架) */ ],
  "elements":     [ /* 每个动画/媒体/文字元素 + 动效轨(piano-roll) */ ],
  "depth":        [ /* 视差景深关系(可派生) */ ],
  "intent":       { /* 意图层:让复刻 AI 懂"为什么" */ },
  "degrade":      { /* 降级契约 */ },
  "acceptance":   [ /* 验收断言 → 复刻站可 self-test */ ],
  "storyboard":   [ /* 分镜:scrollTop → 画面 + 截图引用 */ ]
}
```

---

## 逐块字段

### meta
```jsonc
{ "url": "example.com/immersive-scroll…",  // 只存 origin+pathname+hash,不带 query/cookie
  "title": "示例腕表",
  "capturedAt": "2026-07-01",        // 由外部注入(脚本内禁用 Date.now)
  "viewport": { "w":1280, "h":587, "dpr":2 },
  "tool": "claude-in-chrome",
  "note": "deep-link 直达真实页、跳过预加载" }
```

### stack
```jsonc
{ "framework":"Nuxt/Vue", "smoothScroll":"Lenis", "animationLib":"GSAP(闭包隐藏)",
  "webgl":true, "gridSystem":"Bootstrap", "pinSpacer":false,
  "evidence":"measured", "note":"库未暴露 window,timeline 靠 _gsap 逐帧反推" }
```

### scrollModel ★
决定渲染模板的**总开关**。先分类再选模板(见 [scroll-models.md](scroll-models.md))。
```jsonc
{ "type":"hijack",          // ★权威枚举(其余文件引用此处): none | native | hijack | horizontal | paged | pinned | canvas-experience
                             //   none=静态/单屏无滚动叙事站; canvas-experience=滚轮驱动 WebGL 场景、native 不滚
  "scroller":".page__scrollWrapper.lenis",   // 选择器/描述(不含敏感串)
  "scrollLength":10747,      // 可滚总程(px)
  "bodyOverflow":"hidden",
  "evidence":"measured" }
```

### designTokens
```jsonc
{ "colors":[
    {"name":"Stage 近白","value":"#F5F5F5","role":"主舞台底","evidence":"measured"},
    {"name":"Ink","value":"#000","role":"正文/标题","evidence":"measured"},
    {"name":"材质蓝","value":"#26346B","role":"材质色(非UI)","evidence":"screenshot"}
  ],
  "fonts":[
    {"role":"display","family":"BLOCK(base64内嵌)","replacement":"Jost 300",
     "size":"71px","lineHeight":"1.0","weight":300,"transform":"uppercase","evidence":"inferred"},
    {"role":"body","family":"FancyCutProWW2026","replacement":"Cormorant Garamond",
     "size":"21–32px","weight":300,"evidence":"measured"}
  ],
  "spacing":{"note":"大留白;区块纵向 py≈120–140px","evidence":"screenshot"} }
```

### sections[]  — 滚动分段地图(骨架)
```jsonc
{ "id":"scrollMedias", "name":"scrollMediasBlock", "cls":"scrollMediasBlock",
  "scrollStart":677, "scrollEnd":3854, "role":"入场微距拉远+5图多层视差",
  "evidence":"measured" }
```

### elements[]  — 每个动画/媒体/文字元素(★piano-roll 核心)
一个元素一条记录;它的动效放在 `tracks[]`(可多条,每条一个属性一段区间)。
```jsonc
{ "id":"craft-img-1",          // 稳定语义 ID(不是"那个灰盒")
  "kind":"image",              // image|video|canvas3d|text|button|chrome
  "section":"scrollMedias",
  "role":"头图:入场满屏微距→线性缩回原寸",
  "layout":{                   // 静止/入场态版面
    "xPct":-5, "yAbs":514, "wRange":[563,1408], "aspect":0.749,
    "objectFit":"cover", "z":20, "parentPos":"relative", "evidence":"measured" },
  "asset":{ "file":"scrollMediasBlock1.webp", "naturalW":2160, "naturalH":2883,
            "placeholder":"gray-box", "bytes":"unavailable(CORS)", "evidence":"measured" },
  "text":null,                 // kind=text 时填 {content, editable:true}
  "tracks":[
    { "prop":"scale", "scrollStart":800, "scrollEnd":2400, "from":2.5, "to":1.0,
      "ease":"none", "clamp":true, "parallaxCoef":0.51,
      "evidence":"measured", "note":"宽度曲线每200px匀掉~114px=线性" }
  ] }
```
`tracks[].prop` ∈ `scale|x|y|opacity|rotation|width|clip`;`ease` 多为 `inferred`;`parallaxCoef` = Δ(元素viewportY)/Δ(scrollTop)(1=随内容,<1慢/后景,>1快/前景)。

### depth[]  — 视差景深关系(可由 elements 派生,渲染景深用)
```jsonc
{ "atScroll":2800, "layers":[
    {"id":"canvas-hero","parallaxCoef":0,"z":"back"},
    {"id":"craft-img-2","parallaxCoef":0.87},
    {"id":"craft-img-3","parallaxCoef":1.05} ] }
```

### intent  — 意图层(让复刻 AI 懂"为什么",不做僵尸站)
```jsonc
{ "oneLiner":"一个3D主角钉全程,前景工艺图入场微距再拉远,巨号细体大写标题逐字揭示",
  "principles":["克制即奢侈:近乎无强调色,重量交给字号与留白",
                "多层视差造景深:同屏不同速度","材质当颜色"],
  "mood":"奢侈品的克制张力" }
```

### degrade  — 降级契约
```jsonc
{ "reducedMotion":"关视差/缩放/镜头,只保留 opacity 到位",
  "mobile":"降 WebGL、单列、缩短滚程",
  "lowEnd":"canvas 降配或换静态海报" }
```

### acceptance[]  — 验收断言(复刻站可 self-test)
```jsonc
[ {"assert":"scrollTop=1300 时 craft-img-1 的 scale≈2.03(±0.1)","evidence":"measured"},
  {"assert":"canvas-hero 全程视口 y 恒为 0(视差系数0)","evidence":"measured"} ]
```

### storyboard[]  — 分镜
```jsonc
{ "scrollTop":1300, "caption":"scrollMediasBlock1 满屏微距+ALL PICTURES",
  "screenshot":"storyboard/1300.jpg", "evidence":"screenshot" }
```

### elementSource 与 frames[]  — canvas-internal 变体(纯 WebGL 体验站试跑得)
纯 WebGL 站(内容全在 canvas、DOM 几乎空、`_gsap` 触达 0)**无法 DOM 内省出 elements**。此时:
- 顶层标 `"elementSource":"canvas-internal"`(默认 `"dom"`);
- 用 `frames[]`(截图序列)替代 `elements[].tracks` 当"动效轨":
```jsonc
{ "elementSource":"canvas-internal",
  "frames":[ {"progress":0.0,"screenshot":"frames/000.jpg","note":"logo 环"},
             {"progress":0.3,"screenshot":"frames/030.jpg","note":"logo 打开+粒子爆发"},
             {"progress":0.7,"screenshot":"frames/070.jpg","note":"点云建筑涌现"} ],
  "domChrome":[ /* DOM 侧仍可扒:导航/字幕/视频,用 elements+WAAPI tracks */ ] }
```
渲染器据此走**截图序列模式**:mini-viewport 播放 frames、时间线用滚动进度轴;DOM 侧 chrome(WAAPI 动效)照常按 elements 渲染。**WAAPI `getAnimations()` 必扒**——它给出 `_gsap` 给不了的 DOM 动效(如 ticker `translate3d 0→-100% 9s` / pulse `opacity 0.6→1 2s`)。

**`elementSource:"mixed"`(自研引擎 3D 站实测得)**:canvas 3D 主视觉 + 大量动画 DOM 文字/卡段交织。此时 `frames[]`(canvas 区)与 `elements[].tracks`(DOM 段,走 [probes.md](probes.md) §P2b 引擎无关观测)**并存**,渲染器同屏叠(帧播放 + DOM 元素盒)。**关键**:DOM 段动效**别假设 GSAP**——自研引擎站 `_gsap` 触达 0(自研引擎 3D 站 即是),必须用观测扫描量 rect/computedStyle。

---

## 关键设计:决策 + 理由

> 这份 schema 本身是个契约,用「决策+理由」写法钉死几个易走偏处:

- **决策**:动效存成 `tracks[]`(每属性一轨),而非元素上直接挂 from/to。
  **理由**:一个元素常同时 `scale`+`y`+`opacity` 多段动画(头图既缩放又视差),单值表达不下;piano-roll 式多轨才能忠实,也才能 diff。
- **决策**:`scrollStart/End` 用**绝对 scrollTop px**,但复刻指令里换成相对锚点(`top bottom`)。
  **理由**:绝对值便于对拍原站/写验收断言;但换视口就失效,故 rebuild 时转相对锚点(见 diagram-renderer / 手册复刻章)。
- **决策**:元素**稳定语义 ID**,同 DOM 恒同 ID。
  **理由**:spec 可寻址/可 diff;**同图缩放记成一个元素+一条 scale 轨,永不拆成两张图**(用户明确要求)。
- **决策**:`asset.bytes` 允许 `unavailable`,配 `placeholder` 规则。
  **理由**:canvas+CORS 常取不出字节;手册/图用**坐标+尺寸+占位**表达,对复用反而更实用,别伪造像素。
- **决策**:`intent` 与 `tracks` 并存(意图层 + 像素层)。
  **理由**:纯参数会让复刻 AI 拼出"技术对、气质无"的僵尸站;意图层给它创意空间,参数层兜底。
- **决策**:缓动名默认 `inferred`,除非有宽度曲线等实测证据。
  **理由**:GSAP 闭包锁死,ease 名基本靠猜;别把猜测标成实测骗下游。

---

## dom 源填充示例(节选)

完整实例见 `assets/example-dom.spec.json`(P0.3 一并产出)。要点:9 个 section、~15 个 element(5 工艺图 + 视频 + 2 产品 + 5 轮播 + 头 canvas + 文字若干),头图一条 `scale 2.5→1 ease:none` 轨是招牌。

---

## 三个消费者怎么读它

| 消费者 | 读哪些块 | 怎么用 |
|---|---|---|
| **交互示意图**(diagram-template.html) | scrollModel · sections · elements[tracks] · designTokens · storyboard · intent | 生成时间线分段/彩色效果条 + 迷你视口按 tracks 逐帧渲染 + chrome 用 tokens 上色 |
| **设计手册**(manual-template.md) | 全部 | 逐块转成 §0–13 各章;confidence→【实测】/【估】标注;acceptance→复刻章 |
| **复刻 AI**(rebuild 工单) | intent · scrollModel · elements[tracks] · degrade · acceptance | intent 定气质 → tracks 换相对锚点写成 GSAP → acceptance 让新站 self-test |

> schema 版本化:顶层可加 `"specVersion":"1.0"`;字段增删走小版本,渲染器按版本兼容。
