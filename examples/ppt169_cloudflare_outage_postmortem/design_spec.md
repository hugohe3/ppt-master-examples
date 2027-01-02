<!-- ppt-master-schema: design-spec/v1 -->
# Cloudflare Outage Postmortem - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Cloudflare Outage Postmortem |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | planned |
| Page Count | 12 |
| Primary Language | en-US |
| Target Audience | Site Reliability Engineers, infrastructure architects, and engineering leadership reviewing global edge outage resilience |
| Communication Intent | Reconstruct the Nov 18, 2025 Cloudflare global outage from primary evidence, trace its ClickHouse and FL2 Rust mechanisms, compare systemic patterns with Jul 2, 2019, and audit published corrective actions including NO DATA governance gaps |
| Desired Audience Outcome | Accept verified UTC facts without blame, recognize recurring global-config-push failure patterns, and enforce validation, progressive rollout, and independent kill switches |
| Core Message / Ask / Action | Treat internal configuration pipelines like untrusted input with hard schema filters, progressive rollout, and independent kill switches so no metadata change can crash edge proxies globally |
| Delivery Context | Hybrid presenter-led blameless engineering postmortem briefing and standalone technical reference dossier |
| Artifact Afterlife | Audit-ready engineering postmortem reference and remediation governance tracker |
| Reading Mode | balanced |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Template Application | Follow the installed incident-postmortem Style workspace (direction/method segment, flat structure): blameless briefing cadence, facts before interpretation before action, consistent UTC timestamps with source provenance, observed-vs-inferred claim discipline, Swiss-minimal geometry, and explicit NO DATA governance auditing for unpublished action owners, due dates, and verification gates. Override the Style fallback palette with the confirmed RYB neutral-paper, deep slate-charcoal, brick-crimson, and restrained warm-amber system with zero green or teal. |
| Template Reuse Scope | style |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user confirmed |
| Custom Animations | disabled — transition-only |
| Narration Audio | disabled — default |
| Required Coverage | All verified Nov 18, 2025 UTC timestamps and 338-min outage breakdown; ClickHouse explicit r0 grants, unfiltered system.columns query, and FL2 Rust Result::unwrap() vs legacy FL bot_score=0 divergence; all 6 impacted product surfaces; explicitly labeled schematic 5-min oscillation curve; Jul 2, 2019 vs Nov 18, 2025 systemic and quantitative comparison; all 4 published Nov 18, 2025 corrective actions with explicit NO DATA audit columns; clickable links to both official Cloudflare blog postmortems |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: briefing
- **Visual style**: swiss-minimal

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #FFFFFF | Crisp neutral architectural paper ground for factual engineering slides |
| Secondary background | #F6F7F9 | Cool slate-paper bands, table zebra rows, evidence panels, and SQL/log blocks |
| Primary | #18222D | Deep slate-charcoal architectural spine, dark anchor/pivot surfaces, primary headings, and calm recovered/baseline state |
| Accent | #B92B27 | Disciplined brick-crimson strictly for root-cause failure, critical outage severity, and threshold breaches on light grounds |
| Secondary accent | #B45309 | Restrained tonal warm-amber strictly for intermediate degraded tiers, partial relief, detection friction, and NO DATA audit tags |
| Body text | #18222D | Primary body ink on light paper (#F8FAFC on #18222D dark grounds) |
| Secondary text | #4A5568 | Subtitles, captions, source provenance, and unaffected baseline series |
| Divider | #CBD5E1 | Hairline Swiss grid dividers and chart axes (#94A3B8 for emphasized axes/rules) |

### Supporting Palette (Reference)

- **Dark-ground critical accent**: `#EF4444` — reserved strictly for critical markers, numerals, and callout badges on `#18222D` dark grounds (never used for small text on white paper)
- **Soft critical tint**: `#FDF2F2` (paired with `#991B1B` label ink for light-ground critical badges)
- **Soft degraded / audit tint**: `#FEF3C7` (paired with `#92400E` label ink for degraded tiers and `NO DATA` audit cells)
- **Slate tonal steps**: `#334155` (dark hairline/surface step), `#64748B` (tertiary axis labels), `#E2E8F0` (subtle table row rules)
- **No green / no teal rule**: Recovered, baseline, and unaffected states use deep slate `#18222D` / `#4A5568` + explicit text labels and check/shield icons so charts and tables preserve unmistakable grayscale value hierarchy without RGB traffic-light clutter

## IV. Typography System (Reference)

- **Title stack**: 'Inter', sans-serif
- **Body stack**: 'Inter', sans-serif
- **Code stack**: 'IBM Plex Mono', monospace

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 18 |
| Title | 32 |
| Subtitle | 18 |
| Annotation | 13 |
| Code | 13 |
| Data | 40 |

## V. Layout Principles

- **Layout (binding)**: Maintain consistent UTC timestamp precision, pair every severity color with an explicit text label, preserve zero AI or web raster imagery across all 12 slides, and never fabricate unpublished remediation owners, dates, or verification gates.

### Spatial Hierarchy (Reference)

- Strict Swiss architectural grid (`1280×720`, 48px outer margins, hairline horizontal/vertical rules, tabular lining figures, left-aligned flush typography, generous breathing room).
- Tone alternation for pacing: crisp `#FFFFFF` architectural paper on analytical/evidence slides, anchored by a high-contrast `#18222D` dark-charcoal spine on P01 Cover, a full dark-charcoal `#18222D` systemic pivot on P09, and a dark primary-source verification footer on P12.
- Structural diagrams use solid-massing Office preset geometry (`chevron`, `rightArrow`, `downArrow`, `homePlate`) and crisp filled architectural blocks — never thin-line draft sketches or repetitive bordered card spam.

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Meaning |
| --- | --- |
| tabler-outline/alert-triangle | Critical failure / HTTP 5xx outage / threshold breach |
| tabler-outline/alert-circle | Degraded state / diagnostic friction / partial impact |
| tabler-outline/clock | UTC chronology / elapsed duration / 5-minute cycle |
| tabler-outline/database | ClickHouse distributed cluster and schema metadata |
| tabler-outline/database-x | Unfiltered metadata query / duplicate feature rows |
| tabler-outline/server | Core edge proxy infrastructure (FL2 / FL / Pingora) |
| tabler-outline/cpu | CPU exhaustion (2019 regex / 2025 observability overhead) |
| tabler-outline/shield | Bot Management / WAF Managed Rules security layer |
| tabler-outline/shield-check | Preserved controls / fail-safe auth behavior / invariants |
| tabler-outline/activity | Error-rate telemetry / 5-minute oscillation signal |
| tabler-outline/terminal | SQL query / Rust panic trace / diagnostic evidence |
| tabler-outline/power | Global kill switch / WAF terminate control |
| tabler-outline/route | Workers KV and Access proxy bypass path |
| tabler-outline/refresh | Rollback / last-known-good restore / downstream restarts |
| tabler-outline/help-circle | NO DATA audit gap / unconfirmed hypothesis |
| tabler-outline/check | Restored / verified / baseline state (neutral slate) |
| tabler-outline/external-link | Official Cloudflare primary-source blog hyperlink |
| simple-icons/cloudflare | Cloudflare official brand mark |

## VII. Visualization Reference List (Reference)

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P03 | chart | chart/horizontal_bar_chart | Elapsed incident milestones in minutes from 11:28 UTC impact start |
| P04 | table | table/record_table | Six impacted Cloudflare product surfaces with severity tier, failure mode, and recovery window |
| P05 | chart | chart/line_chart | Explicitly labeled schematic 5-minute oscillation curve illustrating good/bad ClickHouse shard cycles |
| P08 | chart | chart/column_chart | 338-minute outage phase breakdown across six verified chronological intervals |
| P10 | chart | chart/grouped_bar_chart | Quantitative response milestone comparison between Jul 2, 2019 and Nov 18, 2025 |
| P11 | table | table/record_table | Published Nov 18, 2025 corrective actions with explicit NO DATA owner, due-date, and verification audit columns |

## VIII. Image Resource List

None planned.

## IX. Content Outline

### Part 1: Incident Summary & Verified Chronology

#### Slide 01 - Cloudflare Global Outage: Blameless Engineering Postmortem

- **Audience move**: Orient engineering stakeholders immediately to the scope, rigor, and blameless factual frame of the Nov 18, 2025 & Jul 2, 2019 dossier.
- **Relationships**: none
- **Rhythm**: anchor
- **Cover impact**: Monumental asymmetric Swiss dossier cover pairing a 390px deep slate-charcoal architectural spine (`#18222D`) with stark `#FFFFFF` specification grid, oversized `338 min` / `182 min` telemetry stamps, and zero decorative clutter.
- **Composition**: Asymmetric 390px left dark-slate spine holding the Cloudflare brand mark, dossier classification stamp, and two-incident scope ledger; right white architectural paper field ruled with fine technical registration lines framing the bold title, concise factual thesis, and key numerical index (`182 min` core impact · `338 min` full recovery · `6+ yr` systemic recurrence).
- **Title**: Cloudflare Global Outage: Blameless Engineering Postmortem
- **Core message**: Engineering dossier reconstructing the Nov 18, 2025 338-minute global outage, its ClickHouse-to-FL2 causal chain, and its systemic parallels with Jul 2, 2019.
- **Content**: Incident Dossier ID: CF-PM-2025-11-18 (with historical comparison CF-PM-2019-07-02); Primary Incident: Nov 18, 2025 (11:20/11:28–17:06 UTC); Worst core-traffic outage since July 2, 2019 (6+ years); Primary sources: Official Cloudflare Engineering Postmortems (Matthew Prince, Nov 18, 2025; John Graham-Cumming, Jul 12, 2019); All timestamps UTC; Blameless systems-first review.
- **Motion suggestion**: Morph anchor (`cf-brand-mark`, `dossier-spine-rule`) transitioning cleanly into P02 header bar.

#### Slide 02 - Nov 18, 2025: 338-Minute Outage Triggered by Internal Config Bug

- **Audience move**: Establish the complete incident verdict on one glanceable page before walking through timestamps and code mechanisms.
- **Relationships**: order (ClickHouse r0 grant -> unfiltered system.columns query -> doubled >200 feature file -> FL2 Rust panic -> global HTTP 5xx outage); contrast (Confirmed internal config fault vs ruled-out cyber attack / DDoS)
- **Rhythm**: dense
- **Composition**: Top architectural KPI ledger (4 hairline-separated metric zones across full width: `182 min` core traffic impact 11:28–14:30 UTC, `338 min` full recovery 11:28–17:06 UTC, `>200` features vs `~60` normal cap=200, `0` malicious actors); center horizontal solid-massing chevron causal chain (`preset_shape` chevrons in slate→amber→crimson); bottom two-column ruled ledger separating **Confirmed Observations** from **Explicitly Ruled-Out Hypotheses**.
- **Title**: Nov 18, 2025: 338-Minute Outage Triggered by Internal Config Bug
- **Core message**: Full-event executive summary establishing duration, impact scope, non-malicious origin, and five-step causal chain.
- **Content**: 11:05 UTC ClickHouse permissions change deployed; 11:20 UTC first 5xx spike in narrative (11:28 UTC impact starts in official timeline table); 14:30 UTC core traffic largely restored (182m from 11:28 / 190m from 11:20); 17:06 UTC all downstream services restored (338m from 11:28 / 346m from 11:20). Causal chain: ClickHouse explicit r0 grant -> unfiltered system.columns query -> Bot Management feature file >200 rows (vs ~60 normal, 200 cap) -> FL2 Rust Result::unwrap() panic -> global HTTP 5xx + latency spike. Confirmed NOT a cyber attack, DDoS, or malicious activity; external status-page outage was coincidental.
- **Motion suggestion**: Morph arrival from P01 (`dossier-spine-rule`); directional `path_right` causal chevron sequence across the 5-stage fault chain.

#### Slide 03 - Chronology (UTC): 182 Minutes to Core Recovery, 338 Minutes to Full Restoration

- **Audience move**: Anchor every subsequent analysis to one authoritative UTC clock showing exactly where time elapsed.
- **Relationships**: order (Chronological UTC milestones from 11:05 trigger through 17:06 full restoration)
- **Rhythm**: dense
- **Composition**: Left 64% calibrated native horizontal milestone bar chart (`p03-milestone-chart`) encoding exact elapsed minutes from 11:28 UTC impact start across 8 published checkpoints, color-coded strictly by slate (alert/restoration), warm-amber (partial bypass/backlog), and crimson (critical diagnosis/halt span); right 34% vertical ruled UTC provenance rail detailing the pre-impact 11:05 ClickHouse deploy, 11:20 narrative onset vs 11:28 table start note, and automated vs human detection timing.
- **Title**: Chronology (UTC): 182 Minutes to Core Recovery, 338 Minutes to Full Restoration
- **Core message**: Authoritative UTC milestone timeline tracing detection (+3m), KV/Access bypass (+97m), trigger isolation (+129m), core recovery (+182m), and full restoration (+338m).
- **Content**: Pre-impact: 11:05 UTC ClickHouse r0 access grant deployed; 11:20 UTC narrative 5xx onset; 11:28 UTC official timeline table impact start (T+0m). Milestones from 11:28 UTC: 11:31 (+3m) first automated test alert; 11:32 (+4m) manual investigation started; 11:35 (+7m) incident call created; 13:05 (+97m) Workers KV & Access proxy bypass (13:04 KV narrative patch); 13:37 (+129m) Bot Mgmt feature file confirmed as trigger; 14:24 (+176m) pipeline halted & known-good file tested; 14:30 (+182m) global rollback + proxy restart, core traffic restored; 15:30 (+242m) dashboard login backlog cleared; 17:06 (+338m) all services restored. Source: Cloudflare Blog (Nov 18, 2025), all times UTC.
- **Native-ready**: p03-milestone-chart=yes

#### Slide 04 - Six Product Surfaces Impacted Across Core Proxy, Auth, and Control Plane

- **Audience move**: Quantify blast radius accurately across every published Cloudflare product surface without rounding or omitting secondary effects.
- **Relationships**: membership (Six affected Cloudflare services grouped by severity tier and dependency path)
- **Rhythm**: dense
- **Composition**: Full-width Swiss borderless semantic native table (`p04-impact-table`) spanning 6 service rows × 4 crisp columns (`Product Surface`, `Severity`, `Observed Failure Mode`, `Recovery Window UTC`), using explicit text+color severity pills (`CRITICAL` crimson, `DEGRADED` warm amber, `PARTIAL` slate — zero green); bottom two-column forensic callout band highlighting Dashboard's two distinct availability dips (`11:30–13:10` and `14:40–15:30`) and CDN latency inflation from observability CPU load.
- **Title**: Six Product Surfaces Impacted Across Core Proxy, Auth, and Control Plane
- **Core message**: Complete impact inventory across Core CDN/Security, Turnstile, Workers KV, Access, Dashboard, and Email Security with exact failure modes and recovery windows.
- **Content**: (1) Core CDN & Security [CRITICAL]: FL2 returned HTTP 5xx error pages + high latency from observability CPU overhead; legacy FL assigned bot_score=0 causing false positives; core restored 14:30 UTC, full 17:06 UTC. (2) Turnstile [CRITICAL]: Failed to load, blocking unauthenticated Dashboard logins; recovered after 13:05/14:30 mitigations. (3) Workers KV [CRITICAL]: Elevated HTTP 5xx via core-proxy front-end gateway dependency; mitigated via proxy bypass at 13:04/13:05 UTC. (4) Cloudflare Access [CRITICAL]: Widespread new-auth failures until 13:05 bypass/rollback; existing sessions unaffected, failed logins safely blocked, config updates delayed then recovered. (5) Cloudflare Dashboard [DEGRADED]: Mostly operational but login blocked in two windows: 11:30–13:10 (100m, KV/Turnstile) and 14:40–15:30 (50m, login retry backlog resolved via concurrency scaling). (6) Email Security [PARTIAL]: Delivery unaffected; temporary IP reputation source loss reduced spam/domain-age detection (no critical impact); some Auto Move failures reviewed & remediated.
- **Native-ready**: p04-impact-table=yes
- **Motion suggestion**: Table wipe reveal + sequential `after_effect: dim` spotlighting the two bottom secondary-impact callouts.

### Part 2: Diagnostic Friction & Technical Root Cause

#### Slide 05 - 5-Minute Oscillation and Coincidental Status Failure Masked an Internal Bug

- **Audience move**: Explain empathetically why experienced responders initially suspected an adaptive hyper-scale DDoS attack instead of an internal config bug.
- **Relationships**: contrast (Three misleading live diagnostic signals vs their verified post-incident physical explanations)
- **Rhythm**: dense
- **Composition**: Left 58% native line chart (`p05-oscillation-chart`) prominently badged `[SCHEMATIC — ILLUSTRATIVE PATTERN ONLY]` plotting the 5-minute alternating good/bad feature-file error waves (11:20–12:30), stabilization into sustained failure once all ClickHouse nodes updated, partial 13:05 KV bypass dip, 14:30 rollback drop, and long tail to 17:06, with labeled highlight bands; right 38% stacked **3 Interactive Forensic Truth Cards** where each visible responder observation triggers a click-to-reveal verified truth overlay (`trigger_shape`).
- **Title**: 5-Minute Oscillation and Coincidental Status Failure Masked an Internal Bug
- **Core message**: Why oscillating 5-minute error waves, an unrelated external status-page outage, and early Workers KV alerts misled initial triage toward DDoS.
- **Content**: Schematic 5-min oscillation curve (explicitly illustrative — exact 5xx req/s scale unpublished): feature file regenerated every 5 min on a gradually updating ClickHouse cluster, producing alternating good (~60 features) and bad (>200 features) global pushes until all nodes updated and failures stabilized. Three misleading signals vs verified truth: (1) Signal: Periodic fail/recover 5xx spikes looked like adaptive Aisuru hyper-scale DDoS (7.3–15 Tbps recent wave) -> Truth: 5-minute ClickHouse query hitting updated vs un-updated shards. (2) Signal: External Cloudflare status page went down simultaneously -> Truth: Status page has zero Cloudflare infra dependency; outage was pure coincidence. (3) Signal: First prominent alerts showed Workers KV traffic/error surges -> Truth: KV front-end gateway depended on FL2 proxy; KV traffic/rate limits could not fix upstream Bot Mgmt panic.
- **Native-ready**: p05-oscillation-chart=yes
- **Motion suggestion**: Interactive `trigger_shape` click-to-reveal on all 3 responder-signal cards uncovering their verified forensic truth overlays.

#### Slide 06 - Explicit `r0` Grants Exposed an Unfiltered `system.columns` Metadata Query

- **Audience move**: Trace the exact database-layer mechanism that silently doubled the Bot Management feature file without any SQL code change.
- **Relationships**: order (ClickHouse r0 explicit grant -> system.columns returns default + r0 -> duplicate rows -> >200 feature file); contrast (Before 11:05 default-only metadata vs After 11:05 default + r0 duplicated metadata)
- **Rhythm**: dense
- **Composition**: Left 46% dark-charcoal `#18222D` forensic SQL code block showing the exact verbatim `system.columns` query with a crimson annotation bracket pinpointing the missing `AND database = 'default'` filter; right 50% crisp architectural schematic using solid-massing Office preset arrows (`rightArrow`, `downArrow`) contrasting **Before 11:05 UTC** (`default` distributed table metadata only -> `~60` unique features -> valid file) directly above **After 11:05 UTC** (`default` + explicit `r0` shard metadata -> duplicate column entries -> `>200` features -> oversized payload).
- **Title**: Explicit `r0` Grants Exposed an Unfiltered `system.columns` Metadata Query
- **Core message**: A security-motivated ClickHouse permission change at 11:05 UTC broke a hidden assumption in an unfiltered metadata query, doubling feature rows past 200.
- **Content**: Context: ClickHouse distributed tables live in `default` and query underlying shard tables in `r0`. At 11:05 UTC, Cloudflare began rolling out explicit `r0` grants so distributed subqueries run under initial user accounts (fine-grained limits & security) instead of a shared system account. Verbatim query: `SELECT name, type FROM system.columns WHERE table = 'http_requests_features' ORDER BY name;` — lacked a database filter. Previously `system.columns` returned only `default` metadata (~60 features). Once explicit `r0` access rolled out, the query returned duplicate columns from `r0`, more than doubling output rows past the 200-feature runtime ceiling.
- **Motion suggestion**: Morph anchor (`feature-file-payload`) handing off into P07; directional `path_right` flow from ClickHouse cluster through query into oversized payload block.

#### Slide 07 - Preallocated 200-Feature Cap Triggered Unhandled FL2 Panic and Legacy Score=0

- **Audience move**: Show how one oversized feature file produced two distinct failure modes across Cloudflare's migrating proxy engines and amplified CDN latency.
- **Relationships**: order (HTTP/TLS Edge -> Core Proxy ingesting >200-feature file -> split into FL2 Rust panic vs Legacy FL score=0 -> downstream 5xx/false-positives); contrast (FL2 fail-crash HTTP 5xx vs Legacy FL silent degradation bot_score=0)
- **Rhythm**: dense
- **Composition**: Full-width solid-massing engineering request-path schematic (`chevron` / `rightArrow` / `downArrow` presets): Left intake (`HTTP/TLS Edge` + `Feature File Payload >200 vs 200 Cap`) forks into two parallel horizontal architectural lanes — **Top Lane (New FL2 Rust Proxy, Crimson Accent)** showing the verbatim panic (`thread fl2_worker_thread panicked: called Result::unwrap() on an Err value`) -> HTTP 5xx + Observability CPU Latency Amplification; **Bottom Lane (Legacy FL Proxy, Warm Amber Accent)** showing zero 5xx but `bot_score = 0` -> false-positive blocks on bot-score rules (unaffected if unused); bottom quantitative memory-cap gauge bar (`~60 Normal` | `200 Prealloc Cap` | `>200 Oversized File`).
- **Title**: Preallocated 200-Feature Cap Triggered Unhandled FL2 Panic and Legacy Score=0
- **Core message**: Hard-coded 200-feature memory preallocation triggered an unhandled Rust unwrap() panic in FL2 (HTTP 5xx + latency spike) and bot_score=0 false positives in legacy FL.
- **Content**: Request path: Browser/API -> HTTP/TLS termination -> Core Proxy (FL / FL2) -> Pingora (cache/origin). Bot Management preallocates memory for max 200 ML features (normal usage ~60). When >200 features propagated globally: (1) FL2 (new Rust proxy): exceeded cap and panicked via unhandled error: `thread fl2_worker_thread panicked: called Result::unwrap() on an Err value` -> HTTP 5xx on Bot-Mgmt-dependent traffic, KV, and Access; debugging/observability auto-enrichment of uncaught errors burned heavy CPU, spiking CDN latency. (2) Legacy FL proxy: did not throw 5xx, but failed to compute scores -> all traffic got bot_score=0 -> mass false positives for customers with bot-score block rules.
- **Motion suggestion**: Morph arrival from P06 (`feature-file-payload`); directional `path_right` packet propagation along FL2 & FL lanes; `after_effect: dim` dimming Legacy FL lane while spotlighting the FL2 panic trace.

### Part 3: Response Breakdown & 2019–2025 Systemic Comparison

#### Slide 08 - Diagnosis (90m) and Long-Tail Restarts (156m) Dominated the 338-Minute Outage

- **Audience move**: Quantify exactly how the 338 outage minutes were spent and distinguish mitigations that helped from early attempts that did not.
- **Relationships**: order (Six chronological response intervals summing to 338 min); contrast (182m core traffic outage vs 156m long-tail downstream recovery)
- **Rhythm**: dense
- **Composition**: Top slim cumulative duration bar (`182 min Core Impact 53.8%` in crimson vs `156 min Long-Tail Recovery 46.2%` in warm-amber/slate); center calibrated native column chart (`p08-phase-chart`) comparing all 6 exact intervals (`7m` Detect/Call · `90m` DDoS/KV Triage · `32m` Isolate Trigger · `47m` Halt & Test LKG · `6m` Global Rollout · `156m` Restarts & Login Backlog = `338m`); bottom 3-step horizontal **Response Decision Log** separating early low-effect actions (`11:32` KV traffic/account limits), partial relief (`13:05` KV/Access proxy bypass), and decisive resolution (`14:24–14:30` halt + LKG + restart, plus `15:30` control-plane scaling).
- **Title**: Diagnosis (90m) and Long-Tail Restarts (156m) Dominated the 338-Minute Outage
- **Core message**: Only 6 minutes were needed for global rollback once verified; 90 minutes went to false-signal triage and 156 minutes to restarting stuck downstream services and login backlogs.
- **Content**: Exact 338-min breakdown from 11:28 UTC impact start to 17:06 UTC full recovery: (1) 11:28–11:35 = 7m (auto alert 11:31, triage 11:32, incident call 11:35); (2) 11:35–13:05 = 90m (false DDoS hypothesis + KV traffic manipulation / account limiting attempts); (3) 13:05–13:37 = 32m (post KV/Access bypass isolation to Bot Mgmt file); (4) 13:37–14:24 = 47m (parallel repair workstreams, halting auto-generation, validating known-good file); (5) 14:24–14:30 = 6m (global known-good file push + forced core proxy restart -> core traffic restored); (6) 14:30–17:06 = 156m (restarting stuck downstream services + 14:40–15:30 dashboard login retry storm cleared by scaling control-plane concurrency). Note: narrative first spike was 11:20 UTC (+8m earlier, 346m total).
- **Native-ready**: p08-phase-chart=yes
- **Motion suggestion**: Chart column reveal + sequential decision-log progression with `after_effect: dim`.

#### Slide 09 - Six Years Apart, Same Structural Class: Global Config Push Without Guardrails

- **Audience move**: Step back from single-incident details to see the deeper systemic architecture condition persisting between July 2019 and November 2025.
- **Relationships**: contrast (Jul 2, 2019 WAF regex outage vs Nov 18, 2025 ClickHouse Bot Mgmt outage across trigger, propagation, runtime crash, and recovery); membership (Four shared systemic failure conditions)
- **Rhythm**: breathing
- **Composition**: High-impact full dark-charcoal (`#18222D`) Swiss architectural pivot spread breaking the white-paper cadence: two stark parallel dossier columns separated by a hairline vertical spine — Left: **JULY 2, 2019** (`27 min` core / `70 min` full, WAF XSS regex `.*(?:.*=.*)` pushed via Quicksilver p99 `2.29s` across `180+` cities -> Lua PCRE `~100%` CPU -> HTTP `502` & `80%` traffic drop); Right: **NOVEMBER 18, 2025** (`182 min` core / `338 min` full, ClickHouse `r0` grant -> unfiltered query -> `>200` features pushed every `5 min` -> Rust FL2 `unwrap()` panic -> HTTP `5xx`); bottom full-width crimson-accented band listing the **4 Shared Systemic Conditions**.
- **Title**: Six Years Apart, Same Structural Class: Global Config Push Without Guardrails
- **Core message**: Both Cloudflare's 2019 and 2025 global outages stemmed from fast-path internal configuration pushing unvalidated payloads directly to edge proxies worldwide.
- **Content**: Jul 2, 2019 (John Graham-Cumming postmortem): 13:42 UTC WAF Managed Rules XSS regex `.*(?:.*=.*)` deployed globally in "simulate" mode via Quicksilver KV (p99 2.29s, 180+ cities, bypassing DOG/PIG/Canary staged rollout); catastrophic PCRE backtracking hit ~100% CPU (CPU guard had been refactored out weeks prior) -> 502 errors & 80% traffic loss; Global WAF Terminate at 14:07 restored traffic by 14:09 (27m); full WAF re-enabled 14:52 (70m). Nov 18, 2025: 11:05 ClickHouse r0 grant -> unfiltered query -> >200 Bot Mgmt features pushed every 5m globally -> Rust FL2 panic -> 182m core / 338m full. Four recurring systemic conditions: (1) Global fast-path config bypasses staged DOG/PIG/Canary rollout; (2) Internal config lacks untrusted-input bounds/complexity validation; (3) Circular self-dependency impairs control plane / Access during edge outage; (4) Missing or friction-heavy out-of-band global kill switches.
- **Motion suggestion**: Morph anchor (`compare-2019-2025-bar`) flowing cleanly into P10 quantitative comparison header.

#### Slide 10 - 2025 Core Restoration Took 6.7× Longer Due to Diagnostic Ambiguity and No Kill Switch

- **Audience move**: Prove with side-by-side milestone timings why 2025 lasted 6.7× longer in core outage than 2019 despite identical 3-minute automated detection.
- **Relationships**: contrast (Jul 2, 2019 vs Nov 18, 2025 elapsed minutes across 4 identical response milestones)
- **Rhythm**: dense
- **Composition**: Left 60% calibrated native grouped horizontal/bar chart (`p10-comparison-chart`) comparing **Jul 2, 2019** (deep slate `#4A5568`) vs **Nov 18, 2025** (brick crimson `#B92B27`) across 4 verified milestones measured from impact start (`First Automated Alert`: 3m vs 3m; `Root Cause Isolated`: 18m vs 129m [7.2×]; `Core Traffic Restored`: 27m vs 182m [6.7×]; `Full System Restored`: 70m vs 338m [4.8×]); right 36% structured architectural delta panel explaining the 3 exact levers behind the gap (Kill Switch availability, Signal Clarity, and Long-Tail Restart blast radius).
- **Title**: 2025 Core Restoration Took 6.7× Longer Due to Diagnostic Ambiguity and No Kill Switch
- **Core message**: Detection speed stayed constant at 3 minutes, but 5-minute oscillation, absent Bot Management kill switch, and downstream restarts drove a 6.7× longer core outage.
- **Content**: Verified response comparison from impact start (2019 from 13:42 UTC; 2025 from 11:28 UTC table start, noting 11:20 narrative onset adds +8m): (1) First Automated Alert: 3m (13:45 PagerDuty synthetic WAF) vs 3m (11:31 automated test). (2) Root Cause Isolated: 18m (14:00 live CPU + strace) vs 129m (13:37 Bot Mgmt trigger confirmed — 7.2× slower due to 5-min oscillation & false DDoS/status-page noise). (3) Core Traffic Restored: 27m (14:09 via 14:07 Global WAF Terminate, despite 5m Access auth bypass delay) vs 182m (14:30 via pipeline halt + LKG file + proxy restart — 6.7× slower without a global Bot Mgmt kill switch). (4) Full Restoration: 70m (14:52 WAF re-enabled after canary checks) vs 338m (17:06 after 156m downstream restarts & login backlog — 4.8× slower).
- **Native-ready**: p10-comparison-chart=yes
- **Motion suggestion**: Morph arrival from P09 (`compare-2019-2025-bar`); chart reveal + staggered delta multiplier badges (`1.0×`, `7.2×`, `6.7×`, `4.8×`).

### Part 4: Corrective Actions Audit & SRE Takeaways

#### Slide 11 - Published Follow-Up Actions Require Owners, Dates, and Verification Gates

- **Audience move**: Inspect Cloudflare's four published Nov 18, 2025 follow-up commitments through an audit lens that exposes missing accountability fields without fabricating them.
- **Relationships**: membership (Four published corrective actions mapped to their systemic root factors and explicit NO DATA governance audit columns)
- **Rhythm**: dense
- **Composition**: Full-width semantic native table (`p11-actions-table`) with 4 action rows × 5 columns (`Published Nov 18, 2025 Action`, `Factor Addressed`, `Owner`, `Target Date`, `Verification Gate`), styling every unpublished governance cell with crisp monospaced **`NO DATA`** badges in restrained warm-amber tint (`#FEF3C7` / `#92400E`); bottom **2019 vs 2025 Governance Benchmark Strip** contrasting the day-of 2025 postmortem (4 directional items, 0 owners/ETAs) with the 10-day 2019 retrospective (7 concrete actions, 2 already completed — CPU guard restored & 3,868 WAF rules audited — plus dated Jul 19 profiling & Jul 31 RE2/Rust regex ETAs).
- **Title**: Published Follow-Up Actions Require Owners, Dates, and Verification Gates
- **Core message**: All four published Nov 18, 2025 follow-up actions target real contributing factors, but day-of publication leaves Owner, Target Date, and Verification Gate as NO DATA.
- **Content**: Four published Nov 18, 2025 remediation items (source: Cloudflare Blog, Nov 18, 2025): (1) Harden ingestion of Cloudflare-generated config files like user-generated input -> Addresses unfiltered ClickHouse metadata & >200 feature row spike -> Owner: NO DATA | Due: NO DATA | Verification: NO DATA. (2) Enable more global kill switches for features -> Addresses lack of rapid Bot Mgmt terminate switch during 182m core outage -> Owner: NO DATA | Due: NO DATA | Verification: NO DATA. (3) Eliminate ability for core dumps or error reports to overwhelm system resources -> Addresses observability/debugging CPU load driving CDN latency -> Owner: NO DATA | Due: NO DATA | Verification: NO DATA. (4) Review failure modes for error conditions across all core proxy modules -> Addresses unhandled FL2 Result::unwrap() panic & FL silent score=0 -> Owner: NO DATA | Due: NO DATA | Verification: NO DATA. Benchmark note: Jul 12, 2019 postmortem (published 10 days post-incident) included completion status (CPU guard Done; 3,868 WAF rules inspected) and concrete ETAs (Jul 19 test profiling; Jul 31 RE2/Rust regex switch).
- **Native-ready**: p11-actions-table=yes

#### Slide 12 - Protect What Worked, Close Systemic Loops, and Audit Against Primary Records

- **Audience move**: Close the postmortem constructively by preserving effective controls, distilling three enforceable SRE invariants, and handing over clickable primary-source links.
- **Relationships**: contrast (Controls that limited damage vs systemic invariants still required); membership (Two primary official source records with provenance rules)
- **Rhythm**: anchor
- **Composition**: Two-zone architectural closing spread: Upper white paper split cleanly by a hairline rule into **Left — What Went Well (Preserve)** (4 verified controls that limited blast radius, marked with crisp slate `check`/`shield-check` icons — zero green!) and **Right — Three Non-Negotiable SRE Invariants** (numbered `01 / 02 / 03` architectural rules with crimson index bars); Lower full-width dark-charcoal `#18222D` **Primary Source Verification Band** featuring two live clickable hyperlinks to both official Cloudflare blog posts, plus explicit UTC & `NO DATA` audit provenance footer.
- **Title**: Protect What Worked, Close Systemic Loops, and Audit Against Primary Records
- **Core message**: Preserve fast detection, proxy bypasses, and fail-safe auth while institutionalizing config validation, kill switches, and non-panicking proxy modules.
- **Content**: What Went Well (Preserve): (1) Automated synthetic detection fired in 3 minutes in both 2019 and 2025; (2) Workers KV & Access proxy bypass at 13:05 cut blast radius and ended Dashboard dip #1; (3) Existing Access sessions stayed intact, failed logins failed closed safely, and valid logins were logged accurately; (4) Control-plane concurrency scaling cleared the 14:40–15:30 login retry storm within 50 minutes. Three SRE Invariants: (01) Validate internal config pipelines as strictly as untrusted external input (explicit schema filters + hard size/count bounds before publish); (02) Gate every global config push behind progressive DOG/PIG/Canary rollout + out-of-band kill switches drilled off-edge; (03) Ban unhandled panics (`unwrap()`) on config reload in core proxy paths — retain last-known-good state on parse/limit failure. Primary Sources (clickable): Cloudflare Blog — "Cloudflare outage on November 18, 2025" (https://blog.cloudflare.com/18-november-2025-outage/) and "Details of the Cloudflare outage on July 2, 2019" (https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/). Provenance: All timestamps UTC; NO DATA reflects unpublished day-of postmortem fields; P05 oscillation curve is explicitly schematic.
- **Hyperlinks**: Cloudflare Nov 18, 2025 Outage Postmortem -> https://blog.cloudflare.com/18-november-2025-outage/; Cloudflare Jul 2, 2019 Outage Postmortem -> https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/

## X. Speaker Notes Plan (Reference)

- Deliver all 12 slides in calm, factual, blameless `briefing` register (even tone, no sensationalism, no attribution of fault to individuals).
- Open each slide with the key factual takeaway, read out the exact UTC timestamps and durations consistently, highlight what responders knew at each moment rather than judging with hindsight, and connect transitions across the four acts (Summary/Timeline -> Diagnostic Friction/Root Cause -> 338m Response/2019–2025 Systemic Pattern -> Governance Audit/Invariants).
- Explicitly call out the `[SCHEMATIC]` disclaimer on P05 and the `NO DATA` audit gaps on P11 during presentation.

## Forbidden

- No AI-generated images or web raster images (user)
- No green or teal status colors mixed alongside red and slate; express healthy, baseline, or recovered states through deep slate, neutral gray, and explicit text labels (user)
- No fabricated owners, target dates, or verification gates for unpublished Nov 18, 2025 remediation items; mark missing governance fields explicitly as NO DATA (user)
- No unlabeled schematic curves; any illustrative 5-minute oscillation chart must be explicitly tagged schematic/illustrative (user)
