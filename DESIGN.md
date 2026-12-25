---
name: Luísa de Castro — Nutrição desportiva — design system
based_on: Oura DESIGN.md (https://getdesign.md/oura/design-md)
colors:
  primary: #A8532F (terracotta, darkened from #B5603F for AA contrast)
  primary-active: #8A4224
  brown: #6B4A35
  canvas: #FAF5EE
  paper: #F3E9DC
  ink: #2B1F18
  dark: #2A1E17 (visit band)
typography: Instrument Serif (display, italics) + Red Hat Text (body) — editorial serif/grotesque split from Oura
---

## Concept
**Sem culpa** — editorial magazine. Split hero with a duotone (grayscale + terracotta) training photo and a tilted 'sem culpa' sticker; a centred manifesto that lights up word by word; services as a numbered index where a photo follows the cursor on hover.

## Kept from Oura
Warm paper canvas, thin large serif for feeling + sans for facts, pill buttons, long vertical silences, dark band for the visit section.

## Changed
- Palette taken from the client's own brand/Instagram, accent checked for WCAG AA with white text.
- Font substitutes chosen for the client's tone (open-source, Google Fonts).

## Motion (shared `motion.js`, GSAP 3 + ScrollTrigger)
- Load: headline lines rise from a mask (1.05s, power3.out, 90ms stagger); hero photo un-clips from the bottom while settling 1.16→1; intro items fade up 22px.
- Scroll: fade + 28px rise once; groups cascade at 90ms; gentle parallax ≤ 8%; scroll-lit words where marked.
- Hover: image zoom ≤ 1.05, ≤ 4px lift, underline draws.
- No bounce, no spin, no scroll-jacking. Fully disabled under `prefers-reduced-motion` (add `?motion` to the URL to preview anyway). The page is complete if GSAP fails to load.


## v3 (dez 2026) — current
- **Palette:** Vermilion #E5481A · ink #15110E · white. No beige, cream or pastel backgrounds.
- **Typography:** Bodoni Moda (fashion/sport magazine) + Inter Tight.
- **Slogan policy:** only the client's own words from Instagram. Real bio slogan used verbatim: "Ajudo quem treina a render mais, sem culpa"; post title "A comida não precisa de ser compensada" credited to her Instagram.
- Section titles are plain labels (Áreas, Como funciona, Horário & morada) — no invented taglines.
- Motion unchanged: calm GSAP reveals, no bounce/spin, off under reduced motion (`?motion` to preview).

## v4 (20 dez 2026) — Instagram colours, current
- **Palette (from @nutricionistaluisadecastro):** burgundy #9B1D20 (her "Natal:" headlines) · forest green #17301F (her "Antes do treino" titles) · gold #E0B35A on dark · white. Replaces vermilion/ink. Text on burgundy is white.
- Typography, layout and slogan policy unchanged from v3.
- **SEO (googleopt):** canonical, Open Graph complete, JSON-LD (only confirmed facts), `sitemap.xml`, `robots.txt`, width/height on every image. `noindex` is ON while the client hasn't approved the prototype — remove it at launch.
- **60fps:** no backdrop blur on sticky/fixed bars; motion.js v6 (rAF nav, diffed word reveal, force3D, scrub .4 parallax, layers released after reveals).

## Instagram match (25 Dec 2026), current
Her feed's light ground #F6F0EA, olive #4C4A1F, forest #23392D, deep red accent. Playfair Display italic + Jost, olive round icons.
