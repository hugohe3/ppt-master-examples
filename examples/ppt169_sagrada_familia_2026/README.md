# ppt169_sagrada_familia_2026

- Canvas format: ppt169 (1280×720, 10 slides, Simplified Chinese `zh-CN`, `design`)
- Created: 2026-12-10
- Source document: [Sagrada Família — Wikipedia](https://en.wikipedia.org/wiki/Sagrada_Fam%C3%ADlia) & [Sagrada Família 2026 Centenary](https://sagradafamilia2026.org/)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route; real Wikimedia Commons architectural photography (zero AI image generation)
- Mode / visual style: museum architectural-monograph editorial look (`narrative` + `showcase` / `photo-editorial`) — warm Catalan limestone parchment (`#F6F2EA`), deep charcoal ink (`#1A1816`), stained-glass amber-gold (`#C87D28`), Mediterranean cobalt (`#28598A`), and terracotta rose (`#B84A39`), pairing SimSun / Cambria display typography and Microsoft YaHei / Arial body text across generous parchment spreads and dark gallery anchor spreads (cover, stained-glass theater, and epilogue)
- Real photography: 7 genuine open-license Wikimedia Commons architectural photographs (exterior nocturnal elevation, museum hanging-chain model, stone-tree nave vaults, stained-glass light forest, Nativity Facade carving, Passion Facade angular sculpture, and Virgin Mary star spire crown), compressed to `≤1920px` JPEG q82 (`52.0 MB → 2.79 MB`), credited on-slide, and recorded in `images/image_sources.json` (zero AI-generated images)
- Native craft:
  - 1 native PowerPoint column chart (`data-pptx-replace-with="chart"` on Slide 07, verified 0.0 px delta via `svg_position_calculator.py`): 18 symbolic towers elevation hierarchy (`107–172.5 m`) compared against Ulm Minster (`161.5 m`) and Montjuïc hill (`177.7 m`)
  - 1 native semantic comparison table (`ppt-master.semantic-table.v2` on Slide 06): three facades theological & sculptural matrix across Nativity, Passion, and Glory
  - Genuine vector structural mechanics diagram on Slide 03 (Gothic outward thrust & flying buttresses vs. Gaudí's 180° inverted hanging-chain pure-compression catenary arch) + 23 Office preset shapes (`chevron` ×7, `rightArrow` ×4, `homePlate` ×2, `plaque` ×2, `snip1Rect` ×2, `snip2DiagRect` ×2, `dodecagon` ×1, `downArrow` ×1, `leftArrow` ×1, `octagon` ×1) + 18 `tabler-outline` icon instances (12-icon synced pool)
  - Full 10-slide Simplified Chinese speaker notes (`notes/total.md` + per-slide `.md`)
  - Custom `animations.json`: full-lifecycle architectural choreography across all 10 slides (chrome/backgrounds/decorations static) — 6 distinct spatial transitions (`reveal`, `morph`, `uncover`, `doors`, `cover`, `pan`; `fade` default), 5 deterministic cross-slide Morph pairs (`monograph-datum-bar` P01→P02, `geometry-anchor-card` P03→P04, `interior-axis-pill` P04→P05, `jesus-tower-callout` P07→P08, and `centenary-seal` P09→P10), 10 distinct `entrance_*` presets, 6 distinct `emphasis_*` presets across 15 focal beats, 2 zero-collision `path_*` (`auto_reverse: true`) motions (`P03` hanging-chain `path_down` gravity drop & `P05` diurnal light-axis `path_right` sweep), 2 warm-limestone `after_effect: dim` contrast states (`P02` civil-war fire & `P03` Gothic flying-buttress thrust), and 12 interactive `trigger_shape` Q&A spotlight bindings

## Directories

- `svg_output/`: authored SVG slides (native-export source with chart/table markers and JSON payloads)
- `svg_final/`: self-contained preview SVGs (icons and images embedded; rendered by the gallery viewer)
- `images/`: 7 compressed Wikimedia Commons architectural photographs (`≤1920px` JPEG q82) plus `image_sources.json` and `image_queries.json`
- `icons/`: project-local `tabler-outline` icons synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 10-slide Simplified Chinese speaker notes (`total.md` and per-slide split files)
- `sources/`: authentic converted Markdown and conversion profiles from Wikipedia and the official 2026 Centenary portal
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: page transitions, 5 deterministic Morph pairs, and per-object animation choreography
- `exports/`: dual native DrawingML PPTX deliverables:
  - `ppt169_sagrada_familia_2026.pptx` — shape-based native DrawingML export
  - `ppt169_sagrada_familia_2026_native_charts_tables.pptx` — editable PowerPoint native chart (`c:chart`) and semantic table (`a:tbl`)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/ppt169_sagrada_familia_2026.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/ppt169_sagrada_familia_2026_native_charts_tables.pptx
```
