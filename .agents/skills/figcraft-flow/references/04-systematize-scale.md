# Phase 4 — Systematize Foundation & Scale Screens

**Goal:** Codify the **approved visual craft** from the Phase 3 winning Anchor Screen into a real, reusable design system (`DESIGN.md`, `projects/REGISTRY.md`, FigCraft `design.configure`, Styles/Variables, and `Components`), swap the Anchor Screen to live component instances, and scale that exact level of craft consistently across all remaining screens (and any second surface).

## Prerequisites
- Winning Anchor Screen from **Phase 3 (Art Direction Sprint)** is explicitly approved by the user.
- Read [visual-craft-guide.md](./visual-craft-guide.md) and `impeccable`'s `reference/craft-floor.md`.
- `FigCraft Live` is running (`--control 47800`).

## Steps

### Part A — Lock `DESIGN.md`, Configure Audit Rules & Extract the System (Once per Surface)

1. **Finalize `projects/<slug>/DESIGN.md`**:
   - Update `DESIGN.md` to reflect the **exact winning Visual World** proven in Phase 3: final color tokens (and `brand.*` white-label separation if applicable), Material Grammar & Surface Strategy (exact borders/shadows/gradients/flat rules), typography scale, radius language, density, layout/navigation paradigm, and iconography rules.

2. **Align FigCraft Audit Rules (`design.rules` + `design.configure`) — Protect Your Brief**:
   - Call `run_command` with `design.rules` to inspect active audit rules and presets in the file.
   - Call `run_command` with `design.configure` passing explicit brief-matched tokens:
     - `grid`: base spacing grid (`4` or `8`) from `DESIGN.md`
     - `radii`: the exact radius scale of this project (e.g., `[0, 2, 4]` for sharp editorial/brutalist vs. `[8, 12, 16, 24]` for soft tactile)
     - `brand`: the project's finalized primary/anchor brand hex colors
     - `disabled`: explicitly disable any default audit rule that conflicts with an **intentional** choice in `DESIGN.md` (for example, rules that flag sharp `0px` corners, intentional editorial display scale variety, dark-surface styling, or custom accent fills) so `design.audit` / `design.fix` never homogenizes the design back toward a generic default.
   - Document the exact `design.configure` settings and any `disabled` rules (with rationale) inside `projects/<slug>/DESIGN.md`.

3. **Update `projects/REGISTRY.md` (Mandatory)**:
   - Add or update the project's row in `projects/REGISTRY.md` with status `Locked`, recording its exact **Primary Hue & Anchor**, **Polarity & Material**, **Font Pairing**, **Radius & Geometry**, **Layout Paradigm & Navigation**, and **Density** so future projects automatically diverge from it.

4. **Create Reusable Styles & Variables (Mandatory — Never `0 styles`)**:
   - Extract exact Paint Styles (including intentional gradients/tints if used in the winner), Text Styles (every rung in the typography scale), and Effect Styles (only if the chosen Material Grammar uses elevation/blur) via `style.create`, plus Variables (separating `brand.*` into a White-Label-ready mode if applicable) so every future screen inherits the exact visual character without drift.

5. **Build the Visual Design System & Component Board on `Components` (Mandatory)**:
   - Never leave `Components` as a bare, unorganized dump of raw components. Organize the `Components` page as a clear, showcase-ready **Visual Design System Board** (top-to-bottom Auto Layout sections with `64–80px` vertical spacing) containing:
     1. **Header Banner**: Project name, Visual World title, Surface Mode, Font Pairing, and White-Label readiness note.
     2. **01 — Color System & Surface Ladder**: Visual swatch cards showing token name, hex, usage role, and contrast ratio — grouped into `Brand` (+ side-by-side **White-Label Mode** preview when applicable), `Neutral / Surfaces`, and `Semantic`.
     3. **02 — Typography Scale**: Live specimens (`Display`, `H1–H3`, `Body`, `Caption`, `Numeric / Mono`) bound to the project's Text Styles, displaying font family, weight, size/line-height, and `tnum` rules.
     4. **03 — Spacing, Radii & Material Grammar**: Visual blocks demonstrating the base grid (`4px`/`8px`), the exact `cornerRadius` scale from `DESIGN.md`, and live **Surface / Elevation** cards (hairlines, tonal fills, shadows, or dark anchors) matching the locked Material Grammar.
     5. **04 — Iconography (`Icon/*`)**: Complete vector icon set wrapped as true `COMPONENT` nodes inside a tidy labeled grid.
     6. **05 — Core UI Primitives & Surface Components**: Grouped into labeled sections (`Buttons & Actions`, `Badges & Status`, `Inputs & Controls`, `Cards & Rows`, `Navigation & Shell`). Inspect the approved Anchor Screen and extract every repeated UI element plus essential primitives onto `Components` as true reusable Components (`component.create` / `component.combineVariants` / `component.addProperty`).
   - Ensure every component uses Auto Layout, `fill: "none"` on layout wrappers, `tnum` on metrics, `leadingTrim: "capHeight"` on buttons/pills, and binds to the finalized Styles/Variables.
   - Verify the `Components` page visually with `screenshot` so the Design System board itself is clean, legible, and free of overlapping nodes.
   - **Swap the Anchor Screen** to use live `instance.create` copies of these extracted components, verify visually via `screenshot` that zero visual craft was lost during systematization, and save `.figcraft`.

### Part B — Scale to Remaining Screens (Repeat per Screen)

6. **Shape then Build each new screen**:
   - Ensure `screens/<screen>.spec.md` exists and is approved (via [02-shape.md](./02-shape.md)) — including its **Visual Anchors & Non-UI Content** (real photos, styled maps, micro-data-viz, icons).
   - If entering a **second surface** (e.g., Web Dashboard after locking Mobile), run a quick **mini Art Direction check** on the second surface's anchor screen so it shares the same Visual World DNA while honoring desktop ergonomics and avoiding sibling layout repetition.
   - Build the screen on `Screens` (or `Mobile Screens` / `Web Screens`) using `instance.create`, `instance.setProperties`, `batch`, `image.place`, and Auto Layout.
   - Never fall back to flat wireframe placeholders on secondary screens — carry the exact same material grammar, typography craft, photography, and data-viz discipline from the Anchor Screen.

7. **Immediate Visual Verification & Milestone Save**:
   - Call `screenshot` (`scale: 2` mobile, `scale: 1` desktop) on each newly built screen, compare visually alongside the Anchor Screen to confirm craft parity, fix any issues immediately, and call `save_file` to `projects/<slug>/<slug>.figcraft`.

## Exit Criteria
- `DESIGN.md` is finalized and `projects/REGISTRY.md` is updated with the locked visual DNA.
- `design.rules` was inspected and `design.configure {grid, radii, brand, disabled}` is aligned to `DESIGN.md`.
- File contains active Styles (Paint/Text/Effect, never `0 styles`) and Variables matching `DESIGN.md`.
- `Components` page contains a complete, visually verified **Design System Board** (`Foundations`: Colors + White-Label Modes, Typography Scale, Spacing/Radii/Material Grammar + `Icon/*` grid + section-grouped reusable Variant Components).
- Anchor Screen and scaled screens use live instances, maintain full visual craft parity, pass screenshot inspection, and `.figcraft` is saved.
