# 01_cover

This blameless engineering postmortem dossier reconstructs the November 18, 2025 Cloudflare global core-proxy outage and evaluates its systemic parallels with the July 2, 2019 global WAF outage six years earlier. Every timestamp in this review is stated in UTC and grounded strictly in Cloudflare's two official engineering blog postmortems by Matthew Prince and John Graham-Cumming. Our goal is to establish the verified sequence of events before examining technical causes, compare why 2025 core recovery took 182 minutes versus 27 minutes in 2019, and audit published corrective commitments without fabricating missing governance fields.

---

# 02_incident_summary

On November 18, 2025, Cloudflare experienced its worst core-traffic outage since July 2019, with 182 minutes of core impact from 11:28 to 14:30 UTC and 338 minutes until full system restoration at 17:06 UTC. Note that the narrative prose cites initial 5xx spikes at 11:20 UTC, eight minutes before the official timeline table's 11:28 customer impact marker, which gives 190 minutes to core recovery and 346 minutes total. Crucially, the incident was not caused directly or indirectly by a cyber attack or DDoS, and the concurrent outage of Cloudflare's externally hosted status page was pure coincidence. Instead, an 11:05 UTC ClickHouse permissions change caused an unfiltered metadata query to generate more than 200 Bot Management features instead of the normal roughly 60, breaching a 200-feature preallocation limit and triggering an unhandled Rust panic in the new FL2 core proxy while leaving legacy FL proxies assigning a bot score of zero.

---

# 03_chronology_timeline

Anchoring our review to one authoritative UTC clock shows exactly where those 338 minutes went. After the 11:05 UTC ClickHouse explicit r0 grant deployed and 5xx spikes began between 11:20 and 11:28 UTC, Cloudflare's first automated synthetic test fired within just three minutes at 11:31 UTC, followed by manual triage at 11:32 and an incident call at 11:35. However, because oscillating error waves and external signals masked the internal trigger, teams spent 97 minutes reaching the 13:05 Workers KV and Access proxy bypass and 129 minutes confirming the Bot Management feature file at 13:37. Once automatic file generation was halted and a last-known-good file validated at 14:24, global rollout and proxy restarts restored core traffic in just six minutes at 14:30, while clearing the dashboard login backlog at 15:30 and restarting remaining stuck services completed full recovery at 17:06 UTC.

---

# 04_impact_surface_matrix

Looking across all six product surfaces documented in Cloudflare's postmortem makes clear how tightly downstream services coupled to the core FL2 proxy. Core CDN and security traffic saw HTTP 5xx errors on FL2 and bot-score-zero false positives on legacy FL, alongside significant latency spikes caused by debugging and observability systems automatically enriching uncaught errors and saturating edge CPU. Turnstile failed to load, Workers KV returned elevated 5xx errors through its core-proxy front-end gateway until bypassed at 13:04 to 13:05 UTC, and Cloudflare Access saw widespread new-authentication failures until 13:05 while safely preserving existing sessions and blocking unauthenticated traffic. The Cloudflare Dashboard itself remained mostly operational yet suffered two distinct login availability dips totaling 150 minutes, from 11:30 to 13:10 due to Turnstile and KV and from 14:40 to 15:30 when a post-recovery login retry storm required scaling control-plane concurrency; Email Security delivery stayed intact with only temporary IP reputation accuracy loss and remediated Auto Move failures.

---

# 05_oscillation_diagnostic_friction

In a blameless postmortem, it is essential to view live signals through what responders actually saw at the time rather than through hindsight. The chart on the left is explicitly schematic and illustrative because Cloudflare did not publish exact 5xx requests-per-second figures, yet it captures the unusual five-minute sawtooth wave that initially threw off diagnosis. Because the Bot Management feature file regenerates every five minutes on a ClickHouse cluster that was rolling out permission grants gradually, updated shards emitted bad files over 200 features while un-updated shards still emitted good files around 60 features until every node converged into sustained failure. Combined with the recent wave of record-breaking Aisuru DDoS attacks up to 15 terabits per second, a purely coincidental outage on Cloudflare's off-network status page, and early alerts surfacing on Workers KV gateways, responders reasonably chased an adaptive DDoS hypothesis and KV rate limits before isolating the internal Bot Management trigger.

---

# 06_root_cause_clickhouse_query

Tracing the technical mechanism starts inside ClickHouse, where distributed tables in the default database query underlying shard tables in database r0. Prior to 11:05 UTC, distributed subqueries ran through a shared system account, so metadata queries against system.columns only exposed tables in default and returned roughly 60 unique feature rows. At 11:05 UTC, Cloudflare deployed a security and reliability improvement granting explicit user access to r0 so subqueries could run under initial user accounts with fine-grained query limits. Unfortunately, the Bot Management generator ran a query filtering only on table equals http_requests_features without specifying database equals default, so explicit r0 grants immediately exposed duplicate underlying shard columns and more than doubled the feature file past 200 rows every five minutes.

---

# 07_root_cause_fl2_panic

When that oversized file propagated across the edge pipeline from HTTP and TLS termination into the core proxy before Pingora, it exposed two divergent failure modes across Cloudflare's ongoing migration from legacy FL to Rust-based FL2. For performance optimization, Bot Management preallocates memory for a hard maximum of 200 features compared to about 60 used normally. On the new FL2 Rust proxy, exceeding that 200-feature bound hit an unhandled Result::unwrap call on an Err value, panicking worker threads into global HTTP 5xx errors while automatic observability enrichment burned heavy edge CPU and amplified CDN latency. On the legacy FL proxy, traffic did not throw 5xx errors, but failed score computation defaulted every request to bot_score equals zero, creating widespread false-positive blocks for customers enforcing bot-score rules while leaving non-bot-score traffic unaffected.

---

# 08_response_phase_breakdown

Breaking the 338-minute outage from 11:28 to 17:06 UTC into its six exact chronological intervals reveals where recovery time actually concentrated. Core traffic outage consumed 182 minutes, or 53.8 percent of total duration, while long-tail downstream recovery consumed 156 minutes, or 46.2 percent. Initial detection and escalation took only seven minutes, and final global rollback plus proxy restart took just six minutes between 14:24 and 14:30 once a known-good file was verified. The dominant bottlenecks were the 90-minute triage window under false DDoS and Workers KV hypotheses, 32 minutes post-bypass to confirm Bot Management, 47 minutes halting automatic file generation and testing the rollback, and the 156-minute restart tail that included clearing the 14:40 to 15:30 login backlog.

---

# 09_systemic_pattern_2019_vs_2025

Stepping back six years reveals that November 18, 2025 was not an isolated one-off quirk but a recurrence of the same architectural failure class documented on July 2, 2019. In 2019, a single WAF Managed Rules XSS regular expression deployed in simulate mode at 13:42 UTC propagated worldwide in a 2.29-second p99 push via Quicksilver across more than 180 cities, exhausting roughly 100 percent of edge HTTP CPU via catastrophic Lua PCRE backtracking and dropping 80 percent of traffic with 502 errors for 27 minutes. In 2025, an internal ClickHouse permissions change propagated an unvalidated feature file globally every five minutes and panicked FL2 proxies for 182 minutes. Across both incidents, four systemic conditions repeated: fast-path global configuration bypassing progressive DOG, PIG, and Canary staging, internal payloads ingested without untrusted-input validation, circular self-dependency degrading Access and control planes during an edge outage, and friction-heavy or missing out-of-band global kill switches.

---

# 10_response_comparison_2019_2025

Comparing both incidents side by side from their official impact starts highlights why 2025 core recovery took 6.7 times longer than 2019 despite identical three-minute automated synthetic detection. In 2019, live CPU metrics and strace isolated the WAF in 18 minutes, whereas in 2025 five-minute shard oscillation and coincidental status-page failure stretched root-cause isolation to 129 minutes, 7.2 times slower. Even more decisively, 2019 had a prebuilt Global WAF Terminate switch that restored traffic in 27 minutes despite a five-minute delay bypassing Cloudflare Access, whereas 2025 lacked a rapid global kill switch for Bot Management and required halting the pipeline, injecting a known-good file, and restarting proxies over 182 minutes. Finally, full restoration took 70 minutes in 2019 versus 338 minutes in 2025 as downstream services and login backlogs required 156 minutes to stabilize.

---

# 11_corrective_actions_audit

Auditing Cloudflare's four published November 18, 2025 follow-up commitments against blameless postmortem standards shows strong technical alignment paired with an open governance gap. Each published action maps directly to a verified contributing factor: hardening internal config ingestion like user input, enabling more global feature kill switches, preventing core dumps and error reports from overwhelming system resources, and reviewing failure modes across all core proxy modules. However, because the blog post was published on incident day, it discloses no named owner, no target completion date, and no verification gate for any of the four items, which this dossier flags explicitly as NO DATA rather than inventing placeholders. By contrast, the July 12, 2019 retrospective published ten days after that outage reported seven concrete actions including two already completed fixes and specific July 19 and July 31 deadlines, underscoring why day-of statements must be followed by owned, verifiable closure tracking.

---

# 12_what_went_well_invariants_sources

Closing a blameless postmortem constructively requires protecting controls that genuinely limited harm while locking in non-negotiable engineering invariants. Four controls worked well and should be preserved: three-minute external synthetic detection across both 2019 and 2025, the 13:05 proxy bypass for Workers KV and Access that cut blast radius during triage, fail-safe Access authentication that kept existing sessions intact and blocked failed logins cleanly, and rapid concurrency scaling that cleared the login retry storm in 50 minutes. Going forward, three systemic invariants close the 2019-to-2025 loop: validate internal configuration pipelines as strictly as untrusted external input, gate global pushes behind progressive DOG, PIG, and Canary staging paired with drilled off-edge kill switches, and ban unhandled panics on config reload in core proxy paths. Both official Cloudflare postmortem URLs in the dark verification band below are clickable primary-source links for independent audit.
