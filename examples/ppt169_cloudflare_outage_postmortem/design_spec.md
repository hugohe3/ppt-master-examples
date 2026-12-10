<!-- ppt-master-schema: design-spec/v1 -->
# Cloudflare Outage Postmortem (18 Nov 2025) - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | cloudflare_outage_postmortem_v3 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 12 |
| Primary Language | en-US |
| Target Audience | Site-reliability engineers, platform architects, incident commanders, and engineering leaders relying on global edge infrastructure; secondary readers are reliability reviewers reading this postmortem asynchronously as a blameless forensic dossier. |
| Communication Intent | Record and hand off a source-anchored forensic reconstruction of the 18 November 2025 Cloudflare outage first; explain the exact ClickHouse-to-Rust-panic mechanism and 5-minute oscillation that prolonged diagnosis; compare the recurring 2019 vs 2025 systemic propagation condition; and evaluate controls, published commitments, and unresolved gaps without fabricating missing data. |
| Desired Audience Outcome | Readers can state the exact 11:28–17:06 UTC window (5h 38m), trace the permissions → SQL → >200-feature Rust unwrap() panic chain, explain the 3-minute detection vs 2h 53m diagnosis gap, distinguish FL2 HTTP 5xx failures from FL1 silent bot_score=0 false positives, recognize the shared 2019/2025 global-config blast radius, and audit the four published actions and five unsettled questions. |
| Core Message / Ask / Action | A routine ClickHouse permissions change at 11:05 UTC doubled a Bot Management feature file past a hardcoded 200-feature preallocation cap, crashing FL2 proxies with HTTP 5xx and silently zeroing FL1 bot scores. Alerting fired in 3 minutes, but 5-minute cluster oscillation made the internal bug masquerade as a DDoS attack for nearly three hours—exposing the same unstaged global-config propagation condition behind Cloudflare's July 2019 outage. |
| Delivery Context | Primary: asynchronous forensic engineering dossier circulated across SRE and platform leadership, plus a 25-minute projected blameless postmortem walkthrough. |
| Artifact Afterlife | Durable engineering audit record, architectural design review reference, and standalone leave-behind where individual summary, surface impact, mechanism, comparison, and accountability slides stand on their own. |
| Reading Mode | text |
| Content Strategy | Stay close with zero fabrication. Every timestamp, duration, product surface, SQL query, Rust panic string, and 2019 comparison figure comes verbatim or by exact arithmetic from Cloudflare's published 18 November 2025 and 2 July 2019 postmortems. Elapsed durations are derived from the 11:28 UTC timeline-table start; unpublished figures are marked NO DATA or UNCONFIRMED; the 5-minute oscillation curve carries explicit scenario/schematic labeling with no fabricated error-rate scale. |
| Design Style | Elevated Swiss-Minimal Postmortem Dossier — custom synthesis of `swiss-minimal` and `data-journalism` honoring the bright stark-white engineering publication aesthetic (`#FFFFFF` / `#F7F8FA` fields, authoritative `#1C2630` charcoal-slate structural spine and rules, crisp 0–2px rectangular frames, disciplined 4-state semantic severity palette, calibrated native charts, native semantic tables, and custom forensic vector diagrams). |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction (full 12-slide formal engineering speaker notes grounded in final SVGs) |
| Custom Animations | enabled — explicit user instruction (full-spectrum physically safe native PowerPoint motion with diverse transitions, deterministic Morph chains, emphasis beats, verified in-bounds motion paths, exit replacement, and interactive click-to-reveal audit) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 56 px left/right, 40 px top, 36 px bottom (P01 and P12 reserve a 104 px charcoal-slate architectural spine on the left) |
| Content Area | x 56–1224, y 40–684 (1168 × 644) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: briefing, narrative
- **Mode Behavior**: Combine `briefing` factual completeness, blameless neutrality, and scan-ready tabular/chart lookup with a `narrative` investigative arc (verdict & scope → symptom confusion → 5-minute oscillation trap → SQL-to-Rust mechanism → four converging factors → 6-year systemic echo → controls, accountability & open audit trail).
- **Visual style**: custom
- **Visual Style References**: swiss-minimal, data-journalism
- **Visual Style Behavior**: Bright, flat Swiss-editorial publication aesthetic on stark white (`#FFFFFF`) and cool light-paper (`#F7F8FA` / `#F1F4F7`) surfaces. Anchor P01 and P12 with a full-height deep charcoal-slate (`#1C2630`) left structural spine carrying a subtle crimson accent rule; organize interior spreads on a strict modular grid with crisp 0–2 px rectangular architectural frames, single-weight hairline dividers (`#D7DDE3`), wide visual breathing room, calibrated inline native charts, clean ruled semantic tables, verbatim monospace code plates, and zero shadows, gradients, or ornamental clutter. Restrict color strictly to the 4-state operational severity taxonomy (slate normal, brick crimson critical, ochre amber degraded, forest emerald recovered) plus restrained soft tint backplates for semantic zones.
- **Theme**: Elevated Swiss-Minimal Blameless Postmortem — a clean horizontal UTC Severity Rail (`11:05 → 17:06 UTC`) and modular phase telemetry strip carry cross-slide orientation and deterministic Morph continuity across incident phases without competing with forensic evidence.
- **Tone**: Blameless, candid, forensic, and publication-grade; marks observed facts, derived arithmetic, scenario schematics, cross-incident inferences, and unpublished `NO DATA` gaps explicitly.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | Stark Swiss white primary canvas across all 12 slides |
| Secondary background | #F7F8FA | Subtle light-paper elevation for evidence panels, alternating table rows, and chart plot zones |
| Primary | #1C2630 | Authoritative deep charcoal-slate — cover/closing structural spine, major titles, table header rules, primary anchors |
| Accent | #B4342C | Brick Crimson (Critical) — HTTP 5xx faults, Rust panic, >200 limit breach, cover UTC hero window, fault beam |
| Secondary accent | #2E7D5B | Forest Emerald (Recovered) — 13:05 proxy bypass relief, known-good restore, 17:06 restoration, protective controls |
| Body text | #1F2933 | High-contrast charcoal primary body ink (>14:1 on white) |
| Secondary text | #52606D | Cool-slate subtitles, metadata captions, source attributions, and page numbers (>6:1 on white) |
| Divider | #D7DDE3 | Swiss architectural hairline rules, table row borders, and clean frame strokes |

Recurring semantic roles locked alongside the core palette: `surface` `#F1F4F7` (cool-slate tint for verbatim SQL/Rust code plates and framed evidence badges), `grid` `#E4E8EC` (subtle chart gridlines lighter than structural dividers), `degraded` `#B7791F` (Ochre Amber for degraded surfaces, Dashboard login dips, `NO DATA` audit markers, and timestamp conflicts; darkened local text shade `#8E5B10` used for small labels on light tints for WCAG AA legibility), and `normal` `#4A5568` (Slate Normal for pre-incident `11:05` baseline, unaffected FL1 cohort, and 2019 comparison baseline bars).

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Crisp neo-grotesque; authoritative hierarchy via weight and disciplined Swiss spacing | Arial | — | sans-serif |
| Body | Matching neutral grotesque for effortless high-density technical prose and tables | Arial | — | sans-serif |
| Data | Monospace lining figures for UTC timestamps, elapsed minutes, chart axes, and tabular metrics | Consolas | — | monospace |
| Code | Compact monospace for verbatim ClickHouse SQL queries, Rust panic traces, and HTTP codes | Consolas | — | monospace |
| Display | Monospace architectural hero numerals for incident windows, duration gaps, and phase counters | Consolas | — | monospace |
| Label | Compact uppercase monospace section kickers, severity state tags, and claim-class badges | Consolas | — | monospace |

- **Title stack**: Arial, sans-serif
- **Body stack**: Arial, sans-serif
- **Data stack**: Consolas, monospace
- **Code stack**: Consolas, monospace
- **Display stack**: Consolas, monospace
- **Label stack**: Consolas, monospace
- **Role rationale**: Pairing neutral grotesque `Arial` for editorial prose and headlines with tabular `Consolas` monospace for UTC clocks, durations, verbatim SQL/Rust code, and state telemetry preserves the authentic engineering postmortem identity while guaranteeing strict vertical digit alignment across timelines, charts, and tables.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 48 |
| Display | 44 |
| Title | 32 |
| Subtitle | 22 |
| Lead | 20 |
| Body | 18 |
| Data | 15 |
| Code | 14 |
| Annotation | 14 |
| Footnote | 12 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Left-aligned Swiss kicker + sharp assertion headline establish the finding immediately; a single horizontal hairline rule separates header from structured evidence; primary visual centerpiece (calibrated native chart, native semantic table, or architectural forensic diagram) anchors the main band; crisp source line and two-digit page index anchor the bottom margin.
- **Composition tendency**: Distinct Swiss editorial grids across every consecutive page — iconic charcoal-spine cover, 4-clock strip + horizontal bar chart + 2×2 ruled evidence grid, severity counter band + full-width native surface table + latency strip, asymmetric 3-lane dual-proxy architecture diagram, publication area chart + ClickHouse gradual-rollout sidebar, dual-act horizontal forensic chronology, 56/40 split duration column chart + interactive click-to-reveal symptom audit, 5-stage chevron mechanism chain + side-by-side SQL/Rust capacity plates, 4-plane Swiss-Cheese alignment diagram, 2019-vs-2025 grouped bar chart + dual-era spec cards, emerald 3-control strip + native governance accountability table, and charcoal-spine closing audit dossier.
- **Cross-page continuity**: Full-height charcoal-slate architectural left spine bookends P01 and P12; a clean horizontal UTC Severity Rail (`11:05 → 17:06 UTC`) and modular phase markers carry deterministic Morph continuity across chronological transitions without cluttering non-timeline spreads.
- **Spacing posture**: Variable by page rhythm — generous stark-white negative space on `anchor` (P01, P12) and `breathing` (P04, P08, P09) spreads; rigorous multi-column publication density on `dense` data, table, and timeline spreads (P02, P03, P05, P06, P07, P10, P11).
- **Spacing anchors**: page margin 56 px, block gap 20 px, column gutter 24 px, corner radius 2 px, body leading 25 px.

## VI. Icon Usage Specification

- **Primary bundled library**: chunk-filled
- **Brand-logo library**: simple-icons

| Icon Path | Suitable Scenarios |
| --- | --- |
| chunk-filled/clock | UTC timestamps, incident duration windows, elapsed phase markers |
| chunk-filled/alarm-clock | Automated 3-minute synthetic detection alert and 5-minute regeneration cycle |
| chunk-filled/triangle-exclamation | Degraded surface status, warnings, and governance NO DATA flags |
| chunk-filled/octagon-exclamation | Critical HTTP 5xx faults, Rust panic crashes, and 200-feature cap breaches |
| chunk-filled/circle-x | Failed HTTP requests, Turnstile failures, and blocked Dashboard logins |
| chunk-filled/circle-checkmark | Recovered state, 13:05 proxy bypass active, and protective controls that held |
| chunk-filled/circle-minus | Pre-incident 11:05 normal baseline and unaffected non-bot-score customer cohort |
| chunk-filled/circle-question | Open unresolved questions and unconfirmed audit items |
| chunk-filled/shield | Security modules, Bot Management, and 2019 WAF managed rules |
| chunk-filled/shield-check | Systemic hardening, global kill switches, and untrusted-input validation |
| chunk-filled/server | Core Frontline proxy nodes (FL1 / FL2), Pingora, and edge PoPs |
| chunk-filled/database | ClickHouse distributed shards (`default` distributed vs `r0` underlying) |
| chunk-filled/code | Verbatim SQL metadata query and feature-file generator logic |
| chunk-filled/terminal | Rust `fl2_worker_thread` panic output and incident command |
| chunk-filled/bolt | Rapid global propagation (Quicksilver / 5-min push) and bypass action |
| chunk-filled/globe | Worldwide Cloudflare edge network propagation and global blast radius |
| chunk-filled/lock-closed | Cloudflare Access authentication and explicit `r0` permission grants |
| chunk-filled/lock-open | Unbounded failure path and missing database predicate exposure |
| chunk-filled/layers | Dual-proxy migration architecture and 4-layer Swiss-Cheese defense alignment |
| chunk-filled/wrench | Remediation workstreams and manual last-known-good queue restoration |
| chunk-filled/link | Clickable primary-source blog URLs and verification provenance |
| chunk-filled/eye | Observability CPU overhead and interactive click-to-reveal forensic cues |
| chunk-filled/arrows-rotate-clockwise | 5-minute periodic ClickHouse query regeneration loop |
| chunk-filled/files | Doubled Bot Management ML feature configuration file |
| simple-icons/cloudflare | Cloudflare brand mark on P01 cover spine, architecture, and P12 closing dossier |
| simple-icons/clickhouse | ClickHouse brand mark in P05 oscillation rollout and P08 SQL query plate |
| simple-icons/rust | Rust brand mark in P04 FL2 lane and P08 `Result::unwrap()` panic plate |
| simple-icons/cloudflareworkers | Cloudflare Workers KV brand mark in P03/P06 impact & 13:05 proxy bypass |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | horizontal_bar_chart | Exact derived elapsed minutes from 11:28 UTC impact start across seven published incident milestones |
| P03 | table | record_table | Six impacted Cloudflare product surfaces grouped by Critical vs Degraded severity with published scope |
| P05 | chart | area_chart | Scenario/schematic reconstruction of 5-minute oscillating 5xx error volume across 11:05–17:06 UTC |
| P07 | chart | column_chart | Exact minute accounting of all 338 outage minutes across five operational response phases |
| P10 | chart | grouped_bar_chart | Side-by-side phase-duration comparison in minutes between the 2 July 2019 and 18 November 2025 outages |
| P11 | table | record_table | Four published corrective actions mapped to class, target factor, and NO DATA audit columns for Owner, Due, and Verification |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

No raster or AI-generated image resources are planned. This Swiss-Minimal forensic dossier uses 100% pure native DrawingML vector geometry, calibrated native charts, native semantic tables, Office preset shapes, and synced vector icons.

## IX. Content Outline

### Part 1: Incident Verdict, Scope & Dual-Proxy Impact

#### Slide 01 - Cover: Blameless Engineering Postmortem (18 Nov 2025)

- **Audience move**: Has seen headline speculation about a major Cloudflare outage → anchors immediately on the exact 5h 38m UTC incident window, Cloudflare's verbatim non-attack verdict, and strict primary-source boundaries.
- **Relationships**: none
- **Cover impact**: Binding hook — Cloudflare's stark editorial verdict ("A database permissions change, not an attack, stopped Cloudflare's core traffic on 18 November 2025") paired directly with the verbatim non-attack quote and bold monospace crimson `11:28 → 17:06 UTC` (`5h 38m`) window on a crisp Swiss-white page framed by a full-height charcoal-slate architectural spine.
- **Composition**: Stark white (`#FFFFFF`) Swiss poster cover with a full-height deep charcoal-slate (`#1C2630`) left structural spine carrying the crisp white Cloudflare brand mark at top and a restrained brick-crimson accent bar near bottom; right field holds uppercase dossier kicker, bold multi-line charcoal headline, hairline-ruled verbatim quote block, bold crimson Consolas `11:28 → 17:06 UTC` display timestamp paired with compact derived duration facts (`5h 38m` total · `3h 02m` to core recovery · `6` surfaces), clean horizontal 4-state UTC Severity Rail at lower margin (`morph-rail`), and primary-source footer.
- **Title**: A database permissions change, not an attack, stopped Cloudflare's core traffic on 18 November 2025
- **Core message**: A routine ClickHouse permissions change—not a cyber attack—disrupted Cloudflare core traffic from 11:28 to 17:06 UTC across six product surfaces.
- **Content**:
  - Classification kicker: `BLAMELESS ENGINEERING POSTMORTEM · INCIDENT DOSSIER · ALL TIMES UTC`
  - Verbatim non-attack verdict: "The issue was not caused, directly or indirectly, by a cyber attack or malicious activity of any kind." — Cloudflare Blog, 18 November 2025
  - Hero UTC window: `11:28 → 17:06 UTC` (`5 h 38 min` from first customer errors to full restoration; `3 h 02 min` to core traffic recovery at `14:30 UTC` — derived from the published timeline)
  - Recurring 4-state UTC Severity Rail (`morph-rail`): `11:05 NORMAL` → `11:28 CRITICAL` → `13:05 BYPASS` → `14:30 DEGRADED / MAIN FIX` → `17:06 RECOVERED`
  - Attribution line: Source: Cloudflare, "Cloudflare outage on November 18, 2025" (Matthew Prince) & July 2, 2019 comparison postmortem. All times UTC.
- **Fact IDs**: source-2025 opening & paragraph 3; source-2025 timeline table (11:05, 11:28, 14:30, 17:06 UTC).
- **Motion suggestion**: Establish `morph-rail` (UTC Severity Rail) and `morph-state-bar` as deterministic Morph carriers into Slide 02; sequence crisp headline, verbatim quote, and crimson UTC clock reveal with restrained editorial pacing.

#### Slide 02 - Incident Summary & Elapsed Milestone Profile

- **Audience move**: Knows the incident window and non-attack verdict → absorbs the four key UTC milestones, the exact 4-part causal summary, and the chronological elapsed-minute profile on one self-contained executive page.
- **Relationships**: link — 11:05 permissions change caused duplicate query rows, doubling the Bot Management feature file past the 200-feature cap and triggering global 5xx errors; order — seven published UTC timestamps advance monotonically from 11:28 UTC impact onset to 17:06 UTC full restoration.
- **Composition**: Crisp stark white (`#FFFFFF`) Swiss executive spread elevating the original 4-clock layout. Top compact morphed UTC Severity Rail (`morph-rail`) + hairline rule; upper 4-column UTC Milestone Band (`11:05 NORMAL` Slate · `11:28 CRITICAL` Crimson · `14:30 MAIN FIX` Ochre · `17:06 RECOVERED` Emerald) in large Consolas lining figures; lower asymmetric 54% / 43% split placing **Native Chart #1 (`incident-milestones`, `chart/horizontal_bar_chart`)** on left against a clean 2×2 hairline-ruled forensic brief (`TRIGGER`, `MECHANISM`, `SCOPE`, `RECOVERY`) on right.
- **Title**: One feature file doubled in size and a fixed 200-feature limit turned it into a global 5xx event
- **Core message**: The failure occurred in the ingestion of Cloudflare's own self-generated configuration—not external traffic—taking 182 minutes to restore core routing and 338 minutes to clear downstream restarts.
- **Content**:
  - Governing deck line: The failure was in the ingestion of Cloudflare's own generated configuration, not in the traffic that configuration governs.
  - 4-State UTC Milestone Strip:
    - `11:05` (`NORMAL · CHANGE DEPLOYED`): Database access control change deployed
    - `11:28` (`CRITICAL · IMPACT STARTS`): First errors observed on customer HTTP traffic
    - `14:30` (`DEGRADED · MAIN IMPACT ENDS`): Correct configuration file deployed globally
    - `17:06` (`RECOVERED · ALL RESOLVED`): All downstream services restarted and restored
  - Native horizontal bar chart (`incident-milestones`) of exact derived elapsed minutes from `11:28 UTC`: `11:31 Auto-detect (3m)`, `11:35 Incident call (7m)`, `13:05 KV/Access bypass (97m)`, `13:37 Rollback focus (129m)`, `14:24 Bad file halted (176m)`, `14:30 Core restored (182m)`, `17:06 All normal (338m)`
  - 2×2 Ruled Forensic Brief:
    - `TRIGGER`: Permissions change on ClickHouse made query output duplicate entries into Bot Management feature file.
    - `MECHANISM`: File doubled past bots module's preallocated cap of `200` features (against `~60` in active use).
    - `SCOPE`: Core CDN & security, Turnstile, Workers KV, Dashboard, Email Security, and Access affected asymmetrically.
    - `RECOVERY`: Core traffic stabilized `6 min` after halting bad pushes (`14:24 → 14:30`); remaining restarts took `156 min` until `17:06`.
- **Visualization**: `incident-milestones` — native horizontal bar chart (`chart/horizontal_bar_chart`), 7 elapsed milestones in exact derived minutes from 11:28 UTC (`3, 7, 97, 129, 176, 182, 338`). `Native-ready`: incident-milestones=yes
- **Fact IDs**: source-2025 timeline table; source-2025 memory-preallocation section; source-2025 impact table.
- **Motion suggestion**: Morph `morph-rail` and `morph-state-bar` from P01 into P02's compact top bar; cascade-reveal the four UTC milestone clocks, wipe in the milestone chart, and spotlight the `182m / 338m` restoration boundary.

#### Slide 03 - Impact Across Six Product Surfaces

- **Audience move**: Assumes every Cloudflare service failed identically → inspects the exact published impact on all six product surfaces plus the separate observability-driven CDN latency spike.
- **Relationships**: membership — six product surfaces compose the published impact inventory; contrast — four surfaces entered Critical error-returning failure (`Core CDN & Security`, `Turnstile`, `Workers KV`, `Access`) while two surfaces entered Degraded partial failure (`Dashboard`, `Email Security`).
- **Composition**: Bright Swiss editorial data spread. Header + two clean rectangular architectural severity summary blocks (`4 CRITICAL · Error-Returning` with brick-crimson left bar vs `2 DEGRADED · Partial Operation` with ochre left bar); dominating central **Native Semantic Table #1 (`impact-by-surface`, `table/record_table`)** with stark charcoal header bar and crisp `#D7DDE3` row rules; bottom tinted `#F7F8FA` hairline-framed secondary-effect evidence band documenting CDN latency elevation from debugging & observability CPU consumption.
- **Title**: Six product surfaces were affected: four returned errors while two degraded without full failure
- **Core message**: Impact was asymmetrical—core proxy dependents served HTTP 5xx or blocked authentication, while Dashboard broke indirectly via Turnstile and Email Security kept delivering mail.
- **Content**:
  - Severity counter bar: `4 CRITICAL` (`Core CDN & Security`, `Turnstile`, `Workers KV`, `Access`) · `2 DEGRADED` (`Dashboard`, `Email Security`)
  - Native semantic table (`impact-by-surface`, 6 rows × 3 columns: `Severity`, `Product Surface`, `Published Impact & Scope`):
    - `CRITICAL` | `Core CDN & Security` | HTTP 5xx status codes served to end users on traffic depending on Bot Management
    - `CRITICAL` | `Turnstile` | Failed to load across customer sites and Cloudflare's own login page
    - `CRITICAL` | `Workers KV` | Significantly elevated HTTP 5xx as requests to KV's front-end gateway hit failing core proxy
    - `CRITICAL` | `Access` | Widespread auth failures until 13:05 rollback; existing sessions unaffected; failed logins hit error page (never reached target app); config updates failed or propagated slowly
    - `DEGRADED` | `Dashboard` | Mostly operational, but most users unable to log in due to Turnstile outage & Workers KV reliance (two dips: `11:30–13:10` and `14:40–15:30`)
    - `DEGRADED` | `Email Security` | Mail processing & delivery unaffected; temporary loss of IP reputation source reduced spam accuracy & new-domain-age checks; failed Auto Move actions reviewed & remediated (no critical impact)
  - Secondary Effect Band (`OBSERVED SECONDARY EFFECT`): **Elevated CDN Response Latency** — debugging and observability systems consumed heavy CPU automatically enriching uncaught 5xx errors with additional debug payloads.
- **Visualization**: `impact-by-surface` — native semantic table (`table/record_table`), 6 rows × 3 columns (`Severity`, `Product Surface`, `Published Impact & Scope`). `Native-ready`: impact-by-surface=yes
- **Fact IDs**: source-2025 impact table; source-2025 latency paragraph; source-2025 other-impact section.
- **Motion suggestion**: Enter with a `cover` slide transition; stagger the 4-vs-2 severity counters, reveal the native semantic table, and emphasize the bottom observability-CPU latency evidence band.

#### Slide 04 - Dual-Proxy Asymmetry: FL2 Loud Panic vs FL1 Silent Zero

- **Audience move**: Assumes every customer saw HTTP 5xx error pages → understands how an unrelated in-flight proxy migration split the exact same bad file into loud FL2 panics, silent FL1 bot-score-0 false positives, and zero impact for non-bot-score traffic.
- **Relationships**: link — incoming HTTP/TLS traffic enters Frontline core proxy (`FL2` or `FL1`) before Pingora cache/origin; contrast — `FL2` failed loudly with Rust `unwrap()` HTTP 5xx panics while `FL1` failed silently by setting `bot_score = 0`; membership — a third FL1 cohort not using bot scores in rules observed zero impact.
- **Composition**: Bright Swiss architectural breathing spread on `#FFFFFF` with crisp hairline schematic lanes and flat semantic zone fills. Left ingress column (`Browser / API / Automated` → `HTTP & TLS Termination` → `Shared Bad Feature File >200`) splits into two wide horizontal tracks — upper track **`FL2` New Rust Core Proxy** (pale crimson tint `#FDF2F2`, brick-crimson left structural bar, Rust mark, loud `HTTP 5xx PANIC`) and lower track **`FL1` Legacy Core Proxy** (pale ochre tint `#FDF8EE`, ochre left structural bar, silent `bot_score = 0` false positives) — feeding into right-hand **`Pingora` Cache / Origin** column; anchored below by a cool-slate/emerald horizontal evidence bar for Cohort 3 (unaffected FL1 traffic, explaining why the `13:05` bypass worked!).
- **Title**: An unrelated proxy migration split one oversized file into loud FL2 crashes and silent FL1 false positives
- **Core message**: Customers on the new FL2 Rust engine received immediate HTTP 5xx errors; customers on legacy FL1 saw no error pages, but every request defaulted to bot_score = 0.
- **Content**:
  - Request path: `HTTP / TLS Termination` → `Core Proxy (Frontline: FL2 or FL1)` executing domain modules (WAF, DDoS, Bot Management, Workers/R2) → `Pingora` (cache lookups / origin fetches)
  - Track A — `FL2` (New Rust Core Proxy · `CRITICAL · LOUD FAILURE`): Oversized feature file hit 200-feature limit → unhandled `Result::unwrap()` panic → immediate **HTTP 5xx** on traffic relying on Bot Management (cascading into Workers KV and Access)
  - Track B — `FL1` (Legacy Core Proxy · `DEGRADED · SILENT FAILURE`): Zero HTTP 5xx errors returned, but bot scores failed to generate → **all traffic assigned `bot_score = 0`** → customers with bot-blocking rules suffered large **false-positive blocks**
  - Cohort C — Unaffected Legacy Cohort (`NORMAL · ZERO IMPACT`): FL1 customers **not** referencing bot scores in firewall rules observed **no impact**; this asymmetry created the operational fallback used at `13:05 UTC` for Workers KV and Access
  - Provenance tag: `OBSERVED ARCHITECTURAL SPLIT · Cloudflare Blog (18 Nov 2025)`
- **Fact IDs**: source-2025 "How Cloudflare processes requests" and FL/FL2 paragraphs; source-2025 timeline 13:05.
- **Motion suggestion**: Enter with a `split` transition mirroring the dual-proxy fork; animate a small fault indicator cleanly along the open ingress track into FL2 (`path_right`, strictly in-bounds), retire the FL2 healthy badge via `exit_fade` before revealing `HTTP 5xx PANIC`, and spotlight `bot_score = 0` on FL1.

### Part 2: Oscillation Trap & Incident Chronology

#### Slide 05 - The 5-Minute Oscillation Trap

- **Audience move**: Wonders why a global outage resisted diagnosis for nearly three hours → sees how gradual ClickHouse rollout turned a 5-minute file refresh into alternating global spikes and recoveries that mimicked an external attack.
- **Relationships**: order — the feature file regenerated every 5 minutes across `11:05–17:06 UTC`; contrast — queries hitting non-updated ClickHouse shards produced valid files (brief recovery) while updated shards emitted doubled files (global 5xx spike) until every shard converged; link — unusual fail-recover oscillation steered responders toward an attack hypothesis.
- **Composition**: Publication-grade Swiss data-journalism spread on `#FFFFFF` with `#F7F8FA` framed plot & sidebar zones. Top compact `morph-cycle-badge` (`5-MIN CYCLE`) and `morph-rail`; left 60% houses **Native Chart #2 (`oscillation-schematic`, `chart/area_chart`)** in crisp brick-crimson stroke & soft rose fill over exact UTC milestones (`11:05 → 17:06`), with an unmistakable hairline-boxed `SCENARIO / SCHEMATIC` provenance strip directly below the X-axis; right 36% houses a clean architectural ClickHouse Shard Rollout diagram (`Un-updated shard → default only → GOOD` vs `Updated shard → default + r0 → >200 BAD` → `All shards updated → Failing plateau`).
- **Title**: A 5-minute ClickHouse rollout cycle made an internal config defect oscillate like a live attack
- **Core message**: Because explicit permissions rolled out gradually across ClickHouse shards, every 5-minute query emitted either a valid or oversized file—causing global 5xx errors to spike and self-heal until all shards converged.
- **Content**:
  - Native schematic area chart (`oscillation-schematic`) across 13 published/anchored UTC clock points (`11:05`, `11:28`, `11:35`, `11:45`, `11:55`, `12:10`, `12:30`, `13:05`, `13:37`, `14:24`, `14:30`, `15:30`, `17:06`) illustrating baseline → oscillating 5-min good/bad waves → stabilized failing plateau → `13:05` bypass drop → `14:30` global fix → `17:06` restart tail
  - Explicit provenance disclaimer: `DATA CLASS: SCENARIO / SCHEMATIC — X-axis UTC timestamps are published facts; Y-axis shows relative failure state only (Cloudflare published no error-rate magnitude).`
  - ClickHouse Cluster Rollout Sidebar:
    - Step 1: Query runs every `5 min` across distributed ClickHouse cluster
    - Branch A (`UN-UPDATED SHARD`): Only `default` metadata visible → valid file (`~60` features) → brief global recovery
    - Branch B (`UPDATED SHARD`): `default + r0` metadata visible → doubled file (`>200` features) → global `5xx` spike
    - Convergence (`ALL SHARDS UPDATED`): Every node emits bad file → oscillation stops and stabilizes in continuous failure
- **Visualization**: `oscillation-schematic` — native area chart (`chart/area_chart`), 1 schematic series across 13 UTC clock points (`Data class: scenario` relative state 0–100). `Native-ready`: oscillation-schematic=yes
- **Data class: scenario**: Y-axis relative failure-state values (`2, 85, 18, 88, 22, 92, 95, 62, 65, 64, 14, 10, 2`) are schematic shape markers only because Cloudflare stated the oscillating pattern and UTC timestamps without publishing numerical error rates.
- **Fact IDs**: source-2025 "The outage" section; source-2025 timeline table.
- **Motion suggestion**: Enter with a `clock` transition reinforcing the 5-minute periodic refresh; animate the `5-MIN CYCLE` badge, trace the gradual shard convergence panel, highlight the stabilized failing plateau, and preserve `morph-rail` + `morph-cycle-badge` as deterministic Morph carriers into Slide 06.

#### Slide 06 - Forensic Chronology: Two Operational Acts (11:05 → 17:06 UTC)

- **Audience move**: Has grasped why the outage oscillated → traces all nine published UTC timestamps across two crisp acts: 97 minutes fighting downstream Workers KV symptoms versus 6 minutes from halting bad config pushes to core recovery.
- **Relationships**: order — nine published UTC timestamps advance strictly from `11:05` to `17:06`; contrast — Act I (`11:05–13:05`, 97 min from impact) targeted downstream Workers KV symptoms while Act II (`13:37–17:06`) targeted and fixed Bot Management config propagation; link — halting automated pushes and testing a known-good file at `14:24` restored core traffic by `14:30`.
- **Composition**: Crisp Swiss horizontal dual-act chronological matrix on `#FFFFFF`. Top morphed `morph-rail` + `morph-cycle-badge` transitioning cleanly into the two-act phase header; upper horizontal swimlane **ACT I · Detection, KV Misdirection & Bypass (`11:05 → 13:05 UTC · 97 min to First Relief`)** with 5 hairline-framed chronological stations + explicit bypass switch tag; lower horizontal swimlane **ACT II · Trigger Isolation, Global Fix & Tail Recovery (`13:37 → 17:06 UTC · 6 min Fix + 156 min Tail`)** with 5 stations showing the exact 6-minute global resolution leap and 156-minute restart tail.
- **Title**: Chronology: 97 minutes of wrong-layer triage before first relief, then 6 minutes from fix to core recovery
- **Core message**: Before confirming the trigger, engineers cut Workers KV and Access impact at 13:05 via a legacy-proxy bypass; once bad config pushes stopped at 14:24, global core routing stabilized by 14:30.
- **Content**:
  - Act I — Detection, Wrong-Layer Triage & Bypass (`11:05 → 13:05 UTC`):
    - `11:05` `NORMAL`: ClickHouse database access control change deployed
    - `11:28` `CRITICAL`: Deployment reaches customer edge; first HTTP 5xx errors observed
    - `11:31 / 11:32 / 11:35`: First automated test detects fault (`+3m`) → manual investigation starts (`+4m`) → incident call created (`+7m`)
    - `11:32–13:05`: Team investigates Workers KV elevated errors/traffic; attempts traffic manipulation & account limiting
    - `13:05` `BYPASS`: Internal bypass routes Workers KV & Access to prior proxy version — impact reduced before trigger is confirmed
  - Act II — Isolation, Global Fix & Restart Tail (`13:37 → 17:06 UTC`):
    - `13:37`: Confident Bot Management config file is trigger; parallel workstreams focus on last-known-good file restore
    - `14:24` (`HALT`): Bot Management confirmed as 500 source; automated generation & propagation of new config files stopped
    - `14:24` (`TEST`): Manual known-good file inserted in queue and verified; focus shifts to global acceleration
    - `14:30` `MAIN FIX`: Known-good file deployed globally + core proxy restart; core traffic largely normal (`6 min` after halt)
    - `17:06` `RESOLVED`: All remaining downstream services restarted (including `15:30` login concurrency scaling); all operations normal
- **Fact IDs**: source-2025 timeline table (all 9 rows); source-2025 outage & other-impact sections.
- **Motion suggestion**: Morph `morph-rail` and `morph-cycle-badge` cleanly from P05 into P06; glide a compact timeline cursor along the phase separator, stagger-enter Act I and Act II milestones, and swap the `KV ON FL2 (5xx)` badge out (`exit_fade`) as `13:05 BYPASS ACTIVE` enters.

#### Slide 07 - Detection vs Diagnosis Gap & Interactive Symptom Audit

- **Audience move**: Assumes alerting was slow → sees the stark 58:1 gap between 3-minute detection and 2h 53m diagnosis, accounts for all 338 outage minutes, and interactively audits the three published anomalies that sustained the attack hypothesis.
- **Relationships**: contrast — `3 min` automated detection vs `173 min` (`2h 53m`) module diagnosis, and `6 min` global push vs `156 min` restart tail; link — three concurrent anomalies (5-minute oscillation, independent status page outage, recent Aisuru DDoS waves) reinforced the false attack hypothesis.
- **Composition**: Crisp 56% / 40% asymmetric Swiss editorial spread separated by a vertical `#D7DDE3` hairline rule. Left zone: Architectural hero metric block (`3 min` Emerald Detect vs `2h 53m` Crimson Diagnose · `58× GAP`) above **Native Chart #3 (`outage-phase-breakdown`, `chart/column_chart`)** accounting for all `338 min` (`3 + 94 + 79 + 6 + 156 min`), anchored below by a compact ruled note on Dashboard's two availability dips (`11:30–13:10` = `100m` KV failure; `14:40–15:30` = `50m` login retry backlog). Right zone: **Interactive Click-to-Reveal Forensic Audit** — three clean non-overlapping Swiss symptom trigger strips (`CLICK SYMPTOM 01 / 02 / 03`) stacked above three distinct non-overlapping Forensic Truth reveal panels (`TRUTH 01 / 02 / 03`) wired via `trigger_shape`.
- **Title**: Alerting fired in 3 minutes; diagnosis took 2h 53m because three anomalies pointed to an attack
- **Core message**: Detection worked as designed—the 58× gap to diagnosis arose from three converging anomalies that made a self-inflicted config bug read like a coordinated hyper-scale DDoS attack.
- **Content**:
  - Hero contrast: `3 min` automated detection (`11:28 → 11:31`) vs `2h 53m` (`173 min`) diagnosis (`11:31 → 14:24`) — `58×` ratio
  - Native column chart (`outage-phase-breakdown`, summing exactly to `338 min` / `5h 38m`):
    - `Detect`: `3 min` (`11:28–11:31`)
    - `KV Triage`: `94 min` (`11:31–13:05`)
    - `Isolate`: `79 min` (`13:05–14:24`)
    - `Global Fix`: `6 min` (`14:24–14:30`)
    - `Tail Restarts`: `156 min` (`14:30–17:06`)
  - Dashboard two-wave note: Wave 1 `11:30–13:10` (`100m`, Workers KV gateway outage) · Wave 2 `14:40–15:30` (`50m`, post-restore login backlog resolved by scaling control-plane concurrency)
  - Interactive Forensic Audit (3 clickable symptom controls revealing 3 non-overlapping Forensic Truth evidence boxes):
    1. `SYMPTOM 01: 5-Min Spike & Self-Heal` → `TRUTH 01`: Gradual ClickHouse shard rollout alternated un-updated (`default`) and updated (`default + r0`) shards every 5-min query
    2. `SYMPTOM 02: Status Page Down Simultaneously` → `TRUTH 02`: Hosted completely off Cloudflare infrastructure with zero dependency — pure coincidence amplifying attack suspicion
    3. `SYMPTOM 03: Recent Aisuru DDoS Waves` → `TRUTH 03`: Record-scale Aisuru attacks (`7.3–15 Tbps` cited in post) primed internal incident chat toward an attack frame
- **Visualization**: `outage-phase-breakdown` — native column chart (`chart/column_chart`), 5 phases summing to exactly 338 minutes (`3, 94, 79, 6, 156`). `Native-ready`: outage-phase-breakdown=yes
- **Fact IDs**: source-2025 timeline table; source-2025 status-page & Aisuru DDoS paragraphs; source-2025 other-impact dashboard waves.
- **Motion suggestion**: Enter with a `push` transition; emphasize the `58×` diagnosis gap metric; wire the 3 symptom trigger headers via `trigger_shape` to reveal their paired non-overlapping Forensic Truth boxes on click.

### Part 3: Root-Cause Mechanism & Systemic Condition

#### Slide 08 - Root-Cause Mechanism: Query Behavior to Rust Panic

- **Audience move**: Understands why diagnosis took nearly three hours → follows the exact five-step code and memory chain from an unfiltered ClickHouse SQL query to an unhandled Rust `Result::unwrap()` panic.
- **Relationships**: link — five strict sequential stages (`11:05` explicit `r0` permissions → unfiltered `system.columns` SQL → `>2×` duplicate feature rows → `200`-feature preallocation cap exceeded → `fl2_worker_thread` panic & 5xx); parent — `default` distributed table queries underlying `r0` shard tables.
- **Composition**: Elevated Swiss-Minimal engineering homage to the original Slide 09! Stark white (`#FFFFFF`) canvas, crisp top 5-stage Office chevron chain transitioning cleanly from cool slate (`#EEF2F5`) → pale ochre (`#FAF0DC`) → pale brick crimson (`#F8E3E1`); below, two symmetric `#F1F4F7` hairline-bordered forensic code & capacity plates — Left: **`THE QUERY`** showing verbatim ClickHouse SQL with crisp brick-crimson highlight calling out missing `AND database = 'default'`; Right: **`THE LIMIT & PANIC`** pairing a clean flat Swiss linear capacity bar (`~60 active` / `200 cap` / `>200 breached`) directly above the verbatim crimson Rust panic line `thread fl2_worker_thread panicked: called Result::unwrap() on an Err value`; bottom evidentiary note + `morph-factor-chip` bridge tag.
- **Title**: A query that filtered on table name but not database name became an unhandled panic in the core proxy
- **Core message**: Every component executed strictly as written—explicit `r0` metadata visibility exposed an implicit SQL assumption, doubling features past a panicking 200-item memory cap.
- **Content**:
  - 5-step causal chevron chain: `1. Access change made explicit (11:05)` → `2. Query returns duplicate rows` → `3. Feature file doubles in size` → `4. 200-feature limit exceeded` → `5. Thread panics, 5xx returned`
  - Left Plate — `THE QUERY` (`ClickHouse` brand mark):
    - Verbatim SQL: `SELECT name, type FROM system.columns WHERE table = 'http_requests_features' order by name;`
    - Missing predicate annotation: omits `AND database = 'default'` — after `11:05` explicit `r0` grants enabled fine-grained user limits, `system.columns` returned columns from both `default` and `r0`
  - Right Plate — `THE LIMIT & PANIC` (`Rust` brand mark):
    - Memory capacity scale: `~60` features in normal use vs `200` hardcoded preallocated max vs `>200` doubled file breaching cap
    - Verbatim panic line: `thread fl2_worker_thread panicked: called Result::unwrap() on an Err value`
  - Evidentiary note & bridge (`morph-factor-chip`): Observed facts (permissions change, SQL form, file doubling, 200-item cap, panic line) connected into the published causal chain → `4 CONVERGING CONDITIONS`
- **Fact IDs**: source-2025 "The query behaviour change" and "Memory preallocation" sections.
- **Motion suggestion**: Enter with an `uncover` transition exposing the code layer; wipe-enter the 5-step chevron sequence, pulse the `>200 / 200` breach indicator, teeter the verbatim Rust panic line, and retain `morph-factor-chip` for Slide 09.

#### Slide 09 - Four Converging Factors (Swiss-Cheese Alignment)

- **Audience move**: Tempted to blame one SQL line or one `unwrap()` → sees that four independent defenses (two in code, two in operational process) had to align simultaneously, led by unstaged global propagation of internal security config.
- **Relationships**: membership — four contributing factors form the blameless system explanation; contrast — two are code assumptions (`Implicit SQL Scope`, `Unbounded Panic Path`) and two are process gaps (`Trusted Internal Config Ingestion`, `Rapid Unstaged Global Propagation`); overlap — all four apertures aligned along one horizontal fault trajectory.
- **Composition**: Crisp bright Swiss architectural breathing spread on `#FFFFFF`. Top morphed `morph-factor-chip` (`4 CONVERGING CONDITIONS`); central custom flat vector **Swiss-Cheese Defense Alignment Diagram** featuring 4 vertical sharp-edged architectural planes (`01 CODE`, `02 CODE`, `03 PROCESS`, `04 PROCESS`) with clean cut apertures pierced cleanly by one sharp brick-crimson horizontal fault trajectory (`11:05 → GLOBAL 5xx`); below each plane, a structured hairline-ruled evidence column naming the factor, claim class (`OBSERVED` / `INFERRED`), and mechanism; Factor 04 framed in brick-crimson as the `morph-systemic-banner` carrying forward to Slide 10.
- **Title**: Four independent conditions aligned at once: two code assumptions and two operational process gaps
- **Core message**: Blaming a single query or panic misses the system—implicit query scope, unbounded runtime limits, lenient internal config validation, and unstaged global rollout all converged.
- **Content**:
  - Morphed framing chip (`morph-factor-chip`): `4 CONVERGING CONDITIONS · BLAMELESS SYSTEMS VIEW`
  - Layer 01 (`CODE · OBSERVED`): **Implicit `default` Database Scope** — Legacy `system.columns` query assumed only `default` metadata would return and was not revisited before `11:05` explicit `r0` permissions rolled out
  - Layer 02 (`CODE · OBSERVED`): **Unbounded Panic on Fixed Cap** — Hardcoded `200`-feature preallocation optimized edge memory but lacked graceful rejection or fallback, turning an oversized file into a worker panic
  - Layer 03 (`PROCESS · INFERRED FROM REMEDIATION`): **Trusted Internal Config Ingestion** — Cloudflare-generated configuration files were ingested without the strict validation enforced on customer-supplied input
  - Layer 04 (`PROCESS · SYSTEMIC CONDITION`, `morph-systemic-banner`): **Rapid Unstaged Global Propagation & Gradual Cluster Rollout** — Feature files pushed globally every 5 minutes without staged PoP rollout or a per-feature kill switch, while gradual ClickHouse updates disguised the rollout as an attack
- **Fact IDs**: source-2025 query-behaviour, memory-preallocation, outage, and remediation sections.
- **Motion suggestion**: Morph `morph-factor-chip` from P08 into P09; sequentially reveal the four architectural defense planes, shoot a compact fault packet horizontally through the open aperture channel (`path_right`, strictly in-bounds), and highlight Factor 04 (`morph-systemic-banner`) as the Morph bridge into Slide 10.

#### Slide 10 - Systemic Condition: 2019 WAF Regex vs 2025 Bot Feature File

- **Audience move**: Treats November 2025 as a one-off Bot Management glitch → sees the exact structural recurrence of Cloudflare's 2 July 2019 WAF outage and quantifies how lacking a per-feature kill switch multiplied recovery time 6.7×.
- **Relationships**: contrast — 2019 (WAF PCRE regex backtracking CPU exhaustion, 27m main outage, Quicksilver p99 2.29s, halted by Global Terminate kill switch) vs 2025 (ClickHouse Bot Management feature file >200 cap, 182m main outage, 5-min cluster push, no per-feature kill switch); overlap — both bypassed DOG/PIG/Canary staged rollouts to push internal security configs globally at threat-response speed.
- **Composition**: Dense Swiss comparative publication spread on `#FFFFFF`. Top morphed `morph-systemic-banner` bridging from P09; left 54% houses **Native Chart #4 (`outage-2019-vs-2025`, `chart/grouped_bar_chart`)** contrasting exact derived phase minutes (`2019` Slate Normal vs `2025` Brick Crimson across `Detection`, `Diagnosis`, `Main Recovery`, `Full Restoration`) topped by compact monospace ratio callouts (`1×`, `11.5×`, `6.7×`, `4.8×`); right 42% stacks two hairline-framed Swiss comparative dossiers (`2 JULY 2019 · WAF PCRE BACKTRACKING` vs `18 NOVEMBER 2025 · BOT MANAGEMENT FEATURE FILE`) contrasting trigger, propagation speed, staging bypass, and kill-switch availability.
- **Title**: Six years apart, 2019 and 2025 share one systemic condition: rapid unstaged global internal configs
- **Core message**: Triggers changed from a backtracking regex to an unfiltered SQL query, but pushing unvalidated internal security configs globally without staging or kill switches produced Cloudflare's worst outage since 2019.
- **Content**:
  - Carried-over systemic banner (`morph-systemic-banner`): `SHARED SYSTEMIC CONDITION (CROSS-INCIDENT INFERENCE) — Threat-response internal configs bypass DOG / PIG / Canary staging and push worldwide in seconds or minutes`
  - Native grouped bar chart (`outage-2019-vs-2025`, exact derived minutes from both primary posts):
    - `Detection`: `2019 = 3 min` (`13:42→13:45`) vs `2025 = 3 min` (`11:28→11:31`) — `1.0×`
    - `Diagnosis (post-detect)`: `2019 = 15 min` (`13:45→14:00`) vs `2025 = 173 min` (`11:31→14:24`) — `11.5×`
    - `Main Recovery`: `2019 = 27 min` (`13:42→14:09`) vs `2025 = 182 min` (`11:28→14:30`) — `6.7×`
    - `Full Restoration`: `2019 = 70 min` (`13:42→14:52`) vs `2025 = 338 min` (`11:28→17:06`) — `4.8×`
  - `2 JULY 2019` Dossier: Single WAF XSS rule (`.*.*=.*` PCRE backtracking across `3,868` rules) drove HTTP CPU near `100%` (`80%` traffic drop, HTTP `502`); Quicksilver KV pushed globally in `p99 2.29s` bypassing `DOG → PIG → Canary`; **Global Terminate kill switch** executed `14:07 → 14:09` (`2m` restore; Access lockout delayed execution).
  - `18 NOVEMBER 2025` Dossier: ClickHouse `r0` duplicate columns doubled Bot Management feature file (`>200` cap); `5-min` cluster push with **no per-feature kill switch** required manual queue injection + core proxy restart (`182m` main fix).
- **Visualization**: `outage-2019-vs-2025` — native grouped bar chart (`chart/grouped_bar_chart`), 2 series (`2 Jul 2019` vs `18 Nov 2025`) across 4 derived duration phases (`3/15/27/70` vs `3/173/182/338` min). `Native-ready`: outage-2019-vs-2025=yes
- **Fact IDs**: source-2019 events, Quicksilver (p99 2.29s), DOG/PIG/Canary, 3,868 rules, global terminate (14:07–14:09, 14:52); source-2025 remediation & worst-since-2019 paragraph.
- **Motion suggestion**: Morph `morph-systemic-banner` cleanly from P09 into P10's header zone; expand-enter the 2019 vs 2025 comparison chart, pulse the `11.5×` and `6.7×` ratio badges, and reveal the two side-by-side incident dossiers.

### Part 4: Controls, Accountability & Open Audit Trail

#### Slide 11 - Controls That Held & Corrective Actions Accountability

- **Audience move**: Ready to weigh resilience and follow-through → verifies the three protective controls that bounded damage alongside a rigorous accountability matrix of Cloudflare's four published actions—exposing `NO DATA` across every Owner, Due Date, and Verification cell.
- **Relationships**: membership — three observed protective controls form one resilience set, and four published commitments form the remediation set; link — each corrective action maps directly to a contributing factor or latency effect; contrast — remediation intent is stated clearly while operational ownership metadata (`Owner`, `Due`, `Verification`) is wholly absent.
- **Composition**: Crisp bright Swiss dual-band governance spread on `#FFFFFF`. Top emerald-ruled 3-column architectural strip (**THREE CONTROLS THAT HELD & MUST BE PROTECTED**: `01 · 3-Min Auto Detection`, `02 · 13:05 Proxy Bypass`, `03 · FL1 Graceful Degradation`); below a clean structural divider, full-width **Native Semantic Table #2 (`corrective-actions`, `table/record_table`)** listing all 4 published commitments with Class, Factor Addressed, and explicit ochre-tinted `NO DATA` audit cells for Owner, Due, and Verification; compact bottom `morph-rail` closing into P12.
- **Title**: Three controls bounded damage; four published actions still lack owners, due dates, and verification
- **Core message**: Fast synthetic alerting, pre-diagnosis proxy bypasses, and FL1 graceful degradation proved essential—but converting four public promises into verifiable safeguards requires explicit ownership and dates.
- **Content**:
  - Top Protective Strip (`OBSERVED CONTROLS TO PROTECT`):
    1. `01 · 3-MIN AUTOMATED DETECTION`: Synthetic test alerted at `11:31` (`+3m`), human triage at `11:32`, incident call at `11:35`
    2. `02 · 13:05 PRE-DIAGNOSIS BYPASS`: Internal fallback routed Workers KV & Access to prior proxy before root trigger was isolated
    3. `03 · FL1 GRACEFUL DEGRADATION`: Legacy proxy avoided HTTP 5xx outright; customers without bot-score rules experienced zero impact
  - Native Semantic Table (`corrective-actions`, 4 rows × 6 columns: `Published Corrective Action`, `Class`, `Factor Addressed`, `Owner`, `Due`, `Verification`):
    1. Harden ingestion of Cloudflare-generated config files like user-generated input | `Prevention` | Trusted internal config ingestion | `NO DATA` | `NO DATA` | `NO DATA`
    2. Enable more global kill switches for features | `Mitigation` | Rapid unstaged global propagation | `NO DATA` | `NO DATA` | `NO DATA`
    3. Eliminate ability for core dumps / error reports to overwhelm resources | `Mitigation` | Observability CPU latency spike | `NO DATA` | `NO DATA` | `NO DATA`
    4. Review failure modes for error conditions across all core proxy modules | `Prevention` | Unbounded `unwrap()` failure path | `NO DATA` | `NO DATA` | `NO DATA`
  - Audit rule note: All 12 accountability cells intentionally record `NO DATA` rather than omitting the columns silently.
- **Visualization**: `corrective-actions` — native semantic table (`table/record_table`), 4 rows × 6 columns. `Native-ready`: corrective-actions=yes
- **Fact IDs**: source-2025 remediation list; source-2025 timeline 11:31 & 13:05; source-2025 FL/FL2 & latency paragraphs.
- **Motion suggestion**: Enter with a `reveal` transition; stagger the three emerald protective controls, reveal the native accountability table, highlight the `12 / 12 NO DATA` governance audit cue, and carry `morph-rail` cleanly into P12.

#### Slide 12 - Open Questions, Primary Sources & Closing Imperative

- **Audience move**: Might assume the published postmortem settles every detail → leaves with five explicit open questions, one-click links to all primary records, and a three-rule architectural imperative bookending the dossier.
- **Relationships**: membership — five unresolved items form the open audit trail; contrast — two are internal timestamp inconsistencies inside Cloudflare's post (`11:20 vs 11:28`, `13:04/13:05/13:10`) while three are unpublished absences (`Blast Volume & Cost`, `Action Ownership`, `Sibling Proxy Modules`); link — every figure across slides 1–12 traces directly to the two primary blog posts.
- **Closing impact**: Binding takeaway — Validate internally generated configuration like untrusted external input, replace panicking runtime limits with bounded fallbacks, and ship out-of-band kill switches before enabling global push—while keeping every open record gap transparent.
- **Composition**: Bookending P01! Crisp stark white (`#FFFFFF`) closing anchor framed on the left by the returning full-height deep charcoal-slate (`#1C2630`) architectural spine carrying the Cloudflare mark and emerald resolved accent rule; top morphed `morph-rail` (`11:05 → 17:06 UTC · DOSSIER CLOSED`); right field split asymmetrically 55% / 41% by a vertical hairline rule — Left column lists the **5 Unsettled Open Questions** cleanly sectioned into `2 Timestamp Discrepancies` (ochre tags) and `3 Unpublished Absences` (crimson/slate `NO DATA` / `UNCONFIRMED` tags); Right column houses the **Primary Source Verification Dossier** (3 clickable live URLs + audit boundary note) stacked above a bold charcoal-slate architectural **Three-Rule Closing Imperative** panel.
- **Title**: Five questions remain unsettled—and every stated figure traces directly to primary records
- **Core message**: A rigorous postmortem preserves its own gaps: two timestamp conflicts and three unpublished disclosures remain open, while every verified number links in one click to Cloudflare's published accounts.
- **Content**:
  - 5 Unsettled Open Questions:
    1. `TIMESTAMP CONFLICT · 11:20 vs 11:28 UTC`: Opening prose cites `11:20`; official timeline cites `11:28` (this dossier derives all durations from `11:28` explicitly)
    2. `TIMESTAMP SPREAD · 13:04 / 13:05 / 13:10`: Narrative cites `13:04` KV patch & `13:10` Dashboard recovery; timeline cites `13:05` bypass for one mitigation
    3. `UNPUBLISHED · BLAST RADIUS & COST (NO DATA)`: Zero published error counts, request volumes, affected customer totals, SLA %, or financial impact
    4. `UNPUBLISHED · ACTION ACCOUNTABILITY (NO DATA)`: Zero named owners, target due dates, or verification checks published for the four commitments
    5. `UNCONFIRMED · SIBLING PROXY MODULES`: Failure-mode audit promised across all core proxy modules, but whether siblings share panicking limits is unconfirmed
  - Verified Primary Sources (3 live clickable hyperlinks):
    - Primary (Slides 1–9, 11–12): Matthew Prince, *Cloudflare outage on November 18, 2025* (`https://blog.cloudflare.com/18-november-2025-outage/`)
    - Comparison (Slide 10): John Graham-Cumming, *Details of the Cloudflare outage on July 2, 2019* (`https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/`)
    - Excluded Status Record: *Cloudflare System Status* (`https://www.cloudflarestatus.com/`) — explicitly uncited as a figure source because it failed during the outage
  - Three-Rule Closing Engineering Imperative:
    - `01` Validate self-generated configuration like untrusted external input
    - `02` Replace panicking runtime caps (`unwrap()`) with bounded fallbacks
    - `03` Ship out-of-band kill switches before enabling global config push
- **Hyperlinks**:
  - `Cloudflare outage on November 18, 2025` -> `https://blog.cloudflare.com/18-november-2025-outage/`
  - `Details of the Cloudflare outage on July 2, 2019` -> `https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/`
  - `Cloudflare System Status` -> `https://www.cloudflarestatus.com/`
- **Fact IDs**: source-2025 opening paragraph, timeline table, other-impact section, remediation list, author header; source-2019 author header.
- **Motion suggestion**: Morph `morph-rail` cleanly from P11 into P12's resolved header bar; stagger-enter the 5 open questions, reveal the clickable source audit dossier, and spotlight the Three-Rule Closing Imperative panel.

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: One formal, blameless engineering speaker note per slide (12 notes total), grounded strictly in the final SVG and the two published Cloudflare accounts. Notes preserve exact claim classes (observed fact / derived arithmetic / scenario schematic / cross-incident inference / NO DATA gap), provide smooth transitions across slides, and introduce zero unverified numbers or speculation.
- **Total duration**: approximately 22–25 minutes at a measured executive engineering walkthrough pace across 12 slides
- **Notes style**: formal
- **Presentation purpose**: Record and hand off a source-anchored forensic reconstruction of the 18 November 2025 Cloudflare outage, explain the SQL-to-Rust-panic mechanism and 5-minute oscillation trap, compare the recurring 2019 vs 2025 systemic propagation condition, and audit controls, commitments, and unresolved questions.
