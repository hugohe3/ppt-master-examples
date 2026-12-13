# Every Day Counts: Chronic Absenteeism Reduction Proposal

A 14-slide, 16:9 (`1280×720`) executive board proposal rebuilt on the **PPT Master v6.11.0 Default Generate** pipeline using the bundled `solution-proposal` Style workspace (`warm-civic-editorial` direction: warm daylight ivory/stone `#FAF8F4` / `#F1EDE4`, civic slate-teal `#173B47`, sunrise amber `#C87A19`, terracotta risk `#C44536`, sage recovery `#2C6E58`; `Cambria` display & hero numerals + `Segoe UI` body & data).

---

## Deliverables

| Deliverable | Path | Size | Postflight |
|---|---|---|---|
| **Standard Native DrawingML PPTX** | `exports/ppt169_every_day_counts_proposal.pptx` | 636 KB | `status=passed`, `quality_gate=passed`, `slides=14`, `warning_categories=0` |
| **Native Charts & Tables PPTX** | `exports/ppt169_every_day_counts_proposal_native_charts_tables.pptx` | 656 KB | `status=passed`, `quality_gate=passed`, `slides=14`, `warning_categories=0` |
| **Canonical Authoring SVGs** | `svg_output/01_cover.svg` – `14_decision_next_step.svg` | 14 slides | `svg_quality_checker --canonical-authoring --stage final`: **14/14 (100%)**, 0 errors, 0 blocking, 0 introduced warnings |
| **Finalized Standalone SVGs** | `svg_final/01_cover.svg` – `14_decision_next_step.svg` | 14 slides | 28 embedded icons, 3 embedded JPEG photos, flattened text; visually inspected at 1280 px PNG |
| **Speaker Notes** | `notes/total.md` + `notes/01_cover.md` – `14_decision_next_step.md` | 14 slides | Full English superintendent/board presenter narration |
| **Motion & Morph Config** | `animations.json` | 3 Morph pairs | `animation_config.py validate`: **0 errors** |

---

## Sources & Illustrative Disclosure

- **Verified External Evidence (`sources/`)**:
  - `nyc_citywide_attendance_2016_2023.csv` — NYC DOE school-level attendance dataset (1,526–1,554 schools, student-weighted All Grades & unsuppressed grade-band aggregates, 2018–19 through 2022–23).
  - `nyc_district_attendance_2016_2021.csv` — NYC DOE 33-district attendance dataset (Geographic Districts 1–32 + District 75, student-weighted aggregates, 2016–17 through 2020–21).
  - `ERIC_ED617466_chronic_absenteeism_essa.md` — Healthy Schools Campaign & Attendance Works ESSA brief on health-driven chronic absenteeism, OCR 2013–14 baselines, Title I eligibility, and three-tier MTSS interventions.
  - `Working_together_to_improve_school_attendance_GOVUK.md` — UK Department for Education statutory attendance guidance emphasizing support-first problem-solving and whole-system governance.
- **Explicit Illustrative Boundary**: **Lantern Education Partners** (vendor), **Riverbend Unified** (prospective client district), and all commercial pricing (`$185K` / `$390K` / `$540K`), team FTEs, 12-month milestone dates, exclusions, and modeled recovery figures (`36.0% → 24.5%`, `−11.5 pp`) are fictional proposal terms and are explicitly labeled **`Illustrative`** on every slide carrying them.

---

## Slide Outline & Showcase Objects

| # | Slide | Key Visual / Native Feature |
|---|---|---|
| 01 | `01_cover.svg` | Editorial warm civic cover, bespoke sunlit classroom photo (`cover_sunlit_classroom.jpg`), `homePlate` badge |
| 02 | `02_executive_summary.svg` | Problem-to-proposal executive brief, `downArrow` preset, **Morph Pair 1 source** (`!!nyc-hero-card`) |
| 03 | `03_nyc_multiyear_trend.svg` | **Native Chart #1** (`line_chart`, 7-year NYC student-weighted chronic absence), **Morph Pair 1 target** |
| 04 | `04_grade_risk_profile.svg` | **Native Chart #2** (`column_chart`, 2018–19 vs. 2022–23 grade bands), interlocking `homePlate`/`chevron` milestones |
| 05 | `05_school_equity_dispersion.svg` | **Native Chart #3** (`stacked_column`, NYC school severity shift across 1,554 schools) + 33-district spread & OCR multipliers |
| 06 | `06_root_causes_essa.svg` | Four `snip1Rect` root-cause diagnostic panels + ESSA federal reporting & Title I funding banner |
| 07 | `07_three_tier_pivot.svg` | Bespoke welcoming school threshold photo (`school_morning_threshold.jpg`), **Morph Pair 2 sources** (`!!tier-1/2/3-band`) |
| 08 | `08_tiered_intervention_matrix.svg` | **Morph Pair 2 targets** (`!!tier-1/2/3-band`) + **Native Semantic Table #1** (`essa-tiered-intervention-table`) |
| 09 | `09_shared_governance.svg` | **Morph Pair 3 sources** (`!!phase-1..4-chevron`, `homePlate`/`chevron` presets) + 4 shared-governance pillars |
| 10 | `10_delivery_roadmap.svg` | **Morph Pair 3 targets** (`!!phase-1..4-chevron`) + **Native Semantic Table #2** (`implementation-milestones-table`) |
| 11 | `11_commercial_options.svg` | **Native Semantic Table #3** (`investment-options-table`) + Explicit Exclusions & ESSA Title I alignment cards |
| 12 | `12_modeled_recovery_bridge.svg` | **Native Chart #4** (ChartEx `waterfall_chart`, illustrative `36.0% → 24.5%` bridge) + explicit modeling assumptions |
| 13 | `13_risks_and_dependencies.svg` | Four delivery risk & safeguard rows + `foldedCorner` scope/boundary ledger |
| 14 | `14_decision_next_step.svg` | Recommended board motion, 3 `homePlate` launch-window tags, evidence provenance, family welcome photo (`family_community_welcome.jpg`) |

---

## Asset & Carrier Summary

- **Native Objects**: 4 calibrated charts (`line`, clustered `column`, stacked `column`, ChartEx `waterfall`, all verified to `0.0 px`), 3 semantic tables (`ppt-master.semantic-table.v2`).
- **Native Presets**: 21 Office preset shapes (`chevron ×8`, `homePlate ×7`, `snip1Rect ×4`, `downArrow ×1`, `foldedCorner ×1`).
- **Icons**: 28 synced `tabler-outline` vector icons (`stroke-width="2"`).
- **Bespoke Photography**: 3 cohesive `864×1152` JPEG (q84) images generated via `image_gen.py --manifest` (`cover_sunlit_classroom.jpg`, `school_morning_threshold.jpg`, `family_community_welcome.jpg`).
- **Motion**: 3 focal-subject Morph transitions (`02→03`, `07→08`, `09→10`) + restrained entrance choreography.
