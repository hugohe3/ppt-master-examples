<!-- ppt-master-schema: design-spec/v1 -->
# Heatline — Seed Round Pitch - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 339_neon_heatline_pitch_colorv2_20270102 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Design Spec Depth | brief |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | European climate-tech and B2B vertical-SaaS seed investors evaluating a £/€2–3M round |
| Communication Intent | Persuade seed investors that Europe's legislated heat-pump transition is bottlenecked by installer workforce capacity rather than consumer demand, demonstrate Heatline's multi-week crew-and-certification scheduling engine with live-style product evidence, and earn a partner-meeting decision on a €2.5M Seed round |
| Desired Audience Outcome | Investors recognize the 2024–2025 European market inflection and policy divergence, trust the honesty of Heatline's cited market evidence and illustrative pilot metrics, and request a diligence follow-up |
| Core Message / Ask / Action | Europe legislated residential heat-pump demand through 2040, but installer capacity is the binding bottleneck; Heatline is raising €2.5M Seed (Illustrative) to become the capacity-planning operating system for European installation depots |
| Delivery Context | Presenter-led seed partner pitch that will also be forwarded asynchronously as a standalone leave-behind on laptop screens |
| Artifact Afterlife | Forwarded to investment committee and used as diligence reference alongside data room |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Template Application | Apply the installed `investor-pitch` Style workspace (`templates/design_spec.style.investor-pitch.md`) in flat Slide-local mode for argument flow (Why Now → Why Europe → Problem → Solution → Product Evidence → Traction → Business Model → Market Sizing → Competition → Go-To-Market → Team & Risks → The Ask), claim-as-title discipline, strict visual distinction between achieved, contracted, pipeline, and projected figures, bottom-up market arithmetic, honest competitor concessions, and candid diligence risks. Retain full creative freedom over visual composition, typography, and material-derived palette. |
| Template Reuse Scope | style |
| Required Coverage | Cover all external IEA, European Commission/EPBD, EHPA, Nesta, GOV.UK/Ofgem, MCS, IRS, and Jobber evidence with human-readable attributions and zero raw F0xx IDs; visibly mark every Heatline product, traction, pricing, team, and financial metric as Illustrative; present P02 EU 2022–2025 volume as a single-series column chart with point_colors and P08 as a precision native-SVG Bristol South capacity ledger. |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme (Reference)

### Theme Style (Reference)
- **Mode**: narrative
- **Visual style**: custom
- **Visual Style Behavior**: Architectural European industrial precision synthesizing `swiss-minimal` modular grid restraint, `photo-editorial` real-material photographic scale, `data-journalism` evidence-first typography and hairline charts, and `dark-tech` high-contrast dark anchor pivots on the cover, narrative turn, and closing ask. Crisp cool lime-plaster and honed-concrete light grounds alternate intentionally with anodized cast-iron dark pivots; hairlines, tabular monospace codes, and unboxed editorial columns replace rounded card clutter.
- **Visual Style References**: swiss-minimal, photo-editorial, data-journalism, dark-tech

### Color Scheme (Reference)
Derived directly from the four European heat-pump documentary photographs — anodized anthracite chassis, corrugated galvanized steel depot cladding, dark slate pitched roofs, lime-plaster walls, and gleaming burnished hydronic copper pipes. Strictly obeys RYB complementary 2-hue discipline (Cool Industrial Steel-Slate ↔ Warm Burnished Copper over achromatic plaster/charcoal neutrals) with zero third-hue emerald/green mixing and strict vivid-accent separation (vivid copper `#D45B27` stays on graphic marks, bar inflection points, callout rules, and dark grounds, while light-ground text stays crisp cast-iron charcoal `#1A1F25` / slate grey `#525C68` or high-contrast deep kiln rust `#A63E14` where bold copper emphasis sits on light).

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F5F6F7 | Crisp cool-neutral architectural plaster ground (light content slides); dark anchor slides P01, P06, P15 pivot to anodized cast-iron `#14181D` |
| Secondary background | #E9ECEF | Honed concrete surface for subtle table headers, KPI bands, and structural strips (`#1D232B` on dark slides) |
| Primary | #2B4257 | Galvanized steel-slate dominant structural hue (chart baselines, primary bars, headers, booked capacity blocks) |
| Accent | #D45B27 | Vivid burnished hydronic copper (single complementary signal reserved for inflection `point_colors`, graphic markers, alert stripes, and dark-ground highlights `#E8723E`; high-contrast `#A63E14` if used for bold figures on light) |
| Secondary accent | #5B7388 | Brushed zinc-slate tonal companion sharing exact primary steel hue for multi-tier charts and subtle hierarchy (`#A9B4BF` for receding historical bars) |
| Body text | #1A1F25 | Cast-iron charcoal primary ink on light grounds (15.4:1 contrast; `#F5F6F7` on dark grounds) |
| Secondary text | #525C68 | Weathered slate grey captions, axes, and citations on light grounds (6.3:1 contrast; `#A8B3BF` on dark grounds) |
| Divider | #CFD5DC | Clean architectural hairline rules and subtle gridlines (`#2E3742` on dark grounds) |

### AI Image Strategy (Reference)
- **Image Rendering**: corporate-photo (applied strictly to supplied documentary photography framing and restraint; zero AI images generated under `Image Usage: provided`)

## IV. Typography System (Reference)

Curated OFL-1.1 faces auto-embedded as EOT v2.1 subsets; all multi-word font names single-quoted in SVG attributes.

- **Title stack**: `'Space Grotesk', 'Inter'`
- **Body stack**: `'Inter'`
- **Data stack**: `'IBM Plex Mono'`

| Purpose | Anchor Size (px) |
| --- | ---: |
| Display | 56 |
| Title | 30 |
| Subtitle | 18 |
| Body | 18 |
| Data | 16 |
| Annotation | 13 |

## V. Layout Principles (Reference)

- Fix a consistent top editorial claim-title zone (`x=64`, `y=48..108`) across light content slides so forwarded readers scan the argument linearly without a presenter; reserve headerless edge-bleed framing for P01 Cover, P06 Turn, and P15 Closing Ask.
- Maintain a disciplined 12-column architectural grid (`margin_x=64`, `gutter=20`) with hairline dividers (`#CFD5DC`) and open concrete/plaster negative space instead of wrapping every text block in rounded bordered cards.
- Preserve intact aspect ratios and clear subject focus on all documentary photographs; adopt recalled studies (`B524`, `C022`, `C018`, `C063`) via `svg_slide.py` `s.study()` where architectural geometry amplifies the argument.
- Keep `ILLUSTRATIVE` badges and human-readable source citations visibly placed at consistent quiet footer positions (`y=684..696`), never crowding primary data or visuals.

## VI. Icon Usage Specification (Reference)

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/flame | Thermal heating / gas boiler displacement |
| tabler-outline/thermometer | Heat-loss survey and hydronic sizing |
| tabler-outline/calendar-cog | Multi-week capacity planning engine |
| tabler-outline/clock | Crew utilization hours and lead time |
| tabler-outline/users-group | Installer crews and European workforce |
| tabler-outline/users-plus | Hiring, reskilling, and apprentice pairing |
| tabler-outline/truck | Depot vans and field dispatch operations |
| tabler-outline/settings-bolt | Commissioning and technical engineering |
| tabler-outline/shield | Policy mandates, MCS certification, and risk controls |
| tabler-outline/alert-circle | Bottleneck constraint flag and operational risk |
| tabler-outline/check | Verified milestone, grant redemption, or certified status |
| tabler-outline/building-cog | Installation depots and OEM/wholesaler partners |
| tabler-outline/map-2 | Regional UK and DACH expansion footprint |
| tabler-outline/target-arrow | 18-month Series A milestones and Seed Ask |
| tabler-outline/coins | Subsidies, SaaS pricing, and unit economics |
| tabler-outline/clipboard | Site survey checklists and grant filing |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| Slide 02 | chart | chart/column_chart | Single-series EU 2022–2025 heat pump installation volume (M units) with `point_colors` highlighting 2025 inflection |
| Slide 03 | table | table/comparison_matrix | Geographic policy split across EU EPBD, UK Boiler Upgrade Scheme, and US Section 25C |
| Slide 05 | chart | chart/column_chart | UK qualified heat pump engineers needed (3,000 → 27,000 → 62,000, `thousands: true`) |
| Slide 05 | chart | chart/horizontal_bar_chart | European industry workforce today vs 2030 EHPA minimum and EC installer need (`thousands: true`) |
| Slide 09 | chart | chart/line_chart | Monthly completed installs across pilot depots separating achieved pilot actuals from contracted rollout (`Illustrative`, `thousands: true`) |
| Slide 10 | table | table/record_table | Heatline per-depot capacity pricing tiers vs published Jobber field-service list price benchmark |
| Slide 11 | chart | chart/horizontal_bar_chart | Bottom-up European market sizing from UK/DACH beachhead SOM to EU+UK SAM and 2030 TAM (`Illustrative`) |
| Slide 12 | table | table/comparison_matrix | Honest capability and pricing comparison across Spreadsheets, Generic FSM, Enterprise FSM, and Heatline |
| Slide 15 | chart | chart/donut_chart | €2.5M Seed round capital allocation across Engineering, UK/DACH GTM, and Onboarding Ops (`Illustrative`) |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_heatpump_dawn.jpg | Anthracite residential heat pump chassis and burnished copper pipework against sunlit brick wall at dawn | adaptive | user | Existing |
| problem_installer_yard.jpg | European installer depot yard with corrugated steel cladding, stacked heat-pump pallets, copper coils, and parked white service vans | adaptive | user | Existing |
| solution_site_survey.jpg | Field engineer in dark workwear calibrating a brass and copper hydronic manifold beside a domestic hot-water cylinder | adaptive | user | Existing |
| gtm_regional_crews.jpg | Aerial view of Northern European terraced brick neighborhoods with pitched charcoal slate roofs | adaptive | user | Existing |

## IX. Content Outline

### Part 1: Market Inflection & Legislated Demand

#### Slide 01 - Heatline Seed Round Cover

- **Audience move**: Anchor immediate category clarity and industrial seriousness — real European field hardware at dawn, not abstract climate SaaS vapor.
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: Full-bleed `cover_heatpump_dawn.jpg` with the sunlit anthracite heat pump and horizontal copper pipe runs anchoring bottom-right while a restrained left-edge dark scrim (`#14181D`, max 0.78 opacity) carves a clean architectural slab over the shadowed brick wall for monumental `'Space Grotesk'` display type and a razor-thin burnished copper datum rule.
- **Composition**: Headerless full-bleed photographic cover on `#14181D` cast-iron ground; left shadow third carries stacked brand wordmark, crisp thesis claim, and Seed Round metadata bar; right two-thirds leave the heat pump and glowing copper runs unobstructed.
- **Title**: HEATLINE
- **Core message**: Capacity-planning software for Europe's residential heat-pump bottleneck.
- **Content**: Brand: Heatline. Tagline: Capacity-planning & reskilling software for European residential heat-pump installers. Round: Seed Round · €2.5M (Illustrative). Date/context: Europe & UK · Confidential Investor Deck. Data class: scenario (round figure).
- **Motion suggestion**: Subtle entrance of headline stack and copper datum rule (`horizon-bar`) which Morph-carries into P02's top structural rule.

#### Slide 02 - Why Now: Europe's 2025 Inflection After the 2024 Trough

- **Audience move**: Establish honest market credibility by putting both the brutal 2024 downturn and the 2025 European rebound on the same screen.
- **Relationships**: 2022–2025 EU annual volume sequence (`order`) contrasted against global/US divergence (`contrast`).
- **Rhythm**: dense
- **Composition**: Data-journalism 62/35 asymmetric split on `#F5F6F7` plaster ground: left hosts the single-series native Excel `column_chart` (`eu-installations`, 2022–2025) where muted steel grays carry 2022–2024 and burnished copper `#D45B27` isolates the 2025 `+11%` inflection; right column stacks three hairline-ruled factual callouts explaining the 2024/2025 regional reversal and 2035 headroom.
- **Title**: Europe's heat-pump market fell 21% in 2024, then turned +11% in 2025 to outsell gas boilers
- **Core message**: The European inflection is underway with massive secular headroom—heat pumps still meet <15% of global building heat demand and European stock is projected to nearly double by 2035.
- **Content**: EU installations (preliminary 13 Member States): 2.80M (2022), 2.70M (2023), 2.11M (2024), 2.34M (2025) (Fact IDs: F021). 2024 trough: Europe down 21% (largest drop on record; Germany nearly -50%, France -25%), global -1%, while US rose +15% outselling gas furnaces by 30% (Fact IDs: F001, F002, F003, F004). 2025 turn: Europe +11% (first growth since 2022, Germany H1 +55%, first year outselling gas boilers in Europe) even as global dipped ~2% (Fact IDs: F005, F006, F007, F008). Headroom: <15% of global building heating demand; Europe >20% of global capacity, stock nearly doubles by 2035 on current policies; EU building gas demand already fell 12% from 2019–2024 (Fact IDs: F009, F010, F011, F019). Sources: IEA Global Energy Review 2025 & 2026, IEA Heat Pump Monitor 2026, European Commission.
- **Native-ready**: eu-installations=yes
- **Motion suggestion**: Top copper datum rule Morphs from P01; chart frame and right evidence ledger step in cleanly.

#### Slide 03 - Why Europe: Legislated Demand Floor vs US Credit Sunset

- **Audience move**: Convince investors that Heatline's European-first geographic focus is dictated by binding 2025–2040 law rather than founder convenience.
- **Relationships**: Three regulatory regimes (`EU EPBD`, `UK BUS`, `US §25C`) compared across incentive status, legal mandate, and market impact (`contrast`).
- **Rhythm**: dense
- **Composition**: Editorial data spread on `#F5F6F7`: top-right architectural KPI band anchors verified UK Boiler Upgrade Scheme execution (`£661.3M` paid, `93,364` vouchers redeemed of `151,136` applications, `250,000+` MCS milestone); below spans a crisp full-width native Excel `comparison_matrix` (`policy-split-table`) contrasting EU, UK, and US policy trajectories with subtle slate header and copper emphasis on Europe's legislated floor.
- **Title**: Policy now forces European demand through 2040 while US retail tax credits ended
- **Core message**: Europe removed subsidies for fossil-fuel boilers and funded direct grants, creating a durable regulatory demand floor where software must win.
- **Content**: EU EPBD Art. 17(15) discontinued financial incentives for new stand-alone fossil boilers from 1 Jan 2025; national renovation plans must target full fossil boiler phase-out by 2040 (Fact IDs: F013, F014). UK Boiler Upgrade Scheme pays £7,500 for ASHP/GSHP (£5,000 biomass) plus £1,500 off-gas-grid bonus through Mar 2027; to 31 Jul 2026: 151,136 applications, 101,029 issued, 93,364 redeemed, £661.3M paid; UK surpassed 250,000 MCS-certified installations in Feb 2026 after a record 2025 (+34% YoY, 43% BUS-funded) (Fact IDs: F015, F016, F017, F034). US Section 25C home improvement credit is disallowed for property placed in service after 31 Dec 2025 even though >20% of US homes already heat primarily with heat pumps (Fact IDs: F012, F018). Sources: European Commission, GOV.UK, Ofgem, MCS, IRS, IEA.
- **Native-ready**: policy-split-table=yes

### Part 2: The Installer Capacity Bottleneck

#### Slide 04 - The Problem: Busy Depots Are Bottlenecked by People, Not Hardware

- **Audience move**: Shift the investor's mental model from "climate demand risk" to "depot workforce and scheduling paralysis" grounded in real installer yard photography and honest survey nuance.
- **Relationships**: Three root operational constraints (`certified labor`, `reskilling drag`, `multi-week sequencing`) converging on stacked depot hardware (`membership`).
- **Rhythm**: dense
- **Composition**: Adopted recalled study `B524` (`screen-layers`) rendered via `svg_slide.py`: right layered architectural plinth frames `problem_installer_yard.jpg` unclipped (stacked grey units, copper coils, parked vans); left stack presents three numbered diagnostic findings with `tabler-outline` icons and a transparent footnote preserving Nesta's honest n=345 caveat (41% overall demand vs 41% staffing barrier among 6+-staff firms).
- **Title**: Installer capacity—not homeowner demand—bottlenecks firms that already have work
- **Core message**: For multi-crew depots (6+ staff) with full order books, finding and scheduling certified engineers is the binding ceiling on revenue.
- **Content**: European Commission estimates 750,000 additional installers needed and ≥50% of existing heating engineers must be reskilled for heat pumps (Fact IDs: F020). Nesta UK installer survey (n=345, Oct–Nov 2023): 30% overall named finding suitable staff as biggest barrier, rising to 41% among firms with 6+ staff, and 81% of 6+ staff firms expect to hire within 12 months; honestly note that across all respondents (including solo traders), lack of customer demand was cited by 41%—making busy multi-crew depots our exact buyer segment (Fact IDs: F030, F031). EHPA confirms skilled installer/planner shortage is a primary deployment bottleneck (Fact IDs: F032). Sources: European Commission, Nesta, EHPA.

#### Slide 05 - Problem Quantified: A 4× to 20× European Skilled Workforce Deficit

- **Audience move**: Prove with unassailable public numbers that hiring alone cannot close the gap—depots must extract far higher throughput from every certified lead and reskilling apprentice.
- **Relationships**: UK engineer trajectory (`order`: 2022 → 2028 → 2035) paired with European FTE deficit (`contrast`: current vs 2030/EC target).
- **Rhythm**: dense
- **Composition**: Twin-chart data-journalism spread on `#F5F6F7`: left half holds native Excel `column_chart` (`uk-engineer-gap`, `thousands: true`, 3,000 → 27,000 → 62,000 engineers) with `point_colors` spotlighting the 2035 requirement in burnished copper; right half holds native Excel `horizontal_bar_chart` (`eu-workforce-gap`, `thousands: true`, 117,000 current EU industry staff [~37% manufacturing] vs 500,000 EHPA 2030 FTE minimum and 750,000 EC additional need); bottom hairline strip cites global 800,000 workforce (+30% / +60% / +140% by 2035) and EHPA 7M annual unit target.
- **Title**: Europe needs 4–20× more qualified engineers than the trade can train on current schedules
- **Core message**: Because the UK must train 5,000–7,000 installers per year and Europe must scale from ~117k total staff to 500k+ FTEs, every qualified crew hour is a scarce asset.
- **Content**: UK baseline ~3,000 heat-pump engineers (Nesta, Jul 2022) vs ≥27,000 needed by 2028 and ~62,000 by 2035, requiring 5,000–7,000 trained annually 2025–2035 (Fact IDs: F027, F028, F029). Europe: ~117,000 total industry workers (~37% in manufacturing across 170+ plants, €14.5B turnover, Jan 2023) vs 500,000 minimum skilled FTEs needed by 2030 to reach 7M annual installs (up from ~2M in 2021) and EC estimate of 750,000 additional installers (Fact IDs: F020, F022, F023, F024). Global baseline: ~800,000 workers projected +30% (CPS), +60% (STEPS), or +140% (NZE) by 2035 (Fact IDs: F025, F026). Sources: Nesta, EHPA, European Commission, IEA.
- **Native-ready**: uk-engineer-gap=yes, eu-workforce-gap=yes

### Part 3: The Heatline Engine & Product Evidence

#### Slide 06 - The Turn: From Day-Of Van Dispatch to Multi-Month Capacity Planning

- **Audience move**: Deliver an unmistakable narrative breath and category reframe before entering the product slides—separating Heatline from generic plumbing dispatch apps.
- **Relationships**: Yard backlog (`problem_installer_yard.jpg`) contrasted against precision hydronic installation (`solution_site_survey.jpg`) (`contrast`).
- **Rhythm**: breathing
- **Composition**: Dark cast-iron pivot (`#14181D`) adopting recalled study `C022` (`staggered-slanted-pair`) via `svg_slide.py`: top-left slanted panel displays `problem_installer_yard.jpg` beside the "Status Quo: Day-of dispatch" note; bottom-right slanted panel displays `solution_site_survey.jpg` beside the burnished-copper "Heatline: 16-week capacity OS" thesis and two crisp paired contrast metrics.
- **Title**: Dispatch tools book Tuesday's van; Heatline plans the next 16 weeks of crews, certifications, and parts
- **Core message**: Residential heat pumps are multi-day, grant-gated, certification-constrained projects—not two-hour emergency boiler swaps.
- **Content**: Left beat (Status quo): Generic FSM tools optimize single-day ticket routing while spreadsheets fail to track MCS/F-Gas certs, apprentice supervision ratios, and 6-week grant windows. Right beat (Heatline reframe): Continuous 16-week capacity planning pairing certified leads with reskilling technicians, synchronized to site surveys, hardware deliveries, and subsidy milestones. Data class: scenario (product horizon & positioning framing).
- **Motion suggestion**: `solution_site_survey.jpg` sits in bottom-right panel here and Morphs smoothly into the large left-hand focal square on P07.

#### Slide 07 - Product Architecture: Three Synchronized Planning Loops

- **Audience move**: Show concretely how Heatline works in the field so investors understand why it is an operational system of record rather than a prettier calendar.
- **Relationships**: Three connected capability loops (`Survey & Cert Intake` → `Crew & Apprentice Pairing` → `Grant & Depot Stock Sync`) anchored to field installation (`order` + `link`).
- **Rhythm**: dense
- **Composition**: Light plaster spread adopting recalled study `C018` (`grouped-evidence`) via `svg_slide.py`: left square frames `solution_site_survey.jpg` unclipped (copper manifold & engineer); top-right shoulder hosts 4 crisp slate/copper capability tiles (`Illustrative`); lower-right column stacks the 3 numbered system loops with `tabler-outline` icons and concise operational mechanics.
- **Title**: One capacity engine links site surveys, crew certifications, apprentice pairing, and grant milestones
- **Core message**: Every booked installation automatically checks lead certification, reskilling supervision ratio, stock allocation, and subsidy voucher expiry before locking the slot.
- **Content**: Four illustrative operational targets: 16-wk rolling capacity horizon, 1:1 lead-to-reskiller pairing rule, <15 min survey-to-slot booking, 100% MCS/BUS milestone validation (Illustrative). Three engine loops: (1) Heat-loss & compliance intake validates MCS/F-Gas requirements and emitter upgrades; (2) Multi-week crew & reskilling solver pairs scarce certified leads with reskilling gas engineers (addressing EC's ≥50% reskilling need); (3) Grant & warehouse sync locks BUS voucher deadlines and heat-pump unit reservations before dispatch. Data class: scenario (product targets); Fact IDs: F020 (reskilling need).
- **Motion suggestion**: `solution_site_survey.jpg` Morph-arrives from P06 into the left anchor; top metric tiles and 3 engine loops step in cleanly.

#### Slide 08 - Product Evidence: Bristol South Live Capacity & Reskilling Ledger

- **Audience move**: Provide unmistakable proof of product craft and domain depth via a crisp, laptop-legible operational interface artifact rather than vague feature bullets.
- **Relationships**: Five Bristol South crews mapped across three weekly operating columns (`Weeks 14–16`) with utilization bars and active operational constraints (`membership` + `order`).
- **Rhythm**: dense
- **Composition**: Full-width bespoke native SVG product screen on `#F5F6F7` framed inside a razor-sharp slate-charcoal architectural console header (`Bristol South Depot · W14–W16 Capacity Ledger · ILLUSTRATIVE`): left crew roster column lists 5 real-style pairs (Lead MCS + Reskilling Tech), central 3-week grid renders crisp horizontal job blocks in Steel-Slate `#2B4257` (Confirmed Install), subtle neutral limestone `#ECEFF2` (Open Survey Slot), and tightly restrained Burnished Copper `#D45B27` strictly for two live constraints (1 MCS supervision bottleneck + 1 BUS voucher expiry warning); bottom rail summarizes depot utilization (`86% booked`, `+3.5 crew-days unlocked`, `Illustrative`).
- **Title**: Bristol South live ledger turns multi-week crew and certification constraints into bookable slots
- **Core message**: Operations managers see crew utilization, apprentice pairing rules, and grant deadlines on one screen—recovering idle hours before slots slip.
- **Content**: Illustrative Bristol South Depot dispatch view (Weeks 14–16): 5 crews (A. Patel MCS + T. Owen Reskill; M. Kowalski MCS + S. Reid App; D. Brooks MCS + L. Chen Reskill; R. Ahmed MCS Senior; J. Mercer Survey/Comm), booked multi-day ASHP installs (3–4 days each), open survey/commissioning windows, and two surfaced alerts (Crew 3 reskill ratio hold resolved by pairing swap; BS8 BUS voucher deadline in 9 days). Legend clearly separates Confirmed Install, Open Capacity, and Constraint Alert. Data class: scenario (entire Bristol South screen visibly marked Illustrative).

### Part 4: Traction, Economics & Reachable Market

#### Slide 09 - Pilot Traction: Operational Lift and Honest Pipeline Separation

- **Audience move**: Demonstrate tangible commercial pull while earning deep investor trust by strictly separating achieved pilot results from contracted rollout and open pipeline.
- **Relationships**: 12-month completed install trajectory (`order`: achieved Q2–Q4 2025 actuals vs Q1 2026 contracted ramp) paired with commercial funnel states (`contrast`: Achieved / Contracted / Pipeline).
- **Rhythm**: dense
- **Composition**: Data-journalism 62/34 split on `#F5F6F7`: left carries a native Excel `line_chart` (`pilot-jobs-trend`, `thousands: true`, unbroken zero-based axis, 12 monthly data points showing achieved pilot monthly installs in Steel-Slate `#2B4257` transitioning cleanly to contracted depot onboarding in Burnished Copper `#D45B27` with dashed vertical milestone line & callout); right column holds a strict three-tier commercial ledger visually differentiating Achieved (solid slate bar), Contracted (mid-slate outline), and Pipeline (hairline dashed stone), all tagged `Illustrative`.
- **Title**: Early pilot depots cut idle crew hours 28% and expanded monthly installs 2.4× in six months
- **Core message**: Pilot deployments prove scheduling throughput lift before full commercial rollout, with clear separation between live usage, signed contracts, and pipeline.
- **Content**: Illustrative pilot cohort metrics (Apr 2025–Mar 2026): Achieved (14 active UK pilot depots, 1,180 cumulative jobs scheduled, 185 jobs/mo in Dec 2025 up from 76 in Jun 2025, -28% idle crew hours, 0% pilot logo churn); Contracted (9 signed multi-depot rollouts going live Q1–Q2 2026, ramping to 260–310 jobs/mo); Pipeline (38 qualified 6+-crew UK/DACH depots in technical evaluation, not counted as revenue). Metric definitions stated inline on slide. Data class: scenario (all Heatline metrics visibly labelled Illustrative).
- **Native-ready**: pilot-jobs-trend=yes

#### Slide 10 - Business Model: Depot-Capacity Pricing Anchored to Published FSM Benchmarks

- **Audience move**: Prove that Heatline's unit economics work at venture scale by pricing on depot crew capacity rather than low-ARPU single-van seats, transparently benchmarked against public Jobber prices.
- **Relationships**: Three Heatline pricing tiers compared beside published Jobber list pricing (`contrast`) paired with bottom-up unit economics arithmetic (`link`).
- **Rhythm**: dense
- **Composition**: Two-zone financial spread on `#F5F6F7`: left 63% holds a crisp native Excel `record_table` (`pricing-tiers-table`) contrasting Heatline's Depot Core / Growth / Multi-Depot tiers (`Illustrative`) against published Jobber plans (`$49 / $139 / $199 / $499/mo + $29/extra user`); right 33% presents a clean concrete-tinted vertical arithmetic ledger showing blended ACV (`€14,400/yr`), gross margin (`82%`), CAC (`€4,200`), and payback (`4.3 months`) with explicit formula lines (`Illustrative`).
- **Title**: Per-depot capacity pricing captures 4× the value of generic per-seat dispatch tools
- **Core message**: Charging per active installation crew and depot ties Heatline's expansion directly to each installer's hiring growth while keeping payback under five months.
- **Content**: Published external price anchor: Jobber lists Core $49/mo (1 user), Connect $139/mo (1 user), Grow $199/mo (5 users), Plus $499/mo (5 users), +$29/mo per extra user (Fact IDs: F033). Heatline illustrative pricing: Depot Core €590/mo (up to 4 crews), Growth €1,190/mo (up to 10 crews + reskilling solver), Regional Multi-Depot €2,200/mo (unlimited depots + OEM/grant API). Illustrative unit economics: €14,400 blended ACV, 82% software gross margin, €4,200 blended CAC, 4.3-month payback, 124% target net dollar retention as crews scale. Sources: Jobber public pricing (benchmark); Heatline tiers & unit economics marked Illustrative. Data class: scenario (Heatline figures).
- **Native-ready**: pricing-tiers-table=yes

#### Slide 11 - Market Opportunity: Bottom-Up European Derivation

- **Audience move**: Satisfy diligence scrutiny immediately with transparent bottom-up multiplication from verified workforce counts—never top-down TAM bubbles.
- **Relationships**: Three bottom-up market layers (`UK & DACH 6+-Crew Beachhead SOM` → `EU+UK Active Installer SAM` → `2030 EHPA Workforce Expansion TAM`) derived explicitly via arithmetic steps (`parent` + `order`).
- **Rhythm**: dense
- **Composition**: Clean two-tier architectural spread on `#F5F6F7`: top row uses 3 solid-massing native Office chevron presets (`data-pptx-preset="chevron"` in progressive Slate → Deep Slate → Copper tones) walking step-by-step through the exact bottom-up equation (`Workforce Pool ÷ Avg Crew Size × Annual Capacity SaaS ACV`); bottom zone pairs a native Excel `horizontal_bar_chart` (`market-sizing-bars`, `thousands: true`, €M scale) on left with a transparent assumption-and-source box on right distinguishing cited public inputs from illustrative ACV assumptions.
- **Title**: Bottom-up sizing reaches €1.4B European SAM today, expanding with 500,000 mandated workers
- **Core message**: Even before 2030 workforce expansion, multi-crew European heating installers represent a deep vertical software market driven by binding decarbonization volume.
- **Content**: Public market-sizing inputs: EU 2.34M installs in 2025 heading toward EHPA's 7M/yr 2030 target; ~117k current EU industry staff (~63% non-manufacturing) scaling to 500k minimum FTEs by 2030 and EC's +750k installer need; UK scaling from ~3k to 27k (2028) and 62k (2035); Jobber list pricing ($49–$499/mo + $29/seat) as floor benchmark (Fact IDs: F020, F021, F022, F023, F024, F027, F028, F033). Illustrative bottom-up arithmetic (explicitly marked Illustrative): Beachhead SOM €115M (8,000 UK & DACH 6+-crew firms × €14.4k ACV); Current EU+UK SAM €1.40B (~97,000 multi-van HVAC/heat-pump firms transitioning × €14.4k ACV); 2030 Expanded TAM €3.10B (500k+ FTEs / ~125k regional depots + OEM workflow modules). Sources: EC, EHPA, Nesta, Jobber; derived spend/ACV marked Illustrative. Data class: scenario (ACV & derived € totals).
- **Native-ready**: market-sizing-bars=yes

#### Slide 12 - Competition: Honest Comparison Against Status Quo and Generic FSM

- **Audience move**: Neutralize investor skepticism ("why wouldn't Jobber or ServiceTitan just add a field?") by naming exactly where incumbents win and why Heatline's planning horizon is structurally different.
- **Relationships**: Four category alternatives (`Spreadsheets & Whiteboards`, `Small-Trade Generic FSM`, `Enterprise Field Service`, `Heatline`) evaluated across five buyer-deciding axes (`contrast`).
- **Rhythm**: dense
- **Composition**: Editorial comparison spread on `#F5F6F7`: main body features a clean, generously spaced native Excel `comparison_matrix` (`competition-matrix`, `highlight_column: 4`) comparing all four categories on Planning Horizon, Certification & Reskilling Rules, Subsidy/MCS Workflow, Deployment Speed, and Where Alternative Wins; bottom hairline moat strip articulates Heatline's structural defensibility (multi-month constraint graph + local European compliance data).
- **Title**: Generic field-service tools optimize day-of dispatch; none schedule multi-month crew reskilling
- **Core message**: Small-trade FSM wins solo boiler repair vans on price; enterprise FSM wins 200-tech utilities—neither is built for 6–50 crew European heat-pump depots scaling apprentices under grant deadlines.
- **Content**: Category evidence: (1) Spreadsheets & magnetic boards — free & flexible, wins sub-3-crew shops, breaks past 5 crews and multi-day handoffs; (2) Small-trade FSM (e.g., Jobber at $49–$499/mo + $29/seat) — wins 1–5 van reactive dispatch, invoicing, and low upfront price, lacks multi-month reskilling & MCS/EPBD workflows (Fact IDs: F033); (3) Enterprise FSM — wins large utility fleets with custom IT budgets, slow 6–12 mo rollouts and unsuited to mid-sized regional installers; (4) Heatline — purpose-built 16-week crew/reskilling/grant capacity OS deploying in <14 days (`Illustrative`). Sources: Jobber public pricing; category positioning aligned to EC/EHPA/Nesta workforce findings (Fact IDs: F020, F029). Data class: scenario (Heatline deployment timing).
- **Native-ready**: competition-matrix=yes

### Part 5: Go-To-Market, Team, Risks & Seed Ask

#### Slide 13 - Go-To-Market: Repeatable Regional Land-and-Expand Across UK and DACH

- **Audience move**: Show a concrete, capital-efficient path from 14 UK pilot depots to 180 European paying accounts anchored in regions with verified subsidy and growth momentum.
- **Relationships**: Three sequential regional and channel waves (`Phase 1: UK 6+-Crew Direct` → `Phase 2: OEM & Wholesaler Co-Sell` → `Phase 3: DACH Expansion`) anchored to European residential stock (`order`).
- **Rhythm**: dense
- **Composition**: Adopted recalled study `C063` (`triple-slanted-panels`) rendered via `svg_slide.py` on `#F5F6F7`: three bold architectural slanted photography panels (`problem_installer_yard.jpg`, `solution_site_survey.jpg`, `gtm_regional_crews.jpg`) with calibrated dark bottom gradient scrims carry the 3 GTM motions, channel economics (`Illustrative`), and verified regional demand anchors (UK 250k MCS / +34% YoY; 81% hiring cohort; Germany H1 +55% & 900 MW district pipeline).
- **Title**: Land 6+-crew UK depots first, then scale across DACH through OEM & wholesaler partners
- **Core message**: Start where 81% of mid-sized UK firms are actively hiring under BUS grants, then ride manufacturer training academies and wholesalers into Germany's rebounding market.
- **Content**: Panel 1 — UK Direct (Now–Q4 2026): Target 6+-staff MCS installers where 41% cite staffing limits and 81% are hiring; UK hit 250k MCS installs in Feb 2026 (+34% in 2025, 43% BUS-funded); Illustrative target: 65 depots, €3.8k CAC, 42% pilot-to-paid. Panel 2 — OEM & Wholesaler Channel (Q3 2026+): Bundle Heatline inside heat-pump manufacturer installer academies and merchant trade counters; Illustrative target: 45% of net-new ARR at €2.4k CAC. Panel 3 — DACH Expansion (2027): Ride Germany's H1 2025 +55% rebound, ~900 MW district-heating pipeline, and EPBD 2040 mandate across terraced and multi-family retrofits; Illustrative target: 180 total paying depots by Month 18. Fact IDs: F007, F014, F030, F031, F034, F035. Data class: scenario (target depot counts, CAC, conversion rates marked Illustrative).

#### Slide 14 - Team & Honest Diligence Risks

- **Audience move**: Prove founder-market fit through concrete operational credentials (no logo wall) while winning partner conviction by surfacing the exact three risks diligence will probe.
- **Relationships**: Three founders with complementary domain authority (`membership`) paired with three explicit risk-and-mitigation pairs (`contrast`).
- **Rhythm**: dense
- **Composition**: Crisp two-tier editorial layout on `#F5F6F7`: upper 54% presents 3 cleanly proportioned founder columns with bold architectural monogram plates (`Space Grotesk` initials on `#2B4257` / `#1A1F25` / `#A63E14`), concrete operating credentials, and earned field insight (`Illustrative`); hairline horizontal divider separates lower 36% — a clean 3-column "Diligence Risks & Mitigations" ledger addressing Policy Swing Risk, SMB Trade Churn, and OEM Data Fragmentation.
- **Title**: Built by field-dispatch engineers and hydronics operators—with eyes open on three core risks
- **Core message**: Our founders have shipped multi-constraint routing software and managed UK/DACH heating fleets—and built Heatline to survive subsidy cycles and trade-software churn.
- **Content**: Illustrative founding team: (1) Clara Lindholm, CEO — 8 yrs commercial ops at European HVAC manufacturer & regional installer network (220+ partner depots across UK/DE); (2) David Okafor, CTO — Staff optimization engineer (ex-logistics/field routing, built multi-constraint shift solvers for 18k technicians); (3) Tom Bennett, Head of Field Ops — Former operations director at a 35-engineer UK MCS heat-pump contractor (lived the Bristol scheduling bottleneck). Three candid risks & mitigations: (1) National subsidy volatility (as seen in 2024 EU -21% / US §25C sunset) → anchor in EU-wide EPBD 2040 law and diversify UK + DACH early; (2) Mid-market trade churn → embed into weekly grant/MCS compliance so switching breaks cash flow; (3) Wholesaler/OEM API fragmentation → CSV/EDI adapters first, native partner APIs by Tier 1 volume. Fact IDs: F002, F014, F018. Data class: scenario (founders & team credentials visibly marked Illustrative).

#### Slide 15 - The Seed Ask: €2.5M to Reach 180 Paying European Depots

- **Audience move**: Close with an unmistakable, diligence-ready investment ask connecting capital directly to 18-month Series A readiness milestones.
- **Relationships**: €2.5M Seed round allocated across three functional buckets (`parent`) linked to three 18-month milestone gates (`order`).
- **Rhythm**: anchor
- **Composition**: Dark anodized cast-iron closing spread (`#14181D`) echoing P01's industrial authority: left 46% displays monumental **`€2.5M`** (`Space Grotesk`, burnished copper `#E8723E` highlight, `18-month runway · Illustrative`) above a dark-themed native Excel `donut_chart` (`use-of-funds-donut`: 50% Engineering & Solver, 30% UK & DACH GTM, 20% Onboarding & Ops); right 48% stacks 3 crisp horizontal milestone rungs with burnished copper index numerals (`M06`, `M12`, `M18`) leading to Series A readiness (`€2.6M ARR`, `180 depots`, `DACH live`), finished with a clean contact & data-room footer strip.
- **Title**: Raising €2.5M Seed to scale from 14 pilot depots to 180 paying European installers in 18 months
- **Core message**: Every euro funds solver engineering and repeatable UK-to-DACH depot acquisition against concrete Series A proof points.
- **Content**: Ask: €2.5M Seed round (18 months runway, Illustrative). Use of Funds: 50% (€1.25M) Core Scheduling Engine & OEM/Grant Integrations; 30% (€0.75M) UK Direct & DACH Partner GTM; 20% (€0.50M) Field Onboarding, MCS Compliance & Ops. 18-Month Milestones (Illustrative): Month 6 — 45 paying UK depots, €650k ARR, automated BUS/MCS filing live; Month 12 — 110 depots, €1.55M ARR, first 2 OEM academy channels live; Month 18 (Series A ready) — 180 paying depots across UK & DACH, €2.6M ARR, <5 mo CAC payback, >120% NDR. Contact: founders@heatline.example · Full diligence workbook & pilot audit available on request. Data class: scenario (all round, allocation, and milestone targets visibly marked Illustrative).
- **Native-ready**: use-of-funds-donut=yes

## X. Speaker Notes Plan (Reference)

- **Tone**: Conversational, grounded European founder voice (`narrative` mode register) — zero hype adjectives, direct about 2024 market turbulence and Nesta's demand caveat, crisp bridges from slide to slide.
- **Division of labor**: Slides carry the decisive claim, primary visual or native chart/table, and compact metric definitions; speaker notes carry the spoken narrative transition, field color (Bristol South depot vignette, UK vs DACH field dynamics), and expected investor Q&A framing.
- **Length**: 75–120 words per slide in `notes/total.md` (`# Slide 1` through `# Slide 15`), matching natural 35–55 second partner-meeting delivery cadence (~10–12 min total).

## Forbidden

- No AI-generated images (user)
- No internal F0xx fact IDs on visible slides (user)
- No navy-emerald-orange RGB color soup or warm parchment financial backgrounds (user)
- No unlabelled Heatline company, traction, product, pricing, team, or financial metrics — mark all Heatline metrics Illustrative (user)
