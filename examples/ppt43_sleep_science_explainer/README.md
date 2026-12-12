# Why Do We Sleep? — Public Science Explainer (4:3)

A 15-slide English 4:3 (`ppt43`, `1024 × 768`) public-science explainer deck built end-to-end on the **PPT Master v6.11.0 Default Generate** pipeline (`Strategist → Image_Generator → Executor → Verify Charts → Speaker Notes → Customize Animations → Export`) using the bundled `science-explainer` Style workspace.

## Overview & Pipeline Provenance

| Attribute | Value |
|---|---|
| **Canvas** | `ppt43` (`viewBox="0 0 1024 768"`, 4:3) |
| **Slide Count** | 15 slides |
| **Language** | English (`en-US`) throughout slides, speaker notes, `design_spec.md`, and `README.md` |
| **Style Workspace** | `skills/ppt-master/templates/styles/science-explainer/` (`library`, installed to `templates/design_spec.style.science-explainer.md`) |
| **Mode & Visual Style** | `custom` (`mode_references: instructional`, `visual_style_references: paper-cut`) |
| **Image Rendering** | `custom` (`paper-cut, vector-illustration`, generated via Gemini Nano Banana 3 through `image_gen.py --manifest`) |
| **Icons** | `phosphor-duotone` (22 curated synced icons, 36 placements across 15 slides) |
| **Typography** | `Trebuchet MS` (Titles / Display / Hero Numbers) + `Segoe UI` (Body / Annotations / Tables) |

## Grounded Fact Base (`sources/`)

Every figure, mechanism, and caveat traces directly to the archived research pair `sources/sleep_science_research.md` and `sources/sleep_science_research.facts.json` (`F001`–`F016`):

- **Settled Consensus**: NHLBI/NIH life-stage duration ranges (`F002`), AASM & SRS (2015) and CDC 7+ hr adult floor (`F001`, `F016`), CDC 2022 U.S. adult insufficient-sleep rates (30% Vermont – 46% Hawaii, 37% men, 39% ages 45–64, stable 2013–2022, scoped explicitly to U.S. adults, `F003`), StatPearls adult sleep stage shares & 90–110 min cycle trends (`F004`, `F005`, hypnogram explicitly labeled as an illustrative schematic), StatPearls ~5-hr caffeine half-life & A1/A2a/A2b/A3 antagonism (`F006`), NIGMS/NIH SCN–melatonin circadian clock (`F012`), and NHTSA 2017 drowsy-driving safety toll with explicit police-report underestimation caveat (`F011`).
- **Mainstream Models**: Borbély et al. (2016) Two-Process Model with explicit analogy breaking point (`F015`), Basheer et al. (2004) extracellular adenosine homeostasis (`F007`), and Rasch & Born (2013) slow-wave systems memory consolidation (`F010`).
- **Rare Genetic Exception**: UCSF / Fu Lab `DEC2` (P384R) natural short sleepers averaging ~6 hrs via orexin disinhibition (`F013`).
- **Controlled Myth Testing**: Depner et al. (2019, *Current Biology*) weekend catch-up sleep failing to prevent metabolic dysregulation (`F014`).
- **Active Scientific Debate**: Xie et al. (2013, *Science*) vs. Miao et al. (2024, *Nature Neuroscience*) presented side by side with shared mouse-model boundaries (`F008`, `F009`).

## Visual Language & Fixed Semantic Color Coding

Following the `science-explainer` discipline, each color maintains one fixed explanatory job across all 15 slides (always paired with text labels or icons so color never encodes meaning alone):

- **Deep Night Indigo (`#1F3A5F`)** — Process S (homeostatic sleep pressure), adenosine buildup, and deep slow-wave N3 sleep.
- **Warm Solar Amber (`#C97A16`)** — Process C (circadian clock), daylight cues, SCN/melatonin timing, and rare genetic exceptions.
- **Terracotta Coral (`#C84B31`)** — REM sleep, caffeine receptor blockade, active scientific debate, analogy breaking points, and sleep-debt hazards.
- **Botanical Sage Teal (`#2A7B6F`)** — Settled health consensus, 7+ hour adult target, and slow-wave memory consolidation.
- **Warm Ivory Paper (`#FAF7F0`) & Cream Cardstock (`#F0E9DC`)** — Tactile matte paper backing sheets with soft inter-layer shadows (`paperShadow`).

## Native Craft & Carrier Receipt

- **4 Calibrated Native PowerPoint Charts** (`data-pptx-replace-with="chart"`, verified via `svg_position_calculator.py`, 100% SVG-first parity):
  - Slide 02: Clustered horizontal bar (`p02-sleep-age-chart`, NHLBI life-stage ranges)
  - Slide 03: Vertical column chart with per-point emphasis colors (`p03-us-short-sleep-chart`, CDC 2022 U.S. rates)
  - Slide 05: Marked line decay curve (`p05-caffeine-decay-chart`, modeled ~5-hr caffeine half-life)
  - Slide 08: Doughnut composition chart (`p08-sleep-stage-share`, adult night stage proportions)
- **2 Native Semantic Tables** (`ppt-master.semantic-table.v2`, 100% cell/fill/border parity):
  - Slide 13: Myths vs. Controlled Evidence comparison matrix (`p13-myths-evidence-table`)
  - Slide 14: Four-Tier Scientific Certainty Map (`p14-certainty-map-table`)
- **48 Native Office Preset Shapes** (`preset_shape_svg.py`) across 10 distinct contours (`round2SameRect`, `snip1Rect`, `foldedCorner`, `chevron`, `homePlate`, `downArrow`, `snip2DiagRect`, `snip2SameRect`, `plaque`, `octagon`).
- **3 Bespoke Paper-Cut AI Illustrations** (`images/image_prompts.json`):
  - `images/cover_sleep_night.jpg` (`2336×1752`, 4:3, used full-bleed on Slide 01 and cropped editorial window on Slide 15)
  - `images/circadian_clock_cut.png` (`1024×1024`, transparent RGBA, Slide 06)
  - `images/memory_transfer_cut.png` (`1024×1024`, transparent RGBA, Slide 10)
- **Full Speaker Notes & Pedagogical Motion**:
  - Conversational public-science notes in `notes/total.md` split 1:1 into `notes/01_cover.md` … `notes/15_closing_return.md`.
  - Validated `animations.json` (0 errors) featuring sequential causal reveals and 3 deterministic cross-slide **Morph** pairs: `morph-process-s-bar` (`P04 → P05`), `morph-process-c-wave` (`P06 → P07`), and `morph-stage-legend` (`P08 → P09`).

## Exports & Quality Verification

- **SVG Quality Gate**: `svg_quality_checker.py --canonical-authoring --stage final --json` — **15/15 passed (100%)**, `blocking=0`, `introduced=0`, `warnings=0`, `errors=0`.
- **Standard DrawingML Export**: `exports/ppt43_sleep_science_explainer.pptx` (`6.6 MB`) — `[POSTFLIGHT] status=passed quality_gate=passed slides=15 warning_categories=0`.
- **Native Charts & Tables Export**: `exports/ppt43_sleep_science_explainer_native_charts_tables.pptx` (`6.6 MB`) — `[POSTFLIGHT] status=passed quality_gate=passed slides=15 warning_categories=0`.

## Regeneration Commands

Run from `/root/ppt-master`:

```bash
PROJECT=/root/ppt-master/projects/sleep_science_explainer_2026_ppt43_20261212
SKILL=/root/ppt-master/skills/ppt-master

python3 "${SKILL}/scripts/stamp_native_fallbacks.py" "${PROJECT}/svg_output" --write
python3 "${SKILL}/scripts/svg_quality_checker.py" "${PROJECT}" --canonical-authoring --stage final --json
python3 "${SKILL}/scripts/animation_config.py" validate "${PROJECT}"
python3 "${SKILL}/scripts/total_md_split.py" "${PROJECT}"
python3 "${SKILL}/scripts/finalize_svg.py" "${PROJECT}"
python3 "${SKILL}/scripts/svg_to_pptx.py" "${PROJECT}" -o "${PROJECT}/exports/ppt43_sleep_science_explainer.pptx"
python3 "${SKILL}/scripts/svg_to_pptx.py" "${PROJECT}" --native-charts-and-tables -o "${PROJECT}/exports/ppt43_sleep_science_explainer_native_charts_tables.pptx"
```
