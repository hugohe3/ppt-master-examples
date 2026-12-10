# ppt169_stripe_annual_letter_2025

- Canvas format: ppt169 (1280×720, 10 slides, English `en-US`, `business`)
- Created: 2026-12-10
- Source document: [Stripe 2025 Annual Letter](https://stripe.com/annual-updates/2025) (published February 24, 2026; desktop PDF & web text converted via `source_to_md.py`)
- Agent & models: authored by Antigravity (Claude Opus 5.5 High + Gemini 4 Neon XHigh); Default 3-stage route; zero AI image generation (pure native vector, charts & tables)
- Mode / visual style: `pyramid` + `editorial` / `data-journalism` — alabaster paper field (`#F8F9FB`), deep slate ink (`#0A2540`), Stripe indigo (`#635BFF`), emerald growth (`#00A878`), hairline grids, Cambria serif headlines and hero numerals paired with Arial body copy, and two deep-navy anchor slides (cover and close)
- Native craft:
  - 6 native PowerPoint charts (`data-pptx-replace-with="chart"`, verified 0.0 px error via `svg_position_calculator.py`): horizontal bar ×3 (market tier reach, 2025 acceleration signals, years to first international step), column ×2 (US retail bifurcation, US business loan divergence), and doughnut ×1 (~$400B stablecoin volume B2B share)
  - 1 native semantic comparison table (`ppt-master.semantic-table.v2` on Slide 08: payments-optimization evidence across Gatwick Airport, FICO, Ro, Microsoft, BLIK, and Pix)
  - 10 Office preset shapes (`parallelogram` ×3, `rightArrow` ×1, `round2SameRect` ×5, `wedgeRectCallout` ×1) and 23 `tabler-outline` icons (24-icon synced pool)
  - Full 10-slide English speaker notes (`notes/total.md` + per-slide `.md`)
  - Custom `animations.json`: choreographed entrance groups across all 10 slides (chrome/backgrounds static; strict `with-previous` beat timing) + 9 deterministic cross-slide Morph pairs (`hero-volume` P01→P02, `stablecoin-handoff` P05→P06, and the advancing `chapter-indicator` across P03→P10)

## Directories

- `svg_output/`: authored SVG slides (native-export source with chart/table markers and JSON payloads)
- `svg_final/`: self-contained preview SVGs (icons embedded; rendered by the gallery viewer)
- `icons/`: project-local `tabler-outline` icons synced via `icon_sync.py`
- `notes/`: full 10-slide speaker notes (`total.md` and per-slide split files)
- `sources/`: authentic converted Markdown and conversion profiles from Stripe's 2025 Annual Letter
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
