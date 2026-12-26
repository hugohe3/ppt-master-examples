<!-- ppt-master-schema: design-spec/v1 -->
# Why SQLite Is Everywhere - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | Why SQLite Is Everywhere |
| Canvas Format | PPT 16:9 (1280×720) |
| Outline Mode | unrestricted |
| Page Count | 12 |
| Primary Language | en-US |
| Target Audience | Systems engineers, software architects, and backend/edge developers |
| Communication Intent | Present an authoritative technical architecture talk and field reference on why SQLite is everywhere: its deployment scale, serverless in-process model, 8-layer engine, file format, WAL concurrency, 590x testing culture, public-domain governance, and official selection criteria |
| Desired Audience Outcome | Engineers accurately understand SQLite internals and apply the official 3-question checklist to decide between SQLite and client/server databases |
| Core Message / Ask / Action | SQLite is not a replacement for Oracle — it is a zero-configuration, single-file, 590x-tested replacement for fopen() built for local, edge, and moderate-traffic web workloads |
| Reading Mode | balanced |
| Image Usage | provided |
| AI Image Acquisition Path | none |
| Spec Refinement | disabled |
| Speaker Notes | enabled — user |
| Custom Animations | enabled — user |
| Narration Audio | disabled — default |
| Required Coverage | Cover all verified sqlite.org facts across 12 slides: deployment arithmetic (>4.0B smartphones, >1T active DBs, host roster, library rank), Client/Server vs. In-Process & single-file specs (<900 KiB, 281 TB, Library of Congress), 8-layer architecture & 3-verb execution flow, 4096 B page anatomy & 100-byte Page 1 header native chart, Rollback Journal vs. WAL native table + snapshot/auto-checkpoint interactive callout, 590x testing C-volume native chart + 4 harnesses native table + anomaly/release rigor, verbatim public-domain dedication & Hwaci warranty through 2050, interactive 3-question selection checklist + domain fit native table + documented web traffic native chart, and all 8 live clickable sqlite.org URLs |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| viewBox | `0 0 1280 720` |

## III. Visual Theme

### Theme Style
- **Mode**: custom
- **Mode References**: briefing, instructional
- **Mode Behavior**: Technical architecture briefing paired with progressive systems decomposition — each slide opens with a crisp engineering claim, unfolds internal mechanics visually, and retains standalone field-reference accuracy.
- **Visual style**: custom
- **Visual Style References**: blueprint, data-journalism
- **Visual Style Behavior**: Engineering field-reference aesthetic pairing deep SQLite blueprint navy bookends (Cover and Closing) with luminous crisp technical-paper inner spreads, hairline architectural grids, disciplined SQLite azure and WAL emerald teal functional accents, amber tradeoff highlights, generous breathing room, and elevated body/label legibility (>= 13.5 pt median) without redundant card-box stacking.

### Color Scheme
| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #F8FAFC | Luminous technical-paper inner canvas (deep blueprint navy #0B1B2E / #0F243D bookends on Cover and Closing) |
| Secondary background | #EDF2F7 | Subtle blueprint tint zones, diagram bays, and table surfaces |
| Primary | #0F2B46 | Authoritative SQLite navy ink, structural headers, and diagram chrome |
| Accent | #0073B7 | SQLite azure blue for active architecture flows, primary data series, and clickable links |
| Secondary accent | #0D9488 | WAL emerald teal for concurrency and positive verification (#D97706 amber reserved for tradeoffs and warnings) |
| Body text | #0F2B46 | Primary body copy and technical labels |
| Secondary text | #475569 | Annotations, axis captions, and source metadata |
| Divider | #CBD5E1 | Clean hairline architectural rules and gridlines |

## VIII. Image Resource List

| Filename | Content | Crop Policy | Acquire Via | Status |
| --- | --- | --- | --- | --- |
| cover_file_stack_fit.jpg | Deep-navy engineering blueprint isometric stack of 4096 B single-file database pages | adaptive | user | Existing |
| closing_file_stack_dim.jpg | Dimmed deep-navy blueprint file-stack backdrop for closing synthesis and official reference directory | adaptive | user | Existing |

## Forbidden
- No AI-generated images or newly fetched web images (user)
- No high-risk missing-glyph Unicode symbols such as ↗ ↘ ▸ ➔ (user)
