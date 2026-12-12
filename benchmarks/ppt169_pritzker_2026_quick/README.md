# pritzker_2026_quick

- Canvas format: ppt169
- Created: 20260828
- Runtime: Quick Generate

## Directories

- `svg_output/`: authored SVG slides (native-export source)
- `svg_final/`: self-contained preview SVGs (images embedded; rendered by the gallery viewer)
- `icons/`: project-local icons referenced by the slides
- `notes/`: speaker notes
- `animations.json`: transition and object-animation configuration
- `exports/`: exported PPTX (with speaker notes and animations)
- *(Per `benchmarks/README.md`, duplicate `sources/` and standalone `images/` are omitted from benchmark archive copies because images are already embedded inside `svg_final/` and `exports/*.pptx`.)*

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --quick-generate --stage final --json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes
```
