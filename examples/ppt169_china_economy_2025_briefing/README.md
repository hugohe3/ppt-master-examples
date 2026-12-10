# ppt169_china_economy_2025_briefing

- Canvas format: ppt169 (1280×720, 13 slides, Simplified Chinese `zh-CN`, `data`)
- Updated: 2026-12-10
- Source document: National Bureau of Statistics of China, *Statistical Communiqué of the People's Republic of China on the 2025 National Economic and Social Development* (released 2026-02-28), archived in `sources/`
- Workflow: Default 3-stage pipeline (Strategist → Executor → Post-process & Export); zero AI image generation (100% native DrawingML vectors, charts, and tables)
- Visual style: Warm-Parchment Statistical Communiqué (`#F4F1EA` warm paper ground, SimSun serif display headers, `#123B57` ink navy, `#C0392B` vermilion highlights, `#2E6F4E` positive pine accent, tabular lining numerals with thousand separators)
- Native craft:
  - 8 native PowerPoint charts (`data-pptx-replace-with="chart"`) + 2 native semantic tables (`P08` trade partners, `P10` demographic census)
  - 30 synced `tabler-outline` vector icons
  - Full-spectrum native PowerPoint motion (`animations.json`): 7 transition types (including 3 deterministic Morph transitions and 3 `page_curl` transitions), 5 entrance families, 4 emphasis types, 2 zero-collision `path_right` sweeps, 3 after-effect dims, and a Slide 13 interactive `trigger_shape` verification scope drawer
  - Complete 13-slide Simplified Chinese speaker notes (`notes/total.md` + per-slide `.md`)

## Exports

- `exports/ppt169_china_economy_2025_briefing.pptx` — shape-based native DrawingML export
- `exports/ppt169_china_economy_2025_briefing_native_charts_tables.pptx` — editable native PowerPoint charts and tables export
