# Glassmorphism Sci-Fi — Variant Design Language (v2, computed)

> 101 of 653 community designs · predominantly LIGHT (32 dark / 69 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 216px | hero statements, clamp() up to this |
| Heading 1 | 160px | section leads |
| Heading 2 | 115.2px | sub-sections |
| Body | 16px | paragraphs |
| Caption | 12px | micro-labels |
| Weights in use | 400 (1441×), 500 (419×), 700 (309×), 600 (265×) | |
| Line-heights | `normal` (1421×), `16px` (116×), `18px` (97×), `24px` (61×) | |
| Letter-spacing | `normal` (1602×), `0.5px` (102×), `1px` (75×), `1.2px` (56×) | |

**Font families (computed frequency):** Inter (771×), JetBrains Mono (528×), Helvetica Neue (154×), -apple-system (143×), Cormorant Garamond (93×), Geist Mono (91×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 59× */ font: 11.52px/400/Geist Mono/lh21.888px/lsnormal
/* 44× */ font: 11px/700/Helvetica Neue/lhnormal/lsnormal
/* 39× */ font: 9px/400/JetBrains Mono/lhnormal/lsnormal
/* 36× */ font: 8px/700/Inter/lhnormal/lsnormal
/* 33× */ font: 12px/400/JetBrains Mono/lh18px/lsnormal
/* 32× */ font: 16px/400/Inter/lhnormal/lsnormal
```

### Color (from rendered elements)
- **Surfaces:** `rgb(255, 255, 255)` (60×), `rgba(255, 255, 255, 0.03)` (18×), `rgba(255, 255, 255, 0.02)` (14×), `rgba(255, 255, 255, 0.7)` (13×), `rgba(255, 255, 255, 0.1)` (9×), `rgb(17, 17, 17)` (9×)
- **Text:** `rgb(255, 255, 255)` (285×), `rgb(0, 0, 0)` (56×), `rgb(17, 17, 17)` (40×), `rgb(28, 28, 28)` (36×), `rgb(240, 240, 242)` (27×)
- **Shadows (exact stacks):**
  - `rgba(0, 0, 0, 0.02) 0px 1px 2px 0px` (8×)
  - `rgba(0, 0, 0, 0.06) 0px 12px 24px -8px, rgba(0, 0, 0, 0.04) 0px 4px 8px -4px` (8×)
  - `rgba(0, 0, 0, 0.02) 0px 12px 40px 0px, rgba(0, 0, 0, 0.01) 0px 2px 8px 0px` (6×)
- **Borders:** `0px none rgb(255, 255, 255)` (152×), `0px solid rgb(229, 231, 235)` (95×), `0px solid rgb(255, 255, 255)` (67×), `0px none rgb(28, 28, 28)` (34×)
- Static-analysis hex palette (from CSS text): `#ffffff` (42×), `#fff` (32×), `#0000` (22×), `rgba(255,255,255,0.1)` (19×), `#000000` (15×), `#000` (15×)

### Geometry (medians across family)
- **Button:** radius median **24.0px** · common paddings `4px 12px` (8×), `8px 16px` (7×), `8px 20px` (7×) · radius distribution `50%` (27×), `999px` (15×), `100px` (10×), `8px` (10×)
- **Card:** radius median **22.0px** · gaps `12px` (29×), `16px` (16×), `8px` (15×), `4px` (12×)

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 16px (41×); fontWeight: 400 (111×); padding: 0px (79×); borderRadius: 0px (66×); backgroundColor: rgba(0, 0, 0, 0) (84×); color: rgb(255, 255, 255) (43×)
- **card:** backgroundColor: rgba(0, 0, 0, 0) (118×); borderRadius: 0px (126×); border:  (37×); boxShadow: none (185×); padding: 0px (100×); gap: normal (204×)
- **input:** backgroundColor: rgba(0, 0, 0, 0) (33×); borderRadius: 0px (30×); border:  (9×); padding: 0px (15×); fontSize: 17.6px (5×); color: rgb(255, 255, 255) (11×)
- **nav:** display: flex (139×); padding: 0px (120×); gap: normal (115×); backgroundColor: rgba(0, 0, 0, 0) (144×)
- **label:** fontSize: 10px (150×); letterSpacing: normal (95×); textTransform: uppercase (294×); fontWeight: 400 (270×); opacity: 1 (370×); color: rgb(255, 255, 255) (39×)
- **h1:** fontSize: 40px (9×); fontWeight: 400 (27×); lineHeight: normal (8×); letterSpacing: normal (7×); fontFamily: Cormorant Garamond (9×)

## Dimension 2 — Design Style (qualitative)
- **Genre:** premium tech / sci-fi · **Mood:** futuristic, cinematic, luminous, premium-tech
- **Visual metaphor:** a spaceship cockpit at night
- **Essence:** Near-black canvases with aurora gradient light, frosted translucent panels (backdrop-filter blur over white-alpha fills), glowing pill CTAs, mono HUD microcopy.
- **Use when:** auth flows, AI products, crypto/fintech heroes, media experiences
- **Complexity:** rich · **Ornamentation:** moderate · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 250 elements (core signature) |
| gradients | 345 |
| canvas | 46 designs' elements |
| webgl | present |
| SVG | 613 elements |
| animations | 398 elements |
| transitions | 1072 elements |
| sticky / fixed | 10 / 68 |
| grid / flex | 132 / 1941 |

**Keyframe names in the wild:** 
- `pulse` (10 designs)
- `float` (8 designs)
- `fadeIn` (7 designs)
- `blink` (5 designs)
- `pulse-glow` (3 designs)
- `twinkle` (2 designs)
- `slideDown` (2 designs)
- `fadeInSlow` (2 designs)

**Hover signatures (which properties animate):**
- color (25×)
- background (19×)
- transform (14×)
- opacity (9×)
- background + color (9×)

**Media queries (breakpoints):**
- `(max-width: 1024px)` (12 designs)
- `(max-width: 768px)` (9 designs)
- `(min-width: 768px)` (6 designs)
- `(max-width: 900px)` (5 designs)
- `(min-width: 1024px)` (3 designs)

## Exemplars (bookmark-ranked, bundled)
- ★★★★★ `a458a4c5-3ad5-409d-a270-cb796dbf7def.html` — **Sci-Fi SSO Login 3** by shukaizhang · 2444 saves · native 1440×900 · DNA: `assets/dna/a458a4c5-3ad5-409d-a270-cb796dbf7def.json`
- ★★★★ `493b8dab-e5be-4bae-96d7-688ee3fd5c2a.html` — **Mosaic Redesigned Landing 1** by brianjyip · 1543 saves · native 1440×960 · DNA: `assets/dna/493b8dab-e5be-4bae-96d7-688ee3fd5c2a.json`
- ★★★★ `2de24e8b-bd33-4791-9522-83a6ee49319c.html` — **Explore Styles  1** by tylers · 1486 saves · native 1280×960 · DNA: `assets/dna/2de24e8b-bd33-4791-9522-83a6ee49319c.json`
- ★★★ `25f7a8b4-0e90-4e31-a59a-15e3693b630c.html` — **Explore More  1** by romanxrp · 1384 saves · native 1280×960 · DNA: `assets/dna/25f7a8b4-0e90-4e31-a59a-15e3693b630c.json`
- ★★★ `0d712e2a-ff0c-481e-9232-544e328f3425.html` — **Explore Colors  3** by nicholastrajeco · 1138 saves · native 1280×960 · DNA: `assets/dna/0d712e2a-ff0c-481e-9232-544e328f3425.json`
- ★★★ `3f723a0b-fc16-4cf9-9ed3-b2baa32b0b2a.html` — **Symbolon Branding Site 3** by reficulgr · 1135 saves · native 1440×960 · DNA: `assets/dna/3f723a0b-fc16-4cf9-9ed3-b2baa32b0b2a.json`
- ★★ `a2472453-b40d-466d-8af0-fe1013501297.html` — **Nodum Hero Section 5** by romanxrp · 978 saves · native 1440×900 · DNA: `assets/dna/a2472453-b40d-466d-8af0-fe1013501297.json`
- ★★ `9d87eced-9387-4a1b-b219-3c10db12e295.html` — **Generative Music Organism 6** by vanyatantsyura · 642 saves · native 1440×1024 · DNA: `assets/dna/9d87eced-9387-4a1b-b219-3c10db12e295.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/glassmorphism.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Glassmorphism Sci-Fi</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300..800&family=JetBrains+Mono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'Inter';
  --font-mono: 'JetBrains Mono';
  --font-body: 'Inter';
  --bg: #050505;
  --fg: #f5f5f0;
  --radius-btn: 24.0px;
  --radius-card: 22.0px;
  --gap: 12px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:normal }
h1 { font-family:var(--font-heading); font-size:160px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:12px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:4px 12px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
