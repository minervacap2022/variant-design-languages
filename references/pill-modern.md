# Pill Modern — Variant Design Language (v2, computed)

> 74 of 653 community designs · predominantly LIGHT (21 dark / 53 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 320px | hero statements, clamp() up to this |
| Heading 1 | 220px | section leads |
| Heading 2 | 160px | sub-sections |
| Body | 14px | paragraphs |
| Caption | 12px | micro-labels |
| Weights in use | 400 (1545×), 700 (345×), 500 (291×), 600 (132×) | |
| Line-heights | `16px` (327×), `20px` (293×), `normal` (266×), `15px` (222×) | |
| Letter-spacing | `normal` (1448×), `1.2px` (82×), `0.5px` (79×), `0.9px` (67×) | |

**Font families (computed frequency):** Inter (779×), Space Mono (169×), JetBrains Mono (146×), Tahoma (128×), ui-monospace (109×), ui-sans-serif (107×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 67× */ font: 12px/400/ui-monospace/lh24px/lsnormal
/* 64× */ font: 11px/400/Tahoma/lh20px/lsnormal
/* 57× */ font: 9px/400/Inter/lh13.5px/ls0.9px
/* 53× */ font: 12px/400/JetBrains Mono/lh16px/lsnormal
/* 43× */ font: 12px/400/Inter/lh16px/ls1.2px
/* 36× */ font: 11px/700/ui-sans-serif/lh16.5px/lsnormal
```

### Color (from rendered elements)
- **Surfaces:** `rgb(255, 255, 255)` (42×), `rgba(255, 255, 255, 0.8)` (9×), `rgba(255, 255, 255, 0.03)` (9×), `rgba(255, 255, 255, 0.1)` (7×), `rgba(255, 255, 255, 0.05)` (7×), `rgb(0, 0, 0)` (7×)
- **Text:** `rgb(255, 255, 255)` (215×), `rgb(0, 0, 0)` (123×), `rgb(26, 26, 26)` (57×), `rgb(27, 43, 94)` (36×), `rgb(107, 114, 128)` (31×)
- **Shadows (exact stacks):**
  - `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px` (16×)
  - `rgb(42, 42, 44) 0px 0px 0px 1px inset` (12×)
  - `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px` (8×)
- **Borders:** `0px solid rgb(229, 231, 235)` (745×), `0px none rgb(255, 255, 255)` (45×), `0px solid rgb(255, 255, 255)` (34×), `0px solid rgb(26, 26, 26)` (20×)
- Static-analysis hex palette (from CSS text): `#0000` (62×), `#fff` (45×), `rgb(59130246/0.5)` (14×), `#9ca3af` (12×), `#ffffff` (11×), `#000` (10×)

### Geometry (medians across family)
- **Button:** radius median **999.0px** · common paddings `8px 20px` (13×), `6px 16px` (10×), `12px 24px` (6×) · radius distribution `9999px` (68×), `50%` (23×), `999px` (22×), `12px` (17×)
- **Card:** radius median **18.0px** · gaps `16px` (14×), `12px` (10×), `24px` (8×), `32px` (6×)

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 16px (130×); fontWeight: 400 (180×); padding: 0px (141×); borderRadius: 0px (87×); backgroundColor: rgba(0, 0, 0, 0) (145×); color: rgb(255, 255, 255) (41×)
- **card:** backgroundColor: rgba(0, 0, 0, 0) (161×); borderRadius: 0px (175×); border: 0px solid rgb(229, 231, 235) (122×); boxShadow: none (209×); padding: 0px (110×); gap: normal (217×)
- **input:** backgroundColor: rgba(0, 0, 0, 0) (17×); borderRadius: 0px (18×); border: 0px solid rgb(229, 231, 235) (7×); padding: 0px (14×); fontSize: 16px (13×); color: rgb(27, 43, 94) (6×)
- **nav:** display: flex (34×); padding: 0px (38×); gap: normal (42×); backgroundColor: rgba(0, 0, 0, 0) (42×)
- **label:** fontSize: 11px (108×); letterSpacing: normal (83×); textTransform: uppercase (196×); fontWeight: 400 (202×); opacity: 1 (282×); color: rgb(255, 255, 255) (35×)
- **h1:** fontSize: 24px (8×); fontWeight: 400 (21×); lineHeight: 28px (7×); letterSpacing: normal (13×); fontFamily: Inter (11×)

## Dimension 2 — Design Style (qualitative)
- **Genre:** consumer app · **Mood:** friendly, consumer-soft, approachable, app-like
- **Visual metaphor:** a beautifully-made iPhone app, on the web
- **Essence:** Fully-rounded (9999px) buttons, inputs and cards; large touch targets; soft tinted surfaces; rounded serif or humanist sans headlines.
- **Use when:** consumer apps, waitlists, mobile-first flows, hospitality
- **Complexity:** moderate · **Ornamentation:** moderate · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 166 elements (core signature) |
| gradients | 378 |
| canvas | 14 designs' elements |
| webgl | present |
| SVG | 407 elements |
| animations | 106 elements |
| transitions | 879 elements |
| sticky / fixed | 6 / 37 |
| grid / flex | 133 / 2159 |

**Keyframe names in the wild:** 
- `pulse` (11 designs)
- `spin` (7 designs)
- `float` (5 designs)
- `ping` (4 designs)
- `rotate-slow` (2 designs)
- `blink` (2 designs)
- `scan` (2 designs)
- `bounce` (2 designs)

**Hover signatures (which properties animate):**
- --tw-bg-opacity + background-color (46×)
- --tw-text-opacity + color (43×)
- background-color (27×)
- opacity (25×)
- --tw-scale-x + --tw-scale-y + transform (20×)

**Media queries (breakpoints):**
- `(min-width: 768px)` (17 designs)
- `(min-width: 640px)` (15 designs)
- `(min-width: 1024px)` (14 designs)
- `(min-width: 1280px)` (10 designs)
- `(min-width: 1536px)` (8 designs)

## Exemplars (bookmark-ranked, bundled)
- ★★★★★ `7245a165-5fd5-4180-a02f-00c7a0e700b3.html` — **Make from image 2** by tylers · 2237 saves · native 1280×960 · DNA: `assets/dna/7245a165-5fd5-4180-a02f-00c7a0e700b3.json`
- ★★★★ `fe94d158-8dfc-47d7-8c51-70f0df45fdc0.html` — **Explore More  3** by bensouth · 1475 saves · native 1280×960 · DNA: `assets/dna/fe94d158-8dfc-47d7-8c51-70f0df45fdc0.json`
- ★★★ `7839ee21-60ea-4045-9aec-174b0f4fe512.html` — **Explore Like This  1** by varun83879 · 1004 saves · native 1280×960 · DNA: `assets/dna/7839ee21-60ea-4045-9aec-174b0f4fe512.json`
- ★★ `89bd0769-96c1-4ae2-9693-30ab361e708d.html` — **Oryzae Board View 2** by dominickchen · 953 saves · native 1280×832 · DNA: `assets/dna/89bd0769-96c1-4ae2-9693-30ab361e708d.json`
- ★★ `de9efc6c-b425-45a5-8281-711d35a30e6a.html` — **Explore More  5** by hello87112 · 741 saves · native 1280×960 · DNA: `assets/dna/de9efc6c-b425-45a5-8281-711d35a30e6a.json`
- ★★ `10a712c8-21b2-4a01-97db-c53c02834053.html` — **Explore More  1** by tylers · 689 saves · native 1280×960 · DNA: `assets/dna/10a712c8-21b2-4a01-97db-c53c02834053.json`
- ★ `ce257363-c089-435f-810e-ff944189480e.html` — **Explore Like This  4** by emma66925 · 553 saves · native 1280×960 · DNA: `assets/dna/ce257363-c089-435f-810e-ff944189480e.json`
- ★ `27b7f19d-8c31-4d36-95c9-4722f96e7abe.html` — **Apple Gift Card 1** by kayvancm · 428 saves · native 400×600 · DNA: `assets/dna/27b7f19d-8c31-4d36-95c9-4722f96e7abe.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/pill-modern.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Pill Modern</title>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300..800&family=Space+Mono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'Inter';
  --font-mono: 'Space Mono';
  --font-body: 'Inter';
  --bg: #fafaf7;
  --fg: #111111;
  --radius-btn: 999.0px;
  --radius-card: 18.0px;
  --gap: 16px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:16px }
h1 { font-family:var(--font-heading); font-size:220px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:12px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:8px 20px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
