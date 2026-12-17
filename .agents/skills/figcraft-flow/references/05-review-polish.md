# Phase 5 — Review, Taste & Polish

**Goal:** Verify **both** technical hygiene (`design.audit` aligned with the project brief) AND **dual-axis visual craft + portfolio distinctiveness** (neither sloppy/cluttered, NOR flat/dated, NOR visually indistinguishable from sibling projects) so every screen feels like a polished, domain-authentic shipped product ready for showcase and code handoff.

## Paired Skills & Guides
- **`projects/REGISTRY.md`**: Cross-check visual distinctiveness against sibling projects.
- **[visual-craft-guide.md](./visual-craft-guide.md)**: Reference for both slop avoidance and diverse Material Grammars.
- **`impeccable`**: Load `reference/critique.md`, `reference/polish.md`, plus:
  - If too flat, timid, or dated → `reference/bolder.md`, `reference/delight.md`, `reference/colorize.md`, `reference/typeset.md`
  - If too noisy, busy, or cluttered → `reference/distill.md`, `reference/quieter.md`
  - For edge states → `reference/onboard.md`, `reference/harden.md`
- **`ui-ux-pro-max`**: Confirm contrast (`>= 4.5:1`), touch targets (`>= 44×44px`), and scannability.

## Steps

### A. Gate 1 — Brief-Aligned Technical Audit
1. **Verify `design.rules` / `design.configure` alignment first**:
   - Confirm `design.configure` (`grid`, `radii`, `brand`, `disabled`) matches `projects/<slug>/DESIGN.md` so preset rules do not overwrite intentional art direction.
   - Never blindly run `design.fix` if a finding contradicts an intentional decision in `DESIGN.md` — instead disable that specific rule via `design.configure { disabled: [...] }` and note why in `DESIGN.md`.
2. **Run `design.audit` & verify System Foundations** scoped to the target screen (`scope: "selection"` after selecting the screen frame):
   - Verify **0 `high` severity findings** (contrast, readability) and clean grid alignment (`spacing.off-grid`, `type.sizes` discipline).
   - Verify zero font-fallback warnings, active Paint/Text/Effect Styles (never `0 styles`), proper Auto Layout / component instance binding, and a clean, visually verified **Visual Design System Board** on the `Components` page.

### B. Gate 2 — Dual-Axis Visual Critique + Portfolio Distinctiveness (Mandatory)
3. **Take a high-resolution `screenshot`** (`scale: 2` mobile, `scale: 1` desktop) and inspect honestly across **ALL 3 checks**:

   **Axis 1 — Anti-Clutter & Anti-Slop (Not Noisy / Not Fake)**
   - **No Cardception**: Are there redundant bordered boxes inside bordered boxes? Flatten inner containers to tonal fills or clean hairline dividers matching the chosen Material Grammar.
   - **No Uncalibrated Slop**: Any harsh unreadable neon glows, muddy oversized shadows (`blur: 32+`), competing saturated CTAs fighting the main action, or decorative clutter hurting legibility? → Route to `impeccable distill` / `quieter`.
   - **No Wireframe Stand-Ins**: Any blank gray/black boxes for maps, cameras, avatars, or charts? → **P0 fail**, replace with real photography (`image.place`), styled maps, or proper micro-data-viz.

   **Axis 2 — Craft, Material Integrity & Desirability (Not Flat / Not Dated)**
   - **Squint / Focal Point Test**: Blur your eyes — does **1 unmistakable focal element** command attention in `< 1s`, or does everything blend into uniform flatness?
   - **Material Integrity Test**: Does the screen commit cleanly to its chosen Material Grammar from `DESIGN.md` (whether sharp ink-on-paper, soft-elevated, dark-layered, color-blocked, or editorial), with crisp separation of interactive controls?
   - **Domain Fit & Personality Test**: Does this screen unmistakably belong to its product's topic and audience, or could it be any generic boilerplate template?
   - **Contemporary Chrome & Iconography Test**: Are navigation bars, status badges, and icons crisp and appropriate to the platform & style?
   - **Portfolio / Real-Product Benchmark Test**: Placed beside top shipped apps in this category, does it feel equally refined? If too timid → route to `impeccable bolder` / `delight` / `typeset` / `colorize`.

   **Axis 3 — Portfolio Distinctiveness Check (vs. `projects/REGISTRY.md`)**
   - Compare the screenshot mentally (or side-by-side if sibling previews exist) against `projects/REGISTRY.md`.
   - **2-Second Squint Sibling Test**: If this screen is placed next to another project in `projects/` and slightly blurred, do they immediately look like **two completely different brands and design worlds** (different polarity/surface tone, hue, typography voice, geometry, and layout rhythm)? If it drifted back toward a sibling's formula during scaling, flag it as **P1** and re-inject the project's signature craft.

4. Categorize findings into **P0 (must fix)**, **P1 (high impact)**, and **P2 (micro-polish)**.

### C. Polish Loop
5. **Fix findings in clean batches**:
   - Update shared `Components` / Styles first when a fix improves the whole system, then apply screen-specific refinements via `batch` / `set_properties`.
6. **Re-verify**:
   - Re-run `design.audit` and take a fresh `screenshot`. Confirm every P0/P1 technical, anti-slop, craft, and distinctiveness issue is resolved.

### D. Hybrid Comment Loop & Edge States
7. **Process open FigCraft comments** (`comment.list` → fix → reply → resolve).
8. **Harden & Onboard (Optional)**: Add sibling frames (`Empty`, `Error`, `Loading`) with `80px` horizontal gap, keeping the same visual character and craft quality.
9. **Save Milestone & Confirm `REGISTRY.md`**: Call `save_file` to `projects/<slug>/<slug>.figcraft` and verify `projects/REGISTRY.md` reflects final `Shipped` status and tokens if changed during polish.

## Exit Criteria
- `design.rules` / `design.configure` match `DESIGN.md`; `design.audit` has **0 `high`** findings and zero font-fallback warnings.
- Active Styles (Paint/Text/Effect) and a clean, complete **Visual Design System Board** exist on `Components`.
- Passes **Axis 1** (Anti-Clutter/Slop), **Axis 2** (Craft & Material Integrity), and **Axis 3** (Portfolio Distinctiveness vs. `projects/REGISTRY.md`).
- Post-polish `screenshot` is visually verified and `.figcraft` is saved.
