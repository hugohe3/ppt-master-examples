# a4_solid_state_battery_whitepaper_quick

- Canvas format: a4 (1240×1754, portrait print)
- Created: 20261209
- Runtime: Quick Generate from a topic brief; free design (7 pages, Simplified Chinese `zh-CN`)
- Agent & models: authored by Antigravity; image generation by Google Gemini `gemini-nano-banana-3` (MINIMAL thinking)
- Mode / visual style: modern energy-engineering whitepaper editorial look on warm technical paper-white (`#F7F9FC`) and crisp cards (`#FFFFFF`, hairline `#D9E2EC`), anchored by deep graphite ink (`#102033`), solid-electrolyte cobalt blue (`#1D5FD6`), lithium-ion teal (`#0E8A7E`), and copper-foil amber (`#C86D2D`), paired with `SimHei` / `Microsoft YaHei` typography and 22 `tabler-outline` technical icons
- Pages: A4 engineering whitepaper cover (`400–500 Wh/kg`, `>250–300°C`, `2027–2030`), cell mass & volumetric energy-density generational evolution, four solid-electrolyte routes comparison matrix (sulfide, oxide, polymer, halide), solid-solid interface impedance & lithium dendrite suppression, four core materials & constant-pressure module anatomy, intrinsic safety & 2025–2032 BOM cost-down levers, and 2026–2032 global industrialization roadmap & three selection principles
- Images (generated with Gemini `gemini-nano-banana-3`, compressed for gallery delivery): six cohesive 3D clean-room engineering assets — A4 portrait cover cutaway (`hero_ssb_cover.jpg`, 1440×1920), reference-chained scientific interface cross-section (`scene_electrolyte_interface.jpg`, 1920×1440), and four native-transparent RGBA material/module specimens sliced from a 2048×2048 2×2 sheet (`comp_sulfide_crystal.png`, `comp_oxide_ceramic.png`, `comp_li_metal_anode.png`, `comp_pouch_module.png`; parent sheet omitted from delivery), all documented in `images/image_prompts.json`
- Native objects: two coordinate-verified native charts (`ssb-energy-density-chart` dual-axis combo column+line chart on Slide 02, `ssb-bom-cost-curve` dual-series line chart on Slide 06, both 0.0 px error via `svg_position_calculator.py`), one 6-column native semantic comparison table (`electrolyte-routes-table` on Slide 03, `ppt-master.semantic-table.v2`), and 18 authored native Office preset shapes (`snip1Rect` ×7, `chevron` ×5, `rightArrow` ×3, `homePlate` ×2, `foldedCorner` ×1); `exports/` carries both the standard DrawingML edition and the `_native_charts_tables` edition
- Custom object animations (50 animated groups across 7 slides) and five deterministic Morph transitions (7 forced object pairs: chapter progress rail `chapter-rail-indicator` chaining continuously across Slides 02→07, `morph-sulfide-specimen` expanding from Slide 04→05, and `morph-module-specimen` transitioning from Slide 05→06); full Chinese speaker notes (`notes/total.md` + 7 per-slide files)

## Directories

- `svg_output/`: authored SVG slides (native-export source)
- `svg_final/`: self-contained preview SVGs (icons and images embedded for gallery viewing)
- `icons/`: project icon pool (`tabler-outline`)
- `images/`: delivery-compressed images plus `image_prompts.json` / `image_prompts.md`
- `notes/`: Chinese speaker notes (`total.md` and per-slide `.md`)
- `analysis/image_analysis.csv`: image dimensions inventory
- `animations.json`: slide transitions, deterministic Morph pairs, and per-object animations
- `exports/`: standard DrawingML PPTX and `--native-charts-and-tables` PPTX

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes -o <this_dir>/exports/a4_solid_state_battery_whitepaper_quick.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes --native-charts-and-tables -o <this_dir>/exports/a4_solid_state_battery_whitepaper_quick_native_charts_tables.pptx
```
