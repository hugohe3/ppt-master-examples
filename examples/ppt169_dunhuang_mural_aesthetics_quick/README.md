# dunhuang_mural_aesthetics_quick

- Canvas format: ppt169 (1280×720)
- Created: 20261209
- Runtime: Quick Generate from a bare topic; free design
- Agent & models: authored by Antigravity; image generation by Google Gemini `gemini-nano-banana-3` (`thinking_level=MINIMAL`; 2K `16:9` anchor + three `reference_image` style-chained scenes + `2048×2048` native RGBA `background="transparent"` 2×2 motif sheet)
- Mode / visual style: an eight-page Chinese cultural-heritage and mineral-color monograph on the Mogao Grottoes in Dunhuang — warm silk-hemp paper (`#F8F3E8` / `#F0E8D7`), deep azurite blue (`#1E4D6B`), cinnabar vermilion (`#B83B28`), antique ochre-gold (`#B67B28`), and malachite green (`#2C735B`)
- Pages: cover with three millennium anchors (366 CE, 492 caves, 300 caves digitized), ten-dynasty timeline and Digital Dunhuang progress chart, four-step ancient mineral-grinding craft, four transparent gongbi visual motif specimens (lotus caisson, reverse-pipa, Nine-Color Deer, mineral crystals), five mineral pigments science table explaining oxidized darkened faces, mural pathology and three-stage multispectral non-contact restoration, immersive exhibition and contemporary palette translation, and a three-pillar heritage closing
- Sources: public statistics and pigment-conservation findings from the Dunhuang Academy (`dha.ac.cn`) and Digital Dunhuang, summarized in `sources/brief.md`
- Images (generated with Gemini `gemini-nano-banana-3`): four style-anchored gongbi mineral-pigment editorial plates (JPEG q82 at 1920×1080) and four native-transparent RGBA gongbi motif specimens sliced from a 2×2 sheet (scaled to 2× display size, max 432 px), recorded in `images/image_prompts.json`
- Native objects: one clustered horizontal bar chart (`02_dynasty_and_digital_milestones.svg`) and one six-column mineral-pigment table (`05_mineral_pigments_table.svg`); `exports/` carries both the standard DrawingML deck and the `_native_charts_tables` version
- Motion choreography (`animations.json`): 4 canonical page transitions — `reveal`, `pan`, `drape`, plus 5 deterministic `morph` transitions / 5 pairs carrying the four-color mineral gradient band (`mineral-band`) across `01→02→03→04` and `05→06→07` — paired with 33 animated groups (55 rows) across 11 `entrance_*` presets, 5 `emphasis_*` families, 2 auto-reversed `path_*` glides (`path_arc_down` and `path_right`), `exit_wipe`, `after_effect` dim cues, and 10 interactive `trigger_shape` click-to-spotlight rows; Chinese speaker notes

## Directories

- `svg_output/`, `svg_final/`, `images/`, `icons/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/` as in the other examples; no spec or lock (Quick runtime)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --quick-generate --stage final --json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes --native-charts-and-tables
```
