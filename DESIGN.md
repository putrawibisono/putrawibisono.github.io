# Design System (`DESIGN.md`)

## Visual World
- **Name:** DIN Technical Specification Sheet (`seed:29a03efc9b6215f2`, Option 1 approved comp `.impeccable/mocks/decision/model-pick.png` with user-pinned green accent steer).
- **Lineage:** German DIN / Braun industrial engineering specification manuals — stark chalk-white stock, carbon-black structural rules, sharp zero-radius geometry, high-authority neo-grotesk typography, and a single functional signal-green index accent.
- **Refuses:** Generic dark-mode glowing SaaS portfolios, rounded pill-badge grids, and warm-cream italic-serif AI-editorial templates (`Newsreader` / `IBM Plex` / terracotta).

## Color System (Light & Dark Modes)

| Semantic Token | Light Mode (DIN Chalk Stock) | Dark Mode (Carbon Spec Sheet) | Role |
| :--- | :--- | :--- | :--- |
| `--bg` / `--paper` | `#F8F8F6` | `#111512` | Primary reading ground |
| `--bg-subtle` / `--paper-tint` | `#ECECE7` | `#1A211C` | Table headers, shaded cells, SVG schematic background |
| `--bg-deep` / `--paper-deep` | `#E0E0D9` | `#232D26` | Recessed hover/secondary surface |
| `--ink` | `#141413` | `#EEF2EF` | Primary headings & body copy (18.1:1 Light / 16.3:1 Dark) |
| `--ink-secondary` | `#363633` | `#C2CDC5` | Supporting descriptions & table cells (11.2:1 / 11.1:1) |
| `--ink-muted` | `#575752` | `#8FA095` | Technical captions, dates, colophon (6.8:1 / 6.5:1) |
| `--signal` / `--rubric` | `#146B43` | `#47C784` | Left binding bar, active nav/filter, primary CTA, diagram highlights (6.1:1–9.0:1) |
| `--signal-hover` | `#0E4E30` | `#6EDAA0` | Interactive hover state |
| `--on-signal` | `#FFFFFF` | `#111512` | High-contrast text on `--signal` surfaces (6.4:1 / 9.0:1) |
| `--rule` | `#C5C5BE` | `#2B362E` | 1px inner table & section hairlines |
| `--rule-strong` | `#141413` | `#DCE4DE` | 1.5px–3px structural DIN frames & double dividers |

## Typography
- **Display (`--font-display`):** `Encode Sans Semi Condensed` (weights `600`, `700`, `800`) — selected via `impeccable font-match` pixel measurement (`capHeight 35.9px`, uppercase flush-left DIN display titles at `clamp(2.15rem, 4vw, 3.25rem)`).
- **Body & Tables (`--font-sans`):** `Public Sans` (weights `400`, `500`, `600`, `700`) — crisp neo-grotesk readability (`16px` base, `68ch` measure, `font-variant-numeric: tabular-nums`).
- **Technical Indices (`--font-mono`):** `JetBrains Mono` (weights `400`, `500`, `600`, `700`) — strictly for spec IDs (`PW-SPEC-01`), bracketed navigation codes (`[ 01 OVERVIEW ]`), dates, and contact addresses.

## Layout & Component Grammar
- **Left Binding Edge (`.din-binding-bar`):** Fixed `34px` full-height DIN Signal Green bar on desktop (`>= 960px`) with rotated `INDEX // REF: PW-SYS-2026`; collapses to an `8px` top signal bar on mobile.
- **Double-Rule Top Masthead (`.din-masthead`):** `3px` top rule + `2px` bottom rule housing brand identity (`PUTRA WIBISONO` / `DATA & MATERIALS SYSTEMS ENGINEERING`), bracketed horizontal navigation (`[ 01 OVERVIEW ]`–`[ 06 CONTACT ]`), direct email (`putra_wibisono@berkeley.edu`), and Light/Dark surface toggle.
- **3-Column Ruled Specification Table (`.din-spec-grid`):** Full-width bordered grid with `--bg-subtle` column headers (`COL 01 / TESLA`, `COL 02 / RIVIAN & ATOM SCIENCE`, `COL 03 / CREDENTIALS & OPERATIONS`) and `5px` square signal-green list markers.
- **Featured Specification Band (`.din-featured-spec`):** Separated by a heavy double structural rule (`.din-double-rule`), pairing a 3-row ruled metadata table with a primary signal-green CTA (`READ SPECIFICATION PW-01`) using a crisp inline SVG arrow icon and a quick-jump archive strip.
- **Browser Surfaces:** Custom `::selection` (`--signal` / `--on-signal`), `caret-color`, themed scrollbars, `2px` `:focus-visible` outlines, and `@media print` rules for `/cv/`.
- **Zero Stock Rasters:** All visual structure is semantic HTML/CSS and crisp vector SVG technical schematics (`SystemDiagram.astro`, `public/favicon.svg`, `public/og-card.svg`).
