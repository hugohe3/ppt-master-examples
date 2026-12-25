<!-- ppt-master-schema: design-spec/v1 -->
# Cloudflare 18 Nov 2025 Blameless Postmortem - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | 44_opt_cloudflare_postmortem_20261225 |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | 12 |
| Primary Language | en-US |
| Target Audience | Infrastructure, SRE, and engineering leadership |
| Communication Intent | Blameless technical postmortem dossier establishing root cause, systemic risk, and verification gaps |
| Desired Audience Outcome | Understand the ClickHouse-to-FL2 failure chain, systemic 2019→2025 propagation risk, and concrete engineering guardrails |
| Core Message / Ask / Action | Validate self-generated config like untrusted input, eliminate panicking runtime caps, and ship kill switches before global config push |
| Reading Mode | unrestricted |
| Image Usage | none |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | Full 18 Nov 2025 outage chain (all 9 UTC timestamps 11:05→17:06, 6 affected surfaces + latency spike, FL2 `Result::unwrap()` vs FL1 `bot_score = 0` asymmetry, 5-min ClickHouse shard oscillation labeled Scenario/Schematic Data + 3 false-attack anomalies, verbatim SQL & Rust panic, 4-layer Swiss-Cheese model, 2019 vs 2025 comparison, 3 protective controls + 4 remediation commitments with 12/12 `NO DATA`, 5 open audit questions + 3 engineering imperatives); preserve all `NO DATA`/`UNCONFIRMED` markers, published timestamp discrepancies (11:20 vs 11:28; 13:04/13:05/13:10), and 3 clickable official HTTPS links; include 4 native charts and 2 native tables |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style

- **Visual style**: swiss-minimal

## Forbidden

- No images or AI-generated imagery (user)
- No F0xx internal identifier codes anywhere on slides or notes (user)
- No fabricated quantitative metrics; preserve NO DATA and UNCONFIRMED markers verbatim (user)
- No top-heavy hollow cards or excessive small boxed clutter; favor typographic hairlines and open grids with readable body and chart text (p50 >= 13.5 pt) (user)
