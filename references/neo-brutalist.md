# Neo-Brutalist — Variant Design Language (v2, computed)

> 13 of 653 community designs · predominantly LIGHT (4 dark / 9 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 201.6px | hero statements, clamp() up to this |
| Heading 1 | 120px | section leads |
| Heading 2 | 88px | sub-sections |
| Body | 16px | paragraphs |
| Caption | 12px | micro-labels |
| Weights in use | 400 (275×), 700 (31×), 600 (23×), 500 (20×) | |
| Line-heights | `normal` (195×), `24px` (27×), `21.6px` (20×), `19.2px` (17×) | |
| Letter-spacing | `normal` (261×), `1px` (26×), `0.5px` (16×), `0.55px` (11×) | |

**Font families (computed frequency):** Inter (95×), Space Mono (79×), -apple-system (55×), JetBrains Mono (34×), Geist Mono (14×), Sora (14×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 24× */ font: 11px/400/Inter/lhnormal/lsnormal
/* 24× */ font: 11px/400/Space Mono/lhnormal/lsnormal
/* 24× */ font: 12px/400/Space Mono/lhnormal/lsnormal
/* 16× */ font: 14.4px/400/Inter/lh21.6px/lsnormal
/* 12× */ font: 12.8px/400/JetBrains Mono/lh19.2px/lsnormal
/* 11× */ font: 16px/500/-apple-system/lhnormal/lsnormal
```

### Color (from rendered elements)
- **Surfaces:** `rgb(224, 224, 224)` (6×), `rgb(13, 13, 13)` (5×), `rgb(242, 240, 230)` (4×), `rgb(174, 176, 139)` (4×), `rgb(26, 26, 26)` (3×), `rgb(204, 204, 204)` (2×)
- **Text:** `rgb(26, 26, 26)` (29×), `rgb(28, 28, 27)` (21×), `rgb(224, 224, 224)` (17×), `rgb(13, 13, 13)` (16×), `rgb(255, 255, 255)` (11×)
- **Shadows (exact stacks):**
  - `rgba(0, 0, 0, 0.05) 0px 10px 40px 0px` (6×)
  - `rgba(0, 0, 0, 0.1) 0px 20px 40px 0px` (1×)
  - `rgba(0, 212, 255, 0.4) 0px 0px 8px 0px` (1×)
- **Borders:** `0px solid rgb(229, 231, 235)` (37×), `0px none rgb(26, 26, 26)` (29×), `0px none rgb(13, 13, 13)` (13×), `0px none rgb(136, 136, 136)` (10×)
- Static-analysis hex palette (from CSS text): `#fff` (6×), `#1a1a1a` (4×), `#0000` (4×), `#e0e0e0` (3×), `rgba(0,0,0,0.1)` (2×), `#888888` (2×)

### Geometry (medians across family)
- **Button:** radius median **Nonepx** · common paddings `8px 10px` (6×), `8px 12px` (1×), `0px 32px` (1×) · radius distribution `50%` (4×)
- **Card:** radius median **20.0px** · gaps `12px` (2×), `24px` (2×), `20px` (1×), `40px` (1×)

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 13.3333px (9×); fontWeight: 400 (13×); padding: 0px (10×); borderRadius: 0px (15×); backgroundColor: rgba(0, 0, 0, 0) (14×); color: rgb(224, 224, 224) (6×)
- **card:** backgroundColor: rgba(0, 0, 0, 0) (18×); borderRadius: 0px (29×); border:  (10×); boxShadow: none (29×); padding: 0px (15×); gap: normal (34×)
- **input:** backgroundColor: rgba(0, 0, 0, 0) (2×); borderRadius: 0px (2×)
- **nav:** display: flex (15×); padding: 0px (18×); gap: normal (19×); backgroundColor: rgba(0, 0, 0, 0) (22×)
- **label:** fontSize: 10px (20×); letterSpacing: 1px (22×); textTransform: uppercase (43×); fontWeight: 400 (49×); opacity: 1 (49×); color: rgb(26, 26, 26) (11×)
- **h1:** fontWeight: 500 (2×)

## Dimension 2 — Design Style (qualitative)
- **Genre:** neo-brutalist / indie · **Mood:** playful-loud, sticker-y, high-contrast, cartoonish-bold
- **Visual metaphor:** a zine that learned CSS
- **Essence:** Thick 2–4px black borders, hard offset box-shadows (no blur), saturated flat color blocks, chunky cards, rotated stickers.
- **Use when:** indie tools, event sites, creative campaigns, youth brands
- **Complexity:** minimal · **Ornamentation:** low · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 1 elements (rare) |
| gradients | 12 |
| canvas | 5 designs' elements |
| webgl | present |
| SVG | 13 elements |
| animations | 16 elements |
| transitions | 96 elements |
| sticky / fixed | 2 / 7 |
| grid / flex | 34 / 192 |

**Keyframe names in the wild:** 
- `fadeIn` (2 designs)
- `drift` (2 designs)
- `pulse` (1 designs)
- `bounce` (1 designs)
- `swing` (1 designs)
- `stretch` (1 designs)
- `spin` (1 designs)
- `blink` (1 designs)

**Hover signatures (which properties animate):**
- color (4×)
- transform (3×)
- opacity (3×)
- background + color (3×)
- background (2×)

**Media queries (breakpoints):**
- `(min-width: 640px)` (2 designs)
- `(min-width: 1024px)` (2 designs)
- `(max-width: 900px)` (1 designs)
- `(max-width: 1024px)` (1 designs)
- `(min-height: 820px)` (1 designs)

## Exemplars (bookmark-ranked, bundled)
- ★★★★★ `8be2ac8c-4b18-4590-93e1-0ef3b3dc8724.html` — **Gallery Waitlist Site 1** by stanley · 1891 saves · native 1440×1024 · DNA: `assets/dna/8be2ac8c-4b18-4590-93e1-0ef3b3dc8724.json`
- ★★ `5cc69369-e7bb-4400-9a9f-c8eafd29e168.html` — **Paradigm Tax Intelligence 1** by Featured · 600 saves · native 1440×1024 · DNA: `assets/dna/5cc69369-e7bb-4400-9a9f-c8eafd29e168.json`
- ★ `d0441434-8955-48a9-b465-ed3a64cebc0e.html` — **Text Terrain Map 1** by Featured · 488 saves · native 1440×1024 · DNA: `assets/dna/d0441434-8955-48a9-b465-ed3a64cebc0e.json`
- ★ `317da643-28ea-4f01-a1b3-ca44a9eebe66.html` — **Explore Colors  1** by yilunarchi · 284 saves · native 400×867 · DNA: `assets/dna/317da643-28ea-4f01-a1b3-ca44a9eebe66.json`
- ★ `77871bf1-b648-462c-aa30-b62ee15bf95b.html` — **Explore More  1** by annieisaias · 234 saves · native 1280×960 · DNA: `assets/dna/77871bf1-b648-462c-aa30-b62ee15bf95b.json`
- ★ `795e01c6-ffd7-45ef-a994-9dec488ae740.html` — **Explore Layouts  2** by v051a48023986 · 224 saves · native 1280×360 · DNA: `assets/dna/795e01c6-ffd7-45ef-a994-9dec488ae740.json`
- ★ `62a21a87-fc57-4ee1-996b-3d2938d53dea.html` — **Explore More  1** by dominickchen · 205 saves · native 1280×960 · DNA: `assets/dna/62a21a87-fc57-4ee1-996b-3d2938d53dea.json`
- ★ `c476f7af-87b4-4f90-ad8f-8b1bc58c9dff.html` — **Explore More  6** by chewyyjiahui · 196 saves · native 1280×960 · DNA: `assets/dna/c476f7af-87b4-4f90-ad8f-8b1bc58c9dff.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/neo-brutalist.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Neo-Brutalist</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300..800&family=Space+Mono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'Inter';
  --font-mono: 'Space Mono';
  --font-body: 'Inter';
  --bg: #fafaf7;
  --fg: #111111;
  --radius-btn: 0px;
  --radius-card: 20.0px;
  --gap: 12px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:normal }
h1 { font-family:var(--font-heading); font-size:120px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:12px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:8px 10px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
