# 01_cover

Cloudflare's global outage on November 18, 2025 was not caused by a cyber attack or any malicious activity, as Matthew Prince stated directly in the official postmortem. Instead, a routine ClickHouse database permissions change doubled the size of the Bot Management feature file past a hardcoded two-hundred-feature memory preallocation limit in the new Rust core proxy. That single internal configuration defect disrupted global traffic for three hours and two minutes before core service returned, and five hours and thirty-eight minutes until every downstream system cleared. Let's walk through the official UTC chronology first to see where that time actually went.

---

# 02_verdict_and_milestones

The most striking metric of the incident is a fifty-eight-times gap between detection and diagnosis. Automated synthetic tests caught customer HTTP five-x-x errors in just three minutes at eleven thirty-one UTC, derived from the eleven twenty-eight official timeline onset after the eleven oh-five ClickHouse permissions rollout. Yet confirming Bot Management as the fault took two hours and fifty-three minutes, until fourteen twenty-four UTC, whereas halting automatic file generation and pushing a known-good file restored core proxies globally in just six minutes at fourteen thirty. Note that Cloudflare's opening prose cites eleven twenty as the start, so every elapsed duration in this review is explicitly anchored to the eleven twenty-eight official timeline table. Next, let's examine which product surfaces took the brunt of that outage.

---

# 03_product_impact

Six major Cloudflare product surfaces suffered documented degradation, split into four critical outages and two degraded services, without any published error counts or affected customer totals. Core CDN and Security served HTTP five-x-x error pages directly on traffic depending on Bot Management, Turnstile failed to load across customer sites and Cloudflare's own login flow, Workers KV returned heavily elevated five-x-x errors through the failing core proxy until the thirteen oh-five bypass, and Access suffered widespread login failures even though existing sessions remained intact and failed logins never reached target applications. Dashboard stayed mostly operational yet locked out most logins across two waves—one hundred minutes during the KV gateway outage and a fifty-minute post-restore login retry backlog cleared by scaling concurrency—while Email Security kept delivering mail cleanly despite temporary IP reputation loss and remediated Auto Move failures. Across the entire CDN, response latency also rose sharply because debugging and observability pipelines consumed heavy CPU enriching uncaught errors with extra debug payloads. To understand why these failures took such different shapes, we need to look inside the dual-proxy migration underway that morning.

---

# 04_dual_proxy_asymmetry

An unrelated migration from Cloudflare's legacy FL1 core proxy to its new Rust-based FL2 proxy split the exact same oversized Bot Management feature file into three starkly different failure cohorts. On FL2, exceeding the hardcoded two-hundred-feature preallocation cap returned an error straight into an unhandled Result unwrap panic, crashing worker threads before traffic ever reached Pingora cache or origin and cascading HTTP five-x-x failures across Core CDN, Workers KV, Access, and Turnstile. On FL1, customers using bot-score firewall rules saw zero five-x-x pages, but every request silently defaulted to a bot score of zero, triggering widespread false-positive blocks. Crucially, FL1 customers without bot-score rules experienced zero impact—and that observed asymmetry became the operational lifeline that let engineers bypass Workers KV and Access back to the prior proxy at thirteen oh-five UTC well before root cause was known. Still, responders spent over ninety minutes chasing an attack hypothesis because of an unusual five-minute signal pattern.

---

# 05_oscillation_and_false_attack

Gradual rollout of the ClickHouse permissions update across database shards created a five-minute oscillation wave that closely mimicked a live intermittent attack. To be completely transparent on data boundaries, the horizontal UTC timestamps on this chart are published facts, while the vertical zero-to-one-hundred envelope is strictly scenario and schematic data illustrating relative failure shape because Cloudflare disclosed no numerical five-x-x error rates. Every five minutes, Bot Management rebuilt its feature file: querying an un-updated shard returned roughly sixty normal rows and briefly healed global traffic, while querying an updated shard returned duplicated rows over two hundred items and spiked five-x-x failures until every node updated into a steady failing plateau around twelve thirty. Two unrelated factors reinforced the false attack theory—Cloudflare's independently hosted status page went offline simultaneously by pure coincidence, and recent record-scale Aisuru DDoS waves primed incident chat to suspect a continuation before questioning internal configuration. Let's look directly at the exact SQL query and Rust panic that drove this mechanism.

---

# 06_technical_root_cause

The entire five-stage failure chain comes down to an implicit database assumption meeting a non-recoverable runtime cap. At eleven oh-five UTC, Cloudflare granted explicit access to the underlying r0 shard database so distributed ClickHouse subqueries could run under initial user accounts with fine-grained limits. Because Bot Management's verbatim query against system dot columns filtered only by table name and omitted an explicit database equals default clause, updated shards returned duplicate metadata rows from both default and r0 schemas. That more than doubled the feature file from roughly sixty active features past the hardcoded two-hundred-feature preallocation limit, triggering the exact Rust panic string logged on FL2 worker threads—called Result unwrap on an Err value. Viewing these details through a blameless systems lens shows why no single line of code acted alone.

---

# 07_blameless_swiss_cheese

Using a blameless Swiss-cheese systems model, four independent conditions had to align simultaneously for a routine database access change to trigger a global outage. Two were observed code assumptions: the legacy metadata query implicitly assumed only default schema rows would return, and the two-hundred-feature memory cap lacked bounded rejection or fallback instead of panicking via unwrap. Two were operational gaps: Cloudflare's first remediation confirms internally generated config files were trusted rather than validated like user-supplied input, and feature files pushed globally every five minutes without staged point-of-presence rollouts or a per-feature kill switch. Every one of those four layers offered a chance to break the chain, and understanding how the incident unfolded minute by minute shows how costly that lack of a kill switch became.

---

# 08_timeline_and_phases

Breaking the full three-hundred-thirty-eight-minute timeline into its five phases reveals that over ninety-seven percent of the outage went to triage, isolation, and downstream recovery rather than detection or fix execution. Automated detection took just three minutes and deploying the known-good file with a forced core proxy restart took only six minutes—just nine minutes combined, or under three percent of the total window. By contrast, ninety-four minutes passed during misdirected Workers KV triage before the thirteen oh-five bypass, another seventy-nine minutes went to isolating Bot Management and halting automatic rollout at fourteen twenty-four, and a massive one-hundred-fifty-six-minute downstream restart tail followed until seventeen oh-six UTC, including scaling Dashboard login concurrency at fifteen thirty. Stepping back six years shows this propagation architecture has created the same global blast radius before.

---

# 09_comparison_2019_vs_2025

Comparing the November 2025 outage against Cloudflare's July 2, 2019 global WAF incident exposes an enduring systemic condition rather than an isolated bug. Six years apart, two unrelated triggers—a single regex rule among three thousand eight hundred sixty-eight WAF rules driving CPU near one hundred percent in 2019, versus a ClickHouse metadata query doubling a Bot Management file in 2025—created the exact same global blast radius because internally generated threat configurations push globally in seconds or minutes, bypassing staged DOG, PIG, and Canary rollout rings. While both incidents were detected in exactly three minutes, post-detection diagnosis stretched eleven and a half times longer in 2025, from fifteen minutes to one hundred seventy-three minutes, main recovery took six point seven times longer, and full restoration grew four point eight times longer to three hundred thirty-eight minutes—largely because 2019 had a Global Terminate kill switch whereas 2025 had no per-feature kill switch and required manual file queuing plus forced core proxy restarts. Yet not everything failed on November 18, and preserving what worked matters just as much.

---

# 10_protective_controls

Before turning to remediation commitments, a disciplined blameless review isolates three operational controls that genuinely held under stress and must not be regressed during hardening. First, automated synthetic monitoring caught global edge failures in three minutes, triggering manual triage at eleven thirty-two and an incident bridge by eleven thirty-five without delay. Second, an existing internal bypass path let engineers move Workers KV and Access back to the prior proxy version at thirteen oh-five UTC—delivering real customer relief seventy-nine minutes before root cause was confirmed. Third, the legacy FL1 proxy degraded without returning HTTP five-x-x error pages, completely sparing customers who did not evaluate bot-score rules. As Cloudflare hardens FL2 and retires legacy tiers, preserving independent detection, pre-diagnosis bypasses, and non-crashing degradation is essential.

---

# 11_remediation_governance

Cloudflare published four targeted corrective commitments mapped cleanly across prevention and mitigation, yet every single governance accountability field remains undisclosed in the public record. The four actions address each factor directly: hardening self-generated configuration ingestion like user-supplied input, enabling more global feature kill switches, preventing core dumps or error reports from overwhelming system resources, and reviewing failure modes across all core proxy modules. However, across all four rows and all three governance columns—named owner, target due date, and objective verification criteria—twelve out of twelve cells remain explicitly NO DATA. Retaining those gaps visibly keeps stated engineering intent distinct from auditable closure.

---

# 12_open_audit_and_imperatives

We close by pairing five open audit questions with three concrete engineering imperatives that any distributed systems team can apply immediately. On the audit ledger, two published timestamp discrepancies remain unresolved—eleven twenty versus eleven twenty-eight for impact onset, and thirteen oh-four, oh-five, and ten across narrative and table references for the KV bypass—while blast radius counts, financial cost, and all remediation governance fields remain NO DATA, and whether sibling core proxy modules share panicking unwrap limits remains unconfirmed. Against that evidence boundary, three non-negotiable engineering rules stand out: validate self-generated configuration with the same rigor as untrusted external input before edge ingestion, replace panicking runtime limits with bounded rejection or graceful fallback paths, and ship out-of-band kill switches before enabling rapid global configuration push. All three official Cloudflare reference links on the right panel are live and clickable for direct primary verification, including the independently offline status page documented as excluded from numerical citation.
