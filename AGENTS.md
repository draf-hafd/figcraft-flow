# Design Playground — Workspace Rules

This workspace is a **Spec-Driven, Anchor-First Design** studio powered by **FigCraft MCP**, **`impeccable`**, and **`ui-ux-pro-max`**.

## Workspace Layout

Every design project lives in its own folder under `projects/<slug>/`:

```text
projects/
├── REGISTRY.md                         # Claimed visual DNA per project (anti-overlap gate for Phase 1 & 4)
└── <slug>/
    ├── PRODUCT.md                      # Product context, users, jobs-to-be-done, surface mode
    ├── DESIGN.md                       # Visual world, material grammar, tokens, typography, design.configure, anti-patterns
    ├── references/                     # (Optional) Real product screenshots for visual DNA anchoring
    ├── screens/                        # Flat (<screen>.spec.md) or per-surface (mobile/, web/)
    │   └── <screen>.spec.md
    ├── assets/                         # Real photos, maps, and exported PNG/SVG/icons
    └── <slug>.figcraft                 # Native FigCraft design file
```

## Non-Negotiable Rules

1. **Spec before canvas**: Do not draw screens in FigCraft before `PRODUCT.md`, initial `DESIGN.md`, and the target `screens/<screen>.spec.md` exist and are agreed upon — unless the user explicitly asks for a quick throwaway sketch.
2. **Domain-authentic visual craft & cross-project divergence (never one-size-fits-all)**:
   - Always check `projects/REGISTRY.md` in Phase 1 and reject directions that repeat a sibling project's hue family, font pairing, polarity/material monoculture, or layout shell. Propose at least **1 bespoke visual world** outside standard archetype tables, and expand beyond macOS system fonts when the domain calls for a distinct typeface.
   - Use **`figcraft-flow`** for 6-phase orchestration & diverse Material Grammars, **`impeccable`** for visual worlds, `init`, `shape`, `critique`, `bolder`/`delight`, `distill`/`quieter`, `polish`, `harden`, `onboard`, and **`ui-ux-pro-max`** for domain style/palette/font intelligence and UX/a11y guardrails (`>= 4.5:1` contrast, `>= 44×44px` mobile touch targets).
3. **Anchor-First (Axis-Forced), Systematize-Second + Brief-Protected Audit in FigCraft**:
   - **Explore before abstracting**: Prove visual craft first by exploring **2–3 Axis-Forced visual concepts** (distinct font family, layout paradigm, primary hue, and polarity/material grammar — never hero/color swaps) on the **P0 Anchor Screen(s)** (`Exploration` page — automatically paired across **all primary surfaces** such as Mobile + Web when `PRODUCT.md` is multi-surface) and getting user sign-off on the winner BEFORE building a full component library.
   - **Systematize & protect the winner**: Once the Anchor Screen is approved, finalize `DESIGN.md`, update `projects/REGISTRY.md`, inspect `design.rules` and run `design.configure {grid, radii, brand, disabled}` so audit presets never overwrite the brief, create reusable Styles (never `0 styles`) & Variables, build a complete **Visual Design System Board** on `Components` (Foundations: Colors + White-Label Modes, Typography Scale, Spacing/Radii & Surface Ladder, `Icon/*` grid, and section-grouped Variant Components via `component.create`, `component.combineVariants`, `component.addProperty`), swap the Anchor Screen to live instances, and scale all remaining screens with `instance.create`.
   - Use Auto Layout (`layout`, `gap`, `padding`, `mainAlign`, `crossAlign`, `sizingH`, `sizingV`), `fill: "none"` on layout wrappers, and `batch` so each logical change is a single undo step.
4. **Always verify visually, structurally & against siblings (3-Axis)**:
   - Never declare a canvas step done without taking a `screenshot` (checking Anti-Clutter/Slop, Material Craft/Integrity, AND Portfolio Distinctiveness vs. `projects/REGISTRY.md`) AND verifying `inspect_document` / brief-aligned `design.audit`.
   - Use realistic domain data in Bahasa Indonesia or English per `PRODUCT.md` — never "Lorem Ipsum" and never blank wireframe placeholders for photos, maps, or cameras.
5. **Save at milestones**: Prompt or invoke `save_file` into `projects/<slug>/<slug>.figcraft` after Art Direction approval, Systematization, each scaled screen, and each polish pass.
