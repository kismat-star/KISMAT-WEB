# Kismat Patel — Personal Portfolio

Single-page personal portfolio. One self-contained file — `index.html`
(≈0.9 MB): fonts (Instrument Sans — variable, incl. italic), photos, CSS and
the motion engine are all embedded. No network requests, no libraries, no
build step. Double-click to open, or serve from any static host.

## The motion system (hand-rolled, no GSAP — nothing to load)

| Layer | What it does |
| --- | --- |
| Preloader | # Kismat Patel — Personal Portfolio

Single-page personal portfolio. One self-contained file — `index.html`
(≈0.9 MB): fonts (Instrument Sans — variable, incl. italic), photos, CSS and
the motion engine are all embedded. No network requests, no libraries, no
build step. Double-click to open, or serve from any static host.

## The motion system (hand-rolled, no GSAP — nothing to load)

| Layer | What it does |
| --- | --- |
| Preloader | "Hello" sliding through ten languages (English, Hindi, Gujarati, French, Spanish, Chinese, Japanese, Korean, Arabic, Italian), then a five-panel curtain lifts into the cover |
| Hero | Full-bleed portrait on a grey studio backdrop, subject slightly right; white masthead — © name + Work / About / Contact; "Located in India" dark pill with globe medallion off the left edge; ↘ arrow + "Higher Education / Technology & Publishing" on the right; giant slow-scrolling "Kismat Patel —" name marquee along the bottom edge |
| Marquees | Two infinite bands (paper band + ghost outline); speed scales with scroll velocity |
| Work | Clean case-file list — five rows (index, category, title, meta, arrow); hover inverts the row to black; click opens the full case |
| Case overlay | Full-screen case study wipes in via clip-path; title/lede/scope-chip staggers; editorial artifact per case; prev/next/`Esc` |
| Bridge | Dark typographic interlude — giant scroll-spun asterisk mark and hairline rules behind the quote |
| Reveals | Every heading splits into words/chars with staggered mask reveals; the hero photo wipes in via clip-path; paragraphs rise |
| Expertise | Eight-row index — hover previews, click pins, plus-icon morph |
| Cursor | Dot + lagging difference-blend ring; grows to an "Open" disc over cases (fine pointers only) |
| Furniture | Difference-blend masthead (hides on scroll down), scroll progress hairline, live IST clock (footer), scramble-text nav hover, magnetic buttons, film grain |

## Accessibility / fallbacks

- `prefers-reduced-motion: reduce` or `?motion=off` → complete static layout
- No JS → everything visible (CSS default state; reveals are armed only by JS)
- Keyboard: case rows are focusable; `Esc` closes the case; visible focus styles
- Mobile (<860 px): face-crop portrait served via `<picture>`, work rows go
  single-column, cursor/trail disabled

## Controls

- `?motion=off` — force the static version
- Scroll — drives the marquees, parallax and the interlude mark spin

## Source layout (for editing)

- `scripts/site/head_a.html`, `head_b.html` — CSS system
- `scripts/site/body.html` — markup and content
- `scripts/site/app.js` — motion engine + case data
- `scripts/site/assets/` — woff2 fonts, recompressed photos
- `scripts/site/build_site.py` — assembles and embeds everything into `download/index.html`

© 2026 Kismat Patel · Ahmedabad — strict black & white system after
dennissnellenberg.com: dark #1C1D20 / #141517, light #F1F1F1 / #FFFFFF,
greys only — no accent colour; set in Instrument Sans (free stand-in for his
proprietary Dennis Sans). The hero portrait is the only photograph on the page — every other section
is built from type, rules and tiles.
"Hello" sliding through ten languages (English, Hindi, Gujarati, French, Spanish, Chinese, Japanese, Korean, Arabic, Italian), then a five-panel curtain lifts into the cover |
| Hero | Full-bleed portrait on a grey studio backdrop, subject slightly right; white masthead — © name + Work / About / Contact; "Located in India" dark pill with globe medallion off the left edge; ↘ arrow + "Higher Education / Technology & Publishing" on the right; giant slow-scrolling "Kismat Patel —" name marquee along the bottom edge |
| Marquees | Two infinite bands (paper band + ghost outline); speed scales with scroll velocity |
| Work | Clean case-file list — five rows (index, category, title, meta, arrow); hover inverts the row to black; click opens the full case |
| Case overlay | Full-screen case study wipes in via clip-path; title/lede/scope-chip staggers; editorial artifact per case; prev/next/`Esc` |
| Bridge | Dark typographic interlude — giant scroll-spun asterisk mark and hairline rules behind the quote |
| Reveals | Every heading splits into words/chars with staggered mask reveals; the hero photo wipes in via clip-path; paragraphs rise |
| Expertise | Eight-row index — hover previews, click pins, plus-icon morph |
| Cursor | Dot + lagging difference-blend ring; grows to an "Open" disc over cases (fine pointers only) |
| Furniture | Difference-blend masthead (hides on scroll down), scroll progress hairline, live IST clock (footer), scramble-text nav hover, magnetic buttons, film grain |

## Accessibility / fallbacks

- `prefers-reduced-motion: reduce` or `?motion=off` → complete static layout
- No JS → everything visible (CSS default state; reveals are armed only by JS)
- Keyboard: case rows are focusable; `Esc` closes the case; visible focus styles
- Mobile (<860 px): face-crop portrait served via `<picture>`, work rows go
  single-column, cursor/trail disabled

## Controls

- `?motion=off` — force the static version
- Scroll — drives the marquees, parallax and the interlude mark spin

## Source layout (for editing)

- `scripts/site/head_a.html`, `head_b.html` — CSS system
- `scripts/site/body.html` — markup and content
- `scripts/site/app.js` — motion engine + case data
- `scripts/site/assets/` — woff2 fonts, recompressed photos
- `scripts/site/build_site.py` — assembles and embeds everything into `download/index.html`

© 2026 Kismat Patel · Ahmedabad — strict black & white system after
dennissnellenberg.com: dark #1C1D20 / #141517, light #F1F1F1 / #FFFFFF,
greys only — no accent colour; set in Instrument Sans (free stand-in for his
proprietary Dennis Sans). The hero portrait is the only photograph on the page — every other section
is built from type, rules and tiles.
