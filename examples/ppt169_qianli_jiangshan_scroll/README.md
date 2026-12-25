# ppt169_qianli_jiangshan_scroll

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode + bundled `narrative-keynote` Style workspace, Antigravity)
- Source: Palace Museum curatorial records (`新 00146004`, Northern Song 1113, `51.5 × 1191.5 cm`), Cai Jing's 1113 colophon vs. Qing-dynasty Liang Qingbiao / Song Luo attribution, Yuan monk Pu Guang's 1303 colophon, 2017 Palace Museum Gate of Meridian exhibition records, and Wikimedia Commons Public Domain / CC0 scans compiled in `sources/qianli_jiangshan_research.md` + `.facts.json` + `images/image_sources.json`
- Style: museum dark-room obsidian (`#12161D`) alternating with warm aged-silk parchment (`#F4EFE4`), accented with azurite blue `#1C5D7A`, malachite green `#2B7A62`, cinnabar seal red `#B83B2A`, and antique silk gold `#C9A45C`; reuses all 6 authentic public-domain handscroll scans + 6 transparent mineral/studio specimens (`0` AI-forged paintings) + 19 synced `tabler-outline` icons (21 placements)
- Language: Simplified Chinese throughout (`zh-CN`)
- Native objects: **2 calibrated native charts** with embedded Excel workbooks (`P10` 904-year provenance span bar; `P11` 2017 exhibition 46/45-day conservation doughnut — both verified `< 0.007 px` drift), **2 native semantic tables** (`P06` five-layer mineral pigment craft; `P14` curatorial bibliography & Wikimedia Commons PD/CC0 attribution — zero internal ID leaks), and **57 Office presets** (`54` expressive presets); `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 4 deterministic adjacent-page Morph arcs (`8` paired `morph.pairs`: right-to-left panoramic locator glides `P04→P05` & `P08→P09`, bridge detail zoom `P07→P08`, closing scroll & seal `P12→P13`), restrained curatorial animations (`animations.json`), and full Simplified Chinese curator narration across all 14 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `template_install.json`, `templates/`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
