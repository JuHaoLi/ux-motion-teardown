# 交互图渲染器规格 · 读 spec 生成

> 渲染器 = `assets/diagram-template.html`(数据驱动,已在 奢侈品腕表站 + 纯 WebGL 体验站 验证)。**生成时只做一件事**:把目标站的 spec JSON 塞进模板里 `<script type="application/json" id="spec">` 的 `__SPEC_JSON__` 占位,其余不改。

## 布局(通用)
- 左侧 sticky 迷你视口(`aspect-ratio` 按 spec.meta.viewport)+ readout + 正在触发 + 上传面板。
- 右侧竖向滚动时间线:轴刻度 + 分段块(spec.sections)+ 效果条(spec.elements 有 tracks 的 / 可上传的 / 文字的)。
- 下方图例 + 设计意图(spec.intent)+ 页脚(来源/置信度声明)。
- header/chips 由 `meta`+`stack` 生成;`designTokens` 覆盖 `--stage`(底色)/ `--el-ink`(文字色,暗场站给浅色)。

## 迷你视口两模式(按 `spec.elementSource` 自动切)

**① dom 模式**(`elementSource:"dom"`,如 奢侈品腕表站)
- 每个 `element` 建一个定位 div(kind→样式:image/video/text/canvas3d/button/slider)。
- `update(S)` **通用轨道解释器**:逐 element 逐 track 求值——
  - `opacity` 轨或 `fadeOp` 边缘淡入;`scale/width/x/clip` 轨用 `valueAt`(`ease:'none'`线性,否则 easeOut);
  - 无显式 y 轨的媒体元素:从视口下方 `top 100%→-30%` 缓动升起(进场手法);
  - `fullBleed`(canvas3d/video)钉屏 + scale 轨;文字元素 contenteditable。

**② canvas-internal 模式**(`elementSource:"canvas-internal"`,如 纯 WebGL 体验站)
- 建一个全屏 `.frameplayer`;`update(S)` 取 `progress=S/MAX`、选 `progress≤当前`的最后一帧 → 贴 `frame.screenshot`(有图)或 `linear-gradient(tint)`+字幕(**bytes 取不到时的占位契约**)。
- DOM 侧 chrome(spec.elements:nav/字幕/菜单)照 dom 模式渲染叠在帧上;WAAPI 轨照常上时间线。

## 交互(通用,两模式共用)
- 播放头拖动/轨道点击/滚轮 → `update(scrollTop)`,两侧联动。
- **上传**:`kind∈{image,video,canvas3d}` 或 slider slots → 时间线条带「＋」,点选→跳到该段+上传区(点选/拖拽,FileReader/ObjectURL,纯本地、刷新即清)。
- **改文字**:`kind∈{text,button}` → contenteditable,悬停虚线框、点改、聚焦显全(clip:none)。
- 进场统一「从下升起 + 边缘淡入」,`easeOut`+`fadeOp`;`position:absolute` 必给(否则 width/top 失效)。

## 生成清单(skill 产图时)
1. 从 spec 填模板占位 → `<站名>-结构示意图.html`。
2. dom 源:确认迷你视口渲染出主要 element;canvas-internal:把逐帧截图存 `frames/` 并让 `frames[].screenshot` 指相对路径。
3. 验证:serve + 读 DOM 几何核对(扩展截图对 localhost 常卡 document_idle → 用 `javascript_tool` 读 computed 值更稳),验证完 `pkill` 临时服务。
