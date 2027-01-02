<!-- ppt-master-schema: design-spec/v1 -->
# 380_neon_ocean_depth_flagship_20270102 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 380_neon_ocean_depth_flagship_20270102 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | Natural-history museum exhibition visitors, science briefing audiences, and marine science enthusiasts |
| Communication Intent | Systematically reveal Earth's vertical ocean column from sea level (0 m) to the 10,909 m Challenger Deep through verified oceanographic measurements, physical laws, extreme biological adaptations, and deep-submergence exploration milestones |
| Desired Audience Outcome | Build an accurate mental scale of vertical ocean depth, grasp hydrostatic pressure and light attenuation laws, and appreciate how modern submersibles and Seabed 2030 map Earth's last frontier |
| Core Message / Ask / Action | Although oceans cover 70.8% of Earth and 90% of marine life crowds into the sunlit top 1.8% (0–200 m), chemosynthesis, piezophilic biology, and full-ocean-depth crewed submersibles prove that life and human discovery extend down to 1,100 atm in the Mariana Trench |
| Delivery Context | Museum-atlas visual storytelling paired with documentary-grade presentation pacing (`balanced` reading mode with 14 speaker notes and purposeful motion/Morph) |
| Artifact Afterlife | Flagship natural-history presentation deck and fully editable native PowerPoint showcase |
| Reading Mode | balanced |
| Image Usage | unrestricted |
| AI Image Acquisition Path | auto |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user request |
| Custom Animations | enabled — user request |
| Narration Audio | disabled — default |
| Required Coverage | 100% verified NOAA/WHOI/MBARI/GEBCO/Five Deeps/CAS Fendouzhe oceanography facts with zero invented statistics; four 3D foreground cutout depth pop-outs (P01 Sperm Whale, P04 Manta Ray, P07 Giant Squid, P11 Manned Titanium Submersible); three native calibrated Excel charts, two native semantic tables, two native OMML equations, and one offline world trenches map |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)
- **Mode**: custom
- **Mode References**: narrative, showcase
- **Mode Behavior**: Documentary vertical-descent narrative arc paired with museum-atlas visual presence — monumental depth thresholds (0 m, 200 m, 1,000 m, 10,909 m) punctuate structured oceanographic evidence spreads, carrying viewers smoothly from sunlit surface waters into the pitch-black hadal trench and back to a luminous epilogue.
- **Visual style**: custom
- **Visual Style References**: editorial, data-journalism, swiss-minimal
- **Visual Style Behavior**: Bright natural-history museum-atlas aesthetic anchored on sunlit sea-salt ivory and glacial alabaster (`P01–P09`, `P14`), pivoting deliberately into bathyal/hadal midnight navy only during the abyssal climax (`P10–P13`). Pure editorial grouping via generous whitespace, crisp 1px horizontal bathymetric hairlines, shared typographic baselines, monumental display numerals, and disciplined flat color planes — strictly zero tinted card boxes with top/left accent stripes.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F6F8FA | Sunlit sea-salt ivory / glacial alabaster primary gallery ground (`P01–P09`, `P14`) |
| Secondary background | #EDF2F7 | Soft sea-mist secondary ground and table band surface |
| Primary | #0D243B | Deep oceanographic Prussian navy for headlines, monumental numerals, and primary structural ink |
| Accent | #C84B28 | Warm hydrothermal coral-amber single warm complement for vents, manned submersibles, and pressure highlights |
| Secondary accent | #1D5B8C | Pelagic steel-blue for water-column strata, secondary data series, and bathymetric scales |
| Body text | #133B5C | High-contrast Prussian navy body ink on light gallery grounds |
| Secondary text | #4A657D | Restrained slate-blue ink for captions, axis labels, and source lines |
| Divider | #CBD5E1 | Crisp 1px bathymetric hairline dividers on light grounds |

### Supporting Palette (Reference)
- **Intentional dark descent grounds (`P10–P13` only)**: Bathyal midnight navy `#0A1929` and deep hadal navy `#071321`, with subtle dark table bands `#0F243A` and dark hairlines `#1E3A5F`.
- **Dark-ground inks (`P10–P13` only)**: Mist white `#E6F1FA` body text, warm silver `#DCE7F2` monumental display numerals, muted blue-gray `#94B2CC` captions.
- **Dark-ground luminous highlight (`P10–P13` only)**: Bioluminescent cyan `#38BDF8` strictly reserved for dark-canvas graphics, chart series, and depth-gauge highlights — never used as small body text or muddied on light paper.
- **Cool twilight transition ground (`P07`)**: Deepening sea-mist slate `#E8EFF5` bridging sunlit waters to the aphotic threshold.

### AI Image Strategy (Reference)
- **Image Rendering**: custom
- **Image Rendering References**: nature, editorial
- **Image Rendering Behavior**: Crisp museum-grade natural-history specimen photography and fine-ink editorial illustration harmonized to Prussian navy `#0D243B`, sunlit alabaster `#F6F8FA`, and hydrothermal coral-amber `#C84B28`. Four hero specimens and submersible cutouts render as razor-sharp 2K transparent RGBA studio plates with zero background halo; two editorial plates render with controlled atmospheric lighting and clean quiet negative space for native typography.

## IV. Typography System

- **Display stack**: Space Grotesk, Noto Sans SC
- **Title stack**: Source Serif 4, Noto Serif SC
- **Body stack**: Inter, Noto Sans SC
- **Data stack**: IBM Plex Mono, Noto Sans SC

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 36 |
| Subtitle | 22 |
| Annotation | 13 |
| Display | 200 |

## V. Layout Principles

- **Layout (binding)**: Maintain zero tinted card boxes with top/left accent stripes across all 14 slides; organize content purely through whitespace, horizontal depth hairlines, shared baselines, monumental typography, and deliberate full-width or asymmetric color planes (`enclosed_text_pct < 8%`).
- **3D Cutout Depth Formula (binding)**: On all four 3D foreground cutout spreads (`P01`, `P04`, `P07`, `P11`), render oversized display typography behind the `data-pptx-depth-layer="foreground"` transparent PNG using opaque solid fill (`fill-opacity="1"`), `letter-spacing="0"`, at least `45–60 px` of visible letter/numeral crowns rising cleanly above the cutout alpha top edge, and `<55%` line-width occlusion so zero `image_over_text` warnings trigger.

### Spatial Rhythm (Reference)
- Preserve a consistent subtle right-edge vertical bathymetric depth track across transition pairs (`P03→P04`, `P06→P07`, `P10→P11`) to anchor deterministic PowerPoint Morph glides down from `0 m` to `200 m`, `1,000 m`, and `10,909 m`.
- Pair generous open gallery spreads (`P01`, `P04`, `P07`, `P11`) with crisp editorial data, map, table, and equation spreads so dense evidence never collides with breathing pauses.

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5

| Icon Path | Meaning |
| --- | --- |
| `icons/waves.svg` | Ocean surface and water-column circulation |
| `icons/sun.svg` | Epipelagic sunlight and photosynthesis |
| `icons/gauge.svg` | Hydrostatic pressure measurement |
| `icons/thermometer.svg` | Thermocline and deep-water temperature |
| `icons/flame.svg` | Hydrothermal vent heat and chemosynthesis |
| `icons/compass.svg` | Bathymetric mapping and Pacific subduction trenches |
| `icons/bulb.svg` | Deep-sea bioluminescence |
| `icons/anchor.svg` | Deep-submergence vessels and seafloor landing |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 03 | table | `table/metric_table` | NOAA five-zone vertical oceanographic physical & ecological specification matrix |
| Slide 06 | chart | `chart/dual_axis_line_chart` | Vertical hydrostatic pressure (atm) and typical open-ocean temperature (°C) from 0 m to 10,935 m |
| Slide 08 | chart | `chart/column_chart` | Five ocean depth zones vertical depth span share (%) contrasting 1.8% sunlit zone vs 45.1% hadal depth span |
| Slide 12 | chart | `chart/column_chart` | Historic Challenger Deep manned & unmanned submersible descent depths (1960 Trieste to 2020 Fendouzhe) |
| Slide 13 | table | `table/comparison_matrix` | Three extreme deep-sea biological survival mechanisms (bioluminescence, chemosynthesis, piezophilic TMAO) |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status | Reference |
| --- | --- | --- | --- | --- | --- |
| `sperm_whale_cutout.png` | Razor-sharp transparent RGBA studio natural-history cutout of a Sperm Whale (`Physeter macrocephalus`) swimming gracefully left-to-right in gentle descent, matte deep slate-navy skin with crisp sunlit contour shading, isolated on pure transparent background | no-crop | ai | Generated | `text_policy: none; page_role: local;` Foreground 3D cutout crossing monumental cover display type on bright `#F6F8FA` canvas (P01); crisp alpha edges, zero white/black halo |
| `manta_ray_cutout.png` | Razor-sharp transparent RGBA studio natural-history cutout of a Giant Oceanic Manta Ray (`Mobula birostris`) gliding gracefully across frame in three-quarter side-dorsal angle, sweeping wingtips, slate-blue upper mantle and ivory underside edge, pure transparent background | no-crop | ai | Generated | `text_policy: none; page_role: local;` Foreground 3D cutout crossing monumental `200M` numerals on bright `#F6F8FA` canvas (P04); crisp alpha edges, zero halo |
| `giant_squid_cutout.png` | Razor-sharp transparent RGBA studio natural-history cutout of a Giant Squid (`Architeuthis dux`) sweeping gracefully diagonally across frame with streamlined mantle, large detailed eye, and trailing tentacles in natural deep brick-crimson and pale pearl tones, pure transparent background | no-crop | ai | Generated | `text_policy: none; page_role: local;` Foreground 3D cutout crossing monumental `1000M` numerals on cool `#E8EFF5` canvas (P07); crisp alpha edges, zero halo |
| `submersible_cutout.png` | Razor-sharp transparent RGBA studio scientific cutout of a modern full-ocean-depth manned titanium submersible (inspired by *Fendouzhe* / *Limiting Factor*), clean three-quarter side profile with brushed titanium and white fairing, coral-amber `#C84B28` trim stripe, twin robotic arms, and soft cyan-white viewport glow, pure transparent background | no-crop | ai | Generated | `text_policy: none; page_role: local;` Foreground 3D cutout crossing monumental `10909M` silver numerals on deep `#071321` abyssal navy canvas (P11); crisp alpha edges, zero white/dark halo |
| `hydrothermal_vent_plate.jpg` | Atmospheric natural-history editorial illustration of a deep-sea black smoker hydrothermal vent chimney erupting dark mineral plumes from basalt seafloor into `#0A1929` abyssal waters, warm coral-amber `#C84B28` mineral glow and pale giant tubeworms around base | adaptive | ai | Generated | `text_policy: none; page_role: local;` Framed architectural editorial plate for P10 dark climax spread (approx. 520×540 vertical/square crop, atmospheric right-weighted chimney) |
| `seabed_horizon_plate.jpg` | Sunlit museum-atlas editorial illustration looking across a tranquil glacial-blue open ocean horizon with a crisp white oceanographic survey ship and faint bathymetric sonar contours fading into pale `#F6F8FA` alabaster sky | adaptive | ai | Generated | `text_policy: none; page_role: local;` Framed architectural editorial plate for P14 light closing spread (horizontal landscape approx. 1160×260 or right-side 560×440 architectural window) |
| `world_trenches_map.png` | Offline Pacific-focused world bathymetric basemap generated via `geo_map.py` showing ocean basin coastlines in light alabaster/slate atlas tones (`analysis/world_trenches_coords.json`) | no-crop | script | Rendered | Generator: `geo_map.py`; Pacific-centered or world coastlines for plotting the 5 deepest ocean trenches (Mariana, Tonga, Philippine, Kermadec, Kuril-Kamchatka) on P09; companion coords JSON: `analysis/world_trenches_coords.json` |

## IX. Content Outline

### Part 1: 垂直尺标与海表之光（0–200 m）

#### Slide 01 - 垂直海洋深度图谱：从海平面到 10,909 米马里亚纳海沟

- **Audience move**: Immediately establish awe at Earth's vertical ocean scale through a luminous museum-atlas gallery cover with 3D subject depth pop-out.
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: Sunlit alabaster canvas anchored by monumental solid navy display lettering (`DEEP SEA` / `0–10909M`) partially crossed in front by a diving transparent RGBA sperm whale with crisp letter crowns soaring above.
- **Composition**: Full-canvas bright alabaster gallery plane; monumental solid ocean-navy display lettering spans the middle band (`letter-spacing="0"`), crossed cleanly in the foreground by a transparent sperm whale silhouette (`data-pptx-depth-layer="foreground"`) leaving 50+ px of letter crowns above and quiet ivory margins around; serif Chinese title & subtitle rest bottom-left, institutional data colophon bottom-right, and a fine vertical depth scale begins at `0 m` along the right edge.
- **Title**: 垂直海洋深度图谱：从海平面到 10,909 米马里亚纳海沟
- **Core message**: 地球超过七成表面被海洋覆盖，从透光海面至万米挑战者深渊是一部跨越 1,100 倍大气压的垂直自然史。
- **Content**: 副标题：从海平面 0 米到挑战者深渊 10,909 米的物理、生态与深潜实证图谱；权威数据来源标识（NOAA · WHOI · MBARI · GEBCO · CAS）；代表性跨带深潜生物抹香鲸（可潜至 2,250 m）。Fact IDs: F001, F003, F020, F036.
- **Images (binding)**: `sperm_whale_cutout.png`
- **Motion suggestion**: Calm fade-in on cover lettering and title; subtle `entrance_rise_up` on foreground sperm whale cutout.

#### Slide 02 - 地球的垂直水圈：0 米至 10,935 米宏观尺度

- **Audience move**: Anchor the viewer's physical scale by contrasting mean ocean depth, inverted Mount Everest, and global seafloor mapping progress.
- **Relationships**: order (continental shelf → slope → abyssal plain → hadal trench); contrast (Mount Everest 8,848 m vs Challenger Deep 10,935 m)
- **Rhythm**: dense
- **Composition**: Architectural editorial study split: left/top presents three hairline-separated monumental macro metrics (`70.8%` 地表覆盖、`3,688 m` 平均深度、`10,935 m` 已知极深); main stage renders a solid-massing bathymetric cross-section strata diagram stepping from sea level down through the abyssal plain (`>70%` seafloor) into the V-shaped Mariana Trench, directly juxtaposing an inverted Mount Everest silhouette (`8,848 m`, leaving `2,087 m` of water overhead).
- **Title**: 地球的垂直水圈：倒置珠峰之上仍隔两公里深海
- **Core message**: 海洋容纳地球 97% 水体，挑战者深渊 10,935 米的最大深度比海拔 8,848 米的珠穆朗玛峰还要深出 2,087 米。
- **Content**: 地球海洋覆盖 70.8% 地表（3.61 亿 km²）、总水量 1.335×10⁹ km³；全球平均深度 3,688 m；大洋中脊绵延逾 64,000 km，深海平原占海底 70% 以上；挑战者深渊 10,935±6 m 较珠峰高差深 2,087 m；Seabed 2030 海底高分辨率测绘率已由 2017 年 6% 升至 28.7%。Fact IDs: F001, F002, F003, F004, F005, F006.

#### Slide 03 - 五大垂直分带全景：NOAA 海洋水层参数矩阵

- **Audience move**: Equip the audience with a crisp reference ledger of NOAA's five vertical depth zones before descending layer by layer.
- **Relationships**: order (epipelagic → mesopelagic → bathypelagic → abyssopelagic → hadalpelagic across shared physical criteria)
- **Rhythm**: dense
- **Composition**: Museum-atlas full-width reference table anchored below a concise serif headline and hairline rule; alternating pale sea-mist row bands and right-aligned `IBM Plex Mono` depth/pressure columns allow instant vertical scanning, while the right-edge bathymetric gauge starts at the `0–200 m` sunlit zone to prepare the Morph descent into P04.
- **Title**: 五大垂直海洋分带：光、温、压与生命的阶梯
- **Core message**: NOAA 依据光照、温度与静水压将大洋水柱划分为五大垂直带，每跨越一道深度边界，物理环境与生命形态均发生质变。
- **Content**: 表层透光带（0–200 m，充足阳光光合作用，-2至36°C，1–21 atm，聚集~90%海洋生命）；中层暮光带（200–1,000 m，微光不可光合，主温跃层骤降，21–101 atm，生物发光初现）；深层午夜带（1,000–4,000 m，完全无光，恒温~4°C，101–400 atm，抹香鲸可达上缘）；深渊带（4,000–6,000 m，漆黑，0–2°C，400–600 atm，占深海海底约75%）；超深渊带（6,000–10,935 m，海沟峡谷，1–4°C，600–1,100 atm，嗜压微生物与端足类）。Fact IDs: F008, F009, F010, F011, F012, F013, F014, F015, F016.
- **Native-ready**: `p03-zones-matrix=yes`
- **Motion suggestion**: Right-edge depth gauge (`0 m`) serves as Morph origin for P04.

#### Slide 04 - 200 米阈值：滑离透光带，潜入暮光边缘

- **Audience move**: Feel the dramatic ecological pivot at 200 meters where photosynthesis stops yet pelagic megafauna dive for sustenance.
- **Relationships**: contrast (1.8% depth share vs 90% marine life; 27% surface filter-feeding vs 73% mesopelagic diet)
- **Rhythm**: breathing
- **Composition**: Bright sunlit alabaster gallery spread mirroring P01's 3D depth grammar: monumental solid navy `200M` spans the upper canvas (`letter-spacing="0"`), crossed cleanly in front by a transparent RGBA Giant Oceanic Manta Ray gliding across the lower two-thirds with 50+ px of numeral crowns clearly visible above; three borderless hairline-separated editorial captions anchor the bottom band while the right-edge Morph gauge glides down to `200 m`.
- **Title**: 200 米边界：不足 2% 深度，却承载九成海洋生命
- **Core message**: 200 米是海洋光合作用的终点线；看似属于阳光海面的巨型远洋蝠鲼，实则有 73% 的食物来自 200 米以下的暮光深水。
- **Content**: 0–200 m 透光带仅占垂直总深度 1.8%，却完成几乎全部海洋初级生产并汇聚约 90% 海洋生物；巨型远洋蝠鲼（*Mobula birostris*）翼展可达 7 米、重达 3 吨，拥有鱼类最大大脑（200 g）及奇网血管保温结构，2016 年研究揭示其 73% 食谱源自中层暮光带，仅 27% 来自表层滤食。Fact IDs: F008, F010, F011, F021, F022, F023.
- **Images (binding)**: `manta_ray_cutout.png`
- **Motion suggestion**: Morph transition from P03 moving right-edge depth gauge to `200 m`; subtle `entrance_rise_up` on foreground manta cutout.

#### Slide 05 - 阳光如何消失？比尔-朗伯光衰减定律与光谱分层

- **Audience move**: Understand the exact mathematical and optical mechanism behind the 200 m and 1,000 m light boundaries.
- **Relationships**: order (wavelength absorption: red ~10–15 m → orange/yellow → green → blue up to ~1,000 m); link (Beer-Lambert exponential decay → euphotic/dysphotic/aphotic zones)
- **Rhythm**: dense
- **Composition**: Asymmetric editorial physics spread: left column presents the native editable OMML Beer-Lambert equation (`I(z) = I_0 e^{-k z}`) above clean parameter definitions and key optical thresholds; right panel renders a solid-massing architectural wavelength penetration cross-section showing red light extinguished within 15 m, photosynthesis halting at 200 m, and residual clear-ocean blue light fading out by 1,000 m.
- **Title**: 比尔-朗伯光衰减定律：为什么深海只剩幽蓝与漆黑
- **Core message**: 太阳光在海水中按指数规律衰减，长波红光在浅水区迅速被吸收，仅微弱蓝光可透至百米乃至千米极限。
- **Content**: 光学衰减遵循比尔-朗伯定律；红光与红外光衰减系数大，在表层约 10–15 米即几乎耗尽；短波蓝绿光穿透最深，清澈大洋中极微弱蓝光最深可达约 1,000 m；200 m 以下罕有显著光照，光合作用停止，进入暮光带（200–1,000 m）与无光带（>1,000 m）。Fact IDs: F011, F019.
- **Mathematical content**: I(z) = I_0 e^{-k z}

### Part 2: 温跃层、静水压与太平洋海沟带（200–6,000 m）

#### Slide 06 - 物理双曲线：静水压线性飙升与温跃层骤降

- **Audience move**: Grasp the twin physical laws governing every deep-sea organism and submersible hull: linear hydrostatic crushing pressure and the sharp mesopelagic thermocline.
- **Relationships**: contrast (linear pressure climb 1 → 1,100 atm vs sharp thermocline temperature plunge 22°C → 4°C → 1.5°C)
- **Rhythm**: dense
- **Composition**: Data-journalism main stage: a calibrated dual-axis line chart occupies the left 64% of the canvas (coral-amber line for hydrostatic pressure in `atm`, Prussian navy line for typical open-ocean temperature in `°C` across `0 m → 10,935 m`), paired on the right with the native editable OMML hydrostatic pressure equation (`P(z) = P_0 + \rho g z`), key physical anchors (`+1 atm / 10.06 m`, `1,126.79 bar` Five Deeps CTD), and the right-edge depth gauge poised at `400 m` for Morph descent into P07.
- **Title**: 压力与温度双剖面：每下潜 10 米递增 1 个大气压
- **Core message**: 随着深度增加，静水压按线性规律飙升至海平面的 1,100 倍，而水温在 200–1,000 米温跃层断崖式跌落至恒定 4°C 以下。
- **Content**: 静水压公式 $P(z)=P_0+\rho g z$，海面 1 atm（14.7 psi），每下潜 10.06 m 增压 1 atm；4,000 m 达 ~400 atm（5,850 psi）；挑战者深渊 10,928 m 处 Five Deeps 实测 1,126.79 bar（112.68 MPa）；温跃层集中于 200–1,000 m，1,000 m 以下恒冷约 4°C，深渊带 0–2°C，海沟底 1–4°C。Fact IDs: F009, F012, F013, F014, F016, F017, F018.
- **Mathematical content**: P(z) = P_0 + \rho g z
- **Native-ready**: `p06-pressure-temp-chart=yes`
- **Motion suggestion**: Right-edge depth gauge prepares Morph descent into P07 (`1,000 m`).

#### Slide 07 - 1,000 米无光界线：大王乌贼与生物发光之海

- **Audience move**: Cross the threshold of perpetual darkness and discover how deep-sea animals invent their own light and giant optics to survive.
- **Relationships**: contrast (2.5% coastal bioluminescence vs 76% open-ocean pelagic bioluminescence)
- **Rhythm**: breathing
- **Composition**: Deepening cool sea-mist slate spread (`#E8EFF5`) signaling the last whisper of sunlight: monumental solid Prussian navy `1000M` (`letter-spacing="0"`) spans the upper field, swept across in front by a transparent RGBA Giant Squid (`data-pptx-depth-layer="foreground"`) with 50+ px of numeral crowns clear above; three crisp hairline-divided natural-history notes sit below (`76%` MBARI 发光比例、`27 cm` 巨眼直径、`12–13 m` 体长与氯化铵浮力), while the right-edge Morph marker glides to `1,000 m`.
- **Title**: 1,000 米无光之门：76% 深海生命自带光源
- **Core message**: 越过 1,000 米太阳光彻底归零，但生物发光取代日光成为通用语言——大王乌贼演化出直径 27 厘米的巨眼以捕捉暗夜微光。
- **Content**: 1,000 米以下进入永恒无光带；MBARI 东太平洋研究证实 76% 开阔深海动物具备发光能力（近岸仅 2.5%），横跨逾 700 属，腔肠素跨越 9 个动物门发射蓝绿光；大王乌贼（*Architeuthis dux*）栖息于 300–1,000 m（2005 年小笠原群岛 900 m 首拍活体），雌性全长 12–13 m、重 275 kg，眼球直径至少 27 cm（瞳孔 9 cm），体液富含氯化铵维持中性浮力。Fact IDs: F011, F024, F025, F026.
- **Images (binding)**: `giant_squid_cutout.png`
- **Motion suggestion**: Morph transition from P06 moving right-edge depth gauge down to `1,000 m`; subtle `entrance_rise_up` on foreground giant squid cutout.

#### Slide 08 - 垂直深度与海底面积错配：90% 生命挤在 1.8% 浅层

- **Audience move**: Appreciate the counterintuitive geometry of Earth's ocean: almost half of vertical depth lies inside trenches covering less than 1% of the seabed.
- **Relationships**: contrast (vertical depth span shares across five zones vs Seabed 2030 seafloor area shares and epipelagic biodiversity share)
- **Rhythm**: dense
- **Composition**: Crisp two-zone data-journalism spread on `#F6F8FA`: left 60% hosts a calibrated native Excel column chart of the five ocean zones' exact share of vertical depth span (`1.8%`, `7.3%`, `27.4%`, `18.3%`, `45.1%` highlighted in hydrothermal coral-amber); right 36% presents a clean hairline-structured Seabed 2030 seafloor area breakdown (`0–1,500 m: 13.7%`, `1,500–3,000 m: 11.0%`, `3,000–5,750 m: 72.6%`, `5,750–11,000 m: 2.7%`) and the stark `90%` epipelagic biodiversity contrast.
- **Title**: 空间错配：45.1% 垂直深度压缩在不足 1% 的海底海沟
- **Core message**: 透光带仅占垂直深度 1.8% 却聚集九成海洋生命；相反，超深渊带占据 45.1% 垂直跨度，却仅占全球海底面积的 0.25%–1%。
- **Content**: 五大垂直带占总深度 10,935 m 的精确比例：透光带 1.8%、暮光带 7.3%、午夜带 27.4%、深渊带 18.3%、超深渊带 45.1%；Seabed 2030 全球海底面积分深占比：0–1,500 m 占 13.7%、1,500–3,000 m 占 11.0%、3,000–5,750 m 深海平原占 72.6%、5,750–11,000 m 占 2.7%；全球 47 处超深渊生境仅覆盖 0.25%–1% 海底。Fact IDs: F007, F010, F014, F015.
- **Native-ready**: `p08-depth-share-chart=yes`

#### Slide 09 - 环太平洋俯冲带：全球五大最深海沟地理坐标

- **Audience move**: Locate Earth's five deepest subduction trenches geographically and see why all five ring the Pacific Plate.
- **Relationships**: membership (all 5 deepest trenches belong to Pacific subduction zones); order (ranked by measured maximum depth 10,935 m → 9,604 m)
- **Rhythm**: dense
- **Composition**: Light cartographic atlas spread: left 64% displays the offline `geo_map.py` Pacific/world coastline basemap overlaid with native SVG coral-amber pinpoint markers and hairline coordinate callouts for all 5 trenches; right 32% presents a borderless ranked depth index (1. 马里亚纳 10,935 m 至 5. 千岛-堪察加 9,604 m) with tectonic subduction note.
- **Title**: 地球最深的五道裂谷，全部沿着太平洋板块俯冲带展开
- **Core message**: 当古老致密的太平洋板块俯冲潜入相邻板块之下，在西太平洋与西南太平洋塑就了地球全部五大万米级超深海沟。
- **Content**: 1. 马里亚纳海沟（挑战者深渊 10,935 m，11.37°N 142.59°E，长 2,550 km 宽 69 km）；2. 汤加海沟（地平线深渊 10,820 m，23.25°S 174.73°W，南半球最深）；3. 菲律宾海沟（埃姆登/加拉太亚深渊 10,540 m，10.4°N 126.6°E）；4. 克马德克海沟（10,047 m，31.9°S 177.3°W）；5. 千岛-堪察加海沟（9,604 m，44.2°N 150.3°E）。Fact IDs: F003, F015, F016, F031.
- **Images (binding)**: `world_trenches_map.png`

### Part 3: 黑暗深渊、化学合成与万米挑战者深渊（暗色深潜高潮 P10–P13）

#### Slide 10 - 无需阳光的绿洲：400°C 深海热液喷口与化能合成

- **Audience move**: Experience the dramatic tonal pivot into abyssal darkness and witness ecosystems thriving on volcanic chemistry instead of sunlight.
- **Relationships**: contrast (400°C vent fluid vs 2°C ambient seawater millimeters away; chemosynthesis vs photosynthesis)
- **Rhythm**: breathing
- **Composition**: First slide of the intentional bathymetric dark descent (`#0A1929`): restrained architectural editorial study layout placing the framed atmospheric hydrothermal vent plate (`hydrothermal_vent_plate.jpg`) on the right half while the left editorial column pairs a stark warm-coral `400°C` vs luminous-cyan `2°C` thermal contrast, 1977 Galapagos discovery beat, and hairline-spaced ecological facts (`~800` 物种、6 英尺巨型管虫、1,000 km 孤岛间距). Right-edge depth gauge sits at `4,000 m` ready to Morph down to `10,909 m` on P11.
- **Title**: 黑暗中的生命绿洲：400°C 热液喷口改写生命能量法则
- **Core message**: 1977 年发现的海底热液喷口证明生命未必依赖太阳——化能合成微生物利用硫化氢与地热矿物，在漆黑高压海底撑起约 800 种特化生物。
- **Content**: 1977 年加拉帕戈斯裂谷首次发现热液喷口；黑烟囱流体高达 350–400°C（Lost City 型 50–90°C），极端静水压阻止海水沸腾，喷口外数毫米即跌至约 2°C；化能合成菌氧化硫化氢与甲烷固碳，与无口无消化道的 6 英尺巨型管虫共生；单个热液区仅足球场大小，彼此相隔可达 1,000 公里。Fact IDs: F027, F028.
- **Images (binding)**: `hydrothermal_vent_plate.jpg`
- **Motion suggestion**: Right-edge depth gauge (`4,000 m`) anchors Morph descent into P11 (`10,909 m`).

#### Slide 11 - 10,909 米挑战者深渊：全海深载人潜器破境万米

- **Audience move**: Arrive at the deck's emotional and physical climax — 10,909 meters beneath the Pacific aboard a titanium-hulled crewed submersible.
- **Relationships**: none
- **Rhythm**: anchor
- **Composition**: Climax dark-abyssal gallery spread on `#071321`: monumental opaque warm-silver `10909M` (`letter-spacing="0"`) spans the upper-center dark field, crossed cleanly in front by the transparent RGBA manned titanium submersible cutout (`data-pptx-depth-layer="foreground"`) leaving 50+ px of silver numeral crowns unobstructed above; crisp hairline-separated engineering callouts sit below (`Ti62A` 钛合金球舱 / `3 人` 载员与 6 小时续航 / `111 MPa` 极端静水压), while the right-edge Morph marker reaches the luminous cyan `10,909 m` bottom stop.
- **Title**: 10,909 米挑战者深渊：钛合金球舱直抵地球最深处
- **Core message**: 2020 年 11 月 10 日，中国“奋斗者”号载 3 名科学家坐底挑战者深渊 10,909 米，在逾 1,100 倍大气压的万米海底实现实时高清直播。
- **Content**: “奋斗者”号（CSSC 建造、中科院深海所运维）：自重 36 吨、Ti62A 钛合金载人球舱、可载 3 人、续航 6 小时、有效载荷 240 kg、双机械臂各承重 60 kg；2020 年 11 月 10 日创 10,909 m 中国载人深潜纪录，2024–2026 年持续开展万米海底与 7,000 m 鲸落科考；海沟底压约 111 MPa（每平方英寸逾 8 吨）。Fact IDs: F016, F036.
- **Images (binding)**: `submersible_cutout.png`
- **Motion suggestion**: Morph transition from P10 moving right-edge depth gauge to `10,909 m`; subtle `entrance_rise_up` on foreground submersible cutout.

#### Slide 12 - 挑战者深渊深潜简史：1960–2020 六大里程碑

- **Audience move**: Trace six decades of engineering evolution from one-off bathyscaphe plunges to repeatable multi-crew full-ocean-depth science.
- **Relationships**: order (chronological 1960 → 1995 → 2009 → 2012 → 2019 → 2020); contrast (manned crewed submersibles vs unmanned ROV/HROV)
- **Rhythm**: dense
- **Composition**: Dark bathyal data-journalism spread (`#0A1929`): upper-main canvas hosts a calibrated native Excel column chart comparing the exact recorded touchdown depths of all 6 Challenger Deep expeditions on a precision `10,890–10,940 m` scale (highlighting NOAA's `10,935 m` benchmark, distinguishing unmanned ROVs in luminous cyan `#38BDF8` vs manned submersibles in coral-amber `#C84B28` / steel-blue); lower hairline strip summarizes each milestone's operator, crew/mode, and scientific breakthrough.
- **Title**: 跨越六十年的万米接力：挑战者深渊六大探测里程碑
- **Core message**: 从 1960 年“的里雅斯特”号首次触底到 2019–2020 年钛合金载人潜器高频往返，人类正从“抵达万米”迈向“常驻万米科考”。
- **Content**: 1960 *Trieste*（载人 2 人，西渊 10,911 m）；1995 *Kaikō*（日本无人 ROV，东渊 10,911 m，10,900 m 沉积物发现微生物）；2009 *Nereus*（WHOI 无人 HROV，东渊 10,902 m，27.8 小时采样）；2012 *Deepsea Challenger*（卡梅隆单人，东渊 10,908 m）；2019 *DSV Limiting Factor*（Five Deeps 载人，东渊 10,928 m / 1,126.79 bar，捐献多波束数据）；2020 *奋斗者号*（中科院 3 人载人，10,909 m，万米直播）。Fact IDs: F003, F018, F032, F033, F034, F035, F036.
- **Native-ready**: `p12-milestones-chart=yes`

#### Slide 13 - 深海极端生命适应图谱：发光、化能与嗜压边界

- **Audience move**: Synthesize the biological breakthroughs that allow life to colonize every vertical stratum from 200 m down to 10,935 m.
- **Relationships**: contrast (three extreme adaptation axes compared across depth range, biochemical mechanism, signature taxa, and physical limit)
- **Rhythm**: dense
- **Composition**: Sleek dark-atlas full-width comparison matrix on `#0A1929` (native semantic table `p13-adaptation-matrix`, borderless horizontal `#1E3A5F` rules and subtle `#0F243A` bands) contrasting 生物发光（Bioluminescence）、化学合成（Chemosynthesis）and 嗜压稳蛋白（Piezophiles & TMAO）, capped by a concise takeaway header noting the ~8,000–8,500 m biochemical fish limit versus 10,000+ m hadal invertebrates.
- **Title**: 突破物理极限：深海生命的三大演化策略矩阵
- **Core message**: 从腔肠素蓝绿发光、硫化氢化能固碳到 TMAO 抗压稳蛋白，深海生物以分子级革新将生命边界推至万米海沟底部。
- **Content**: 生物发光（200–4,000 m，76% 开阔深海物种，腔肠素跨 9 门，大王乌贼 27 cm 巨眼）；化学合成（2,000–4,000 m 热液区，氧化 H₂S/CH₄ 固碳，支撑 ~800 种生物与 6 英尺无口巨型管虫）；嗜压稳蛋白（6,000–10,935 m，马里亚纳狮子鱼 6,198–8,076 m 靠 TMAO 稳蛋白且颅骨未完全骨化，渗透压上限将硬骨鱼锁在 ~8,000–8,500 m，万米底仍存端足类、海参与巨型有孔虫）。Fact IDs: F025, F026, F028, F029, F030.
- **Native-ready**: `p13-adaptation-matrix=yes`

### Part 4: 重返海面与未竟边疆（明净回响 P14）

#### Slide 14 - 未竟之海：28.7% 测绘进度与地球最后边疆

- **Audience move**: Resurface into crisp daylight with an enduring sense of wonder and a clear grasp of how much of Earth's ocean floor remains uncharted.
- **Relationships**: contrast (6% mapped in 2017 vs 28.7% mapped today vs >71% still unmapped to high resolution)
- **Rhythm**: anchor
- **Composition**: Luminous sunlit gallery epilogue returning to `#F6F8FA`: restrained architectural editorial study pairing the sunlit ocean-horizon survey plate (`seabed_horizon_plate.jpg`) across the right/upper-right frame with a monumental Prussian navy `28.7%` hero statistic (`Space Grotesk`), a concise serif closing thesis on the left, three hairline-divided synthesis takeaways along the lower band (物理秩序 / 生命韧性 / Seabed 2030 全球测绘协作), and a quiet authoritative data colophon.
- **Title**: 回到海平面：71% 以上海底仍未精细测绘，深海探索刚刚启程
- **Core message**: 全球海底高分辨率测绘已从 2017 年的 6% 跃升至 28.7%（新增 9,000 万 km²），但覆盖地球七成表面的深海依然是人类最后的地理边疆。
- **Content**: Seabed 2030 进展：2017 年启动时仅 6% 海底完成高分辨率测绘，目前已达 28.7%，累计获取 9,000 万 km² 新多波束数据并建成 5 大区域中心；融合多波束声呐、自主潜器（AUV）与全海深载人潜器，持续推动联合国海洋科学十年（2021–2030）完整绘制全球海底图谱。权威出处总汇：NOAA · WHOI · MBARI · GEBCO Seabed 2030 · Five Deeps · CAS。Fact IDs: F001, F006, F018, F036.
- **Images (binding)**: `seabed_horizon_plate.jpg`

## X. Speaker Notes Plan (Reference)

- Documentary, measured, museum-curator narration across all 14 slides (`notes/total.md`), pairing vivid scale analogies (inverted Mount Everest, 8 tons per square inch) with exact verified institutional attributions (NOAA, WHOI, MBARI, GEBCO Seabed 2030, Five Deeps, CAS *Fendouzhe*) and smooth vertical-descent bridges between acts.

## Forbidden

- No tinted card boxes with top or left accent stripes (`0` box-stripe cards across all 14 slides) (user)
- No invented oceanographic statistics or unverified numbers (user)
- No vivid bioluminescent cyan text or muddied cyan accents on light paper grounds (user)
- No raw LaTeX braces (`_{...}` / `^{...}`) inside visible `<text>` fallback strings (user)
- No decorative irregular clip paths on fine charts, maps, or specimen cutouts that distort scientific fidelity (user)
