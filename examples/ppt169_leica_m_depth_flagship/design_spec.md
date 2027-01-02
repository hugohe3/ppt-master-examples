<!-- ppt-master-schema: design-spec/v1 -->
# Leica M: Seventy Years of Mechanical Rangefinder Craft (1954–2025) - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 361_neon_leica_m_depth_flagship_20270102 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | Photography connoisseurs, industrial designers, optical engineering teams, and flagship visual presentation reviewers |
| Communication Intent | Showcase the seventy-year restrained mechanical and optical engineering philosophy of the Leica M rangefinder system (1954–2025) with verified technical evidence and museum-grade visual craft |
| Desired Audience Outcome | Understand why the unchanged 27.80 mm M-mount bayonet, optical rangefinder triangulation, disciplined body ergonomics, and subtractive digital evolution sustain timeless precision |
| Core Message / Ask / Action | Enduring industrial design is defined not by accumulating features, but by protecting the essential 27.80 mm optical and mechanical geometry that never compromises |
| Delivery Context | Presenter-led flagship visual keynote with complete Simplified Chinese speaker notes and restrained museum-grade transitions and Morph continuity |
| Artifact Afterlife | Flagship portfolio archive and editable native PowerPoint reference deck (dual standard + native Excel charts/tables deliverables) |
| Reading Mode | balanced |
| Image Usage | unrestricted |
| AI Image Acquisition Path | api |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit |
| Custom Animations | enabled — explicit |
| Narration Audio | disabled — default |
| Required Coverage | 1954 M3 Photokina debut & unchanged 27.80 mm / 44 mm M-mount; optical rangefinder triangulation & EBL = B × m formula; M3→M11 verified thickness & weight evolution; 2023 Summilux-M 50mm f/1.4 ASPH. & 50mm triad specs; M11 Triple Resolution BSI CMOS & contemporary M11/Monochrom/M11-P/M11-D subtractive family; Wetzlar aluminum vs solid brass craft |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)

- **Mode**: showcase
- **Visual style**: custom
- **Visual Style References**: photo-editorial, swiss-minimal, editorial, blueprint
- **Visual Style Behavior**: Museum-grade Wetzlar archival editorial synthesis uniting full-bleed & 3D foreground depth pop-out photography (`photo-editorial`), strict German optical grid baselines, 1px hairline structure and lining numerals (`swiss-minimal`), unboxed serif/sans monograph hierarchy (`editorial`), and precise optical ray-path engineering annotation (`blueprint`). Alternates Matte Obsidian dark gallery anchors with Warm Wetzlar Archival Silver-Paper evidence spreads; groups content via generous negative space, shared baselines, and oversized numerals rather than boxed cards.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F5F4F0 | Primary warm Wetzlar archival silver-paper canvas |
| Secondary background | #EAE8E2 | Subtle archival tonal band and table/surface tint |
| Primary | #181A1E | Primary machined obsidian ink and structural mass |
| Accent | #C8102E | Surgical iconic Leica vermilion red focal accent on light grounds |
| Secondary accent | #525862 | Brushed graphite titanium supporting metric & secondary chart series |
| Body text | #181A1E | Primary body ink on light grounds |
| Secondary text | #525862 | Captions, metadata, axis labels, and technical units |
| Divider | #D4D2CA | Crisp 1px architectural hairline rules on light grounds |

### Supporting Palette (Reference)

- **Obsidian Dark Gallery Anchor Ground**: `#0F1114` (primary dark cover/act divider/closing canvas), `#171A1F` (elevated dark surface), `#262A32` (1px dark hairline divider)
- **Dark-Ground Typography & Luminous Red**: `#F2F1EC` (crisp archival off-white primary ink on dark), `#9AA1AC` (brushed titanium secondary ink on dark), `#E11D38` (luminous vermilion accent on obsidian dark grounds)
- **Neutral Machined Scale**: `#A8ACB4` (brushed silver chart series), `#3A3F47` (deep gunmetal secondary bar)

### AI Image Strategy (Reference)

- **Image Rendering**: custom
- **Image Rendering References**: corporate-photo
- **Image Rendering Behavior**: Wetzlar industrial museum studio photography with crisp directional softbox and grazing rim illumination, tactile matte black lacquer, brushed silver-chrome anodized metal, milled solid brass, and optically coated dark glass reflections harmonized strictly to obsidian `#0F1114`, archival silver-paper `#F5F4F0`, machined titanium neutral grays, and surgical crimson `#C8102E` detail accents. Foreground hero subjects are produced as clean native RGBA cutouts on pure transparent ground for 3D depth pop-out layering (`data-pptx-depth-layer="foreground"`).

## IV. Typography System (Reference)

- **Display Monumental Latin Stack**: `'Space Grotesk', 'Inter'` (bold 700, 110–196 px behind 3D foreground cutouts)
- **Title Stack**: `'Source Serif 4', 'Noto Serif SC'` (real bold 700; `'Noto Serif SC Medium'` for refined mid-weight subtitles)
- **Body Stack**: `'Inter', 'Noto Sans SC'` (regular 400 / bold 700; `'Noto Sans SC Medium'` for crisp headers)
- **Technical / Optical Spec Stack**: `'IBM Plex Mono', 'Noto Sans SC'` (tabular numerals, coordinates, dimensions, focal lengths)

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display Hero (3D Depth Backdrop) | 168 |
| Title | 38 |
| Subtitle | 22 |
| Body | 18 |
| Annotation | 14 |
| Data / KPI Numeral | 54 |

## V. Layout Principles

- **Layout (binding)**: Group content with generous museum whitespace, shared baselines, crisp 1px hairline rules, oversized numerals, and tonal splits; avoid repetitive tinted-box + thin colored accent-stripe cards.
- **Layout (binding)**: Use true 3D foreground cutout depth pop-out (`data-pptx-depth-layer="foreground"`, `#A2-02`/`#A2-03`) on at least four centerpiece spreads (P01, P05, P09, P14), layering oversized monumental display typography cleanly behind transparent RGBA hardware cutouts with partial occlusion under 55% of headline width and zero body-copy collision.

### Spatial Rhythm (Reference)

- Alternate obsidian dark gallery spreads (`P01`, `P05`, `P06`, `P09`, `P11`, `P14`) with warm archival silver-paper evidence spreads (`P02`, `P03`, `P04`, `P07`, `P08`, `P10`, `P12`, `P13`) so every act resets visual tension.
- Adopt restrained sculpted Studio photo silhouettes (`composition_recall.py --tone restrained` via `svg_slide.py` `s.study()`) on key photographic evidence spreads (`P03`, `P08`, `P13`).

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: `tabler-outline`
- **Stroke Width**: `1.5`

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/camera | Rangefinder camera body / photographic capture |
| tabler-outline/aperture | Optical iris blades / fast aperture lens |
| tabler-outline/focus-2 | Rangefinder patch / precise manual focusing |
| tabler-outline/eye | Optical bright-line viewfinder / human observation |
| tabler-outline/ruler-2 | Flange focal distance / precision dimensions |
| tabler-outline/scale | Body weight comparison / aluminum vs brass balance |
| tabler-outline/shield-check | Content Credentials CAI/C2PA hardware provenance |
| tabler-outline/layers-linked | Cross-generation M-mount compatibility |
| tabler-outline/history | Seventy-year historical continuity |
| tabler-outline/gauge | ISO dynamic range / shutter speed precision |
| tabler-outline/cpu | BSI CMOS Triple Resolution processing |
| tabler-outline/arrow-up-right | Section jump / architectural directional cue |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P04 | chart | dual_axis_line_chart | M3 through M11 verified body thickness (mm) vs body weight (g) trajectory |
| P07 | table | comparison_matrix | 50mm M-mount optical triad verified specification matrix |
| P10 | chart | column_chart | M11 Triple Resolution megapixel & dynamic range comparison across L/M/S DNG |
| P12 | table | record_table | Six milestone Leica M generations (1954–2022) archival specification ledger |
| P13 | chart | horizontal_bar_chart | Seven-model body weight ranking highlighting 530g aluminum vs 640g brass |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Type | page_role | text_policy | Reference | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_scene_bg.jpg | Dark Wetzlar obsidian architectural studio plinth and subtle grazing specular backdrop | adaptive | ai | Image | hero_page | none | Minimalist dark matte slate tabletop fading into deep obsidian shadow `#0F1114` with soft directional studio rim light along the lower plane and vast calm dark upper field for oversized typography and foreground camera pop-out; 16:9 2K | Generated |
| leica_m11_hero_cutout.png | Matte-black minimalist mechanical rangefinder camera with silver prime lens barrel isolated RGBA cutout | no-crop | ai | Image | local | none | Three-quarter front studio product photograph of a sleek matte-black rangefinder camera with precision silver-anodized compact 50mm lens, rectangular optical viewfinder windows, knurled dials, and tiny circular crimson accent on pure transparent background; 4:3 2K | Generated |
| leica_m3_silver_studio.jpg | Classic 1950s silver-chrome mechanical rangefinder camera on warm archival pale stone | adaptive | ai | Image | local | none | Museum studio three-quarter photograph of a classic 1950s brushed silver-chrome rangefinder camera with vulcanite leatherette wrap and silver bayonet lens resting on pale warm stone `#EAE8E2`, crisp directional softbox lighting; 4:3 2K | Generated |
| summilux_50_lens_cutout.png | Compact black-anodized 50mm f/1.4 rangefinder prime lens angled floating RGBA cutout | no-crop | ai | Image | local | none | Dynamic three-quarter angled studio product photograph of a compact black-anodized metal 50mm prime camera lens showing finely knurled focus and aperture rings, recessed dark optical glass with subtle ruby-crimson and neutral optical reflection, and silver bayonet mount on pure transparent background; 1:1 2K | Generated |
| summilux_focus_ring_macro.jpg | Editorial studio close-up of black anodized prime lens focus ring and curved finger tab on archival paper | adaptive | ai | Image | local | none | High-craft studio editorial photograph of a matte-black anodized aluminum prime camera lens resting obliquely on warm pale limestone `#F0EEE8`, raking directional daylight highlighting machined knurling, sculpted curved focusing tab, and crisp metallic bevels; 4:3 2K | Generated |
| leica_top_dials_cutout.png | Sculpted matte-black rangefinder camera top-plate shutter & ISO dial assembly floating RGBA cutout | no-crop | ai | Image | local | none | Clean elevated three-quarter studio product photograph of a matte-black anodized mechanical camera top deck featuring precision knurled shutter speed dial, dedicated recessed ISO dial, machined silver shutter release collar with subtle crimson accent, and hot-shoe geometry isolated on pure transparent background; 16:9 2K | Generated |
| leica_family_dark_band.jpg | Four minimalist rangefinder cameras in matte black and brushed silver aligned on dark obsidian slate | adaptive | ai | Image | local | none | Ultra-wide low-key Wetzlar gallery banner showing four minimalist rangefinder camera bodies in black lacquer, brushed silver-chrome, stealth black monochrome, and screenless matte black aligned in measured perspective on a dark slate plinth `#14171C` with crisp architectural rim lighting; 21:9 2K | Generated |
| wetzlar_brass_craft.jpg | Milled solid brass top-plate blank beside matte-black aluminum housing and optical glass elements on workbench | adaptive | ai | Image | local | none | Warm museum editorial photograph of a raw precision-milled solid brass camera top plate resting beside a matte-black anodized aluminum top plate and uncoated cylindrical optical glass lens blanks on a pale Wetzlar craftsman bench `#ECEAE4` in soft north-window daylight; 3:4 2K | Generated |
| leica_m3_closing_cutout.png | Iconic silver-chrome classic mechanical rangefinder camera straight three-quarter floating RGBA cutout | no-crop | ai | Image | local | none | Iconic 1954-era brushed silver-chrome mechanical rangefinder camera with dark textured leatherette grip, bright-line optical viewfinder windows, and compact silver prime lens photographed slightly low-angle three-quarter on pure transparent background; 4:3 2K | Generated |

## IX. Content Outline

### Part 1: 起源与几何契约 (Act I: 1954 Origin & The Unchanged Bayonet)

#### Slide 01 - 封面：徕卡 M 七十年旁轴机械光学的克制美学

- **Audience move**: Establish immediate museum-grade awe and frame the entire deck around 70 years of restrained mechanical-optical continuity.
- **Relationships**: Title anchor — 1954–2025 historical span anchored to the physical M camera icon.
- **Rhythm**: anchor
- **Composition**: `#A2-03` true 3-layer depth sandwich on matte obsidian `#0F1114`: atmospheric dark slate backdrop (`cover_scene_bg.jpg`) behind monumental `LEICA M` (`168px` bold Space Grotesk), with the transparent RGBA matte-black rangefinder cutout (`leica_m11_hero_cutout.png`, `data-pptx-depth-layer="foreground"`) floating cleanly across the center of the letters (<42% width occluded). Below the plinth line sit the crisp Chinese monograph title, subtle Leica vermilion dot, and Wetzlar archival specs (`1954 — 2025 · 27.80 MM · 69.25 MM`).
- **Cover impact**: Physical rangefinder camera breaking cleanly across monumental `LEICA M` display type with genuine 3D parallax depth, anchored by one surgical vermilion point.
- **Title**: 徕卡 M：七十年旁轴机械光学的克制美学
- **Core message**: 从 1954 年威兹勒 M3 到 2025 年 M11，七十年克制演化始终忠于纯粹的机械光学契约。
- **Content**: 副标题：Leica M System (1954–2025) · Wetzlar Archival Engineering Monograph；底部技术铭文：27.80 mm 法兰距 · 69.25 mm 测距基线 · 威兹勒光学谱系（F001, F002, F004）。
- **Images (binding)**: cover_scene_bg.jpg, leica_m11_hero_cutout.png
- **Motion suggestion**: Calm fade-in on monumental `LEICA M`, subtle float-up reveal of foreground camera cutout `leica-hero-camera`, smooth Morph partner cue on the vermilion focal dot to P02.

#### Slide 02 - 序言与导航：四幕机械光学谱系

- **Audience move**: Orient the audience around the core thesis and map the four acts with three immutable engineering invariants.
- **Relationships**: Thesis to four-part structural index (`01` 几何契约 → `02` 光学测距 → `03` 数码重构 → `04` 威兹勒传承).
- **Rhythm**: anchor
- **Composition**: Swiss asymmetric archival paper spread (`#F5F4F0`). Left 40% anchors the thesis statement beneath an oversized vermilion numeral `70` and three vertically aligned invariant metrics (`27.80 mm` / `69.25 mm` / `0` 电子触点依赖) separated by 1px silver hairlines. Right 56% arranges four unboxed editorial chapter entries in a crisp 2×2 baseline grid with top 1px hairlines, monospace chapter numerals `01–04`, and clickable `#slide-N` jumps.
- **Title**: 七十年克制纲领：四幕机械光学谱系
- **Core message**: 一台 1954 年确立的纯机械旁轴之所以历经七十年仍不过时，源于对核心几何尺度的近乎偏执的守护。
- **Content**: 三项不变基石：27.80 mm 内轨法兰焦距（F002）、69.25 mm 光学测距基线（F004）、零电子触点原生卡口兼容（F003）。四幕目录：01 起源与机身演化（P03–P04）、02 光学与三角测距（P05–P08）、03 数码时代的机械重构（P09–P11）、04 威兹勒谱系与工艺传承（P12–P14）。
- **Hyperlinks**: `01 起源与机身演化` → `#slide-3`; `02 光学与三角测距` → `#slide-5`; `03 数码时代的机械重构` → `#slide-9`; `04 威兹勒谱系与工艺传承` → `#slide-12`

#### Slide 03 - 1954 科隆原点：27.80 mm 卡口定格七十年兼容契约

- **Audience move**: Anchor the historical origin at 1954 Photokina and prove how the physical M-mount geometry bridges film and digital without electronic contacts.
- **Relationships**: Chronological & structural continuity (`1954 M3` → `2006 M8 6-bit coding` → `2025 M11` native lens compatibility).
- **Rhythm**: dense
- **Composition**: Restrained Studio recall photo spread (`s.study()` on warm archival paper `#F5F4F0`) framing the classic silver-chrome Leica M3 (`leica_m3_silver_studio.jpg`) beside a crisp native vector M-Mount Bayonet technical ring blueprint (`44 mm` bayonet diameter, `27.80 mm` flange distance, `6-bit` optical code wells) and three unboxed hairline-anchored chronological beats along the lower axis.
- **Title**: 1954 科隆原点：27.80 mm 卡口定格七十年兼容契约
- **Core message**: 1954 年确立的 44 mm 插刀卡口与 27.80 mm 法兰距，让七十年前的老镜头至今能无损装上最新 6000 万像素 M11。
- **Content**: 1954 年 9 月科隆 Photokina 发布 Leica M3，创立 Messsucher 联动测距取景系统（F001）；M 卡口固定 27.80 mm 内轨法兰距（外轨 27.95 mm）与 44 mm 口径，七十年零变更（F002）；2006 年 M8 引入 6-bit 光学编码，以法兰面六位黑白条码替代电子触点实现镜头焦段识别与暗角校正（F003）。
- **Images (binding)**: leica_m3_silver_studio.jpg

#### Slide 04 - 机身演进实证：厚度与重量的七十年回归曲线

- **Audience move**: Prove through verified millimeter and gram trajectories that Leica resisted digital bloat and deliberately returned to classic analog ergonomics.
- **Relationships**: Ordered longitudinal dual-metric evolution across six generations (M3 → M6 → M9 → M Typ 240 → M10 → M11 Black).
- **Rhythm**: dense
- **Composition**: Clean archival data spread (`#F5F4F0`). Left 66% holds a high-precision native dual-axis combo chart (`p04-body-evolution-chart`, body depth mm vs weight g) calling out M Typ 240's peak (`42.0 mm / 680 g`) and M11 Black's aluminum breakthrough (`38.5 mm / 530 g`). Right 30% sets two architectural hairline-ruled insight blocks (`33.75 mm` M10/M11 顶盖深度重返胶片基准、`−150 g` M11 黑漆较 Typ 240 大幅减重) with concise caption provenance.
- **Title**: 克制的回归：数码阵痛后重返胶片级纤薄机身
- **Core message**: 历经 Typ 240 的“厚机身阵痛”后，徕卡果断砍掉视频模块并重塑铝顶架构，令 M11 成为史上最轻全画幅数码 M。
- **Content**: 实证序列：M3（1954：33.5 mm / 580 g）、M6（1984/2022：33.5 mm / 575 g 空机）、M9（2009：37.0 mm / 585 g）、M Typ 240（2012：42.0 mm / 680 g 历史最厚）、M10（2017：38.5 mm 总深与 33.75 mm 顶盖 / 660 g）、M11 黑漆（2022：38.5 mm / 530 g 铝合金顶盖）（F009, F010, F011, F012, F013, F014, F015）。
- **Native-ready**: p04-body-evolution-chart=yes

### Part 2: 光学与三角测距 (Act II: Optical Geometry & The 50mm Triad)

#### Slide 05 - 第二幕转场：光学与三角测距

- **Audience move**: Reset visual cadence into dramatic dark optical contemplation and introduce the iconic 50mm rangefinder optical lineage.
- **Relationships**: Chapter divider anchoring Act II (`50mm` optical focus & rangefinder geometry).
- **Rhythm**: breathing
- **Composition**: `#A2-02` 3D foreground cutout depth pop-out on matte obsidian `#0F1114`: monumental `50mm` (`184px` bold Space Grotesk in warm silver `#EAE8E2`) spans center stage behind the floating transparent RGBA Summilux 50mm f/1.4 lens cutout (`summilux_50_lens_cutout.png`, `data-pptx-depth-layer="foreground"`), whose angled black anodized barrel crosses cleanly across the middle digits (<40% width occluded). Clean act index `ACT II · 02` in luminous crimson top-left and one quiet thesis line along the lower baseline.
- **Title**: 第二幕 · 光学与三角测距
- **Core message**: 省去单反反光镜箱的 27.80 mm 短法兰距，释放出对称紧凑的纯粹光学与双像黄斑的物理直觉。
- **Content**: 副题：ACT II · OPTICAL GEOMETRY & THE 50MM BENCHMARK；导语：无反光镜箱的极短法兰距，让 50mm 标准定焦与 69.25 mm 光学测距基线成为摄影史最锋利的精密尺度（F002, F004, F025）。
- **Images (binding)**: summilux_50_lens_cutout.png
- **Motion suggestion**: Subtle Morph entrance; `summilux-lens-hero` anchors continuity with P07's 50mm triad showcase.

#### Slide 06 - 黄斑重合的几何学：物理基线 × 取景倍率

- **Audience move**: Explain the exact optical physics behind rangefinder focusing accuracy through an annotated ray schematic and editable mathematical formula.
- **Relationships**: Cause-and-effect optical mechanism (`B = 69.25 mm`, `m` magnification → `EBL` accuracy) paired with three-era viewfinder comparison (M3 vs M6 vs M10/M11).
- **Rhythm**: dense
- **Composition**: Blueprint-inspired obsidian optical bench (`#111317`). Upper-left 62% renders a crisp layered native vector **Messsucher Optical Triangulation Schematic** (beam-splitter prism, lens-coupled cam, swinging mirror, `B = 69.25 mm` baseline bracket, luminous red converging optical ray `#E11D38`). Lower-left holds the standalone **Native Editable OMML Block Formula** (`\mathrm{EBL} = B \times m,\quad \Delta\theta \approx \frac{B}{d}`). Right 34% presents unboxed proportional EBL precision bars comparing M3 (`0.91× · 63.0 mm`), M10/M11 (`0.73× · 50.55 mm`), and M6 (`0.72× · 49.9 mm`).
- **Title**: 黄斑重合的几何学：物理基线 × 取景倍率决定合焦精度
- **Core message**: 旁轴合焦不依赖电子马达，而是由 69.25 mm 物理基线与取景器放大倍率共同决定的纯光学三角测量精度。
- **Content**: 物理测距基线稳定在 69.25 mm（F004）；有效基线 EBL = B × m 决定大光圈浅景深手动对焦分辨力（F005）；三代取景器取舍：M3 为 0.91×（EBL 63.0 mm，专注 50/90/135mm，F006），M6 为 0.72×（EBL 49.9 mm，支持 28–135mm 六组亮线，F007），M10/M11 为 0.73×（EBL 50.55 mm，兼顾广角视野与精准合焦，F008）。
- **Mathematical content**: `\mathrm{EBL} = B \times m, \quad \Delta\theta \approx \frac{B}{d}`

#### Slide 07 - 50mm 黄金三巨头：同一 8 片 5 组架构下的三种光学性格

- **Audience move**: Enable side-by-side optical lookup across Leica's three flagship 50mm primes, revealing how one 8-element/5-group lineage yields three distinct tools.
- **Relationships**: Parallel three-way engineering comparison across six verified optical attributes.
- **Rhythm**: dense
- **Composition**: Archival silver-paper spread (`#F5F4F0`). Upper-left carries the crisp editorial title and the Morph-landed `summilux_50_lens_cutout.png` compactly scaled in an open upper-right optical accent zone alongside the shared `8 片 5 组` architectural headline callout. Lower 60% spans a clean borderless Swiss **Native Comparison Matrix Table** (`p07-50mm-triad-table`) contrasting APO-Summicron f/2, Summilux f/1.4 (2023), and Noctilux f/0.95 across every verified spec.
- **Title**: 50mm 光学三巨头：同为 8 片 5 组，三种极致哲学
- **Core message**: 同样凝聚为 8 片 5 组精炼光学骨架，APO、Summilux 与 Noctilux 分别走向平场解析、全能近摄与暗夜散景的极致。
- **Content**: 三支 50mm M 旗舰均采用 8 片 5 组光学结构（F025）：APO-Summicron-M 50mm f/2 ASPH.（2012：1 非球面 + 浮动镜组，11 叶片，0.7 m，E39，300 g，近零色散解析标杆，F027）；Summilux-M 50mm f/1.4 ASPH.（2023：1 非球面，11 圆形叶片，0.7 m 黄斑 / 0.45 m 双凸轮近摄，E46，337 g，F026）；Noctilux-M 50mm f/0.95 ASPH.（2 非球面，10 叶片，1.0 m，E60，700 g，极速暗光虚化传奇，F028）。
- **Images (binding)**: summilux_50_lens_cutout.png
- **Native-ready**: p07-50mm-triad-table=yes
- **Motion suggestion**: Deterministic Morph transition receiving `summilux-lens-hero` from P05 (or smooth slide continuity across Act II).

#### Slide 08 - 2023 Summilux-M 50mm f/1.4 ASPH. 双凸轮近摄突破

- **Audience move**: Highlight how Leica innovates mechanically inside classic constraints—breaking the 70-year 0.7 m rangefinder focus wall down to 0.45 m.
- **Relationships**: Mechanical mechanism breakdown (`0.7 m` optical rangefinder detent → `0.45 m` extended Live View range) + 3 engineering specifications.
- **Rhythm**: breathing
- **Composition**: Restrained Studio recall photo spread (`s.study()` on `#F5F4F0`) showcasing `summilux_focus_ring_macro.jpg` in a clean sculpted hero frame, paired with an architectural native linear **Focus-Scale Detent Diagram** (`∞ — 2.0m — 1.0m — 0.7m [黄斑联动终点 · 微阻尼手感点] — 0.45m [Live View 扩展近摄 · 1:6.4]`) in obsidian & vermilion and three open hairline-separated engineering annotations (`11 片圆形光圈`, `内置旋出式遮光罩`, `337 g · 59.3 mm`).
- **Title**: 从 0.7 m 到 0.45 m：双凸轮机构的毫米级微阻尼革命
- **Core message**: 2023 款 Summilux-M 50mm f/1.4 以专利双凸轮在 0.7 m 处设置清晰触觉阻尼，不牺牲黄斑精度即可延展至 0.45 m 近摄。
- **Content**: 2023 年全新 Summilux-M 50mm f/1.4 ASPH.：8 片 5 组（1 片非球面），光圈升级至 11 片圆形叶片提升焦外过渡；双凸轮扩展机构实现 0.7 m 旁轴联动 + 0.45 m 实时取景近摄（1:6.4 放大倍率）；镜长 59.3 mm × 直径 58.6 mm，重 337 g，E46 滤镜与内置旋出遮光罩（F026）。
- **Images (binding)**: summilux_focus_ring_macro.jpg

### Part 3: 数码时代的机械重构 (Act III: Digital-Mechanical Synthesis)

#### Slide 09 - 第三幕转场：M11 数码时代的机械重构

- **Audience move**: Pivot dramatically into the contemporary M11 era, spotlighting tactile top-plate controls fused with modern high-resolution digital engineering.
- **Relationships**: Chapter divider anchoring Act III (`M11` mechanical-digital synthesis).
- **Rhythm**: anchor
- **Composition**: `#A2-02` 3D foreground cutout depth pop-out on matte obsidian `#0F1114`: monumental `M11` (`190px` bold Space Grotesk in warm silver `#EAE8E2`) sits behind the floating transparent RGBA camera top-plate dial assembly cutout (`leica_top_dials_cutout.png`, `data-pptx-depth-layer="foreground"`), letting the knurled shutter/ISO dials and crimson-accented release hover in crisp 3D relief across the center letterforms (<45% width occluded). Below: `ACT III · 03` vermilion eyebrow and concise engineering keynote statement.
- **Title**: 第三幕 · 数码时代的机械重构
- **Core message**: 取消沿用近百年的可拆卸底盖，以三重分辨率 BSI CMOS 与 530 g 轻量化重构当代旁轴工程上限。
- **Content**: 副题：ACT III · DIGITAL-MECHANICAL SYNTHESIS；核心突破：M11（2022）保留 33.75 mm 顶盖纤薄手感，首次取消可拆底盖，引入直插式 1800 mAh 电池与 64 GB 内置存储（F015, F016）。
- **Images (binding)**: leica_top_dials_cutout.png
- **Motion suggestion**: Crisp fade reveal of `M11` display letters followed by calm upward float of `m11-top-dials-hero`.

#### Slide 10 - M11 三重分辨率与动态范围实证

- **Audience move**: Demonstrate how Triple Resolution pixel binning resolves the traditional conflict between ultra-high megapixels, dynamic range, and low-light speed.
- **Relationships**: Three-mode quantitative comparison (`L-DNG 60.3 MP` vs `M-DNG 36.5 MP` vs `S-DNG 18.4 MP`) paired with sensor architecture invariants.
- **Rhythm**: dense
- **Composition**: Warm archival silver-paper spread (`#F5F4F0`). Left 58% houses a clean **Native Column Chart** (`p10-triple-res-chart`) contrasting effective resolution across L-DNG (`60.3 MP`), M-DNG (`36.5 MP`), and S-DNG (`18.4 MP`), paired directly with bold native dynamic-range readout tags (`14 档` / `15 档` / `15 档 · DxOMark 14.8 EV`) aligned cleanly above each tier. Right 38% uses hairline-divided open editorial rows detailing zero-crop `35.8 × 23.9 mm` full-sensor readout, `ISO 64–50,000`, `64 GB` internal storage, and `1800 mAh BP-SCL7`.
- **Title**: 一块传感器，三档全幅分辨率：不裁切的像素合并哲学
- **Core message**: M11 三档分辨率均利用整块全画幅 BSI CMOS 感光面积，让摄影师在 6030 万极致解析与 15 档高宽容度间自由切换。
- **Content**: 35.8 × 23.9 mm 全画幅背照式 BSI CMOS，原生 ISO 64–50,000，全幅像素合并零焦距裁切（F016）：L-DNG 60.3 MP（官方 14 档动态范围，F017）、M-DNG 36.5 MP（官方 15 档动态范围，F018）、S-DNG 18.4 MP（官方 15 档 / DxOMark 14.8 EV，F019）；64 GB 内置存储与直插式 BP-SCL7 1800 mAh 电池（F015）。
- **Native-ready**: p10-triple-res-chart=yes

#### Slide 11 - 当代 M 家族四重减法形态：把“去掉什么”做成产品定义

- **Audience move**: Show how Leica turns restraint into explicit product architecture by deliberately subtracting color filters, red logos, or even the LCD screen.
- **Relationships**: Parallel four-variant subtractive taxonomy (M11 baseline → Monochrom → M11-P → M11-D).
- **Rhythm**: dense
- **Composition**: Dramatic obsidian dark gallery spread (`#14171C`). Top 34% spans the ultra-wide low-key studio banner (`leica_family_dark_band.jpg`) with subtle edge framing. Lower 52% divides cleanly into four unboxed editorial columns separated solely by razor-thin `1px` `#2A2F38` vertical hairlines (zero card boxes!), each anchored by an oversized crimson/silver subtraction badge (`全能基准` / `− 拜耳滤镜` / `− 正面红标` / `− 机背屏幕`) and verified technical specs.
- **Title**: 克制的终极形态：把“去掉什么”做成产品定义
- **Core message**: 在参数堆砌的时代，徕卡用 Monochrom、M11-P 与 M11-D 证明：每一次克制的减法，都释放出更专注的影像力量。
- **Content**: M11（2022）：全能基准，60/36/18 MP，64 GB 内置，530 g 铝 / 640 g 铜（F015, F020）；M11 Monochrom（2023）：去除拜耳色彩滤镜，纯黑白 BSI CMOS，原生 ISO 125–200,000，256 GB（F021）；M11-P（2023）：取消正面红标、换用顶盖镌刻与蓝宝石背屏，全球首款硬件原生 CAI/C2PA 内容凭证防篡改签名，256 GB（F022）；M11-D（2024）：彻底移除机背 LCD，以实体机械 ISO 拨盘替代，回归盲拍专注（F023）。
- **Images (binding)**: leica_family_dark_band.jpg

### Part 4: 威兹勒谱系与工艺传承 (Act IV: Archival Ledger, Material Craft & Manifesto)

#### Slide 12 - 七十年经典谱系全览：六大里程碑机身规格档案

- **Audience move**: Provide an authoritative, scannable archival specification ledger connecting all six pivotal M generations from 1954 to 2022.
- **Relationships**: Structured six-row historical specification matrix across six fixed engineering fields.
- **Rhythm**: dense
- **Composition**: Crisp museum archival paper spread (`#F5F4F0`). Clean top Swiss title strip with `1954 — 2024 ARCHIVAL LEDGER` monospace kicker, followed by a full-width borderless **Native Record Table** (`p12-m-lineage-table`) indexing M3, M6 (1984/2022), M9, M Typ 240, M10, and M11 across Year, Medium/Sensor, Depth, Weight, Viewfinder/EBL, and Milestone. Quiet bottom hairline footer highlighting the ongoing Wetzlar mechanical film line (`M6 2022 / MP / M-A`).
- **Title**: 七十年经典谱系全览：六大里程碑机身规格档案
- **Core message**: 从 1954 机械布帘到 2022 三重分辨率背照传感器，六代里程碑在严守轮廓秩序中完成跨越时代的跃迁。
- **Content**: 六代实证档案表：M3（1954，35mm 胶片，33.5 mm，580 g，0.91× / 63.0 mm）、M6（1984/2022，35mm 胶片，33.5 mm，575 g，0.72× / 49.9 mm，TTL 测光）、M9（2009，18 MP 柯达 CCD，37.0 mm，585 g，0.68×，首款全幅数码 M）、M Typ 240（2012，24 MP CMOS，42.0 mm，680 g，首款 CMOS 与视频）、M10（2017，24 MP CMOS，38.5 mm / 33.75 顶盖，660 g，0.73× / 50.55 mm，重归纤薄）、M11（2022，60.3/36.5/18.4 MP BSI CMOS，38.5 mm，530 g 黑 / 640 g 银，0.73× / 50.55 mm）；底注：威兹勒 Leitz Park 至今并行手工装配 M6（2022）、MP、M-A 纯机械胶片机（F006–F015, F024）。
- **Native-ready**: p12-m-lineage-table=yes

#### Slide 13 - 威兹勒手工工艺：530 g 铝顶 vs 640 g 黄铜的双重答卷

- **Audience move**: Connect tactile metallurgy (milled brass vs black anodized aluminum) directly to quantitative body-weight engineering across generations.
- **Relationships**: Material trade-off contrast (aluminum weight reduction vs solid brass patina) backed by seven-model weight ranking.
- **Rhythm**: breathing
- **Composition**: Restrained Studio recall photo spread (`s.study()` on `#F5F4F0`) anchoring the warm vertical Wetzlar craftsman photograph (`wetzlar_brass_craft.jpg`) on the left 38%, balanced on the right 58% by a crisp **Native Horizontal Bar Chart** (`p13-weight-ranking-chart`) ranking verified body weights from M11 Black (`530 g`, Leica vermilion highlight) through M6 (`575 g`), M3 (`580 g`), M9 (`585 g`), M11 Silver Brass (`640 g`), M10 (`660 g`), to M Typ 240 (`680 g`), plus two unboxed hairline-anchored metallurgical annotations underneath.
- **Title**: 530 g 铝顶 vs 640 g 黄铜：工程减重与时光包浆的双重答卷
- **Core message**: 黑漆铝顶将 M11 降至史上最轻 530 g，而银铬与 2022 复刻 M6 坚持实心铣削黄铜，将时间磨损留作独一无二的纪念。
- **Content**: M11 黑漆采用阳极氧化铝合金顶盖，含电池重 530 g，较银色黄铜顶盖版（640 g）轻 110 g（约 20% 减重）（F015）；2022 年复刻版 M6 放弃 1984 原版锌合金顶盖，改用实心铣削黄铜黑漆顶盖（空机 575 g），保留岁月露铜包浆质感（F011）；七机型重量实证对比：M11 黑漆 530 g < M6 575 g < M3 580 g < M9 585 g < M11 银铬 640 g < M10 660 g < Typ 240 680 g（F010–F015, F024）。
- **Images (binding)**: wetzlar_brass_craft.jpg
- **Native-ready**: p13-weight-ranking-chart=yes

#### Slide 14 - 尾声宣言：守护值得永远不变的那 27.80 毫米

- **Audience move**: Close with unforgettable visual resonance, uniting 1954 heritage and 2025 precision in one lasting design manifesto.
- **Relationships**: Closing synthesis echoing P01's 3D depth pop-out language across the seventy-year bookend (`1954` → `2025`).
- **Rhythm**: anchor
- **Composition**: `#A2-02` 3D foreground cutout depth pop-out on matte obsidian `#0F1114`: monumental `1954` (`196px` bold Space Grotesk in warm silver `#EAE8E2`) spans across the dark museum canvas behind the crisp floating silver-chrome classic Leica M3 cutout (`leica_m3_closing_cutout.png`, `data-pptx-depth-layer="foreground"`), crossing cleanly over the central digits (<42% width occluded). Below the floating silhouette: one luminous vermilion Leica red point (`#E11D38`), the bold closing manifesto sentence in crisp Noto Serif SC, and quiet archival data attribution along the bottom baseline.
- **Title**: 守护值得永远不变的那 27.80 毫米
- **Core message**: 真正经得起七十年考验的设计，不是不断叠加功能，而是守护住值得永远不变的那 27.80 毫米。
- **Content**: 结语宣言：「真正经得起七十年考验的设计，不是不断叠加功能，而是守护住值得永远不变的那 27.80 毫米。」底部归档与出处：Wetzlar · Ernst Leitz · Leica M (1954–2025) · 规格数据源自 Leica Camera AG 官方技术档案与 DxOMark 传感器实测（F001, F002, F015, F024）。
- **Images (binding)**: leica_m3_closing_cutout.png
- **Motion suggestion**: Slow dignified reveal of `1954` backdrop followed by gentle foreground arrival of the classic M3 cutout `m3-closing-hero`, closing in quiet museum stillness.

## X. Speaker Notes Plan (Reference)

- **Register**: Museum-curated keynote narration in Simplified Chinese — calm, precise, authoritative, letting bold visuals and 3D depth spreads breathe while supplying historical nuance, optical intuition, and engineering context behind the concise slide headlines.
- **Pacing**: 120–200 Chinese characters per slide (shorter 90–130 characters on P01, P05, P09, P14 visual breathing/divider spreads; richer 160–220 characters on P04, P06, P07, P10, P12 data/engineering slides), with smooth oral handoffs between acts.

## Forbidden

- Do not use repetitive tinted-box + thin colored accent-stripe cards (user)
- Do not fabricate unverified MTF curves or optical specifications (user)
- Do not use green or multi-hue RGB soup palettes; preserve Leica obsidian, archival silver-paper, neutral titanium grays, and surgical Leica vermilion red only (user)
