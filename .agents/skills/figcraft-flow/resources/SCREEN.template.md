# SCREEN SPEC — <Screen Name>

- **Project**: `<slug>`
- **Frame Name in FigCraft**: `<Exact Frame Name>`
- **Viewport**: `<e.g., 390×844 | 1440×900>`
- **Surface Mode**: `<Operate | Persuade | Read | Experience>`
- **Primary User Goal**: `<What the user understands or completes in < 1.5 seconds>`
- **Single Dominant Focal Element**: `<The #1 visual anchor that commands the viewport>`

## Layout Rhythm & Surface Strategy
- **Visual Zones**: `<2–4 clear zones with deliberate pacing — avoid uniform equal-weight clutter>`
- **Surface Hierarchy**: `<How Canvas, Primary Surfaces, Hero Anchor, and Recessed Inner Fills separate cleanly without nested border-in-border>`
- **Interaction & Chrome**: `<Primary CTA treatment, navigation style, key interactive affordances>`

## Information Hierarchy (Top -> Bottom / Left -> Right)

1. **<Zone 1 — Header / Context>**
   - Layout: `<Auto Layout direction, alignment, fill: "none" or surface token>`
   - Content: `<Exact realistic domain copy, user context, primary utility controls>`
2. **<Zone 2 — Dominant Hero / Primary Task>**
   - Layout: `<Structure, visual anchor treatment, focal typography/media/action>`
   - Content: `<Realistic values, status, primary CTA>`
3. **<Zone 3 — Supporting Summary / Actions / Data>**
   - Layout: `<e.g., Asymmetric Bento / Compact Data Table / Micro-Chart + Breakdown / Clean List>`
   - Sample Data (realistic domain records — never Lorem Ipsum):
     - `<Record 1>` — `<Metadata>` — `<Value / Status>`
     - `<Record 2>` — `<Metadata>` — `<Value / Status>`
4. **<Zone 4 — Navigation / Footer Chrome>**
   - Layout: `<Platform-appropriate modern chrome>`

## Visual Anchors, Media & Data-Viz Plan
*(Zero wireframe stand-ins — every non-text visual must be planned here)*

| Slot | Asset / Visual Type | Source / Generation Plan | Styling Notes |
| :--- | :--- | :--- | :--- |
| `<e.g., User Portrait / Camera Feed>` | Real photo (`image-generator`) | `projects/<slug>/assets/<file>.jpg` | `image.place` mode `fill` |
| `<e.g., Location Map>` | Styled muted map | Generated/composed real-feel map + pin + soft geofence ring | Never 5 gray rectangles |
| `<e.g., KPI Breakdown>` | Micro data-viz | Stacked progress bar / sparkline / shift timeline | Tabular numbers + semantic legend |
| `<e.g., UI Icons>` | Crisp 24px SVG (`file.import`) | `Icon/*` on `Components` | `constraints: scale`, dual-weight active/inactive |

## Reusable Component Candidates (Extracted/Used in Phase 4)
| Element | Reusable Component? | Variants / Properties Needed |
| :--- | :--- | :--- |
| `<e.g., Primary CTA>` | Yes (`Button`) | `Variant=...`, `Size=...`, `Label` |
| `<e.g., Status Indicator>` | Yes (`StatusBadge`) | `Tone=...`, `Label` |
| `<e.g., Data Row / Card>` | Yes (`<Name>`) | `<Properties>` |
| `<e.g., Navigation>` | Yes (`<NavName>`) | `ActiveTab=...` |

## States & Edge Cases
- **Default**: `<Populated realistic state>`
- **Empty**: `<Helpful first-run state with clear next action>`
- **Loading**: `<Clean skeleton matching surface rhythm>`
- **Error / Limit**: `<Actionable recovery state>`

## Dual-Axis Acceptance Checks
- [ ] **Technical Hygiene**: `design.audit` passes with `0 high` findings, contrast `>= 4.5:1`, touch targets `>= 44×44px`, zero font-fallback warnings.
- [ ] **Anti-Clutter / Anti-Slop**: Zero cardception, zero muddy uncalibrated effects, zero bare wireframe placeholders.
- [ ] **Craft & Anti-Flatness**: Clear `< 1s` focal point (squint test), domain-authentic materiality/depth, realistic visual anchors, portfolio-grade finish.
