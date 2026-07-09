<div align="center">

# ux-motion-teardown

**给一个网站链接,拆解它的动效 · 滚动 · 交互设计,产出一份可复用的设计手册 + 可交互结构示意图。**
*A Claude Skill that reverse-engineers any website's motion / scroll-trigger / UI design into a reusable spec, design manual, and interactive diagram.*

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Claude Skill](https://img.shields.io/badge/Claude-Agent%20Skill-8A2BE2)
![Requires](https://img.shields.io/badge/requires-claude--in--chrome-orange)
![Lang](https://img.shields.io/badge/docs-中文%20%7C%20EN-red)

[中文](README.md) · [English](README_EN.md)

</div>

---

## 这是什么

丢一个链接进来,它驱动**真实浏览器**逐帧观测目标站的动效轨迹、滚动机制、素材与设计 token,反推成一份结构化 `spec.json`(单一真相源),再由同一份 spec 渲染出多种可复用产物。

一句话比喻:网站动效的「**terraform import + 竣工图测绘师**」——把一个正在运行、源码闭包锁死的站,反推成干净可编辑的参数化蓝图。

**适合**:看懂一个动效站怎么做的 · 复刻前先把它拆清楚 · 把它沉淀成一份 Agent 可执行的设计手册。
**不适合**:抓正文存 markdown、在 GitHub 上发现/对比仓库、已知要什么只想写动效代码、纯静态 UI 截图 QA —— 这些各有更趁手的工具。

## ✨ 产出三件套

| 产物 | 是什么 |
|---|---|
| **`spec.json`** | 单一真相源。从运行时反推、带置信度标注的参数化 spec,下面两个产物全从它渲染 |
| **设计手册 `.md`** | Agent 可执行:精确 CSS 变量 / 逐组件 CSS / 像素坐标表 / 动效轨表 / 代码片段 / 生成前 checklist |
| **交互示意图 `.html`** | 拖播放头看动效轨、换图/换视频/改文字实时预览 —— 可当"搭自己站"的原型底座 |

## 📂 交付物示例

`examples/` 放了两份用本 skill 产出的真实交付物(已泛化为可复用模板、不含具体品牌数据),照着就能感受产出格式:

| 交付物 | 文件 | 说明 |
|---|---|---|
| 🎛 可交互结构示意图 | **[examples/interactive-diagram.html](examples/interactive-diagram.html)** | 拖播放头看每条动效轨、换图/换视频/改文字实时预览。**下载后用浏览器打开**(GitHub 不渲染 HTML) |
| 📖 设计手册 | **[examples/design-manual.md](examples/design-manual.md)** | Agent 可执行:色彩/字体系统 · 素材坐标表 · 滚动 timeline 配方 · 可跑复刻骨架 |

## ⚙️ 依赖(重要)

> [!IMPORTANT]
> 本 skill **必须连上真实浏览器**,通过 `claude-in-chrome`(Claude 的浏览器 MCP)驱动(`list_connected_browsers` → `select_browser`)。
> 动效大站多带强反爬,**无头浏览器 / headless QA 工具常被 403** —— 驱动真实浏览器是唯一稳妥路径。连不上时 skill 会**停下给装/登/连三步指引,不硬刚无头**。

- **必需**:claude-in-chrome(真实浏览器 MCP)+ 目标 URL 联网可达。
- **可选**:需要 Word / PDF 导出时,末尾接现有文档/导出技能或 `pandoc`,不自研。
- 对 subagent 可用性做优雅降级:自审阶段在 subagent 不可用时跳过并明说,非硬门。

## 📥 安装

**方式一 · 插件一键安装(推荐)**

```
/plugin marketplace add JuHaoLi/ux-motion-teardown
/plugin install ux-motion-teardown
```

**方式二 · 手动**

```bash
git clone https://github.com/JuHaoLi/ux-motion-teardown.git
cp -r ux-motion-teardown/skills/ux-motion-teardown ~/.claude/skills/
```

装好后在 Claude Code 里给出网站链接即可触发。

## 🚀 用法

给出网站链接 + 想理解或复刻其动效/滚动/交互设计,例如:

> 「拆解这个网站的动效」·「逆向这个滚动网站怎么做的」·「分析它的 scroll trigger 设计」·「把这个网站做成设计手册」·「复刻前先帮我拆一下」·「teardown 这个站」

它会按 **5 阶段**推进(可断点续跑,每步落一个产物):

```
0 连通+过预加载+喂滚动 → 1 探栈+分类 → 2 逐帧反推 → 3 落 spec → 4 渲染手册+交互图 → 5 对抗式自审
```

## 🗺 支持的站型

`scrollModel.type`(滚动**机制**)× `elementSource`(内容**在哪**)两维正交组合 —— **先分类,再选模板**:

- **滚动机制**:`none`(静态/单屏) · `native` · `hijack` · `horizontal` · `paged` · `pinned` · `canvas-experience`
- **内容位置**:`dom`(真实 DOM 动画) · `canvas-internal`(主叙事在 WebGL) · `mixed`(两者交织)

`skills/ux-motion-teardown/assets/` 附了三类站的**参考 spec**(实战验证):

| 组合 | 代表形态 |
|---|---|
| `hijack + dom` | 劫持滚动 + DOM 动画(如头图 2.5×→1× 线性缩回) |
| `hijack + canvas-internal` | 纯 WebGL 叙事、DOM 极简 → 截图序列帧 |
| `hijack + mixed` | 3D 主视觉 + 大量动画 DOM 文字段交织 |

## 🏗 工作原理:编译器架构

```
   前端(抽取)              IR(单一真相源)          后端(渲染)
  ┌────────────┐          ┌────────────┐      ┌─▶ 设计手册.md
  │ 逐帧观测    │ ─清洗─▶  │ spec.json  │ ─渲染─┼─▶ 交互示意图.html
  │ rect/style │          │            │      └─▶ 复刻工单 → 喂别的 AI 建站
  └────────────┘          └────────────┘
```

**铁律**:所有产物只准从同一份 spec 渲染,渲染层禁止另填数据(否则多份真相必漂移)。其他红线:实测 vs 推断分层标注、绝不硬编取不到的参数、同图缩放≠换图、canvas 取不到字节用坐标+占位不伪造像素。

## 📁 仓库结构

```
ux-motion-teardown/                     # 仓库根 = 人类门面
├── README.md                           # 本文件
├── LICENSE                             # MIT
├── .claude-plugin/                     # 插件清单(支持 /plugin marketplace add)
│   ├── marketplace.json
│   └── plugin.json
├── examples/                           # 两份产出示例(可交互示意图 + 设计手册)
└── skills/
    └── ux-motion-teardown/             # ← 可移植技能本体(被安装/复制的就这个)
        ├── SKILL.md                    # 主入口:5 阶段主流程 + 红线
        ├── references/*.md             # 7 个方法论分册(按需加载)
        └── assets/                     # diagram-template.html + example-*.spec.json
```

## ⚠️ 免责声明

- 本工具用于**学习、研究与设计复刻参考**。用它拆解你自己的目标站时,产出会含该站布局/文案/资源信息,版权归原站所有;请在**合理使用**范围内使用,勿直接搬运受版权保护的素材。
- `examples/` 的示例交付物已**泛化为通用模板**(占位文案 + 来源匿名、不含具体品牌数据),仅作产出格式说明。

## 📄 License

[MIT](LICENSE) © JuHaoLi

---

<div align="center">
<sub><a href="README.md">中文</a> · <a href="README_EN.md">English</a> · MIT © JuHaoLi</sub>
</div>
