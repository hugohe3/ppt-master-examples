<!-- ppt-master-schema: design-spec/v1 -->
# Four-Day Workweek Decision Memo - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Four-Day Workweek Decision Memo |
| Canvas Format | A4 Print (1240×1754) |
| Page Count | 11 |
| Primary Language | en-GB |
| Target Audience | Executive committee (managing partner, practice heads, CFO, COO, HR director) of an illustrative, unnamed 200-person UK professional-services firm evaluating a reversible operating-model change |
| Communication Intent | Lay out empirical international and UK evidence on the 100-80-100 four-day week alongside methodological limits, null/negative outcomes, and consultancy failure modes; compare four concrete operating options; and equip the committee to vote on a gated, reversible 6-month pilot |
| Desired Audience Outcome | Committee members weigh verified wellbeing and retention gains against self-selection bias and client-coverage exposure, reject both firm-wide immediate adoption and compressed-hours substitution, and vote on funding a 2–3 month workflow-redesign phase plus a 6-month staggered pilot governed by binding kill criteria |
| Core Message / Ask / Action | International trials prove durable employee wellbeing gains, but firm-level revenue and turnover proof remains self-reported and statistically inconclusive for a 200-person consultancy; authorise a 2–3 month workflow-redesign phase and a reversible 6-month staggered pilot bounded by hard kill gates rather than adopting firm-wide or compressing hours |
| Delivery Context | Primary: read-close executive boardroom decision memo (A4 portrait print/PDF pre-read distributed ahead of an executive committee meeting); secondary: structured boardroom walk-through supported by executive speaker notes |
| Artifact Afterlife | Formal executive committee decision record, pilot charter baseline, and traceable fact-ID evidence dossier for partner consultation and post-pilot audit |
| Reading Mode | text |
| Content Strategy | Balanced synthesis grounded strictly in the 72 verified facts (F001–F072) across 27 external sources; clearly separate empirical trial findings from recommended pilot design parameters and illustrative decision thresholds while keeping the client firm generic and unnamed |
| Design Style | Architectural Swiss Brief — custom `pyramid` communication method paired with custom `swiss-minimal` + `editorial` visual architecture under the installed `consulting-decision` Style workspace (`selected: 0` over Editorial Board Dossier and Analytical Data Brief) |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (restrained boardroom fades/wipes plus deterministic cross-slide Morph continuity) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-13 |

- **Template Application**: Adopt the installed `consulting-decision` Style workspace wholesale for communication method, answer-first pyramid argument flow, assertion-title discipline, strict separation of facts from assumptions and recommendations, direct-labelled analytical charts and tables, restrained flat Swiss-minimal layout posture, and sparse semantic icon discipline; keep page structure flat free-design on the confirmed `a4` portrait canvas with project-owned palette, print-memo typography scale, and zero raster imagery.

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | A4 Print |
| Dimensions | 1240 × 1754 |
| viewBox | `0 0 1240 1754` |
| Margins | Top 68 px (running folio at y=44), Bottom 68 px (source/footer band ending y=1702), Left 72 px, Right 72 px |
| Content Area | `x: 72..1168` (1096 px width) × `y: 96..1652` (1556 px height) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: pyramid
- **Mode Behavior**: Apply `pyramid` conclusion-first discipline throughout: open with the governing question and decision tension on P01, deliver the complete executive recommendation and three MECE evidence pillars on P02, then prove each pillar across P03–P07 by pairing empirical data directly against methodological caveats and counter-evidence, compare four concrete operating options on P08, engineer operational risks on P09, specify the gated 6-month pilot and kill criteria on P10, and close on P11 with three votable board resolutions; every body page carries a decisive assertion title grounded in visible proof.
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, editorial
- **Visual Style Behavior**: Use `swiss-minimal` for the modular A4 print grid, crisp 0 px square geometry, flat 2D planes with zero drop shadows or gradients, hairline rules, and architectural whitespace; combine with `editorial` for running memo folios, uppercase section kickers, ruled caveat sidebars, and compact provenance footnotes. Color acts as semantic punctuation (slate-navy structure, steel-blue evidence, terracotta-crimson caveats and halt triggers, deep forest-teal proceed thresholds) rather than ornamental fills.
- **Theme**: Bain/McKinsey Swiss-minimal executive board decision memorandum — crisp white print stock, architectural navy ink, terracotta caveat rail, and a recurring structural accent spine motif (a sharp 6 px vertical/horizontal rule paired with numbered section markers `01`–`11` that carries visual continuity from cover anchor through recommendation banner, international spotlight, stage-gate checkpoints, and final board resolutions).
- **Tone**: Analytical, candid, non-advocacy, boardroom-rigorous — presenting supporting proof and null/negative counter-evidence at equal visual weight so the executive committee decides on verified trade-offs.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | `#FFFFFF` | Primary A4 print paper canvas |
| Secondary background | `#F4F6F8` | Subtle neutral structural panels, alternating table bands, and executive callout surfaces |
| Primary | `#102A43` | Deep slate-navy for assertion titles, primary chart series, table headers, and dominant structural rules |
| Accent | `#B43E2F` | Editorial terracotta-crimson strictly reserved for caveats, reversion/risk metrics, rejected options, and kill-gate triggers |
| Secondary accent | `#1E6091` | Analytical steel-blue for verified positive evidence series, secondary benchmarks, and active stage markers |
| Body text | `#1F2933` | Primary high-contrast charcoal body ink (>13:1 contrast on `#FFFFFF`) |
| Secondary text | `#52606D` | Captions, axis labels, kickers, source footnotes, and running folios (>6:1 contrast on `#FFFFFF`) |
| Divider | `#D9E2EC` | Structural hairlines, table borders, and column rules |
| Positive | `#1E6B52` | Deep forest-teal for proceed criteria, verified wellbeing improvements, and recommended-option badges |
| Warning | `#B4690E` | Muted editorial ochre for conditional tiers, partial comparability, and watch thresholds |
| Grid | `#E4E7EB` | Subtle chart value gridlines lighter than structural dividers |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Authoritative neo-grotesque sans-serif, bold, tight tracking | Arial | — | sans-serif |
| Body | Clean neo-grotesque sans-serif with crisp lining figures for dense tables and charts | Arial | — | sans-serif |

- **Title stack**: `Arial, sans-serif`
- **Body stack**: `Arial, sans-serif`
- **Role rationale**: Pure sans-serif concord (`Arial, sans-serif`) fulfills `consulting-decision` §V ("compact, authoritative sans-serif hierarchy") and `swiss-minimal` §2 (single grotesque family, bold/regular contrast, crisp lining numerals in PowerPoint tables and charts without font-embedding risk). Body text is intentionally locked at `24 px` (~11.5–12 pt printed on A4 at 1240×1754) rather than the 51 px A4 wall-poster default in `canvas-formats.md`, because this artifact is a read-close executive print memorandum held at reading distance; all eight recurring structural roles scale proportionally from 24 px so every text element stays crisp, scannable, and comfortably legible in print and digital review.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 64 |
| Kpi hero | 48 |
| Title | 38 |
| Subtitle | 28 |
| Lead | 26 |
| Body | 24 |
| Annotation | 20 |
| Footnote | 16 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Strict top-down Swiss print scan path — running folio + section kicker → decisive 1–2 line assertion title → concise standfirst/implication → primary analytical evidence region (native chart, semantic table, or structured preset-shape diagram) → explicit caveat/synthesis band → grounded source & fact-ID footer.
- **Composition tendency**: One to three primary content regions separated by generous whitespace and hairline rules rather than heavy boxed cards; vary macro compositions deliberately across neighbors (asymmetric split, top chart + two-column audit, full-width ledger + dual trap bar, stacked controlled-trial comparison + three-column counter-evidence, horizontal mechanics chart + named-case grid, risk-to-mitigation flow, stage-gate process + kill scorecard, numbered resolution agenda).
- **Cross-page continuity**: Consistent A4 margins (`72 px` left/right), uniform running header (`BOARD DECISION MEMORANDUM · 100-80-100 FOUR-DAY WEEK` left, `SECTION NN · PAGE XX / 11` right), consistent bottom source rule at `y=1672`, and a recurring 6 px architectural accent bar motif that adapts by page job and anchors three deterministic cross-slide Morph transitions (P01→P02, P05→P06, P10→P11).
- **Spacing posture**: Variable by page rhythm — open architectural cover (`anchor`), crisp structured evidence spreads (`dense`) with breathing gutters between reasoning layers, and a calm, decisive closing resolution sheet (`breathing`).
- **Spacing anchors**: `page_margin=72px`, `block_gap=28px`, `column_gutter=28px`, `corner_radius=0px`, `body_leading=34px`.

## VI. Icon Usage Specification

- **Primary bundled library**: phosphor-duotone

| Icon Path | Suitable Scenarios |
| --- | --- |
| `phosphor-duotone/scales` | Evidence weighing, board trade-offs, equity comparison |
| `phosphor-duotone/chart-bar` | Quantitative trial outcomes, statistical evaluation |
| `phosphor-duotone/heartbeat` | Employee wellbeing, burnout, mental and physical health |
| `phosphor-duotone/currency-gbp` | UK financial metrics, replacement-cost proxy, commercial realisation |
| `phosphor-duotone/globe-hemisphere-west` | International European trial comparisons |
| `phosphor-duotone/warning-diamond` | Statistical caveats, null/negative counter-evidence, kill triggers |
| `phosphor-duotone/briefcase` | Professional services, billable-hour practices, client engagements |
| `phosphor-duotone/sliders-horizontal` | Organisational workflow redesign, process levers |
| `phosphor-duotone/shield-check` | Client-coverage controls, risk mitigation, proceed gates |
| `phosphor-duotone/shield-warning` | Coverage vulnerability, role-equity exposure |
| `phosphor-duotone/clock-countdown` | Working-hours shift, preparation window, 6-month pilot clock |
| `phosphor-duotone/users-three` | Staff cohorts, staggered A/B delivery pods |
| `phosphor-duotone/calendar-check` | Schedule structure, stage-gate checkpoints, milestones |
| `phosphor-duotone/check-circle` | Recommended option, proceed criteria, verified positive signal |
| `phosphor-duotone/x-circle` | Rejected options, non-qualifying models, halt criteria |
| `phosphor-duotone/gavel` | Formal executive committee vote and board resolutions |
| `phosphor-duotone/list-checks` | Actionable preparation checklist and 90-day governance steps |
| `phosphor-duotone/git-branch` | Pilot vs. internal control cohort comparison, option divergence |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | chart | column_chart | Compare UK 2024 12-month follow-up adoption structure across the 28 responding organisations (contractual permanent vs. revocable gift policy vs. extended vs. discontinued) |
| P04 | chart | horizontal_bar_chart | Rank share of UK 2022 pilot employees reporting improvement across eight wellbeing and work-life dimensions |
| P05 | table | comparison_matrix | Contrast scope, actual hours shift, control design, headline outcome, and material caveat across five European national models |
| P06 | chart | grouped_bar_chart | Compare baseline vs. pilot worker indicators in Portugal's 2023–24 controlled trial across workload, balance, and health |
| P07 | chart | horizontal_bar_chart | Compare Portuguese company execution rates, KPI-definition friction, and reversion rates by organisational redesign depth |
| P08 | table | comparison_matrix | Evaluate four strategic operating options across hours/pay basis, 5-day client cover, retention signal, reversibility, and board verdict |
| P10 | table | metric_table | Define the five-dimension pilot scorecard with primary metric, empirical anchor, proceed band, and auto-pause kill triggers |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## IX. Content Outline

### Part 1: Decision Frame & Executive Answer

#### Slide 01 - Cover: Board Decision Memorandum

- **Audience move**: Executive committee opens the pre-read with headline curiosity → immediately grasps the high-stakes decision question, firm scope, evidence rigour, and central consultancy tension.
- **Relationships**: Governing question framed by three context anchors (firm scope, evidence corpus, core tension); membership of four metadata fields in a formal board dossier block.
- **Composition**: Architectural Swiss A4 cover — deep slate-navy vertical structural spine (`morph_spine_rule`) down the left margin, bold uppercase document classification kicker, monumental 64 px question headline, terracotta-accented cover-hook callout band exposing the consultancy paradox, four-row structured memorandum metadata grid at lower half, and a compact three-part reading roadmap at the base.
- **Cover impact**: Binding hook — "89% of UK pilot firms kept the four-day week after a year — yet the lone documented drop-out was a consultancy defeated by client expectations." Composition is a Reference.
- **Title**: Should We Pilot a 100-80-100 Four-Day Week?
- **Core message**: An honest, evidence-checked board decision memorandum assessing whether an illustrative 200-person UK professional-services firm should adopt 100% pay, 80% time, and 100% output.
- **Content**:
  - Classification kicker: `EXECUTIVE COMMITTEE DECISION MEMORANDUM · A4 PRINT BRIEF`
  - Main title: `Should We Pilot a 100-80-100 Four-Day Week?`
  - Subtitle: `Empirical Evidence, Critical Caveats, and Pilot Architecture for a 200-Person UK Professional-Services Firm`
  - Cover tension hook: `89% of UK 2022 pilot firms (54 of 61) were still running a four-day week one year on — yet the single documented failure in the 28-firm follow-up was a consultancy that reported internal benefits but stopped over client expectations and intra-team equity.`
  - Metadata table (label / value): Prepared for `Executive Committee (Managing Partner, Practice Heads, CFO, COO, HRD)` · Firm Scope `Illustrative, unnamed 200-person UK professional-services firm` · Policy Definition `100-80-100 (100% pay, 80% time / 32h nominal, 100% output; 4 Day Week Global)` · Evidence Base `72 externally verified facts (F001–F072) across 27 primary reports and critical studies; zero client-internal assumptions mixed with empirical data`.
  - Document map footer: `Part 1 Verdict (P02)` · `Part 2 Empirical & Critical Evidence (P03–P07)` · `Part 3 Options, Risks & Gated Pilot (P08–P11)`.
- **Motion suggestion**: Left vertical architectural spine (`morph_spine_rule`) is a Morph candidate transitioning smoothly into P02's executive recommendation accent rail.
- **Fact IDs**: F001, F022, F024, F028, F064

#### Slide 02 - Executive Summary: Recommendation & Three Pillars

- **Audience move**: Sceptical executive committee unsure whether 4DW is hype or viable → aligns on a clear answer-first verdict backed by three balanced evidence pillars and concrete scope boundaries.
- **Relationships**: Overall recommendation (`parent`) supported by three MECE evidence pillars (`membership`, ordered `01`–`03`), contrasted against two explicitly rejected shortcuts (`contrast`), leading to three board resolutions (`link` to P11).
- **Composition**: Top recommendation verdict band with top accent rail (`morph_spine_rule` Morph endpoint) and clear GO/NO-GO decision triad (Reject Firm-Wide Rollout / Reject Compressed Hours / Fund Gated 6-Month Staggered Pilot); middle zone displays three numbered MECE pillar strips separated by hairlines, each pairing an executive assertion, verified headline numbers, and its decisive caveat; lower zone presents a compact scope-and-evidence governance strip separating empirical proof from recommended pilot design.
- **Title**: Do not adopt firm-wide or compress hours; fund a gated 6-month staggered pilot after workflow redesign
- **Core message**: Employee wellbeing gains are proven, but firm-level commercial proof is missing for a 200-person consultancy; a reversible, redesign-first staggered pilot is the only disciplined test.
- **Content**:
  - Recommendation band: `RECOMMENDED ACTION: Authorise a 2–3 month workflow-redesign phase (Phase 0), followed by a reversible 6-month staggered 100-80-100 pilot in selected practices with binding Month-3 and Month-6 kill gates — keeping employment contracts unchanged during trial.`
  - Decision triad (using crisp Office preset/icon cues): `NO — Immediate Firm-Wide Rollout` (only 10% of UK pilot firms had >100 staff; morale damage if retracted) · `NO — Compressed Hours (4×9.5h)` (Belgium model keeps hours unchanged; outside 100-80-100) · `YES — Gated Staggered Pilot` (protects 5-day client desk; tests output against internal control arm).
  - Pillar 01 — `Wellbeing is proven; commercial proof is not`: UK 2022 (71% lower burnout) and *Nature Human Behaviour* 2025 (n≈2,900, 141 orgs) confirm durable wellbeing gains held at 12 months — yet UK revenue (+1.4% trial / +34.5% YoY) is self-reported on 23–24 firms, and resignation (-57%) and absence (-65%) drops are explicitly not statistically significant.
  - Pillar 02 — `Consultancy risk is client coverage and equity, not culture`: Only 10% of UK pilot companies exceeded 100 staff (66% had ≤25). The lone documented 12-month drop-out was a consultancy that achieved internal efficiency gains but failed on external client expectations and small-team fairness.
  - Pillar 03 — `Workflow redesign and fixed schedules decide survival`: In Portugal's controlled trial, reversion fell from 38% (0–1 organisational changes) to 8% (≥2 changes). In the UK 2024 follow-up, universal/staggered schedules converted to permanent at 95% vs. 60% for flexible models (small sample, non-significant).
  - Governance & epistemic boundary footer: Explicitly separates verified external evidence (P03–P07, F001–F072) from illustrative pilot architecture and kill thresholds (P08–P11, Scenario).
- **Motion suggestion**: Top recommendation accent bar (`morph_spine_rule`) receives Morph continuity from P01's vertical spine; the three MECE pillars reveal cleanly in sequence (`01` → `02` → `03`).
- **Fact IDs**: F001, F002, F006, F008, F009, F010, F012, F018, F022, F025, F027, F028, F029, F035, F045, F048, F062, F064
- **Data class: scenario**: Recommended 6-month staggered Wave 1 pilot structure and Month-3/Month-6 governance gates are proposed operating-model design parameters, not external trial findings.

---

### Part 2: Empirical Evidence & Critical Stress-Testing

#### Slide 03 - UK Anchor Study: Continuation vs. Statistical Limits

- **Audience move**: Executives who have read headlines claiming "92% success and 35% revenue growth" → recognize what held at 12 months, why half of "permanent" policies remain revocable, and why business metrics cannot prove causation.
- **Relationships**: Top cohort KPIs (`membership`) frame the native adoption-structure chart (`parent` of 28-firm breakdown), followed by a structured side-by-side `contrast` between Headline Reported Figures and the Primary Report's Own Methodological Limits.
- **Composition**: Top 3-metric architectural KPI strip (92%→89% continuing, 18→31 permanent, 38h→34h actual hours); center primary data zone carrying the calibrated native column chart (`uk-2024-adoption-status`) with concise governance insight rail on the right explaining contract vs. revocable "gift" adoption; lower two-column contrast table/panel pitting Headline Business Claims (left) directly against Primary-Report Caveats (right) with terracotta caveat markers.
- **Title**: UK pilot continuation held at 89% at one year, yet revenue and turnover gains lack statistical proof
- **Core message**: High continuation masks three vital limits for a 200-person firm: revocable "gift" adoption, non-significant turnover/absence trends, and a tiny-company cohort.
- **Content**:
  - Top KPI strip: `56/61 (92%) → 54/61 (89%)` Continuing at 6m vs. 12m (5 discontinued, 2 non-response) · `18 → 31 (51%)` Confirmed permanent at 6m vs. 12m · `38h → 34h` Actual weekly hours worked (not 32h; 71% worked less, 15% worked more; days 4.86→4.52).
  - Chart (`uk-2024-adoption-status`): UK 2024 12-Month Follow-Up Adoption Structure (`n=28` responding organisations): Permanent — updated contracts `39%`; Permanent — revocable opt-in / "gift" policy `39%`; Extended trial `18%`; Discontinued `4%`.
  - Governance insight beside chart: Nearly half of "permanent" adopters never amended employment contracts — keeping the policy legally revocable if performance slips. Managers consulted (n=28) rated impact 100% positive (55% very positive; 82% wellbeing, 50% turnover, 32% recruitment; 2022 pilot scored 8.3/10), but 33 of 61 firms declined follow-up engagement.
  - Lower Contrast — Headline Metrics vs. Primary Report's Own Caveats:
    - Revenue `+1.4%` start-to-end (n=23) and `+34.5%` YoY (n=24; rounded to 35% in summary); headcount `-1.3%` (n=34) ↔ Self-reported monthly admin data from non-random subsets (only 44–51 of 61 firms supplied performance data); zero control group.
    - Resignations `-57%` (2.0→0.8/100), new hires `-37%` (3.4→2.4/100), absence `-65%` (2.0→0.7 days/mo) ↔ **Explicitly declared NOT statistically significant** by Autonomy / Boston College / UCD due to small samples and labour-market contingencies.
    - Professional services was #2 sector (7 firms, 16%; marketing #1 with 8, 18%) ↔ Overwhelmingly micro-firms: `37%` had 1–10 staff, `29%` had 11–25, only `10%` exceeded 100; employee survey response fell from `77%` baseline to `67%` midpoint and `58%` endpoint.
- **Visualization**: `uk-2024-adoption-status` — `chart/column_chart` plotting the 28-firm 2024 follow-up adoption breakdown (`39%`, `39%`, `18%`, `4%`).
- **Native-ready**: `uk-2024-adoption-status=yes`
- **Fact IDs**: F001, F005, F006, F007, F008, F009, F010, F011, F018, F019, F020, F022, F023, F024, F025, F026

#### Slide 04 - Employee Wellbeing, Burnout & Retention Economics

- **Audience move**: CFO and HR director assessing employee-side benefits → see that wellbeing and retention preference are the strongest, peer-reviewed pillar, while properly discounting an unadjusted 2014 UK replacement-cost proxy.
- **Relationships**: Ranked UK wellbeing gains (`order` by % improving) paired with peer-reviewed cross-country validation (`link`) and contrasted against worsening minority shares and UK pay-equivalent/replacement-cost context (`contrast`).
- **Composition**: Primary upper-middle visual carrying the calibrated native horizontal bar chart (`uk-wellbeing-outcomes`) ranking 8 verified UK employee outcomes with explicit worsening-share callout; lower two-column analytical split: left column covers 12-month UK persistence and the 2025 *Nature Human Behaviour* six-country study (with its 12-control-firm and ~5h caveats); right column covers employee pay-equivalent retention valuation (UK & Portugal), ONS 36.7h UK norm, and the dated Feb 2014 GBP 30,614 replacement-cost proxy.
- **Title**: Wellbeing and retention are the most robust gains — replicated with controls and held at 12 months
- **Core message**: Peer-reviewed multi-country data validates substantial burnout and health gains, while over half of UK pilot workers required a >25% pay rise or refused any sum to return to five days.
- **Content**:
  - Chart (`uk-wellbeing-outcomes`): Share of UK 2022 pilot employees reporting improvement — Lower burnout `71%` (composite 2.80→2.34; note 22% worsened), Social life easier `62%`, Care duties easier `60%`, Less tired for household jobs `54%`, Higher job satisfaction `48%` (7.12→7.69), Lower fatigue `46%` (2.56→2.12; 14% worse), Better mental health `43%` (2.95→3.32; 16% worse), Lower work stress `39%` (3.07→2.74; 13% worse). Inline note: sleep difficulties fell for `40%` (45% unchanged, 15% worse), physical health up for `37%` (18% worse), anxiety fell 2.26→1.96.
  - Lower Left — Persistence & Peer-Reviewed Validation:
    - UK 12-month staff survey across 47 original firms confirmed health, work-life balance, life satisfaction, and burnout gains held, with work intensity lower and job satisfaction higher than pre-trial.
    - *Nature Human Behaviour* (Fan, Schor, Kelly & Gu, 2025; n≈2,900 across 141 orgs in 6 countries): confirmed improvements in burnout, job satisfaction, mental and physical health absent in controls — **two caveats**: control arm was only 12 companies, actual cut averaged ~5 hours (not 8h) after ~8 weeks prep, and the paper measures worker wellbeing, not firm revenue.
  - Lower Right — Retention Valuation & UK Benchmark Context:
    - Pay rise needed to revert to 5 days (UK 2022): `46%` said 0–25%, `29%` said 26–50%, `8%` >50%, and `15%` said no amount of money would induce return (`52%` above 25% or unbuyable). Portugal workers valued 4DW at `~28%` of salary.
    - UK baseline hours (ONS LFS, Apr–Jun 2026): average actual full-time hours = `36.7h` — framing a 32h week as a `~13%` cut vs. the UK norm rather than 20%.
    - Dated replacement-cost proxy (Oxford Economics / Unum, **Feb 2014**, unadjusted): `GBP 30,614` average UK employee replacement cost (`GBP 25,181` lost output over 28 weeks + `GBP 5,433` logistics). Flagged explicitly as a 2014 baseline requiring internal firm salary calibration before any financial business case.
- **Visualization**: `uk-wellbeing-outcomes` — `chart/horizontal_bar_chart` ranking the 8 UK 2022 employee improvement shares (`71%`, `62%`, `60%`, `54%`, `48%`, `46%`, `43%`, `39%`).
- **Native-ready**: `uk-wellbeing-outcomes=yes`
- **Fact IDs**: F012, F013, F014, F015, F016, F017, F027, F049, F062, F063, F068, F070

#### Slide 05 - International Evidence Ledger: Five European Models

- **Audience move**: Committee members hearing conflicting claims about UK, Portugal, Germany, Iceland, and Belgium → gain a single comparable evidence ledger and instantly spot the two headline models that must be discounted.
- **Relationships**: Five national experiments aligned across five comparable analytical columns (`membership` and `contrast`), with two highlighted credibility traps (`contrast`) and a focused pointer to Portugal's controlled design (`link` to P06).
- **Composition**: Primary upper-to-middle zone carrying Native Semantic Table #1 (`intl-trial-ledger`, 5 rows × 5 columns) with subtle slate highlight on the Portugal row and a sharp accent badge (`morph_portugal_focus` Morph start) marking Portugal as the strongest controlled benchmark; lower two-column callout strip exposing the Iceland and Belgium credibility traps side by side with terracotta rule accents.
- **Title**: European trials vary sharply: Portugal and Germany add controls, Iceland is overstated, Belgium compresses
- **Core message**: Comparing design rigour across five European jurisdictions narrows the relevant 100-80-100 proof to the UK, Portuguese, and German pilots — while ruling out Iceland and Belgium as false analogies.
- **Content**:
  - Table (`intl-trial-ledger`, 5 rows × 5 columns: `Jurisdiction & Scope` | `Hours Shift (Actual)` | `Control Design` | `Headline Outcome` | `Material Caveat`):
    - `UK (2022–24)` — 61 firms, ~2,900 workers (plus 2024–25 cohort: 17 firms, ~1,000 staff) | `38h → 34h` (not 32h; 15% worked more) | None (before/after self-report) | `89%` (54/61) still running at 12m; 71% lower burnout; 17/17 continued in 2024–25 | `66%` ≤25 staff; revenue/turnover not sig.; 2024–25 100% rate on n=17 is weaker signal.
    - `Portugal (2023–24)` — 41 firms, >1,000 workers (21 coordinated + 20 early adopters) | `>41h → 36.5h` (-12%); 40+h fell 79%→20% | Interested non-reducing firms (non-random) | Mental health "very good+" doubled (15%→30%); 93% staff backed continuation; ~80% financially neutral | Self-selected "Proof of Concept"; slight Month 3→6 dip; 4 reverted, 5 scaled down.
    - `Germany (2024)` — 45 orgs across consulting, IT, care, mfg & media | Mixed; many cut across 5 days, not true 4d | Within-org controls + wearables & cortisol | Sleep +38 min/wk; stress & burnout fell; 39% kept cut hours, 34% extended | Sick days, turnover & profit non-sig.; no job-sat gain; 20% reverted; 2 large orgs quit early.
    - `Iceland (2015–19)` — Reykjavik (>2,500) + national gov (~440); public sector | `40h → 35–36h` (61/66 sites cut 1–3h) | None (volunteer sites; Hawthorne risk) | Productivity held or rose; revenue neutral; 86% gained right to shorter hours | **Not a 4-day week** (Veal, UTS): national union deals formalised 35 min/wk private, 65 min public.
    - `Belgium (2022 Law)` — Statutory national right (effective 20 Nov 2022) | `38h in 4×9.5h` (0h reduction; 10h w/ CBA) | Statutory right; separate RWT pilot n=1 | Written employee request (6m renewable); employer must justify refusal | **Compression, not 100-80-100**; separate reduced-hours pilot drew only 1 full firm over sectoral fears.
  - Lower Two-Column Credibility Traps:
    - Trap 1 — `Do not cite Iceland as national 4DW proof`: Advocacy cites "86% of Iceland moved to shorter hours", yet Veal (UTS) documents that 61 of 66 workplaces cut only 1–3 hours and subsequent union deals codified 35–65 minutes per week — quoting Iceland loosely would undermine board credibility.
    - Trap 2 — `Do not conflate Belgium with 100-80-100`: Belgium's Labour Deal grants a right to squeeze 38 hours into four 9.5-hour days with unchanged pay and output. A separate Belgian Federal Planning Bureau / Ghent University reduced-hours pilot recruited only one full participant due to legal uncertainty and sectoral expectations.
- **Visualization**: `intl-trial-ledger` — `table/comparison_matrix` comparing UK, Portugal, Germany, Iceland, and Belgium across five standard evidence dimensions.
- **Native-ready**: `intl-trial-ledger=yes`
- **Motion suggestion**: Accent spotlight badge on Portugal (`morph_portugal_focus`) is a Morph candidate transitioning into P06's controlled-trial deep-dive header.
- **Fact IDs**: F001, F005, F010, F011, F012, F018, F022, F030, F031, F032, F033, F034, F035, F036, F037, F038, F039, F040, F041, F043, F044, F046, F047, F050, F051, F052, F053, F071, F072

#### Slide 06 - Controlled Trials & Critical Counter-Evidence

- **Audience move**: Committee stress-testing the optimistic case → sees both the cleanest controlled-trial shifts (Portugal) and the full weight of null, negative, and economic counter-evidence (Germany, South Cambridgeshire, Fraser of Allander).
- **Relationships**: Portugal's controlled before/after worker shifts (`contrast` baseline vs. trial) juxtaposed against three independent critical stress-tests (`membership`: German instrumented null results, South Cambridgeshire statistical audit vs. council spin, and Fraser of Allander economic ceiling).
- **Composition**: Upper half pairs the Portugal Controlled Trial header marker (`morph_portugal_focus` Morph endpoint) and calibrated native grouped bar chart (`portugal-controlled-shifts`) with a compact right-hand caveat strip noting Month 3→6 slippage and Proof-of-Concept scope; lower half presents a three-column critical counter-evidence triad separated by crisp vertical hairlines, each headed by a terracotta warning icon and factual audit.
- **Title**: Controlled trials confirm wellbeing gains but expose flat profits, service slippage, and output ceilings
- **Core message**: Even the strongest controlled studies cannot prove commercial gains — and independent UK statistical auditing shows selective service deterioration alongside improvements.
- **Content**:
  - Chart (`portugal-controlled-shifts`, grouped bar chart — Baseline vs. Trial in Portugal 2023–24, n=41 firms / >1,000 workers, with non-reducing control group): Working 40+ hours/week (`79% → 20%`, control unchanged; actual hours `>41h → 36.5h`); Struggling with work–family balance (`46% → 8%` at 3m); Mental health "very good/excellent" (`15% → 30%`); Physical health "very good/excellent" (`20% → 27%`).
  - Right Caveat Rail (Portugal): Sleep rose +11 min/night; at 3 months anxiety fell 21%, fatigue 23%, sleep issues 19%, and 65% spent more family time. **Limits**: most indicators slipped slightly between months 3 and 6 (seasonality or novelty fade), 4 firms reverted to 5 days, 5 scaled down, and lack of financial incentives makes participants non-representative ("Proof of Concept" only).
  - Lower Triad — Three Independent Stress-Tests:
    - 01 · `Germany 2024 (n=45, wearables & cortisol)`: Directed by Univ. of Münster + Intraprenor with within-org controls. Sleep rose +38 min/wk and stress/burnout dropped — **but** sick days, turnover, and profit showed no statistically significant gain, overall job satisfaction showed no strong improvement, domestic travel rose (no green benefit), `20%` reverted to 5d/40h, and 2 large orgs dropped out early on economic grounds.
    - 02 · `South Cambridgeshire Audit vs. Council Headline`: Harmonised 32h (86.5% contracted) at 100% pay. Council (Jul 2025) claimed `21/24` services improved or flat, leavers down >40%, apps up >120%, ~GBP 400k saved — **yet** independent Salford/Cambridge statistical audit found `11` significantly better, `2` significantly worse (housing rent collected & days to re-let), and the rest statistically indistinguishable, unable to prove causation. MHCLG let its Best Value Notice expire Nov 2024 while stating government does not support a general 4DW.
    - 03 · `Economic Output Ceiling (Fraser of Allander)`: Eiser & Mitchell warn that cutting hours without matching productivity gains erodes profit or forces hiring — citing the EU Working Time Directive, where the UK had to train and recruit more doctors at real fiscal cost. Cross-country shorter-hours/productivity links are correlational, not causal; UK output/hr was `GBP 46.92` (2021), 10% below G7 ex-Japan (16% per worker).
- **Visualization**: `portugal-controlled-shifts` — `chart/grouped_bar_chart` comparing Baseline vs. Trial rates in Portugal (`79%→20%`, `46%→8%`, `15%→30%`, `20%→27%`).
- **Native-ready**: `portugal-controlled-shifts=yes`
- **Motion suggestion**: Portugal spotlight accent (`morph_portugal_focus`) receives Morph continuity from P05; lower three critical stress-test columns reveal cleanly left-to-right.
- **Fact IDs**: F038, F039, F040, F041, F042, F043, F044, F046, F050, F051, F052, F053, F054, F055, F056, F057, F058, F059, F060, F061, F069

#### Slide 07 - Professional-Services Reality & Execution Survival Levers

- **Audience move**: Practice heads asking "Does this actually work in billable-hour or client-facing firms, and what separates survivors from drop-outs?" → grasp both the thin sector precedent and the concrete redesign levers that slash reversion nearly fivefold.
- **Relationships**: Empirical execution levers in Portugal (`contrast` 38% vs. 8% reversion) and UK schedule permanence (`contrast` 95% vs. 60%) linked to four named commercial benchmarks (`membership` of Awin, Atom Bank, YLaw/Ross, and the unnamed UK consultancy failure) and concrete workflow levers (`parent` of 6 redesign actions).
- **Composition**: Upper half pairs calibrated native horizontal bar chart (`portugal-redesign-mechanics`) on left (62% width) with a crisp Swiss callout panel on right highlighting the 38% → 8% reversion drop and UK's 95% vs. 60% schedule conversion (noting non-significance); lower half divides into a clean 4-card-less ruled grid of named sector cases (explicitly tagging Awin and Atom as self-published company accounts) plus a bottom horizontal strip listing the six empirically documented productivity levers.
- **Title**: Direct consultancy proof is thin; workflow redesign and fixed schedules drive pilot survival
- **Core message**: Reversion tracks organisational redesign effort, not company size — firms making ≥2 structural changes cut reversion from 38% to 8%, while unmanaged client expectations sank the UK consultancy.
- **Content**:
  - Chart (`portugal-redesign-mechanics`, horizontal bar chart — Portugal 2024 Final Report, % of companies): Active worker participation in redesign `87%`; Implemented ≥1 organisational change `75%`; Struggled to define productivity KPIs `50%`; Reverted to 5-day week (0–1 changes) `38%`; Reverted to 5-day week (≥2 changes) `8%`.
  - Right Execution Insight Panel: Making ≥2 workflow changes cut reversion by ~4.8× (`38% → 8%`). In Portugal, ~80% rated the project financially neutral, ~40% of managers saw savings, >33% struggled with time-management culture, and only 1 firm (a nursery) hired extra staff (+4.5%). In the UK 2024 follow-up, universal or staggered schedules converted to permanent at `95%` vs. `60%` for flexible models (cohort too small for statistical significance).
  - Lower Sector Precedent Grid (explicit provenance labels):
    - `UK Consultancy Failure (Autonomy 2024, independent follow-up)`: >10 staff, universal day-off; reported morale, wellbeing, and efficiency benefits yet discontinued over client/stakeholder expectations in a 5-day industry and intra-team equity.
    - `YLaw (14 lawyers) & The Ross Firm (18 lawyers) (Canadian Lawyer, 2023)`: Billable-hour legal firms on 80% work / 100% pay; Ross reported >10% productivity gain — reported frictions: return-day email spikes, heavier HR administration, and applicants misreading the model as working less. An order of magnitude smaller than a 200-person firm; no large UK professional-services firm has published 4DW results.
    - `Awin (1,300+ staff, 17 offices — self-published account)`: 18-month Flexi-Week trial made permanent Feb 2023 (1 full day or 2 half-days off); self-reported regrettable turnover `-33%`, sick leave `-21%`, `85%` retention influence, `+13%/yr` gross profit (2019–22), NPS `+20.7`.
    - `Atom Bank (34h 4-day week — self-published account)`: Nov 2021 rollout; 10 months in self-reported applications `+49%` YoY, `91%` completing work in 4 days, `92%` seeking efficiencies, Trustpilot `4.54 → 4.82`.
  - Bottom Strip — Documented Workflow Levers (UK, Germany, Portugal): `1. Shorter/fewer meetings with strict agendas` · `2. Reformed email & async etiquette` · `3. Protected deep-focus blocks` · `4. Reporting & workflow automation` · `5. Consolidated PM software` · `6. Voluntary staff "efficiency charter"`.
- **Visualization**: `portugal-redesign-mechanics` — `chart/horizontal_bar_chart` plotting the 5 exact Portuguese implementation and reversion percentages (`87%`, `75%`, `50%`, `38%`, `8%`).
- **Native-ready**: `portugal-redesign-mechanics=yes`
- **Fact IDs**: F018, F021, F028, F029, F040, F045, F047, F050, F065, F066, F067

---

### Part 3: Options, Risk Architecture & Gated Pilot Plan

#### Slide 08 - Strategic Option Evaluation Matrix

- **Audience move**: Executive committee comparing the full choice set → rules out Status Quo drift, Belgium-style compression, and premature firm-wide rollout, converging on Option D as the dominant risk-adjusted path.
- **Relationships**: Four mutually exclusive operating options (`contrast`) scored across five board decision criteria (`membership`), culminating in one explicit trade-off synthesis (`link` to P09 risk controls).
- **Composition**: Primary upper-to-middle zone carrying Native Semantic Table #2 (`option-evaluation-matrix`, 4 options × 6 columns) with deep slate header, subtle highlight tint on Option D (Recommended), and crisp semantic verdict tags (`REJECT`, `REJECT`, `REJECT`, `RECOMMENDED`); lower two-column trade-off synthesis distinguishing Empirical Grounding (left) from Illustrative Firm Trade-Off Judgment (right).
- **Title**: A gated staggered 100-80-100 pilot outperforms status quo, compressed hours, and firm-wide rollout
- **Core message**: Only Option D captures verified wellbeing and retention upside while maintaining 5-day client coverage, building an internal control baseline, and preserving contractual reversibility.
- **Content**:
  - Table (`option-evaluation-matrix`, 4 rows × 6 columns: `Option` | `Hours & Pay Basis` | `5-Day Client Coverage` | `Wellbeing & Retention` | `Reversibility & Risk` | `Board Verdict`):
    - `A. Status Quo (5-Day Standard)` | ~36.7h UK norm / 100% pay | Unchanged (5-day baseline) | Zero relief; misses 4DW retention signal (52% UK >25% pay eq.) | Zero transition risk; gradual talent drag | `DEFER / BASELINE` (use as internal control arm)
    - `B. Compressed Hours (Belgium Model)` | 38h in 4×9.5h / 100% pay (0% cut) | Partial (longer days, uneven cover) | Unproven; outside 100-80-100 definition (4DW Global) | Low legal cost; fatigue & culture friction risk | `REJECT` (not genuine hours reduction)
    - `C. Firm-Wide Immediate 100-80-100` | 32h target / 100% pay firm-wide | High exposure (no small-scale test) | High immediate appeal; risks 22% worse burnout if unredesigned | High reversal damage; only 10% UK cohort >100 staff | `REJECT` (unbounded commercial exposure)
    - `D. Gated 6-Month Staggered Pilot` | 32h target / 100% pay (revocable trial) | Protected via staggered Mon/Fri pods | Captures proven gains; tests against internal control practices | High reversibility (non-contractual; Month-3/6 kill gates) | `RECOMMENDED` (staged, evidence-led)
  - Lower Trade-Off Synthesis:
    - Left — `What External Evidence Resolves`: Universal/staggered schedules achieved 95% permanence vs. 60% for flexible models (UK 2024, small n); 2–3 months preparation is standard across UK, Portugal, and 6-country cohorts; keeping policy non-contractual during trial mirrors 39% of UK permanent adopters who preserved revocability.
    - Right — `Why Staggered Beats Universal Friday-Off Here (Scenario Judgment)`: A 200-person UK professional-services firm serves 5-day clients in a non-adopting sector. Universal Friday closure replicates the exact failure mode of the UK consultancy drop-out (F028); staggered A/B pods (half off Monday, half off Friday) keep client desks staffed 5 full days while still giving each participant an unbroken 3-day weekend.
- **Visualization**: `option-evaluation-matrix` — `table/comparison_matrix` evaluating Options A, B, C, and D across five decision criteria.
- **Native-ready**: `option-evaluation-matrix=yes`
- **Fact IDs**: F002, F004, F012, F017, F018, F025, F028, F029, F035, F045, F048, F063, F064, F068
- **Data class: scenario**: Option D pilot architecture, staggered Mon/Fri pod mechanics, and Option A–D verdicts are illustrative board-decision designs anchored to external evidence.

#### Slide 09 - Operational Risk & Role-Coverage Assessment

- **Audience move**: COO and practice heads worried about client SLA breaches, unbilled overtime, and partner pushback → see each documented failure mode mapped directly to a concrete operational control and clear Wave 1 role-eligibility tier.
- **Relationships**: Three documented risk mechanisms (`parent`) causally linked (`link`) via directional connectors to three concrete engineering controls, followed by a three-tier role-coverage partition (`membership`) of an illustrative 200-person firm.
- **Composition**: Upper primary zone structured as three crisp horizontal Risk → Control causal tracks using Office native preset shapes (`chevron` / `rightArrow` bridges + terracotta risk bars on left, steel-blue/forest-teal control panels on right, plus a crisp `diamond` audit-checkpoint marker `morph_gate_diamond` anchoring control verification); lower horizontal zone presents a clean three-tier Wave 1 Role-Coverage Eligibility band (Tier 1 Pilot-Ready / Tier 2 Conditional / Tier 3 Excluded from Wave 1).
- **Title**: Client coverage, billable-hour friction, and team equity are the primary failure modes to engineer out
- **Core message**: Every documented failure in professional services traces to three avoidable design flaws — universal closure, hours-only KPIs, and shadow fifth-day work.
- **Content**:
  - Track 01 — `Risk: Client & Stakeholder Pushback` (UK consultancy drop-out over non-adopting sector norms [F028]; Belgian sectoral barriers [F037]) → `Control: Staggered A/B Pods & Proactive Client Protocol` (Split each pilot practice 50/50 Mon-off / Fri-off to maintain 100% 5-day responsiveness [F004, F029]; pre-brief key accounts during 2–3 month prep [F048]; enforce shared client-dossier handoff templates).
  - Track 02 — `Risk: Billable Capacity Ceiling & KPI Blindness` (Fraser of Allander output ceiling [F060–F061]; Portugal 50% struggled to define productivity KPIs [F047]; YLaw/Ross return-day email spikes & HR load [F067]) → `Control: Output-Led Metrics & Dedicated Ops Support` (Lock pre-pilot baseline for realisation rate, on-time deliverable SLA, and client NPS before Day 1 [F048]; institute async handoff logs to curb post-off-day email surges; budget dedicated HR/ops coordination).
  - Track 03 — `Risk: Intra-Team Equity & Shadow Overtime` (UK consultancy small-team fairness breakdown [F028]; UK actual hours stalled at 34h with 15% working more [F011]; 22% higher burnout [F012]) → `Control: Mandatory Redesign, Overtime Cap & Control Arm` (Require ≥2 structural workflow cuts before launch [F021, F045]; prohibit unlogged fifth-day work; track weekly actual hours and burnout monthly; keep non-pilot practices as an explicit internal control group [F040, F050] with clear rotation eligibility if Gate 2 passes).
  - Lower Band — Illustrative Wave 1 Role-Coverage Segmentation (200-person firm — `Data class: scenario`):
    - `Tier 1 · Pilot-Ready (~60–80 staff)`: Project-based advisory & delivery practices with team depth for paired A/B cover.
    - `Tier 2 · Conditional (~60–80 staff)`: Client-facing account leads & specialist SMEs — eligible only with named A/B buddy sign-off and SLA handoff charter.
    - `Tier 3 · Excluded from Wave 1 (~40–60 staff)`: Sole-cover statutory/compliance desks, reception, and live IT ops — stay on 5-day baseline as part of control/support ring unless cross-trained.
- **Motion suggestion**: Risk-verification gate diamond (`morph_gate_diamond`) is a Morph candidate linking P09's control checkpoints into P10's formal Stage-Gate roadmap; the three Risk → Control tracks reveal top-to-bottom.
- **Fact IDs**: F004, F011, F012, F021, F028, F029, F037, F040, F045, F047, F048, F050, F060, F061, F067
- **Data class: scenario**: Three-tier 200-person headcount bands (~60–80 / ~60–80 / ~40–60) and A/B buddy governance mechanics are illustrative firm-design parameters, not external trial facts.

#### Slide 10 - 6-Month Stage-Gate Pilot Roadmap & Binding Kill Criteria

- **Audience move**: CFO and risk-averse partners demanding hard downside protection → gain an auditable 9-month (3m prep + 6m pilot) stage-gate timeline and five measurable red-line kill triggers before committing a penny.
- **Relationships**: Four sequential execution phases interleaved with two binding decision gates (`order`: Phase 0 → Phase 1 → Gate 1 → Phase 2 → Gate 2), backed by a five-dimension governance scorecard (`membership`) connecting each metric to its empirical failure anchor and red/green thresholds.
- **Composition**: Upper section displays a crisp horizontal Stage-Gate Process Roadmap built with Office native preset shapes (`pentagon` / `chevron` phase blocks + `diamond` Gate 1 & Gate 2 decision nodes, with `morph_gate_diamond` receiving Morph from P09 and `morph_decision_bar` anchoring Gate 2 for P11); lower section carries Native Semantic Table #3 (`pilot-kill-criteria`, 5 dimensions × 5 columns) with explicit `SCENARIO THRESHOLDS` header note and semantic forest-teal/terracotta threshold formatting.
- **Title**: Run 2–3 months of workflow redesign before a 6-month staggered pilot governed by hard kill gates
- **Core message**: Pre-committed Month-3 and Month-6 kill criteria turn an uncertain operating change into a bounded, reversible commercial experiment.
- **Content**:
  - Top Stage-Gate Process Flow (9-month total arc):
    - `Phase 0 (Months -3 to 0) · Prep & Redesign`: 8 structured workshops over 2–3 months (mirrors UK 2m & Portugal 3m prep [F002, F048, F063]); execute ≥2 mandatory workflow changes (meeting caps, async hygiene, focus blocks [F021, F045]); freeze baseline KPIs & internal control cohort [F040, F050].
    - `Phase 1 (Months 1–3) · Staggered Launch`: Wave 1 practices (~60–80 staff, Scenario) move to 32h staggered Mon/Fri at 100% pay under revocable trial charter [F025]; monthly tracking of hours, realisation, SLA, and burnout.
    - `Gate 1 (End Month 3) · Mid-Pilot Audit`: Independent internal review against kill triggers; catches early SLA drift and watches for Portugal's Month 3→6 indicator fade [F043]. Decision: Continue / Tune / Halt.
    - `Phase 2 (Months 4–6) & Gate 2 (Month 6) · Board Verdict`: Difference-in-differences audit vs. internal 5-day control practices. Board votes: Permanent (contract or revocable policy), Extend/Expand, or Revert to 5-day week.
  - Bottom Table (`pilot-kill-criteria` — **Illustrative Pilot Thresholds (`Data class: scenario`) anchored to empirical failure modes**, 5 rows × 5 columns: `Dimension` | `Primary KPI` | `Empirical Anchor` | `Proceed (Green)` | `Auto-Pause / Kill (Red)`):
    - `Client Delivery & SLA` | On-time deliverable rate & client NPS delta vs. control | SCDC 2 worse KPIs [F056]; UK consultancy drop-out [F028] | SLA ≥ baseline; zero major client escalations | >5% SLA slippage vs. control or ≥2 formal client complaints
    - `Commercial Realisation` | Net fee realisation & billable margin vs. control arm | UK/Germany non-sig. financials [F006, F051]; Eiser ceiling [F060] | Margin within ±2% of control arm | >4% realisation or margin erosion vs. control over 2 months
    - `Actual Hours & Shadow Work` | Median actual weekly hours & % working fifth day | UK stalled at 34h, 15% up [F011]; Portugal 36.5h [F040] | ≤33.5h actual avg; <10% recurring 5th-day work | >35h actual avg or >15% staff logging higher hours
    - `Burnout & Team Equity` | Burnout score delta & intra-team fairness pulse | UK 22% worse burnout [F012]; Portugal M3→M6 dip [F043] | ≥50% burnout improved; fairness score ≥ baseline | Burnout worsens for >20% or equity gap triggers resignations
    - `Ops & Cover Cost` | Unplanned temp/overtime spend & HR admin hours | YLaw/Ross HR friction [F067]; Portugal 1 firm +4.5% staff [F047] | Net headcount/cover cost ≤ +1% of cohort payroll | Cover/temp cost > +2.5% of payroll or partner bottleneck
- **Visualization**: `pilot-kill-criteria` — `table/metric_table` specifying the five-dimension governance scorecard and binding kill thresholds.
- **Native-ready**: `pilot-kill-criteria=yes`
- **Motion suggestion**: Gate 1 diamond (`morph_gate_diamond`) receives Morph continuity from P09; Gate 2 Board Verdict bar (`morph_decision_bar`) is a Morph candidate transitioning into P11's Board Resolution header bar.
- **Fact IDs**: F002, F006, F011, F012, F021, F025, F028, F040, F043, F045, F047, F048, F050, F051, F056, F060, F063, F067
- **Data class: scenario**: All numerical Green/Red kill thresholds (±2%, >4%, ≤33.5h, >35h, >5% SLA, +1%/+2.5% payroll) and Wave 1 sizing (~60–80 staff) are illustrative recommended governance parameters, not empirical trial statistics.

#### Slide 11 - Board Decision Agenda & Immediate Next Steps

- **Audience move**: Committee finishes the memo ready to act → confronts three crisp, low-regret resolutions that authorise preparation and measurement without prematurely committing to permanent adoption.
- **Relationships**: Three numbered board resolutions (`order` R1 → R2 → R3) mapped to owners, deadlines, and vote boxes (`membership`), anchored by a final provenance-and-audit closure band (`link` back to the 72-fact corpus).
- **Composition**: Calm, breathing executive resolution page — top decision header bar (`morph_decision_bar` Morph endpoint) leading directly into three generous horizontal resolution rows (`R1`, `R2`, `R3`), each accented by an Office preset tag (`homePlate` / `pentagon`), crisp resolution motion text, empirical justification, accountable owner, target date, and clean `APPROVE / DEFER / REJECT` vote checkboxes; lower evidence provenance & 90-day governance checklist strip anchoring full traceability.
- **Closing impact**: Binding takeaway — "Vote today on preparation and measurement — never on permanence before internal control-arm evidence exists." Composition is a Reference.
- **Title**: Three committee resolutions to launch Phase 0 without committing to permanence
- **Core message**: Even if Gate 1 or Gate 2 halts the pilot, Phase 0 workflow redesign pays permanent productivity dividends across the firm.
- **Content**:
  - Resolution R1 — `Authorise 12-Week Phase 0 Workflow Redesign` (Owner: COO & Practice Heads · Target: Weeks 1–12): Mandate ≥2 firm-wide process reforms (meeting caps, protected focus blocks, async handoff norms) and 8 structured prep workshops [F002, F021, F045, F048]. Low-regret upside: raises efficiency even if the pilot never launches. Vote: `[ ] Approve  [ ] Defer  [ ] Reject`.
  - Resolution R2 — `Select Wave 1 Pilot & Internal Control Cohorts` (Owner: Managing Partner & CFO · Target: Day 30): Nominate 2 staggered-capable practices (~60–80 staff, Scenario) as Wave 1 pilot arm and 2 matched practices as unreduced 5-day control arm; lock baseline realisation, SLA, hours, and burnout metrics before Day 1 [F040, F047, F050]. Vote: `[ ] Approve  [ ] Defer  [ ] Reject`.
  - Resolution R3 — `Ratify Binding Kill Criteria & Non-Contractual Trial Charter` (Owner: CFO & HR Director · Target: Day 45): Approve Month-3 and Month-6 red-line halt triggers (P10) and issue trial participation explicitly as a revocable 6-month experiment with zero contractual entitlement until post-Month-6 board ratification [F025, F043, F056]. Vote: `[ ] Approve  [ ] Defer  [ ] Reject`.
  - Bottom Provenance & Audit Closure Strip:
    - `Evidence Integrity`: Every empirical statistic in this memo traces to 72 verified external facts (`F001–F072`) across 27 sources (`sources/four_day_week_research.facts.json`), retaining all six documented source conflicts (Iceland scope, SCDC audit vs. headline, UK non-significance, sector base skew, nominal vs. actual hours, 2014 replacement-cost vintage).
    - `Zero Unverified Firm Claims`: All Wave 1 sizing, role tiers, and kill-gate numerical thresholds (P08–P11) are explicitly tagged as illustrative pilot-design scenarios pending internal baseline calibration in Resolution R2.
- **Motion suggestion**: Top decision header bar (`morph_decision_bar`) receives Morph continuity from P10's Gate 2 verdict bar; the three resolutions reveal cleanly in sequence (`R1` → `R2` → `R3`).
- **Fact IDs**: F002, F021, F025, F040, F043, F045, F047, F048, F050, F056
- **Data class: scenario**: Resolutions R1–R3, Day-30/Day-45/Week-12 target dates, and Wave 1 cohort counts (~60–80 staff) are recommended executive-governance actions, not external trial data.

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/` (`01_cover.md` through `11_board_decision.md`, split from `notes/total.md`)
- **Content**: Executive boardroom briefing script grounded strictly in each page's visible SVG evidence and `sources/four_day_week_research.facts.json`; open every slide with its governing conclusion, contextualize headline figures directly beside their methodological caveats, explicitly distinguish empirical evidence from recommended pilot design parameters, and bridge smoothly across the three narrative parts.
- **Total duration**: 15–18 minutes (executive committee pre-read walk-through and Q&A framing)
- **Notes style**: Formal, authoritative, candid boardroom-advisor register (`pyramid` voice — conclusion first, concise supporting facts in flowing prose, transparent about limits and trade-offs)
- **Presentation purpose**: Lay out empirical international and UK evidence on the 100-80-100 four-day week alongside methodological limits, null/negative outcomes, and consultancy failure modes; compare four concrete operating options; and equip the committee to vote on a gated, reversible 6-month pilot
