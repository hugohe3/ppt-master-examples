# ppt169_chinese_mortise_tenon_architecture_quick

- Canvas format: ppt169 (1280×720)
- Created: 20261209
- Runtime: Quick Generate from a bare topic; free design
- Agent & models: authored by Antigravity; image generation by Google Gemini gemini-nano-banana-3 (MINIMAL thinking)
- Mode / visual style: an eight-page Chinese architectural surveying & structural-design monograph on traditional mortise-and-tenon joinery and *Yingzao Fashi* timber aesthetics — warm archival cedar rice paper (`#F5EFE4`), warm ivory plate cards (`#FCF9F3` with `#DDD3C2` hairlines), architectural charcoal ink (`#1E1B18`), Forbidden City cinnabar lacquer (`#B63B2E`), nanmu warm gold (`#B97B2B`), and celadon stone green (`#2F5D58`)
- Pages: cover with three millennium structural anchors (nail-free flexible frame, 67.31 m Yingxian Wooden Pagoda with 54 dougong types, Northern Song *Yingzao Fashi* eight-grade modulus), "overcoming rigidity with flexibility" structural philosophy and vector force-transfer diagram, four classic 3D exploded joinery specimen plates (dovetail, sliding dovetail batten, shouldered mitered leg, single dougong bracket unit), Song-dynasty dougong cantilever load transfer and *Caifen* modulus decoding, quantitative seismic equivalent viscous damping ratio comparison (native clustered horizontal bar chart + cutaway timber hall), panoramic six-column matrix of China's five traditional timber systems (native semantic table), *Yingzao Fashi* 3:2 modulus spectrum and five-step prefabricated construction workflow (native Office `homePlate` + `chevron` presets), and contemporary parametric/circular timber design renaissance closing (native Office `snip1Rect` + `chevron` presets)
- Sources: Northern Song Li Jie's *Yingzao Fashi* (1103 CE), Yingxian Wooden Pagoda (Fogong Temple Sakyamuni Pagoda) survey archives, GB 50011 elastic seismic design baselines, and published quasi-static / shaking-table timber damping tests from Tsinghua University, Beijing University of Technology, and Xi'an University of Architecture and Technology, summarized in `sources/brief.md`
- Images (generated with Gemini `gemini-nano-banana-3`): one 2K 16:9 architectural cutaway cover anchor (`hero_timber_pagoda_anchor.jpg`) and two `reference_image` style-chained structural plates (`scene_dougong_bracket_cross.jpg`, `scene_seismic_damping_pavilion.jpg`) compressed to JPEG q82 (≤1920 px long edge), three native-transparent sculpted walnut-and-gold Chinese 3D titles sliced from a `3×1` RGBA sheet (`title_sunmao_craft.png`, `title_dougong_load.png`, `title_timber_legacy.png`), and four native-transparent 3D exploded joinery models sliced from a `2×2` RGBA sheet (`joint_dovetail.png`, `joint_sliding_batten.png`, `joint_mitered_leg.png`, `joint_dougong_unit.png`) scaled to 2× maximum SVG display resolution, recorded in `images/image_prompts.json`
- Native objects: one clustered horizontal bar chart (`05_seismic_damping_chart.svg`, verified to 0.0 px via `svg_position_calculator.py`), one six-column semantic comparison table (`06_timber_systems_matrix.svg`, `semantic-table.v2`), and ten native Office preset shapes (`homePlate` ×1, `chevron` ×6, `snip1Rect` ×3 across P07–P08); `exports/` carries both the standard DrawingML deck and the `_native_charts_tables` variant
- Object animations & Morph: 40 content groups across 8 pages using calm `entrance_fade`, `entrance_wipe`, and `entrance_float` (headers, footers, backgrounds, and decorative frames remain static) plus six deterministic Morph pairs across five transitions — chaining the *Caifen* modulus progress bar (`caifen-scale`) across `01→02→03→04` and `05→06→07`, and Morphing the transparent 3D exploded dougong unit (`dougong-specimen`) seamlessly from `03_four_classic_joints` into `04_dougong_load_transfer`; full 8-slide Chinese speaker notes

## Directories

- `svg_output/`, `svg_final/`, `images/`, `icons/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/` as in the other examples; no spec or lock (Quick runtime)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --quick-generate --stage final --json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes --native-charts-and-tables
```
