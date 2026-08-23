# Dark Instrument — Variant Design Language (v2, computed)

> 67 of 653 community designs · predominantly DARK (40 dark / 27 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 180px | hero statements, clamp() up to this |
| Heading 1 | 128px | section leads |
| Heading 2 | 80px | sub-sections |
| Body | 14px | paragraphs |
| Caption | 12px | micro-labels |
| Weights in use | 400 (2026×), 500 (207×), 700 (132×), 600 (58×) | |
| Line-heights | `normal` (1396×), `16px` (174×), `12px` (169×), `20px` (150×) | |
| Letter-spacing | `normal` (1613×), `1.5px` (384×), `0.5px` (87×), `0.8px` (70×) | |

**Font families (computed frequency):** JetBrains Mono (873×), Inter (323×), Helvetica Neue (294×), Courier New (259×), Roboto Mono (165×), -apple-system (101×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 381× */ font: 10px/400/JetBrains Mono/lhnormal/ls1.5px
/* 378× */ font: 14px/400/JetBrains Mono/lhnormal/lsnormal
/* 160× */ font: 10px/400/Courier New/lh12px/lsnormal
/* 120× */ font: 12px/400/Helvetica Neue/lhnormal/lsnormal
/* 65× */ font: 12px/400/Roboto Mono/lh16px/lsnormal
/* 60× */ font: 12px/500/Helvetica Neue/lhnormal/lsnormal
```

### Color (from rendered elements)
- **Surfaces:** `rgb(255, 255, 255)` (25×), `rgb(0, 0, 0)` (11×), `rgb(245, 245, 240)` (10×), `rgba(0, 0, 0, 0.6)` (6×), `rgb(240, 240, 242)` (6×), `rgb(26, 26, 26)` (6×)
- **Text:** `rgb(255, 255, 255)` (177×), `rgb(0, 0, 0)` (126×), `rgb(51, 51, 51)` (17×), `rgb(160, 160, 184)` (15×), `rgb(136, 136, 136)` (14×)
- **Shadows (exact stacks):**
  - `rgb(194, 194, 196) 0px 3px 0px 0px, rgba(0, 0, 0, 0.15) 0px 4px 4px 0px` (6×)
  - `rgba(0, 0, 0, 0.04) 0px 4px 20px 0px` (6×)
  - `rgb(255, 255, 255) 0px 1px 0px 0px inset, rgba(255, 255, 255, 0.4) 1px 0px 0px 0px inset, rgba(0, 0, 0, 0.02) -1px 0px 0px 0px inset, rgba(0, 0, 0, 0.05) 0px 1px 0px 0px, rgb(224, 224, 224) 0px 3px 0px 0px, rgba(0, 0, 0, 0.04) 0px 4px 6px 0px` (4×)
- **Borders:** `0px solid rgb(255, 255, 255)` (110×), `0px solid rgb(229, 231, 235)` (96×), `0px none rgb(255, 255, 255)` (37×), `0px solid rgb(0, 0, 0)` (28×)
- Static-analysis hex palette (from CSS text): `#0000` (33×), `#fff` (28×), `#000` (23×), `#ffffff` (18×), `#000000` (12×), `rgb(fromredrgb)` (9×)

### Geometry (medians across family)
- **Button:** radius median **8.0px** · common paddings `8px` (14×), `1px 6px` (9×), `4px` (7×) · radius distribution `6px` (13×), `3.35544e+07px` (13×), `50%` (10×), `8px` (8×)
- **Card:** radius median **16.0px** · gaps `32px` (3×), `48px` (2×), `12px` (2×), `8px` (2×)

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 16px (66×); fontWeight: 400 (129×); padding: 0px (71×); borderRadius: 0px (73×); backgroundColor: rgba(0, 0, 0, 0) (85×); color: rgb(255, 255, 255) (54×)
- **card:** backgroundColor: rgba(0, 0, 0, 0) (34×); borderRadius: 0px (56×); border: 0px solid rgb(255, 255, 255) (17×); boxShadow: none (79×); padding: 0px (27×); gap: normal (87×)
- **input:** borderRadius: 0px (2×); fontSize: 14px (2×)
- **nav:** display: flex (33×); padding: 0px (42×); gap: normal (48×); backgroundColor: rgba(0, 0, 0, 0) (48×)
- **label:** fontSize: 10px (81×); letterSpacing: normal (74×); textTransform: uppercase (147×); fontWeight: 400 (147×); opacity: 1 (176×); color: rgb(255, 255, 255) (31×)
- **h1:** fontSize: 20px (6×); fontWeight: 400 (8×); lineHeight: 28px (6×); letterSpacing: normal (7×); fontFamily: Inter (8×)

## Dimension 2 — Design Style (qualitative)
- **Genre:** pro hardware / instrument · **Mood:** technical, focused, tactile, pro-tool
- **Visual metaphor:** a studio rack unit or mission control
- **Essence:** True-black panels with fine 1px strokes, mono numerals, LED-dot accents, dial/slider/tick geometries, status text in tracked mono caps.
- **Use when:** audio gear, dev tools, monitoring dashboards, hardware companions, mission-control UIs
- **Complexity:** moderate · **Ornamentation:** low · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 391 elements (core signature) |
| gradients | 96 |
| canvas | 23 designs' elements |
| webgl | present |
| SVG | 189 elements |
| animations | 60 elements |
| transitions | 1760 elements |
| sticky / fixed | 7 / 16 |
| grid / flex | 165 / 1784 |

**Keyframe names in the wild:** 
- `blink` (4 designs)
- `pulse` (4 designs)
- `breathe` (3 designs)
- `spin` (2 designs)
- `scan` (2 designs)
- `scanline` (1 designs)
- `pulse-ring` (1 designs)
- `flicker-anim` (1 designs)

**Hover signatures (which properties animate):**
- opacity (11×)
- background (7×)
- background-color (6×)
- --tw-bg-opacity + background-color (5×)
- transform (5×)

**Media queries (breakpoints):**
- `(min-width: 640px)` (5 designs)
- `(min-width: 768px)` (5 designs)
- `(min-width: 1024px)` (3 designs)
- `(min-width: 1280px)` (3 designs)
- `(min-width: 1536px)` (3 designs)

## Exemplars (bookmark-ranked, bundled)
- ★★★★★ `5b8f8cac-8460-4ef2-8e03-410878ceae26.html` — **Voice Recording Widget 1** by Featured · 2121 saves · native 320×240 · DNA: `assets/dna/5b8f8cac-8460-4ef2-8e03-410878ceae26.json`
- ★★★★ `860fb4ca-0d18-438a-ad64-3817b3f9aa50.html` — **Explore Colors  6** by tylers · 1518 saves · native 800×380 · DNA: `assets/dna/860fb4ca-0d18-438a-ad64-3817b3f9aa50.json`
- ★★★ `6e4d8b57-9bd8-4909-ab8e-b2a74eb77daa.html` — **DMX Controller Interface 1** by Featured · 1208 saves · native 1200×800 · DNA: `assets/dna/6e4d8b57-9bd8-4909-ab8e-b2a74eb77daa.json`
- ★★ `06a239a2-3c6b-42cd-90e5-93b090c3d9ef.html` — **Weather Dashboard Design 2** by Featured · 871 saves · native 1440×900 · DNA: `assets/dna/06a239a2-3c6b-42cd-90e5-93b090c3d9ef.json`
- ★★ `6999738c-1ff9-4fc1-9884-19adf6ca4e2e.html` — **Surprise Design Concepts 4** by Featured · 845 saves · native 320×320 · DNA: `assets/dna/6999738c-1ff9-4fc1-9884-19adf6ca4e2e.json`
- ★★ `c9fd9a8e-80d8-4faa-a129-b1aaace04d1a.html` — **Explore Colors  5** by Featured · 660 saves · native 1280×960 · DNA: `assets/dna/c9fd9a8e-80d8-4faa-a129-b1aaace04d1a.json`
- ★ `1428b9b7-d5a4-4898-b970-4dea44a6544d.html` — **Text Ring Globe 1** by Featured · 510 saves · native 800×800 · DNA: `assets/dna/1428b9b7-d5a4-4898-b970-4dea44a6544d.json`
- ★ `1a19d188-7745-4fe9-ac88-63001166f2de.html` — **Surprising Digital Experience 3** by Featured · 497 saves · native 400×300 · DNA: `assets/dna/1a19d188-7745-4fe9-ac88-63001166f2de.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/dark-instrument.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Dark Instrument</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300..800&family=JetBrains+Mono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'Inter';
  --font-mono: 'JetBrains Mono';
  --font-body: 'JetBrains Mono';
  --bg: #fafaf7;
  --fg: #111111;
  --radius-btn: 8.0px;
  --radius-card: 16.0px;
  --gap: 32px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:normal }
h1 { font-family:var(--font-heading); font-size:128px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:12px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:8px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
