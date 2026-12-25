# ppt169_researchstudio_reel_paper

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode + `templates/styles/academic-research`, Antigravity)
- Source: arXiv:2607.04438 v2 (`https://arxiv.org/abs/2607.04438`); the 33 MB PDF is not bundled — `sources/researchstudio_reel.md` is its converted text and `sources/researchstudio_reel_files/` holds the extracted paper figures
- Pages (18): Swiss-minimal light academic layout (`#F8FAFC` / `#FFFFFF` ground, `#1D4ED8` cobalt accent, dark navy `#0F172A` closing anchor) covering the three last-mile gaps, prior-work capability audit, 5-skill architecture (`Paper2Assets`, `Paper2Poster` + measured staged-fill loop, `Paper2Video`, `Paper2Blog`, `Paper2Reel`), full 15-column Paper2Poster benchmark (Table 1), aesthetic-vs-PaperQuiz frontier & judge agreement, Figure 10 six-panel qualitative transfer across Claude and Codex runtimes, Table 4 runtime & token cost profile, controlled sub-criterion ablations, three deployment scales, limitations/failure modes, and conclusions/reproducibility
- Assets: 17 verbatim paper figures reused directly from the source bundle (zero AI-generated illustrations) + 15 synced `tabler-outline` vector icons
- Native objects: 4 native charts with embedded Excel workbooks (aesthetic-vs-PaperQuiz scatter frontier, stage runtime & token cost bars, sub-criterion ablation grouped bars), 6 native semantic tables (including 15-column `semantic-table.v2` Table 1), and 5 clickable hyperlinks; `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 10 Morph transitions across five anchor groups + custom animations (`animations.json`); English speaker notes across all 18 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `templates/`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
