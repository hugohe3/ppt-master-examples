# ppt169_sanxingdui_kiosk_zh

- Canvas format: ppt169 (1280×720, 16 slides, Simplified Chinese `zh-CN`, `culture`)
- Created: 2026-12-12 (rebuilt on the Default 3-stage route from the 2026-09 baseline, preserving its authentic "青铜夜展 · 深场金光" self-guided museum touch-kiosk identity and strict museum source-ledger discipline)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route (`free_design`); strictly zero AI image generation (reuses the 5 verified museum photographs with full provenance in `images/image_sources.json`; 28 synced `tabler-outline` icons via `icon_sync.py`)
- Sources: grounded exclusively in `sources/sanxingdui_kiosk_research.md` and `sources/sanxingdui_kiosk_research.facts.json` (preserving exact conflicting-figure disclosures with source & year citations and marking compiled overviews with 「整理」)
- Mode / visual style: `instructional` touchscreen museum signage ("青铜夜展 · 深场金光") — deep bronze-obsidian ground (`#0E1512`), elevated dark patina surfaces (`#17211D` / `#1D2A24`), burnished gold (`#C9A227`) strictly reserved for interactive touch buttons and hero measurements, bronze-patina teal (`#4FB9A5`), terracotta pit/restriction tags (`#C6704A`), warm ivory copy (`#E9E5D9`), `SimHei` + `Microsoft YaHei` + `Consolas` monospace readouts, zero drop shadows, and a persistent bottom touch-kiosk navigation bar on every slide
- Native craft:
  - **93 interactive SVG hyperlinks** (88 internal slide-jump touch buttons across all 16 slides + 5 verified external official links including [Sanxingdui Museum `www.sxd.cn`](https://www.sxd.cn/), Guanghan municipal trial-operation notice, C-14 dating report, and Beijing Cultural Heritage Bureau 3rd restricted-export catalog — `0` broken links)
  - **2 native PowerPoint horizontal bar charts** (`data-pptx-replace-with="chart"`, both verified at `0.0 px` drift via `svg_position_calculator.py`): `P12` K5 Gold Mask fragment (`280 g`) vs. Gold Scepter (`463 g`) vs. estimated complete weight (`500 g`); `P15` unified centimeter scale comparison across 5 flagship artifacts (`396 cm` Sacred Tree, `260.8 cm` Standing Figure, `142 cm` Gold Scepter, `138 cm` Protruding-Eye Mask, `131 cm` Large Bronze Mask)
  - **3 native semantic museum tables** (`ppt-master.semantic-table.v2`): `P04` 1986 K1–K2 vs. 2019–2022 K3–K8 excavation & C-14 comparison matrix; `P15` 7-artifact quick-reference ledger; `P16` 5-row visitor practical info table
  - **65 Office preset shapes** (`preset_shape_svg.py` across 9 types / 4 families: `snip1Rect`, `rightArrow`, `leftBracket`, `rightBracket`, `roundRect`, `diamond`, `plaque`, `chevron`, `snip2DiagRect`)
  - Full 16-slide Simplified Chinese docent/tablet Q&A speaker notes (`notes/total.md` + 16 split `.md` files)
  - Full-spectrum touch-kiosk native motion (`animations.json`): **7 deterministic cross-slide Morph transitions**, **4 `after_effect: dim` highlights** (`P03` timeline & `P04` pits), **5 focal emphasis effects**, and **5 interactive `trigger_shape` click-to-inspect curator buttons** (`P08` Standing Figure, `P09` Sacred Tree, `P10` Protruding-Eye Mask, `P11` Gold Scepter, `P14` Grid Vessel)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with kiosk hyperlinks, charts, tables, and preset shapes)
- `svg_final/`: self-contained preview SVGs (icons and photographs embedded; rendered by the gallery viewer)
- `images/`: 5 verified museum photographs (`sanxingdui_museum_exterior.jpg`, `bronze_standing_figure.jpg`, `bronze_sacred_tree.jpg`, `bronze_mask_protruding_eyes.jpg`, `gold_scepter.jpg`) plus `image_sources.json`
- `icons/`: project-local `tabler-outline` icons synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 16-slide Simplified Chinese docent reference notes (`total.md` and per-slide split files)
- `sources/`: verified Sanxingdui research brief and facts ledger (`sanxingdui_kiosk_research.md` & `.facts.json`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 7 Morph transitions, dim highlights, emphasis, and 5 interactive curator triggers
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_sanxingdui_kiosk_zh.pptx` — shape-based native DrawingML export (with all kiosk hyperlinks)
  - `ppt169_sanxingdui_kiosk_zh_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`), semantic tables (`a:tbl`), and all kiosk hyperlinks

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_sanxingdui_kiosk_zh.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_sanxingdui_kiosk_zh_native_charts_tables.pptx
```
