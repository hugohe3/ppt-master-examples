# ppt169_film_photography_optics_quick

- Source: topic brief on analog film photography optics and darkroom color science (`sources/brief.md`), authored in one pass inside the Quick Generate runtime without Strategist, Confirm UI, `design_spec.md`, or `spec_lock.md`
- Style: darkroom silver-halide film editorial (`instructional` mode × `editorial` visual style × `corporate-photo` rendering) on a deep charcoal-brown canvas (`#151311` / `#211D19` / `#3A322A`) with Kodak amber gold (`#E59A28`), darkroom safelight red (`#D9483B`), cold silver cyan (`#5FB3C8`), and developer emerald green (`#68B684`); three reference-chained macro studio scenes, three native-transparent 3D brushed-brass Chinese lettering slices (`银盐光学`, `光圈景深`, `暗房显影`), four native-transparent vintage film hardware cutouts, two native OMML block formulas, one verified native grouped column chart, one native comparison matrix table, eleven native Office presets (`homePlate`, `chevron`, `snip1Rect`, `downArrow`), and `tabler-outline` icons
- Language: Simplified Chinese (`lang="zh-CN"`) across all 8 slides and speaker notes (`SimSun, Cambria` for editorial display titles, `Microsoft YaHei, Arial` for body/labels, `Consolas, Microsoft YaHei` for optical specs and frame metadata)
- Canvas: PPT 16:9 (`1280×720`, `flat` structure)
- Agent & models: authored by Antigravity; image generation by Google Gemini `gemini-nano-banana-3` (via `image_gen.py --backend gemini --model gemini-nano-banana-3`, including native `background="transparent"` RGBA sheets sliced with `slice_images.py --trim --alpha --strict-alpha` and `reference_image` style chaining)
- Created: 20261209
- Regenerate: `python3 skills/ppt-master/scripts/svg_quality_checker.py <this dir> --quick-generate --canonical-authoring --stage final --json`, then `python3 skills/ppt-master/scripts/svg_to_pptx.py <this dir> --quick-generate --with-notes` (the sidecar `animations.json` defines 6 canonical page transitions — `reveal`, `doors`, `push`, `clock`, `split`, plus 3 deterministic adjacent-slide `morph` transitions / 4 pairs — and 38 animated groups with 62 rows spanning 10 `entrance_*` presets, 6 `emphasis_*` spotlight families, 2 auto-reversed `path_right` glides, `exit_dissolve`, `after_effect` dim cues, and 10 interactive `trigger_shape` click-to-spotlight rows); append `--native-charts-and-tables` for the editable PowerPoint grouped column chart and comparison matrix table

## Directories

- `svg_output/`: raw SVG output (8 slides, `flat`)
- `svg_final/`: self-contained SVG visual preview; may be inserted manually as an SVG image, but PowerPoint Convert to Shape is unsupported
- `images/`: compressed runtime image pool (3 JPEG scenes ≤1920px q82, 7 RGBA transparent slices at 2× display size, and `image_prompts.json`)
- `icons/`: synced project icon pool (`tabler-outline`)
- `notes/`: speaker notes (`total.md` and per-slide `.md` files)
- `sources/`: topic brief (`brief.md`)
- `analysis/`: `image_analysis.csv`
- `exports/`: final native DrawingML PPTX deliverables (standard and `_native_charts_tables`)
