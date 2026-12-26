# Four-Day Workweek (100-80-100) — Board Decision Memorandum

An 11-page A4 portrait (`1240×1754`) executive board decision memorandum built on the **PPT Master v6.11.0 Default Generate** pipeline (`design_spec.md` + `spec_lock.md`) using the bundled **`consulting-decision`** Style workspace. Designed for an executive committee at an illustrative, unnamed 200-person UK professional-services firm, it argues candidly and checkably—pairing empirical trial outcomes directly beside statistical caveats, null/negative studies, and professional-services failure modes—so the committee can vote on a gated, reversible 6-month staggered pilot.

## Project Overview

- **Pipeline**: Default Generate (`generate-pptx.md` Steps 1–7, `pptx_structure.mode: flat`, `template_reuse_scope: style`)
- **Installed Style Workspace**: `templates/design_spec.style.consulting-decision.md` (installed from `skills/ppt-master/templates/styles/consulting-decision/`)
- **Canvas & Typography**: A4 Print (`viewBox="0 0 1240 1754"`), Swiss-minimal concord `Arial, sans-serif` locked at ergonomic read-close print-memo scale (`24 px` body, ~11.5–12 pt on A4; 8 declared recurring roles `64 / 48 / 38 / 28 / 26 / 24 / 20 / 16 px`)
- **Language**: 100% English (`en-GB`) across slides, speaker notes, planning specs, and documentation
- **Image Strategy**: `none` (zero raster photos or AI illustrations—pure Swiss consulting typography, native data charts, semantic tables, Office preset shapes, and synced duotone icons)

## Evidence Sources & Provenance

All empirical claims trace strictly to the imported researched source pair under `sources/`:

- `sources/four_day_week_research.md` — Structured synthesis across 8 research gaps (UK 2022 pilot & 2024 follow-up, Iceland 2015–2019, Belgium 2022 Labour Deal, Portugal 2023–24 controlled pilot, Germany 2024 instrumented pilot, South Cambridgeshire District Council audit, Fraser of Allander economic critique, *Nature Human Behaviour* 2025, and UK ONS/Oxford Economics context)
- `sources/four_day_week_research.facts.json` — 72 verified external facts (`F001`–`F072`) across 27 sources

Empirical findings (`P03`–`P07`) are kept explicitly separate from illustrative pilot-design parameters, Wave 1 headcount bands, kill-gate numerical thresholds, and board governance motions (`P08`–`P11`, labelled `Scenario`).

## Native Craft & Quality Receipt

- **SVG Quality Gate (`--canonical-authoring --stage final --json`)**: 11/11 passed (100%), `blocking=0`, `introduced=0`, `warnings=0`, `errors=0`
- **Calibrated Native PowerPoint Charts (4, verified to `0.0 px` via `svg_position_calculator.py`)**:
  - `P03` — `uk-2024-adoption-status` (`chart/column_chart`)
  - `P04` — `uk-wellbeing-outcomes` (`chart/horizontal_bar_chart`)
  - `P06` — `portugal-controlled-shifts` (`chart/grouped_bar_chart`)
  - `P07` — `portugal-redesign-mechanics` (`chart/horizontal_bar_chart`)
- **Native Semantic Tables (3, `ppt-master.semantic-table.v2`)**:
  - `P05` — `intl-trial-ledger` (`table/comparison_matrix`)
  - `P08` — `option-evaluation-matrix` (`table/comparison_matrix`)
  - `P10` — `pilot-kill-criteria` (`table/metric_table`)
- **Office Native Preset Shapes (20 across 7 pages)**: `halfFrame ×1`, `homePlate ×8`, `leftBracket ×2`, `rightArrow ×4`, `chevron ×2`, `diamond ×3`
- **Synced Icons (33 uses across 18 `phosphor-duotone` assets)**: Project-local under `icons/phosphor-duotone/`
- **Speaker Notes**: Full per-slide executive boardroom briefing notes (`notes/total.md` split into `notes/01_cover.md`–`notes/11_board_decision.md`)
- **Animations & Morph (`animations.json`, validated with 0 errors)**: Restrained boardroom fades/wipes plus 4 deterministic cross-slide Morph transitions (`P01→P02`, `P05→P06`, `P09→P10`, `P10→P11`)

## Deliverables

- `exports/a4_four_day_week_decision_memo.pptx` — Standard DrawingML shape-based PPTX (`[POSTFLIGHT] status=passed quality_gate=passed slides=11 warning_categories=0`)
- `exports/a4_four_day_week_decision_memo_native_charts_tables.pptx` — Native PowerPoint Chart & Table edition (`[POSTFLIGHT] status=passed quality_gate=passed slides=11 warning_categories=0`)
- `svg_output/` — Authoring-source SVG slides (`01_cover.svg`–`11_board_decision.svg`)
- `svg_final/` — Self-contained browser/print preview SVGs with embedded icons and flattened text

## Regeneration Commands

Run from the repository root (`/root/ppt-master`):

```bash
# 1. Validate spec, lock, and SVG quality gate
python3 skills/ppt-master/scripts/project_manager.py validate projects/four_day_week_decision_memo_2026_a4_20261213
python3 skills/ppt-master/scripts/stamp_native_fallbacks.py projects/four_day_week_decision_memo_2026_a4_20261213/svg_output --write
python3 skills/ppt-master/scripts/svg_quality_checker.py projects/four_day_week_decision_memo_2026_a4_20261213 --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate projects/four_day_week_decision_memo_2026_a4_20261213

# 2. Split notes and build self-contained SVG previews
python3 skills/ppt-master/scripts/total_md_split.py projects/four_day_week_decision_memo_2026_a4_20261213
python3 skills/ppt-master/scripts/finalize_svg.py projects/four_day_week_decision_memo_2026_a4_20261213

# 3. Export both PPTX deliverables
python3 skills/ppt-master/scripts/svg_to_pptx.py projects/four_day_week_decision_memo_2026_a4_20261213 \
  -o projects/four_day_week_decision_memo_2026_a4_20261213/exports/a4_four_day_week_decision_memo.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py projects/four_day_week_decision_memo_2026_a4_20261213 --native-charts-and-tables \
  -o projects/four_day_week_decision_memo_2026_a4_20261213/exports/a4_four_day_week_decision_memo_native_charts_tables.pptx
```
