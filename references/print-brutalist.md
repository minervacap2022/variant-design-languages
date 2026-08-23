# Print Brutalist — Variant Design Language (v2, computed)

> 38 of 653 community designs · predominantly LIGHT (7 dark / 31 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 400px | hero statements, clamp() up to this |
| Heading 1 | 288px | section leads |
| Heading 2 | 120px | sub-sections |
| Body | 16px | paragraphs |
| Caption | 12px | micro-labels |
| Weights in use | 400 (599×), 700 (167×), 600 (51×), 300 (40×) | |
| Line-heights | `normal` (269×), `16px` (133×), `20px` (83×), `24px` (52×) | |
| Letter-spacing | `normal` (685×), `-0.64px` (47×), `1px` (22×), `0.68px` (18×) | |

**Font families (computed frequency):** Inter (144×), Space Mono (113×), Courier New (79×), Libre Baskerville (70×), -apple-system (57×), Segoe UI (54×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 39× */ font: 11px/400/Segoe UI/lhnormal/lsnormal
/* 30× */ font: 16px/700/Inter/lh17.6px/ls-0.64px
/* 25× */ font: 12px/400/IBM Plex Mono/lh16px/lsnormal
/* 21× */ font: 14px/400/-apple-system/lh20px/lsnormal
/* 21× */ font: 12px/400/system-ui/lh16px/lsnormal
/* 18× */ font: 12px/400/Libre Baskerville/lh16px/lsnormal
```

### Color (from rendered elements)
- **Surfaces:** `rgb(255, 255, 255)` (10×), `rgb(28, 28, 28)` (6×), `rgb(68, 68, 68)` (5×), `rgb(0, 0, 0)` (5×), `rgb(163, 164, 137)` (4×), `rgb(230, 232, 230)` (3×)
- **Text:** `rgb(0, 0, 0)` (120×), `rgb(255, 255, 255)` (46×), `rgb(17, 17, 17)` (39×), `rgb(10, 10, 10)` (30×), `rgb(26, 26, 26)` (20×)
- **Shadows (exact stacks):**
  - `rgba(0, 0, 0, 0.3) 0px 4px 6px 0px` (6×)
  - `rgba(0, 0, 0, 0.08) 0px 1px 3px 0px` (3×)
  - `rgba(0, 0, 0, 0.1) 0px 0px 40px 0px inset, rgba(78, 59, 44, 0.3) 0px 0px 10px 0px inset, rgba(0, 0, 0, 0.5) 0px 20px 50px 0px` (2×)
- **Borders:** `0px solid rgb(0, 0, 0)` (78×), `0px solid rgb(255, 255, 255)` (30×), `0px none rgb(17, 17, 17)` (28×), `0px none rgb(10, 10, 10)` (24×)
- Static-analysis hex palette (from CSS text): `#0000` (20×), `#000` (17×), `#fff` (15×), `#000000` (8×), `rgb(fromredrgb)` (8×), `#ffffff` (7×)

### Geometry (medians across family)
- **Button:** radius median **6.0px** · common paddings `4px 8px` (6×), `1px 6px` (6×), `16px` (4×) · radius distribution `3.35544e+07px` (14×), `2px` (6×), `6px` (6×), `50px` (1×)
- **Card:** radius median **8.0px** · gaps `16px` (7×), `32px` (3×), `10px` (3×), `48px` (1×)

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 16px (21×); fontWeight: 400 (41×); padding: 0px (26×); borderRadius: 0px (25×); backgroundColor: rgba(0, 0, 0, 0) (28×); color: rgb(255, 255, 255) (15×)
- **card:** backgroundColor: rgba(0, 0, 0, 0) (48×); borderRadius: 0px (57×); border:  (19×); boxShadow: none (60×); padding: 0px (23×); gap: normal (58×)
- **input:** backgroundColor: rgb(28, 28, 28) (6×); borderRadius: 0px (8×); border: 1px solid rgb(26, 26, 26) (3×); padding: 3px 4px (4×); fontSize: 11px (6×); color: rgb(238, 238, 238) (5×)
- **nav:** display: block (19×); padding: 0px (25×); gap: normal (30×); backgroundColor: rgba(0, 0, 0, 0) (32×)
- **label:** fontSize: 12px (36×); letterSpacing: normal (39×); textTransform: uppercase (88×); fontWeight: 400 (77×); opacity: 1 (98×); color: rgb(10, 10, 10) (18×)
- **h1:** fontSize: 18px (3×); fontWeight: 400 (10×); lineHeight: 36px (4×); letterSpacing: normal (12×); fontFamily: Libre Baskerville (3×)

## Dimension 2 — Design Style (qualitative)
- **Genre:** brutalist / art book · **Mood:** raw, typographic, confrontational, authored
- **Visual metaphor:** a risograph art catalog
- **Essence:** Serif/mono collisions, visible-or-absent grids, hard 0px corners, oversized type colliding with images, print-like rules, minimal color.
- **Use when:** cultural institutions, fashion editorials, music, portfolios that must feel unfiltered
- **Complexity:** moderate · **Ornamentation:** low · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 3 elements (rare) |
| gradients | 28 |
| canvas | 7 designs' elements |
| webgl | present |
| SVG | 83 elements |
| animations | 15 elements |
| transitions | 132 elements |
| sticky / fixed | 3 / 12 |
| grid / flex | 74 / 536 |

**Keyframe names in the wild:** 
- `marquee` (3 designs)
- `pulse` (2 designs)
- `blink` (2 designs)
- `rotate` (1 designs)
- `blinker` (1 designs)
- `float` (1 designs)
- `springUp` (1 designs)
- `drawRoute` (1 designs)

**Hover signatures (which properties animate):**
- background-color (8×)
- transform (4×)
- background (2×)
- background + color (2×)
- background-color + color (2×)

**Media queries (breakpoints):**
- `(max-width: 900px)` (3 designs)
- `(max-width: 1024px)` (3 designs)
- `(max-width: 768px)` (2 designs)
- `(max-width: 600px)` (1 designs)
- `(max-width: 1000px)` (1 designs)

## Exemplars (bookmark-ranked, bundled)
- ★ `c5354864-0926-45d8-af78-6bdf007dab4e.html` — **Tech Brutalist 404 3** by shaughv · 501 saves · native 1024×768 · DNA: `assets/dna/c5354864-0926-45d8-af78-6bdf007dab4e.json`
- ★ `5419d0a0-9361-40ac-b07a-4edfeff68f8d.html` — **Brutalist Landing Page 2** by haozilonglong · 383 saves · native 1440×1024 · DNA: `assets/dna/5419d0a0-9361-40ac-b07a-4edfeff68f8d.json`
- ★ `0dd42dfb-a7de-4ebb-b394-5c6b645a81f8.html` — **Explore More  6** by katezheng58 · 344 saves · native 400×867 · DNA: `assets/dna/0dd42dfb-a7de-4ebb-b394-5c6b645a81f8.json`
- ★ `82f46b05-e69b-4329-8dea-ab8fc7b1a904.html` — **ParkLog Map App 5** by nmz89825 · 314 saves · native 393×852 · DNA: `assets/dna/82f46b05-e69b-4329-8dea-ab8fc7b1a904.json`
- ★ `a1636d3a-5ae9-41dc-acc6-7d4d2f9e670c.html` — **Explore Views  4** by 790601407 · 278 saves · native 1400×900 · DNA: `assets/dna/a1636d3a-5ae9-41dc-acc6-7d4d2f9e670c.json`
- ★ `1ede625b-28fd-467f-a421-763aed352ca3.html` — **Kiwi Coder Site 6** by kyuhee0622 · 275 saves · native 1440×960 · DNA: `assets/dna/1ede625b-28fd-467f-a421-763aed352ca3.json`
- ★ `38bde9ae-172d-4c4d-8deb-cf10e4cfc281.html` — **Explore General  6** by nguyentthanhtam · 262 saves · native 1280×960 · DNA: `assets/dna/38bde9ae-172d-4c4d-8deb-cf10e4cfc281.json`
- ★ `b1f10910-4e57-4821-a94f-f0cd1e21a054.html` — **Asia Network Map 5** by yjshin122 · 242 saves · native 1440×900 · DNA: `assets/dna/b1f10910-4e57-4821-a94f-f0cd1e21a054.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/print-brutalist.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Print Brutalist</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300..800&family=Space+Mono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'Inter';
  --font-mono: 'Space Mono';
  --font-body: 'Inter';
  --bg: #fafaf7;
  --fg: #111111;
  --radius-btn: 6.0px;
  --radius-card: 8.0px;
  --gap: 16px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:normal }
h1 { font-family:var(--font-heading); font-size:288px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:12px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:4px 8px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
