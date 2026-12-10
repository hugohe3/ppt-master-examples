# ppt169_stripe_annual_letter_2025

- Canvas format: ppt169 (1280×720, 10 slides, English `en-US`, `business`)
- Created: 2026-12-10
- Source document: [Stripe 2025 Annual Letter](https://stripe.com/annual-updates/2025) (published February 24, 2026; desktop PDF & web text converted via `source_to_md.py`, with official PDF chart figures verified directly from pages 2, 6, 7, and 10)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route; zero AI image generation (100% pure native DrawingML vector craft, charts & tables)
- Mode / visual style: `pyramid` + `modern-fintech-editorial` — crisp cool ice-mist paper (`#F6F9FC`) alternating with 3 deep midnight-navy dark architectural anchors (`#0A2540`: Cover P01, Stablecoin/Tempo Blueprint P06, Event Horizon Finale P10), Stripe indigo (`#635BFF`), vibrant cyan (`#00B8D9`), emerald (`#00A67E`), signal coral (`#E5484D`), clean sans-serif & monospace (`Arial` + `Consolas`) data typography, and architectural micro-grids
- Native craft:
  - 5 native PowerPoint charts (`data-pptx-replace-with="chart"`, verified at 0.0 px error via `svg_position_calculator.py`): horizontal bar ×4 (Stripe market penetration 90%/80%/25%; macro profit concentration & 46% AI GDP share; 2025 startup & developer acceleration signals vs. 12% prior norm; 8-benchmark multi-era international expansion lag from 27 yrs down to 4 yrs cascading to Day-1 Financial Accounts) and signed 10-decile column chart ×1 (exact Stripe Capital 2-year RCT deciles `-30` to `+211` pp with `+27 pp` average-effect reference line)
  - 1 native semantic comparison table (`ppt-master.semantic-table.v2` on Slide 08: verified payments AI ROI across Gatwick Airport, FICO, Ro, Microsoft, BLIK, and Pix)
  - 3 custom architectural diagrams: 3-tier Stablecoin & Tempo payment infrastructure blueprint (`P06`), 4-chevron AI-native build-to-revenue sandbox pipeline (`P04`), and 5-level Agentic Commerce autonomy spectrum with verbatim prompts & Open Protocol Highways stack (`P09`)
  - 37 Office preset shapes across 9 families and 53 placements from 46 synced vector icons (`tabler-outline` + `simple-icons` real brand marks)
  - Full 10-slide English speaker notes (`notes/total.md` + per-slide `.md`)
  - Custom `animations.json`: full-lifecycle native PowerPoint choreography across all 10 slides (backgrounds/chrome static) — 5 distinct slide transitions (`reveal`, `morph`, `push`, `uncover`, `split`; `fade` default), 7 deterministic cross-slide Morph pairs across 6 Morph transitions, 9 distinct reading-path `entrance_*` presets, 5 distinct `emphasis_*` presets across 13 focal beats, 3 zero-collision `path_right` (`auto_reverse: true`) sweeps (`P05` Day-1 banner & `P06` inter-tier bus connectors), 2 `after_effect: dim` contrast panels (`P07` credit squeeze & `P08` speculative ads), and 10 interactive `trigger_shape` Q&A spotlight bindings

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with chart/table markers and JSON payloads)
- `svg_final/`: self-contained preview SVGs (icons embedded; rendered by the gallery viewer)
- `icons/`: project-local synced icons (`tabler-outline` and `simple-icons`)
- `notes/`: full 10-slide English speaker notes (`total.md` and per-slide split files)
- `sources/`: converted Markdown and conversion profile from Stripe's 2025 Annual Letter
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: page transitions, deterministic Morph pairs, and per-object animation choreography
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_stripe_annual_letter_2025.pptx` — shape-based native DrawingML export
  - `ppt169_stripe_annual_letter_2025_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`) and semantic table (`a:tbl`)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_stripe_annual_letter_2025.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_stripe_annual_letter_2025_native_charts_tables.pptx
```
