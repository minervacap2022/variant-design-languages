# Swiss Minimal — Variant Design Language (v2, computed)

> 87 of 653 community designs · predominantly LIGHT (22 dark / 65 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 547.2px | hero statements, clamp() up to this |
| Heading 1 | 360px | section leads |
| Heading 2 | 230.4px | sub-sections |
| Body | 14px | paragraphs |
| Caption | 12px | micro-labels |
| Weights in use | 400 (1654×), 700 (264×), 300 (246×), 500 (230×) | |
| Line-heights | `16px` (497×), `normal` (438×), `20px` (341×), `24px` (249×) | |
| Letter-spacing | `normal` (1716×), `1px` (116×), `0.5px` (102×), `-0.16px` (40×) | |

**Font families (computed frequency):** Inter (953×), Space Mono (393×), Helvetica Neue (355×), JetBrains Mono (226×), Roboto Mono (144×), Courier New (137×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 184× */ font: 12px/400/Inter/lh16px/lsnormal
/* 98× */ font: 10px/400/Courier New/lh20px/lsnormal
/* 84× */ font: 10px/300/JetBrains Mono/lh14px/ls1px
/* 83× */ font: 14px/400/Inter/lh20px/lsnormal
/* 65× */ font: 11px/300/JetBrains Mono/lh15.4px/lsnormal
/* 61× */ font: 16px/400/Inter/lh24px/lsnormal
```

### Color (from rendered elements)
- **Surfaces:** `rgb(255, 255, 255)` (24×), `rgb(0, 0, 0)` (12×), `oklch(0.967 0.003 264.542)` (8×), `rgb(248, 248, 248)` (6×), `rgb(17, 17, 17)` (3×), `rgb(237, 233, 226)` (3×)
- **Text:** `rgb(0, 0, 0)` (357×), `rgb(255, 255, 255)` (165×), `rgb(17, 17, 17)` (61×), `rgb(244, 244, 245)` (34×), `rgb(26, 26, 26)` (32×)
- **Shadows (exact stacks):**
  - `rgba(0, 0, 0, 0.05) 0px 1px 3px 0px` (5×)
  - `rgba(0, 0, 0, 0.05) 10px 10px 0px 0px` (3×)
  - `rgba(0, 0, 0, 0.2) 0px 30px 60px 0px` (1×)
- **Borders:** `0px solid rgb(0, 0, 0)` (227×), `0px solid rgb(255, 255, 255)` (107×), `0px none rgb(17, 17, 17)` (37×), `0px solid rgb(229, 231, 235)` (35×)
- Static-analysis hex palette (from CSS text): `#0000` (60×), `rgb(fromredrgb)` (43×), `#fff` (42×), `#000` (35×), `#000000` (18×), `#ffffff` (10×)

### Geometry (medians across family)
- **Button:** radius median **6.0px** · common paddings `12px 0px` (13×), `8px` (10×), `8px 16px` (8×) · radius distribution `3.35544e+07px` (13×), `4px` (5×), `6px` (4×), `12px` (3×)
- **Card:** radius median **12.0px** · gaps `7.695px` (5×), `12px` (4×), `40px` (2×), `60px` (2×)

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 16px (86×); fontWeight: 400 (127×); padding: 0px (89×); borderRadius: 0px (132×); backgroundColor: rgba(0, 0, 0, 0) (137×); color: rgb(0, 0, 0) (66×)
- **card:** backgroundColor: rgba(0, 0, 0, 0) (104×); borderRadius: 0px (157×); border: 0px solid rgb(0, 0, 0) (49×); boxShadow: none (163×); padding: 0px (68×); gap: normal (162×)
- **input:** backgroundColor: rgba(0, 0, 0, 0) (25×); borderRadius: 0px (21×); border: 0px none rgb(16, 16, 16) (13×); padding: 0px (14×); fontSize: 13.3333px (13×); color: rgb(16, 16, 16) (13×)
- **nav:** display: flex (38×); padding: 0px (37×); gap: normal (60×); backgroundColor: rgba(0, 0, 0, 0) (60×)
- **label:** fontSize: 10px (92×); letterSpacing: normal (91×); textTransform: uppercase (200×); fontWeight: 400 (153×); opacity: 1 (221×); color: rgb(0, 0, 0) (63×)
- **h1:** fontSize: 20px (9×); fontWeight: 700 (20×); lineHeight: 28px (13×); letterSpacing: normal (16×); fontFamily: Inter (24×)

## Dimension 2 — Design Style (qualitative)
- **Genre:** swiss / institutional · **Mood:** precise, institutional, confident, stark
- **Visual metaphor:** a museum exhibition catalog
- **Essence:** Strict grid, heavy-weight grotesks, tiny uppercase metadata in corners, black-on-white, zero ornament, oversized display lines.
- **Use when:** research labs, agencies, documentation, biotech — rigor through restraint
- **Complexity:** moderate · **Ornamentation:** low · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 0 elements (rare) |
| gradients | 38 |
| canvas | 26 designs' elements |
| webgl | present |
| SVG | 199 elements |
| animations | 50 elements |
| transitions | 336 elements |
| sticky / fixed | 4 / 43 |
| grid / flex | 184 / 1072 |

**Keyframe names in the wild:** 
- `blink` (1 designs)
- `dataTick` (1 designs)
- `float1` (1 designs)
- `float2` (1 designs)
- `float3` (1 designs)
- `pulse-dim` (1 designs)
- `subtle-wiggle` (1 designs)
- `float` (1 designs)

**Hover signatures (which properties animate):**
- opacity (14×)
- background (8×)
- background-color (6×)
- border-color (4×)
- color (4×)

**Media queries (breakpoints):**
- `(max-width: 768px)` (9 designs)
- `(max-width: 900px)` (5 designs)
- `(max-width: 1024px)` (5 designs)
- `(max-width: 600px)` (1 designs)
- `(min-width: 768px)` (1 designs)

## Exemplars (bookmark-ranked, bundled)
- ★★★★ `b7aef3b0-1fff-403c-ac5f-38b3343e1f17.html` — **Explore Views  3** by bradleymwoolf · 1674 saves · native 1440×900 · DNA: `assets/dna/b7aef3b0-1fff-403c-ac5f-38b3343e1f17.json`
- ★★ `7fdcef02-c1ae-423b-925b-4b8acd5bbc78.html` — **Kounter Kulture Site 3** by jrobbins · 874 saves · native 1440×900 · DNA: `assets/dna/7fdcef02-c1ae-423b-925b-4b8acd5bbc78.json`
- ★ `1816f846-8b47-4555-8874-e59e11da7fa7.html` — **Explore Like This  4** by ben81628 · 501 saves · native 1280×960 · DNA: `assets/dna/1816f846-8b47-4555-8874-e59e11da7fa7.json`
- ★ `8bd1e533-45d4-41af-8499-c84b837508e4.html` — **Explore Like This  2** by Featured · 488 saves · native 400×867 · DNA: `assets/dna/8bd1e533-45d4-41af-8499-c84b837508e4.json`
- ★ `a5bd1cd1-03b8-4a77-80ad-e3df13f8c374.html` — **Explore More  1** by Featured · 463 saves · native 375×812 · DNA: `assets/dna/a5bd1cd1-03b8-4a77-80ad-e3df13f8c374.json`
- ★ `b24a2874-e4c9-4400-b847-65dd93f834c8.html` — **Explore More  5** by yxu1127 · 458 saves · native 1280×960 · DNA: `assets/dna/b24a2874-e4c9-4400-b847-65dd93f834c8.json`
- ★ `5a3bfcdc-faa9-4f9d-87d7-11f197c5d382.html` — **Explore More  2** by tylers · 423 saves · native 1280×960 · DNA: `assets/dna/5a3bfcdc-faa9-4f9d-87d7-11f197c5d382.json`
- ★ `ca57ebdb-5763-4119-9c7b-0770b4420a29.html` — **Explore More  5** by Featured · 420 saves · native 1280×960 · DNA: `assets/dna/ca57ebdb-5763-4119-9c7b-0770b4420a29.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/swiss-minimal.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Swiss Minimal</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300..800&family=Space+Mono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'Inter';
  --font-mono: 'Space Mono';
  --font-body: 'Inter';
  --bg: #fafaf7;
  --fg: #111111;
  --radius-btn: 6.0px;
  --radius-card: 12.0px;
  --gap: 7.695px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:16px }
h1 { font-family:var(--font-heading); font-size:360px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:12px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:12px 0px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
