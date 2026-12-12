# Heatline Seed Pitch (`ppt169_heatline_seed_pitch`)

A 15-slide 16:9 (`1280×720`) investor-grade seed pitch deck built end-to-end on the **PPT Master v6.11.0 Default Generate** pipeline using the bundled **`investor-pitch`** Style workspace.

## Sources & Illustrative-Figures Disclosure

- **Verified external market, policy, workforce & software-pricing evidence** (`sources/heatline_pitch_research.md` + `sources/heatline_pitch_research.facts.json`, Fact IDs `F001–F036`): primary public figures from the IEA (*Global Energy Review 2025/2026*, *Heat Pump Monitor 2026*), European Commission (*Energy*, *recast EPBD Art. 17(15)*), EHPA, Nesta (*The Heat Pump Installer Gap* & UK installer survey `n=345`), GOV.UK / Ofgem (*Boiler Upgrade Scheme* to 31 July 2026), MCS Certified (250,000 certified installations, Feb 2026), IRS (*Public Law 119-21*, Section 25C expiry after 31 Dec 2025), and Jobber published list pricing.
- **Strict separation of fictional vs. verified figures**: **Heatline** (the company), its product architecture and blueprint schematic, founding team and advisors, customer count, traction curve, ARR, pilots, pipeline, branch ACV, unit economics, market-sizing derivations, go-to-market channel metrics, financial projections, and £4.2M seed ask are **fictional** and explicitly marked **"Illustrative"** on every slide carrying them and throughout the speaker notes.

## Style & Design System

- **Style Workspace**: Installed library workspace `skills/ppt-master/templates/styles/investor-pitch/` (`templates/design_spec.style.investor-pitch.md`), `pptx_structure.mode: flat`, `template_reuse_scope: style`.
- **Visual Direction**: *Warm Architectural Ledger* (`narrative` + `pyramid` mode; `editorial` + `blueprint` visual style; `corporate-photo` + `editorial` AI photography). Warm architectural paper (`#FAF6EF` / `#EFE8DC`), deep midnight Prussian ink (`#142238`) with dark-field bookends on Cover (P01) and The Ask (P13), rare thermal-ember accent (`#D4551B`) reserved strictly for decisive evidence and the ask, and alpine green (`#256B5B`) for policy and gross-margin contrasts.
- **Typography**: `Segoe UI` (Title/Display) + `Calibri` (Body/Footnote) + `Consolas` (Data/Blueprint Annotations).

## Native Craft Receipt

- **Slides**: 15 (`01_cover.svg` – `15_appendix_funds_kpis.svg`), 100% English throughout, 0 quality errors, 0 blocking findings, 0 warnings (`svg_quality_checker.py --canonical-authoring --stage final --json`).
- **Native PowerPoint Charts (5, coordinate-verified via `svg_position_calculator.py`)**:
  - `P02` `p02-eu-installations` (`chart/column_chart`): EU annual installations 2022–2025 (2.80M → 2.70M → 2.11M → 2.34M).
  - `P03` `p03-uk-engineers` (`chart/column_chart`): UK qualified heat-pump engineers needed (3k → 27k → 62k).
  - `P06` `p06-arr-trajectory` (`chart/line_chart`): Illustrative full-history quarterly live ARR (Q1'25–Q3'26).
  - `P07` `p07-branch-economics` (`chart/waterfall_chart`, ChartEx): Illustrative annual contribution bridge per branch (£16.0k ACV → £13.3k / 83% GM).
  - `P12` `p12-arr-projection` (`chart/stacked_bar_chart`): Illustrative 24-month quarterly ARR build (£0.68M → £3.20M).
- **Native Semantic Tables (4, `ppt-master.semantic-table.v2`)**:
  - `P08` `p08-market-sizing` (`table/record_table`): Bottom-up TAM/SAM/SOM derivation separating real anchors from illustrative spend.
  - `P09` `p09-competition-matrix` (`table/comparison_matrix`): Honest category comparison across buying axes.
  - `P14` `p14-evidence-ledger` (`table/record_table`): Appendix A verified external evidence ledger (`F001–F034`).
  - `P15` `p15-use-of-funds` (`table/metric_table`): Appendix B illustrative use of funds & milestone gates.
- **Office Native Preset Shapes (20)**: `snip1Rect` ×10, `homePlate` ×4, `chevron` ×3, `downArrow` ×2, `rightArrow` ×1 (via `preset_shape_svg.py`).
- **Icons**: 19 placements from a synced 18-icon `tabler-outline` (`stroke_width: 2`) project pool.
- **Bespoke Imagery**: 4 cohesive AI editorial photographs generated via `image_gen.py --manifest` and optimized as progressive JPEGs (`q84`, ≤1920 px, ~1.05 MB combined).
- **Motion & Narration**: Restrained institutional `animations.json` (0 validation errors) featuring 3 deterministic cross-slide Morph pairs (`P03→P04`, `P06→P07`, `P12→P13`) plus complete per-slide founder pitch speaker notes (`notes/total.md` + `notes/01_cover.md`–`15_appendix_funds_kpis.md`).

## Deliverables & Regeneration Commands

- Standard DrawingML PPTX: `exports/ppt169_heatline_seed_pitch.pptx`
- Native Editable Charts & Tables PPTX: `exports/ppt169_heatline_seed_pitch_native_charts_tables.pptx`

```bash
# 1. Validate final SVGs and write quality gate report
python3 skills/ppt-master/scripts/svg_quality_checker.py projects/heatline_seed_pitch_2026_ppt169_20261212 --canonical-authoring --stage final --json

# 2. Validate custom animation & Morph sidecar
python3 skills/ppt-master/scripts/animation_config.py validate projects/heatline_seed_pitch_2026_ppt169_20261212

# 3. Split speaker notes & build self-contained SVG preview
python3 skills/ppt-master/scripts/total_md_split.py projects/heatline_seed_pitch_2026_ppt169_20261212
python3 skills/ppt-master/scripts/finalize_svg.py projects/heatline_seed_pitch_2026_ppt169_20261212

# 4. Export standard and native-charts-and-tables PPTX deliverables
python3 skills/ppt-master/scripts/svg_to_pptx.py projects/heatline_seed_pitch_2026_ppt169_20261212 \
  -o projects/heatline_seed_pitch_2026_ppt169_20261212/exports/ppt169_heatline_seed_pitch.pptx

python3 skills/ppt-master/scripts/svg_to_pptx.py projects/heatline_seed_pitch_2026_ppt169_20261212 \
  --native-charts-and-tables \
  -o projects/heatline_seed_pitch_2026_ppt169_20261212/exports/ppt169_heatline_seed_pitch_native_charts_tables.pptx
```
