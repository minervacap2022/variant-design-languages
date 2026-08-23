# Editorial Serif — Variant Design Language (v2, computed)

> 132 of 653 community designs · predominantly LIGHT (33 dark / 99 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 259.2px | hero statements, clamp() up to this |
| Heading 1 | 192px | section leads |
| Heading 2 | 128px | sub-sections |
| Body | 16px | paragraphs |
| Caption | 12px | micro-labels |
| Weights in use | 400 (2350×), 700 (389×), 500 (294×), 600 (131×) | |
| Line-heights | `normal` (1087×), `20px` (198×), `16px` (182×), `10.8px` (169×) | |
| Letter-spacing | `normal` (1985×), `0.55px` (85×), `1.2px` (82×), `0.5px` (79×) | |

**Font families (computed frequency):** Inter (894×), ui-monospace (291×), Cormorant Garamond (286×), JetBrains Mono (240×), Space Mono (185×), Courier Prime (180×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 143× */ font: 9px/400/ui-monospace/lh10.8px/lsnormal
/* 133× */ font: 72px/700/Courier Prime/lh72px/lsnormal
/* 63× */ font: 14px/400/Inter/lh20px/lsnormal
/* 41× */ font: 11px/500/Inter/lh13.2px/ls0.55px
/* 38× */ font: 13px/400/ui-monospace/lh16.25px/lsnormal
/* 30× */ font: 10px/400/ui-monospace/lh10px/ls-0.5px
```

### Color (from rendered elements)
- **Surfaces:** `rgb(255, 255, 255)` (31×), `rgb(10, 10, 10)` (13×), `rgb(0, 0, 0)` (11×), `rgb(17, 17, 17)` (7×), `rgb(238, 238, 238)` (6×), `rgb(245, 240, 235)` (6×)
- **Text:** `rgb(0, 0, 0)` (225×), `rgb(26, 26, 26)` (140×), `rgb(255, 255, 255)` (138×), `rgb(17, 17, 17)` (74×), `rgb(51, 51, 51)` (46×)
- **Shadows (exact stacks):**
  - `rgba(0, 0, 0, 0.03) 0px 2px 8px 0px` (5×)
  - `rgb(0, 0, 0) 0px 0px 1px 0px inset, rgba(255, 255, 255, 0.5) 0px 1px 0px 0px` (5×)
  - `rgba(0, 0, 0, 0.12) 0px 22px 30px 0px, rgba(0, 0, 0, 0.06) 0px 3px 8px 0px` (5×)
- **Borders:** `0px solid rgb(0, 0, 0)` (123×), `0px none rgb(255, 255, 255)` (92×), `0px none rgb(26, 26, 26)` (84×), `0px solid rgb(229, 231, 235)` (68×)
- Static-analysis hex palette (from CSS text): `#0000` (44×), `#fff` (41×), `#ffffff` (23×), `#000` (23×), `rgb(fromredrgb)` (22×), `#1a1a1a` (18×)

### Geometry (medians across family)
- **Button:** radius median **30.0px** · common paddings `8px 16px` (12×), `12px` (6×), `10px 24px` (5×) · radius distribution `3.35544e+07px` (11×), `50%` (9×), `999px` (7×), `3px` (6×)
- **Card:** radius median **16.0px** · gaps `16px` (16×), `32px` (10×), `20px` (10×), `8px` (8×)

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 16px (63×); fontWeight: 400 (156×); padding: 0px (111×); borderRadius: 0px (124×); backgroundColor: rgba(0, 0, 0, 0) (154×); color: rgb(0, 0, 0) (44×)
- **card:** backgroundColor: rgba(0, 0, 0, 0) (132×); borderRadius: 0px (161×); border:  (44×); boxShadow: none (185×); padding: 0px (85×); gap: normal (175×)
- **input:** backgroundColor: rgba(0, 0, 0, 0) (9×); borderRadius: 0px (13×); border:  (4×); padding: 0px (5×); fontSize: 14px (5×); color: rgb(255, 255, 255) (2×)
- **nav:** display: flex (97×); padding: 0px (110×); gap: normal (140×); backgroundColor: rgba(0, 0, 0, 0) (139×)
- **label:** fontSize: 12px (129×); letterSpacing: normal (102×); textTransform: uppercase (401×); fontWeight: 400 (325×); opacity: 1 (447×); color: rgb(255, 255, 255) (42×)
- **h1:** fontSize: 36px (8×); fontWeight: 400 (45×); lineHeight: normal (6×); letterSpacing: normal (26×); fontFamily: Cormorant Garamond (26×)

## Dimension 2 — Design Style (qualitative)
- **Genre:** editorial / luxury print · **Mood:** literary, refined, magazine-grade, cultured, timeless
- **Visual metaphor:** a beautifully typeset magazine feature
- **Essence:** Oversized serif display faces paired with quiet sans/mono body, generous whitespace, cream or paper-white grounds, hairline rules and small tracked-out caps labels.
- **Use when:** portfolios, studios, essays, fashion, architecture — any brand that should feel written rather than engineered
- **Complexity:** moderate · **Ornamentation:** low · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 33 elements (rare) |
| gradients | 156 |
| canvas | 39 designs' elements |
| webgl | present |
| SVG | 299 elements |
| animations | 118 elements |
| transitions | 906 elements |
| sticky / fixed | 7 / 66 |
| grid / flex | 237 / 1932 |

**Keyframe names in the wild:** 
- `pulse` (10 designs)
- `float` (6 designs)
- `blink` (5 designs)
- `fadeIn` (4 designs)
- `breathe` (4 designs)
- `bounce` (2 designs)
- `rotateSlow` (2 designs)
- `drift` (2 designs)

**Hover signatures (which properties animate):**
- transform (30×)
- background + color (21×)
- opacity (21×)
- color (15×)
- background (8×)

**Media queries (breakpoints):**
- `(max-width: 1024px)` (18 designs)
- `(max-width: 768px)` (12 designs)
- `(max-width: 900px)` (9 designs)
- `(max-width: 600px)` (4 designs)
- `(min-width: 768px)` (3 designs)

## Exemplars (bookmark-ranked, bundled)
- ★★★★★ `a9b168f8-7088-493a-b89d-6123ee9d1749.html` — **Stephanie Portfolio Website 1** by stephjivoderova · 2111 saves · native 1440×900 · DNA: `assets/dna/a9b168f8-7088-493a-b89d-6123ee9d1749.json`
- ★★★ `32b8d1e0-62ec-4553-8b90-464a3735f89b.html` — **Watercolor Flower Animation 1** by bensouth · 1083 saves · native 1400×1000 · DNA: `assets/dna/32b8d1e0-62ec-4553-8b90-464a3735f89b.json`
- ★★★ `4618c766-4e11-4859-9182-98ca50a4b22b.html` — **Explore More  6** by katelyndayley1 · 1075 saves · native 1280×960 · DNA: `assets/dna/4618c766-4e11-4859-9182-98ca50a4b22b.json`
- ★★★ `c437339f-ea91-42a2-aec5-24eff2e1b059.html` — **Explore More  5** by menachemberrebi · 1020 saves · native 1280×960 · DNA: `assets/dna/c437339f-ea91-42a2-aec5-24eff2e1b059.json`
- ★★ `a7bc8f14-8642-42f4-a3a4-7781ef97374c.html` — **Creative Collage Variations 3** by fleurblase · 864 saves · native 1280×960 · DNA: `assets/dna/a7bc8f14-8642-42f4-a3a4-7781ef97374c.json`
- ★★ `564d6ae4-ea20-4e0d-b8ea-ee2e81da1bac.html` — **Art Museum Website 2** by almontegio3 · 821 saves · native 1440×900 · DNA: `assets/dna/564d6ae4-ea20-4e0d-b8ea-ee2e81da1bac.json`
- ★★ `d56d8b19-656e-4a35-a4ca-c2a0f1704dd2.html` — **Portfolio Case Studies 1** by bryanwinata112 · 755 saves · native 1440×1024 · DNA: `assets/dna/d56d8b19-656e-4a35-a4ca-c2a0f1704dd2.json`
- ★★ `b3f9327b-c230-41db-947a-361052468d16.html` — **Explore More  2** by tselaneterror · 630 saves · native 1280×960 · DNA: `assets/dna/b3f9327b-c230-41db-947a-361052468d16.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/editorial-serif.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Editorial Serif</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300..800&family=JetBrains+Mono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'Inter';
  --font-mono: 'JetBrains Mono';
  --font-body: 'Inter';
  --bg: #fafaf7;
  --fg: #111111;
  --radius-btn: 30.0px;
  --radius-card: 16.0px;
  --gap: 16px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:normal }
h1 { font-family:var(--font-heading); font-size:192px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:12px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:8px 16px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
