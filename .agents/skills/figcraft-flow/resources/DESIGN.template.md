# DESIGN — <Product Name>

> **Status:** `<Phase 1 Draft Hypothesis | Phase 4 Locked System | Phase 5 Shipped>`
> **Rule:** Use this file strictly as a **neutral structural outline**. Never carry over visual defaults, hex codes, radii, or elevation recipes from another project — derive every decision from `PRODUCT.md`, real visual references (`references/`), and differentiation against `projects/REGISTRY.md`.

---

## 1. Visual World, Domain Fit & Portfolio Differentiation
- **Chosen Aesthetic Direction**: `<Named visual world — archetype or bespoke domain-native direction>`
- **Why This Fits the Product**: `<1–2 sentences linking this visual world to the product's domain, physical usage context, and emotional tone>`
- **Surface Mode**: `<Operate | Persuade | Read | Experience>`
- **Creative Constraint Seed** *(optional)*: `<None | e.g., type-led / photo-led / zero-shadow flat / data-dense workbench / brand-saturated canvas / dark-first>`
- **Portfolio Differentiation (vs. `projects/REGISTRY.md`)**:
  - **Claimed sibling territories avoided**: `<List sibling hues, polarities, fonts, and layout shells deliberately NOT repeated>`
  - **How this project diverges**: `<Explicitly state its distinct hue family, polarity/material grammar, font pairing, radius language, layout paradigm, and density>`
- **Visual References (`projects/<slug>/references/` or Real Benchmarks)**:
  - `<Reference 1 — concrete Visual DNA extracted: polarity, surface contrast, stroke/shadow grammar, typography voice, density, signature detail>`
  - `<Reference 2 — concrete Visual DNA extracted>`

---

## 2. Material Grammar & Surface Strategy
Choose the Material Grammar that matches Section 1 (e.g., *Flat Ink-on-Paper*, *Dark Layered Instrument*, *Color-Blocked Brand Surface*, *Tactile Neo-Print*, or *Soft Optical Elevation* — none is default):
- **Selected Material Grammar**: `<Grammar name & core separation principle (rules / luminance stepping / color blocks / strokes / elevation)>`
- **Polarity**: `<Light | Warm Paper | Tinted | Saturated Brand | Dark-First>`
- **Surface Roles**:
  - **Base / Canvas (`bg.canvas`)**: `<#HEX>` (`<role & temperature>`)
  - **Primary Content Surface (`bg.surface`)**: `<#HEX>` + `<stroke / shadow / flat treatment>`
  - **Secondary / Recessed or Accent Surface**: `<#HEX or rgba>` (`<usage — zero border-in-border cardception>`)
- **Surface Treatment & Effects** *(write "None — flat grammar" if zero shadows/blurs are used)*:
  - `Surface/Primary`: `<Exact stroke, shadow, or flat rule>`
  - `Control/Primary`: `<Exact CTA finish — flat solid, crisp border, offset shadow, or subtle sheen>`
  - `Overlay/Floating` *(if applicable)*: `<Exact overlay/scrim/blur treatment>`

---

## 3. Color System (WCAG AA Verified)
*(Separate `brand.*` from `neutral.*` / `semantic.*` if white-label or multi-theme. Calibrate semantic hues to match this palette's temperature instead of copying hexes from other projects.)*

| Role | Hex / Stop | Contrast Verified | Usage |
| :--- | :--- | :--- | :--- |
| `brand.primary` | `<#HEX>` | `<ratio >= 4.5:1>` | `<Primary action / signature brand role>` |
| `brand.secondary / accent` | `<#HEX>` | `<ratio>` | `<Secondary emphasis / tinted highlight / signal>` |
| `surface.focal` *(optional)* | `<#HEX>` | `<ratio>` | `<Optional high-contrast hero, header band, or split rail>` |
| `ink.primary` | `<#HEX>` | `>= 12:1` | `<Headings, primary copy, key values>` |
| `ink.secondary` | `<#HEX>` | `>= 4.5:1` | `<Subtitles, body, secondary values>` |
| `ink.muted` | `<#HEX>` | `>= 4.5:1` | `<Captions, inactive labels, metadata>` |
| `border.rule` | `<#HEX / rgba>` | — | `<Dividers, structural lines, or control edges>` |
| `semantic.success` | `<#HEX / tint>` | `>= 4.5:1` | `<Positive state (always paired with text/icon)>` |
| `semantic.warning` | `<#HEX / tint>` | `>= 4.5:1` | `<Attention / pending state>` |
| `semantic.danger` | `<#HEX / tint>` | `>= 4.5:1` | `<Error / destructive state>` |
| `semantic.info` | `<#HEX / tint>` | `>= 4.5:1` | `<Informational state>` |

---

## 4. Typography (Locally Verified Installed Fonts)
- **Installed Check**: `<Confirmed via fc-list — zero fallback warnings in FigCraft; list any newly installed Google Fonts / Fontshare families>`
- **Display / Heading Font**: `<Verified Font Family>` (Weights: `<weights>`)
- **Body / UI Font**: `<Verified Font Family>` (Weights: `<weights>`)
- **Numeric / Technical Font** *(optional)*: `<Verified Font Family or "Same as UI with tnum">`
- **Optical Rules**: `<e.g., tnum on figures/tables, leadingTrim on controls, display tracking range>`

| Token | Font | Size | Weight | Line Height | Tracking | Usage |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `display` | `<Font>` | `<size>` | `<weight>` | `<lh>` | `<tracking>` | `<Hero headline or focal figure>` |
| `h1` | `<Font>` | `<size>` | `<weight>` | `<lh>` | `<tracking>` | `<Screen / page titles>` |
| `h2` | `<Font>` | `<size>` | `<weight>` | `<lh>` | `<tracking>` | `<Section titles>` |
| `body.strong` | `<Font>` | `<size>` | `<weight>` | `<lh>` | `<tracking>` | `<Primary labels, controls, list titles>` |
| `body` | `<Font>` | `<size>` | `<weight>` | `<lh>` | `<tracking>` | `<Body copy, table cells, descriptions>` |
| `caption / meta` | `<Font>` | `<size>` | `<weight>` | `<lh>` | `<tracking>` | `<Metadata, tags, timestamps>` |

---

## 5. Layout Paradigm, Density & Geometry
- **Layout Paradigm & Navigation**:
  - **Mobile** *(if applicable)*: `<e.g., Full-bleed feed / top segmented nav / floating dock / split sheet>`
  - **Web** *(if applicable)*: `<e.g., Top-nav workspace / master-detail split / dense table + command bar / asymmetric bento / kanban>`
- **Information Density**: `<Spacious Editorial | Balanced | Compact High-Density>`
- **Base Grid & Spacing Rhythm**: `<4px or 8px grid + key spacing steps>`
- **Radius Language**: `<Sharp (0–4px) | Crisp Technical (4–8px) | Balanced (10–14px) | Soft Expressive (16–24px) | Mixed>`
  - Scale: `xs: <val>`, `sm: <val>`, `md: <val>`, `lg: <val>`, `pill: <val>`

---

## 6. Visual Anchors, Iconography & Chrome
- **Icon Style**: `<Stroke weight, filled/duotone/sharp/minimal treatment, or custom SVG>`
- **Visual Evidence & Data-Viz**: `<How photography, editorial crops, illustrations, maps, or micro-charts are styled>`

---

## 7. FigCraft Audit Config (`design.configure` — Locked in Phase 4)
```json
{
  "grid": 4,
  "radii": [],
  "brand": [],
  "disabled": []
}
```
- **Disabled Rules Rationale**: `<Document why specific default FigCraft audit rules are disabled so future audits/fixes respect this brief>`

---

## 8. Core Components (Extracted to `Components` in Phase 4)
*(Populated/locked from the approved Phase 3 Anchor Screen)*
- `Icon/*` (scaled `24×24` SVG primitives, `constraints: scale`)
- `<Primary controls, navigation chrome, domain cards/rows/inputs>`

---

## 9. Project-Specific Anti-Patterns
- **Avoid Cheap Slop**: `<Project-specific slop behaviors to reject>`
- **Avoid Sibling Drift**: `<Specific patterns from projects/REGISTRY.md siblings NOT to import into this project>`
- **Avoid Sterile Wireframes**: `<No blank placeholder media, no flat unstyled dumps>`
- **Quality Floor**: Zero uninstalled fonts, zero Lorem Ipsum, contrast `>= 4.5:1`, mobile touch targets `>= 44×44px`, zero color-only status indicators.
