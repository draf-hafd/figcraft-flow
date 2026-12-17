---
name: figcraft-flow
description: >-
  Orchestrates a spec-driven, Anchor-First UI/UX design workflow in FigCraft across 6 structured
  phases, combining the impeccable skill (craft, visual worlds, critique, bolder/distill, polish),
  ui-ux-pro-max (domain palette, style intelligence, typography, and UX/a11y guardrails), real
  product visual references, and the FigCraft MCP server (live canvas exploration, components,
  styles, audit, screenshot, and code handoff). Use when starting a new design project, running
  any phase (1-6), shaping a screen, exploring visual directions on an anchor screen, extracting
  components/tokens, scaling screens, auditing/polishing a canvas, resolving FigCraft comments,
  or handing off a FigCraft frame to code.
---

# FigCraft Spec-Driven Design Flow (v2 — Anchor-First)

This skill stitches **`impeccable`**, **`ui-ux-pro-max`**, and **FigCraft MCP** into a repeatable 6-phase workflow for projects stored in `projects/<slug>/`.

**Core shift (Anchor-First, Systematize-Second):** Never lock a full abstract component library before proving the visual craft on canvas. Explore and lock **2–3 domain-authentic visual directions** on **1 Anchor Screen** first (Phase 3), then extract its proven tokens and components into `Components` and scale to the remaining screens (Phase 4).

## Phase Map

Read **only** the reference playbook needed for the active phase:

| Phase | Name | Primary Skills & Tools | Playbook | Key Deliverable |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **Discover & Direction** | `projects/REGISTRY.md` + `impeccable` (`init`, `new-work-world`) + `ui-ux-pro-max` + `references/` | [01-discover.md](./references/01-discover.md) | `PRODUCT.md`, `DESIGN.md` (divergent hypothesis incl. ≥1 bespoke direction), verified/installed fonts |
| **2** | **Shape Anchor Screen** | `impeccable` (`shape`) + `ui-ux-pro-max` + [visual-craft-guide.md](./references/visual-craft-guide.md) | [02-shape.md](./references/02-shape.md) | `screens/<anchor>.spec.md` (UX hierarchy + visual anchors & asset plan) |
| **3** | **Art Direction Sprint** | FigCraft MCP + `impeccable` (`craft-floor`) + [visual-craft-guide.md](./references/visual-craft-guide.md) | [03-art-direction.md](./references/03-art-direction.md) | 2–3 **Axis-Forced** visual concepts (distinct font, layout paradigm, hue, polarity/material) on `Exploration` → approved winner |
| **4** | **Systematize & Scale** | FigCraft MCP (`design.rules`, `design.configure`) + `DESIGN.md` + `projects/REGISTRY.md` | [04-systematize-scale.md](./references/04-systematize-scale.md) | Finalized `DESIGN.md`, updated `projects/REGISTRY.md`, brief-aligned `design.configure`, Styles/Variables + Visual Design System & `Components` board, scaled screens |
| **5** | **Review, Taste & Polish** | FigCraft (`screenshot`, `design.audit`, `comment.*`) + `projects/REGISTRY.md` + `impeccable` (`critique`, `bolder`/`distill`, `polish`, `harden`, `onboard`) + `ui-ux-pro-max` | [05-review-polish.md](./references/05-review-polish.md) | 3-axis verified (Hygiene + Material Craft + Portfolio Distinctiveness) polished screens + edge states |
| **6** | **Handoff to Code** | FigCraft (`design_context`, `export_assets`, `compare_design`) | [06-handoff.md](./references/06-handoff.md) | Exported assets + verified UI code |

## Templates & Craft Guide

- **Craft Playbook**: [visual-craft-guide.md](./references/visual-craft-guide.md) — domain-matched style spectrum, positive FigCraft craft recipes, and quality floor.
- **Templates**:
  - [PRODUCT.template.md](./resources/PRODUCT.template.md)
  - [DESIGN.template.md](./resources/DESIGN.template.md)
  - [SCREEN.template.md](./resources/SCREEN.template.md)

## Startup Check (Every Session)

1. **Identify the project & registry**: Check `projects/REGISTRY.md` (claimed sibling visual territories) and `projects/<slug>/` to see existing artifacts (`PRODUCT.md`, `DESIGN.md`, `references/`, `screens/*.spec.md`, `<slug>.figcraft`).
2. **Determine the phase**:
   - If the user named a phase (e.g. `"fase 3"` / `"art direction"` / `"systematize"` / `"review"`), open that playbook immediately.
   - If not specified, recommend the next incomplete phase based on existing artifacts and confirm before making canvas edits.
3. **Check FigCraft Live (Phases 3–6 only)**:
   - Call `inspect_document` (`outline: true`) first to confirm MCP connectivity.
   - If FigCraft MCP is unavailable or disconnected, stop and instruct the user to launch `FigCraft Live.app` (`--control 47800`) and refresh the `figcraft` MCP server.
4. **Activate companion skills**:
   - Load `impeccable` (`SKILL.md` + relevant reference / `craft-floor.md`) whenever proposing visual worlds, exploring/building UI, critiquing, or polishing.
   - Load `ui-ux-pro-max` when researching domain-authentic styles, palettes, font pairings, layout patterns, or running accessibility/touch-target checks (skip gracefully if not installed and note it once).

## Quick Invocation Examples

- `"figcraft-flow fase 1 untuk project koinku: aplikasi mobile expense tracker..."`
- `"figcraft-flow fase 2 shape anchor screen home-dashboard untuk project koinku"`
- `"figcraft-flow fase 3 art direction sprint: buatkan 3 konsep visual berbeda untuk home-dashboard di FigCraft"`
- `"figcraft-flow fase 4 systematize konsep #2 jadi DESIGN.md + Components, lalu bangun screen berikutnya"`
- `"figcraft-flow fase 5 review, taste critique & polish screen Home Dashboard"`
- `"figcraft-flow fase 6 handoff frame yang aku select ke React Tailwind"`
