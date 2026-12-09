# suzhou_garden_aesthetics_quick

- Canvas format: ppt169 (1280×720)
- Created: 20261209
- Runtime: Quick Generate from a topic brief; free design
- Agent & models: authored by Antigravity; image generation by OpenAI `gpt-image-2.6-sunburst` (full-bleed watercolor cover + `3×1` native-transparent running-script Chinese calligraphy lettering sheet + `2×3` native-transparent watercolor motif sheet)
- Mode / visual style: a Chinese classical aesthetics handscroll on warm Xuan-paper parchment (`#FAF6EE` / `#F2EAD8`) with pine-charcoal ink (`#1F2933`), celadon-pine (`#2B5B53`), warm ochre (`#C89B54`), and vermilion seal red (`#B83B2A`), accented by `tabler-outline` line icons
- Pages: ink-and-watercolor cover (`江南园林`), four spatial framing techniques (`框景`, `漏景`, `对景`, `借景`), four structural elements matrix with bamboo and lotus aside, three-stage `移步换景` garden walk progression, heritage area comparison across five UNESCO-listed Suzhou gardens (Zhuozheng, Lingering, Lion Grove, Canglang Pavilion, Master of the Nets), and closing scroll (`天人合一` / `虽由人作，宛自天开`)
- Images (generated with OpenAI `gpt-image-2.6-sunburst`): one full-bleed Xuan-paper watercolor cover (`cover_suzhou_garden.jpg`, compressed to 1920×1080 JPEG q82), three native transparent RGBA running-script calligraphy slices cut from a `3×1` master sheet (`title_cover_calligraphy.png` `"江南园林"`, `title_garden_motif.png` `"移步换景"`, `title_closing_seal.png` `"天人合一"`), and six native transparent watercolor motif slices cut from a `2×3` master sheet (moon gate, Taihu scholar rock, bamboo, lotus pond, hexagonal lattice window, lakeside pavilion) scaled to 2× max SVG render size with full alpha feathering preserved; generation prompts and grid recipes are preserved in `images/image_prompts.json` (unreferenced master sheets omitted from the packaged example)
- Native DrawingML presets and data specs: four `snip1Rect` tags, one `homePlate` + two `chevron` progression arrows, one `plaque` frame, one semantic comparison table, and one horizontal bar chart (exported as standard native DrawingML PPTX)
- Object animations and four Morph transitions (five deterministic Morph pairs: `partition-rule` glides horizontally from page 2 to page 3, and `header-rule` chains continuously from page 2 through page 6, lifting for the `移步换景` spread and gathering into the crimson scroll divider on the closing slide; all three calligraphy titles unfold left-to-right with `entrance_wipe` brushwork reveals); six pages of Chinese speaker notes

## Directories

- `svg_output/`, `svg_final/`, `images/`, `icons/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/` as in the other examples; no spec or lock (Quick runtime)

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --quick-generate --stage final --json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --quick-generate --with-notes
```
