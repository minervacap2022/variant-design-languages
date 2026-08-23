# Retro OS Desktop — Variant Design Language (v2, computed)

> 2 of 653 community designs · predominantly LIGHT (0 dark / 2 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 172.8px | hero statements, clamp() up to this |
| Heading 1 | 80px | section leads |
| Heading 2 | 24px | sub-sections |
| Body | 16px | paragraphs |
| Caption | 10px | micro-labels |
| Weights in use | 400 (35×), 700 (9×), 500 (2×) | |
| Line-heights | `normal` (28×), `25.2px` (6×), `12px` (4×), `68px` (2×) | |
| Letter-spacing | `normal` (37×), `1px` (6×), `-2px` (2×), `-0.5px` (1×) | |

**Font families (computed frequency):** VT323 (27×), RetroSerif (9×), RetroMono (5×), monospace (4×), serif (1×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 7× */ font: 16px/400/VT323/lhnormal/lsnormal
/* 5× */ font: 18px/400/VT323/lh25.2px/lsnormal
/* 4× */ font: 12.8px/700/RetroSerif/lhnormal/ls1px
/* 4× */ font: 16px/400/RetroMono/lhnormal/lsnormal
/* 4× */ font: 12px/400/monospace/lh12px/lsnormal
/* 3× */ font: 14px/400/VT323/lhnormal/lsnormal
```

### Color (from rendered elements)
- **Surfaces:** `rgb(255, 255, 255)` (6×), `rgb(94, 166, 229)` (2×), `rgb(15, 15, 15)` (1×), `rgb(70, 140, 207)` (1×), `rgb(229, 125, 37)` (1×)
- **Text:** `rgb(94, 166, 229)` (12×), `rgb(15, 15, 15)` (9×), `rgb(204, 204, 204)` (6×), `rgb(255, 255, 255)` (2×), `rgb(68, 68, 68)` (1×)
- **Shadows (exact stacks):**
  - `rgb(94, 166, 229) 2px 2px 0px 0px` (1×)
- **Borders:** `0px none rgb(15, 15, 15)` (9×), `0px none rgb(94, 166, 229)` (6×), `0px none rgb(204, 204, 204)` (5×), `1px solid rgb(255, 255, 255)` (4×)
- Static-analysis hex palette (from CSS text): `rgba(0,0,0,0.2)` (1×), `#fff` (1×), `#c4c0b3` (1×), `#333` (1×), `#e57d25` (1×), `#468ccf` (1×)

### Geometry (medians across family)
- **Button:** radius median **8.0px** · common paddings `0px 0px 2px` (4×), `16px 32px` (1×), `0px 12px` (1×) · radius distribution `8px` (1×)
- **Card:** radius median **Nonepx** · gaps `12px` (1×)

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 12px (4×); fontWeight: 400 (5×); padding: 0px 0px 2px (4×); borderRadius: 0px (5×); backgroundColor: rgb(255, 255, 255) (5×); color: rgb(94, 166, 229) (5×)
- **card:** —
- **input:** —
- **nav:** display: flex (3×); padding: 4px 8px (2×); gap: normal (2×); backgroundColor: rgb(94, 166, 229) (2×)
- **label:** fontSize: 10px (6×); letterSpacing: normal (6×); textTransform: none (6×); fontWeight: 400 (6×); opacity: 1 (6×); color: rgb(204, 204, 204) (6×)
- **h1:** —

## Dimension 2 — Design Style (qualitative)
- **Genre:** retro OS parody · **Mood:** nostalgic, ironic, windowed, beige-computing
- **Visual metaphor:** Windows 95 as an aesthetic
- **Essence:** Fake desktop metaphor: title-bar windows with close/min/max glyphs, beveled borders, dithered wallpaper, system fonts, menu bars and taskbars.
- **Use when:** portfolio stunts, indie apps with personality, Win95/System7 nostalgia campaigns
- **Complexity:** minimal · **Ornamentation:** moderate · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 0 elements (rare) |
| gradients | 9 |
| canvas | 1 designs' elements |
| webgl | present |
| SVG | 1 elements |
| animations | 23 elements |
| transitions | 30 elements |
| sticky / fixed | 0 / 3 |
| grid / flex | 4 / 34 |

**Keyframe names in the wild:** 
- `typeKey` (1 designs)
- `blink` (1 designs)

**Hover signatures (which properties animate):**
- background + color (4×)
- transform (1×)

**Media queries (breakpoints):**
- `(max-width: 1000px)` (1 designs)

## Exemplars (bookmark-ranked, bundled)
- ★★★★★ `e2257641-adf3-4f7c-8a1f-f18753a6e0f3.html` — **Fig Mint Computer 1** by bensouth · 2930 saves · native 1400×900 · DNA: `assets/dna/e2257641-adf3-4f7c-8a1f-f18753a6e0f3.json`
- ★ `35e3f1c1-f24e-4c20-abfc-5b3f633f33bc.html` — **Y2K Pixel Website 3** by xinyiyu1221 · 397 saves · native 1440×1024 · DNA: `assets/dna/35e3f1c1-f24e-4c20-abfc-5b3f633f33bc.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/retro-os.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Retro OS Desktop</title>
<link href="https://fonts.googleapis.com/css2?family=VT323:wght@300..800&family=RetroMono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'VT323';
  --font-mono: 'RetroMono';
  --font-body: 'VT323';
  --bg: #fafaf7;
  --fg: #111111;
  --radius-btn: 8.0px;
  --radius-card: 0px;
  --gap: 12px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:normal }
h1 { font-family:var(--font-heading); font-size:80px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:10px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:0px 0px 2px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
