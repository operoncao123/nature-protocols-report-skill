# Nature Protocols-Style Report Skill

[![License: MIT](https://img.shields.io/badge/License-MIT-7a2418.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-ZCode%20%7C%20Claude%20Code%20%7C%20Copilot%20CLI%20%7C%20Gemini%20CLI-blue)](#installation)

> Produce standalone HTML experimental-protocol reports that read like a **Nature Protocols / methods paper**: typographically refined, structurally rigorous, free of decorative clutter.

A [skill](https://docs.anthropic.com/en/docs/agents-and-tools/agent-skills) for AI coding assistants (ZCode, Claude Code, Copilot CLI, Gemini CLI). When the assistant is asked to "write a methods-style report," "produce a Nature-Protocols-style HTML," "document an experimental protocol," or to write a literature review / research summary that cites PubMed/DOI sources with clickable references, this skill produces a publication-quality standalone HTML file with no JavaScript build step and no external CSS dependencies beyond Google Fonts.

**Live demo:** [`examples/demo_report.html`](examples/demo_report.html) — a real 8-section deep literature review on monogenic autoimmune disease researchers and the reporter assays they use. Open it in any browser, or `Cmd/Ctrl+P` to export a print-perfect PDF.

---

## What it produces

The output is a single `.html` file — no JS framework, no build step, no npm install. Just open it in a browser. The look is **academic minimalism, NOT a marketing dashboard**:

| ✅ Do | ❌ Don't |
|---|---|
| White paper background (`#ffffff`) | Tinted/warm paper, gradients, mesh |
| Serif body (Source Serif 4) + sans labels (IBM Plex Sans) | Inter / Roboto / system fonts as primary |
| One restrained accent color (dark academic red `#7a2418`) | Purple-on-white, rainbow badges, neon |
| Booktabs tables: thick top/bottom rule, hairline row separators, **no vertical lines** | Zebra stripes, full grid borders |
| Subtle off-white callout boxes with left accent rule | Drop shadows, glassmorphism, blurs |
| Plain SVG figures with thin strokes & semantic color | Emoji icons, gradient blobs, glow |
| Static layout, optional subtle fade-in only | Pulsing dots, hover-scale, parallax |
| Print-optimized `@media print` with intact colors | Layout that breaks when printed |

![Style preview](assets/style-preview.svg)

## Structure of every report

The skill enforces a methods-paper skeleton, mirrored from Nature Protocols:

1. **Running header** — small caps, left = doc title, right = print button
2. **Title block** — small-caps doctype label → headline (serif, ~30px) → italic subtitle → 5-column metadata grid (ID / version / date / system / readout) under a hairline
3. **Abstract** — off-white box with 2px left accent rule; labeled "Abstract"
4. **Numbered sections** — each with: red number `1` + title, 1px black rule beneath, then prose
5. **Figures & tables** — each with a caption: `<span class="tag">Table N.</span>` title + `<span class="note">` footnote
6. **Callouts** — `keypoint` box for design principles / warnings (accent left border)
7. **Gated lists** — `ol.gated` with "G1/G2/G3" red badges for pre-screen validation criteria
8. **Footer** — thin top rule, ID · version · date · language

## Pre-built components

The template (`assets/template.html`) ships with every class pre-defined. **Do not invent new classes — reuse.**

- **Mechanism/pathway diagrams** — horizontal node-arrow flow, two parallel rows converging on a shared terminal node (`pathway` + `pw-row` classes)
- **Hit/matrix tables** — 2×2 or 4-quadrant classification; corner cell uses `bg-soft` with faint text (never pure black)
- **Booktabs tables** — `table.bk` with hairline row separators
- **Sample tables** — numbered rows, colored pill tags for conditions/modalities
- **Workflow timelines** — horizontal N-column table, each cell = week label (accent) + step title + monospace detail
- **Callouts** — `keypoint` box with accent left border
- **Gated lists** — `ol.gated` with G1/G2/G3 badges
- **Reference lists** — numbered `bk` table with clickable PMID/DOI links; in-text citations `[n]` are anchors to the same records (see [Reference linking](#reference-linking-citations--pmiddoi))

## Reference linking (citations & PMID/DOI)

For literature reviews and research summaries that cite sources, both the **in-text citation numbers** and the **reference table** become clickable links straight to the source record (PubMed / DOI):

- In-text: one anchor per number — `[2,3]` → `[<a>2</a>],[<a>3</a>]`; ranges `[2–5]` are expanded into individual links; letter suffixes (`15a`/`15b`) work too.
- Reference table: each entry ends with `PMID: 12345678 ↗` (or a DOI link), always `target="_blank" rel="noopener"`.
- Delivery verification: build a citation→PMID map (verify via NCBI E-utilities if unsure), check every anchor against it, and confirm no unlinked `[n]` remains after stripping anchors.

The full rules live in `SKILL.md` → *Reference Linking*; `assets/template.html` ships a ready-made References section example.

## Color palette (CSS variables)

```css
--paper:#ffffff;        /* never change — pure white */
--ink:#15171a;          /* near-black, not pure black */
--ink-soft:#3d4148;     /* body secondary */
--ink-faint:#6b7079;    /* metadata, captions */
--rule:#15171a;         /* table top/bottom rules */
--rule-thin:#c9ccd1;    /* cell borders */
--rule-hair:#e6e8ec;    /* row separators */
--accent:#7a2418;       /* THE accent — section numbers, callouts, key terms */
--bg-soft:#f7f6f3;      /* abstract / callout backgrounds */
```

For multi-condition protocols, up to three muted earth-toned secondaries are allowed: `--ochre:#9a6b1f`, `--plum:#5b3a6b`, `--teal:#1f5f5a`.

## Quick start

The fastest way to see what the skill does:

```bash
# 1. Clone
git clone https://github.com/operoncao123/nature-protocols-report-skill.git

# 2. Open the demo in your browser (no server needed)
open nature-protocols-report-skill/examples/demo_report.html
```

Then ask your AI assistant something like:

> *"Write a Nature Protocols-style HTML report documenting our TDP-43 reporter screening protocol. Include a pathway diagram of the NF-κB → reporter cascade, a 2×2 matrix of hit classification, and a 5-week workflow timeline. Use the nature-protocols-report skill."*

## Installation

Install into your AI assistant's skills directory. The folder structure must be preserved (`SKILL.md` at the root, `template.html` under `assets/`).

### ZCode / Claude Code (macOS / Linux)

```bash
git clone https://github.com/operoncao123/nature-protocols-report-skill.git \
  ~/.zcode/skills/nature-protocols-report
```

### ZCode / Claude Code (Windows)

```powershell
git clone https://github.com/operoncao123/nature-protocols-report-skill.git `
  "$env:USERPROFILE\.zcode\skills\nature-protocols-report"
```

### Verify installation

Restart your AI assistant, then ask:

> *"List the skills you have available."*

You should see `nature-protocols-report` in the list.

## How to author a report

1. **Start from the template.** Always copy `assets/template.html` — it has the full CSS pre-defined and the structural skeleton with placeholder content.
2. **Replace the title block** (doctype, `h1.title`, subtitle, meta-grid).
3. **Replace the abstract.**
4. **Add/remove numbered `<section>` blocks as needed.** Number them consistently; sub-sections use `1.1 / 1.2`.
5. **For figures, reuse the pre-styled components:** `pathway`, `m2x2`, `matrix`, `venn-wrap`, `bk` tables, `tl` timeline, `keypoint`, `ol.gated`.
6. **For reports that cite sources, follow the Reference Linking pattern** — the template includes a ready-made References section example (linked in-text citations + linked `bk` reference table).
7. **Keep the CSS unchanged** unless the user explicitly asks for a different font/color. The only safe customization is changing `--accent` (e.g., `#1f5f5a` teal for ecology, `#1a3a5c` navy for genomics).

### Quality checklist before delivering

- [ ] Title block has all 5 meta-grid fields filled
- [ ] Every table has a caption with `Table N.` tag and a footnote note
- [ ] No corner cell of any matrix is pure black — use `bg-soft`
- [ ] No emoji anywhere; no rounded dashboard cards; no drop shadows
- [ ] Print button present; `@media print` block intact
- [ ] All `<section>` numbered consistently; sub-sections use `1.1 / 1.2`
- [ ] Gene names and equations wrapped in `<span class="mono">`
- [ ] References: every in-text citation `[n]` is an anchor to its PMID record; ranges expanded to individual links; no unlinked `[n]` remains after stripping anchors
- [ ] References: every reference-table entry carries a clickable PMID/DOI link with `target="_blank" rel="noopener"`; citation→PMID map verified against the anchors
- [ ] Bilingual: if requested, two files with matching structure and descriptive, topic-based filenames (e.g., `<topic>_EN.html` / `<topic>_ZH.html` — not `report_en.html` / `report_zh.html`)

## Common variations

| Variation | How |
|---|---|
| **Single-language** | Drop the language tag in footer, ship one file |
| **Different accent color** | Change only `--accent` (e.g., `#1f5f5a` teal, `#1a3a5c` navy) — keep all other variables |
| **Long report (>10 sections)** | Keep going — the structure scales. Consider adding a mini-TOC after the abstract if navigation matters |
| **Pure print target** | Remove the print button, set `@media print` rules as default |
| **Bilingual (中文 + English)** | Produce two parallel files named after the report topic with a language tag: `<topic>_EN.html` / `<topic>_ZH.html` (e.g., `抗体细胞因子读出_池化编辑筛选_ZH.html`). Content structure identical, only language differs. Footer marks the language |

## Demo

The [`examples/demo_report.html`](examples/demo_report.html) is a real report — an 8-section deep literature review titled *"Researchers and Pathway Reporter Strategies in Hereditary Monogenic Autoimmune and Autoinflammatory Diseases."* It demonstrates every component the skill ships with:

- 8 numbered sections with sub-sections (1.1, 1.2 …)
- 7 booktabs tables with captions + footnotes
- A 6-row pathway diagram (`pathway` + `pw-row`) showing gene → pathway convergence
- A 15-row reporter–pathway correspondence matrix (`table.matrix`)
- 4 `keypoint` callouts for design principles
- A 4-stage gated timeline (`ol.gated`) for historical evolution
- Print-optimized layout (try `Cmd/Ctrl+P`)

## Changelog

### v1.1 (2026-08-13)

- **Reference linking system** — literature reviews / research summaries citing PubMed/DOI sources are now a first-class use case: every in-text citation `[n]` and every reference-table entry becomes a clickable link to its PubMed/DOI record (one anchor per number, ranges expanded, `target="_blank" rel="noopener"`), with a delivery verification protocol (citation→PMID map, no unlinked `[n]` after stripping anchors).
- **Template update** — `assets/template.html` ships link styling (`table.bk a`) and a ready-made References section example.
- **Bilingual naming convention** — parallel files are named after the report topic (`<topic>_EN.html` / `<topic>_ZH.html`) instead of generic `report_en.html` / `report_zh.html`.
- Quality checklist extended with reference-linking items.

### v1.0 (2026-07-28)

- Initial release: 8-section methods-paper skeleton, pre-built components (pathway diagrams, matrices, booktabs tables, timelines, callouts, gated lists), full CSS system, live demo report.

## Files

```
nature-protocols-report-skill/
├── SKILL.md                  # The skill definition (read by the AI assistant)
├── LICENSE                   # MIT
├── README.md                 # This file
├── assets/
│   ├── template.html         # The starter template with full CSS pre-defined
│   └── style-preview.svg     # Visual preview of the style system
└── examples/
    └── demo_report.html      # A real 8-section demo report (62 KB)
```

## Why a skill (not just a template)?

A template gives you the file. A skill teaches the AI assistant **the design philosophy** — when to use a pathway diagram vs a matrix, why the accent color is the only color, why corner cells must never be pure black, what "academic minimalism" means in practice. The assistant then produces reports that consistently match the aesthetic without you having to specify every detail.

## License

[MIT](LICENSE) — use it, fork it, ship it. Attribution appreciated but not required.

## Acknowledgments

The aesthetic is inspired by *Nature Protocols* and the broader methods-paper tradition. Fonts are [Source Serif 4](https://fonts.google.com/specimen/Source+Serif+4), [IBM Plex Sans](https://fonts.google.com/specimen/IBM+Plex+Sans), and [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) (all OFL licensed, served by Google Fonts CDN).
