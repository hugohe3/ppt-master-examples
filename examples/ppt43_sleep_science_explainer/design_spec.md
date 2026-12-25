<!-- ppt-master-schema: design-spec/v1 -->
# Why Do We Sleep? — Sleep Science Explainer (4:3) - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Why Do We Sleep? — Sleep Science Explainer |
| Canvas Format | PPT 4:3 (1024×768) |
| Outline Mode | planned |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | Curious non-specialist adult readers and public-science lecture audiences seeking an accurate, approachable grasp of sleep biology |
| Communication Intent | Explain how sleep is regulated, structured overnight, and linked to health and cognition while rigorously separating settled consensus, working models, rare genetic exceptions, and active scientific debates |
| Desired Audience Outcome | Viewers can explain Process S and Process C, decode overnight sleep cycles and caffeine half-life, question common sleep myths with lab evidence, and judge new sleep headlines by scientific certainty |
| Core Message / Ask / Action | Adults need 7 or more hours of sleep nightly — roughly one-third of life — driven by two interacting biological systems; protect sleep duration and timing while staying honest about what neuroscience still debates |
| Delivery Context | Public-science lecture and standalone 4:3 visual explainer for screen or projector |
| Artifact Afterlife | Self-paced public-science reference deck with clickable primary institutional sources |
| Content Divergence | balanced |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Template Application | Adopt the installed `science-explainer` Style workspace (instructional progression from familiar ground through visual analogy with explicit breaking points, clear direct-labeled evidence, and transparent four-tier epistemic honesty) in flat slide-local `paper-cut` composition with no structured Master/Layout roster |
| Template Reuse Scope | style |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user requested |
| Custom Animations | enabled — user requested |
| Narration Audio | disabled — default |
| Required Coverage | NHLBI age-based sleep duration guidelines and AASM/SRS 7+ hr adult consensus; CDC 2022 U.S. state sleep gap (30%–46%, U.S. scope, stable 2013–2022); Process S adenosine buildup and caffeine A2a ~5-hr half-life; Process C eyes → SCN → melatonin; Borbély two-process model with explicit analogy breaking point; N1/N2/N3/REM mix and 4–5 cycles schematic hypnogram; Rasch & Born 2013 memory consolidation; Xie 2013 vs Miao 2024 mouse brain-clearance debate; NHTSA 2017 drowsy-driving statistics with police-report undercount caveat and chronic <7 hr health risks; Depner 2019 weekend catch-up and rare UCSF DEC2 P384R mutation; four-tier scientific certainty map and clickable primary references |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 4:3 |
| viewBox | `0 0 1024 768` |

## III. Visual Theme

### Theme Style
- **Mode**: instructional
- **Visual style**: paper-cut

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FAF6EE | Warm ivory cut-paper ground for interior slides (P02–P15) |
| Secondary background | #F3ECDF | Raised cut-paper layers, recessed callouts, and alternating bands |
| Primary | #152238 | Deep twilight indigo for cover/closing ground, dark structural anchors, and high-contrast badges |
| Accent | #C85A32 | Process S terracotta/coral for homeostatic sleep pressure, caffeine alert, and NHTSA stakes |
| Secondary accent | #2B6B7C | Process C circadian teal for daylight rhythm, N2/REM architecture, and evidence links |
| Body text | #1C2A3A | Crisp slate ink for primary headings and legible body prose |
| Secondary text | #526273 | Muted slate for axis titles, source lines, qualifiers, and captions |
| Divider | #DDD4C4 | Soft warm-paper cut seams and subtle structural hairlines |

> Semantic supporting tones within the same cut-paper palette (used consistently across charts, stages, and cover highlights): Warm Gold `#C68B2C` (cover luminous gold `#E3A84B`), Muted Sage `#4F8A70`.

## IV. Typography System

- **Title stack**: Calibri
- **Body stack**: Calibri

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 20 |
| Title | 34 |
| Subtitle | 22 |
| Annotation | 15 |

## VI. Icon Usage Specification

- **Primary bundled library**: phosphor-duotone

| Icon Path | Meaning |
| --- | --- |
| `phosphor-duotone/moon-stars` | Nighttime sleep, melatonin onset, darkness cues |
| `phosphor-duotone/sun` | Morning daylight signal and circadian phase |
| `phosphor-duotone/sun-horizon` | Dawn/dusk light transitions |
| `phosphor-duotone/clock` | Duration, 24-hour cycle, timing |
| `phosphor-duotone/coffee` | Caffeine intake and A2a receptor blockade |
| `phosphor-duotone/brain` | Neural activity, slow-wave sleep, cognition |
| `phosphor-duotone/bed` | Adult sleep need and nightly rest |
| `phosphor-duotone/car` | Drowsy-driving crash risk |
| `phosphor-duotone/warning` | Health risk, caveat, analogy breaking point |
| `phosphor-duotone/scales` | Active scientific debate and weighing evidence |
| `phosphor-duotone/seal-check` | Settled scientific consensus |
| `phosphor-duotone/book-open-text` | Primary public-science literature and references |
| `phosphor-duotone/shield-check` | Evidence-backed protective habit |
| `phosphor-duotone/lightbulb` | Key takeaway or core explanatory insight |
| `phosphor-duotone/flask` | Controlled laboratory experiment |
| `phosphor-duotone/eye` | Retinal light sensing to the SCN |
| `phosphor-duotone/pulse` | EEG brain-wave oscillations and sleep stages |
| `phosphor-duotone/heart` | Cardiovascular and metabolic health |
| `phosphor-duotone/arrow-up-right` | External primary-source hyperlink |
| `phosphor-duotone/dna` | Rare genetic variation (DEC2 P384R) |
| `phosphor-duotone/hourglass-high` | Accumulating homeostatic sleep pressure |
| `phosphor-duotone/waves` | Slow-wave delta activity and daily tide |
| `phosphor-duotone/alarm` | Wake schedule and sleep window |
| `phosphor-duotone/battery-low` | Sleep deprivation and fatigue debt |
| `phosphor-duotone/microscope` | Experimental animal/cellular evidence |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | `chart/horizontal_bar_chart` | NHLBI recommended daily sleep hours across six life stages |
| P03 | chart | `chart/column_chart` | CDC 2022 U.S. adult short-sleep prevalence (<7 hr) across states and groups |
| P05 | chart | `chart/line_chart` | Caffeine ~5-hour half-life exponential decay from 100% intake |
| P08 | chart | `chart/donut_chart` | Adult overnight sleep stage proportions (N1 5%, N2 45%, N3 25%, REM 25%) |
| P13 | table | `table/comparison_matrix` | Common sleep myths contrasted with controlled laboratory evidence |
| P14 | table | `table/record_table` | Four-tier scientific certainty map separating consensus, models, rare exceptions, and active debate |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_sleep_night.jpg | Deep twilight cut-paper hills with warm crescent moon and stars | adaptive | user | Existing |
| circadian_clock_cut.png | 24-hour cut-paper sun-and-moon dial around a central sage SCN rosette | no-crop | user | Existing |
| memory_transfer_cut.png | Cut-paper sagittal brain showing central hippocampus and layered neocortex | no-crop | user | Existing |

## IX. Content Outline

### Part 1: Familiar Ground & The Sleep Gap

#### Slide 01 - Why Do We Sleep?
- **Audience move**: Step into a familiar nightly ritual and realize how much of human life depends on sleep.
- **Relationships**: Four-part narrative roadmap ordered from scale and mechanisms to overnight architecture and evidence limits.
- **Rhythm**: anchor
- **Title**: Why Do We Sleep?
- **Core message**: Recommended adult sleep of 7–9 hours out of every 24 adds up to roughly one-third of life — not idle downtime, but essential biology.
- **Cover impact**: Full-bleed cut-paper twilight nightscape (`cover_sleep_night.jpg`) with a soft indigo scrim framing the crisp title, the `7–9 hrs of every 24 ≈ 1/3 of life` scale badge, and 4 tactile roadmap pills across the lower band.
- **Images (binding)**: `cover_sleep_night.jpg`
- **Content**: Opening framing ("Giving roughly one-third of life to the dark"); arithmetic from NHLBI's 7–9 hr adult guideline (`7–9 hrs / 24 hrs ≈ 1/3`, explicitly framed as arithmetic from guidelines rather than an independent survey); 4-part roadmap pills: (1) Scale & Gap, (2) Two-Process Engine, (3) Overnight Architecture & Jobs, (4) Stakes, Myths & Certainty. Fact IDs: F002.

#### Slide 02 - Sleep Needs Across Life
- **Audience move**: See that sleep need shifts dramatically across brain development before settling at a 7-hour adult floor.
- **Relationships**: Ordered life-stage progression from infancy (4–12 months) down to adulthood (18–60 years).
- **Rhythm**: dense
- **Title**: Sleep Need Shrinks With Age — Yet Never Drops Below 7 Hours
- **Core message**: Recommended daily sleep declines from 12–16 hours in infancy to 7–9 hours in adulthood, with 7 hours marking the adult consensus floor.
- **Native-ready**: `sleep-needs-by-age=yes`
- **Content**: Native horizontal bar chart of NHLBI recommended daily sleep duration (midpoints plotted with exact range callouts directly on bars): Infants (4–12 mo) 12–16 h, Toddlers (1–2 yr) 11–14 h, Preschool (3–5 yr) 10–13 h, School Age (6–12 yr) 9–12 h, Teens (13–18 yr) 8–10 h, Adults (18–60 yr) 7–9 h. Companion highlight: AASM & SRS 2015 joint consensus establishes 7+ hours per night for optimal adult health. Fact IDs: F001, F002.

#### Slide 03 - The U.S. Sleep Gap
- **Audience move**: Feel the puzzle — if biology requires 7+ hours, why do roughly one in three U.S. adults fall short year after year?
- **Relationships**: Contrast across U.S. states and demographic groups against the shared <7-hour threshold, paired with 10-year temporal stability.
- **Rhythm**: dense
- **Title**: Roughly One in Three U.S. Adults Sleeps Less Than 7 Hours
- **Core message**: Across U.S. states in 2022, 30% to 46% of adults slept under 7 hours — a gap that barely budged over a full decade.
- **Native-ready**: `us-sleep-gap=yes`
- **Content**: Native column chart of CDC 2022 adult short-sleep (<7 hr) prevalence: Vermont (lowest state) 30%, Men 37%, Ages 45–64 39%, Hawaii (highest state) 46%. Side synthesis panels: 2013–2022 national U.S. rate stayed flat; explicit scope note that these CDC figures describe the United States (not global or non-U.S. averages). Fact IDs: F003, F016.

### Part 2: The Two-Process Biological Engine

#### Slide 04 - Process S: Adenosine Sleep Pressure
- **Audience move**: Understand the first biological push toward sleep as an accumulating chemical signal of waking brain work.
- **Relationships**: Cause-and-effect sequence from waking neural energy metabolism to extracellular adenosine accumulation and restorative clearance during sleep.
- **Rhythm**: breathing
- **Title**: Process S: Every Waking Hour Builds Adenosine Sleep Pressure
- **Core message**: As neurons spend energy while awake, extracellular adenosine builds up in regions like the basal forebrain and drops back down during restorative sleep.
- **Motion suggestion**: Author shared Morph anchor `p04_p05_adenosine_hub` representing adenosine receptors ready to transition into P05 caffeine blockade.
- **Content**: Visual schematic of waking energy metabolism → extracellular adenosine rising across 16 waking hours in basal forebrain → sleep-pressure signal peaking at bedtime → falling during restorative sleep. Plain-language definition of "homeostatic sleep pressure (Process S)" as a widely studied mediator rather than a simple toxin gauge. Fact IDs: F007.

#### Slide 05 - Caffeine Blockade & 5-Hour Half-Life
- **Audience move**: Connect an afternoon cup of coffee to evening wakefulness via receptor blockade and exponential decay.
- **Relationships**: Mechanism (A2a receptor antagonism) paired with time-dependent decay curve over 15 hours.
- **Rhythm**: dense
- **Title**: Caffeine Masks Pressure at A2a Receptors — Half Remains 5 Hours Later
- **Core message**: Caffeine does not erase adenosine; it blocks adenosine receptors (especially A2a) with an average adult half-life of roughly 5 hours.
- **Native-ready**: `caffeine-half-life=yes`
- **Motion suggestion**: Morph partner `p04_p05_adenosine_hub` receives caffeine blockade badge from P04.
- **Content**: Left/top native line chart of caffeine decay (% of original dose remaining: 0 hr = 100%, 5 hr = 50%, 10 hr = 25%, 15 hr = 12.5%; direct mark labels, 5-hr half-life intervals). Right mechanism panel: caffeine antagonizes all 4 adenosine receptor subtypes (A1, A2a, A2b, A3), with A2a most directly driving wakefulness; adenosine keeps accumulating behind the blocked receptors. Fact IDs: F006, F007.

#### Slide 06 - Process C: Daylight-Driven Circadian Clock
- **Audience move**: Meet the second sleep driver — an internal ~24-hour clock synchronized by light through the eyes.
- **Relationships**: Causal signal pathway from environmental light through retinal photoreceptors to the hypothalamic SCN and evening melatonin secretion.
- **Rhythm**: breathing
- **Title**: Process C: A Light-Driven Master Clock Sets Your Daily Rhythm
- **Core message**: The suprachiasmatic nucleus (SCN) in the hypothalamus tracks daylight through the eyes and raises melatonin as evening dims.
- **Images (binding)**: `circadian_clock_cut.png`
- **Motion suggestion**: Author shared Morph anchor `p06_p07_circadian_badge` to link Process C from P06 into the Two-Process synthesis on P07.
- **Content**: Clean, generously spaced left visual featuring `circadian_clock_cut.png` with zero-overlap callout bands on the right: (1) Eyes sense ambient daylight/darkness, (2) Hypothalamic SCN acts as the ~24-hour master pacemaker coordinating physical, mental, and behavioral rhythms, (3) Dim evening light triggers rising melatonin and sleepiness. Fact IDs: F012.

#### Slide 07 - Borbély's Two-Process Model
- **Audience move**: Synthesize Process S and Process C through a memorable visual analogy — and immediately learn where the analogy breaks down.
- **Relationships**: Interaction of two parallel processes (`Filling Tank` + `Daily Tide`) producing the sleep gate, contrasted with an explicit scientific boundary box.
- **Rhythm**: dense
- **Title**: Two Clocks, One Sleep Gate: Borbély's Two-Process Model
- **Core message**: Sleep timing emerges where rising homeostatic pressure (Process S) meets the falling phase of the circadian clock (Process C).
- **Motion suggestion**: Morph partner `p06_p07_circadian_badge` arrives from P06 into the Process C panel.
- **Content**: Visual dual-curve schematic + analogy diptych: Process S = "Filling Tank" (pressure builds all day, drains at night) + Process C = "Daily Tide" (~24-hr wave independent of prior sleep); convergence opens the night sleep window (Borbély, Daan, Wirz-Justice & Deboer, *J. Sleep Res.* 2016 reappraisal). Explicit **Where the Analogy Breaks** paper strip: Process S is not a literal weighable fluid tank — adenosine is only one well-studied mediator, and the formal model quantifies EEG slow-wave activity rather than measuring a single molecule. Fact IDs: F015, F007.

### Part 3: Overnight Architecture & Brain Functions

#### Slide 08 - Sleep Architecture Mix
- **Audience move**: Replace the idea of uniform "unconsciousness" with four distinct physiological sleep stages.
- **Relationships**: Part-to-whole composition of adult total sleep time across N1, N2, N3, and REM.
- **Rhythm**: dense
- **Title**: A Night of Sleep Splits Into Four Distinct Stages
- **Core message**: Typical adult sleep spends roughly half its time in light-to-intermediate N2 (~45%), one-quarter in deep N3 (~25%), one-quarter in REM (~25%), and ~5% in brief N1 transitions.
- **Native-ready**: `sleep-stage-mix=yes`
- **Motion suggestion**: Author shared Morph anchor `p08_p09_stage_strip` carrying the 4-stage color key cleanly into P09's overnight hypnogram.
- **Content**: Left native doughnut chart (`N1 5%`, `N2 45%`, `N3 Deep 25%`, `REM 25%`) with clean, collision-free direct callouts and open center metric ("4 Stages · 100%"). Right stacked stage dossier cards translating each stage into plain language (N1 brief entry, N2 largest share, N3 deep slow-wave recovery, REM dreaming & active brain). Source: StatPearls / NCBI Bookshelf. Fact IDs: F004.

#### Slide 09 - Overnight 5-Cycle Schematic Hypnogram
- **Audience move**: Watch how the four stages unfold in 90–110 minute waves whose balance shifts from early-night deep sleep to late-night REM.
- **Relationships**: Ordered 5-cycle temporal trajectory (`N1 → N2 → N3 → N2 → REM`) showing directional contrast between first half and second half of the night.
- **Rhythm**: dense
- **Title**: Early Night Prioritizes Deep N3; Late Night Expands REM
- **Core message**: Sleep cycles repeat 4–5 times every 90–110 minutes, front-loading deep N3 early and lengthening REM toward morning.
- **Motion suggestion**: Morph partner `p08_p09_stage_strip` carries the stage legend from P08 into P09's hypnogram axis.
- **Content**: Clean custom step-diagram hypnogram spanning Hours 0–8 across 5 schematic cycles (`N1 → N2 → N3 → N2 → REM`), shaded Early Night (N3 dominant) vs Late Night (REM dominant) zones, cycle duration bracket (`90–110 min/cycle · 4–5 cycles/night`), and explicit transparent badge: **Schematic diagram based on directional physiology (not an individual sleep-lab trace)**. Source: StatPearls / NCBI Bookshelf. Fact IDs: F005.

#### Slide 10 - Memory Consolidation
- **Audience move**: See what the sleeping brain actively builds — moving fragile daytime memories into durable long-term storage.
- **Relationships**: Three-stage neural flow linking waking encoding, slow-wave replay, and neocortical storage across brain anatomy.
- **Rhythm**: breathing
- **Title**: Slow-Wave Sleep Replays and Transfers New Memories
- **Core message**: In the widely accepted system-consolidation framework, slow-wave sleep reactivates recent hippocampal traces and gradually shifts them to the neocortex.
- **Images (binding)**: `memory_transfer_cut.png`
- **Motion suggestion**: Author shared Morph anchor `p10_p11_brain_context` bridging P10's accepted memory model to P11's contested brain-clearance debate.
- **Content**: Centered/left `memory_transfer_cut.png` cut-paper brain with clean anatomical pointers (Hippocampus = temporary workshop; Neocortex = long-term archive) paired with a 3-step vertical flow: (1) Waking Encoding, (2) Slow-Wave Reactivation, (3) System Consolidation into Neocortex. Explicit epistemic tag: **Mainstream Review Framework** (Rasch & Born, *Physiological Reviews* 2013 — synthesis model, not a single lab percentage). Fact IDs: F010.

#### Slide 11 - The Brain-Clearance Debate
- **Audience move**: Discover an active frontier where headlines ran ahead of science — and see why two landmark mouse studies reached opposite answers.
- **Relationships**: Direct side-by-side scientific contrast between two peer-reviewed mouse experiments (`Xie 2013` vs `Miao 2024`) with equal visual weight.
- **Rhythm**: dense
- **Title**: Does Sleep "Wash" the Brain? Two Mouse Studies Disagree
- **Core message**: Brain waste clearance during sleep is an active scientific debate, not settled human consensus — landmark 2013 and 2024 mouse studies found opposite directions.
- **Motion suggestion**: Morph partner `p10_p11_brain_context` shifts from Mainstream Model (P10) to Active Debate (P11).
- **Content**: Balanced diptych with central scales divider: Left sheet — **Xie et al., Science (2013)**: in mice, cortical interstitial space expanded >60% during sleep/anesthesia (~14% → 23–24%) and amyloid-beta cleared ~2× faster than when awake. Right sheet — **Miao et al., Nature Neuroscience (2024)**: in male mice, fluorescent tracer clearance was significantly *reduced* during sleep/anesthesia, explicitly challenging clearance as sleep's core function. Bottom synthesis strip: both are mouse experiments; treat "nightly brain-wash" claims as **Active Debate**, not settled human fact. Fact IDs: F008, F009.

### Part 4: Real-World Stakes, Myths & Scientific Certainty

#### Slide 12 - Real-World Stakes of Falling Short
- **Audience move**: Feel the measurable human cost of short sleep — both tonight on the road and over years of chronic deficit.
- **Relationships**: Contrast between acute public-safety impact (drowsy driving) and chronic cardiometabolic/mortality risk under <7 hours.
- **Rhythm**: dense
- **Title**: Chronic Short Sleep Raises Health Risk — and Costs Lives on the Road
- **Core message**: Sleeping under 7 hours links to chronic cardiometabolic disease and fuels tens of thousands of drowsy-driving crashes every year.
- **Content**: Two complementary evidence zones: Left high-impact acute-risk showcase (NHTSA 2017 U.S. police-reported crashes: **~91,000** crashes, **~50,000** injuries, **795** deaths — paired with prominent caveat box: *Police reports only; NHTSA notes true scale is likely underestimated*). Right chronic-health panel (AASM/SRS 2015 & CDC consensus for regular <7 hr adult sleep: weight gain & obesity, type 2 diabetes, hypertension, heart disease & stroke, depression, and elevated mortality risk). Fact IDs: F011, F001, F016.

#### Slide 13 - Myths Tested Against Lab Evidence
- **Audience move**: Replace two reassuring everyday excuses with what controlled lab studies and genetics actually show.
- **Relationships**: Direct row-by-row contrast between popular claims, experimental findings, and honest practical boundaries.
- **Rhythm**: dense
- **Title**: Two Popular Sleep Shortcuts Fail Under Laboratory Testing
- **Core message**: Weekend catch-up sleep did not prevent metabolic disruption in lab trials, and true genetic short-sleepers are vanishingly rare.
- **Native-ready**: `sleep-myths-evidence=yes`
- **Motion suggestion**: Author shared Morph anchor `p13_p14_ledger_anchor` carrying the evidence-table framing into P14's certainty map.
- **Content**: Native semantic comparison table (`Myth / Popular Claim` | `What Studies Actually Found` | `Honest Takeaway`): Row 1 — "Weekend sleep-ins pay off weekday debt" → Depner et al., *Current Biology* (2019): repeated weekday restriction + ad libitum weekend recovery failed to prevent metabolic dysregulation; muscle & liver insulin sensitivity worsened more than in continuous short sleep → Weekend recovery is not a free metabolic reset. Row 2 — "I thrive on 5 hours / I can train myself" → UCSF Ying-Hui Fu team: `DEC2` point mutation (`P384R`) lifts inhibition on wake-promoting orexin, yielding ~6 hr avg vs 8 hr → Real genetic exception, but extremely rare — not trainable. Row 3 — "Six hours is enough for most adults" → AASM/SRS 2015 & CDC consensus → 7+ hours remains the evidence-backed baseline for adults 18–60. Fact IDs: F014, F013, F001.

#### Slide 14 - Four-Tier Scientific Certainty Map
- **Audience move**: Leave with an honest mental filter showing which parts of sleep science are solid ground and which remain open.
- **Relationships**: Four-tier epistemic classification organizing every major deck claim by strength of evidence.
- **Rhythm**: dense
- **Title**: How Certain Is Sleep Science? Four Tiers of Evidence
- **Core message**: Good science communication separates settled medical consensus from useful working models, rare genetic outliers, and active debates.
- **Native-ready**: `scientific-certainty-map=yes`
- **Motion suggestion**: Morph partner `p13_p14_ledger_anchor` arrives from P13 into the four-tier certainty ledger.
- **Content**: Native semantic record table (`Evidence Tier` | `What Belongs Here` | `Key Source Anchor & Scope`): (1) **Settled Consensus** — Adult 7+ hr floor & age curve; N1–REM stage mix & 4–5 cycles; caffeine A2a ~5-hr half-life; SCN & melatonin; NHTSA drowsy-driving toll (AASM/SRS, NHLBI, CDC, StatPearls, NIGMS, NHTSA). (2) **Mainstream Model** — Borbély two-process model; adenosine as Process S mediator; sleep-dependent system memory consolidation (Borbély 2016, Basheer 2004, Rasch & Born 2013). (3) **Rare Exception** — `DEC2 P384R` natural short-sleepers averaging ~6 hr (UCSF Fu team — real, exceedingly rare, non-generalizable). (4) **Active Debate** — Whether sleep accelerates or reduces brain metabolite clearance (Xie 2013 vs Miao 2024 — both mouse studies, opposite directions). Fact IDs: F001, F002, F004, F005, F006, F007, F008, F009, F010, F011, F012, F013, F015, F016.

#### Slide 15 - Closing: Working With Your Biology
- **Audience move**: Return to the opening nightscape with three actionable, mechanism-grounded habits and direct links to check the primary science yourself.
- **Relationships**: Three practical biological habits paired with clickable primary public-science references.
- **Rhythm**: anchor
- **Title**: Respect the Third of Life Spent in the Dark
- **Core message**: Protect a 7+ hour nightly window, respect caffeine's ~5-hour half-life, and align morning light and evening dimness with your SCN — then explore the primary sources directly.
- **Hyperlinks**: NHLBI Sleep Guide (`https://www.nhlbi.nih.gov/health/sleep/how-much-sleep`); CDC Adults Sleep Stats (`https://www.cdc.gov/sleep/data-research/facts-stats/adults-sleep-facts-and-stats.html`); AASM & SRS Consensus (`https://aasm.org/aasm-and-srs-publish-new-sleep-duration-consensus-statement/`); NIGMS Circadian Rhythms (`https://www.nigms.nih.gov/education/fact-sheets/Pages/circadian-rhythms`); NHTSA Drowsy Driving (`https://www.nhtsa.gov/risky-driving/drowsy-driving`); StatPearls Sleep Stages (`https://www.ncbi.nlm.nih.gov/books/NBK526132/`).
- **Content**: Deep twilight closing spread (`#152238` echoing P01) with 3 cut-paper habit pillars grounded strictly in deck physiology: (1) Guard a consistent 7+ hr adult sleep floor (don't count on weekend catch-up); (2) Time caffeine around its ~5-hr half-life; (3) Anchor Process C with daytime light and dim evenings. Lower reference shelf with 6 clickable external primary public-science hyperlinks. Fact IDs: F001, F002, F003, F004, F006, F011, F012.

## Forbidden

- Never print internal fact IDs (F001–F099) or source filenames in any visible slide text or speaker notes (user)
- No AI image re-generation; reuse only the three provided cut-paper illustrations (user)
- Never present mouse brain-clearance studies as settled human consensus; present Xie 2013 and Miao 2024 side by side as an active debate (user)
- Never omit the NHTSA police-report undercount caveat or generalize U.S. CDC figures beyond the United States (user)
