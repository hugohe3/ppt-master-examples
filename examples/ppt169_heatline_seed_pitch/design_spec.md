<!-- ppt-master-schema: design-spec/v1 -->
# Heatline Seed Pitch - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Heatline Seed Pitch |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | Seed-stage climate-tech and B2B SaaS investors in Europe |
| Communication Intent | Persuade seed investors that Europe's residential heat-pump rollout is constrained by installer capacity rather than demand, prove Heatline's multi-month capacity OS wedge (illustrative company), and advance diligence toward a £4.2M seed round |
| Desired Audience Outcome | Investors verify Europe's policy and workforce bottleneck from cited public sources, clearly distinguish illustrative Heatline metrics from verified public evidence, and engage on the £4.2M seed round |
| Core Message / Ask / Action | Raising £4.2M Seed for a 24-month UK & DACH plan to scale Heatline's capacity operating system to £3.2M ARR across 180 installer branches (all Heatline figures explicitly illustrative; all external market, policy, and workforce facts verified from public sources) |
| Delivery Context | Dual live founder pitch and post-meeting investor leave-behind deck |
| Artifact Afterlife | Partner diligence review and investment committee reference packet |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit request |
| Custom Animations | enabled — explicit request |
| Narration Audio | disabled — default |
| Template Application | Apply the installed `investor-pitch` Style workspace as communication method and direction only (`pptx_structure.mode: flat`, free-design SVG composition). Adopt its `narrative` mode, claim-as-title discipline, strict achieved-vs-pilot/pipeline/projected separation, zero-based unbroken charts, bottom-up market derivation, honest competitor positioning, and diligence appendix separation, paired with the user-specified Architectural Investor-Pitch palette (Prussian-ink dark slate bookends framing a warm architectural paper interior with ember orange and alpine green registers). |
| Template Reuse Scope | style |
| Required Coverage | 2024 EU contraction (-21% EU, ~-50% DE) vs 2025 rebound (+11% EU, +55% DE H1, +34% UK MCS) and US Sec. 25C sunset; UK installer gap (3k → 27k → 62k) with Nesta ICP nuance (41% staffing barrier for 6+-staff firms vs 41% demand overall, 81% hiring); explicit Illustrative labeling on all Heatline company/product/team/traction/financial claims; zero internal F0xx fact ID leaks anywhere in slides, tables, or notes. |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: narrative
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, data-journalism
- **Visual Style Behavior**: Architectural investor-pitch visual system combining Swiss-minimal modular grid precision with publication-grade data-journalism discipline. Deep Prussian-ink slate bookends (`P01` cover and `P15` closing appendix) frame crisp warm architectural paper interior spreads (`P02`–`P14`) structured by thin hairline rules, tabular lining figures, generous margins, and restrained semantic color punctuation — ember orange reserved for gaps, bottlenecks, and decisive asks, alpine green reserved for rebounds, positive growth, and Heatline advantage — with zero ornamental clutter or repeated card dumps.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF8F4 | Warm architectural paper interior canvas (`P02`–`P14`) |
| Secondary background | #F2EFE8 | Subtle stone panel and callout surface on light pages |
| Primary | #132234 | Prussian-ink dark slate bookends (`P01`, `P15`) and primary architectural framing (`#182A40` elevated dark panel) |
| Accent | #D9622B | Ember orange highlight for primary claims, bottlenecks, and the Seed ask |
| Secondary accent | #2C6E58 | Alpine green for 2025 rebound, positive traction, and Heatline capability markers |
| Body text | #152538 | Deep Prussian ink primary typography on light paper (`#F6F3ED` crisp off-white on dark bookends) |
| Secondary text | #5B6875 | Muted slate for metadata, axes, captions, and source attributions (`#B8C4D0` on dark bookends) |
| Divider | #D8D3C8 | Clean architectural hairline borders and structural rules (`#2C4058` on dark bookends) |

## IV. Typography System

- **Title stack**: Arial
- **Body stack**: Calibri

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 38 |
| Subtitle | 24 |
| Annotation | 15 |

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| `tabler-outline/flame` | Fossil heating and boiler phase-out context |
| `tabler-outline/thermometer` | Heat-pump thermal load and retrofit performance |
| `tabler-outline/home` | Residential building and household heating |
| `tabler-outline/building` | Multi-crew installation branch or company |
| `tabler-outline/users` | Field installation crews and workforce pool |
| `tabler-outline/user-plus` | Hiring, apprentice pairing, and reskilling |
| `tabler-outline/tool` | Technical site installation and engineering craft |
| `tabler-outline/calendar` | Multi-month capacity planning and scheduling |
| `tabler-outline/clock` | Lead time, CAC payback, and cash runway |
| `tabler-outline/shield-check` | DNO/BUS grant gating and compliance verification |
| `tabler-outline/checklist` | Site survey and commissioning workflow gates |
| `tabler-outline/chart-bar` | Financial modeling and cohort metrics |
| `tabler-outline/trending-up` | Market rebound and Live ARR growth |
| `tabler-outline/coin` | ACV, gross margin, and capital allocation |
| `tabler-outline/school` | OEM training academy distribution channel |
| `tabler-outline/truck` | Trade wholesaler referrals and field fleet |
| `tabler-outline/map-pin` | UK and DACH geographic deployment focus |
| `tabler-outline/target` | ICP focus, SOM share, and Series A gates |
| `tabler-outline/alert-triangle` | Diligence risks and operational constraints |
| `tabler-outline/database` | Capacity ledger and system of record |
| `tabler-outline/scale` | Policy divergence and regulatory mandate |
| `tabler-outline/file-check` | Public evidence ledger and MCS certification |
| `tabler-outline/award` | Domain expertise and certification standards |
| `tabler-outline/flag` | Seed funding and hiring milestone gates |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | `chart/column_chart` | 2024 contraction vs 2025 European heat-pump rebound (YoY %) |
| P06 | chart | `chart/line_chart` | Illustrative quarterly Live ARR progression (Q3 2024 – Q2 2026) |
| P07 | chart | `chart/waterfall_chart` | Illustrative per-branch annual unit economics bridge (£16.0k ACV to £13.3k gross margin) |
| P09 | table | `table/comparison_matrix` | Honest four-category competitive matrix across buyer criteria |
| P12 | chart | `chart/stacked_bar_chart` | Illustrative 24-month cohort ARR build to £3.20M across 180 branches |
| P13 | chart | `chart/donut_chart` | Illustrative £4.2M Seed capital allocation across Engineering, GTM, and Ops |
| P14 | table | `table/record_table` | Verified public evidence ledger citing primary external sources |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_heatpump_dawn.jpg | Dark residential heat-pump outdoor unit against brick wall in warm dawn light | adaptive | user | Existing |
| problem_installer_yard.jpg | Heat-pump units stacked on pallets outside an installer depot with parked trade vans | adaptive | user | Existing |
| solution_site_survey.jpg | Heating engineer calibrating copper manifold pipes beside a hot-water cylinder | adaptive | user | Existing |
| gtm_regional_crews.jpg | Aerial view of dense European brick terraced homes with slate roofs | adaptive | user | Existing |

## IX. Content Outline

### Part 1: Market Inflection & Capacity Bottleneck

#### Slide 01 - Heatline: Capacity Operating System for Europe's Heat-Pump Rollout

- **Audience move**: Orient seed investors immediately to the thesis, funding round, UK & DACH scope, and strict illustrative company disclosure.
- **Relationships**: none
- **Rhythm**: anchor
- **Title**: Heatline: Capacity Operating System for Europe's Heat-Pump Rollout
- **Core message**: Raising £4.2M Seed to execute a 24-month UK & DACH plan solving Europe's residential heat-pump installer capacity bottleneck.
- **Cover impact**: Full-bleed dawn residential heat-pump photograph (`cover_heatpump_dawn.jpg`) under a wide translucent Prussian-ink scrim on the left, pairing architectural display typography and an ember rule with an explicit bottom disclosure stating Heatline is an illustrative company backed by verified public market data.
- **Images (binding)**: `cover_heatpump_dawn.jpg`
- **Content**: Title "Heatline" with subtitle "Capacity Operating System for Europe's Heat-Pump Rollout"; Seed round strip "Raising £4.2M Seed · 24-Month UK & DACH Plan · Q3 2026"; Explicit epistemic disclosure badge ("Illustrative Company Case · External Market & Policy Data Verified from Public Sources"). Data class: scenario (company/round terms).
- **Composition**: Dark Prussian-ink (`#132234`) full-bleed photographic cover with translucent left scrim keeping the heat pump and dawn brick highlight crisp on the right; bottom horizontal dark metadata strip with ember accent marker.

#### Slide 02 - Europe's 2025 Rebound and Legislated Demand Floor Shift Focus Away from the US

- **Audience move**: Prove why now with an honest two-year trajectory — showing both the 2024 European trough and the 2025 rebound alongside the EU vs US policy split.
- **Relationships**: contrast (2024 contraction vs 2025 rebound; EU/UK legislated floor vs US Sec. 25C sunset)
- **Rhythm**: dense
- **Title**: Europe's 2025 Rebound and Legislated Demand Floor Split from the US
- **Core message**: After a historic 21% European contraction in 2024, 2025 sales rebounded +11% (Germany H1 +55%, UK +34%) as EU EPBD mandates lock in demand through 2040 while US Sec. 25C credits expire.
- **Native-ready**: `market-rebound-chart=yes`
- **Content**: Signed YoY sales change column chart contrasting 2024 contraction (Germany approx. -50%, France -25%, Europe -21%, Global -1%) against 2025 rebound (Europe +11% — first growth since 2022 and first year outselling gas boilers, UK MCS +34% passing 250k certified installs in Feb 2026, Germany H1 +55%; Global -2%). Right policy panel contrasting EU EPBD Art. 17(15) fossil-boiler subsidy ban (1 Jan 2025) & 2040 phase-out plans + UK BUS £7,500 grant (£661.3M paid across 93,364 redeemed vouchers to Jul 2026; 43% of 2025 UK installs) vs US Sec. 25C residential tax credit sunset after 31 Dec 2025 (despite 2024 US +15% growth). Headroom note: <15% of global building heating met; EU stock nearly doubles by 2035. Fact IDs: F001, F002, F003, F004, F005, F006, F007, F008, F009, F011, F013, F014, F015, F017, F018, F034.
- **Composition**: Warm paper (`#FAF8F4`) 62/38 asymmetric split — native zero-crossing column chart on the left, structured policy-divergence column on the right with crisp hairline rules and architectural arrow presets.

#### Slide 03 - Installer Capacity — Not Hardware Supply — Constrains Growing Multi-Crew Firms

- **Audience move**: Reframe deployment friction from consumer demand to skilled installer capacity while honestly preserving the Nesta ICP nuance.
- **Relationships**: order (UK workforce ramp 3k → 27k → 62k); contrast (overall installer demand concern vs 6+-staff ICP staffing bottleneck)
- **Rhythm**: dense
- **Title**: Installer Capacity Constrains Scaling Firms Across the UK and EU
- **Core message**: UK heat-pump engineers must scale from ~3,000 to 27,000 by 2028 and 62,000 by 2035; among scaling 6+-staff firms, 41% cite staffing as their #1 barrier and 81% plan to hire within 12 months.
- **Images (binding)**: `problem_installer_yard.jpg`
- **Content**: Left visual column with `problem_installer_yard.jpg` showing palletized outdoor units waiting beside parked vans, paired with EU-wide bottleneck anchors (EC: 750,000 more installers needed and ≥50% of existing installers require reskilling; EHPA: 500,000 skilled FTEs by 2030 vs ~117k employed, 37% in manufacturing). Right analytical column showing UK trajectory (3,000 engineers → 27,000 by 2028 → 62,000 by 2035; 5,000–7,000 trained/yr) and Nesta survey of 345 UK installers: explicitly distinguishing overall trade responses (41% lack of customer demand vs 30% staffing) from Heatline's 6+-staff multi-crew ICP where staffing rises to 41% (#1 constraint) and 81% expect to hire in 12 months. Fact IDs: F020, F022, F023, F027, F028, F029, F030, F031, F032.
- **Composition**: Left framed documentary photograph (`problem_installer_yard.jpg`) + EU macro strip; right architectural step-up chevron progression (3k → 27k → 62k) above a clean side-by-side ICP nuance panel.

### Part 2: Product, Architecture & Commercial Proof

#### Slide 04 - Heatline Unifies Multi-Month Crew Capacity, Reskilling Pairing, and Grant Gates

- **Audience move**: Show how Heatline solves a multi-month resource-and-compliance scheduling problem rather than same-day van dispatch.
- **Relationships**: link (Site Survey → DNO/BUS Gate → Crew & Apprentice Pairing → MCS Commissioning)
- **Rhythm**: breathing
- **Title**: Heatline Schedules Multi-Month Crew Capacity Around Reskilling and Grant Gates
- **Core message**: Instead of day-level job dispatch, Heatline couples multi-month installer allocation, apprentice-to-lead reskilling ratios, and DNO/BUS grant gates into one operating schedule.
- **Images (binding)**: `solution_site_survey.jpg`
- **Content**: Three interlocking operating modules (Illustrative product architecture): (1) Multi-Month Capacity Horizon — sequences 8-to-16-week heat-loss surveys, kit lead times, and multi-trade crews (plumbing + electrical); (2) Reskilling & Supervision Pairing — enforces lead-engineer to newly trained/reskilled installer ratios aligned with Europe's ≥50% reskilling wave; (3) Compliance & Grant Gating — blocks crew lock-in until DNO G98/G99 approval and UK BUS £7,500 voucher / DACH subsidy milestones clear, preventing idle van days. Paired with framed engineer field photo (`solution_site_survey.jpg`) and crisp before/after operational contrast. Fact IDs: F015, F020, F029. Data class: scenario (product architecture).
- **Composition**: Asymmetric editorial split — structured 3-layer workflow diagram with Office preset modules and bound connectors on the left (62%), square engineer photo (`solution_site_survey.jpg`) with architectural crop frame and key operational payoff metric on the right (34%).

#### Slide 05 - Bristol South Capacity Ledger Turns Fragmented Gates Into an 8-Week Operating Plan

- **Audience move**: Give investors concrete visual proof of how the product actually works in a live branch environment (explicitly labeled illustrative).
- **Relationships**: order (W1–W8 timeline sequence); link (Survey → DNO → BUS → Install → MCS gate dependencies)
- **Rhythm**: dense
- **Title**: Product View: 8-Week Bristol South Capacity Ledger (Illustrative)
- **Core message**: One branch ledger links site surveys, DNO and BUS grant gates, and certified-plus-trainee crew pairings across an 8-week rolling horizon.
- **Content**: Editable native vector product blueprint of the "Bristol South Branch · Weeks 1–8 Capacity Ledger (Illustrative Product View)": top gate legend bar (Survey Complete, DNO Approved, BUS £7.5k Voucher Cleared, Crew Locked, MCS Sign-Off); four active residential retrofit rows (Clifton Terrace 9kW ASHP, Redland Semi 12kW + Cylinder, Bedminster Victorian 8kW, Totterdown Off-Grid 11kW + £1.5k uplift) showing horizontal week bars, diamond compliance gate markers, crew lead + trainee pairing tags, and an automated constraint alert ("Job #408 held at W5 pending DNO G99 — Crew B auto-rebalanced to Redland"); bottom utilization bar contrasting 84% planned crew utilization vs 61% spreadsheet baseline (Illustrative). Fact IDs: F015, F016. Data class: scenario (product ledger and utilization figures).
- **Composition**: Full-width architectural native vector interface blueprint framed cleanly in Prussian ink and warm paper, using Office presets (`homePlate`, `diamond`, `snip1Rect`) and bound connectors for gate dependencies, zero tables.

#### Slide 06 - Illustrative Live ARR Grew 3.4× YoY to £540k, Separated Cleanly from Pilots & Pipeline

- **Audience move**: Demonstrate early commercial pull with investor-grade accounting discipline separating Live ARR from unpaid/paid pilots and pipeline.
- **Relationships**: order (quarterly ARR progression Q3 2024 – Q2 2026); contrast (contracted Live ARR vs non-ARR pilots and pipeline)
- **Rhythm**: dense
- **Title**: Live ARR Reached £540k (3.4× YoY), Strictly Separated from Pilots (Illustrative)
- **Core message**: Thirty-four live branches generate £540k in contracted annual recurring revenue (3.4× YoY), tracked separately from 11 active pilots and £420k in qualified pipeline.
- **Native-ready**: `quarterly-arr-chart=yes`
- **Content**: Native zero-based unbroken line chart of Quarterly Live ARR (Illustrative, £k): Q3 24 £45k, Q4 24 £80k, Q1 25 £115k, Q2 25 £159k, Q3 25 £220k, Q4 25 £305k, Q1 26 £415k, Q2 26 £540k (3.4× YoY from Q2 25 £159k), marking the Q2 25 UK BUS compliance-gate launch inflection. Right evidence sidebar clearly separating two visual tiers: Contracted Live Base (34 live branches, £15.9k avg ACV, 112% illustrative NRR) vs Non-ARR Forward Indicators (11 active pilot branches in 60-day rollout; £420k qualified pipeline — excluded from ARR). Explicit metric definition footer: Live ARR = annualized recurring contract value of billing, production branches (excludes pilots, LOIs, and setup fees). Data class: scenario (all Heatline traction metrics).
- **Composition**: Wide left native line chart (64%) with zero-based Y axis and inflection callout; right two-tier vertical sidebar separating Solid Live ARR metrics (alpine green accent) from Dashed/Muted Pilot & Pipeline box (slate border).

#### Slide 07 - Per-Branch Unit Economics Deliver 83% Gross Margin and 7.4-Month Payback

- **Audience move**: Prove the SaaS economic engine with transparent bottom-up bridge arithmetic rather than asserted margin percentages.
- **Relationships**: order (ACV bridge down to Annual Gross Margin); link (Gross Margin & CAC → 7.4-month Payback)
- **Rhythm**: dense
- **Title**: Each Branch Delivers £13.3k Gross Margin (83%) and 7.4-Month Payback (Illustrative)
- **Core message**: At £16.0k list ACV per multi-crew branch, low variable hosting and onboarding costs yield £13.3k annual gross margin (83%) and recover £8.2k blended CAC in 7.4 months.
- **Native-ready**: `unit-economics-waterfall=yes`
- **Content**: Native ChartEx waterfall bridge per active branch per year (Illustrative): Starting Annual ACV £16.0k → Solver & Cloud Compute -£0.9k → DNO/BUS Compliance APIs -£0.7k → Onboarding & Crew-Sync Support -£1.1k → Annual Gross Margin £13.3k (83.1%). Right economics column displaying Blended CAC £8.2k, Monthly Gross Margin £1,108, native OMML payback equation (`Payback = £8.2k / (£13.3k / 12) = 7.4 mo`), conservative 5-year LTV £66.5k (8.1× LTV:CAC), and explicit pricing anchor disclosure referencing Jobber's published $49–$499/mo small-trade list pricing as small-crew baseline while Heatline prices per multi-crew branch. Fact IDs: F033. Data class: scenario (Heatline ACV, COGS, CAC, payback, LTV).
- **Composition**: Left native ChartEx `waterfall_chart` (58%); right crisp architectural calculation stack featuring a native OMML formula strip, three KPI tiles, and a muted pricing-anchor footnote.

### Part 3: Market, Competition & Go-to-Market

#### Slide 08 - Bottom-Up UK & DACH Sizing Yields a £460M SAM and £46M 5-Year SOM

- **Audience move**: Show an auditable bottom-up market derivation rooted in public European workforce numbers, not top-down TAM bubbles.
- **Relationships**: parent (European Workforce TAM → UK + DACH 6+-Staff SAM → 10% 5-Year SOM → 24-Month Seed Target)
- **Rhythm**: dense
- **Title**: Bottom-Up UK & DACH Sizing Reaches £460M SAM and £46M SOM
- **Core message**: Grounded in EC, EHPA, and Nesta workforce targets, 28,750 multi-crew branches across UK and DACH create a £460M SAM at £16k illustrative ACV and a £46M SOM at 10% share.
- **Content**: Structured 4-tier architectural step-down derivation (visual funnel/blocks — no table): (1) Europe 2030 Workforce Anchor (Public): 500k skilled FTEs (EHPA) / 750k new EU installers (EC) supporting 2.34M EU installs in 2025 scaling toward 7M/yr → ~65,000 multi-crew branches (~£1.04B TAM at £16k illustrative ACV); (2) UK + DACH SAM (ICP 6+ Staff): 28,750 target multi-crew branches (~6,750 UK scaling toward 62k engineers + ~22,000 DACH) × £16k ACV = £460M SAM; (3) 5-Year SOM (10% Capture): 2,875 branches × £16k ACV = £46M SOM; (4) 24-Month Seed Plan: 180 live branches (0.6% of SAM) → £3.2M ARR. Explicit separation banner distinguishing Public Workforce Inputs from Illustrative Pricing & Capture Assumptions (referencing Jobber $49–$499/mo list anchor solely as market context). Fact IDs: F020, F021, F022, F024, F027, F028, F033. Data class: scenario (branch conversion assumptions, £16k ACV, SAM/SOM totals).
- **Composition**: Left-to-right or top-to-bottom tapered architectural step-down blocks (`trapezoid` / `snip1Rect` presets + bound connectors) paired with a crisp right-side "Public Inputs vs Illustrative Assumptions" audit sidebar.

#### Slide 09 - General Field-Service Tools Dispatch Days; Heatline Plans Multi-Month Capacity

- **Audience move**: Earn diligence trust by naming where spreadsheets, small-trade FSM, and enterprise suites genuinely win — and isolating Heatline's structural wedge.
- **Relationships**: contrast (four tool categories across five buyer criteria)
- **Rhythm**: dense
- **Title**: Incumbents Dispatch Daily Jobs; Heatline Plans Multi-Month Crew Capacity
- **Core message**: Spreadsheets win on cost, small-trade FSM wins on 1–5 person dispatch, and enterprise FSM wins on utility ERP — leaving multi-month heat-pump capacity and grant gating unserved.
- **Native-ready**: `competition-matrix=yes`
- **Content**: Clean, breathable 5-column × 5-row native semantic comparison matrix (`Category`, `Target Fit & Pricing Basis`, `Multi-Month Capacity & Reskilling`, `DNO / BUS Grant Gating`, `Where It Genuinely Wins`): (1) Spreadsheets & Whiteboards — £0 license, manual ad-hoc, none, zero upfront cost & instant familiarity; (2) Small-Trade Dispatch (e.g., Jobber) — transparent per-seat ($49–$499/mo + $29/user public list), daily dispatch only, none, fast quoting & invoicing for 1–5 person crews; (3) Enterprise FSM Suites — custom quote (unlisted public pricing), complex ERP dispatch without HP reskilling, custom IT build only, 100+ technician utility fleets & ERP billing; (4) Heatline (Illustrative) — £16k/yr per branch (6–50 staff), native 8–16 wk crew + trainee pairing, built-in DNO/BUS/MCS workflow gates, scaling heat-pump firms constrained by skilled headcount. Fact IDs: F020, F026, F029, F033. Data class: scenario (Heatline row).
- **Composition**: Single commanding full-width native semantic table with generous row padding, alpine-green accent highlight on the Heatline row, and a concise bottom takeaway rule.

#### Slide 10 - Partner-Led Distribution Captures Hiring Installers Through Three Repeatable Channels

- **Audience move**: Show how Heatline reaches 6+-staff installers efficiently at £8.2k CAC by embedding where engineers train and buy kit.
- **Relationships**: membership (three acquisition channels summing to 100% of branch adds)
- **Rhythm**: breathing
- **Title**: Partner Channels Capture Hiring Installers Where They Train and Source Kit
- **Core message**: OEM training academies (48%) and trade wholesaler referrals (30%) deliver 78% of new branches alongside targeted outbound (22%) aimed at the 81% of 6+-staff firms hiring.
- **Images (binding)**: `gtm_regional_crews.jpg`
- **Content**: Three channel blocks with share, mechanism, and illustrative channel economics: (1) OEM Training Academies — 48% of new branches, embedded during installer accreditation/reskilling cohorts, £6.4k illustrative CAC, 38-day cycle; (2) Trade Wholesaler Referrals — 30% of new branches, co-sold with heat-pump kit & cylinder credit lines, £7.9k illustrative CAC, 44-day cycle; (3) Targeted 6+-Staff Outbound — 22% of new branches, MCS-registry & hiring-signal prospecting aligned with Nesta's 81% hiring intent among 6+-staff firms, £12.5k illustrative CAC, 62-day cycle. Paired with portrait aerial photo of European terraced housing density (`gtm_regional_crews.jpg`). Fact IDs: F030, F031, F034. Data class: scenario (channel shares, CACs, cycles).
- **Composition**: Left 3-tier horizontal channel flow using crisp Office chevron/bar indicators and synced icons (62%), right tall architectural photo frame (`gtm_regional_crews.jpg`, 4:5 portrait fit) with blended CAC callout footer.

### Part 4: Team, Financials & The Seed Ask

#### Slide 11 - Founding Team Pairs UK Heating Operations, German Solver Engineering, and Trade Channels

- **Audience move**: Build confidence in founder-market fit across both UK and DACH without title inflation or logo walls (explicitly illustrative).
- **Relationships**: membership (three complementary founding pillars covering Ops, Optimization Tech, and Distribution)
- **Rhythm**: breathing
- **Title**: Founding Team Combines UK Ops, German Solver Tech, and Trade Channels (Illustrative)
- **Core message**: Three illustrative domain founders bring direct experience running UK multi-crew heating branches, building German industrial scheduling solvers, and scaling European HVAC trade partnerships.
- **Content**: Three equal-weight editorial founder columns (all explicitly marked Illustrative Profiles): (1) Claire Bennett — Co-Founder & CEO (UK Heating Ops): 11 years scaling regional UK domestic heating & MCS retrofit branches from 8 to 45 engineers; earned insight from managing DNO delays and trainee crew ratios firsthand; (2) Dr. Lukas Weber — Co-Founder & CTO (German Optimization Engineering): 9 years leading constraint-programming & workforce-scheduling engines in Munich manufacturing and energy logistics; (3) Henrik Lindholm — Co-Founder & Commercial Lead (Trade Distribution): 10 years running UK & DACH OEM installer-academy programs and wholesale partner networks across 600+ trade accounts. Bottom strip noting 10-person seed-ready core team (London & Munich) plus 2 installer-owner design advisors. Data class: scenario (all team bios and headcount).
- **Composition**: Open architectural three-column layout separated by crisp vertical hairlines (no heavy boxed cards), geometric monogram/role headers with synced `tabler-outline` icons, and a clean bottom team-footprint bar.

#### Slide 12 - Cohort Build Reaches £3.2M ARR Across 180 Branches in 24 Months, With Explicit Risk Mitigations

- **Audience move**: Show driver-led 24-month financial trajectory alongside the three hardest diligence risks and concrete mitigations.
- **Relationships**: order (Q2 26 actual → Q2 28 projected cohort build); contrast (diligence risks paired with operational mitigations)
- **Rhythm**: dense
- **Title**: 24-Month Plan Scales to £3.2M ARR Across 180 Branches With Managed Risks (Illustrative)
- **Core message**: Expanding from 34 UK branches to 125 UK + 55 DACH branches drives £3.20M projected ARR by Q2 2028, backed by explicit mitigations for policy, churn, and enterprise-entry risks.
- **Native-ready**: `arr-cohort-chart=yes`
- **Content**: Left native stacked bar chart (`£M` ARR, zero-based, clearly marking Q2 26 Actual vs Q4 26–Q2 28 Projected): Q2 26 Actual £0.54M (UK Core £0.54M, 34 br); Q4 26 Proj. £1.10M (UK £0.96M + DACH £0.08M + Add-on £0.06M, 65 br); Q2 27 Proj. £1.82M (UK £1.36M + DACH £0.32M + Add-on £0.14M, 105 br); Q4 27 Proj. £2.62M (UK £1.76M + DACH £0.64M + Add-on £0.22M, 150 br); Q2 28 Proj. £3.20M (UK £2.00M [125 br] + DACH £0.88M [55 br] + Compliance/Academy Add-on £0.32M = 180 branches). Right Diligence Risk Matrix (3 structured risk → mitigation pairs): (1) Subsidy Volatility — mitigated by dual UK + DACH footprint under EU EPBD 2040 mandate and non-grant retrofit demand; (2) Trade Onboarding Friction — mitigated by OEM academy rollout and 14-day spreadsheet import; (3) Enterprise FSM Moving Down-Market — mitigated by deep MCS/DNO/BUS workflow locks and multi-month reskilling solver. Fact IDs: F013, F014, F015. Data class: scenario (all Heatline projections).
- **Composition**: 58/42 architectural split — native stacked bar chart on left with actual/projected divider annotation; three crisp risk→mitigation architectural rows with ember warning icons and alpine-green mitigation tags on right.

#### Slide 13 - Raising £4.2M Seed for 24-Month Runway to Series A Readiness

- **Audience move**: Deliver one unmistakable fundraising ask tying exact capital allocation directly to verifiable Series A milestone gates.
- **Relationships**: membership (50% Eng / 30% GTM / 20% Ops capital allocation); order (M6 → M12 → M18 → M24 milestone gates)
- **Rhythm**: anchor
- **Title**: Raising £4.2M Seed for 24-Month Runway to £3.2M ARR (Illustrative)
- **Core message**: £4.2M funds 24 months of UK & DACH expansion — 50% Engineering & Solver, 30% GTM, 20% Ops & Buffer — unlocking Series A metrics at 180 branches and £3.2M ARR.
- **Native-ready**: `seed-allocation-chart=yes`
- **Content**: Commanding Prussian-ink focal Ask monolith ("£4.2M Seed Round · 24-Month Runway · Q3 2026 – Q2 2028 · Illustrative") paired with a native donut chart of capital allocation: Engineering & Capacity Solver 50% (£2.10M), UK & DACH Go-to-Market 30% (£1.26M), Operations, Compliance & 4-Month Buffer 20% (£0.84M). Bottom Series A Milestone Gates strip (4 stepped architectural chevrons): M6 — 65 branches / £1.1M ARR & first 5 DACH pilots; M12 — 105 branches / £1.8M ARR & 3 OEM academy agreements; M18 — 150 branches / £2.6M ARR & <8-mo CAC payback held; M24 — 180 branches / £3.2M ARR & Series A data room ready. Data class: scenario (round terms and milestones).
- **Composition**: Warm architectural paper (`#FAF8F4`) with a bold Prussian-ink (`#132234`) left Ask anchor monolith + center-right native `donut_chart` with direct allocation callouts + full-width bottom 4-stage chevron milestone bar.

### Part 5: Diligence Appendices

#### Slide 14 - Appendix A · Public Evidence Ledger

- **Audience move**: Provide partners and IC analysts a clean, verifiable audit table of every public market, policy, and workforce statistic cited in the deck.
- **Relationships**: membership (8 verified public evidence rows mapped to primary source and period)
- **Rhythm**: dense
- **Title**: Appendix A · Public Evidence Ledger
- **Core message**: Every external market, policy, workforce, and pricing-anchor claim in the deck traces directly to published IEA, European Commission, EHPA, Nesta, Ofgem, MCS, IRS, or Jobber records.
- **Native-ready**: `public-evidence-ledger=yes`
- **Content**: Clean, breathable 4-column × 8-row native semantic record table (`Domain & Claim`, `Verified Metric`, `Primary Source`, `Period / Date`) with ZERO internal fact IDs (`F0xx`): (1) EU Market Inflection — 2024 -21% (DE ~-50%, FR -25%) → 2025 +11% (DE H1 +55%), outsold gas boilers — IEA Global Energy Review 2025 & 2026; (2) Global Demand & Headroom — <15% building heating met; EU >20% capacity share, stock ~2× by 2035 — IEA Heat Pump Monitor 2026; (3) EU Regulatory Floor — Fossil-boiler subsidies end 1 Jan 2025 (Art. 17(15)); full phase-out by 2040 — European Commission EPBD; (4) UK BUS Grants & MCS — £7,500 grant (+£1,500 off-grid to Mar 2027); £661.3M paid (93,364 vouchers); >250k installs (+34% in 2025, 43% BUS) — GOV.UK, Ofgem (Jul 2026) & MCS (Feb 2026); (5) US Policy Reversal — 2024 sales +15%, but Sec. 25C credit ended after 31 Dec 2025 — IEA 2025 & IRS (Public Law 119-21); (6) EU Workforce Bottleneck — 750k more installers needed & ≥50% reskilled; EHPA 500k FTEs by 2030 (vs ~117k) — European Commission & EHPA; (7) UK Installer Gap & ICP — ~3k → 27k (2028) → 62k (2035); 345-firm survey: 41% demand overall vs 41% staffing & 81% hiring in 6+-staff firms — Nesta (2022–2023); (8) Small-Trade Software Anchor — Published list plans $49–$499/mo (1–5 users) + $29/extra user — Jobber Public Pricing (Sep 2026). Fact IDs: F001–F034.
- **Composition**: Crisp warm architectural paper (`#FAF8F4`) with one spacious full-width native semantic record table (`8` data rows + header) and an explicit bottom verification note separating public ledger rows from illustrative Heatline metrics.

#### Slide 15 - Appendix B · Capital Hiring Gates & Fixed Metric Definitions

- **Audience move**: Close the diligence pack with disciplined headcount gating and immutable deck-wide metric definitions on a high-contrast architectural closing spread.
- **Relationships**: order (M1–M6 → M7–M12 → M13–M24 hiring gates); membership (six fixed deck-wide metric definitions)
- **Rhythm**: anchor
- **Title**: Appendix B · Capital Hiring Gates & Metric Definitions
- **Core message**: Headcount scales from 10 to 26 FTE only behind verified ARR and branch milestones, governed by fixed deck-wide metric definitions and explicit illustrative boundaries.
- **Content**: Top band — 3 structured hiring-gate architectural cards (Illustrative, no table): Gate 1 (M1–M6, 10 → 14 FTE, +4 Eng/Product: DACH compliance rules & solver v2, gated on 65 live branches); Gate 2 (M7–M12, 14 → 20 FTE, +4 GTM / +2 Eng: Munich commercial lead & OEM academy integrations, gated on £1.8M ARR & 3 OEM partners); Gate 3 (M13–M24, 20 → 26 FTE, +4 GTM/CS / +2 Ops: DACH branch onboarding & Series A readiness, gated on £2.6M ARR & <8-mo payback). Bottom band — 6 compact metric-definition architectural cards (2×3 structured visual grid, no table): Live ARR (annualized billing production branches only; excludes pilots/LOIs), ACV (£16.0k annual multi-crew branch list price), Gross Margin (83% = ACV less cloud compute, API & onboarding COGS), CAC Payback (7.4 mo = £8.2k CAC ÷ £1,108 monthly GM), SAM / SOM (bottom-up UK+DACH 6+-staff branch count × £16k ACV), Disclosure Boundary (Heatline metrics illustrative; public facts cited in Appendix A). Closing footer strip: "Heatline · Seed Round Diligence Pack · Q3 2026". Data class: scenario (hiring plan and Heatline definitions).
- **Composition**: Dark Prussian-ink closing bookend (`#132234` canvas, `#182A40` elevated panels, `#2C4058` hairlines, ember `#D9622B` gate arrows, crisp `#F6F3ED` typography) — zero tables, balanced top 3-phase hiring chevron band + bottom 2×3 metric definition cards + authoritative closing footer.

## Forbidden

- Printing internal fact IDs (`F001`–`F099`) or source filenames in any slide SVG, table cell, or speaker note (user)
- Presenting illustrative Heatline company, product, team, traction, or financial metrics without explicit Illustrative labeling or mixing contracted Live ARR with pilots, pipeline, or projections (user)
- Presenting UK installer staffing shortage as the top barrier for all installers without preserving the 41% overall customer-demand nuance from Nesta's 345-firm survey (user)
- Generating new AI images or editing files outside `/root/ppt-master/projects/18_rebuild_heatline_seed_pitch_20261225` (user)
- Exceeding 2 full-width native tables across the 15-slide deck (user)
