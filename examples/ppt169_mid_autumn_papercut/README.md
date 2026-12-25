# ppt169_mid_autumn_papercut

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: Classical Chinese textual records (*Mengliang Lu*, *Dongjing Menghua Lu*, *Huainanzi*, *Lingxian*, *Youyang Zazu*, Su Shi 1076), GB/T 19855—2023 mooncake national standard, State Council ICH registry & holiday regulations, and 2024 tourism/industry data compiled in `sources/mid_autumn_research.md` + `.facts.json`
- Style: 4-act layered paper-cut shadow-box on deep indigo night `#131A33` (`#1E2748`/`#26305A` raised paper layers, `#E8B04B` moonlight gold, `#D4453A` cinnabar red, `#7FA8C9` moonlight slate-blue, `#F2ECE0` rice paper) with a continuous waxing moon arc from `P01` crescent to `P16` centered full moon, soft outer drop-shadow filters, deep-night gradients, and all 36 reused cut-paper assets (zero AI re-generation)
- Language: Chinese throughout (`zh-CN`, `KaiTi, Georgia` headings & classical quotes + `Microsoft YaHei, Arial` body + `Georgia` hero numerals)
- Native objects: 1 native comparison matrix table (`P09` GB/T 19855—2023 five mooncake schools aligned with cut-paper mooncakes), 1 native horizontal bar chart with embedded Excel workbook (`P15` seven statutory holiday lengths), 1 Boolean `subtract` circular lunar shadow-box aperture (`P02`), and 100 native Office presets & bound connectors (`84` expressive presets + `16` connectors); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 7 deterministic adjacent-page Morph transitions (`11` paired `!!` moon/cloud/mold layers gliding between scenes), gentle lantern-light animations (`animations.json`), and conversational Chinese storytelling speaker notes across all 16 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
