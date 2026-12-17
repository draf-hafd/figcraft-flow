# Phase 3 — Art Direction Sprint (Anchor Screen Exploration in FigCraft)

**Goal:** Prove and lock the visual craft **on canvas** BEFORE building a full component library. Build **2–3 genuinely distinct, domain-authentic visual concepts** of the **Anchor Screen(s)** side-by-side in FigCraft so the user can compare real visuals, choose (or blend) the winning direction, and approve the look & feel.

> **Multi-Surface Default:** If `PRODUCT.md` specifies **multiple surfaces** (e.g., `Mobile + Web`), **automatically explore paired Anchor Screens for EVERY primary surface** (e.g., 2–3 Mobile Anchor concepts + 2–3 matching Web Anchor concepts) on `Exploration` without waiting for the user to ask explicitly. For single-surface projects, explore 2–3 concepts of the single P0 Anchor Screen.

## Prerequisites
- `projects/REGISTRY.md`, `PRODUCT.md`, initial `DESIGN.md`, and `screens/<anchor>.spec.md` exist and are approved.
- Read [visual-craft-guide.md](./visual-craft-guide.md) and `impeccable`'s `reference/craft-floor.md`.
- `FigCraft Live` is running (`--control 47800`).

## Steps

1. **Verify FigCraft Connection & Prepare Lightweight Workspace**:
   - Call `inspect_document` (`outline: true`). Open `projects/<slug>/<slug>.figcraft` if it exists.
   - Ensure pages exist: `Exploration` (for the 2–3 concepts), plus `Components` and `Screens` (or `Mobile Screens` / `Web Screens`).
   - Run `design.configure` with base `grid` (`4px` or `8px`) matching `DESIGN.md` (final `brand`, `radii`, and `disabled` rules will be locked in Phase 4 after the winner is picked).

2. **Prepare Shared Real Assets First (Icons + Photography)**:
   - **Crisp SVG Icons (`file.import`)**: Import the clean `24×24` SVG icons needed by the Anchor Screen onto `Components` as `Icon/<Name>` (`fill: "none"`, child layers `constraints: {horizontal: "scale", vertical: "scale"}`). Prepare active/filled variants where the navigation or controls benefit from dual-weight icons.
   - **Real Photographic Content (`image-generator` → `projects/<slug>/assets/`)**: Generate/source real portraits, camera views, styled maps, or editorial photography listed in `screens/<anchor>.spec.md` so every concept looks real — zero gray/black wireframe boxes.
   - **Font Warning Gate**: Verify zero font-fallback warnings on the first text node for every concept's font family.

3. **Build 2–3 Distinct Visual Concepts on `Exploration` with Mandatory Axis Forcing**:
   - Place **2–3 full-viewport Anchor Screen frames** side-by-side (`100px` horizontal gap) on the `Exploration` page, using the exact same realistic content from `screens/<anchor>.spec.md`.
   - **Axis Forcing Gate (Strictly Enforced — NO "Hero/Color Swap" Variations):**
     Before drawing, map a quick divergence matrix. Every concept MUST differ from the other concepts across **ALL 4 axes**:
     1. **Font Family**: Distinct typeface families & voice across concepts (e.g., Concept A uses Editorial Serif + Humanist Sans; Concept B uses Geometric Grotesque + Mono; Concept C uses Condensed/Expressive Display + Neutral Sans) — never reuse the exact same primary font on all 3 frames.
     2. **Layout Paradigm & Navigation Chrome**: Distinct structural arrangement and navigation model across concepts (e.g., *Top-Nav Asymmetric Bento* vs. *Dense Split-Pane / Master-Detail* vs. *Editorial Single-Column / Floating Dock* vs. *Compact Dark Rail + Command Bar*). Never build 3 concepts with the exact same `Left Sidebar + 4 KPI + Table + Right Inspector` or `1 Dark Card + 4-Icon Row + List`.
     3. **Primary Hue & Color Weight**: Distinct primary hue families AND different color distribution (e.g., restrained neutral + sharp single accent vs. saturated brand-colored header/band vs. warm monochrome + vermilion signal). Respect `projects/REGISTRY.md` exclusions.
     4. **Polarity, Material Grammar & Radius Language**: Vary how surfaces are constructed — e.g., **Flat Ink-on-Paper (`0–4px` sharp corners + crisp rules, zero shadows)** vs. **Soft Elevated Surface (`14–20px` + optical shadows)** vs. **Dark-First Layered Instrument** or **Brand-Saturated Color-Block**. Do **not** make all 3 concepts `Light Off-White Canvas + #FFFFFF Cards + 1 Dark Hero Card`.
   - **Keep it agile (no premature abstraction):** Use Auto Layout, `fill: "none"` on layout wrappers, clean layer names, and `Icon/*` instances, but do **not** over-engineer full variant component sets yet — wait until the winning aesthetic is chosen!

4. **Visual Self-Check (Axis Divergence + Craft) & Side-by-Side Presentation**:
   - Call `screenshot` (`ids: [<concept1>, <concept2>, <concept3>]`, `scale: 2` for mobile or `scale: 1` for desktop) and inspect all concepts critically:
     - **Squint Divergence Test**: Blur your eyes — do the 2–3 concepts immediately look like **different products from different studios**, or do they look like the same layout with swapped accent colors? If two concepts look too close, redesign one structurally before presenting.
     - **Registry Distance Test**: Does every concept visually diverge from sibling projects recorded in `projects/REGISTRY.md`?
     - **Craft & Iconography Hygiene**: Verify real `Icon/*` component instances (styled in stroke weight, join, and tone to match each concept's aesthetic — never text-only shortcuts or raw glyph symbols) are actually placed in navigation bars, rails, headers, and action controls; check for accidental `#FFFFFF` wrapper fills, clipped icons, low contrast, or unreadable text.
   - Fix any visual defects, re-screenshot, and call `save_file` to `projects/<slug>/<slug>.figcraft`.
   - Present the side-by-side comparison to the user with concise, honest trade-offs for each direction (including the Divergence Matrix summary) — ask which concept wins or which parts to blend.

5. **Refine & Lock the Winning Anchor Screen**:
   - If the user asks to blend or tweak elements, refine the winning Anchor Screen on the target `Screens` (or `Mobile Screens` / `Web Screens`) page until the user confirms the look & feel is locked.
   - Save milestone to `projects/<slug>/<slug>.figcraft`.

## Exit Criteria
- 2–3 domain-authentic visual concepts passed **Axis Forcing** (distinct font family, layout paradigm, hue, and polarity/material) on `Exploration` and were inspected via `screenshot`.
- 1 winning Anchor Screen is refined, visually verified, clearly differentiated from `projects/REGISTRY.md`, and explicitly approved by the user on the main screens page.
- `.figcraft` is saved and ready for **Phase 4 (Systematize Foundation & Scale)**.
