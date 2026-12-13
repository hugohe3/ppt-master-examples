# ppt169_teachers_day_chalkboard

- **Route & Pipeline**: PPT Master v6.11.0 **Default Generate** (`16:9` `ppt169` `1280×720`, `zh-CN`, `free_design`, `pptx_structure.mode: flat`)
- **Source**: Researched factual corpus (`sources/chalkboard_teachers_day_research.md` + `.facts.json`, 36 verified facts `F001–F036` from MOE, gov.cn, UNESCO, PIB, NEA, Thailand NOW, Korea.net, and classical editions of *Analects*, *Shi Shuo*, and *History of Song*)
- **Style**: Classroom chalkboard editorial wall newspaper (`chalkboard` visual style + `chalkboard` AI rendering + custom `narrative` / `instructional` mode) — slate-green board (`#1B3127` / `#14251E`), warm chalk-white body (`#F4F1E8`), chalk-yellow (`#F2C864`), chalk-sky (`#8EC6D6`), chalk-coral (`#E6867C`), and chalk-mint (`#9FD0C0`)
- **Visual Assets (`images/`)**: 1 bespoke atmospheric slate chalkboard hero backdrop (`cover_chalkboard_bg.jpg`) + 6 native-transparent hand-drawn chalk vignettes (`art_podium.png`, `art_desk_lamp.png`, `art_eraser_chalk.png`, `art_globe_books.png`, `art_snow_gate.png`, `art_carnation_card.png`) sliced via `slice_images.py --strict-alpha` from a single Gemini NB3 `2×3` transparent sheet (uncut master sheet removed; generation prompts preserved in `images/image_prompts.json` & `images/image_prompts.md`)
- **Native Objects & Carriers**:
  - 2 calibrated native PowerPoint charts (`0.0 px` via `svg_position_calculator.py`): P08 7-tier teacher headcount column chart (`tier-headcount-chart`), P09 same-scope bachelor+ degree horizontal bar chart (`bachelor-share-chart`)
  - 2 native semantic tables (`ppt-master.semantic-table.v2`): P04 four-date history table (`four-dates-table`), P10 UNESCO & five-nation Teachers' Day table (`world-dates-table`)
  - 33 native Office preset shapes (`preset_shape_svg.py`) + 35 embedded `tabler-outline` icons (`stroke-width: 2`)
  - 3 semantic focal-subject Morph arcs (`animations.json`, validated 0 errors): `history-timeline` (P03 → P04), `hero-teacher-stat` (P07 → P08), `classical-seal-motif` (P11 → P12)
  - Full Simplified Chinese speaker notes (`notes/total.md` + 13 per-slide `notes/*.md`)
- **Deliverables (`exports/`)**:
  - `exports/ppt169_teachers_day_chalkboard.pptx` (standard editable DrawingML)
  - `exports/ppt169_teachers_day_chalkboard_native_charts_tables.pptx` (with native editable PowerPoint charts & semantic tables)
- **Regenerate**:
  - `python3 skills/ppt-master/scripts/svg_quality_checker.py <project_dir> --canonical-authoring --stage final --json`
  - `python3 skills/ppt-master/scripts/svg_to_pptx.py <project_dir> -o <project_dir>/exports/ppt169_teachers_day_chalkboard.pptx`
  - `python3 skills/ppt-master/scripts/svg_to_pptx.py <project_dir> --native-charts-and-tables -o <project_dir>/exports/ppt169_teachers_day_chalkboard_native_charts_tables.pptx`
