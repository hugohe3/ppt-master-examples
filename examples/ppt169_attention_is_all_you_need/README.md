# ppt169_attention_is_all_you_need

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: Vaswani et al., *"Attention Is All You Need"* (NeurIPS 2017, arXiv:1706.03762) and documented post-2017 lineage milestones compiled in `sources/attention_is_all_you_need_research.md` + `.facts.json`
- Style: Prussian-navy engineering blueprint (`#0C1F38` dark blueprint bookends reusing `cover_transformer_blueprint.jpg`, `#F7F9FC` crisp technical drafting paper interior `P02`–`P14`, gold `#D98A1A`/`#E8A838` attention highlights, cyan `#1D8A99` Q/K/V paths, coral `#C94A38` RNN bottleneck, `Arial` + `Consolas` + 18 synced `tabler-outline` vector icons)
- Language: English throughout (`en-US`)
- Native objects: **9 native PowerPoint editable OMML equations** (`P04` LayerNorm residual, `P05` Scaled Dot-Product & variance proof, `P06` MultiHead & `head_i`, `P08` FFN & sinusoidal `sin`/`cos` PE, `P12` Noam LR schedule), **5 calibrated native charts** with embedded Excel workbooks (`P10` WMT 2014 EN-DE & EN-FR bars, `P11` FLOPs Pareto scatter, `P12` Noam warmup curve, `P13` ablation Δ BLEU column — all verified `<= 0.012 px` drift), **1 native Paper Table 1 semantic complexity matrix** (`P09`), **160 SVG Office presets & bound connectors** (`64` expressive presets), and **5 clickable native hyperlinks** (`4` internal `#slide-N` jump cards on `P02` + `arXiv:1706.03762` on `P15`); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 6 adjacent deterministic Morph transitions (`7` paired `morph.pairs`), `after_effect: dim` on the `P03` RNN bottleneck, interactive `trigger_shape` click-to-inspect causal mask (`P05`), focal emphasis (`animations.json`), and complete English technical lecture notes across all 15 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
