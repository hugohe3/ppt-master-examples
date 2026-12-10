<!-- ppt-master-schema: design-spec/v1 -->
# Cloudflare Outage Postmortem (18 Nov 2025) - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | cloudflare_outage_postmortem_v2 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 12 |
| Primary Language | en-US |
| Target Audience | Site-reliability engineers, platform architects, incident commanders, and engineering leaders at organizations depending on global edge infrastructure; secondary readers are reliability reviewers using this postmortem as a benchmark blameless forensic dossier. |
| Communication Intent | Record and hand off a source-anchored forensic reconstruction of the 18 November 2025 Cloudflare outage first; explain the exact SQL-to-Rust-panic mechanism and the 5-minute oscillation that prolonged diagnosis; then compare the recurring 2019 vs 2025 systemic propagation condition, evaluate controls and corrective accountability, and surface unresolved questions without fabricating missing data. |
| Desired Audience Outcome | Readers can state the exact 11:28–17:06 UTC window (5h 38m), trace the permissions → SQL → >200-feature Rust unwrap() panic chain, explain the 3-minute detection vs 2h 53m diagnosis gap, distinguish FL2 5xx failures from FL1 silent score-0 false positives, recognize the shared 2019/2025 global-config blast radius, and audit the four published actions and five unresolved questions. |
| Core Message / Ask / Action | A routine ClickHouse permissions change at 11:05 UTC doubled a Bot Management feature file past a hardcoded 200-feature preallocation limit, crashing FL2 proxies with HTTP 5xx and silently zeroing FL1 bot scores. Detection took 3 minutes, but 5-minute cluster oscillation made the internal defect masquerade as a DDoS attack for nearly three hours—exposing the same unstaged global-config propagation risk behind Cloudflare's July 2019 outage. |
| Delivery Context | Primary: hybrid SRE postmortem review (30-minute projected walkthrough) and asynchronous forensic engineering dossier circulated across engineering leadership. |
| Artifact Afterlife | Technical audit, architectural review reference, and executive leave-behind where individual timeline, mechanism, comparison, and accountability slides stand alone. |
| Reading Mode | text |
| Content Strategy | Stay close and zero fabrication. Every timestamp, metric, product surface, SQL predicate, Rust panic message, and 2019 comparison figure originates verbatim from Cloudflare's published 18 November 2025 and 2 July 2019 postmortems. Elapsed durations are exact arithmetic from published UTC timestamps (derived from 11:28 UTC impact start); unpublished figures are marked NO DATA or UNCONFIRMED; the schematic oscillation curve carries explicit scenario labeling with no fabricated Y-axis scale. |
| Design Style | SRE Incident War Room × Forensic Engineering Dossier — custom fusion of `dark-tech` and `data-journalism` alternating four dark obsidian-slate architectural anchors with eight crisp cool-grey data spreads, monospace telemetry cues, native calibrated charts, native semantic tables, and custom vector architecture diagrams. |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction (full 12-slide English speaker notes) |
| Custom Animations | enabled — explicit user instruction (full native PowerPoint motion showcase with diverse transitions, >=5 Morph pairs, emphasis chains, motion paths, exit replacement, and interactive click trigger) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-10 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 48 px left/right, 40 px top, 36 px bottom |
| Content Area | x 48–1232, y 40–684 (1184 × 644) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: briefing, narrative
- **Mode Behavior**: Combine `briefing` factual completeness, neutral non-blaming precision, and scan-ready tabular/chart evidence with a `narrative` tension-to-breakthrough forensic arc (impact → symptom confusion → 5-minute trap → code root cause → 6-year systemic echo → accountability & unresolved audit trail).
- **Visual style**: custom
- **Visual Style References**: dark-tech, data-journalism
- **Visual Style Behavior**: Alternate high-contrast `dark-tech` obsidian-slate incident war-room anchor slides (`#0B1220` with fine telemetry micro-grids, crisp architectural framing, monospace status chips, and luminous semantic accents) against publication-grade `data-journalism` forensic cool-grey data spreads (`#F4F6FA` with crisp `#FFFFFF` elevated cards, hairline rules, calibrated native charts, semantic tables, and running UTC/source footers). Use color strictly for semantic incident state (orange signal, crimson critical, amber degraded, cyan proxy path, emerald recovery) and never as decorative clutter.
- **Theme**: SRE Incident War Room × Forensic Engineering Dossier — a recurring horizontal UTC Severity Rail (`11:05 → 17:06 UTC`) and modular telemetry header anchor cross-slide orientation and drive deterministic Morph continuity without competing with page evidence.
- **Tone**: Forensic, blameless, candid, and technically exacting; distinguishes observed events, derived arithmetic, cross-incident inferences, and unpublished gaps transparently.

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F4F6FA | Crisp Forensic Cool Grey canvas for light engineering data spreads (P02–P04, P06–P07, P09–P11) |
| Secondary background | #FFFFFF | Clean elevated panels, chart canvases, and semantic table surfaces on light spreads |
| Primary | #0F172A | Primary ink, page titles, table headers, and structural anchors on light spreads |
| Accent | #F38020 | Cloudflare Blaze Orange — primary signal accent, active markers, and key emphasis callouts |
| Secondary accent | #0EA5E9 | Telemetry Cyan — proxy routing paths, ClickHouse data flows, and diagnostic annotations |
| Body text | #1E293B | High-contrast body copy on light spreads |
| Secondary text | #475569 | Captions, metadata, source footers, and secondary annotations on light spreads |
| Divider | #CBD5E1 | Hairline rules, table row borders, and subtle light-panel strokes |

Recurring semantic roles locked alongside the core palette: `dark_bg` `#0B1220` (Deep Obsidian Slate ground for dark war-room anchors P01, P05, P08, P12), `dark_surface` `#131E32` (elevated dark cards and code terminals), `dark_text` `#F8FAFC` (high-contrast text on dark anchors), `dark_muted` `#94A3B8` (muted labels and footers on dark anchors), `critical` `#E11D48` (HTTP 5xx faults, Rust panic, breached 200-feature limit), `degraded` `#D97706` (degraded surfaces, dashboard login blocks, NO DATA audit flags), `recovered` `#10B981` (13:05 bypass, known-good restore, controls that held), `grid` `#1E293B` (architectural micro-grid lines on dark slides).

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Crisp modern grotesque; authoritative hierarchy via weight and tight tracking | Arial | — | sans-serif |
| Body | Matching neutral grotesque for effortless high-density technical reading | Arial | — | sans-serif |
| Data | Monospaced lining figures for UTC timestamps, elapsed minutes, chart axes, and table data | Consolas | — | monospace |
| Code | Compact monospace for verbatim SQL queries, Rust panic traces, and HTTP status codes | Consolas | — | monospace |
| Display | Monospaced hero numerals for incident windows, duration gaps, and threshold callouts | Consolas | — | monospace |
| Label | Crisp uppercase monospace telemetry badges, pill tags, and section kickers | Consolas | — | monospace |

- **Title stack**: Arial, sans-serif
- **Body stack**: Arial, sans-serif
- **Data stack**: Consolas, monospace
- **Code stack**: Consolas, monospace
- **Display stack**: Consolas, monospace
- **Label stack**: Consolas, monospace
- **Role rationale**: Clean Arial sans paired with Consolas monospace honors the forensic engineering brief (explicitly no Cambria), giving timestamps, SQL/Rust code, telemetry badges, and hero duration figures tabular alignment and immediate visual distinction from explanatory prose.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover title | 52 |
| Display | 48 |
| Title | 34 |
| Subtitle | 24 |
| Lead | 22 |
| Body | 20 |
| Data | 16 |
| Code | 15 |
| Annotation | 14 |
| Footnote | 12 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Top telemetry kicker + assertion title establish the finding immediately; a compact governing lead frames the visual centerpiece (calibrated chart, native semantic table, or architecture diagram); bottom source attribution anchors audit provenance.
- **Composition tendency**: Varied macro compositions across every consecutive page — full-bleed dark war-room cover, causal ribbon + horizontal milestone bar chart, full-width native surface table + latency strip, 3-lane proxy split diagram, dark oscillation radar + ClickHouse cluster schematic, dual-track timeline, column chart + interactive click-to-reveal symptom cards, dark 5-stage SQL-to-Rust pipeline + code terminals, 4-layer Swiss-Cheese fault alignment, grouped comparison chart + 2019/2025 spec cards, emerald controls bar + accountability table, dark split open-questions & verified source dossier.
- **Cross-page continuity**: Four alternating dark architectural anchor slides (`P01`, `P05`, `P08`, `P12`) frame four narrative acts; a persistent horizontal UTC Severity Rail (`11:05 → 17:06 UTC`), Fault Signal Bar, and phase chips carry deterministic Morph identities across consecutive transitions.
- **Spacing posture**: Variable by page rhythm — open spatial drama on `anchor` and `breathing` slides, structured grid density on `dense` data and timeline spreads.
- **Spacing anchors**: page margin 48 px, block gap 20 px, column gutter 24 px, corner radius 8 px, body leading 28 px.

## VI. Icon Usage Specification

- **Primary bundled library**: chunk-filled
- **Brand-logo library**: simple-icons

| Icon Path | Suitable Scenarios |
| --- | --- |
| chunk-filled/clock | UTC timestamps, incident duration windows, elapsed phase metrics |
| chunk-filled/alarm-clock | Automated 3-minute detection alert and 5-minute regeneration cycle |
| chunk-filled/triangle-exclamation | Degraded surface status, warnings, and accountability gaps |
| chunk-filled/octagon-exclamation | Critical HTTP 5xx faults, Rust panic crashes, and limit breaches |
| chunk-filled/circle-x | Failed requests, unavailable Turnstile, and blocked logins |
| chunk-filled/circle-checkmark | Recovered state, bypass active, and protective controls that held |
| chunk-filled/circle-minus | Pre-incident normal baseline and unaffected customer cohorts |
| chunk-filled/circle-question | Open unresolved questions and unconfirmed audit items |
| chunk-filled/shield | Security modules, Bot Management, and WAF rule protection |
| chunk-filled/shield-check | Systemic hardening, kill switches, and validated ingestion controls |
| chunk-filled/server | Core proxy nodes (FL1 / FL2), Pingora, and edge PoPs |
| chunk-filled/database | ClickHouse distributed cluster (`default` vs `r0` shards) |
| chunk-filled/code | SQL metadata query and feature-file generation logic |
| chunk-filled/terminal | Rust `fl2_worker_thread` panic trace and incident command |
| chunk-filled/bolt | Rapid global propagation (Quicksilver / 5-min push) and bypass action |
| chunk-filled/globe | Worldwide Cloudflare edge network propagation and global blast radius |
| chunk-filled/lock-closed | Access authentication and explicit database permission grants |
| chunk-filled/lock-open | Unbounded failure path and missing database predicate exposure |
| chunk-filled/layers | Dual-proxy architecture layers and Swiss-Cheese factor alignment |
| chunk-filled/wrench | Remediation engineering actions and manual rollback workstreams |
| chunk-filled/link | Verified primary source hyperlinks and audit provenance |
| chunk-filled/eye | Observability overhead, forensic visibility, and interactive reveal cue |
| chunk-filled/arrows-rotate-clockwise | 5-minute periodic ClickHouse query regeneration loop |
| chunk-filled/files | Doubled Bot Management ML feature configuration file |
| simple-icons/cloudflare | Cloudflare brand identity on cover, architecture, and source dossier |
| simple-icons/clickhouse | ClickHouse distributed database system in oscillation and root-cause diagrams |
| simple-icons/rust | Rust runtime engine in FL2 `Result::unwrap()` panic architecture |
| simple-icons/cloudflareworkers | Cloudflare Workers KV impacted gateway and 13:05 proxy bypass |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P02 | chart | horizontal_bar_chart | Elapsed minutes from 11:28 UTC impact start across seven published incident milestones |
| P03 | table | record_table | Six impacted Cloudflare product surfaces with severity class and published impact |
| P05 | chart | area_chart | Schematic reconstruction of 5-minute oscillating 5xx volume across the 11:05–17:06 UTC event clock |
| P07 | chart | column_chart | Exact minute breakdown of the 338-minute outage across five operational response phases |
| P10 | chart | grouped_bar_chart | Direct phase-duration comparison in minutes between the 2 July 2019 and 18 November 2025 outages |
| P11 | table | record_table | Four published corrective actions mapped to target factor plus NO DATA audit columns for Owner, Due, and Verification |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

No raster or AI-generated image resources are planned. This forensic engineering dossier uses 100% pure native DrawingML vector craft, calibrated native charts, native semantic tables, Office preset geometry, custom vector diagrams, and synced SVG icons.

## IX. Content Outline

### Part 1: Incident Scope & Impact

#### Slide 01 - Cover: SRE Incident Dossier (18 Nov 2025)

- **Audience move**: Has heard headlines about a major Cloudflare outage → anchors immediately on the exact 5h 38m UTC window, the non-attack verdict, and primary-source provenance.
- **Relationships**: none
- **Cover impact**: Binding hook — Cloudflare's verbatim non-attack verdict ("The issue was not caused, directly or indirectly, by a cyber attack or malicious activity of any kind") juxtaposed against the stark `11:28 → 17:06 UTC` (`5h 38m`) outage window on a dark obsidian war-room canvas.
- **Composition**: Dark obsidian (`#0B1220`) architectural war-room cover with subtle telemetry grid and radar arc motif on right, Cloudflare brand mark and incident classification tag at top left, bold hero title and `11:28 → 17:06 UTC | 5h 38m` display metric block, verbatim non-attack callout bar, full-width segmented UTC Severity Rail at lower band, and primary-source attribution footer.
- **Title**: Cloudflare Outage Postmortem: 18 November 2025
- **Core message**: A database permissions change—not a cyber attack—disrupted Cloudflare core traffic for 5 hours and 38 minutes across global edge proxies.
- **Content**:
  - Classification badge: `INCIDENT POSTMORTEM DOSSIER · P0 GLOBAL EDGE OUTAGE · ALL TIMES UTC`
  - Hero metric callout: `11:28 → 17:06 UTC` · `5h 38m` total impact window (`3h 02m` to core traffic recovery at `14:30 UTC`) · `HTTP 5xx` critical alert tag
  - Verbatim non-attack verdict: "The issue was not caused, directly or indirectly, by a cyber attack or malicious activity of any kind." — Cloudflare Blog, 18 Nov 2025
  - Recurring UTC Severity Rail establishing the four incident states (`11:05 Normal` → `11:28 Critical` → `13:05 Bypass` → `14:30 Main Fix` → `17:06 Restored`)
  - Source attribution: Built exclusively from Matthew Prince's 18 Nov 2025 postmortem & 2 Jul 2019 comparison postmortem
- **Fact IDs**: source-2025 opening & paragraph 3; source-2025 timeline table (11:05, 11:28, 14:30, 17:06 UTC).
- **Motion suggestion**: Establish the recurring UTC Severity Rail (`morph-rail`) and Fault Signal Bar (`morph-signal`) here as Morph carriers into Slide 02; reveal hero title, non-attack verdict, and pulse the `HTTP 5xx` alert badge with subtle ambient radar drift.

#### Slide 02 - Executive Summary & Elapsed Milestone Profile

- **Audience move**: Knows the outage window and non-attack verdict → grasps the 4-stage causal chain and exact elapsed timeline from trigger to full restoration on one standalone summary slide.
- **Relationships**: link — 11:05 ClickHouse permissions change causes duplicate rows, doubling the Bot Management feature file past the 200-feature runtime limit, causing global 5xx errors; order — seven published timestamps progress chronologically from 11:28 UTC impact start to 17:06 UTC full restoration.
- **Composition**: Light cool-grey (`#F4F6FA`) executive spread. Top compact recurring UTC Severity Rail morphed from P01; upper 4-node horizontal causal flow ribbon (`Permissions` → `2× Feature File` → `>200 Limit Panic` → `Global 5xx`); main lower band featuring a wide calibrated horizontal bar chart (`incident-milestones`) on left paired with an executive KPI synthesis column (`3 min` detection, `3h 02m` main resolution, `5h 38m` full restoration, `~60 vs 200` limit) on right.
- **Title**: One Doubled Feature File Breached a 200-Feature Limit and Disrupted Core Traffic for 5h 38m
- **Core message**: The failure lived inside ingestion of Cloudflare's own self-generated configuration—not external traffic—and required 182 minutes to restore core routing and 338 minutes to clear downstream restarts.
- **Content**:
  - 4-stage causal chain: `11:05 UTC` ClickHouse `r0` permissions change → Bot Management feature file doubles (`~60` active features → `>200` rows) → hardcoded `200`-feature preallocation limit triggers FL2 panic → global `HTTP 5xx` across 6 product surfaces
  - Native horizontal bar chart of exact derived elapsed minutes from `11:28 UTC` impact start: `11:31 Auto-detection (3m)`, `11:35 Incident call (7m)`, `13:05 KV/Access bypass (97m)`, `13:37 Rollback focus (129m)`, `14:24 Bad file halted & tested (176m)`, `14:30 Core traffic restored (182m)`, `17:06 All services normal (338m)`
  - Executive takeaway card: Ingestion of internally generated configuration failed without consumer-side bounds; core traffic stabilized 6 minutes after halting bad pushes (`14:24 → 14:30`), while downstream service restarts took another `156 min`
- **Visualization**: `incident-milestones` — native horizontal bar chart (`chart/horizontal_bar_chart`), 7 elapsed milestones in exact derived minutes from 11:28 UTC (`3, 7, 97, 129, 176, 182, 338`). `Native-ready`: incident-milestones=yes
- **Fact IDs**: source-2025 timeline table; source-2025 memory-preallocation section; source-2025 impact table.
- **Motion suggestion**: Morph the UTC Severity Rail and Fault Signal Bar cleanly from P01 into the compact header strip; stretch-reveal the causal chain, wipe the milestone chart, and pulse the `5h 38m` KPI anchor.

#### Slide 03 - Impact Across Six Product Surfaces

- **Audience move**: Assumes uniform global failure → sees the exact published failure mode of each of the six impacted surfaces plus the separate observability-driven CDN latency spike.
- **Relationships**: membership — six product surfaces belong to the published impact inventory; contrast — four surfaces failed with Critical error states (`Core CDN`, `Turnstile`, `Workers KV`, `Access`) while two surfaces Degraded (`Dashboard`, `Email Security`) without full failure.
- **Composition**: Light cool-grey (`#F4F6FA`) structured evidence spread. Header paired with two compact severity summary pills (`4 CRITICAL · Error-Returning` vs `2 DEGRADED · Partial Service`); full-width clean native semantic table (`impact-by-surface`) dominating the middle canvas; dedicated amber/crimson warning band at bottom explaining the CDN latency spike caused by debugging & observability CPU consumption.
- **Title**: Six Product Surfaces Were Impacted: Four Returned Errors While Two Degraded
- **Core message**: Impact was asymmetrical—core proxy dependents threw HTTP 5xx or failed authentication, whereas Dashboard login broke indirectly via Turnstile and Email Security kept delivering mail.
- **Content**:
  - Severity KPI pills: `4 Critical Surfaces` (`Core CDN & Security`, `Turnstile`, `Workers KV`, `Access`) · `2 Degraded Surfaces` (`Dashboard`, `Email Security`)
  - Native semantic table (columns: `Severity`, `Product Surface`, `Published Impact & Scope`):
    - `CRITICAL` | `Core CDN & Security` | HTTP 5xx status codes served to end users on bot-module-dependent traffic
    - `CRITICAL` | `Turnstile` | Failed to load across customer and Cloudflare login flows
    - `CRITICAL` | `Workers KV` | Significantly elevated HTTP 5xx as requests to KV's front-end gateway hit failing core proxy
    - `CRITICAL` | `Access` | Widespread auth failures until 13:05 rollback; existing sessions unaffected; failed attempts hit error page (never reached target app); config updates failed/delayed
    - `DEGRADED` | `Dashboard` | Mostly operational, but most users unable to log in due to Turnstile failure & Workers KV reliance (two dips: `11:30–13:10` and `14:40–15:30`)
    - `DEGRADED` | `Email Security` | Mail processing & delivery unaffected; temporary loss of IP reputation source reduced spam accuracy & new-domain-age checks; some Auto Move actions failed (all reviewed & remediated; no critical customer impact)
  - Secondary effect callout: **Elevated CDN Latency** — debugging and observability systems consumed heavy CPU automatically enriching uncaught errors with debug payloads
- **Visualization**: `impact-by-surface` — native semantic table (`table/record_table`), 6 rows × 3 columns (`Severity`, `Product Surface`, `Published Impact & Scope`). `Native-ready`: impact-by-surface=yes
- **Fact IDs**: source-2025 impact table; source-2025 latency paragraph; source-2025 other-impact section.
- **Motion suggestion**: Enter with a `cover` slide transition; split-enter the 4-vs-2 severity counters, reveal the native table, and draw attention to the observability CPU latency warning card via subtle emphasis motion.

#### Slide 04 - Split-Brain Proxy Behavior (FL2 vs FL1)

- **Audience move**: Assumes every customer experienced HTTP 5xx → understands how an unrelated in-flight proxy migration split the same bad file into loud FL2 crashes, silent FL1 bot-score-0 false positives, and zero impact for non-bot-score traffic.
- **Relationships**: link — incoming HTTP/TLS traffic routes through Frontline proxy (`FL2` or `FL1`) before Pingora cache/origin; contrast — `FL2` crashed loudly with HTTP 5xx panic while `FL1` failed silently with `bot_score = 0`; membership — a third cohort not using bot scores in firewall rules experienced zero impact.
- **Composition**: Light cool-grey (`#F4F6FA`) architectural breathing spread. Left ingress column (`Browser / API / Automated` → `HTTP & TLS Termination` → `Bot Management Feature File >200`) feeding into two bold diverging horizontal architecture lanes (`FL2 New Rust Proxy` in crimson vs `FL1 Legacy Proxy` in amber) converging toward `Pingora / Origin`, anchored below by an emerald/slate horizontal cohort bar for unaffected non-bot-score customers.
- **Title**: An Unrelated Proxy Migration Split One Bad File Into Loud 5xx Crashes and Silent False Positives
- **Core message**: Customers on the new FL2 Rust engine saw immediate HTTP 5xx failures; customers on legacy FL1 saw no error pages, but every request got a bot score of zero.
- **Content**:
  - Request path architecture: `HTTP / TLS Termination` → `Core Proxy (Frontline: FL2 or FL1)` running domain modules (WAF, DDoS, Bot Management, Workers/R2) → `Pingora` (cache lookup / origin fetch)
  - Lane 1 — `FL2` (New Rust Proxy Engine, `CRITICAL`): Oversized feature file hit 200-feature limit → unhandled `Result::unwrap()` panic → immediate **HTTP 5xx** for traffic relying on Bot Management (cascading into Workers KV and Access)
  - Lane 2 — `FL1` (Legacy Proxy Engine, `DEGRADED`): No HTTP 5xx errors returned, but bot scores failed to generate → **all traffic assigned `bot_score = 0`** → customers with bot-blocking rules experienced massive **silent false positives**
  - Cohort 3 — Unaffected Traffic (`NORMAL`): Customers on FL1 who did **not** use bot scores in rules observed **no impact**; this dual-proxy behavior later enabled the `13:05 UTC` KV/Access fallback to prior proxy
  - Claim provenance tag: `OBSERVED DISTINCTION · Published Cloudflare Account (18 Nov 2025)`
- **Fact IDs**: source-2025 "How Cloudflare processes requests" and FL/FL2 paragraphs; source-2025 timeline 13:05.
- **Motion suggestion**: Enter with a `split` transition mirroring the dual-proxy fork; animate a fault packet travelling along the ingress path into FL2, retire the healthy FL2 status pill via an exit animation before the crimson `HTTP 5xx PANIC` badge appears, and flash-emphasize `bot_score = 0` on FL1.

### Part 2: Oscillation Trap & Incident Timeline

#### Slide 05 - The 5-Minute Oscillation Trap (Dark War-Room Radar)

- **Audience move**: Wonders why a global outage took nearly three hours to diagnose → sees the 5-minute regeneration wave produced by gradual ClickHouse rollout and understands why recovery-failure cycles mimicked an attack.
- **Relationships**: order — the Bot Management file regenerated every 5 minutes across the 11:05–17:06 UTC window; contrast — queries hitting non-updated ClickHouse shards produced good files while updated shards produced bad files, alternating global health until cluster convergence; link — oscillation caused responders to misdiagnose the internal bug as a fluctuating attack.
- **Composition**: Dark obsidian (`#0B1220`) war-room telemetry radar slide. Top header with `morph-clock-badge` (`5-MIN CYCLE`) and compact `morph-rail`; upper-left wide native area chart (`oscillation-schematic`) showing relative 5xx oscillation → full failure plateau → `13:05` bypass drop → `14:30` fix → `17:06` tail, with prominent inline schematic disclaimer directly below the plot; right architectural sidebar illustrating a 3-shard ClickHouse cluster rolling from mixed (`GOOD` / `BAD`) to 100% updated (`ALL BAD`).
- **Title**: A 5-Minute ClickHouse Rollout Cycle Made an Internal Bug Oscillate Like a Live Attack
- **Core message**: Because permission updates rolled out gradually across ClickHouse shards, every 5-minute query randomly emitted either a valid or oversized file—causing global 5xx errors to spike and self-heal repeatedly until all shards updated.
- **Content**:
  - Native schematic area chart (`oscillation-schematic`) over exact published UTC moments (`11:05`, `11:28`, `11:35`, `11:45`, `11:55`, `12:10`, `12:30`, `13:05`, `13:37`, `14:24`, `14:30`, `15:30`, `17:06`) depicting baseline → oscillating 5-min good/bad cycles → stable failing plateau → `13:05` KV/Access bypass step-down → `14:30` global restore → `17:06` long tail clearing
  - Explicit inline disclaimer: `SCHEMATIC RECONSTRUCTION (DATA CLASS: SCENARIO) — X-axis timestamps are published UTC facts; Y-axis shows relative failure state only (Cloudflare published no error-rate magnitude).`
  - ClickHouse gradual rollout mechanism card: Query runs every `5 min` → hits un-updated shard (`default` only → `GOOD FILE` → brief global recovery) OR updated shard (`default + r0` → `BAD FILE >200` → global 5xx spike) → eventually every node updated → stabilized in continuous failing state
- **Visualization**: `oscillation-schematic` — native area chart (`chart/area_chart`), 1 schematic series across 13 published/anchored UTC clock points (`Data class: scenario` for relative Y-axis values 0–100). `Native-ready`: oscillation-schematic=yes
- **Data class: scenario**: Y-axis relative 5xx index values (`2, 85, 18, 88, 22, 92, 95, 62, 65, 64, 14, 10, 2`) are schematic shape values only because the published source states the oscillating pattern and UTC timestamps without publishing error-rate magnitudes.
- **Fact IDs**: source-2025 "The outage" section; source-2025 timeline table.
- **Motion suggestion**: Enter with a `clock` transition reinforcing the 5-minute periodic sweep; wheel-enter the 5-minute timer badge, animate a pulse across the ClickHouse shard diagram, flash the "Stabilized Failing Plateau" callout, and retain `morph-clock-badge` + `morph-rail` for Slide 06.

#### Slide 06 - Forensic Incident Timeline (11:05 → 17:06 UTC)

- **Audience move**: Has seen the oscillating wave shape → walks chronologically through every published UTC timestamp across two distinct operational acts: 97 minutes of wrong-layer KV triage vs rapid resolution once Bot Management was isolated.
- **Relationships**: order — nine published UTC milestones proceed in strict chronological sequence from `11:05` to `17:06`; contrast — Phase 1 (`11:05–13:05`) fought downstream Workers KV symptoms while Phase 2 (`13:37–17:06`) targeted and fixed the Bot Management config pipeline; link — halting bad file propagation at `14:24` enabled global recovery by `14:30`.
- **Composition**: Light cool-grey (`#F4F6FA`) dual-track timeline spread. Top morphed UTC Severity Rail (`morph-rail`) and `morph-clock-badge` advancing right across the timeline; two clean horizontal swimlane cards stacked cleanly — **Track A (`11:05 → 13:05 UTC · 97 min to First Relief`: Misdirected KV Triage & Proxy Bypass)** with 4 chronological milestone blocks + bypass state switch badge, and **Track B (`13:37 → 17:06 UTC · 6 min Global Fix + 156 min Tail`: Rollback, Halt & Recovery)** with 5 chronological milestone blocks.
- **Title**: Chronology: 97 Minutes of Wrong-Layer Triage Before First Relief, Then 6 Minutes From Fix to Core Recovery
- **Core message**: Before knowing the trigger, engineers cut Workers KV and Access impact via a 13:05 legacy-proxy bypass; once bad config pushes stopped at 14:24, global core routing recovered by 14:30.
- **Content**:
  - Track A — Detection & Misdirection (`11:05 → 13:05 UTC`, `1h 37m` from `11:28` impact to first bypass):
    - `11:05` `NORMAL`: Database access control change deployed on ClickHouse
    - `11:28` `CRITICAL`: Deployment reaches customer edge; first HTTP 5xx errors observed
    - `11:31 / 11:32 / 11:35`: First automated test detects fault (`+3m`) → manual investigation starts (`+4m`) → incident call opened (`+7m`)
    - `11:32–13:05`: Team investigates Workers KV elevated errors/traffic; attempts traffic manipulation & account limiting
    - `13:05` `BYPASS`: Workers KV & Access internal bypass falls back to prior proxy version — impact reduced before trigger is known
  - Track B — Isolation, Global Fix & Tail Recovery (`13:37 → 17:06 UTC`, `3h 02m` to core recovery, `5h 38m` total):
    - `13:37`: Confident Bot Management config file is trigger; parallel workstreams launch, fastest is last-known-good file restore
    - `14:24` (Halt): Bot Management confirmed as 500 source; automated generation & propagation of new config files stopped
    - `14:24` (Verify): Manual known-good file tested in distribution queue; recovery verified; global acceleration begins
    - `14:30` `RECOVERED`: Good file deployed globally + core proxy restart; core traffic largely normal (`6 min` after halt)
    - `17:06` `CLOSED`: All remaining downstream services restarted (including login backlog concurrency scaling at `15:30`); all systems normal
- **Fact IDs**: source-2025 timeline table (all 9 rows); source-2025 outage & other-impact sections.
- **Motion suggestion**: Morph `morph-rail` and `morph-clock-badge` from P05 onto P06; glide the timeline cursor along the rail, rise-enter Track A & B milestone rows, and run an exit-to-enter replacement sequence retiring the failing Workers KV core-proxy state badge when `13:05 BYPASS ACTIVE` engages.

#### Slide 07 - Detection vs Diagnosis Gap & Interactive Symptom Audit

- **Audience move**: Assumes slow incident response → sees that automated alerting fired in 3 minutes while diagnosis took 2h 53m, and interactively unpacks the three published cues that sustained the false attack hypothesis.
- **Relationships**: contrast — 3 minutes to detect versus 173 minutes (2h 53m) to identify the failing module, plus 6 minutes to deploy versus 156 minutes of downstream restarts; link — three concurrent cues (5-minute oscillation, off-Cloudflare status page outage, recent Aisuru DDoS wave) anchored the false attack hypothesis.
- **Composition**: Light cool-grey (`#F4F6FA`) two-zone analytical spread. Left zone (54% width): Hero contrast header (`3 min` Detection vs `2h 53m` Diagnosis) above **Native Chart #3 (`outage-phase-breakdown`, `chart/column_chart`)** accounting for all `338 min` (`3 + 94 + 79 + 6 + 156 min`) + compact callout strip noting Dashboard's two login availability waves (`11:30–13:10` = 100m KV outage; `14:40–15:30` = 50m login retry backlog). Right zone (42% width): **Interactive Click-to-Reveal Forensic Audit Panel** — 3 clickable symptom cards ("1. 5-Min Spike/Recovery Cycle", "2. Off-Cloudflare Status Page Down", "3. Recent Aisuru DDoS Priming") that reveal their verified Forensic Truth panels on click.
- **Title**: Alerting Fired in 3 Minutes; Diagnosis Took 2h 53m Because Three Cues Pointed to an Attack
- **Core message**: Detection was nearly instant—the 58× gap to diagnosis came from three converging anomalies that made a self-inflicted config bug look like a coordinated hyper-scale DDoS attack.
- **Content**:
  - Hero diagnostic contrast: `3 min` automated detection (`11:28 → 11:31`) vs `2h 53m` (`173 min`) module identification (`11:31 → 14:24`)
  - Native column chart (`outage-phase-breakdown`) accounting for every minute of the `338-min` (`5h 38m`) outage:
    - `Detect (11:28–11:31)`: `3 min`
    - `KV Triage (11:31–13:05)`: `94 min`
    - `Trigger Isolation (13:05–14:24)`: `79 min`
    - `Global Fix (14:24–14:30)`: `6 min`
    - `Tail Restarts (14:30–17:06)`: `156 min`
  - Dashboard dual-wave note: Wave 1 `11:30–13:10` (`100 min`, KV gateway failure) · Wave 2 `14:40–15:30` (`50 min`, login retry backlog resolved by scaling control-plane concurrency)
  - Three interactive Symptom → Forensic Truth cards (click symptom header to reveal forensic truth):
    1. Symptom: `5-Minute Oscillating 5xx Spikes` → Truth: Gradual ClickHouse cluster rollout alternated updated (`r0` dupes) vs un-updated shards every 5-min query cycle
    2. Symptom: `Status Page Simultaneously Down` → Truth: Hosted completely off Cloudflare infrastructure with zero dependency — pure coincidence that amplified attack suspicion
    3. Symptom: `Aisuru DDoS Wave Recency Bias` → Truth: Recent record-breaking Aisuru DDoS attacks (`7.3–15 Tbps` context cited in post) primed internal chat toward attack hypotheses
- **Visualization**: `outage-phase-breakdown` — native column chart (`chart/column_chart`), 5 sequential phases summing exactly to 338 minutes (`3, 94, 79, 6, 156`). `Native-ready`: outage-phase-breakdown=yes
- **Fact IDs**: source-2025 timeline table; source-2025 status-page & Aisuru DDoS paragraphs; source-2025 other-impact dashboard waves.
- **Motion suggestion**: Enter with a `push` transition; pulse the `3 min vs 2h 53m` gap metric; configure the 3 symptom cards as interactive `trigger_shape` click triggers that reveal their paired Forensic Truth overlays on click.

### Part 3: Root-Cause Mechanism & Systemic Condition

#### Slide 08 - Code & Memory Root-Cause Chain (Dark Forensic Deep-Dive)

- **Audience move**: Understands why diagnosis stalled → traces the exact five-step technical failure chain from an unfiltered ClickHouse SQL metadata query to an unhandled Rust `Result::unwrap()` panic in `fl2_worker_thread`.
- **Relationships**: link — five strict causal stages (`r0` explicit permissions → unfiltered `system.columns` SQL → >2× duplicate feature rows → 200-feature memory limit breach → Rust `unwrap()` thread panic); parent — `default` distributed table queries underlying `r0` shard tables.
- **Composition**: Dark obsidian (`#0B1220`) forensic architecture deep-dive. Top 5-stage horizontal causal pipeline connected by directional telemetry vectors (`1. Explicit r0 Grants` → `2. Unfiltered SQL` → `3. >2× Feature File` → `4. 200-Item Limit Hit` → `5. FL2 Rust Panic`); bottom two-column code & capacity terminal band — Left: verbatim ClickHouse SQL block highlighting the missing `AND database = 'default'` predicate; Right: visual runtime feature-limit gauge (`~60 in use` vs `200 preallocated max` vs `>200 breached file`) stacked above the verbatim Rust panic console line + `morph-factor-chip` bridge badge.
- **Title**: A Missing SQL Database Filter Doubled Features Past a 200-Item Limit Into a Rust `unwrap()` Panic
- **Core message**: Every single component behaved strictly as coded—the catastrophe emerged from unverified assumptions linking ClickHouse schema visibility to a panicking Rust preallocation guard.
- **Content**:
  - 5-stage causal chain (`ClickHouse` + `Rust` authentic brand marks):
    1. `11:05 UTC` Explicit `r0` Grants: Shared distributed queries migrated toward initial user accounts for fine-grained limits, exposing underlying `r0` shard table metadata alongside `default`
    2. Unfiltered Metadata Query: Feature-file generator queried `system.columns` filtering only `table = 'http_requests_features'` with **no `database` filter**
    3. Duplicate Column Explosion: Query returned both `default` and `r0` column metadata, **more than doubling** feature-file rows
    4. Fixed 200-Feature Preallocation: Bot Management preallocates memory for max `200` ML features (vs `~60` active in production) for edge performance
    5. Unhandled FL2 Panic: Loading `>200` features returned `Err`, and FL2 called `Result::unwrap()`, crashing `fl2_worker_thread` and emitting `HTTP 5xx`
  - Verbatim SQL excerpt: `SELECT name, type FROM system.columns WHERE table = 'http_requests_features' order by name;` (callout: missing `AND database = 'default'`)
  - Verbatim Rust panic trace: `thread fl2_worker_thread panicked: called Result::unwrap() on an Err value`
  - Bridge chip (`morph-factor-chip`): `4 CONVERGING CONDITIONS → NO SINGLE ROOT CAUSE`
- **Fact IDs**: source-2025 "The query behaviour change" and "Memory preallocation" sections.
- **Motion suggestion**: Enter with an `uncover` transition peeling away symptoms to expose the dark code layer; animate fault packets via `path_right` and `path_down` from the SQL block into the Rust panic terminal; grow-shrink pulse the `>200 / 200` breach meter and teeter the panic banner; establish `morph-factor-chip` for Slide 09.

#### Slide 09 - Four Converging Factors (Swiss-Cheese Alignment)

- **Audience move**: Tempted to blame one SQL line or one `unwrap()` → recognizes that four independent technical and procedural defenses had to fail simultaneously, led by unstaged global internal-config propagation.
- **Relationships**: membership — four distinct contributing factors belong to this single incident; contrast — two are code/design assumptions (`Implicit SQL Scope`, `Unbounded Panic Path`) and two are operational/process gaps (`Weak Internal Config Validation`, `Unstaged Global Config Rollout`); overlap — all four holes aligned along one fault trajectory.
- **Composition**: Light cool-grey (`#F4F6FA`) custom Swiss-Cheese architectural breathing spread. Left-to-right custom vector diagram of 4 vertical translucent/layered defense plates (`2 CODE LAYERS` in cyan/crimson, `2 PROCESS LAYERS` in orange/amber) pierced cleanly by a horizontal crimson fault beam (`11:05 → Global 5xx`), with each plate anchored to a crisp numbered evidence card below detailing the factor, claim class (`Observed` / `Inferred`), and timeline trace; Factor #4 highlighted as the `morph-systemic-banner` carrying into Slide 10.
- **Title**: Four Conditions Aligned Simultaneously—Two in Code and Two in Process
- **Core message**: Blaming a single bug misses the system: implicit query scope, panicking bounds checks, unvalidated internal configs, and unstaged global rollout all had to converge.
- **Content**:
  - Morphed header chip (`morph-factor-chip`): `4 CONVERGING CONDITIONS`
  - Defense Layer 1 (`CODE · Observed`): **Implicit `default` Database Assumption** — Legacy `system.columns` query assumed only `default` metadata would appear and was never revisited when explicit `r0` permissions rolled out (`11:05 UTC`)
  - Defense Layer 2 (`CODE · Observed`): **Unbounded Failure Path on Fixed Limit** — The `200`-feature preallocation limit guarded memory performance but lacked graceful rejection or fallback, turning an oversized file into a thread panic
  - Defense Layer 3 (`PROCESS · Inferred from Remediation`): **Trusted Internal Config Ingestion** — Internally generated Cloudflare configuration files bypassed the strict input validation applied to customer-supplied input
  - Defense Layer 4 (`PROCESS · Systemic Carry-Over`, `morph-systemic-banner`): **Rapid Unstaged Global Propagation & Gradual Cluster Rollout** — Feature files pushed worldwide every 5 minutes without staged PoP rollout or per-feature kill switch, while gradual ClickHouse updates masked the rollout as an attack
- **Fact IDs**: source-2025 query-behaviour, memory-preallocation, outage, and remediation sections.
- **Motion suggestion**: Morph `morph-factor-chip` from P08; zoom-enter the 4 Swiss-Cheese plates, fire a fault vector across all four apertures via `path_right`, and shimmer-emphasize Factor #4 (`morph-systemic-banner`) to bridge directly into Slide 10.

#### Slide 10 - Systemic Condition: 2019 WAF Regex vs 2025 Bot Feature File

- **Audience move**: Views Nov 2025 as an isolated Bot Management fluke → recognizes the exact architectural echo of Cloudflare's 2 July 2019 WAF outage and sees why the absence of a kill switch multiplied recovery time nearly 7×.
- **Relationships**: contrast — 2019 (WAF PCRE regex backtracking CPU exhaustion, 27-min main outage, Quicksilver p99 2.29s, rescued by global kill switch) vs 2025 (ClickHouse Bot Management feature file >200 limit, 182-min main outage, 5-min cluster push, no per-feature kill switch); overlap — both bypassed staged DOG/PIG/Canary rollouts to push internally generated security config globally at threat-response speed.
- **Composition**: Light cool-grey (`#F4F6FA`) high-density comparative spread. Top carried-over systemic banner (`morph-systemic-banner` morphed from P09); left half featuring **Native Chart #4 (`outage-2019-vs-2025`, `chart/grouped_bar_chart`)** contrasting exact published phase durations in minutes (`Detection 3 vs 3`, `Diagnosis 15 vs 173`, `Main Recovery 27 vs 182`, `Full Restoration 70 vs 338`) with multiplier badges (`11.5× diagnosis`, `6.7× main recovery`); right half stacked dual-era forensic comparison cards (`2 July 2019` vs `18 November 2025`) naming trigger, propagation path, rollout bypass, and kill-switch outcome.
- **Title**: Six Years Apart, 2019 and 2025 Share One Systemic Condition: Fast Global Internal Configs
- **Core message**: Triggers changed from PCRE regex backtracking to a ClickHouse SQL join, but pushing unvalidated internal security configs globally without staged rollout or kill switches produced Cloudflare's worst outage since 2019.
- **Content**:
  - Carried-over systemic headline (`morph-systemic-banner`): **Shared Systemic Condition (Cross-Incident Inference)** — Internally generated threat-response configs push worldwide in seconds/minutes without DOG/PIG/Canary staging
  - Native grouped bar chart (`outage-2019-vs-2025`, exact derived minutes from both posts):
    - `Detection`: `2019 = 3 min` (`13:42→13:45`) vs `2025 = 3 min` (`11:28→11:31`) — identical alerting
    - `Diagnosis (post-detect)`: `2019 = 15 min` (`13:45→14:00`) vs `2025 = 173 min` (`11:31→14:24`) — **11.5× longer**
    - `Main Traffic Recovery`: `2019 = 27 min` (`13:42→14:09`) vs `2025 = 182 min` (`11:28→14:30`) — **6.7× longer**
    - `Full Restoration`: `2019 = 70 min` (`13:42→14:52`) vs `2025 = 338 min` (`11:28→17:06`) — **4.8× longer**
  - 2 July 2019 Card: Single WAF XSS rule (`.*.*=.*` PCRE catastrophic backtracking across 3,868 rules) exhausted HTTP CPU (~100%, 80% traffic drop, HTTP 502); Quicksilver KV pushed globally in `p99 2.29s` skipping `DOG → PIG → Canary`; **Global Terminate kill switch** executed `14:07 → 14:09` (`2 min` recovery; Access lockout delayed execution)
  - 18 November 2025 Card: ClickHouse `r0` duplicate columns doubled Bot Management feature file (`>200` limit); 5-min cluster push with **no per-feature kill switch** required manual queue injection + core proxy restart
- **Visualization**: `outage-2019-vs-2025` — native grouped bar chart (`chart/grouped_bar_chart`), 2 series (`2 Jul 2019` vs `18 Nov 2025`) across 4 exact derived duration phases (`3/15/27/70` vs `3/173/182/338` min). `Native-ready`: outage-2019-vs-2025=yes
- **Fact IDs**: source-2019 events, Quicksilver (p99 2.29s), DOG/PIG/Canary, 3,868 rules, global terminate (14:07–14:09, 14:52); source-2025 remediation & worst-since-2019 paragraph.
- **Motion suggestion**: Morph `morph-systemic-banner` from P09 into P10's header band; expand-enter the 2019 vs 2025 comparison columns, pulse the `11.5× longer diagnosis` badge, and dissolve-enter the kill-switch takeaway.

### Part 4: Controls, Accountability & Open Audit Trail

#### Slide 11 - Controls That Held & Corrective Actions Accountability

- **Audience move**: Ready to assess resilience and follow-through → sees the three protective controls worth preserving alongside a transparent accountability audit of Cloudflare's four published commitments—where Owner, Due Date, and Verification all remain `NO DATA`.
- **Relationships**: membership — three controls that bounded damage form one protective set, and four published commitments form the remediation set; link — each corrective action maps directly to one contributing factor or latency effect; contrast — commitments are stated clearly while operational accountability metadata (`Owner`, `Due`, `Verification`) is absent.
- **Composition**: Light cool-grey (`#F4F6FA`) dual-band governance spread. Top emerald-accented 3-column horizontal strip: **Three Controls That Held & Must Be Protected** (`3-Min Auto Detection`, `13:05 KV/Access Bypass`, `FL1 Graceful Degradation`). Main lower band: full-width **Native Semantic Table #2 (`corrective-actions`, `table/record_table`)** listing all 4 published commitments, Class (`Prevention`/`Mitigation`), Factor Addressed, and explicit amber `NO DATA` audit cells for `Owner`, `Due Date`, and `Verification`, paired with compact `morph-rail` & `morph-signal` ready to close into P12.
- **Title**: Three Controls Bounded Damage; Four Published Commitments Still Lack Owners, Dates, and Verification
- **Core message**: Automated alerting, legacy bypasses, and FL1 graceful degradation proved their worth—but turning four public promises into engineering guarantees requires named owners, target dates, and verification tests.
- **Content**:
  - Top Emerald Strip — 3 Controls That Held (Observed facts; judged worth protecting):
    1. **3-Minute Automated Detection**: Synthetic monitoring fired at `11:31` (`+3 min`), human triage at `11:32`, call at `11:35`
    2. **Usable Pre-Diagnosis Bypass**: `13:05` internal fallback routed Workers KV & Access to prior proxy before root trigger was known
    3. **Graceful Older Proxy Path**: FL1 avoided HTTP 5xx entirely; customers without bot-score rules experienced zero disruption
  - Native Semantic Table (`corrective-actions`, 4 rows × 6 columns: `Published Corrective Action`, `Class`, `Factor Addressed`, `Owner`, `Due`, `Verification`):
    1. Harden ingestion of Cloudflare-generated config files like user-generated input | `Prevention` | Unvalidated internal config ingestion | `NO DATA` | `NO DATA` | `NO DATA`
    2. Enable more global kill switches for features | `Mitigation` | Rapid unstaged global propagation | `NO DATA` | `NO DATA` | `NO DATA`
    3. Eliminate ability for core dumps / error reports to overwhelm resources | `Mitigation` | Observability CPU latency spike | `NO DATA` | `NO DATA` | `NO DATA`
    4. Review failure modes for error conditions across all core proxy modules | `Prevention` | Unbounded `unwrap()` failure path | `NO DATA` | `NO DATA` | `NO DATA`
  - Audit note: Explicit `NO DATA` entries keep missing accountability metadata visible rather than quietly omitted
- **Visualization**: `corrective-actions` — native semantic table (`table/record_table`), 4 rows × 6 columns. `Native-ready`: corrective-actions=yes
- **Fact IDs**: source-2025 remediation list; source-2025 timeline 11:31 & 13:05; source-2025 FL/FL2 & latency paragraphs.
- **Motion suggestion**: Enter with a `reveal` transition; peek-enter the three emerald control tiles, fade in the native accountability table, and flash-emphasize the `NO DATA · UNASSIGNED` audit warning badge; carry `morph-rail` & `morph-signal` to P12.

#### Slide 12 - Open Questions, Source Audit Trail & Engineering Imperative (Dark Closing Anchor)

- **Audience move**: Might assume the published postmortem settles everything → leaves with an exact checklist of five unsettled record gaps, direct one-click links to all primary records, and one durable architectural takeaway.
- **Relationships**: membership — five unresolved items belong to the open audit trail; contrast — two are internal timestamp contradictions inside Cloudflare's post (`11:20 vs 11:28`, `13:04/13:05/13:10`) while three are unpublished data absences (`Blast Cost`, `Action Ownership`, `Other Proxy Modules`); link — every verified figure in slides 1–12 traces directly to the two primary blog URLs.
- **Closing impact**: Binding takeaway — Treat internally generated configuration as untrusted external input, bound every preallocated runtime limit gracefully, and keep an out-of-band kill switch on every globally pushed module—with every claim in this dossier verifiable in one click.
- **Composition**: Dark obsidian (`#0B1220`) architectural closing anchor balancing P01. Top morphed `morph-rail` + `morph-signal` concluding the full incident arc (`11:05 → 17:06 UTC · RESOLVED`); left panel (56% width) listing the **5 Unsettled Open Questions** cleanly grouped into `2 Timestamp Discrepancies` (amber badges) and `3 Unpublished Absences` (crimson/slate `NO DATA` / `UNCONFIRMED` tags) with exact settling evidence; right panel (40% width) housing the **Primary Source Verification Dossier** (3 clickable live URLs + audit derivation rules) above a glowing orange/emerald **Hardening Imperative** closing banner and Cloudflare brand mark.
- **Title**: Five Questions Remain Unsettled—And Every Figure Here Traces Directly to Primary Sources
- **Core message**: A rigorous postmortem keeps its own gaps visible: two timestamp conflicts and three missing disclosures remain open, while every stated metric links directly to Cloudflare's published records.
- **Content**:
  - 5 Unsettled Open Questions (with evidence needed to settle):
    1. **Impact Start Conflict (`11:20` vs `11:28 UTC`)**: Opening prose cites `11:20`; official timeline cites `11:28` (this dossier derives all durations from `11:28` explicitly)
    2. **KV Bypass Timestamp Spread (`13:04` / `13:05` / `13:10`)**: Narrative cites `13:04` patch & `13:10` Dashboard recovery; timeline cites `13:05` bypass for one mitigation
    3. **Blast Radius & Cost (`NO DATA`)**: Zero published error counts, request volumes, affected-customer totals, availability %, or financial impact
    4. **Remediation Accountability (`NO DATA`)**: Zero owners, delivery dates, or verification criteria published for the four commitments
    5. **Sibling Proxy Modules (`UNCONFIRMED`)**: Audit promised across all core proxy modules, but whether other modules share `unwrap()` panics is unconfirmed
  - Verified Source Audit Trail (3 clickable hyperlinks):
    - Primary (Slides 1–9, 11–12): Matthew Prince, *Cloudflare outage on November 18, 2025* (`https://blog.cloudflare.com/18-november-2025-outage/`)
    - Comparison (Slide 10): John Graham-Cumming, *Details of the Cloudflare outage on July 2, 2019* (`https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/`)
    - Operator Status Record (Uncited by policy): *Cloudflare System Status* (`https://www.cloudflarestatus.com/`) — explicitly excluded as a figure source because it failed during the incident
  - Closing Engineering Imperative: Validate self-generated config as untrusted input · replace `unwrap()` limits with bounded fallbacks · ship global kill switches before global push
- **Hyperlinks**:
  - `Cloudflare outage on November 18, 2025` -> `https://blog.cloudflare.com/18-november-2025-outage/`
  - `Details of the Cloudflare outage on July 2, 2019` -> `https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/`
  - `Cloudflare System Status` -> `https://www.cloudflarestatus.com/`
- **Fact IDs**: source-2025 opening paragraph, timeline table, other-impact section, remediation list, author header; source-2019 author header.
- **Motion suggestion**: Morph `morph-rail` and `morph-signal` from P11 into the closing resolved bar on P12; rise-enter the 5 open questions, grow-and-turn the Verified Audit badge, and shimmer the Closing Engineering Imperative banner.

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: One formal, engineering-grade speaker note per slide (12 notes total), strictly grounded in the final slide SVG and the two published Cloudflare accounts. Notes carry operational context, explicit claim classes (observed fact / derived arithmetic / cross-incident inference / scenario schematic / NO DATA gap), smooth transitions between slides, and never introduce unverified numbers, names, or speculation.
- **Total duration**: approximately 20–24 minutes at a measured executive engineering briefing pace across 12 slides
- **Notes style**: formal
- **Presentation purpose**: Record and hand off a source-anchored forensic reconstruction of the 18 November 2025 Cloudflare outage, explain the SQL-to-Rust-panic mechanism and 5-minute oscillation trap, compare the 2019 vs 2025 systemic propagation condition, and audit controls, commitments, and unresolved gaps.
