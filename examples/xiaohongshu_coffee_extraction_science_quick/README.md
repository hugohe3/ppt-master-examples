# xiaohongshu_coffee_extraction_science_quick

- Canvas format: xiaohongshu (1242×1660, 3:4 portrait)
- Created: 20261209
- Runtime: Quick Generate from a bare topic; free design (no Design Spec or lock)
- Agent & models: authored by Antigravity; image generation by Google Gemini `gemini-nano-banana-3` (`thinking_level=MINIMAL`; 2K `3:4` vertical cover anchor + `reference_image` style-chained 2K `4:3` roast spectrum plate + `2048×2048` native RGBA `background="transparent"` 2×2 coffee botanical motif sheet)
- Mode / visual style: a seven-page Chinese vertical data-science carousel on specialty coffee flavor chemistry and extraction science — warm natural-history oat-milk paper (`#FBF6EE`), linen data cards (`#F2E8D8`), crisp hairline borders (`#D8C7AE`), espresso sepia ink (`#2B1D14`), caramel terracotta (`#B4532A`), botanical green (`#2F6F5E`), golden crema amber (`#C88A2E`), and water-mineral blue (`#2B6A8E`)
- Pages: cover with three SCA scientific anchors (18–22% Golden Cup Extraction Yield, 1.15–1.45% ideal filter TDS, 800+ volatile aromatic compounds), 180-second three-stage extraction kinetics line chart (acid → sweet → bitter), five brew methods TDS concentration bar chart (V60 1.35% through Espresso 9.50%), Maillard & caramelization roast spectrum from green beans to dark roast (150–230°C), four controllable extraction variables ranked by sensitivity (grind size, water temperature, brew ratio, water minerals), under- vs over-extraction sensory diagnosis & single-variable tuning mantra, and a save-worthy five-method parameter quick-reference table
- Sources: SCA Brewing Control Chart (18–22% EY, 1.15–1.45% TDS), SCA Water Quality Handbook targets, and publicly published specialty coffee chemistry literature, summarized in `sources/brief.md`
- Images (generated with Gemini `gemini-nano-banana-3`; prompts in `images/image_prompts.json`): two botanical watercolor & sepia-ink editorial plates (`hero_coffee_cover.jpg` at `1440×1920`, `scene_roast_spectrum.jpg` at `1920×1440`, JPEG q82) and four native-transparent RGBA botanical motif slices (`motif_v60_dripper.png`, `motif_espresso_crema.png`, `motif_coffee_cherry.png`, `motif_flavor_botanicals.png`, scaled to 2× maximum rendered size, unreferenced contact sheet removed)
- Native objects: two coordinate-verified editable charts (`02_extraction_kinetics.svg` three-series line chart, `03_brew_methods_tds.svg` five-method horizontal bar chart; both 0.0 px error), one seven-column native parameter table (`07_brew_params_table.svg`), and 15 authored native Office preset shapes (`plaque`, `homePlate`, `foldedCorner`, `snip2SameRect`); `exports/` carries both the standard DrawingML deck and the `_native_charts_tables` edition
- Motion & Morph (`animations.json`): 35 click-free animated object groups across 7 pages (`after-previous` / `with-previous`, calm `entrance_fade`, `entrance_wipe`, and `entrance_float`) plus 7 deterministic Morph pairs across 5 consecutive transitions — the top spectrum progress slider (`roast-slider`) chained across Slides `02→03→04→05→06→07`, `v60-specimen` gliding from Slide `02→03`, and `crema-specimen` continuing from Slide `05→06`; Chinese speaker notes on all 7 pages

## Directories

- `svg_output/`: editable raw SVG slides (`1242×1660`, `lang="zh-CN"`, `flat`)
- `svg_final/`: self-contained SVG visual previews (19 icons and 12 media placements embedded)
- `images/`: optimized runtime image pool (`hero_coffee_cover.jpg`, `scene_roast_spectrum.jpg`, 4 transparent RGBA PNGs, and `image_prompts.json` / `.md`)
- `icons/`: project icon subset (`tabler-outline`)
- `notes/`: per-slide Chinese speaker notes and `total.md`
- `sources/`: reference brief (`brief.md`)
- `analysis/`: `image_analysis.csv`
- `animations.json`: click-free per-object animations and deterministic Morph pairing sidecar
- `exports/`: final native DrawingML PPTX deliverables (standard and `_native_charts_tables`)

## Regenerate the PPTX

```bash
# 1. Final SVG quality gate (writes the report read by the exporter)
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --canonical-authoring --stage final --json

# 2. Standard native DrawingML PPTX (with speaker notes, animations, and Morph)
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes -o <this_dir>/exports/xiaohongshu_coffee_extraction_science_quick.pptx

# 3. Native editable chart & table edition
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes --native-charts-and-tables -o <this_dir>/exports/xiaohongshu_coffee_extraction_science_quick_native_charts_tables.pptx
```
