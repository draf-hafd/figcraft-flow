# FigCraft Visual Craft & Material Playbook

Read this guide before **Phase 1**, **Phase 3**, **Phase 4**, and **Phase 5**. Its purpose is to help you craft FigCraft screens that feel like **real, distinct, domain-authentic shipped products** — never cheap AI-slop, never sterile flat wireframes, and **never a repetitive "off-white + soft-shadow" monoculture across projects**.

---

## 1. Core Philosophy: Style Follows the Product (Never One Safe Formula)

**Never force one default aesthetic onto every project.** Even a tasteful aesthetic becomes repetitive slop if every project in your portfolio shares the same off-white canvas, white cards, soft ambient shadow, and dark hero block.

1. **Check `projects/REGISTRY.md` first:** Actively diverge from the hue families, polarities, font pairings, radius languages, and layout paradigms already claimed by sibling projects.
2. **Let the domain & real artifacts lead:** Ground visual choices in the product's physical world, user context (bright outdoor yard vs. evening sofa vs. high-density trading/ops desk), emotional tone, and `Surface Mode` (`Operate`, `Persuade`, `Read`, `Experience`).
3. **Avoid ALL THREE failure modes:**
   - **Failure Mode A — Cheap AI-Slop:** Uncalibrated purple/cyan neon glow on dark cards, muddy oversized drop shadows (`blur: 32+`), cluttered rainbow icon boxes, decorative fluff hurting legibility.
   - **Failure Mode B — Sterile Flat Wireframe:** Stripping away all hierarchy, contrast, warmth, and visual evidence until screens look like bare 2018 HTML tables or empty gray boxes.
   - **Failure Mode C — Safe-Taste Monoculture:** Repeating the exact same "clean off-white canvas + `#FFFFFF` cards + 1 dark hero + soft shadow + `14px` radius" across unrelated domains until every portfolio project looks like a reskin of the same template.

---

## 2. Expanded Style Spectrum (Starting Points — Plus Mandatory Bespoke Direction)

> **Bespoke Rule (Phase 1):** When proposing 3 visual worlds in Phase 1, **at least 1 direction MUST be invented outside this table**, anchored in a concrete real-world artifact, cultural texture, or domain-native metaphor (e.g., *tailor's swatch book*, *airport flip-board*, *apothecary label*, *architect's blueprint*, *Japanese transit timetable*, *hardware synthesizer panel*).

| Direction Archetype | Visual DNA & Materiality | Polarity & Geometry | Often Fits Well For |
| :--- | :--- | :--- | :--- |
| **Crisp Ink-on-Paper / Swiss Editorial** | High-contrast paper/white canvas, zero drop shadows, sharp `1px`/`2px` dividing rules, sculptural serif or neo-grotesque typography, disciplined grids | Light or Warm Paper · Sharp `0–4px` | Publishing, legal/finance ledgers, editorial commerce, architecture, B2B specs |
| **Brand-Saturated Color-Block** | Bold full-bleed colored header, band, or tinted canvas; crisp contrasting surfaces; confident brand voice instead of timid gray neutrals | Saturated Brand + High-Contrast Neutral · `4–12px` or Pill | Consumer apps, logistics/delivery, hospitality, ticketing, civic/community platforms |
| **High-Contrast Dark Instrument** | Layered deep obsidian/charcoal/ink surfaces, crisp `1px` top-edge or hairline borders, luminous functional signals, high data legibility | Dark-First · Sharp `4–8px` or Crisp `10px` | Dev tools, analytics/observability, trading, AI workspaces, hardware/IoT companions |
| **Neo-Print / Tactile Utilitarian** | Visible `1.5–2px` borders, solid offset/pressable tactile controls, utilitarian mono + bold grotesque type, candid functional honesty | Light, Cream, or Tinted · Sharp `0–6px` | Creator tools, indie SaaS, ticketing, workshops, retail POS, energetic consumer tools |
| **Tactile Neo-Industrial / Precision** | Structured neutral canvas, restrained precision metrics, tabular mono, crisp micro-charts, refined status indicators | Light Stone or Cool Slate · `8–14px` | HRIS/payroll, manufacturing, fleet ops, supply chain, enterprise ops |
| **Warm Consumer Bento** | Tinted canvas, asymmetric modular blocks, expressive color accents, filled/duotone icons, real photography, floating pill chrome | Light Tinted · Soft `16–24px` | Personal finance, health/wellness, super-apps, lifestyle products |
| **Dense Operational Ledger / Workbench** | Compact high-signal rows, sticky headers, split master-detail panes, keyboard-first command bar, zero decorative bloat | Light Crisp or Dark Crisp · Tight `4–8px` | Accounting, ERP, inventory, support desks, dispatch consoles |
| **Editorial & Photo-First Atelier** | Full-bleed studio/editorial photography, generous negative space, expressive serif + clean sans pairing, material warmth | Photo-Led / Tinted · Mixed | Fashion/apparel, real estate, hospitality, curated marketplaces (`Persuade`/`Read`) |
| **Playful Expressive Tactile** | Energetic saturated palette, chunky pressable surfaces (bottom lip / crisp bevel), custom spot illustrations, bold display type | Bright / High-Energy · Chunky `14–24px` | Education, kids/family, consumer social, gamified habits |
| **Warm Heritage / Civic Trust** | Grounded institutional palette, classic serif wordmark + calm humanist UI, structured passbook/certificate motifs | Warm Paper or Deep Classic · Balanced `6–12px` | Cooperatives, civic services, banking, healthcare, foundations |

### Optional Creative Constraint Seeds (Use in Phase 1 when brief is open-ended)
Pick **at most 1 seed** if it authentically fits the product domain:
- **`type-led`**: Typography scale, weight contrast, and alignment carry the visual identity (minimal cards, zero decorative icons).
- **`photo-led`**: Real photography occupies >= 35% of the anchor viewport; UI stays quiet around it.
- **`zero-shadow flat`**: Strictly no drop shadows — all hierarchy comes from value contrast, scale, spacing, and crisp rules.
- **`data-dense workbench`**: Prioritize high scannability, tabular numbers, compact rows, and inline micro-charts over large decorative hero blocks.
- **`brand-saturated canvas`**: Lead with a bold brand color surface (full header, split panel, or tinted canvas) rather than neutral white/gray.
- **`dark-first instrument`**: Primary environment is dark layered surfaces designed for sustained low-glare focus.

---

## 3. Material Grammars in FigCraft (Choose ONE — None Is the Default)

Do **not** default to soft-elevated white cards on off-white canvas. Pick the **Material Grammar** that authentically belongs to the project's Visual World:

### Grammar A — Flat Ink-on-Paper (Zero Shadows, Crisp Rules)
- **Separation:** Pure surface value contrast + crisp `1px` or `1.5px` dividing rules (`solid` ink/neutral strokes).
- **Geometry:** Sharp `0–4px` corners; strict baseline & column alignment.
- **Hierarchy:** Driven by bold typographic scale, weight jumps, and generous or tightly measured grids — **zero** drop shadows.

### Grammar B — Soft Optical Elevation (Layered Light Surfaces)
- *Use only when the Visual World specifically calls for tactile lifted cards — never as a reflex.*
- **Surface Separation:** 3 distinct steps (Canvas → Primary Surface → Borderless Recessed Fill — never border-in-border "cardception").
- **Optical Micro-Depth:** Pair a faint `1px` translucent edge (`6%` ink) with a tight contact shadow (`y: 1, blur: 2, 4%`) + soft ambient shadow (`y: 6, blur: 18, 5%`). Avoid muddy `blur: 32+` blobs.

### Grammar C — Dark Layered Instrument (Luminance Stepping)
- **Separation:** Step surface lightness upward by depth (e.g., Base `#0B0D10` → Elevated `#13171D` → Interactive `#1B212A`) instead of relying on heavy shadows.
- **Edge Definition:** Crisp `1px` subtle top-edge or perimeter highlight (`rgba(255,255,255,0.08)`–`0.14`) and high-contrast functional accent signals.

### Grammar D — Color-Blocked / Saturated Brand Surface
- **Separation:** Large intentional blocks of brand color (full-width header band, left split rail, or saturated canvas) paired with stark contrasting content panels (`#FFFFFF` or deep ink).
- **Restraint:** Let the color block carry visual drama so inner controls stay crisp, simple, and high-contrast (`>= 4.5:1`).

### Grammar E — Tactile Neo-Print / Chunky Pressable
- **Separation:** Explicit `1.5–2px` dark/ink borders, crisp hard offset shadow (`x: 2–3, y: 2–3, blur: 0`) or subtle bottom-lip pressable CTA depth, bold flat color fills.

### Universal Visual Anchors & Real Evidence (Applies to Every Grammar)
Regardless of Material Grammar, every key screen must feel alive and real:
- **Real Photography (`image.place`)**: Generate or source real portraits, camera views, product shots, or editorial scenes into `projects/<slug>/assets/`. **Never** leave blank gray/black placeholder rectangles.
- **Styled Maps & Domain Graphics**: Never draw a map as 5 plain gray rectangles + 1 circle.
- **Micro-Data Visualization**: Use purposeful stacked bars, progress tracks, sparklines, or gauges where they speed up scanning.
- **Intentional Iconography**: Match stroke weight and style (sharp geometric, rounded, filled, duotone, or minimal/text-only) to the chosen Visual World.

---

## 4. Non-Negotiable Quality Floor & Anti-Patterns

Regardless of visual style, **never** compromise on:
- **Accessibility & Contrast**: Body text & controls `>= 4.5:1` (WCAG AA); large display/UI components `>= 3:1`; never communicate status by color alone (always pair with text or icon).
- **Ergonomics**: Mobile touch targets `>= 44×44px` (`48dp` recommended for primary CTAs); minimum `8px` spacing between adjacent interactive targets.
- **Authentic Domain Content**: Realistic names, dates, currencies, and micro-copy in the product's locale — zero "Lorem Ipsum", zero generic "Item 1 / User A".
- **Typography Craft**: Verify fonts on disk (`fc-list : family | sort -u` on macOS) or install curated Google Fonts / Fontshare families before locking them; zero font-fallback warnings in FigCraft; apply `features: {"tnum": true}` on tabular numbers/currencies/clocks and `leadingTrim: "capHeight"` on buttons/pills where appropriate.
- **Audit Alignment**: Configure `design.configure {grid, radii, brand, disabled}` in Phase 4 so FigCraft's built-in audit rules reinforce (rather than homogenize) the project's brief.

---

## 5. FigCraft Technical Gotchas

- **Transparent Layout Wrappers (`fill: "none"`)**: FigCraft defaults newly created `frame` nodes to `#FFFFFF`. Always pass `fill: "none"` on layout-only wrapper frames so opaque white boxes never cover canvas tones, color blocks, or dark surfaces.
- **Scalable SVG Icon Primitives (`file.import`)**: Import clean `24×24` SVG icons onto `Components` as `Icon/<Name>`. Set `fill: "none"` on the icon frame and `constraints: {horizontal: "scale", vertical: "scale"}` on all child vector/path/ellipse nodes so resized instances scale crisply without clipping.
- **Photographic Asset Placement**: Save generated/supplied media in `projects/<slug>/assets/` and place via `image.place { path, target: <layerId>, mode: "fill" }`.
- **Single Undo Step**: Group logical canvas edits with `batch` and always visually verify via `screenshot` (`scale: 2` mobile, `scale: 1` desktop).
