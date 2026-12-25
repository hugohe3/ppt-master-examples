# ppt169_arabic_coffee_ar

- Canvas format: `ppt169` (1280×720)
- Regenerated: 2026-12-25 (PPT Master `v8.1.0`, Guided Mode, Antigravity)
- Source: UNESCO Intangible Cultural Heritage (Arabic coffee 2015 / 2024; Khawlani coffee 2022), Department of Culture and Tourism – Abu Dhabi gahwa guide, Saudi Ministry of Environment, Water and Agriculture (MEWA 2025), and Saudi Press Agency (SPA) compiled in `sources/arabic_coffee_ar_research.md` + `.facts.json`. Every figure carries its source and year; analytical framings are marked تنظيم
- Style: "Majlis Editorial · مجلس الضيافة" — deep roasted espresso (`#231610` / `#4A2C1D`), warm sandstone cream (`#F6EFE6`), burnished brass accent (`#C49A45`), a continuous right-edge vertical brass spine, arched and circular photo windows, and authentic right-to-left visual flow
- Language: Modern Standard Arabic (`ar-SA`) with Western digits throughout; `Times New Roman` headings + `Segoe UI` body; 100% OOXML `rtl="1"` paragraphs and `lang="ar-SA"` tags across slides, native charts, and native RTL table cells
- Pages (15): full-bleed dallah cover with right dark scrim, RTL interactive TOC (`#slide-3/6/8/11`), arched roasting & 5-step RTL preparation chain, three-dallah panoramic anatomy, elliptical finjan & Majlis etiquette, cardamom chapter divider, true RTL regional roast & spice native table, UNESCO 2015–2024 timeline, Year of Saudi Coffee 2022, 300-year Khawlani heritage, terraced highlands divider, 4-stage RTL cultivation cycle, 5-region pure coffee production bar chart (870 tons), fruitful coffee-tree donut (1.3M trees), and blurred-dallah closing monument with 4 primary-source links
- Native objects: 2 native charts with embedded Excel workbooks (horizontal bar, donut), 1 true RTL native table (`semantic-table.v2` right-to-left columns, `16/16` `rtl="1"` + `algn="r"` cells), 28 native presets & RTL bound connectors, 10 external primary-source hyperlinks (6 unique URLs) + 4 internal `#slide-N` jumps, 18 synced `tabler-outline` vector icons (44 placements), and 8 reused hospitality still-life photographs; `exports/` carries both the regular DrawingML build and `_native_charts_tables.pptx`
- Motion & notes: 4 deterministic Morph chains across 8 transitions (`!!brass-spine`, `!!ritual-crest`, `!!unesco-seal`, `!!production-anchor`) + RTL-aware entrances (`animations.json`), and Arabic speaker notes across all 15 slides (`notes/`)

## Directories

- `design_spec.md`, `spec_lock.md`, `svg_output/`, `svg_final/`, `icons/`, `images/`, `notes/`, `sources/`, `analysis/`, `animations.json`, `exports/`

## Regenerate the PPTX

```bash
python3 skills/ppt-master/scripts/svg_quality_checker.py <this_dir> --canonical-authoring --stage final --receipt json
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir>
python3 skills/ppt-master/scripts/svg_to_pptx.py <this_dir> --native-charts-and-tables
```
