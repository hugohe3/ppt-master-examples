<!-- ppt-master-schema: design-spec/v1 -->
# 北斗：从一颗星到全球组网 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | ppt169_beidou_navigation_narrated |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 14 |
| Primary Language | zh-CN |
| Target Audience | 公众与科普展厅观众（无讲解员在场时通过自动播放讲解片了解北斗系统的建设脉络与核心能力） |
| Communication Intent | 以航天科普纪录片叙事与精密工程图谱结合，清晰阐释中国自主建设北斗的动因、三步走与有源到无源跃迁、3+3+24混合星座与双层服务区、公开服务实测性能、短报文与国际搜救特色、精密单点定位跃升、八大行业应用、2024产业规模及2035国家综合时空体系远景 |
| Desired Audience Outcome | 理解北斗从有源到无源的技术主线与混合星座优势，记住可核验的性能指标与短报文绝技，形成对北斗作为全球时空基础设施的清晰认知 |
| Core Message / Ask / Action | 中国以二十六年三步跨越与通导一体化自主创新，将一颗试验星织成服务全球的高精度时空之网，并稳步迈向2035国家综合时空体系 |
| Delivery Context | 自动播放中文有声讲解片（绑定既有14幕旁白音轨与SRT字幕，全片约6分钟），同步输出无声交互版与有声自动播放版原生PPTX |
| Artifact Afterlife | 科普展厅循环播放与可编辑原生PPTX留档演示 |
| Reading Mode | presentation |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — Narration Audio dependency (existing 14-slide recorded script preserved verbatim) |
| Custom Animations | enabled — explicit user requirement (narration-synced documentary choreography) |
| Narration Audio | enabled — explicit user requirement (reuse existing 14-slide audio and SRT tracks) |
| Required Coverage | 自主开放兼容渐进八字原则与国家安全/经济社会发展动因；三步走精确日期与18箭30星速度；有源→无源→星间链路技术跃迁；3+3+24混合星座轨道参数与双层服务区；BDS-OS-PS-3.0实测性能与五公开频点免费口径；区域/全球短报文与国际搜救返向链路；PPP分米级跃升与七项服务矩阵；八大应用领域、2024总产值5758亿元与98%智能手机占比；2035综合时空体系远景 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style (Reference)
- **Mode**: custom
- **Mode References**: narrative, showcase
- **Mode Behavior**: Documentary story-arc cadence combining cinematic full-bleed atmospheric pauses (cover, two act dividers, maritime rescue, 2035 finale) with authoritative aerospace telemetry and publication-grade data spreads; each slide anchors one dominant visual beat aligned to its spoken narration track.
- **Visual style**: custom
- **Visual Style References**: dark-tech, blueprint, photo-editorial, data-journalism, editorial
- **Visual Style Behavior**: Aerospace Orbital Observatory — alternating deep-space orbital navy (`#091426`) for cinematic photography, orbital mechanics, and world coverage with crisp technical blueprint paper (`#F6F8FB`) for engineering timelines, system schematics, native charts, and service matrices. Editorial hierarchy built from open negative space, crisp hairline rules, oversized monospace orbital numerals, sculptural photo apertures, and solid-mass native geometry rather than boxed dashboard cards.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #091426 | Deep Space Orbital Navy — primary dark canvas for cinematic covers, dividers, orbital observatory, global map, maritime rescue, and 2035 closing |
| Secondary background | #F6F8FB | Crisp Technical Blueprint Paper — light analytical canvas for timelines, architecture schematics, performance charts, matrices, and industry scale |
| Primary | #1B365D | Deep Orbital Navy — authoritative structural primary for light-ground headlines, dominant chart bars, table headers, and domain icons |
| Accent | #F5B73B | BeiDou Orbital Gold — surgical complementary warm focal accent on dark grounds for BDS-3 breakthroughs, GEO anchors, and decisive telemetry numerals |
| Secondary accent | #3B82F6 | Luminous Orbital Telemetry Blue — primary active global MEO orbital shell, signal arcs, and global service highlights on dark grounds |
| Body text | #F1F5FA | Lunar White — primary high-contrast copy on dark orbital grounds |
| Secondary text | #9EB3CC | Silver Telemetry Slate — quiet coordinates, captions, and secondary annotations on dark grounds |
| Divider | #264063 | Orbital Hairline — subtle technical rules and structural dividers on dark grounds |

### Supporting Palette (Reference)
- **Light-ground inks & surfaces**: Deep Space Ink `#0F1E36` (`L*=11.3`, primary copy & numerals on `#F6F8FB`), Aerospace Slate `#475A72` (`L*=37.8`, secondary captions & axis labels), Blueprint Tint `#EBF0F7` (subtle table zebra / structural zone), Crisp Blueprint Rule `#CBD5E1` (hairline dividers).
- **Grayscale-separated tonal series (zero emerald-green, zero crimson-red)**:
  - Dark grounds: MEO/Global Orbital Blue `#3B82F6` (`L*=55.6`) · Surgical BeiDou Gold `#F5B73B` (`L*=78.2`, `dL=22.6` vs Blue) · Lunar Silver `#E2ECF7` (`L*=92.6`, dashed IGSO & contrast rings, `dL=14.4` vs Gold, `dL=37.0` vs Blue) · Recessed Slate `#12233D` (`L*=13.6`).
  - Light grounds: Deep Orbital Navy `#1B365D` (`L*=22.5`, primary series) · Cobalt Telemetry Blue `#2B62B8` (`L*=43.2`, `dL=20.7` vs Navy) · Neutral Silver `#94A3B8` (`L*=66.5`, baseline/prior-generation series, `dL=23.3` vs Cobalt, `dL=44.0` vs Navy) · BeiDou Gold graphic fill `#E5A024` (`L*=70.8`, strictly reserved for graphic bars, donut slice, milestone badges, and accent rules — paired light-ground text always uses Deep Space Ink `#0F1E36` or Deep Orbital Navy `#1B365D`, never muddied dark-yellow body text).

### AI Image Strategy (Reference)
- **Image Rendering**: none (all 8 existing project images reused cleanly without AI regeneration).

## IV. Typography System (Reference)

- **Title stack**: 'Space Grotesk', 'Noto Sans SC'
- **Body stack**: 'Inter', 'Noto Sans SC'
- **Telemetry / Data stack**: 'IBM Plex Mono', 'Noto Sans SC'

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 44 |
| Subtitle | 26 |
| Annotation | 15 |
| Display | 64 |
| Data | 40 |

## V. Layout Principles

- **Layout (binding)**: Group columns, lists, and evidence via open editorial whitespace, shared baselines, hairline rules, oversized numerals, tonal zones, or sculptural photo apertures; avoid defaulting to tinted rectangles with thin top or left colored accent stripes.

### Spatial Hierarchy (Reference)
- Reserve dark orbital ground (`#091426`) for cinematic full-bleed spreads, spatial diagrams, and emotional peaks; pivot to light technical blueprint paper (`#F6F8FB`) for analytical timelines, comparative schematics, native charts, and tables.
- Omit report-style running footers/page numbers on full-bleed cover, act dividers, and closing spreads (`video-design.md` §2); keep quiet uppercase orbital coordinates or concise source attributions only where they genuinely orient or attribute evidence.
- Align peer items along shared horizontal or vertical hairlines; separate numeral and CJK unit via `<tspan>` sizing so telemetry figures command across-the-room legibility.

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/satellite | Navigation satellite & orbital node |
| tabler-outline/radar-2 | Signal tracking & positioning |
| tabler-outline/rocket | Launch vehicle & constellation deployment |
| tabler-outline/compass | Navigation & autonomy direction |
| tabler-outline/truck | Transportation & logistics |
| tabler-outline/ship | Maritime vessels & ocean navigation |
| tabler-outline/tractor | Agriculture, forestry & fisheries |
| tabler-outline/droplets | Hydrological monitoring |
| tabler-outline/cloud-storm | Meteorological observation |
| tabler-outline/broadcast | Telecom timing & signal broadcast |
| tabler-outline/bolt | Power grid dispatch synchronization |
| tabler-outline/shield-check | Disaster relief & public safety |
| tabler-outline/sos | International search and rescue distress beacon |
| tabler-outline/message-2 | Two-way short-message communication |
| tabler-outline/globe | Global coverage & open compatibility |
| tabler-outline/clock | Nanosecond atomic timing |
| tabler-outline/target | High-precision positioning & PPP |
| tabler-outline/chart-bar | Industry scale & economic output |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 09 | chart | chart/grouped_bar_chart | Global average vs worst-site horizontal & vertical positioning accuracy (BDS-OS-PS-3.0, 95%) |
| Slide 11 | table | table/record_table | Seven BDS-3 global and China-regional service tiers overview matrix |
| Slide 11 | chart | chart/horizontal_bar_chart | Horizontal positioning precision leap from open RNSS (9.0 m) to BDS PPP (0.3 m) and BDS+GPS PPP (0.2 m) |
| Slide 13 | chart | chart/donut_chart | 2024 China satellite navigation industry output split (core 1,699 vs related 4,059 billion RMB) |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_beidou_orbit.jpg | Three BeiDou navigation satellites arcing above illuminated Earth limb against deep space | adaptive | user | Existing |
| scene_autonomy_orbit.jpg | Single BeiDou satellite with golden solar arrays poised over sunlit Earth horizon | adaptive | user | Existing |
| divider_launch_ascent.jpg | Night long-exposure golden rocket launch arc rising above Xichang mountain valley | adaptive | user | Existing |
| divider_signal_beam.jpg | Luminous orbital node radiating concentric blue and gold carrier beams toward Earth | adaptive | user | Existing |
| scene_maritime_rescue.jpg | Lone warmly lit fishing trawler crossing vast deep-blue twilight sea beneath starry sky | adaptive | user | Existing |
| scene_beidou_applications.jpg | Twilight aerial vista of port cranes, glowing highway interchanges, and patterned farmland | adaptive | user | Existing |
| closing_2035_spacetime.jpg | Orbital sunrise breaking across Earth horizon with faint sweeping satellite trails | adaptive | user | Existing |
| world_beidou_dark.png | Unlabeled Robinson world landmass basemap with fine graticule and coastlines | no-crop | user | Existing |

## IX. Content Outline

### Part 1: 缘起与三步跨越

#### Slide 01 - 北斗：从一颗星到全球组网

- **Audience move**: Draw the viewer from ancient stargazing into China's completed global orbital navigation network.
- **Relationships**: order (2000 first test satellite → 2020 30-satellite global constellation across 26 years).
- **Rhythm**: anchor
- **Composition**: Full-bleed dark-space `cover_beidou_orbit.jpg` with broad left-edge translucent scrim protecting the pitch-dark quiet half; monumental unboxed Chinese title stacked on left with one surgical BeiDou Gold hairline rule above, paired with compact orbital telemetry coordinates (`21,528–35,786 km · 2000–2020 · 30 颗组网星`) anchored quietly below. No boxes, no running chrome.
- **Cover impact**: Full-bleed luminous orbital trio curving into pitch-black negative space paired with monumental unboxed display typography.
- **Title**: 北斗：从一颗星到全球组网
- **Core message**: 二十六年三步跨越，中国自主建成的现代北斗时空之网正式服务全球。
- **Content**: 主标题《北斗：从一颗星到全球组网》；副标：中国自主建设运行的全球卫星导航系统；关键时空锚点：轨道高度 21,528–35,786 km、1994 立项—2000 首星—2020 全球组网（30 颗标称组网星）。Fact IDs: F001, F002, F008, F009, F031.
- **Motion suggestion**: Title settles immediately; telemetry baseline & gold hairline reveal in sync with opening narration cues (`01_cover.srt`).

#### Slide 02 - 为什么自主建设北斗

- **Audience move**: Establish the strategic purpose and four enduring construction principles behind China's independent GNSS.
- **Relationships**: membership (four equal construction principles — 自主, 开放, 兼容, 渐进 — unified under one national strategic mission).
- **Rhythm**: dense
- **Composition**: Dark orbital ground (`#091426`) adopting recalled study `studio:96` (`curved-edge-icons`): left convex circular orbital aperture clips `scene_autonomy_orbit.jpg` with the golden-winged satellite centered above Earth's horizon; on the open right expanse, a concise mission thesis crowns four unboxed horizontal principle rows (`自主 · 开放 · 兼容 · 渐进`) whose monochrome `tabler-outline` icons trace the aperture's sweeping arc, with `自主` distinguished in surgical BeiDou Gold and peers in crisp Orbital Blue / Lunar Silver hairlines.
- **Title**: 着眼国家安全与经济社会发展的自主之网
- **Core message**: 北斗遵循“自主、开放、兼容、渐进”八字原则，以独立服务全球能力为根本。
- **Content**: 官方定位：中国着眼于国家安全和经济社会发展需要，自主建设运行的全球卫星导航系统，提供全天候、全天时、高精度定位导航授时服务；八字原则拆解：自主（独立提供全球导航服务的根本）、开放（面向全球开放共享）、兼容（与其他导航系统兼容互操作）、渐进（稳健分步推进）。Fact IDs: F001, F026.
- **Motion suggestion**: Orbital photo aperture opens first, followed by mission thesis and sequential reveal of the four principles aligned to `02_why_autonomy.srt`.

#### Slide 03 - 第一幕：二十年三步跨越

- **Audience move**: Pivot into Act 1 by framing the pragmatic three-step engineering roadmap from China to Asia-Pacific to the globe.
- **Relationships**: order (2000 北斗一号中国 → 2012 北斗二号亚太 → 2020 北斗三号全球).
- **Rhythm**: breathing
- **Composition**: Full-bleed `divider_launch_ascent.jpg` letting the sweeping golden Xichang launch trajectory own the right half while a gentle left-side scrim opens quiet deep-twilight space for oversized monospace `ACT 01`, monumental Chinese act title, and an unboxed three-stop horizontal progression (`2000 中国 · 2012 亚太 · 2020 全球`) joined by thin directional ticks. Headerless, no footer chrome.
- **Title**: 第一幕 · “三步走”发展战略
- **Core message**: 2000 解决有无、2012 覆盖亚太、2020 全球组网，三步工程节点清晰务实。
- **Content**: 幕标 `ACT 01`；核心三节点：2000 年底北斗一号服务中国、2012 年底北斗二号服务亚太、2020 年北斗三号服务全球。Fact IDs: F002.
- **Motion suggestion**: Full-bleed ascent establishes immediately; `ACT 01` title and the three chronological stops reveal sequentially on narration cues (`03_act1_three_steps_divider.srt`).

#### Slide 04 - 三步走工程时间轴

- **Audience move**: Ground the three-step strategy in exact historical launch dates, constellation growth, and record deployment speed.
- **Relationships**: order (three chronological engineering generations: 1994–2003 BDS-1 → 2004–2012 BDS-2 → 2009–2020 BDS-3).
- **Rhythm**: dense
- **Composition**: Light technical blueprint paper (`#F6F8FB`) reset for crisp historical clarity. A bold horizontal solid-mass chevron progression spine (`homePlate` + `chevron` native presets in tonal progression: Neutral Silver `#94A3B8` → Cobalt Blue `#2B62B8` → Deep Navy `#1B365D` with surgical BeiDou Gold `#E5A024` milestone pip) organizes three completely unboxed vertical editorial columns separated solely by subtle hairlines, each headed by oversized monospace years and exact calendar dates. Anchored along the bottom edge by a full-bleed dark-navy verdict band (`#091426`) spotlighting `2.5 年 · 18 箭 30 星` in luminous BeiDou Gold.
- **Title**: 二十六年工程节点与高密度组网速度
- **Core message**: 从 2000 年首星升空到 2020 年提前半年全球收官，北斗三号创下 18 箭 30 星世界组网纪录。
- **Content**: 北斗一号（1994 立项；2000-10-31 西昌首星升空、年底 2 颗 GEO 建成；2003-05-25 第 3 颗星增强，成继美俄后第 3 个自建国家）；北斗二号（2004 启动；2012-12-27 正式提供亚太区域服务，在轨 14 颗卫星 + 32 个地面站）；北斗三号（2009 启动；2020-06-23 09:43 第 55 颗收官星提前半年完成部署；2020-07-31 正式开通）；底栏纪录：两年半 18 箭 30 星。Fact IDs: F002, F003, F004, F005, F006, F007, F019, F027, F031, F034, F035.
- **Motion suggestion**: Sequential left-to-right reveal of BDS-1, BDS-2, BDS-3 timeline phases followed by the `18 箭 30 星` record band aligned to `04_three_step_timeline.srt`.

#### Slide 05 - 技术跃迁：从有源定位到无源与星间链路

- **Audience move**: Reveal the decisive architectural breakthrough beneath satellite count — active query vs passive reception plus inter-satellite links.
- **Relationships**: order + contrast (BDS-1 active two-way query vs BDS-2 passive one-way reception vs BDS-3 dual-mode inheritance + inter-satellite link autonomy).
- **Rhythm**: dense
- **Composition**: Light blueprint paper (`#F6F8FB`) structured as a three-column aerospace systems schematic divided solely by full-height vertical hairlines (`#CBD5E1`). Top half of each column renders a bold solid-mass signal-flow diagram built with native Office presets (`leftRightArrow`, `downArrow`, `rightArrow`, `satellite` icons) comparing radio-link topology in crisp tonal hierarchy (Neutral Slate `#64748B` for BDS-1 active loop + surgical Gold tag for `双向短报文独创基因`; Cobalt Blue `#2B62B8` for BDS-2 passive downlink; Deep Navy `#1B365D` + Gold `#E5A024` inter-satellite bridge for BDS-3). Bottom half pairs unboxed concise capability/breakthrough lines aligned on shared horizontal baselines.
- **Title**: 技术主线：有源向无源跃迁与星间链路破局
- **Core message**: 从依赖转发器的有源问答，到突破容量瓶颈的无源接收，再到星间链路免全球布站，北斗保留并放大了通导一体化基因。
- **Content**: 北斗一号有源定位（用户发射信号→卫星转发→地面中心站解算回传；有时延、容量受限、难满足高动态；独创双向短报文通信与导航一体化基因）；北斗二号兼容有源+新增无源定位（用户仅单向接收信号即可自主解算；突破容量与高动态瓶颈；14 星 = 5 GEO + 5 IGSO + 4 MEO）；北斗三号双体制继承+星间链路（卫星太空直接测距通信，破解全球组网必须全球布站难题）。Fact IDs: F032, F033, F034, F035.
- **Motion suggestion**: Three technical architecture columns reveal in narration sequence (`BDS-1` → `BDS-2` → `BDS-3 ISL`) synced with `05_active_to_passive.srt`.

#### Slide 06 - 3+3+24 三种轨道混合星座

- **Audience move**: Make the physical geometry and functional division of BDS-3's unique hybrid constellation immediately visual.
- **Relationships**: membership + contrast (three distinct orbital shells — 3 GEO, 3 IGSO, 24 MEO — forming one 30-satellite hybrid constellation).
- **Rhythm**: dense
- **Composition**: Dramatic return to Deep Space Orbital Navy (`#091426`). Left 58% stages a clean custom native orbital observatory drawing centered on Earth: inner Walker 24/3/1 MEO shell (`21,528 km`, 3 inclined 55° rings, 24 nodes in Orbital Blue `#3B82F6`), outer `35,786 km` shell with inclined 55° IGSO figure-8 ground-track loop in crisp dashed Lunar Silver `#E2ECF7`, and three equatorial GEO anchors (`80°E / 110.5°E / 140°E`) glowing in surgical BeiDou Gold `#F5B73B` — three rigorously `L*`-separated tiers with zero green/red. Right 40% stacks three completely unboxed editorial telemetry specifications separated only by fine horizontal hairlines, anchored by monumental monospace `03 GEO`, `03 IGSO`, `24 MEO`.
- **Title**: 3+3+24：独具特色的三种轨道混合星座
- **Core message**: 相比单一中轨星座，北斗更多高轨卫星赋予其更强抗遮挡能力与低纬度性能优势。
- **Content**: 标称空间星座共 30 颗；GEO（3 颗，35,786 km，定点东经 80° / 110.5° / 140°，承担星基增强、精密单点定位与区域短报文）；IGSO（3 颗，35,786 km，倾角 55°，大跨度 8 字轨迹高仰角加密亚太与低纬度，参与国际搜救返向链路）；MEO（24 颗，21,528 km，倾角 55°，Walker 24/3/1 分布构成全球无缝主体，其中 6 颗搭载国际搜救载荷）。Fact IDs: F008, F009, F015, F016, F018, F020.
- **Motion suggestion**: Earth + orbital diagram builds shell-by-shell (GEO → IGSO → MEO) paired with each right-side specification row aligned to `06_hybrid_constellation.srt`.

#### Slide 07 - 一张星座、双层服务全球布局

- **Audience move**: Project the 3+3+24 space architecture onto Earth so viewers immediately distinguish global universal services from China-regional enhancements.
- **Relationships**: overlap + membership (global 3-service layer covering the entire world, overlaid by the 4-service China & surrounding regional enhancement zone `75°E–135°E, 10°N–55°N`).
- **Rhythm**: dense
- **Composition**: Dark orbital ground (`#091426`) with `world_beidou_dark.png` spanning the central projection band at exact `geo_map.py` Robinson coordinates. Native overlays trace a subtle Orbital Blue (`#3B82F6`) global coverage wave, highlight the exact `75°E–135°E, 10°N–55°N` China & surrounding regional polygon in luminous translucent BeiDou Gold (`#F5B73B`), and pin the three equatorial GEO longitudes (`80°E`, `110.5°E`, `140°E`) on the dashed equator. Below a clean hairline rule, two unboxed side-by-side service summaries contrast `全球 3 项基础服务` (Blue cue) against `中国及周边 4 项增强服务` (Gold cue).
- **Title**: 一张星座、双层服务：全球普惠与区域增强
- **Core message**: 24 颗 MEO 面向全球提供三项基础服务，中国及周边叠加高轨星座再增四项精密与通信能力。
- **Content**: 全球三项基础服务（免费无源定位导航授时、全球短报文通信、国际搜救）；中国及周边服务区（东经 75°–135°、北纬 10°–55°）额外四项增强服务（星基增强、地基增强、精密单点定位、大容量区域短报文）；3 颗赤道定点 GEO（80°E / 110.5°E / 140°E）。Fact IDs: F009, F017, F029, F036.
- **Motion suggestion**: World map and global band appear first, followed by global service list, then regional gold service footprint + GEO pins and regional enhancement list aligned to `07_global_vs_regional_map.srt`.

### Part 2: 实测能力、独门绝技与未来图景

#### Slide 08 - 第二幕：实测性能与独门绝技

- **Audience move**: Shift the narrative from constellation engineering to verified service performance and BeiDou's signature capabilities.
- **Relationships**: none (act pivot introducing performance metrics and signature services).
- **Rhythm**: breathing
- **Composition**: Full-bleed `divider_signal_beam.jpg` letting concentric luminous cyan-blue and gold carrier waves sweep across Earth's curved limb on the right while quiet pitch-dark space on the left anchors oversized monospace `ACT 02`, monumental title `实测性能与独门绝技`, and one concise bridge line citing `《北斗卫星导航系统公开服务性能规范（3.0版）》` and whitepaper benchmarks. Headerless, no footer chrome.
- **Title**: 第二幕 · 实测性能与独门绝技
- **Core message**: 用官方公开服务性能规范与白皮书实测数据，近距离检阅北斗三号硬核实力。
- **Content**: 幕标 `ACT 02`；检阅依据：《北斗卫星导航系统公开服务性能规范（3.0版）》与《新时代的中国北斗》白皮书。Fact IDs: F010, F014, F015.
- **Motion suggestion**: Act title and source bridge fade cleanly in pace with `08_act2_capability_divider.srt`.

#### Slide 09 - 公开服务核心性能指标（BDS-OS-PS-3.0）

- **Audience move**: Prove BDS-3's global PNT accuracy, velocity, timing, availability, and permanently free open-frequency access with authoritative numbers.
- **Relationships**: contrast (global average vs worst-site horizontal & vertical positioning accuracy; free passive PNT vs registered short-message access).
- **Rhythm**: dense
- **Composition**: Crisp Light Blueprint Paper (`#F6F8FB`) data-journalism spread. Upper band aligns four unboxed monumental telemetry KPIs on a single shared baseline separated solely by thin vertical hairlines (`≤ 2 m` 空间信号精度 SISRE · `≤ 0.2 m/s` 全球测速 · `≤ 20 ns` 全球授时 · `≥ 99%` 定位可用性 / 最差 ≥ 90%) in Deep Space Ink `#0F1E36` with a single surgical Gold accent tick above the SISRE lead metric. Lower left (62%) embeds a PowerPoint-native `grouped_bar_chart` comparing 全球平均 (`9 m` / `10 m` in Deep Orbital Navy `#1B365D`) vs 最差位置 (`15 m` / `22 m` in Neutral Silver `#94A3B8`). Lower right (34%) sits beside a vertical hairline detailing the 5 open frequencies (`B1C / B2a / B2b / B1I / B3I`) and free PNT policy.
- **Title**: 公开服务核心性能：95% 置信度实测标准
- **Core message**: 五大公开频点面向全球永久免费，核心空间信号、测速、授时与可用性指标全面对标国际一流。
- **Content**: 95% 置信度口径（BDS-OS-PS-3.0）：空间信号精度 SISRE ≤ 2 米；全球平均测速精度 ≤ 0.2 米/秒；全球平均授时精度 ≤ 20 纳秒；定位可用性全球平均 ≥ 99%、最差位置 ≥ 90%；定位精度对比：全球平均水平 ≤ 9 米 / 垂直 ≤ 10 米，最差位置水平 ≤ 15 米 / 垂直 ≤ 22 米；五个公开频点（B1C、B2a、B2b、B1I、B3I）免费提供无源 PNT，双向短报文需通过运营商注册申请。Fact IDs: F010, F011, F012, F013, F025, F028, F029.
- **Native-ready**: bds3-accuracy-chart=yes
- **Motion suggestion**: Top four KPI strip reveals first, followed by native positioning accuracy chart and open-frequency/free-policy column synced with `09_public_service_performance.srt`.

#### Slide 10 - 独门绝技：双向短报文与国际搜救返向链路

- **Audience move**: Turn technical metrics into human resonance — proving how BeiDou lets people in signal-free oceans, deserts, and disaster zones both locate themselves and receive confirmation that rescue is on the way.
- **Relationships**: contrast + link (regional 14,000-bit vs global 560-bit short message capacity; distress alert reception via 6 MEO payloads linked to 24 MEO + 3 IGSO inter-satellite return-link confirmation).
- **Rhythm**: dense
- **Composition**: Emotional return to Deep Space Orbital Navy (`#091426`). Left 36% bleeds `scene_maritime_rescue.jpg` full height (warm-lit lone trawler on dark ocean) with a wide soft right-edge scrim into `#091426` and subtle luminous dashed telemetry beam rising from the vessel into the starry sky. Right 60% uses two completely unboxed horizontal editorial bands separated by one crisp hairline: Top band contrasts Regional Short Message (`14,000 bit / 1,000 汉字` in BeiDou Gold `#F5B73B` with `≥ 95%` / `≤ 2 s` / `1 次/30 s`) against Global Short Message (`560 bit / 40 汉字` in Orbital Blue `#3B82F6`) via proportional length bars; Bottom band maps the International SAR closed loop with a solid native `rightArrow` preset bridging `6 颗 MEO 接收报警（≤ 5 km）` to `24 MEO + 3 IGSO 星间链路返向确认`.
- **Title**: 既知我在哪，更能告诉别人我在哪
- **Core message**: 双向短报文与国际搜救返向链路确认，使北斗成为无网极限环境下的生命通道。
- **Content**: 区域短报文 RSMC（中国及周边）：单次最大 ≤ 14,000 比特（约 1,000 汉字，同一指标两种口径），成功率 ≥ 95%，平均时延 ≤ 2 秒，平均频度 1 次/30 秒；全球短报文：单次最大 560 比特（约 40 汉字）；国际搜救 SAR：均匀分布 3 轨道面的 6 颗 MEO 载荷接收遇险报警，定位精度 ≤ 5 千米，24 颗 MEO + 3 颗 IGSO 经星间链路回传返向确认。Fact IDs: F014, F015, F018, F033.
- **Motion suggestion**: Maritime photograph opens the emotional frame, then Regional RSMC & Global GSMC metrics reveal, followed by the SAR distress-to-return-link flow aligned to `10_short_message_and_sar.srt`.

#### Slide 11 - 七大服务矩阵与精密单点定位跃升

- **Audience move**: Synthesize the complete spectrum from mass-market meter-level navigation to decimeter-level industrial precision in one verifiable reference spread.
- **Relationships**: membership + contrast (seven BDS-3 services across Global vs Regional coverage; 30× horizontal precision jump from 9.0 m open RNSS to 0.3 m BDS PPP and 0.2 m BDS+GPS PPP).
- **Rhythm**: dense
- **Composition**: Crisp Light Blueprint Paper (`#F6F8FB`). Left 62% renders a clean, spacious PowerPoint-native `record_table` summarizing all 7 BDS-3 services (service name, coverage tier, core capability/accuracy, access) with Deep Orbital Navy `#1B365D` header, whisper-light `#EBF0F7` alternating bands, and subtle spotlight emphasis on the `精密单点定位 PPP-B2b` row. Right 34%, separated by a full-height vertical hairline, stages a PowerPoint-native `horizontal_bar_chart` exposing the dramatic 30× precision leap (`9.0 m` Silver → `0.3 m` Cobalt Blue → `0.2 m` Deep Navy) crowned by a clean Gold numeral marker (`0.3 m / 0.2 m` · `收敛 ≤ 30 min`, ink text `#0F1E36`).
- **Title**: 从大众米级到行业分米级：七项服务完整光谱
- **Core message**: 3 颗 GEO 播发的 PPP-B2b 信号将中国及周边水平精度从 9 米跃升至 0.3 米（联合 GPS 达 0.2 米）。
- **Content**: 七大服务矩阵：全球 3 项（无源 PNT 水平 ≤ 9 m / 免费、全球短报文 560 bit / 注册、国际搜救 ≤ 5 km + 返向链路）；中国及周边 4 项（星基增强 SBAS、地基增强、区域短报文 14,000 bit / 注册、精密单点定位 PPP-B2b）；PPP 跃升指标（95%）：单北斗水平 ≤ 0.3 m / 垂直 ≤ 0.6 m，BDS+GPS 联合水平 ≤ 0.2 m / 垂直 ≤ 0.4 m，收敛时间 ≤ 30 分钟。Fact IDs: F010, F014, F015, F016, F018, F029, F036.
- **Native-ready**: service-tiers-table=yes; ppp-accuracy-chart=yes
- **Motion suggestion**: Service matrix table appears first, followed by the PPP decimeter precision-leap chart and convergence annotation aligned to `11_service_tiers_matrix.srt`.

#### Slide 12 - 八大重点领域润物无声

- **Audience move**: Connect orbital infrastructure directly to daily life across China's eight core economic and public-safety sectors.
- **Relationships**: membership (eight official application domains grouped into four thematic pairs matching narration flow).
- **Rhythm**: dense
- **Composition**: Light Blueprint Paper (`#F6F8FB`) adopting recalled study `B506` (`horizontal-d-arch`): left sculptural horizontal D-arch aperture clips `scene_beidou_applications.jpg` bleeding to the left edge so glowing port cranes, golden highway interchanges, and green-dark farmland anchor the page organically; right side aligns four completely unboxed editorial domain rows separated only by crisp horizontal hairlines (`#CBD5E1`), numbered in monospace `01`–`04` with paired `tabler-outline` monochrome icons (`truck`/`tractor`, `droplets`/`cloud-storm`, `broadcast`/`bolt`, `shield-check`/`sos`), using Deep Orbital Navy `#1B365D` icons for infrastructure rows and surgical Gold `#E5A024` icon emphasis solely on emergency life-safety row `04`.
- **Title**: 化作地上基础设施：八大重点行业深度融入
- **Core message**: 从车船调度、农机自驾到电网纳秒同步与无网救灾，北斗全面融入国民经济与公共安全一线。
- **Content**: 四组八大领域：01 交通运输 & 农林渔业（车船调度安全监管、农机自动驾驶与远洋渔船归港）；02 水文监测 & 气象测报（偏远流域水位回传、高空探空观测）；03 通信授时 & 电力调度（纳秒级时钟守护骨干网与跨区电网同步）；04 救灾减灾 & 公共安全（断路断电断网下短报文打通生命通道）。Fact IDs: F021.
- **Motion suggestion**: D-arch photograph anchors first, followed by sequential reveal of the four domain pairs (`01` → `04`) aligned to `12_applications_everywhere.srt`.

#### Slide 13 - 2024 产业规模与大众普及

- **Audience move**: Prove that BeiDou's ecosystem has matured from upstream chips into a 575.8-billion-RMB mass-market reality carried in nearly every smartphone.
- **Relationships**: part-to-whole (5,758 亿元 total = 1,699 亿元 core 29.51% + 4,059 亿元 related 70.49%; 2.88 亿 / 2.94 亿 = 98% smartphones supporting BeiDou).
- **Rhythm**: dense
- **Composition**: Crisp Light Blueprint Paper (`#F6F8FB`) data-journalism spread. Top unboxed hero metric strip spans above one crisp horizontal rule: monumental `5,758 亿元` (`+7.39%` YoY) in Deep Space Ink `#0F1E36` paired on the right with `> 4.1 亿台/套` 终端总销量. Lower left (48%) hosts a PowerPoint-native two-tone `donut_chart` splitting 关联产值 `4,059 亿元 (70.49%)` in Deep Orbital Navy `#1B365D` vs 核心产值 `1,699 亿元 (29.51%)` in BeiDou Gold `#E5A024` (`dL=48.3`, zero rainbow hues!). Lower right (46%), separated by a vertical hairline, pairs monumental `98%` (`2.88 亿 / 2.94 亿部` 国内智能手机支持北斗定位) with a solid minimalist horizontal proportion bar (`#1B365D` 98% vs `#CBD5E1` 2%) and concise source citation (`中国卫星导航定位协会《2025中国卫星导航与位置服务产业发展白皮书》`).
- **Title**: 2024 产业全景：5,758 亿元生态与 98% 手机普及
- **Core message**: 关联产值占比超七成、国内 98% 智能手机支持北斗，时空服务已装进每个人的口袋。
- **Content**: 2024 年度产业总产值 5,758 亿元（同比 +7.39%）；核心产值 1,699 亿元（29.51%），关联产值 4,059 亿元（70.49%）；国内具卫星导航定位功能智能手机出货量 2.94 亿部，其中约 2.88 亿部支持北斗（占比 98%）；国内卫星导航定位终端总销量超 4.1 亿台/套。数据出处：中国卫星导航定位协会《2025中国卫星导航与位置服务产业发展白皮书》（2025-05-18 发布）。Fact IDs: F022, F023.
- **Native-ready**: industry-output-donut=yes
- **Motion suggestion**: Total output headline strip opens first, then the core-vs-related donut chart reveals, followed by the 98% smartphone penetration & 4.1-billion terminal block aligned to `13_industry_scale_2024.srt`.

#### Slide 14 - 迈向 2035：国家综合时空体系

- **Audience move**: Close with quiet grandeur by connecting 2000–2020 achievements to China's 2035 vision of a ubiquitous, integrated, intelligent spacetime infrastructure.
- **Relationships**: order (2000 China → 2012 Asia-Pacific → 2020 Global → 2035 Integrated Spacetime System) + membership (three vision qualities: 更加泛在, 更加融合, 更加智能).
- **Rhythm**: anchor
- **Composition**: Full-bleed `closing_2035_spacetime.jpg` letting the luminous orbital sunrise curve gently across the bottom third while deep space above holds monumental unboxed `2035` in luminous BeiDou Gold `#F5B73B`, centered Chinese closing statement `以下一代北斗系统为核心，建设完善国家综合时空体系`, and three open typographic pillars (`更加泛在 · 更加融合 · 更加智能`) separated solely by tiny gold orbital nodes — zero cards, zero borders. Along the quiet dark lower horizon sits a whisper-fine four-stop arc strip (`2000 中国 — 2012 亚太 — 2020 全球 — 2035 综合时空体系`).
- **Title**: 2035 远景：更加泛在、更加融合、更加智能
- **Core message**: 从一颗星到全球组网，再到迈向 2035 的国家综合时空体系，中国的北斗持续服务全球。
- **Content**: 远景目标：2035 年前以下一代北斗系统为核心，建设完善更加泛在、更加融合、更加智能的国家综合时空体系；空间延伸方向：从太空与地表迈向室内、水下与深空的多源融合协同；全片收束脉络：2000 中国 → 2012 亚太 → 2020 全球 → 2035 综合时空体系。Fact IDs: F024, F030, F037.
- **Motion suggestion**: Horizon imagery settles first; `2035` vision title, three qualities (`更加泛在 · 更加融合 · 更加智能`), and final 2000–2035 milestone arc reveal cleanly with `14_vision_2035_closing.srt`.

## X. Speaker Notes Requirements

- **Policy**: preserve verbatim — bind all 14 slides strictly to existing `notes/total.md` and `notes/01_cover.md`..`notes/14_vision_2035_closing.md` matching existing recorded audio (`audio/01_cover.mp3`..`audio/14_vision_2035_closing.mp3`) and word-timed SRT files (`audio/*.srt`).
- **Slide stem mapping (exact)**: `01_cover`, `02_why_autonomy`, `03_act1_three_steps_divider`, `04_three_step_timeline`, `05_active_to_passive`, `06_hybrid_constellation`, `07_global_vs_regional_map`, `08_act2_capability_divider`, `09_public_service_performance`, `10_short_message_and_sar`, `11_service_tiers_matrix`, `12_applications_everywhere`, `13_industry_scale_2024`, `14_vision_2035_closing`.

## Forbidden

- Zero emerald-green or crimson-red colors colliding alongside blue and gold (no RGB four-color rainbow soup) (user)
- Never muddy high-luminance gold accent for small body text on light grounds; keep light-ground small text in dark navy ink (user)
- Do not box ordinary columns or bullet lists in tinted rectangles with thin top or left colored accent stripes (user)
- Zero internal fact provenance IDs (such as F001–F037) on visible slide surfaces (user)
- Do not regenerate AI images or re-synthesize TTS narration audio; reuse existing assets and exact 14 slide stems (user)
- Do not copy old SVGs from previous projects; author every slide freshly from scratch (user)
