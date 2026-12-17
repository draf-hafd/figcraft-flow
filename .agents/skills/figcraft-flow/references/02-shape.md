# Phase 2 — Shape Screen (`screens/<screen>.spec.md`)

**Goal:** Design the information architecture, focal hierarchy, realistic domain data, visual richness/asset plan, and edge states for the target screen (starting with the **1 P0 Anchor Screen**) before building in FigCraft.

## Paired Skills & Guides
- **[visual-craft-guide.md](./visual-craft-guide.md)**: Plan real visual anchors (photography, data-viz, styled maps, expressive hero moments) — zero bare wireframe stand-ins.
- **`impeccable`**: Load `reference/shape.md`.
- **`ui-ux-pro-max`**: Cross-check scannability, layout patterns, touch targets (`>= 44×44px`), and native platform conventions.

## Steps

1. **Read project context**:
   - Read `projects/<slug>/PRODUCT.md` and `projects/<slug>/DESIGN.md`.
   - Check any existing `screens/*.spec.md` (and `projects/<slug>/references/`) for consistent navigation, terminology, and tone.

2. **Define Focal Point & Layout Rhythm**:
   - **One Anchor Screen first**: Lock the `P0` Anchor Screen before expanding to secondary screens or a second surface.
   - Define the **Primary User Goal** (`< 1.5s` first-glance comprehension) and the **Single Dominant Focal Element** (the visual anchor that commands the screen).
   - Choose a **layout rhythm suited to the product & style** (e.g., bold hero + bento summary, split workspace + data table, editorial showcase, or calm typographic canvas) — avoid cramming 10 equal-weight widgets or nesting boxes inside boxes.

3. **Plan Visual Anchors & Non-UI Content (Mandatory)**:
   - List every non-text visual asset that makes the screen feel like a real shipped product:
     - **Photography** (avatars, camera viewfinder, product/hero imagery) → to be sourced or generated via `image-generator` into `projects/<slug>/assets/` and placed with `image.place`.
     - **Data Visualization / Status Graphics** (stacked breakdown bars, shift progress tracks, sparklines, rings) where numbers benefit from visual scanning.
     - **Maps / Illustrations / Brand Marks** (styled maps or bespoke vector graphics — never 5 plain gray boxes).
     - **SVG Icon Set** (`24×24` Lucide/Phosphor/custom icons, noting filled vs. outline active states).

4. **Write the screen spec**:
   - Single-surface: `projects/<slug>/screens/<screen>.spec.md`
   - Multi-surface: `projects/<slug>/screens/<surface>/<screen>.spec.md`
   - Start from [SCREEN.template.md](../resources/SCREEN.template.md).
   - Include section-by-section hierarchy, realistic domain copy/numbers, visual anchor slots, likely reusable components (to be systematized in Phase 4), and states (`Default`, `Empty`, `Loading`, `Error`).

5. **Present a concise summary for user approval** before jumping into **Phase 3 (Art Direction Sprint)** (or directly to **Phase 4 Scale** if this is a secondary screen after the Anchor Screen is already locked).

## Exit Criteria
- `projects/<slug>/screens/<screen>.spec.md` is saved and approved with clear focal hierarchy, realistic data, and a concrete visual asset plan.
