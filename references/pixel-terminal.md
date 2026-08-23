# Pixel Terminal — Variant Design Language (v2, computed)

> 16 of 653 community designs · predominantly DARK (9 dark / 7 light) · Every value below is a **computed style measured from rendered designs**, not estimated.

## Dimension 1 — Design System (measured tokens)

### Typography (computed type scale)
| Role | Size | Notes |
|---|---|---|
| Display | 60px | hero statements, clamp() up to this |
| Heading 1 | 36px | section leads |
| Heading 2 | 24px | sub-sections |
| Body | 14px | paragraphs |
| Caption | 12px | micro-labels |
| Weights in use | 400 (254×), 700 (64×), 300 (13×) | |
| Line-heights | `normal` (88×), `16px` (75×), `26.4px` (46×), `20px` (35×) | |
| Letter-spacing | `normal` (217×), `0.3px` (29×), `1px` (19×), `1.2px` (19×) | |

**Font families (computed frequency):** VT323 (152×), Space Mono (43×), Bodoni Moda (36×), JetBrains Mono (34×), ui-monospace (29×), monospace (17×)

**Signature combos** (size/weight/family/line-height/letter-spacing — copy these verbatim):
```css
/* 28× */ font: 12px/400/VT323/lh16px/ls0.3px
/* 26× */ font: 22px/400/VT323/lh26.4px/lsnormal
/* 17× */ font: 22px/400/monospace/lh26.4px/lsnormal
/* 15× */ font: 14px/400/Bodoni Moda/lh20px/lsnormal
/* 15× */ font: 12px/400/Space Mono/lh16px/lsnormal
/* 13× */ font: 8px/700/JetBrains Mono/lhnormal/ls0.5px
```

### Color (from rendered elements)
- **Surfaces:** `rgb(0, 0, 0)` (5×), `rgb(0, 0, 170)` (4×), `oklch(0.274 0.006 286.033)` (4×), `oklch(0.892 0.058 10.001)` (3×), `rgb(15, 18, 13)` (2×), `oklch(0.871 0.006 286.286)` (2×)
- **Text:** `rgb(0, 0, 0)` (53×), `rgb(255, 255, 255)` (17×), `rgb(15, 18, 13)` (12×), `rgb(224, 224, 224)` (11×), `rgb(85, 85, 85)` (9×)
- **Shadows (exact stacks):**
  - `rgba(255, 255, 255, 0.2) 2px 2px 0px 0px inset, rgba(0, 0, 0, 0.5) -2px -2px 0px 0px inset` (4×)
  - `rgb(15, 18, 13) 4px 4px 0px 0px` (1×)
- **Borders:** `0px solid rgb(0, 0, 0)` (38×), `0px solid rgb(255, 255, 255)` (12×), `0px none rgb(224, 224, 224)` (11×), `0px none rgb(85, 85, 85)` (9×)
- Static-analysis hex palette (from CSS text): `#0000` (10×), `#000` (7×), `rgb(fromredrgb)` (7×), `#fff` (3×), `#000000` (2×), `#ffffff` (2×)

### Geometry (medians across family)
- **Button:** radius median **4.0px** · common paddings `16px` (7×), `12px 0px` (4×), `4px 12px` (4×) · radius distribution `3.35544e+07px` (9×), `4px` (2×)
- **Card:** radius median **Nonepx** · gaps 

### Component anatomy (most-common computed values per role)
- **button:** fontSize: 16px (14×); fontWeight: 400 (29×); padding: 0px (11×); borderRadius: 0px (22×); backgroundColor: rgba(0, 0, 0, 0) (10×); color: rgb(0, 0, 0) (12×)
- **card:** backgroundColor: rgba(0, 0, 0, 0) (14×); borderRadius: 0px (16×); border:  (6×); boxShadow: none (15×); padding: 0px (5×); gap: normal (16×)
- **input:** backgroundColor: rgba(0, 0, 0, 0) (2×); borderRadius: 0px (2×); border: 2px solid rgb(15, 18, 13) (2×); padding: 8px (2×); fontSize: 24px (2×); color: rgb(15, 18, 13) (2×)
- **nav:** display: flex (8×); padding: 0px (8×); gap: normal (15×); backgroundColor: rgba(0, 0, 0, 0) (12×)
- **label:** fontSize: 10px (9×); letterSpacing: 1px (7×); textTransform: uppercase (19×); fontWeight: 400 (24×); opacity: 1 (24×); color: rgb(255, 255, 255) (7×)
- **h1:** fontWeight: 400 (2×)

## Dimension 2 — Design Style (qualitative)
- **Genre:** retro-computing / cult · **Mood:** retro-computing, glitchy, cult, underground
- **Visual metaphor:** a CRT terminal in a basement club
- **Essence:** VT323/mono bitmap faces, phosphor-on-black or two-color dithered palettes, ASCII/pixel ornament, ALL-CAPS terminal dialogue.
- **Use when:** music/events, crypto, gaming, hacker-brand experiences
- **Complexity:** minimal · **Ornamentation:** low · whitespace philosophy: typography-led

## Dimension 3 — Visual Effects (observed inventory)
| Effect | Usage across family |
|---|---|
| backdrop-filter (frost) | 0 elements (rare) |
| gradients | 20 |
| canvas | 3 designs' elements |
| webgl | present |
| SVG | 15 elements |
| animations | 15 elements |
| transitions | 213 elements |
| sticky / fixed | 0 / 4 |
| grid / flex | 24 / 150 |

**Keyframe names in the wild:** 
- `blink` (4 designs)
- `flicker` (2 designs)
- `bootUp` (2 designs)
- `glitch-anim-2` (2 designs)
- `scan` (1 designs)
- `ticker` (1 designs)
- `scanline` (1 designs)
- `glitch-anim` (1 designs)

**Hover signatures (which properties animate):**
- background + color (2×)
- background + border + color + padding (1×)
- background + border (1×)

**Media queries (breakpoints):**
- none

## Exemplars (bookmark-ranked, bundled)
- ★★ `0816490d-2283-4f42-ad6b-afadb71d64e7.html` — **Mission Control Habits 3** by yuanqizhang139 · 870 saves · native 1440×1024 · DNA: `assets/dna/0816490d-2283-4f42-ad6b-afadb71d64e7.json`
- ★★ `fcaa4ba1-3724-480b-b398-189640910339.html` — **Explore More  5** by evachepurko19 · 730 saves · native 1280×960 · DNA: `assets/dna/fcaa4ba1-3724-480b-b398-189640910339.json`
- ★ `bb7164ad-8023-4d80-976d-f3d0533a5655.html` — **pixel floral background 4** by csoup1654 · 314 saves · native 800×600 · DNA: `assets/dna/bb7164ad-8023-4d80-976d-f3d0533a5655.json`
- ★ `57a90438-6d56-42ad-9489-fb4bafd6ab21.html` — **AI Matrix Variations 2** by xandermay1 · 296 saves · native 480×320 · DNA: `assets/dna/57a90438-6d56-42ad-9489-fb4bafd6ab21.json`
- ★ `e7957d5d-092c-45da-b75b-21824cf4b349.html` — **Cyber Terminal Portfolio 2** by nawfalben10 · 201 saves · native 1440×900 · DNA: `assets/dna/e7957d5d-092c-45da-b75b-21824cf4b349.json`
- ★ `a998cf47-2cb1-4f29-aded-b466d7e1acb1.html` — **Pixelated Futurism 4** by demetriustaylor · 197 saves · native 390×844 · DNA: `assets/dna/a998cf47-2cb1-4f29-aded-b466d7e1acb1.json`
- ★ `cfaaa3ab-ccb0-4064-b07e-05a10d9d1a14.html` — **Explore Brutalist Cyberpunk Festival 4** by Featured · 68 saves · native 1200×800 · DNA: `assets/dna/cfaaa3ab-ccb0-4064-b07e-05a10d9d1a14.json`
- ★ `eda1036a-bd22-472b-98eb-b3457963cc88.html` — **Dinosaur Tinder 2** by test0 · 49 saves · native 400×820 · DNA: `assets/dna/eda1036a-bd22-472b-98eb-b3457963cc88.json`

Each exemplar ships with a computed-style DNA file (`assets/dna/<id>.json`) containing role-level computed styles, full type scale, CSSOM (keyframes/hover/media), and effects inventory. **Read the DNA JSON + open the exemplar HTML — that pair is the pixel-level ground truth.** Screenshots: `assets/screenshots/pixel-terminal.png`.

## Starter scaffold (computed-token-accurate)
```html
<!DOCTYPE html><html lang="en"><head>
<meta charset="UTF-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<title>Pixel Terminal</title>
<link href="https://fonts.googleapis.com/css2?family=VT323:wght@300..800&family=Space+Mono@400;700&display=swap" rel="stylesheet">
<style>
:root {
  --font-heading: 'VT323';
  --font-mono: 'Space Mono';
  --font-body: 'VT323';
  --bg: #fafaf7;
  --fg: #111111;
  --radius-btn: 4.0px;
  --radius-card: 0px;
  --gap: 12px;
}
* { margin:0; box-sizing:border-box }
body { background:var(--bg); color:var(--fg); font-family:var(--font-body), sans-serif;
       line-height:normal }
h1 { font-family:var(--font-heading); font-size:36px; line-height:0.98 }
.label { font-family:var(--font-mono); font-size:12px; text-transform:uppercase; letter-spacing:0.15em }
.btn { border-radius:var(--radius-btn); padding:16px }
</style></head>
<body> <!-- structure: mirror an exemplar + its DNA json --> </body></html>
```
