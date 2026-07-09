# 滚动模型分类 · 通用化的头道闸门

> **先分类,再选模板。** 不同滚动模型的抽取法与渲染法完全不同——不做这一步,就只会拆某一种站(这一类 dom 源)。分类结果写进 spec 的 `scrollModel.type` + `elementSource`。

## 目录
- [第一步:探测判据](#第一步探测判据)
- [模型分类表](#模型分类表)
- [第二维:content-source(dom / canvas-internal)](#第二维content-source)
- [分类 → 渲染模式](#分类--渲染模式)

## 第一步:探测判据

进页面(过预加载 + 喂一遍滚动触发懒加载后)跑 `probes.md` 的探针,拿这几个信号:
- `docH vs winH`:`document.documentElement.scrollHeight` 是否 ≈ 视口高。
- `body/html overflow`:是否 `hidden`。
- 平滑滚动库:`.lenis` class / `window.Lenis` / `LocomotiveScroll` / `[data-scroll-container]`。
- 滚动容器:是否有内层 `overflowY:auto` 且 `scrollHeight >> clientHeight`(真正的 scroller)。
- canvas 占比:全屏 canvas 数、`gsapTouched` 数、DOM 元素数。
- 横向信号:`overflow-x` 可滚 / `scroll-snap-type: x`。
- 分页信号:`scroll-snap-type: y mandatory` / 每屏 `100vh` section 数。

## 模型分类表

> type 枚举的**权威定义在 [spec-schema.md](spec-schema.md) scrollModel 块**:`none | native | hijack | horizontal | paged | pinned | canvas-experience`。下表列判据,枚举值以 schema 为准。

| type(枚举值) | 判据 | 实例 | 抽取要点 |
|---|---|---|---|
| **none** | 无滚动叙事:单屏/普通静态站,动效只在 hover/菜单/切换态 | a16z 类单屏视频站 | 跳过滚动扫,只扒交互态动效表(见 manual-template §6 交互态变体) |
| **native** | docH >> winH、无劫持库、body 正常滚 | 大多数长文档/落地页 | 直接按 scrollTop 扫元素;ScrollTrigger 若在 window 直接 `getAll()` |
| **hijack** | body `overflow:hidden`、native docH≈winH、内层 `.lenis`/自研 scroller `scrollHeight>>clientHeight` | **奢侈品腕表站** | 驱动内层 scroller.scrollTop 逐帧扫;scrub transform 反推 |
| **horizontal** | `overflow-x` 可滚 / 主轴是 translateX | 横向作品集 | 轴换成 x 位移;时间线横排 |
| **paged** | `scroll-snap-type` / 每屏 100vh | 全屏分页站 | 按"页"分段,页内再看动效 |
| **pinned** | 有 `.pin-spacer`(经典 ScrollTrigger pin) | 很多 GSAP scrollytelling | 每个 pin 段是一个"舞台",段内 scrub |
| **canvas-experience** | 1 块全屏 WebGL、`gsapTouched≈0`、DOM 极简、native 不滚但滚轮改场景 | **纯 WebGL 体验站** | 见下方 canvas-internal |

> 组合存在:奢侈品腕表站 = `hijack + dom`;纯 WebGL 体验站 = `hijack + canvas-internal`。**type 管"滚动机制",content-source 管"内容在哪"**——两维正交。

## 第二维:content-source

同一 type 下,内容位置决定能不能 DOM 内省。**三态**:

- **`dom`**:动画元素是真实 DOM(文字/图/卡)。**默认走 [probes.md](probes.md) §P2b 引擎无关观测扫描**(逐帧量 rect/computedStyle),`_gsap`(§P2)/WAAPI 只是加速器——**别假设有 GSAP**。
- **`canvas-internal`**:主叙事全在 WebGL canvas、DOM 极简(chrome 之外近乎空)→ `frames[]` 截图序列;DOM chrome 照常 `elements`+WAAPI。
- **`mixed`(自研引擎 3D 站实测得)**:canvas 3D 主视觉 **+ 大量动画 DOM 文字/卡段**交织。→ **两者都要**:canvas 区 `frames[]` + DOM 段 `elements[].tracks`(观测扫描);渲染器同屏叠。

判据(按 **DOM 富集度**分,别只看 canvas):
- ⚠️ `gsapTouched===0` 只说明"没用 GSAP",**不能据此判 canvas-internal**(自研引擎 3D 站 就是 0 但 DOM 很重、自研引擎驱动)。
- 全屏 canvas + DOM 极简(div 少、无大字号文字段、§P2b 候选≈0)→ `canvas-internal`(如 纯 WebGL 体验站)。
- 全屏/大 canvas + **DOM 有多段大字号文字/卡**(§P2b 候选 > 数个)→ `mixed`(如 自研引擎 3D 站)。
- 无主导 canvas + DOM 动画 → `dom`(如 奢侈品腕表站)。

## 分类 → 渲染模式

| content-source | spec 主体 | diagram 迷你视口模式 | 手册"素材/动效"章 |
|---|---|---|---|
| `dom` | `elements[].tracks` | DOM-元素盒 + 逐轨解释 | 逐元素动效轨表 + 素材坐标表 |
| `canvas-internal` | `frames[]` + DOM chrome | 截图序列帧播放 + chrome 叠加 | 分镜帧表 + 滚动进度→场景 + WAAPI 表 |
| `mixed` | `frames[]`(canvas 区)+ `elements[].tracks`(DOM 段) | 帧播放 **叠** DOM-元素盒 | 两者都出:分镜帧 + DOM 段动效轨 |

> 渲染器(`diagram-renderer.md` / `assets/diagram-template.html`)按 `spec.elementSource` 自动切模式,已在 奢侈品腕表站(dom)+ 纯 WebGL 体验站(canvas-internal)两站验证。
