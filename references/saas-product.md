# Modern SaaS Product — Variant Design Language (v2, computed)

> 123 of 653 community designs · predominantly LIGHT (34 dark / 89 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 345.6px | hero statements, clamp() up to this |
| Heading 1 | 259.2px | section leads |
| Heading 2 | 140px | sub-sections |
| Body | 16px | paragraphs |
| Caption | 12px | micro-labels |
| Weights in use | 400 (1973×), 500 (495×), 700 (304×), 600 (282×) | |
| Line-heights | `normal` (1402×), `16.8px` (190×), `16px` (177×), `43.2px` (143×) | |
| Letter-spacing | `normal` (2064×), `1px` (123×), `0.5px` (109×), `0.6px` (76×) | |

**Font families (computed frequency):** Inter (905×), Space Mono (454×), -apple-system (373×), JetBrains Mono (344×), Helvetica Neue (327×), SF Mono (81×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 143× */ font: 24px/300/Helvetica Neue/lh43.2px/lsnormal
/* 70× */ font: 12px/400/Inter/lhnormal/lsnormal
/* 63× */ font: 12px/400/SF Mono/lh16.8px/lsnormal
/* 59× */ font: 12px/500/-apple-system/lh16.8px/lsnormal
/* 46× */ font: 10px/400/JetBrains Mono/lhnormal/lsnormal
/* 42× */ font: 12px/400/Orbitron/lhnormal/ls2px
```

### Color (from rendered elements)
- **Surfaces:** `rgb(255, 255, 255)` (68×), `rgb(0, 0, 0)` (12×), `rgb(17, 17, 17)` (10×), `rgba(255, 255, 255, 0.03)` (8×), `rgb(183, 144, 109)` (6×), `rgb(247, 247, 247)` (5×)
- **Text:** `rgb(0, 0, 0)` (247×), `rgb(255, 255, 255)` (211×), `rgb(17, 17, 17)` (148×), `rgb(26, 26, 26)` (58×), `rgb(102, 102, 102)` (43×)
- **Shadows (exact stacks):**
  - `rgba(13, 15, 16, 0.18) 0px 0px 0px 1px inset` (5×)
  - `rgba(0, 0, 0, 0.05) 0px 2px 10px 0px` (5×)
  - `rgba(0, 0, 0, 0.05) 0px 2px 4px 0px` (5×)
- **Borders:** `0px none rgb(255, 255, 255)` (144×), `0px none rgb(17, 17, 17)` (115×), `0px solid rgb(0, 0, 0)` (98×), `0px solid rgb(229, 231, 235)` (91×)
- Static-analysis hex palette (from CSS text): `#ffffff` (39×), `#fff` (29×), `#0000` (27×), `#000` (20×), `rgba(0,0,0,0.1)` (18×), `#000000` (15×)

### Geometry (medians across family)
- **Button:** radius median **40.0px** · common paddings `8px 16px` (10×), `0px 4px` (9×), `16px 32px` (8×) · radius distribution `50%` (36×), `999px` (13×), `100px` (12×), `3px` (7×)
- **Card:** radius median **24.0px** · gaps `16px` (33×), `8px` (17×), `4px` (14×), `32px` (10×)

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 16px (60×); fontWeight: 400 (148×); padding: 0px (112×); borderRadius: 0px (101×); backgroundColor: rgba(0, 0, 0, 0) (121×); color: rgb(0, 0, 0) (60×)
- **card:** backgroundColor: rgba(0, 0, 0, 0) (119×); borderRadius: 0px (134×); border:  (49×); boxShadow: none (204×); padding: 0px (71×); gap: normal (197×)
- **input:** backgroundColor: rgba(0, 0, 0, 0) (22×); borderRadius: 0px (25×); border: 0px none rgb(16, 16, 16) (10×); padding: 0px (15×); fontSize: 13.3333px (10×); color: rgb(16, 16, 16) (10×)
- **nav:** display: flex (167×); padding: 0px (161×); gap: normal (190×); backgroundColor: rgba(0, 0, 0, 0) (196×)
- **label:** fontSize: 10px (169×); letterSpacing: normal (148×); textTransform: uppercase (405×); fontWeight: 400 (324×); opacity: 1 (457×); color: rgb(0, 0, 0) (51×)
- **h1:** fontSize: 24px (11×); fontWeight: 700 (28×); lineHeight: normal (11×); letterSpacing: normal (9×); fontFamily: Inter (12×)

## Dimension 2 — Design Style (qualitative)
- **Genre:** corporate SaaS · **Mood:** clean, trustworthy, product-forward, calm
- **Visual metaphor:** a polished product site you'd ship on Monday
- **Essence:** Inter-led type system, soft neutral surfaces, restrained single-accent color, roomy section padding, subtle borders instead of heavy shadows.
- **Use when:** startup landing pages, dashboards, feature sections, pricing pages, developer tools
- **Complexity:** moderate · **Ornamentation:** low · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 33 elements (rare) |
| gradients | 183 |
| canvas | 36 designs' elements |
| webgl | present |
| SVG | 386 elements |
| animations | 305 elements |
| transitions | 1507 elements |
| sticky / fixed | 20 / 72 |
| grid / flex | 246 / 2164 |

**Keyframe names in the wild:** 
- `pulse` (17 designs)
- `fadeIn` (7 designs)
- `spin` (7 designs)
- `float` (6 designs)
- `rotate` (3 designs)
- `blink` (3 designs)
- `breathe` (3 designs)
- `scan` (2 designs)

**Hover signatures (which properties animate):**
- transform (16×)
- background + color (15×)
- opacity (14×)
- background (9×)
- background-color + color (8×)

**Media queries (breakpoints):**
- `(max-width: 1024px)` (13 designs)
- `(max-width: 768px)` (9 designs)
- `(max-width: 900px)` (8 designs)
- `(min-width: 1024px)` (5 designs)
- `(min-width: 768px)` (5 designs)

## Exemplars (bookmark-ranked, bundled)
- ★★★ `089a295b-1493-4243-aae6-cd4b94fa3c69.html` — **Growth Agency Site 1** by avirallakhanpau · 1387 saves · native 1440×900 · DNA: `assets/dna/089a295b-1493-4243-aae6-cd4b94fa3c69.json`
- ★★★ `31a096a3-b00f-4e3b-9710-c163be6d708e.html` — **Modern Linux TUI 2** by guppythedeadcat · 1100 saves · native 1440×900 · DNA: `assets/dna/31a096a3-b00f-4e3b-9710-c163be6d708e.json`
- ★★ `02c8f076-9d20-402e-a369-d9fb6833eb86.html` — **Explore More  6** by Featured · 883 saves · native 1280×960 · DNA: `assets/dna/02c8f076-9d20-402e-a369-d9fb6833eb86.json`
- ★★ `5452b405-fd42-4d01-9507-a19bf36095ed.html` — **Explore Like This  3** by Featured · 873 saves · native 1440×1024 · DNA: `assets/dna/5452b405-fd42-4d01-9507-a19bf36095ed.json`
- ★★ `409fc523-7021-4101-bb56-1bfd1993c56e.html` — **Explore More  4** by Featured · 805 saves · native 1440×1024 · DNA: `assets/dna/409fc523-7021-4101-bb56-1bfd1993c56e.json`
- ★★ `4d9e33e6-8859-4e0d-800a-adf3a9dda9a5.html` — **Weaverine Card Design 1** by bensouth · 655 saves · native 1440×1200 · DNA: `assets/dna/4d9e33e6-8859-4e0d-800a-adf3a9dda9a5.json`
- ★★ `7146e5c7-d786-4cdb-9129-9757d15b8f7f.html` — **Shell Foundation Presentation 6** by toluodusanya · 600 saves · native 1280×720 · DNA: `assets/dna/7146e5c7-d786-4cdb-9129-9757d15b8f7f.json`
- ★ `7f37a89a-2194-465b-adfa-33c82d8cd88f.html` — **Explore More  6** by jesthanpham · 577 saves · native 1280×960 · DNA: `assets/dna/7f37a89a-2194-465b-adfa-33c82d8cd88f.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/saas-product.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Modern SaaS Product</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300..800&family=Space+Mono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'Inter';
  --font-mono: 'Space Mono';
  --font-body: 'Inter';
  --bg: #fafaf7;
  --fg: #111111;
  --radius-btn: 40.0px;
  --radius-card: 24.0px;
  --gap: 16px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:normal }
h1 { font-family:var(--font-heading); font-size:259.2px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:12px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:8px 16px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
