---
name: ux-motion-teardown
description: 当用户给出网站链接、想理解或复刻它的动效/滚动/交互/UI 设计时使用——触发语如「拆解这个网站的动效/交互 · 逆向这个滚动网站怎么做的 · 分析它的 scroll trigger 设计 · 把这个网站做成设计手册 · 这个动效站怎么实现的 · 复刻前先帮我拆一下 · 扒一下这个网站的动效和排版 · teardown 这个站」。不适用:只想抓正文/存 markdown(用网页转 markdown 工具);只想在 GitHub 上发现或对比仓库;已知要什么、只想直接写动效代码(用 GSAP / Three.js);只做静态 UI 截图 QA。
license: MIT
compatibility: 需要 claude-in-chrome（真实浏览器 MCP）加载目标站；需联网访问目标 URL
metadata:
  author: JuHaoLi
  version: "1.0"
---

# UX 动效拆解 · 设计手册 + 交互示意图

丢一个链接进来 → 拆 UI/UX + 元素动效 + scroll-trigger → 落成一份 **spec(单一真相源)** → 由它渲染 **①设计手册 md ②可交互结构示意图 html**。比喻:网站动效的**「terraform import + 竣工图测绘师」**。

## 前置(硬门,先过)
- **必须真实浏览器 + claude-in-chrome 连上**(`list_connected_browsers`→`select_browser`)。连不上 → **停下给三步指引(装/登/连),不硬刚无头**(动效大站多带强反爬,无头浏览器/headless QA 工具常被 403,驱动用户真实浏览器是唯一稳妥路径)。
- 编排态探测:`SPAWNED=$([ -n "$OPENCLAW_SESSION" ] && echo true || echo false)`(变量名按实际编排器改)。SPAWNED=true → 不用 AskUserQuestion、走推荐档、结尾给结构化完成报告。
- 先问(缺才问,一次一问 + STOP,二次喊停就放手):① 产物档 = 忠实克隆 / 脱敏套路 / 都要(见 `references/modes.md`);② 深度 = 快速 / 深度;③ 目标页是否已在浏览器打开(可跳预加载)。

## 5 阶段主流程(可断点续跑,每步落一个产物)

0. **连通 + 过预加载 + 喂滚动**:等真实页出现(重站有 loader / 进入门);把 scroller 从头滚到尾一遍触发懒加载,再扒。→ `references/probes.md` §P0
1. **探栈 + 分类**:跑栈/滚动机制探针,据信号定 `scrollModel.type` + `elementSource`(dom / canvas-internal / **mixed**)。⚠️ `gsapTouched===0` ≠ canvas-internal(自研引擎站也 0),按 DOM 富集度分。→ **先读 `references/scroll-models.md`**,探针在 `references/probes.md` §P1
2. **逐帧反推**:dom/mixed 源 → 驱动 scroller/滚轮**逐帧观测量 `rect`+`computedStyle`(引擎无关,默认;`_gsap`/WAAPI 仅加速器,别假设有 GSAP)** 还原动效轨 + 缓动刻画 + 素材建档 + 设计 token;canvas 区 → 逐档滚 + 截帧序列。→ `references/probes.md` §P2 / §P2b–P6
3. **落 spec(单一真相源)**:把 dump 清洗成 schema,每条带 confidence(measured/inferred/unknown)。→ **`references/spec-schema.md`**
4. **渲染**:由 spec 生成手册(`references/manual-template.md`)+ 交互图(`references/diagram-renderer.md`,填 `assets/diagram-template.html` 的 spec 占位)。忠实/脱敏两档见 `references/modes.md`。
5. **自审**:派 3-critic 对抗审查(准确/完整/可复用)→ 回浏览器实测存疑项 → 修 → 回写。→ `references/self-check.md`(subagent 不可用则跳过明说)

## 红线 / 置信度铁律
- **不编造动效参数**:实测 vs 推断分层——【实测】只给扒到的;缓动名/lerp/stagger 时长等取不到就标【估】;字体名被隐私过滤 BLOCK 就标【估】。**绝不硬编**。
- **spec 是唯一源**:手册与图必须从同一 spec 渲染,禁止在渲染层另填数据(否则漂移)。
- **同图缩放 ≠ 换图**:按 DOM 文件名/节点身份锁定,一个元素多条轨,永不拆成两张图。
- **图片字节取不到**(canvas/CORS)→ 用坐标/尺寸/层级 + 截图占位描述,不伪造像素。
- **不硬刚反爬**:走真实浏览器路径;返回值不带完整 URL/cookie、async 存 window 再读回、每段 IIFE(见 `references/probes.md` 两铁律)。

## 产物
- `spec.json`(单一真相源)
- `<站名>-agent-design-manual.md`(**Agent 可执行 design manual**:精确 CSS 变量 / 逐组件 CSS / 像素坐标表 / 代码片段 / 生成前 checklist,按站型选动效变体;需 Word/PDF 末尾接现有文档/导出技能或 pandoc)
- `<站名>-结构示意图.html`(交互:拖播放头 / 换图换视频 / 改文字)
- 落位:手册 `.md` → 若用户有笔记 vault/知识库则放其前端拆解目录(问一次或沿用已知偏好),否则与其他产物同放 workspace;**非 md 产物(spec.json / 交互图 html)→ workspace**;编排态则输出到指定目录 + 完成报告。

## references 地图(按需读,只下一层)
| 文件 | 何时读 |
|---|---|
| `references/scroll-models.md` | 阶段 1,分类前必读 |
| `references/probes.md` | 阶段 0–2,所有探针 + 两铁律 |
| `references/spec-schema.md` | 阶段 3,落 spec 的契约 |
| `references/diagram-renderer.md` | 阶段 4,生成交互图 |
| `references/manual-template.md` | 阶段 4,生成 Agent design manual(按站型选骨架) |
| `references/modes.md` | 阶段 4,忠实 / 脱敏双档 |
| `references/self-check.md` | 阶段 5,对抗自审 |
| `assets/diagram-template.html` | 交互图模板(填 spec 占位) |
| `assets/example-dom.spec.json` / `example-canvas.spec.json` | 两类站(dom / canvas-internal)的参考 spec |
