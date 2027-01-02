<!-- ppt-master-schema: design-spec/v1 -->
# Heatline Seed Round Pitch - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Heatline — Seed Round |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | European climate-tech and vertical SaaS seed-stage investors |
| Communication Intent | Persuade seed investors to lead or participate in Heatline's €3.5M Seed Round by proving Europe's heat-pump inflection is constrained by installer capacity rather than demand, showing a defensible multi-month capacity-planning system, and presenting disciplined unit economics and capital deployment. |
| Desired Audience Outcome | Advance to partner review and formal diligence with confidence in the verified European market/policy thesis, the product mechanism, and the transparent separation of public benchmarks from illustrative company metrics. |
| Core Message / Ask / Action | Europe's 2025 heat-pump rebound (+11%, outselling gas boilers for the first time) collides with a structural installer bottleneck (750k EU shortfall; 41% staffing barrier at 6+ staff firms). Heatline turns multi-month crew, certification, and DNO/grant constraints into commissioned capacity — raising €3.5M Seed (illustrative) for 24 months of runway to reach €2.4M ARR across UK and DACH. |
| Delivery Context | Hybrid — founder-led live investor pitch designed to read completely standalone when forwarded ahead of partner meetings. |
| Artifact Afterlife | Forwarded pre-read, partner-meeting reference deck, and diligence packet spine. |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit |
| Custom Animations | enabled — explicit |
| Narration Audio | disabled — default |
| Template Application | Adopt the installed investor-pitch Style communication method, claim-first page titles, strict visual separation of actual/contracted/pipeline/projected figures, visible metric definitions and bottom-up arithmetic, honest category competition including where alternatives win, and candid risk disclosure; compose all 15 slides as flat free-design native SVGs using an architectural Swiss-grid system with dark Prussian sleeves (P01, P15) and warm paper-white interior spreads (P02–P14). |
| Template Reuse Scope | style |
| PPTX Structure Mode | flat |
| Required Coverage | Present both 2024 contraction and 2025 European rebound alongside EU/UK vs US policy divergence; frame Nesta's 345-installer survey honestly (41% demand overall vs 41% staffing among 6+ staff firms); mark every Heatline company, product, traction, pricing, team, financial, and round figure visibly Illustrative with zero internal Fact ID leakage. |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: narrative
- **Visual style**: custom
- **Visual Style Behavior**: Architectural Swiss-grid European climate-tech investor deck synthesizing `swiss-minimal` modular column precision and sharp zero-card geometry, `data-journalism` hairline datum rules, tabular numeric evidence and clean attribution footers, `editorial` assertive typographic hierarchy, and `photo-editorial` restrained full-bleed / architectural-panel documentary photography. Deep Prussian blue-black sleeves frame P01 and P15; warm architectural paper white carries P02–P14 with zero card spam. Semantic color stays strictly purposeful — Ember Orange marks bottlenecks, contraction, and the Seed Ask; Alpine Pine Green marks the 2025 rebound, policy tailwinds, and Heatline capacity gains.
- **Visual Style References**: swiss-minimal, data-journalism, editorial, photo-editorial

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F7F5F0 | Warm architectural paper-white interior canvas (P02–P14) |
| Secondary background | #ECE8DF | Quiet warm stone structural bands, table headers, and ledger strips |
| Primary | #0E1D2D | Deep Prussian blue-black sleeve canvas (P01, P15) and interior headline ink |
| Accent | #C2411D | Ember Orange — workforce bottlenecks, 2024 slump, legacy gaps, Seed Ask |
| Secondary accent | #19674D | Alpine Pine Green — 2025 rebound, policy tailwinds, Heatline capacity & ARR growth |
| Body text | #1E2B37 | Primary interior copy and table body text |
| Secondary text | #546474 | Captions, axis labels, source attributions, and illustrative tags |
| Divider | #D4CEC2 | Crisp Swiss hairline datum rules and column dividers |

### Supporting Palette (Reference)

| Role | HEX | Purpose |
| --- | --- | --- |
| Dark sleeve text | #F4F1EA | Warm ivory titles and copy on Prussian sleeves (P01, P15) |
| Dark sleeve secondary | #9DB0C2 | Muted architectural slate captions and metadata on P01, P15 |
| Dark sleeve divider | #24384D | Hairline structural rules on dark sleeves |
| Dark sleeve ember | #E86A3E | High-contrast Ember highlight on dark sleeves (P01, P15) |
| Dark sleeve alpine | #4CC095 | High-contrast Alpine highlight on dark sleeves (P01, P15) |
| Ember tint | #F6E5DE | Soft highlight wash for bottleneck callouts and alert bars |
| Alpine tint | #E2EFEA | Soft highlight wash for Heatline row emphasis and recovered slots |

### AI Image Strategy (Reference)
- **Image Rendering**: corporate-photo
- No AI-generated images are commissioned (`Image Usage: provided`); all four slides with photography rely exclusively on supplied real-world documentary photos.

## IV. Typography System

- **Title stack**: `'Space Grotesk', sans-serif`
- **Body stack**: `'Inter', sans-serif`

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 34 |
| Subtitle | 22 |
| Display | 56 |
| Data | 28 |
| Annotation | 14 |
| Footer | 12 |

### Font Pairing Notes (Reference)
- Use `'IBM Plex Mono', monospace` for tabular KPI figures, week numbers, ledger coordinates, financial arithmetic columns, and slide folios (`01 / 15` .. `15 / 15`), always single-quoted in CSS `font-family`.

## V. Layout Principles

- **Sleeve polarity (binding)**: Use deep Prussian blue-black (`#0E1D2D`) sleeves on Slide 01 and Slide 15 and warm architectural paper white (`#F7F5F0`) on Slides 02–14.
- **Zero card spam (binding)**: Organize interior content with crisp hairline datum rules, typographic scale, column alignment, and subtle tonal bands — never wrap every paragraph or bullet group in bordered rounded cards.
- **Claim-first header rail (binding)**: Fix a consistent top header rail on Slides 02–14 with monospaced section kicker + single action-claim title (`'Space Grotesk'`) and subtle bottom hairline rule so forwarded readers can scan the full thesis in seconds.
- **Attribution and illustrative tagging (binding)**: Place human-readable external source attributions (organization and year/report) and explicit `Illustrative` badges/footnotes directly on every relevant slide; never expose internal `F0xx` Fact IDs anywhere.

### Spatial Rhythm & Composition Notes (Reference)
- Keep generous outer margins (`64px` left/right, `44px` top, `40px` bottom footer baseline) on interior slides; let photography bleed cleanly to edges on study-backed photographic spreads (`P01`, `P03`, `P08`, `P12`).
- Use one dominant visual carrier per page (recalled study photo, native Excel chart, native editable table, or bespoke native capacity ledger) paired with quiet interpretive synthesis.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| `tabler-outline/calendar` | Multi-month scheduling horizon and capacity ledger |
| `tabler-outline/users` | Installation crews, workforce staffing, and hiring |
| `tabler-outline/certificate` | MCS, F-Gas, and unvented cylinder certifications |
| `tabler-outline/bolt` | DNO grid approval and electrical load capacity |
| `tabler-outline/building` | Residential building stock and multi-depot firms |
| `tabler-outline/chart-bar` | Utilization metrics and cohort performance |
| `tabler-outline/shield` | Regulatory compliance, policy floor, and risk mitigation |
| `tabler-outline/map-2` | Regional UK and DACH geographic cluster expansion |
| `tabler-outline/clock` | Lead-time compression and commissioning duration |
| `tabler-outline/check` | Gate clearance, verified completion, and milestone readiness |
| `tabler-outline/alert-triangle` | Bottleneck conflict, rescheduling risk, and policy repeal |
| `tabler-outline/target` | Reachable market focus and Series A milestone targets |
| `tabler-outline/trending-up` | Market inflection, rebound, and ARR trajectory |
| `tabler-outline/layers-linked` | Integrated operational software layer and OEM/wholesale co-sell |
| `tabler-outline/tool` | Field installation craft and hydronic commissioning |
| `tabler-outline/file-text` | Grant voucher workflow, data room, and diligence records |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | `chart/column_chart` | EU annual heat-pump installations 2022–2025 highlighting 2024 contraction vs 2025 rebound |
| P04 | table | `table/comparison_matrix` | EU EPBD vs UK BUS/MCS vs US IRS Sec. 25C policy divergence matrix |
| P07 | chart | `chart/column_chart` | Illustrative quarterly ARR progression across UK pilot cohort |
| P09 | table | `table/record_table` | Bottom-up European installer SaaS market sizing derivation separating published inputs and illustrative assumptions |
| P10 | table | `table/metric_table` | Heatline crew-tiered SaaS plans (illustrative) benchmarked against Jobber published list tiers |
| P11 | table | `table/comparison_matrix` | Honest category competition across six operational buying axes including where alternatives win |
| P14 | chart | `chart/column_chart` | Illustrative 24-month quarterly ARR plan separating pilot actuals from projected ramp |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_heatpump_dawn.jpg | Dark residential heat-pump unit with copper piping against warm dawn-lit brick wall | adaptive | user | Existing |
| problem_installer_yard.jpg | Heat-pump pallets stacked outside a British installer depot beside two parked service vans | adaptive | user | Existing |
| solution_site_survey.jpg | Heating engineer adjusting a brass hydronic manifold and copper pipework beside a white buffer cylinder | adaptive | user | Existing |
| gtm_regional_crews.jpg | Elevated aerial view of dense European brick terraced rowhouses in golden light | adaptive | user | Existing |

## IX. Content Outline

### Part 1: Macro Inflection & The Bottleneck

#### Slide 01 - Cover: Heatline Seed Round

- **Audience move**: Anchor immediate credibility with an industrial-grade architectural presence and state the single-sentence thesis before opening the evidence.
- **Relationships**: Title thesis paired with macro hook and seed round envelope (`link`).
- **Rhythm**: anchor
- **Composition**: Full-bleed edge-to-edge `cover_heatpump_dawn.jpg` on `#0E1D2D` dark Prussian canvas with a smooth left directional scrim preserving the shadowed brick copy field on the left and the crisp dawn-lit heat pump and copper lines on the right. Monumental `'Space Grotesk'` title, horizontal Ember datum rule, and compact monospaced seed metadata strip lock cleanly along the left grid margin. (Recalled cover studies `B450`, `B506`, `studio:205`, `B485`, `C022`, `C044`, `studio:414`, `C030` rejected for subject fidelity: curved or multi-window apertures would distort rectangular industrial equipment and fight the photograph's natural full-bleed dark-left composition.)
- **Cover impact**: Real dawn heat-pump hardware bathed in ember light beside monumental Swiss typography stating the €3.5M Seed operating-system thesis.
- **Title**: Heatline
- **Core message**: Capacity operating system turning Europe's heat-pump installer bottleneck into commissioned deployments.
- **Content**: Subtitle: Capacity Operating System for European Heat-Pump Installers. Metadata strip: Seed Round · €3.5M Target (Illustrative) · UK & DACH Wedge · Europe 2025 rebound +11% YoY. Bottom disclosure: Market & policy statistics cited from public sources; all Heatline company, traction, and financial figures are illustrative. Fact IDs: F006. Data class: scenario.
- **Motion suggestion**: Persistent Ember datum bar (`datum-rule`) morphs into Slide 02 header datum rule.

#### Slide 02 - Why Now: Europe's 2025 Inflection

- **Audience move**: Replace vague climate optimism with intellectual honesty — acknowledge 2024's historic slump and prove why 2025 marks the real structural turn in Europe.
- **Relationships**: 2022–2025 EU annual volume sequence (`order`) contrasted against 2024 slump vs 2025 rebound and long-term headroom (`contrast`).
- **Rhythm**: dense
- **Composition**: Asymmetric 62/38 data-journalism spread on warm paper white. Left column holds the native Excel column chart of EU annual installations (2022–2025) with 2024 colored Ember Orange and 2025 colored Alpine Green; right column separates two crisp rule-divided comparative blocks (2024 Shock vs 2025 Rebound) above a quiet long-term headroom strip.
- **Title**: Europe's 2025 rebound crossed the boiler threshold — reversing 2024's record slump
- **Core message**: Both years matter: Europe suffered a historic 21% drop in 2024, then rebounded +11% in 2025 to outsell gas boilers for the first time while global headroom stays under 15%.
- **Content**: EU installations (prelim. 13 Member States): 2.80M (2022), 2.70M (2023), 2.11M (2024), 2.34M (2025). 2024 contraction: global -1%, Europe -21% (largest decline ever recorded; Germany nearly -50%, France -25%), while US rose +15% and outsold natural-gas furnaces by 30%. 2025 inflection: global -2%, Europe +11% (first growth since 2022), Germany H1 +55%, first year heat pumps outsold gas boilers in Europe. Structural headroom: <15% of global building heating demand met; Europe >20% of global capacity sales and stock projected to nearly double by 2035 (IEA Current Policies); building gas demand fell 12% (2019–2024); Germany ~900 MW district-heating heat pumps planned/under construction. Fact IDs: F001, F002, F003, F004, F005, F006, F007, F008, F009, F010, F011, F019, F021, F035.
- **Native-ready**: p02-eu-installs-chart=yes
- **Motion suggestion**: Incoming Morph on `datum-rule` from Slide 01.

#### Slide 03 - Problem: The Installer Capacity Bottleneck

- **Audience move**: Prove that for growth-stage installers who already have demand, skilled crew capacity — not leads — is the binding constraint capping installations.
- **Relationships**: Physical depot bottleneck evidence linked to Nesta 345-installer honest breakdown and four continental workforce gaps (`link`, `contrast`).
- **Rhythm**: dense
- **Composition**: Adopted recalled study `C116` (`grouped-evidence`) via `s.study("C116")` with `problem_installer_yard.jpg` framed cleanly on the left so all stacked heat-pump pallets and both idle service vans remain completely visible and uncropped in spirit; right column presents the honest Nesta survey contrast (41% demand overall vs 30% staffing overall, jumping to 41% staffing barrier and 81% hiring intent for 6+ staff firms) above a bottom four-cell architectural metric datum strip.
- **Title**: For scaling installers, crew capacity — not consumer demand — caps annual output
- **Core message**: Equipment waits in the yard while Europe faces a 500k–750k installer deficit; among UK firms with 6+ staff, staffing matches demand at 41% and 81% plan to hire within 12 months.
- **Content**: Nesta survey of 345 UK installers (Oct–Nov 2023): lack of customer demand cited by 41% overall vs 30% citing finding suitable additional staff; among firms with 6+ staff, finding staff rises to 41% and 81% are likely/very likely to hire within 12 months. European Commission: 750,000 more installers needed and >=50% of existing installers must be reskilled. EHPA: >=500,000 skilled FTE needed by 2030 vs ~117,000 currently employed (~37% in manufacturing across >170 sites, €14.5B turnover, Jan 2023). UK Nesta trajectory: ~3,000 engineers (Jul 2022) to >=27,000 needed by 2028 and ~62,000 by 2035 (5,000–7,000 trained/yr from 2025–2035). Global workforce ~800,000 (+30% CPS / +60% STEPS / +140% NZE by 2035). Fact IDs: F020, F022, F023, F025, F026, F027, F028, F029, F030, F031, F032.

#### Slide 04 - Policy Floor: Why Europe & UK First

- **Audience move**: Show why Heatline deliberately locates in Europe and the UK rather than chasing the US market — policy now splits sharply across the Atlantic.
- **Relationships**: Three jurisdictions compared across statutory signal, direct grant, realized volume, and strategic implication (`contrast`).
- **Rhythm**: dense
- **Composition**: Editorial policy datum strip across the top (four crisp monospaced policy anchors: `Jan 2025` EU boiler subsidy ban, `2040` EU phase-out mandate, `£7,500 + £1,500` UK BUS grants, `Dec 31, 2025` US Sec. 25C termination) above a wide, borderless native editable comparison matrix (`p04-policy-matrix`) with Alpine Green accents on EU/UK demand floors and Ember Orange callout on US repeal.
- **Title**: Legislated EU and UK demand floors outlast US incentive repeal — anchoring our wedge
- **Core message**: Europe locked in a statutory demand floor through 2040 and the UK paid £661.3M in grants, while US federal Sec. 25C credits ended on 31 December 2025.
- **Content**: EU Recast EPBD: Art. 17(15) discontinued financial incentives for new stand-alone fossil-fuel boilers from 1 Jan 2025; national renovation plans require complete phase-out by 2040. UK Boiler Upgrade Scheme (BUS): £7,500 for ASHP/GSHP (£5,000 biomass) + £1,500 off-gas-grid oil/LPG uplift until March 2027; through 31 Jul 2026: 151,136 applications, 101,029 vouchers issued, 93,364 redeemed, £661.3M (£661,303,000) paid; UK passed 250,000 MCS-certified installs in Feb 2026 (2025 up 34% YoY, BUS funded 43%). United States: >20% of households use a heat pump as primary heating, but IRS Sec. 25C home-improvement credit is not allowed for property placed in service after 31 Dec 2025 (Public Law 119-21). Fact IDs: F012, F013, F014, F015, F016, F017, F018, F034.
- **Native-ready**: p04-policy-matrix=yes

### Part 2: Solution, Live Product & Pilot Traction

#### Slide 05 - Solution: Multi-Month Capacity Operating System

- **Audience move**: Connect the human installation reality on site directly to Heatline's three-layer planning engine without generic SaaS buzzwords.
- **Relationships**: Three interconnected operational modules resolving crew, skill, and gate constraints (`order`, `link`).
- **Rhythm**: breathing
- **Composition**: Adopted recalled study `C018` (`grouped-evidence`) via `s.study("C018")` anchoring the square `solution_site_survey.jpg` cleanly on the left (engineer and brass hydronic manifold fully intact, zero decorative clipping), paired on the top-right with three sharp monospaced pilot delta benchmarks (Illustrative) and below with three hairline-divided product mechanisms keyed by `tabler-outline` icons.
- **Title**: Heatline replaces day-to-day dispatch with multi-month crew and skill capacity planning
- **Core message**: Instead of reactive van routing, Heatline schedules lead engineers, reskilling apprentices, and 12-week DNO/grant gates on one shared capacity model.
- **Content**: Pilot outcome benchmarks (Illustrative, UK pilot cohort): +26% commissioned installs per crew/month; -41% mid-week rescheduling rework; 18 wks to 9 wks median quote-to-commission lead time. Three core mechanisms (Illustrative): 01 Capacity-First Quote Intake — binds every survey quote to real crew-week availability 12–16 weeks ahead; 02 Certification & Apprentice Pairing — enforces MCS, F-Gas, and unvented cylinder ratios while ramping newly trained installers; 03 Grant & DNO Gate Sync — holds installation slots automatically until BUS voucher issuance and DNO electrical sign-off clear. Data class: scenario.
- **Motion suggestion**: Product status bar (`ledger-anchor`) morphs into Slide 06 Bristol South Capacity Ledger header strip.

#### Slide 06 - Product Evidence: Bristol South Capacity Ledger

- **Audience move**: Prove Heatline is concrete, buildable operations software — let the investor inspect an exact depot capacity schedule rather than a marketing diagram.
- **Relationships**: Four field crews plotted across Weeks 14–21 with survey, DNO, BUS voucher, and commissioning dependencies (`order`, `membership`).
- **Rhythm**: dense
- **Composition**: Full-width bespoke native architectural product artifact — the **Bristol South Capacity Ledger (Weeks 14–21, Illustrative Product View)** — composed on warm paper with a deep Prussian dark header ribbon, crisp monospaced week columns (`W14`–`W21`), four named crew rows with Lead/Trainee certification badges (`MCS`, `F-Gas`, `G3`), solid color-coded job phase bars, an Ember Orange Week-17 DNO bottleneck conflict alert auto-resolved into an Alpine Green recovered installation slot (+2 installs unlocked), and a right-aligned live depot telemetry summary (`84% → 94% utilization`).
- **Title**: Inside the Bristol South Capacity Ledger: balancing lead engineers, trainees, and DNO gates
- **Core message**: One live depot ledger surfaces electrical-grid conflicts three weeks early, pairs apprentices under certified leads, and unlocks two additional installs per depot per month.
- **Content**: Illustrative Product View — Bristol South Depot (4 crews, 11 staff, Weeks 14–21). Crew A (Lead MCS + 1 Trainee): 12 kW ASHP Retrofits — W14 Survey, W15–W16 DNO Hold, W17–W18 Install. Crew B (Lead MCS + F-Gas): W17 DNO grid delay flagged in Ember Orange; Heatline auto-swaps ready BUS-cleared job from backlog, eliminating 3 idle crew-days. Crew C (2 Reskilling Plumbers + Lead Sign-off): Paired commissioning sequence under supervision rule. Crew D (Hydronics + Electrical): Buffer & commissioning flex. Depot KPIs (Illustrative): 94% scheduled crew utilization (+10 pts vs spreadsheet baseline), 0 uncertified pairings, +2 installs recovered in W17–W18. Data class: scenario.
- **Motion suggestion**: Incoming Morph on `ledger-anchor` from Slide 05.

#### Slide 07 - Traction: UK Pilot Cohort Evidence

- **Audience move**: Establish credible seed-stage commercial momentum while rigorously separating contracted revenue from signed onboarding and early DACH pipeline.
- **Relationships**: Four-quarter pilot ARR ramp (`order`) paired with explicit achieved vs onboarding vs pipeline breakdown (`contrast`).
- **Rhythm**: dense
- **Composition**: 58/42 architectural data split. Left holds the native Excel column chart (`p07-traction-arr-chart`) tracking quarterly Contracted Live ARR from Q1 to Q4 (Illustrative, unbroken zero baseline, explicit definition on chart); right holds a clean hairline-divided cohort scorecard separating **Achieved / Contracted** (Alpine Green markers) from **Onboarding & Pipeline** (neutral slate markers) with exact definitions and measurement period.
- **Title**: Early UK pilot firms validate paid retention and measurable crew-utilization lift
- **Core message**: Fourteen paying UK installer firms reached €168k Contracted Live ARR in four quarters (Illustrative) with 114% net crew expansion and zero paid logo churn to date.
- **Content**: Illustrative Seed Pilot Metrics (trailing 4 quarters, UK cohort; ARR defined as annualized monthly subscription value of live billed accounts). Quarterly Live ARR: Q1 €18k (2 firms), Q2 €46k (4 firms), Q3 €94k (8 firms), Q4 €168k (14 firms). Achieved / Contracted (Illustrative): 14 paying UK firms · 118 active field crews (avg 8.4 crews/firm) · €12.0k blended ACV · 114% net crew expansion · 4 weeks median onboarding · 0 paid churn in cohort. Signed Onboarding & Pipeline — excluded from ARR (Illustrative): +€24k signed onboarding (2 UK firms going live next month) · 9 DACH installer LOIs (unpaid discovery pipeline). Data class: scenario.
- **Native-ready**: p07-traction-arr-chart=yes

### Part 3: Market Scale, Economics & Competitive Moat

#### Slide 08 - Architectural Pivot: The 2030 Deployment Step-Change

- **Audience move**: Create a deliberate breathing pause that resets scale from one Bristol depot to Europe's continental 2030 deployment gap before entering market sizing and financials.
- **Relationships**: Current 2025 EU volume and workforce contrasted against 2030 continental targets (`contrast`).
- **Rhythm**: breathing
- **Composition**: Adopted recalled study `studio:145` (`aligned-slanted-panels`) via `s.study("studio:145")` binding `gtm_regional_crews.jpg` with `panorama=True` across six parallel architectural slanted panels on the right, framing dense European brick terraced roofs; left column pairs monumental `'Space Grotesk'` / `'IBM Plex Mono'` scaling ratios (`2.34M → 7.0M/yr` annual installs and `~117k → 500k–750k` workers) with clean Alpine/Ember semantic contrast and generous architectural whitespace.
- **Title**: Scaling from 2.34M to 7M annual European installs requires a new operating layer
- **Core message**: Europe must triple annual installations and quadruple its skilled workforce by 2030 — manual whiteboards cannot absorb a 3× throughput shift.
- **Content**: Annual EU installations: 2.34M in 2025 (prelim., 13 Member States) vs 7.0M/yr needed by 2030 (EHPA, up from ~2M in 2021). European workforce: ~117,000 employed across the industry (~37% in manufacturing, leaving ~74,000 non-manufacturing/field) vs 500,000 minimum skilled FTE by 2030 (EHPA) and 750,000 additional installers estimated by the European Commission. Fact IDs: F020, F021, F022, F023, F024.

#### Slide 09 - Market Opportunity: Bottom-Up Derivation

- **Audience move**: Earn investor trust in market sizing by showing transparent bottom-up arithmetic anchored in published European workforce data and real list-price software comparables — never nested TAM circles.
- **Relationships**: Published public inputs feeding step-by-step bottom-up SAM and SOM arithmetic (`order`, `parent`).
- **Rhythm**: dense
- **Composition**: Clean two-zone editorial finance spread. Top architectural summary band states the three exact bottom-up outputs (`€420M–€680M` European SAM · `€138M` UK+DACH Beachhead SOM · `1.7%` Year-2 capture needed for €2.4M ARR — all marked Illustrative); lower main field displays the native editable derivation ledger (`p09-tam-derivation`) explicitly tagging every row as **Published Input** vs **Illustrative Step**.
- **Title**: Bottom-up sizing puts Europe's core installer software opportunity at €420M–€680M ARR
- **Core message**: Grounded in EC/EHPA workforce targets and published trade-software list prices, just 1.7% penetration of our UK and DACH multi-crew beachhead delivers €2.4M ARR.
- **Content**: Published inputs: EC 750k additional installers needed & EHPA >=500k skilled FTE by 2030; UK Nesta 3,000 engineers growing to 27,000 (2028) and 62,000 (2035); published SMB FSM price anchor — Jobber Core $49/mo (1 user), Connect $139/mo (1 user), Grow $199/mo (5 users), Plus $499/mo (5 users), +$29/mo additional user. Illustrative bottom-up arithmetic: ~42,000 target European scaling installer firms (6+ staff segment, derived from 500k–750k installer workforce at ~12–18 field staff/firm) × €10k–€16k illustrative annual capacity-OS ACV = €420M–€680M European SAM (€504M midpoint at €12k ACV); UK + DACH initial beachhead ~11,500 target firms × €12k ACV = €138M SOM; Year-2 target €2.4M ARR (185 firms) = 1.6%–1.7% of UK+DACH beachhead. Fact IDs: F020, F022, F027, F028, F033. Data class: scenario.
- **Native-ready**: p09-tam-derivation=yes

#### Slide 10 - Business Model & Unit Economics

- **Audience move**: Show how Heatline captures expanding crew value without penalizing firms for hiring apprentices, backed by transparent unit-economics arithmetic.
- **Relationships**: Crew-tiered subscription plans benchmarked against per-seat pricing (`contrast`) alongside unit-economics driver arithmetic (`link`).
- **Rhythm**: dense
- **Composition**: 56/44 Swiss financial spread. Left column carries the native editable pricing & benchmark table (`p10-pricing-tiers`) contrasting Heatline's three crew-banded tiers (Illustrative) with Jobber's published per-seat list prices; right column presents a crisp rule-separated **Unit Economics Ledger (Illustrative)** showing exact equations (`CAC Payback = €7,400 / (€1,000 × 82%) = 9.0 mo`, `LTV/CAC = 6.4×`) with every underlying assumption printed visibly below.
- **Title**: Crew-tiered SaaS pricing aligns revenue with hiring — not punitive per-seat friction
- **Core message**: Banded crew pricing encourages installers to add trainees and office coordinators freely while generating 82% gross margin and 9-month CAC payback (Illustrative).
- **Content**: Heatline Crew Tiers (Illustrative): Regional (5–12 crews) €690/mo (€8,280/yr), unlimited office/trainee views; Multi-Depot (13–30 crews) €1,490/mo (€17,880/yr), DNO/grant automation + multi-depot balancing; Enterprise / Utility Partner (31+ crews) custom from €3,200/mo, ERP & OEM API integration. Published benchmark: Jobber Core $49/mo (1 user), Connect $139/mo (1 user), Grow $199/mo (5 users), Plus $499/mo (5 users), +$29/mo per additional user. Unit Economics (Illustrative, steady-state Year-1 target): €12,000 blended ACV (€1,000 MRR) · 82% software gross margin · €7,400 blended CAC · 9.0-month CAC payback · 92% annual gross retention · 6.4× LTV/CAC (conservative 4.8-yr capped lifetime). Fact IDs: F033. Data class: scenario.
- **Native-ready**: p10-pricing-tiers=yes

#### Slide 11 - Competition & Structural Fit

- **Audience move**: Win diligence credibility by treating incumbents honestly — state plainly where spreadsheets, SMB FSM, and enterprise suites win, and why multi-month heat-pump capacity creates a distinct wedge.
- **Relationships**: Four category alternatives evaluated across six operational buying criteria (`contrast`).
- **Rhythm**: dense
- **Composition**: Full-width borderless native editable comparison matrix (`p11-competition-matrix`) structured with warm stone headers, subtle Alpine tint column highlight on Heatline, crisp typographic hierarchy, and a dedicated final row ("Where This Category Wins") that speaks with investor-grade candor, paired with one crisp bottom architectural takeaway line.
- **Title**: General field-service tools optimize daily dispatch; heat pumps break over 12-week horizons
- **Core message**: Per-seat dispatch tools excel at single-visit plumbing calls, but heat-pump installation is a multi-month capacity, certification, and grid-dependency problem.
- **Content**: Four categories compared across six axes: 1) Spreadsheets & Whiteboards — free and infinitely flexible for <5-crew shops, but break on live DNO/grant dependencies and apprentice ratios; 2) SMB Per-Seat FSM (e.g., Jobber, published $49–$499/mo + $29/user) — wins on rapid invoicing and daily single-visit dispatch for reactive trades, but lacks multi-month crew-capacity balancing and certification pairing; 3) Enterprise Field Service Suites — wins for 200+ technician utility fleets with heavy ERP budgets, but carries 6–12 month IT deployments unsuitable for 6–40 crew regional installers; 4) Heatline (Illustrative) — purpose-built for 6–40 crew European heat-pump installers needing 12–16 week capacity ledgers, MCS/F-Gas pairing, and BUS/DNO gate synchronization, onboarding in 4 weeks. Fact IDs: F020, F026, F029, F033. Data class: scenario.
- **Native-ready**: p11-competition-matrix=yes

### Part 4: Execution, Team, Plan & The Ask

#### Slide 12 - Go-to-Market: Regional Cluster Wedge

- **Audience move**: Show how Heatline acquires installers repeatably by targeting dense regional retrofit clusters rather than scattering paid ads across fragmented Europe.
- **Relationships**: Visual European residential cluster paired with UK → DACH expansion thesis and three repeatable acquisition channels (`link`, `order`).
- **Rhythm**: dense
- **Composition**: Adopted recalled study `B449` (`grouped-evidence`) via `s.study("B449")` placing `gtm_regional_crews.jpg` as a full-height left architectural portrait column (`454×720`, framing the repeating European brick terraced street grid), paired on the right with the 24-month UK → DACH geographic thesis above and three sharp rule-separated channel columns below (Direct Regional Outbound, Wholesaler & OEM Co-Sell, Training Academy Cohorts) carrying Illustrative CAC and conversion targets.
- **Title**: Regional cluster expansion turns UK proof into a repeatable DACH rollout
- **Core message**: Concentrating on 6–40 crew certified installers in high-density UK and German regions keeps blended CAC near €7.4k while wholesale partners multiply reach (Illustrative).
- **Content**: Why UK first, DACH second: UK passed 250,000 MCS-certified installs in Feb 2026 (+34% in 2025, 43% BUS-funded); Germany drove Europe's 2025 rebound at +55% H1 with ~900 MW district heat pumps in planning. Three GTM channels (Illustrative targets): 01 Direct Regional Outbound — targeting 6–40 crew MCS/BDEW certified firms via capacity-audit workshops (~55% of Year-1 logos, €8.5k CAC); 02 Wholesaler & OEM Co-Sell — bundled onboarding with regional heat-pump distributors who lose hardware sales when installer yards back up (~30% of logos, €5.8k CAC); 03 Training Academy Cohorts — capturing growing firms hiring newly trained engineers (~15% of logos, €6.2k CAC). Fact IDs: F007, F030, F031, F034, F035. Data class: scenario.

#### Slide 13 - Team & Earned Operational Insight

- **Audience move**: Establish why these specific operators understand depot scheduling, grid compliance, and trade-software adoption — and disclose the key commercial hire this round funds.
- **Relationships**: Three complementary founder domains plus explicit Seed hiring gap (`membership`, `link`).
- **Rhythm**: breathing
- **Composition**: Open Swiss-editorial three-column architectural roster on warm paper white — no decorative cards, anchored by bold top datum rules, monospaced domain tags, crisp leadership biographies with concrete earned insights (Illustrative), and a quiet full-width bottom bar listing two domain advisors and the explicit priority hire (`VP Sales DACH — Q2 Y1`).
- **Title**: Founders combine European grid operations, field-service software, and MCS installation scale
- **Core message**: The founding team has lived depot scheduling delays, BDEW/MCS compliance bottlenecks, and vertical B2B SaaS engineering — with DACH sales leadership as our first Seed hire (Illustrative).
- **Content**: Illustrative Founding Team Profiles (all names, backgrounds, and bios are illustrative): 1) Clara Lindholm — Co-Founder & CEO: Former COO at a 35-crew UK residential heat-pump installer (Bristol); scaled MCS commissioning volume 3× and lived the spreadsheet breakdown between BUS vouchers and DNO approvals; 2) Lukas Brenner — Co-Founder & CTO: Former Staff Engineer at a European energy-flexibility & grid-dispatch platform (Munich); built constraint-based scheduling engines for distributed residential energy assets; 3) Hannah Meyer — Co-Founder & Head of Product: Former Product Lead at a DACH HVAC wholesale digital portal (Stuttgart); owned trade ordering workflows across 400+ heating contractors. Priority Seed Hire & Advisors (Illustrative): Open key hire — VP Sales DACH (Q2 Y1); Advisors — Former UK Distribution Network Operations lead & Former European Vertical SaaS CFO. Data class: scenario.

#### Slide 14 - 24-Month Financial Plan & Candid Risks

- **Audience move**: Demonstrate driver-led financial discipline from pilot baseline to Series A readiness, while explicitly naming the two execution risks investors will test in diligence.
- **Relationships**: Nine-quarter ARR ramp (`order`) tied to driver arithmetic and candid risk mitigations (`link`, `contrast`).
- **Rhythm**: dense
- **Composition**: 58/42 financial governance layout. Left column holds the native Excel column chart (`p14-financial-plan-chart`) plotting quarterly ARR from Q4 Y0 Actual (€0.17M, Alpine Green) across Q1 Y1–Q4 Y2 Projected (€0.28M → €2.40M, Prussian Blue-Slate — unmistakable visual distinction between Actual and Projected!); right column pairs a crisp **Driver Arithmetic** block (4 explicit inputs) above a candid **Key Risks & Mitigations** block (Ember Orange indicators).
- **Title**: Reaching €2.4M ARR in 24 months rests on 185 active firms across UK and DACH
- **Core message**: Achieving Series A scale requires adding ~21 net new firms per quarter at €13k blended ACV with disciplined €135k average monthly burn — while managing DACH localization and grant volatility (Illustrative).
- **Content**: Illustrative 24-Month Plan (Actual vs Projected visually separated): Q4 Y0 Actual €0.17M (14 firms); Projected — Q1 Y1 €0.28M (23), Q2 Y1 €0.42M (35), Q3 Y1 €0.62M (51), Q4 Y1 €0.86M (70), Q1 Y2 €1.16M (93), Q2 Y2 €1.52M (120), Q3 Y2 €1.94M (152), Q4 Y2 €2.40M (185 firms, >=35% DACH mix). Key Drivers (Illustrative): Blended ACV €12.0k → €13.0k · Gross Margin 82% · Avg Monthly Net Burn €135k · 24-month runway on €3.5M Seed. Key Risks & Mitigations (Illustrative): 1) Regional Policy Shifts (e.g., UK BUS post-2027) — mitigate via multi-country DACH diversification anchored on EU 2040 EPBD law; 2) Field Onboarding Friction — mitigate via 4-week CSV/spreadsheet import templates and wholesaler co-onboarding. Data class: scenario.
- **Native-ready**: p14-financial-plan-chart=yes
- **Motion suggestion**: Series A milestone target strip (`ask-milestone-bar`) morphs into Slide 15 Seed Ask milestone band.

#### Slide 15 - The Ask & Diligence Closing

- **Audience move**: Close on one unmistakable capital ask, exact use of funds, concrete Series A readiness milestones, and immediate data-room access.
- **Relationships**: €3.5M Seed envelope allocated across three capital buckets driving three measurable 24-month milestones (`parent`, `order`).
- **Rhythm**: anchor
- **Composition**: Dark Prussian blue-black closing sleeve (`#0E1D2D`, echoing Slide 01) with monumental `'Space Grotesk'` **€3.5M Seed** hero datum at upper left, a clean native segmented horizontal **Use of Funds** architectural bar (52% Product & DNO/Grant Integrations · 30% UK & DACH Go-to-Market · 18% Implementation & G&A — zero decorative charts or pie clichés), three sharp hairline-divided 24-month Series A milestones, and a quiet bottom **Diligence Data Room** index strip with explicit illustrative round disclosure. (Recalled ending studies `B527`, `B485`, `C014`, `studio:205` rejected for aesthetic restraint: the closing ask page requires dark-sleeve Swiss stillness and instant scannability rather than a circular medallion or 8-photo wall.)
- **Title**: Raising €3.5M Seed for 24 months of runway to scale UK leadership and enter DACH
- **Core message**: €3.5M funds DNO/grant automation, UK category leadership, and DACH expansion to cross €2.4M ARR and 185+ active installer firms within 24 months (Illustrative).
- **Content**: Illustrative Seed Round Terms: €3.5M Seed · 24 months runway · Targeting Q1 close. Use of Funds (Illustrative): 52% Product & Engineering (€1.82M — DNO/BDEW grid connectors, apprentice-ramp scheduler, wholesaler APIs); 30% UK & DACH Go-to-Market (€1.05M — VP Sales DACH, regional AE pod, distributor co-sell); 18% Customer Implementation & G&A (€0.63M — 4-week onboarding engineers & compliance). 24-Month Series A Milestones (Illustrative): 01 185+ active installer firms across UK & DACH · 02 €2.4M ARR (>=35% DACH mix, >=110% NRR) · 03 2+ national wholesale/OEM distribution agreements live. Data Room Ready: Source & Fact Methodology · UK Cohort Export (Illustrative) · DACH Pilot LOIs · Product Architecture Brief · founders@heatline.example (Illustrative contact). Data class: scenario.
- **Motion suggestion**: Incoming Morph on `ask-milestone-bar` from Slide 14.

## X. Speaker Notes Plan (Reference)

- Author concise, natural founder-led English narration in `notes/total.md` covering all 15 slides (`# Slide 1` through `# Slide 15`, separated by `---`).
- Voice: calm, analytical European climate-tech founder speaking directly to seed partners — conversational transitions bridging each slide, highlighting the honest 2024-vs-2025 nuance on P02, the Nesta 6+ staff distinction on P03, and the illustrative disclaimer on company slides without sounding defensive.
- Never include raw internal Fact IDs (`F001`–`F036`) in speaker notes; cite human-readable source organizations (`IEA`, `European Commission`, `EHPA`, `Nesta`, `Ofgem`, `MCS`, `IRS`, `Jobber`).

## Forbidden

- No AI-generated images (user)
- No internal Fact ID strings such as F001–F036 on visible slides, tables, charts, or speaker notes (user)
