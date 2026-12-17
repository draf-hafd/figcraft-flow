# Phase 1 — Discover & Visual Direction (`PRODUCT.md` + `DESIGN.md` Draft)

**Goal:** Capture product truth, check `projects/REGISTRY.md` to avoid repeating sibling visual DNA, inspect any real visual references, recommend **domain-authentic visual worlds** (including at least **1 bespoke direction outside the archetype table**), confirm or install distinctive fonts, and write `PRODUCT.md` + an initial `DESIGN.md` hypothesis before touching FigCraft.

## Paired Skills & Guides
- **`projects/REGISTRY.md`**: Read FIRST — check all claimed hues, polarities, font pairings, radii, layout paradigms, and densities across existing projects.
- **[visual-craft-guide.md](./visual-craft-guide.md)**: Read before proposing directions — pick from diverse Material Grammars (never default to off-white + soft shadow).
- **`impeccable`**: Load `SKILL.md`, `reference/init.md` (for `PRODUCT.md`), and `reference/new-work-world.md`.
- **`ui-ux-pro-max`**: Query domain intelligence for styles, palettes, typography pairings, and UX/a11y guardrails matching this exact product category.

## Steps

1. **Audit Portfolio Registry (`projects/REGISTRY.md`) — Mandatory Anti-Overlap Check**:
   - Read `projects/REGISTRY.md` before brainstorming any aesthetic.
   - List the **Claimed / Forbidden Territory** from active `Locked` and `Shipped` sibling projects:
     - Claimed primary hue families (±25° exclusion zone)
     - Claimed font family pairings
     - Overused polarity/material combinations (e.g., if 2+ siblings use `Light Off-White + #FFFFFF Cards`, push at least 1–2 candidates toward a contrasting polarity/material)
     - Claimed Web/Mobile layout shells & navigation paradigms
   - Reject any candidate direction that sits too close to a registered sibling unless the user explicitly requests a shared brand family.

2. **Ingest the Brief & Visual References**:
   - Extract product facts, target users, jobs-to-be-done, surface(s), viewport(s), and constraints.
   - Check `projects/<slug>/references/` (or user-attached screenshots). If real product screenshots exist, inspect them directly with `read_file` and extract concrete **Visual DNA**: polarity, surface contrast, material grammar, shadow/stroke treatment, color ratio, density, typography voice, iconography style, and signature visual moments.
   - *(Optional — Creative Constraint Seed)* If the brief is open-ended or risks feeling generic, propose or adopt **1 domain-fitting Creative Constraint Seed** as an initial design lens (e.g., `type-led`, `photo-led`, `data-dense table/ledger`, `brand-saturated header/canvas`, `zero-shadow ink-on-paper`, `dark-first instrument`, `command-bar workflow`). Only apply a seed when it genuinely serves the domain and user context.

3. **Propose 2–3 Genuinely Divergent Visual Worlds (1 concise alignment round)**:
   - Confirm any missing product facts (target users, surface mode: `Operate` / `Persuade` / `Read` / `Experience`, locale/realistic data).
   - Recommend **3 distinct visual worlds** tailored to this product's domain and explicitly differentiated from `projects/REGISTRY.md`:
     - **Bespoke Rule (Mandatory):** At least **1 of the 3 directions MUST be a bespoke visual world invented outside the archetype table** in `visual-craft-guide.md` (grounded in a real physical artifact, cultural reference, or domain-native metaphor — e.g., *tailor's fabric swatch book*, *airport departure board*, *Swiss railway timetable*, *artisan ceramic glaze*, *industrial oscilloscope*).
     - Each candidate must differ on **Font Family**, **Primary Hue**, **Polarity/Material Grammar**, and **Layout Paradigm** — not merely swapping accent colors on the same light template.
     - Explain *why* each world fits the domain and its concrete trade-offs.
   - Ask if the user wants to drop 2–3 inspiration screenshots into `projects/<slug>/references/` or proceed with exploring the candidates in **Phase 3 (Art Direction Sprint)**.

4. **Write `projects/<slug>/PRODUCT.md`**:
   - Start from [PRODUCT.template.md](../resources/PRODUCT.template.md).
   - Define the **Anchor Screen (`P0 — Lock first`)** that best represents the product's core moment.

5. **Curate & Verify Fonts (Expand Beyond System Defaults)**:
   - Run `fc-list : family | sort -u` (macOS) to inspect installed fonts.
   - Do **not** default to the same macOS system fonts (`Helvetica Neue`, `Avenir Next`, `SF Mono`) across unrelated projects just because they are pre-installed.
   - If the ideal Display, UI, or Mono typeface for this product's Visual World is not installed yet, recommend 1–2 crisp open-source fonts (Google Fonts / Fontshare) and offer to install them immediately (e.g. `brew install --cask font-<name>` or copying `.ttf`/`.otf` into `~/Library/Fonts`) before Phase 3.
   - Only commit verified installed font names to `DESIGN.md` so FigCraft renders with zero fallback warnings.

6. **Write `projects/<slug>/DESIGN.md` (Direction Hypothesis — Locked in Phase 4)**:
   - Start from [DESIGN.template.md](../resources/DESIGN.template.md) — treat it strictly as a **neutral structural outline**, never copying default aesthetic assumptions.
   - Document:
     - **Portfolio Differentiation (vs. `projects/REGISTRY.md`)**: Explicitly state how hue, polarity/material, font pairing, radius language, layout paradigm, and density diverge from sibling projects.
     - **Candidate Visual World(s) & Domain Rationale** (noting which candidate is bespoke and any Creative Constraint Seed used).
     - **Visual References Analysis** (from `projects/<slug>/references/` or real shipped benchmarks).
     - **Initial Color System** (WCAG AA verified `>= 4.5:1` for text/controls; tailor semantic colors to the palette's temperature instead of copy-pasting identical hexes across projects; separate `brand.*` tokens if white-label).
     - **Material Grammar & Surface Strategy** (choose the right grammar — flat/sharp, soft-elevated, dark-layered, color-blocked, or editorial — instead of defaulting to one ladder).
     - **Verified Typography Scale** (`tnum` on numeric/financial/time values).
     - **Project-Specific Anti-Patterns** (both cheap slop and sterile flatness / sibling similarity).

## Exit Criteria
- `projects/REGISTRY.md` was checked and zero visual overlap with sibling projects is confirmed.
- `projects/<slug>/PRODUCT.md` exists and is reviewed, with a clear `P0` Anchor Screen.
- `projects/<slug>/DESIGN.md` exists as a grounded, domain-authentic visual hypothesis with verified local fonts (and at least 1 bespoke candidate).
- User approves moving to **Phase 2 (Shape Anchor Screen)**.
