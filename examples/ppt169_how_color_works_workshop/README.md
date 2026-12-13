# How Color Works: 90-Minute Hands-On Workshop

A 14-slide 16:9 (`1280×720`) interactive hands-on workshop deck built on **PPT Master v6.11.0** using the **Default Generate** pipeline and the bundled `workshop-teaching` Style workspace (`templates/design_spec.style.workshop-teaching.md`).

## Visual Direction — Quiet Optical-Lab Workshop Grid

Every slide uses a deliberately achromatic warm-paper studio canvas (`#FAF8F4` / `#F0EDE6`, charcoal ink `#1D2024`, muted warm-gray rules `#D8D2C5`) with editorial specimen typography (`Cambria` + `Segoe UI` + `Consolas`) and `tabler-outline` line icons. Saturated color appears strictly inside optical demonstrations, data encodings, contrast specimens, and museum artwork so participants evaluate color phenomena without ambient chromatic bias. Both timed exercises (`Slide 09` and `Slide 12`) switch into an unmistakable cobalt-framed Studio Lab workbench layout.

## Deck Architecture (14 Slides · 90 Minutes)

| # | Slide | Module / Role | Key Visual & Native Carriers |
|---|---|---|---|
| 01 | **How Color Works** | Cover (`anchor`) | Bespoke AI optical prism dispersion plate (`cover_prism_optics.jpg`) |
| 02 | **Four Modules from Light Physics to Accessible Palettes** | Roadmap & Warm-Up (`breathing`) | 4 sequential Office native `homePlate`/`chevron` stages + 3-min poll |
| 03 | **Visible Light Is a Soft Band Around 380–700 nm** | Module 01 (`dense`) | Calibrated spectrum strip + UV/IR native arrows + Fact vs. Cutoff comparison |
| 04 | **Three Retinal Cone Types Build Trichromatic Vision** | Module 01 (`dense`) | Transparent AI eye diagram + **Native Chart #1** (`column_chart`, S/M/L peaks) + Morph Pair 1 |
| 05 | **Screens Add Light from Black; Print Subtracts from White** | Module 02 (`dense`) | Twin RGB/CMY optical Venn plates + `leftRightArrow` + **Native Table #1** (`comparison_matrix`) |
| 06 | **Identical HSL Lightness Hides a 12.8× Brightness Gap** | Module 02 (`dense`) | **Native Chart #2** (`column_chart`, WCAG luminance at HSL L=50%) + **Native Formula #1** (OMML) |
| 07 | **Your Eye Never Reads a Hex Code in Isolation** | Module 02 (`breathing`) | Live Simultaneous Contrast illusion (`#8A857C`) + click-reveal proof bridge + Morph Pair 2 |
| 08 | **Harmony Wheels Are Conventions—Weight Carries Works** | Module 02 (`dense`) | Met Museum CC0 Hokusai *The Great Wave* (`hokusai_great_wave.jpg`) + pixel-measured 5-color weight bar |
| 09 | **Lab 1 · Diagnose and Repair a Failing Dashboard Palette** | Studio Lab 01 (`anchor`) | 10-min pair exercise: rainbow/contrast/CVD defects + click-reveal repair |
| 10 | **1 in 12 Men Have Red-Green CVD—Never Rely on Hue Alone** | Module 03 (`dense`) | **Native Chart #3** (`horizontal_bar_chart`, CVD rates) + deuteranopia vs. dual-coded simulation |
| 11 | **WCAG Contrast Measures Luminance Ratios, Not Taste** | Module 03 (`dense`) | **Native Formula #2** (OMML) + verified contrast swatches + **Native Table #2** (`record_table`) |
| 12 | **Lab 2 · Audit and Fix Four Bugs in a Live UI Card** | Studio Lab 02 (`anchor`) | 12-min UI audit: 4 exact ratio violations + click-reveal repaired card + Morph Pair 3 |
| 13 | **Ship Reliable Palettes with 60-30-10 & Uniform Ramps** | Module 04 (`dense`) | True-scale 60-30-10 diagram + rainbow vs. uniform scientific colormaps + 4 pre-ship checks |
| 14 | **Three Habits to Keep & Six Free Tools to Bookmark** | Closing (`breathing`) | Transparent studio swatch deck & loupe + 6 live native PowerPoint hyperlinks |

## Exports & Quality Verification

- **Standard DrawingML PPTX**: `exports/ppt169_how_color_works_workshop.pptx` (`[POSTFLIGHT] status=passed quality_gate=passed slides=14 warning_categories=0`)
- **Native Charts & Tables PPTX**: `exports/ppt169_how_color_works_workshop_native_charts_tables.pptx` (`[POSTFLIGHT] status=passed quality_gate=passed slides=14 warning_categories=0`)
- **Final Quality Gate**: `svg_quality_checker.py --canonical-authoring --stage final --json` — **14/14 passed (100%)**, 0 errors, 0 blocking findings, 0 introduced warnings.
- **Speaker Notes**: Full 90-minute facilitator guide in `notes/total.md` and `notes/01_*.md`–`14_*.md`.
- **Pedagogical Motion**: Validated `animations.json` (0 errors) featuring facilitator click-reveals on live illusions and lab debriefs plus 3 deterministic cross-slide Morph pairs (`P03→P04`, `P06→P07`, `P11→P12`).

## Sources & Image Provenance

All wavelengths, photoreceptor counts, luminance equations, CVD statistics, WCAG 2.1/2.2 thresholds, color-harmony historiography, and live tool URLs are strictly grounded in `sources/how_color_works_research.md` and `sources/how_color_works_research.facts.json` (`F001`–`F036`). Public-domain museum artwork provenance is recorded in `images/image_sources.json` (Katsushika Hokusai, *Under the Wave off Kanagawa*, c. 1830–32, The Metropolitan Museum of Art Open Access CC0 via Wikimedia Commons), and bespoke optical studio illustrations are tracked in `images/image_prompts.json`.
