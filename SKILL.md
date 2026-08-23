---
name: variant-design-languages
description: Pixel-level design-language replication library cloned from 653 top-ranked Variant.com community designs, organized into 10 style families. Every token is a COMPUTED STYLE measured from rendered designs (getComputedStyle) — real type scales (display 216px down to caption), exact shadow stacks, hover signatures, keyframe inventories, component anatomy per role, plus per-design DNA JSONs and full standalone HTML exemplar corpus. Use whenever the user asks to build, clone, mimic, restyle or match ANY website/UI aesthetic — "make it look like X", design style, vibe, aesthetic, landing page, portfolio, dashboard, brutalist, minimalist, glassy, retro, terminal look — even if no style is named. Routes to the right family spec so output matches the target style pixel-for-pixel.
compatibility: Read files with standard tools; render exemplars in any browser when visual comparison helps.
---

# Variant Design Languages — Router (v2, computed-style deep)

A distilled library of 653 community-upvoted designs from variant.com/community, reverse-engineered into 10 replicable design languages. **v2 difference:** every token below was extracted via `getComputedStyle()` from the designs rendered in Chrome — not parsed from CSS text. That means real type scales, real shadow stacks, real hover behavior, real keyframe names, per-role component anatomy, and a per-design DNA JSON for all 653 designs.

## How to use this skill

1. **Pick the family** via the routing table.
2. **Read `references/<family>.md`** — 3-dimension spec: measured design-system tokens, qualitative style, visual-effects inventory.
3. **Open 1–2 exemplars** from `assets/catalog/<id>.html` AND their computed DNA at `assets/dna/<id>.json` — that pair is pixel-level ground truth.
4. **Compare pixels** against `assets/screenshots/<family>.png`.
5. Build the user's content INSIDE that language — do not blend families unless asked.

## Routing table

| If the user wants… | Family | Reference |
|---|---|---|
| Literary/portfolio/magazine/fashion elegance, big serif headlines | Editorial Serif | `references/editorial-serif.md` |
| Startup landing/SaaS/pricing/dashboard credibility | Modern SaaS Product | `references/saas-product.md` |
| AI/crypto/auth pages with glow, frost, cinematic dark | Glassmorphism Sci-Fi | `references/glassmorphism.md` |
| Research/lab/agency rigor, stark grid, giant grotesk | Swiss Minimal | `references/swiss-minimal.md` |
| Consumer-app friendliness, pill buttons, soft cards | Pill Modern | `references/pill-modern.md` |
| Pro audio/dev-tool/mission-control hardware feel | Dark Instrument | `references/dark-instrument.md` |
| Raw typographic art-direction, anti-decorative | Print Brutalist | `references/print-brutalist.md` |
| Indie loud/playful stickers, thick borders, offset shadows | Neo-Brutalist | `references/neo-brutalist.md` |
| Hacker/CRT/glitch/event-cult energy | Pixel Terminal | `references/pixel-terminal.md` |
| Win95/System7 desktop parody, windowed nostalgia | Retro OS Desktop | `references/retro-os.md` |

Family sizes: editorial-serif 132 · saas-product 123 · glassmorphism 101 · swiss-minimal 87 · pill-modern 74 · dark-instrument 67 · print-brutalist 38 · pixel-terminal 16 · neo-brutalist 13 · retro-os 2

## Decision shortcuts
- User names a style ("brutalist", "glassy", "terminal") → that family, done.
- User names a site ("like Linear/Arc/Vercel") → map: Linear→Dark Instrument, Vercel→Swiss Minimal, Stripe→SaaS Product, Are.na→Print Brutalist, Gumroad→Neo-Brutalist, Apple→Pill Modern.
- User only gives content ("my portfolio", "landing page for X") → choose by CONTENT MOOD: personal/craft→Editorial Serif; product→SaaS Product; technical tool→Swiss Minimal or Dark Instrument; fun/community→Neo-Brutalist/Pill Modern.
- When torn, show the user 2 candidate screenshots from `assets/screenshots/` and let them pick visually.

## Corpus access
- `assets/catalog/*.html` — all 653 standalone designs.
- `assets/dna/*.json` — computed-style DNA per design (roles, type scale, CSSOM, effects).
- `assets/catalog/index.json` — id → name, author, family, bookmarks, dimensions.
- Regenerate/extend: re-run the extraction pipeline (API: `/api/community/popular?cursorScore=&cursorTimestamp=`; per-design HTML: `/design/<id>.html`; requires session cookies).

## Quality bar (non-negotiable)
Matching a language means matching its MEASUREMENTS: same font pairing, same radius value, same gap scale, same label treatment, same hover behavior. A "brutalist" card with 8px rounded corners and soft shadows is NOT brutalist. Check yourself against the screenshot + DNA JSON before calling it done.
