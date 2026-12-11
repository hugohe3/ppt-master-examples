# ppt169_attention_is_all_you_need

- Canvas format: ppt169 (1280×720, 15 slides, English `en-US`, `technology`)
- Created: 2026-12-11 (rebuilt on the Default 3-stage route from the 2026-08 Quick baseline, preserving its original Prussian-navy academic blueprint identity)
- Source document: [Attention Is All You Need — Vaswani et al., NeurIPS 2017 (arXiv:1706.03762)](https://arxiv.org/abs/1706.03762)
- Agent & models: authored by Antigravity (Gemini 4 Neon XHigh); Default 3-stage route; zero new AI image generation (reuses the single existing `cover_transformer_blueprint.jpg` architectural hero on Cover and Closing; Slides 02–14 are 100% pure native DrawingML vectors, OMML formulas, charts, and tables)
- Mode / visual style: `explainer` + `academic-blueprint` ("Prussian-Navy Academic Blueprint / Cyanotype Drafting Sheet") — deep drafting navy (`#0B1F3A` / `#10284A` / `#15325A`), hairline blueprint grid (`#1D3E6B`), technical borders (`#3C5A80`), cyanotype ink (`#E8F1FA` / `#B4CBE0` / `#7FB3D5` / `#38BDF8`), warm amber-gold highlighter (`#F5A623`) strictly for Transformer breakthroughs and equations, and architectural sheet numbering (`AIAYN · 2017 | SHEET NN / 15`) with `Cambria` + `Segoe UI` + `Consolas` typography optically matched to `Cambria Math` OMML equations
- Native craft:
  - **8 native PowerPoint OMML math equations** (`data-pptx-formula` across 5 slides): Residual LayerNorm wrapper (`P04`), Scaled Dot-Product Attention (`P05`), Multi-Head Attention & per-head projection (`P06`), Position-wise FFN and sinusoidal `sin`/`cos` Positional Encodings (`P08`), and the Noam Adam warmup/decay learning-rate formula (`P12`)
  - **5 native PowerPoint charts** (`data-pptx-replace-with="chart"`, verified at 0.0 px drift via `svg_position_calculator.py`): WMT 2014 EN-DE & EN-FR BLEU horizontal bars (`P10`), EN-DE BLEU vs. `log10(FLOPs)` Pareto frontier scatter (`P11`), Noam LR schedule line chart (`P12`), and WSJ Section 23 constituency parsing F1 column chart (`P13`)
  - **1 native semantic table** (`ppt-master.semantic-table.v2` on `P09`): Paper Table 1 comparing Per-Layer Complexity, Sequential Operations, and Maximum Path Length across 4 layer types
  - **5 native clickable hyperlinks**: 4 internal part-jump links on `P02` (`#slide-3`, `#slide-5`, `#slide-9`, `#slide-13`) and the direct arXiv paper link on `P15` (`https://arxiv.org/abs/1706.03762`)
  - **33 Office preset shapes** (`chevron`, `leftBrace`, `rightArrow`, `rightBrace`, `snip1Rect`, `snip2DiagRect`, `upArrow`) + **24 `tabler-outline` icon placements** (14 synced project-local icons)
  - Full 15-slide English speaker notes (`notes/total.md` + per-slide `.md`)
  - Full-spectrum native PowerPoint motion (`animations.json`): 5 deterministic cross-slide Morph transitions (`P01→P02`, `P04→P05`, `P05→P06`, `P06→P07`, `P10→P11`), chapter boundary `push` transitions, choreographed entrances with parallel `with-previous` beats, targeted emphasis (`emphasis_shimmer`, `emphasis_grow_shrink`, `emphasis_flash_bulb`), `after_effect: dim` on the RNN bottleneck (`P03`), and interactive click-to-inspect `trigger_shape` causal mask control (`P07`)

## Directories

- `svg_output/`: hand-authored SVG slides (native-export source with OMML formula, chart, and table markers)
- `svg_final/`: self-contained preview SVGs (icons and cover image embedded; rendered by the gallery viewer)
- `images/`: existing `cover_transformer_blueprint.jpg` hero (1920×1072 JPEG, 201 KB)
- `icons/`: project-local `tabler-outline` icons synced via `icon_sync.py`
- `analysis/`: image dimension and aspect-ratio report (`image_analysis.csv`)
- `notes/`: full 15-slide English speaker notes (`total.md` and per-slide split files)
- `sources/`: grounded research brief and facts ledger (`attention_is_all_you_need_research.md` & `.facts.json`)
- `design_spec.md` / `spec_lock.md`: confirmed Default-route design specification and execution lock
- `animations.json`: transitions, 5 deterministic Morph pairs, and full-spectrum per-object choreography
- `exports/`: dual native DrawingML PPTX deliverables:
  - `attention_is_all_you_need.pptx` — shape-based native DrawingML export (with native OMML formulas and hyperlinks)
  - `attention_is_all_you_need_native_charts_tables.pptx` — editable PowerPoint native charts (`c:chart`), semantic table (`a:tbl`), OMML formulas, and hyperlinks

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --json
python3 skills/ppt-master/scripts/animation_config.py validate <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> -o <this_dir>/exports/attention_is_all_you_need.pptx
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables -o <this_dir>/exports/attention_is_all_you_need_native_charts_tables.pptx
```
