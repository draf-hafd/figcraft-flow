# Phase 6 — Handoff to Code

**Goal:** Extract accurate design context, tokens, material/elevation styles, and assets from FigCraft, implement the target frame in the user's codebase, and verify visual fidelity.

## Prerequisites
- Target frame in FigCraft is polished and approved.
- User specifies the target codebase path and stack (e.g., React/Next.js + Tailwind, Flutter, SwiftUI, HTML/CSS).

## Steps

1. **Inspect Design Context**:
   - Call `design_context` on the user's selected frame (or specified `ids`).
   - Read explicit styles, derived Auto Layout properties, variables, paint/gradient/effect styles, components, fonts, assets, and any `missing` items.
   - Respect `code` mappings on connected component instances (use existing codebase components rather than rebuilding their internals).

2. **Export Assets (if needed)**:
   - Call `export_assets` with `dryRun: true` first to preview images/vectors.
   - Export required assets (photos, styled maps, SVG icons, brand marks) into `projects/<slug>/assets/` or directly into the target codebase's public/assets directory.

3. **Sync Tokens, Materiality & Implement UI**:
   - Map `DESIGN.md` and FigCraft variables/styles to the target stack's token mechanism (CSS variables, Tailwind theme tokens, Flutter `ThemeData`, etc.) — **preserve multi-layer shadows, subtle top-sheen gradients, translucent borders, and tabular numeral rules** rather than flattening them into default utility boxes.
   - Implement the screen using semantic structure, accessible labels, and responsive rules from `screens/<screen>.spec.md`.

4. **Visual Diff Verification (`compare_design`)**:
   - Render the built UI at the exact viewport size of the FigCraft frame and capture a screenshot PNG.
   - Call `compare_design` (`id: <frameId>`, `image: "<path-to-capture.png>"`).
   - Fix reported layout/color/depth/content discrepancies (largest differences first; minor font antialiasing differences are expected).

5. **Optional Code Connect**:
   - If the user maintains a component library, register or inspect mappings with `component_mappings` / `sync_mappings`.

## Exit Criteria
- Assets exported cleanly (no missing icons/images).
- Implemented screen faithfully preserves `DESIGN.md` tokens, depth/materiality, and passes `compare_design` review with no major layout or visual drift.
