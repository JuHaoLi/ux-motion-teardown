# 探针库 · 逐帧反推动效(claude-in-chrome 实战验证)

> 全部是在 奢侈品腕表站 / 纯 WebGL 体验站 上**跑通过**的 IIFE 片段。反爬应对路径:驱动用户真实浏览器的 `javascript_tool`(不走无头)。

## 目录
- [两条铁律(不遵守就白扒)](#两条铁律)
- [P0 前置:连通 + 过预加载 + 喂滚动](#p0-前置)
- [P1 探栈 + 滚动机制](#p1-探栈--滚动机制)
- [P2 逐帧反推(_gsap + WAAPI)](#p2-逐帧反推)
- [P3 缓动/曲线刻画](#p3-缓动曲线刻画)
- [P4 素材建档](#p4-素材建档)
- [P5 设计 token](#p5-设计-token)
- [P6 分镜截图 / canvas 帧序列](#p6-分镜截图)

## 两条铁律

1. **隐私过滤**:`javascript_tool` 返回值**含完整 URL/query/cookie 会被整段 `[BLOCKED]`**。→ 只返回 origin+pathname、文件名(`.split('/').pop().split('?')[0]`)、结构/数值/类名。
2. **async 返回是 Promise → 被序列化成 `{}`**。→ 凡带 `await` 的扫描:**存进 `window.__x`,再用一次同步调用读回**。每段用 **IIFE** 包裹(避免顶层 `const` 跨调用 "already declared")。禁用 `Date.now()`。

## P0 前置

- **连通**:`list_connected_browsers` → `select_browser`;连不上→停下给指引,**不硬刚无头**(反爬 403)。
- **过预加载**:重站有 loader(奢侈品腕表站 ~2min、纯 WebGL 体验站 资源计数 + 点击进入门)。等真实页出现再扒;deep-link 有时可跳预加载。
- **喂滚动触发懒加载**:先把 scroller 从头滚到尾一遍,让懒挂载元素就位,再回头扒(否则扒到空盒)。

## P1 探栈 + 滚动机制

```js
(() => {
  const g=window.gsap||(window.ScrollTrigger&&window.ScrollTrigger.gsap);
  const sc=[...document.querySelectorAll('*')].find(e=>e.scrollHeight>e.clientHeight+200&&e.clientHeight>200);
  return { viewport:{w:innerWidth,h:innerHeight,dpr:devicePixelRatio},
    docH:document.documentElement.scrollHeight, winH:innerHeight,
    bodyOverflow:getComputedStyle(document.body).overflow,
    gsap:!!g, gsapVer:g&&g.version, ST:!!(window.ScrollTrigger), pinSpacers:document.querySelectorAll('.pin-spacer').length,
    lenis:!!document.querySelector('.lenis,[data-lenis]'), three:!!window.THREE,
    scroller: sc?((''+(sc.className.baseVal??sc.className)).split(/\s+/).slice(0,2).join('.')||sc.tagName):null,
    scrollerH: sc&&sc.scrollHeight, gsapTouched:[...document.querySelectorAll('*')].filter(e=>e._gsap).length,
    canvases:[...document.querySelectorAll('canvas')].map(c=>({w:c.width,h:c.height,ctx:c.getContext('webgl2')?'webgl2':(c.getContext('webgl')?'webgl':'2d'),r3f:!!c.__r3f})),
    counts:{sections:document.querySelectorAll('section').length,imgs:document.querySelectorAll('img').length,videos:document.querySelectorAll('video').length},
    fw:Object.keys(window).filter(k=>/__NUXT|__NEXT|__remix|webpackChunk/i.test(k)).slice(0,6),
    waapi:document.getAnimations?document.getAnimations().length:'n/a' };
})();
```
→ 据此走 [scroll-models.md](scroll-models.md) 分类,定 `scrollModel.type` + `elementSource`。

## P2 逐帧反推

**GSAP 常打包进闭包、不暴露 window** → 靠元素上的 `_gsap` 缓存逐帧反推(dom 源)。**async 存 window**:

```js
(async () => {
  const sc=document.querySelector('.SCROLLER'); const max=sc.scrollHeight-sc.clientHeight;
  const N=24, sleep=ms=>new Promise(r=>setTimeout(r,ms));
  const sig=e=>{ const c=(''+(e.className.baseVal??e.className)).trim().split(/\s+/).slice(0,2).join('.');
    let p=e,idx=[];for(let i=0;i<3&&p&&p!==document.body;i++){idx.push([...p.parentNode.children].indexOf(p));p=p.parentNode;}
    return e.tagName.toLowerCase()+(c?'.'+c:'')+'#'+idx.join('-'); };
  const snap=()=>{const o={};[...document.querySelectorAll('*')].filter(e=>e._gsap).forEach(e=>{const c=e._gsap,r=e.getBoundingClientRect(),s=getComputedStyle(e);
    o[sig(e)]={op:+(+s.opacity).toFixed(3),x:Math.round(parseFloat(c.x)||0),y:Math.round(parseFloat(c.y)||0),sx:+(c.scaleX||1).toFixed(3),ry:Math.round(r.y),rw:Math.round(r.width)};});return o;};
  const raw=[];for(let i=0;i<=N;i++){const top=Math.round(max*i/N);sc.scrollTop=top;await sleep(420);raw.push({top,els:snap()});}
  window.__td={max,raw}; return 'done';   // ← 再同步读回、算 digest
})();
```
读回:每个 sig 的每属性 `min→max @[scroll区间]` = 一条动效轨。**scrub 有 lag,每档等 ~400ms 让它 settle**。

**WAAPI(必跑,尤其 canvas-internal / 无 GSAP 站)**:

```js
(() => document.getAnimations().map(a=>{const e=a.effect,t=e&&e.target;
  return {tag:t&&t.tagName, cls:t?(''+(t.className.baseVal??t.className)).slice(0,24):'',
    dur:e.getTiming().duration, ease:e.getTiming().easing, iter:e.getTiming().iterations,
    kf:e.getKeyframes().map(k=>({off:k.offset,transform:(''+(k.transform||'')).slice(0,30),opacity:k.opacity})).slice(0,4)};}))();
```
纯 WebGL 体验站 实测拿到:ticker `translate3d 0→-100% 9s 无限` ×2 + pulse `opacity 0.6→1→0.6 2s`——`_gsap` 给不了的 DOM 侧动效。

### P2b 引擎无关观测扫描(自研引擎 / 无 GSAP 兜底 · 默认走它)
> **命门(自研引擎 3D 站实测得)**:很多站自研滚动引擎,`gsapTouched===0`、GSAP/Lenis 都不在 window——`_gsap` 扫描直接扫空,但 DOM 动效**确实存在**(WAAPI/CSS/自研驱动)。所以 **dom 抽取默认走"观测扫描":驱动 scroller/滚轮,逐帧量 `getBoundingClientRect + computedStyle`,不管谁在驱动它**。`_gsap`(§P2)只是 GSAP 站的加速器,不是前提。

先用**结构/字号**框出"值得追"的元素(不依赖任何库):

```js
(() => [...document.querySelectorAll('h1,h2,h3,p,[class*=title i],img,video,[class*=card i]')]
  .filter(e=>{const r=e.getBoundingClientRect(),s=getComputedStyle(e);return r.width>40&&r.height>20&&(parseFloat(s.fontSize)>28||e.tagName==='IMG'||e.tagName==='VIDEO'||/card|media|title/i.test(''+e.className));})
  .slice(0,40).map((e,i)=>{const r=e.getBoundingClientRect();return {i,tag:e.tagName,t:(e.textContent||'').trim().slice(0,24),y:Math.round(r.y),w:Math.round(r.width)};}))();
```
再对这批候选**逐帧观测**(结构同 §P2 的 sweep,但快照函数改成量 rect/opacity/transform-matrix,而非读 `_gsap`;scroller 可设 scrollTop 就设,劫持自研引擎设不了就用 computer 真实滚轮逐档 + 每档量)。产出同样的"元素×属性×滚动区间"动效轨。自研引擎 3D 站 实测:此法拿到 DOM 文字段("示例巨标题"128px 等),`_gsap` 则全空。

## P3 缓动/曲线刻画

对关键属性(如头图 scale)在其区间内**细采样**,看曲线是否线性:

```js
(async () => { const sc=document.querySelector('.SCROLLER'), sleep=ms=>new Promise(r=>setTimeout(r,ms)); const W=[];
  for(let t=800;t<=2400;t+=200){sc.scrollTop=t;await sleep(380);W.push(Math.round(document.querySelector('IMG_SEL').getBoundingClientRect().width));}
  window.__curve=W; return 'done'; })();
```
奢侈品腕表站 实测头图宽每 200px 匀掉 ~114px → **线性 `ease:'none'` + 两端 clamp**(不是 power2)。等差=线性,先快后慢=ease-out,可实测的标 `measured`,否则缓动名标 `inferred`。

## P4 素材建档

按**文件名身份**建档(同名=同资产,防"同图缩放当两张图")。返回文件名不带完整 URL。记录:`file / naturalW×H / 显示 w×h / x·yAbs / objectFit / z / parentPos`;`bytes` 常 `unavailable(CORS)` → 用坐标+占位表达。

## P5 设计 token

`getComputedStyle` 取代表元素字号/字色/字族;`document.fonts` 列已加载字族(**自有字常 base64 内嵌、family 名被隐私过滤 BLOCK** → 身份标 `inferred`)。背景色沿 DOM 链找首个非透明。剔除 Bootstrap 的 `--bs-*` 样板(非设计 token)。

## P6 分镜截图 / canvas 帧序列

- **dom 源**:按各 ScrollTrigger 的 start/end 边界逐段 `scrollTop` + 截图,做"滚动→视觉"分镜。
- **canvas-internal**:逐档滚 + 截 canvas 帧,存 `frames/NNN.jpg`(相对路径),`frames[].progress` 记进度。canvas WebGL `toDataURL` 常因 CORS/`preserveDrawingBuffer:false` 取不到 → 用**外部截图**(claude-in-chrome computer screenshot),不用 canvas 自取。
