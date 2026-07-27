***

name: nature-protocols-report
description: Create academic-style HTML experimental protocol reports in the visual style of Nature Protocols / methods papers — clean white background, serif body type, booktabs tables, restrained single-accent color palette, no decorative emojis/gradients/rounded dashboard cards. Use when the user asks to write up, document, or present an experimental protocol, screen design, method, or research design as a polished standalone HTML document suitable for both screen reading and print/PDF export. Also use when the user asks for a "Nature Protocols style", "academic", "scholarly", or "professional lab" report, or references this skill after prior use.
----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Nature Protocols-Style Report

Produce standalone HTML experimental-protocol reports that read like a Nature Protocols / methods paper: typographically refined, structurally rigorous, free of decorative clutter.

## Aesthetic Commitment

The look is **academic minimalism**, NOT a marketing dashboard. Hard rules:

| ✅ Do                                                                                   | ❌ Don't                                  |
| -------------------------------------------------------------------------------------- | ---------------------------------------- |
| White paper background (`#ffffff`)                                                     | Tinted/warm paper, gradients, mesh       |
| Serif body (Source Serif 4) + sans labels (IBM Plex Sans)                              | Inter / Roboto / system fonts as primary |
| One restrained accent color (dark academic red `#7a2418`)                              | Purple-on-white, rainbow badges, neon    |
| Booktabs tables: thick top/bottom rule, hairline row separators, **no vertical lines** | Zebra stripes, full grid borders         |
| Subtle off-white callout boxes with left accent rule                                   | Drop shadows, glassmorphism, blurs       |
| Plain SVG figures with thin strokes & semantic color                                   | Emoji icons, gradient blobs, glow        |
| Static layout, optional subtle fade-in only                                            | Pulsing dots, hover-scale, parallax      |
| Print-optimized `@media print` with intact colors                                      | Layout that breaks when printed          |

## Structure (follow in order)

Every report uses this skeleton — mirror the sectioning of a methods paper:

1. **Running header** — small caps, left = doc title, right = print button

2. **Title block** — small-caps doctype label → headline (serif, ~30px) → italic subtitle → 5-col metadata grid (ID / version / date / system / readout) under a hairline

3. **Abstract** — off-white box with 2px left accent rule; labeled "Abstract" / "概述"

4. **Numbered sections** — each with: red number `1` + title, 1px black rule beneath, then prose

5. **Figures & tables** — each with a caption: `<span class="tag">Table N.</span>` title + `<span class="note">` footnote

6. **Callouts** — `keypoint` box for design principles / warnings (accent left border)

7. **Gated lists** — `ol.gated` with "G1/G2/G3" red badges for pre-screen validation criteria

8. **Footer** — thin top rule, ID · version · date · language

Section content patterns that recur in protocol reports:

* **Mechanism/pathway diagrams** — horizontal node-arrow flow, two parallel rows converging on a shared terminal node (use `pathway` + `pw-row` classes)

* **Hit/matrix tables** — 2×2 or 4-quadrant classification; **never make the corner cell pure black** — use `bg-soft` with faint text

* **Venn diagrams** — pure SVG, two `<circle>` with radial gradients (not flat fill), plus an explicit lens `<path>` for the intersection; side legend with colored dots

* **Sample tables** — numbered rows, colored pill tags for conditions/modalities, footnote row separated by top border

* **Workflow timelines** — horizontal N-column table, each cell = week label (accent) + step title + monospace detail

## Color Palette (CSS variables)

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

For multi-condition protocols, add up to three semantic secondaries — keep them muted, earth-toned, never saturated:

* `--ochre:#9a6b1f` (condition A, e.g. disease-relevant)

* `--accent:#7a2418` (condition B, e.g. endpoint) — this is also the primary accent

* `--plum:#5b3a6b` (shared / intersection)

## Typography Rules

* **Body**: Source Serif 4, 15.5px, line-height 1.72, weight 400

* **Headlines**: Source Serif 4, weight 600, optical size 36 (`font-variation-settings:"opsz" 36`)

* **Section numbers**: IBM Plex Sans, 13px, accent color

* **Table headers**: IBM Plex Sans, 11.5px, uppercase, letter-spacing 0.04em

* **Captions**: IBM Plex Sans, 12.5px, weight 500; notes drop to 11.5px ink-faint

* **Mono** (gene names, equations): IBM Plex Mono, 0.88em

* **Emphasis**: `<em>` italic for terms, `<strong>` weight 600 for key nouns — never both at once

* **Never** use underline, ALL CAPS for emphasis, or colored body text (color only for the accent on labels/numbers)

## Fonts (Google Fonts CDN)

```html
<link href="https://fonts.googleapis.com/css2?family=Source+Serif+4:opsz,wght@8..60,300;8..60,400;8..60,500;8..60,600;8..60,700&family=IBM+Plex+Sans:wght@400;500;600&family=IBM+Plex+Mono:wght@400;500&display=swap" rel="stylesheet">
```

For Chinese: Source Serif 4 falls back gracefully to `Songti SC`; no special handling needed.

## Bilingual Output

When the user needs both Chinese and English (common for lab reports), produce **two parallel files**: `report_zh.html` and `report_en.html`. Content structure identical, only language differs. Footer marks the language.

## Print / PDF Export

Always include a print button + `@media print` block:

```css
@media print{
  body{font-size:14px}
  .print-btn{display:none}
  .page{padding:24px 28px;max-width:100%}
  a[href]:after{content:""}
}
```

The print button is `<button class="print-btn" onclick="window.print()">`. Users Ctrl/Cmd+P → save as PDF.

## Implementation

**Always start from the template** at `assets/template.html` — it contains the full CSS (all classes pre-defined) and the structural skeleton with placeholder content. Copy it, then:

1. Replace the title block (doctype, h1.title, subtitle, meta-grid)

2. Replace the abstract

3. Add/remove numbered `<section>` blocks as needed

4. For figures, use the pre-styled components: `pathway`, `m2x2`, `matrix`, `venn-wrap`, `bk` tables, `tl` timeline, `keypoint`, `ol.gated`

5. Keep the CSS unchanged unless the user explicitly asks for a different font/color

The template defines every class used in the example reports. Do not invent new classes — reuse.

## Quality Checklist Before Delivering

* [ ] Title block has all 5 meta-grid fields filled

* [ ] Every table has a caption with `Table N.` tag and a footnote note

* [ ] No corner cell of any matrix is pure black — use `bg-soft`

* [ ] Venn diagrams use radial gradients, not flat fill; intersection has its own lens path

* [ ] No emoji anywhere; no rounded dashboard cards; no drop shadows

* [ ] Print button present; `@media print` block intact

* [ ] All `<section>` numbered consistently; sub-sections use `1.1 / 1.2`

* [ ] Gene names and equations wrapped in `<span class="mono">`

* [ ] Bilingual: if requested, two files with matching structure

## Common Variations

* **Single-language**: drop the language tag in footer, ship one file

* **Different accent color**: change only `--accent` (e.g. `#1f5f5a` teal for ecology, `#1a3a5c` navy for genomics) — keep all other variables

* **Long report (>10 sections)**: keep going — the structure scales; consider adding a mini-TOC after the abstract if navigation matters

* **Pure print target**: remove the print button, set `@media print` rules as default

