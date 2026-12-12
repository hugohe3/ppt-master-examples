# ppt169_pritzker_2026_masters

- Canvas format: ppt169 (1280×720, 15 slides, Simplified Chinese `zh-CN`, `design`)
- Created: 2026-12-10
- Source article: [2026“普利兹克奖大师季”：8座新作，8种深耕](https://mp.weixin.qq.com/s/_ahpUeyo-L7tc9fSpT9-qw) (孙琬童 / 凤凰空间, converted via `source_to_md.py`)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route with AI-recommended defaults; zero AI image generation (100% authentic architectural photography + `image_treat.py` tonal/monochrome/mist plates + native DrawingML vectors, chart & table)
- Mode / visual style: `showcase` × `narrative` + `photo-editorial` × `editorial` ("Architectural Monograph Gallery") — warm alabaster paper (`#F6F3EE` / `#EAE4DA`) alternating with gallery charcoal dark anchors (`#1C1B19`: Cover P01, Act II P07, Danjiang Bridge P08, Frank Gehry In Memoriam P12, Epilogue P15), terracotta (`#B55436`) and blueprint slate (`#4A6173`) accents, serif display (`SimSun, Cambria`) paired with `Microsoft YaHei` body and `Consolas` captions
- Native craft:
  - 28 authentic architectural photographs & `image_treat.py` semantic plates (darkplate, misted reflection, slate duotone, warm monochrome Roman amphitheater prototype, desaturated Before/After New Museum streetscape) framed with architectural `<clipPath>` geometry
  - 1 calibrated native PowerPoint horizontal bar chart (`P02`, 0.0 px verified via `svg_position_calculator.py`: 37-year laureate career span 1989–2023 → 2026) and 1 native 6-column panoramic archive semantic table (`P14`, `ppt-master.semantic-table.v2`: all 8 works × laureate, city, opening, material prototype, and key metrics)
  - 27 Office preset shapes across 9 types (`chevron`, `diamond`, `halfFrame`, `leftBracket`, `parallelogram`, `rightArrow`, `rightBracket`, `snip1Rect`, `snip2DiagRect`) and 19 synced `tabler-outline` vector icon placements
  - Full 15-slide Simplified Chinese gallery-docent speaker notes (`notes/total.md` + per-slide `.md`)
  - Restrained monograph motion (`animations.json`): `fade` / `morph` / `reveal` transitions, 5 deterministic cross-slide `datum-bar` Morph pairs, reading-path entrances (`entrance_fade`, `entrance_rise_up`, `entrance_wipe`), and `P08` `920m` span `emphasis_grow_shrink`

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart/table markers and JSON payloads)
- `svg_final/`: self-contained preview SVGs (icons and optimized photos embedded; rendered by the gallery viewer)
- `images/`: 28 referenced authentic architectural photographs and `image_treat.py` semantic plates (optimized JPEG q88)
- `icons/`: project-local synced icons (`tabler-outline`)
- `notes/`: full 15-slide Simplified Chinese speaker notes (`total.md` and per-slide split files)
- `sources/`: converted Markdown and conversion profile from the original article
- `analysis/`: image dimensions & aspect-ratio analysis (`image_analysis.csv`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, deterministic Morph pairs, and per-object motion choreography
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_pritzker_2026_masters.pptx` — shape-based native DrawingML export
  - `ppt169_pritzker_2026_masters_native_charts_tables.pptx` — editable PowerPoint native chart (`c:chart`) and panoramic semantic table (`a:tbl`)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_pritzker_2026_masters.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_pritzker_2026_masters_native_charts_tables.pptx
```
