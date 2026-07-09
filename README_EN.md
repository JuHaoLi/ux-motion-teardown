<div align="center">

# ux-motion-teardown

**Give it a URL — it tears down the site's motion · scroll · interaction design into a reusable design manual + interactive diagram.**
*A Claude Agent Skill that reverse-engineers any website's motion / scroll-trigger / UI design into a reusable spec, design manual, and interactive diagram.*

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Claude Skill](https://img.shields.io/badge/Claude-Agent%20Skill-8A2BE2)
![Requires](https://img.shields.io/badge/requires-claude--in--chrome-orange)
![Lang](https://img.shields.io/badge/docs-中文%20%7C%20EN-red)

[中文](README.md) · **English**

</div>

---

## What is this

Drop in a link and it drives a **real browser** to observe the target site frame-by-frame — motion tracks, scroll mechanism, assets, design tokens — and reverse-engineers them into a structured `spec.json` (single source of truth), from which the same spec renders several reusable artifacts.

One-line metaphor: a **"terraform import + as-built surveyor"** for web motion — turning a live, closure-locked site into a clean, editable, parameterized blueprint.

**Good for**: understanding how a motion site is built · scoping a replica before you build it · distilling a site into an agent-executable design manual.
**Not for**: scraping article text to markdown, discovering/comparing GitHub repos, writing animation code when you already know what you want, or static UI screenshot QA — each has a better-fit tool.

## ✨ Three artifacts

| Artifact | What it is |
|---|---|
| **`spec.json`** | Single source of truth. A parameterized spec reverse-engineered from runtime, every field confidence-tagged; the two artifacts below both render from it. |
| **Design manual `.md`** | Agent-executable: exact CSS variables / per-component CSS / pixel-coordinate tables / motion-track tables / code snippets / pre-generation checklist. |
| **Interactive diagram `.html`** | Drag the playhead to inspect each motion track; swap image/video/text for live preview — usable as a prototype base for your own site. |

## 📂 Example deliverables

`examples/` ships two real deliverables produced by this skill (generalized into reusable templates, no brand-specific data) — the fastest way to feel the output format:

| Deliverable | File | Notes |
|---|---|---|
| 🎛 Interactive diagram | **[examples/interactive-diagram.html](examples/interactive-diagram.html)** | Drag the playhead; swap image/video/text for live preview. **Download and open in a browser** (GitHub doesn't render HTML). |
| 📖 Design manual | **[examples/design-manual.md](examples/design-manual.md)** | Agent-executable: color/type system · asset coordinate tables · scroll-timeline recipe · runnable rebuild skeleton. |

## ⚙️ Requirements (important)

> [!IMPORTANT]
> This skill **requires a real browser**, driven via `claude-in-chrome` (Claude's browser MCP) (`list_connected_browsers` → `select_browser`).
> Heavy motion sites often ship strong anti-bot; **headless browsers / headless QA tools frequently get 403'd** — driving a real browser is the only reliable path. If it can't connect, the skill **stops and gives install/login/connect steps instead of forcing a headless run**.

- **Required**: claude-in-chrome (real-browser MCP) + network access to the target URL.
- **Optional**: for Word / PDF export, chain an existing doc/export skill or `pandoc` at the end (not reinvented here).
- Degrades gracefully on subagent availability: the self-check stage is skipped (and says so) when subagents are unavailable — not a hard gate.

## 📥 Install

**Option 1 · Plugin, one-click (recommended)**

```
/plugin marketplace add JuHaoLi/ux-motion-teardown
/plugin install ux-motion-teardown
```

**Option 2 · Manual**

```bash
git clone https://github.com/JuHaoLi/ux-motion-teardown.git
cp -r ux-motion-teardown/skills/ux-motion-teardown ~/.claude/skills/
```

Once installed, just give a URL in Claude Code to trigger it.

## 🚀 Usage

Provide a site URL + intent to understand or replicate its motion/scroll/interaction design, e.g.:

> "Tear down this site's motion" · "Reverse-engineer how this scroll site works" · "Analyze its scroll-trigger design" · "Turn this site into a design manual" · "Break it down before I replicate it" · "teardown this site"

It runs in **5 stages** (resumable, one artifact per step):

```
0 connect + pass preloader + feed scroll → 1 probe stack + classify → 2 frame-by-frame reverse → 3 land spec → 4 render manual + diagram → 5 adversarial self-check
```

## 🗺 Supported site types

`scrollModel.type` (scroll **mechanism**) × `elementSource` (where the **content lives**) — two orthogonal axes, so **classify first, then pick the template**:

- **Scroll mechanism**: `none` (static/single-screen) · `native` · `hijack` · `horizontal` · `paged` · `pinned` · `canvas-experience`
- **Content location**: `dom` (real DOM animation) · `canvas-internal` (narrative inside WebGL) · `mixed` (both interwoven)

`skills/ux-motion-teardown/assets/` ships **reference specs** for three site classes (battle-tested):

| Combination | Representative form |
|---|---|
| `hijack + dom` | Hijacked scroll + DOM animation (e.g. a hero image linearly scaling 2.5×→1×) |
| `hijack + canvas-internal` | Pure-WebGL narrative, minimal DOM → screenshot frame sequence |
| `hijack + mixed` | 3D hero + many animated DOM text sections interwoven |

## 🏗 How it works: a compiler architecture

```
   Frontend (extract)        IR (single source of truth)     Backend (render)
  ┌────────────┐          ┌────────────┐       ┌─▶ design-manual.md
  │ frame-by-  │ ─clean─▶ │ spec.json  │ ─render┼─▶ interactive-diagram.html
  │ frame obs. │          │            │       └─▶ rebuild brief → feed another AI
  └────────────┘          └────────────┘
```

**Iron rule**: every artifact renders from the same spec; the render layer may never inject its own data (or the truths drift). Other red lines: measured-vs-inferred tagging, never hardcode values you couldn't measure, same-image-scaled ≠ two images, and when canvas bytes are unavailable use coordinates + placeholders instead of faking pixels.

## 📁 Repository layout

```
ux-motion-teardown/                     # repo root = human-facing
├── README.md                           # Chinese (primary)
├── README_EN.md                        # English (this file)
├── LICENSE                             # MIT
├── .claude-plugin/                     # plugin manifest (enables /plugin marketplace add)
│   ├── marketplace.json
│   └── plugin.json
├── examples/                           # two output samples (interactive diagram + design manual)
└── skills/
    └── ux-motion-teardown/             # ← the portable skill itself (this is what gets installed)
        ├── SKILL.md                    # entry: 5-stage flow + red lines
        ├── references/*.md             # 7 methodology modules (loaded on demand)
        └── assets/                     # diagram-template.html + example-*.spec.json
```

## ⚠️ Disclaimer

- This tool is for **learning, research, and design-replication reference**. When you tear down your own target site, the output will contain that site's layout/copy/asset info, whose copyright belongs to the original site; use it within **fair use** and don't lift copyrighted assets verbatim.
- The deliverables in `examples/` have been **generalized into neutral templates** (placeholder copy, anonymized source, no brand-specific data) — for output-format illustration only.

## 📄 License

[MIT](LICENSE) © JuHaoLi

---

<div align="center">
<sub><a href="README.md">中文</a> · English · MIT © JuHaoLi</sub>
</div>
