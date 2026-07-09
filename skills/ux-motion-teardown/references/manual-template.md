# Agent Design Manual 骨架 · 由 spec 渲染

> 手册 = spec 的 **Agent 可执行渲染**（`.md`，数值全部来自 spec、力求「无需推断」，供 AI agent 直接读取照做落地）；交互图是它的可视化渲染。二者**同源一份 spec**。
> 取代旧「0–13 节叙事手册」。产物命名 `<站名>-agent-design-manual.md`。范式参照 shopify Editions 那类「Agent Design Manual」：精确 CSS 变量 + 逐组件 CSS + 像素坐标表 + 代码片段 + 生成前 checklist。
> confidence → 【实测】/【估】/【截图】标注，贯穿每个数值。

## 标注约定（每篇顶部声明）
【实测】=DOM/CSS/运行时/逐帧扒到；【截图】=逐屏判读；【估】=现象+经验推断（缓动名/lerp/stagger 时长/被 BLOCK 的字体名常在此）。**绝不硬编未测数值。**

## 按站型选骨架变体（先认 `scrollModel` + `elementSource`）
| 站型 | 例 | §6 MOTION 怎么写 | §5 LAYOUT 怎么写 |
|---|---|---|---|
| 静态 / 交互态（scrollModel.type=`none`，枚举见 spec-schema.md） | a16z 单屏视频站 | 交互动效表（hover / 菜单 / 切换 态） | 两态 / 多态像素坐标表 |
| 滚动动效（hijack/paged/pinned） | 奢侈品腕表站 | **scroll-timeline 配方**（tracks） | 分段坐标 + 视差景深 |
| canvas-internal（纯 WebGL） | 纯 WebGL 体验站 | 分镜帧序列 + WAAPI 表 | DOM chrome 坐标 + `frames[]` |

## 章节骨架 → spec 来源
| § | 章节 | 由 spec 哪块渲染 |
|---|---|---|
| — | IDENTITY | `meta` + `intent.oneLiner` + `scrollModel`（主题名 / URL / 风格 / mood / 页面类型） |
| 1 | COLOR SYSTEM | `designTokens.colors` → 精确色值 **CSS 变量** + 使用规则（材质色标【截图】，别当 UI 色） |
| 2 | TYPOGRAPHY | `designTokens.fonts`（字体加载 / 字号系统 / 场景映射 / 禁止事项；自有字→替代映射，BLOCK 标【估】） |
| 3 | SPACING & GRID | `designTokens.spacing`（间距变量 + 容器最大宽 + 断点） |
| 4 | COMPONENT SPECS | 从 `elements` 归类（nav / 按钮 / 卡 / 媒体 / chrome / 菜单），逐组件 **可粘贴 CSS** |
| 5 | ELEMENT LAYOUT MAP | `elements[].layout` → **像素坐标表**（id / x / y / w / h / 字体 / 色）；多态站每态一张表 |
| 6 | **MOTION SYSTEM**（核心） | 见下三变体 |
| 7 | IMAGE / MEDIA | `elements[].asset`（文件名 / 自然尺寸 / objectFit / 占位；canvas·CORS 取不到 → 坐标+截图占位，不伪造像素） |
| 8 | RESPONSIVE | 多断点扒（菜单宽 / 字号 / 栅格随断点变化） |
| 9 | TECH STACK | `stack`（框架 / CSS / 动画库 / 图标 / 媒体；**自研引擎明说，别假设 GSAP**） |
| 10 | REBUILD RECIPE | 复刻配方，**映射到 GSAP / Three.js 全家桶 skill**（见下必备清单） |
| 11 | AGENT EXECUTION RULES | 生成前 **checkbox 清单**（变量名 / 字重 / 坐标 / 动效 / 降级逐条勾） |
| 12 | QUICK REFERENCE | 可整段复制的 `:root` CSS 变量块 + 关键组件代码片段 |
| 13 | 取证与局限 | `meta` + confidence 分层 + 自审结论 |

## §6 MOTION SYSTEM（核心，三变体择一或并存）
- **交互态**（静态站）：动效表逐行 `名称 | 触发 | 属性 from→to | driver | duration | ease | confidence`。菜单 / hover / 切换；driver 注明 CSS transition / JS rAF / 库，duration 取不到标【估】。
- **scroll-timeline**（滚动站，可照抄）：逐轨 `元素 | 属性 | from→to | 进入→离开(scrollTop 或 progress) | ease | 视差系数 | confidence`。招牌效果（如头图 2.5×→1× 线性缩回）单列展开。**区分**：视差图 opacity 恒 1（靠位移+缩放），文字才 opacity 淡入。
- **canvas-internal**：滚动进度 → 场景分镜帧序列 + WAAPI 表（`getAnimations()` 给 DOM 侧动效，`_gsap` 给不了）。
- **依赖库 + 初始化**：有 GSAP/Lenis 才写接线；**自研引擎 / 无库站明标**，给引擎无关的 rAF 骨架，别硬塞 GSAP。

## §10 REBUILD RECIPE 必备（否则工程师照抄会卡）
- **Lenis↔ScrollTrigger 接线**（hijack 站头号坑）：`scrollerProxy` + `ticker` + `on('scroll',ST.update)`。
- **视差系数→tween 换算**：系数 `k` 非 translateY 像素；某段行程 ΔS 内净漂移 ≈ `(1-k)·ΔS`；给最小可跑 `gsap.fromTo(...scrollTrigger:{scrub:true})` 骨架。
- **相对锚点**：别用绝对 scrollTop px（换视口失效），复刻用 `start:'top bottom'` / `end:'bottom top'`。
- **SplitText 逐字 scrub**：`each` 是相对时间轴比例非秒。
- **降级**：`matchMedia` 做 `prefers-reduced-motion`；移动端降 WebGL。
- **字体 / 材质**：自有字→替代（Cormorant / Jost 等）；材质色当材质不当 UI 色。
- **静态 / 交互态站**（如 a16z）：无 scroll timeline，复刻重点 = 精确 CSS 变量 + 组件 + 态切换（菜单 / hover）的**原生实现**（rAF 或 CSS transition），别引 GSAP。
- **canvas-internal 站**：主场景在 GL 里，复刻 = 自己的 WebGL / 换模型 + 按 `frames` 进度节奏驱动；DOM chrome 照 `elements` 复刻。

## 双档（忠实 / 脱敏）
见 `references/modes.md`。忠实档引真实文件名 / 文案 / 品牌色；脱敏档把品牌色→语义 token、文件名→占位、文案→占位，**设计系统与动效轨骨架原样保留**。

## 导出（可选）
需 Word/PDF → 末尾接现有文档技能（如 `anthropic-skills:docx` / pdf 生成技能），没有就用 pandoc 等工具，不自研。

## 铁律
- 手册**只从 spec 渲染**，禁止渲染层另填数据。
- 数值精确到 spec，confidence 忠实标注，**取不到标【估】不硬编**。
- 静态站别硬套 scroll-timeline；动效站别丢了 tracks；自研引擎别假设 GSAP。
- 落位：手册 `.md` → 用户笔记 vault（若有，只放 `.md`），否则 workspace；**非 md 产物**（spec.json / 交互图 html）→ workspace。
