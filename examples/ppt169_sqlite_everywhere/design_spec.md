<!-- ppt-master-schema: design-spec/v1 -->
# sqlite_everywhere_v2 - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | sqlite_everywhere_v2_ppt169_20261211 |
| Canvas Format | ppt169 — PPT 16:9, 1280×720 |
| Page Count | 12 |
| Primary Language | en |
| Target Audience | Software engineers at an internal technical sharing session; they write SQL and operate client/server databases, and may treat SQLite as a toy or test-only store |
| Communication Intent | Explain why SQLite is the most widely deployed database engine: start with the deployment evidence, teach the internal mechanism top-down (serverless in-process design, eight-layer architecture, compile path, storage/B-tree page format, rollback journal vs. WAL and WAL concurrency), present the trust foundations (590× testing culture and public-domain dedication), and close with sqlite.org's actionable decision checklist |
| Desired Audience Outcome | Engineers can explain SQLite's eight-layer stack, B-tree page layout, and rollback-journal vs. WAL trade-offs, and can apply sqlite.org's three-question checklist to choose accurately between SQLite and a client/server database |
| Core Message / Ask / Action | SQLite is everywhere because it competes with fopen(), not with Oracle: an in-process, zero-configuration, single-file engine verified by test code 590× larger than the library and dedicated to the public domain |
| Delivery Context | Presenter-led engineering tech talk (~20 minutes, projected); secondary: shared reference deck with clickable links to the official sqlite.org pages |
| Artifact Afterlife | Team engineering reference deck; every figure traces to official sqlite.org documentation linked directly on each sheet and on the closing reference directory |
| Reading Mode | balanced |
| Content Strategy | Balanced default: re-architect the eight official sqlite.org pages into one cohesive 12-slide engineering teaching arc while preserving every published number and statement verbatim in meaning and accuracy |
| Design Style | Custom "Drafting Sheet" — engineering blueprint schematic on deep navy paper (direction 0 of 3, selected) |
| AI Image Acquisition Path | not applicable (reuses the two prepared blueprint drawings supplied from the legacy showcase) |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction (full 12-slide English engineering speaker notes) |
| Custom Animations | enabled — explicit user instruction (full-spectrum native motion: ≥4 Morph pairs, directional wipes, emphasis, dim after-effects, and click-to-inspect shape triggers) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-11 |

Confirmation provenance: Both Stage 1 and Stage 2 confirmation gates were explicitly delegated to the agent for this Default Generate run (`free_design`, no template workspace root supplied). Stage 1 locked the communication contract, `ppt169` (`1280×720`), `en`, and `free_design`. Stage 2 evaluated three distinct directions — 0 "Drafting Sheet" (custom deep-navy blueprint schematic, `Trebuchet MS` + `Segoe UI` + `Consolas` with `Bahnschrift` as §IV Windows upgrade reference, contrast pairing, zero drop shadows), 1 "Engineering Datasheet" (light technical specification grid, `Arial` + `Consolas`, signal-red callouts), and 2 "Systems Terminal" (near-black telemetry grid, `Consolas`-led headings, phosphor accents) — and selected direction 0 to preserve the authentic Drafting Sheet blueprint heritage of `ppt169_sqlite_everywhere`. `design_spec_depth: brief`.

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 64 px left/right, 48 px top, 40 px bottom |
| Content Area | x 64–1216, y 48–680 |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional, pyramid
- **Mode Behavior**: Open with conclusion-level deployment evidence (why SQLite likely outnumbers all other engines combined), then teach the architecture and storage mechanisms top-down in ordered annotated steps (one layer group or mechanism per sheet), establish engineering trust through verified testing metrics and public-domain governance, and close with an executable selection checklist. Assertion titles state what each sheet proves or teaches.
- **Visual style**: custom
- **Visual Style References**: blueprint
- **Visual Style Behavior**: Every slide is a sheet in one engineering drawing set on deep navy drafting paper (`#0B1F3A`) with a faint drafting grid (`#16305A`) and hairline outer border (`#2D4C74`); technical structure is rendered in single-weight pale-cyan linework (`#8CC4EE`, 1.25–2 px, crisp square or 2 px corners) with native Office preset cylinders, chevrons, arrows, decision diamonds, and brackets; one amber focal accent (`#FFB547`) highlights the active layer, commit point, or hero figure per sheet; teal (`#5ED3C4`) distinguishes the WAL / "works well" lane and coral red (`#FF7A6B`) marks client/server exits or trade-off constraints; a lower-right drawing-sheet title block (`SHEET 01`..`SHEET 10` plus clickable `sqlite.org` source reference) anchors every content page. Zero drop shadows — depth comes solely from layered line weights, subtle `#11294B` panel lift, and isometric schematic precision.
- **Theme**: SQLite as an engineered mechanism laid open on the drafting table — one cross-platform file, one in-process library, one transparent stack of layers; recurring eight-layer architecture rail and WAL timeline provide cross-sheet Morph continuity, while the lower-right drawing-sheet title block unifies the set
- **Tone**: precise, calm, quietly authoritative; technical depth without marketing hype

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0B1F3A | Deep navy blueprint drafting paper field on every sheet |
| Secondary background | #11294B | Panel lift, title block, table headers, active schematic nodes |
| Primary | #8CC4EE | Crisp pale-cyan single-weight technical linework, connectors, frames, icons |
| Accent | #FFB547 | Single amber spot accent per sheet: active layer, key path, commit event, hero figure |
| Secondary accent | #5ED3C4 | Secondary semantic lane: WAL mode, "works well" checks, test code mass |
| Body text | #EAF2FB | High-contrast white titles, body prose, and primary labels |
| Secondary text | #9FB6CF | Slate captions, dimension annotations, and metadata |
| Divider | #2D4C74 | Hairline borders, table rules, and outer drafting frame |
| Grid | #16305A | Faint background drafting grid lattice |
| Negative | #FF7A6B | Client/server exit branches, trade-off warnings, and failure markers |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | DIN-like condensed engineering sans | Trebuchet MS | — | sans-serif |
| Body | Neutral humanist sans | Segoe UI | — | sans-serif |
| Code | Technical monospace for C files, APIs, SQL, opcodes, sheet codes | Consolas | — | monospace |

- **Typography upgrade (Reference)**: Bahnschrift (Windows 10/11 DIN-like engineering face, retained as post-export target-installed upgrade reference while exporting PPT-safe `Trebuchet MS`)
- **Title stack**: Trebuchet MS, sans-serif
- **Body stack**: Segoe UI, sans-serif
- **Code stack**: Consolas, monospace
- **Display stack**: Trebuchet MS, sans-serif
- **Hero stack**: Trebuchet MS, sans-serif
- **Role rationale**: `code` carries all C filenames, API symbols, pragmas, byte offsets, and `SHEET NN` codes; `display` and `hero` keep oversized numerical callouts in `Trebuchet MS` for condensed technical drafting authority across all PowerPoint hosts.

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Body | 22 |
| Title | 40 |
| Subtitle | 28 |
| Lead | 26 |
| Annotation | 16 |
| Footnote | 13 |
| Code | 17 |
| Kicker | 15 |
| Cover Title | 76 |
| Hero | 112 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: sheet kicker → assertion title → dominant engineering schematic / native data view → technical annotations and interactive inspection layers → lower-right drawing-sheet title block with clickable source link
- **Composition tendency**: the schematic or quantitative data view organizes the sheet; side-by-side lanes compare opposing mechanisms; narrow left architecture rail links the stack sheets via Morph; comparisons and inventories use crisp blueprint hairline semantic tables instead of heavy boxes
- **Cross-page continuity**: `SQLite library` (`P03`) expands into the eight-layer architecture stack (`P04`), which docks into the left reference rail (`P05` compile highlight → `P06` storage highlight); the WAL file and unaltered DB cylinder (`P07`) expand into the WAL frame timeline and checkpoint destination (`P08`); lower-right drawing-sheet title block recurs on `P02`–`P11`
- **Spacing posture**: variable by page rhythm — open anchor cover/closing, focused diagram and data-dense engineering sheets, one spacious breathing sheet (`P10`)
- **Spacing anchors**: page margin 64 px · block gap 24 px · column gutter 32 px · corner radius 2 px · body leading 1.4

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 1.5
- **Brand-logo library**: simple-icons (real platforms, browsers, apps, languages, and SQLite itself cited on sqlite.org/mostdeployed.html)

| Icon Path | Suitable Scenarios |
| --- | --- |
| icons/tabler-outline/database.svg | |
| icons/tabler-outline/file.svg | |
| icons/tabler-outline/server.svg | |
| icons/tabler-outline/device-mobile.svg | |
| icons/tabler-outline/device-desktop.svg | |
| icons/tabler-outline/device-tv.svg | |
| icons/tabler-outline/car.svg | |
| icons/tabler-outline/browser.svg | |
| icons/tabler-outline/code.svg | |
| icons/tabler-outline/binary.svg | |
| icons/tabler-outline/stack-2.svg | |
| icons/tabler-outline/lock.svg | |
| icons/tabler-outline/shield-check.svg | |
| icons/tabler-outline/bug.svg | |
| icons/tabler-outline/test-pipe.svg | |
| icons/tabler-outline/license.svg | |
| icons/tabler-outline/network.svg | |
| icons/tabler-outline/users.svg | |
| icons/tabler-outline/bolt.svg | |
| icons/tabler-outline/refresh.svg | |
| icons/tabler-outline/file-zip.svg | |
| icons/tabler-outline/circle-check.svg | |
| icons/tabler-outline/circle-x.svg | |
| icons/tabler-outline/alert-triangle.svg | |
| icons/tabler-outline/settings-off.svg | |
| icons/tabler-outline/certificate.svg | |
| icons/tabler-outline/cpu.svg | |
| icons/tabler-outline/world.svg | |
| icons/tabler-outline/terminal-2.svg | |
| icons/tabler-outline/feather.svg | |
| icons/tabler-outline/external-link.svg | |
| icons/tabler-outline/click.svg | |
| icons/simple-icons/sqlite.svg | |
| icons/simple-icons/android.svg | |
| icons/simple-icons/apple.svg | |
| icons/simple-icons/windows.svg | |
| icons/simple-icons/firefoxbrowser.svg | |
| icons/simple-icons/googlechrome.svg | |
| icons/simple-icons/safari.svg | |
| icons/simple-icons/skype.svg | |
| icons/simple-icons/itunes.svg | |
| icons/simple-icons/dropbox.svg | |
| icons/simple-icons/python.svg | |
| icons/simple-icons/php.svg | |
| icons/simple-icons/quickbooks.svg | |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P06 | chart | horizontal_bar_chart | Plot the exact byte allocation of the 100-byte database file header on Page 1 from sqlite.org/fileformat2.html |
| P07 | table | comparison_matrix | Compare rollback journal and write-ahead log across write target, commit trigger, concurrency, and disk files |
| P09 | table | metric_table | Compare the four independent test harnesses by scale, test cases, and engineering guarantee |
| P11 | table | comparison_matrix | Map workload domains to SQLite fit versus client/server RDBMS fit |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_file_stack_fit.jpg | 1600×893 | 16:9 | Cover hero blueprint visual: exploded isometric single database file fanned into fixed-size pages | Illustration | Full-bleed drafting field (`#P2`): exploded isometric file stack in right two-thirds, quiet navy paper on left third for native title lockup, empty right-edge callout tags annotated with native monospace labels | adaptive | user | Existing | Reused verbatim from legacy showcase `ppt169_sqlite_everywhere/images/cover_file_stack_fit.jpg` | none | hero_page |
| closing_file_stack_dim.jpg | 1600×893 | 16:9 | Closing receded blueprint field behind final takeaway and documentation reference directory | Illustration | Full-bleed receded drafting field under directional dark scrim; takeaway, reason plates, and clickable sqlite.org links sit cleanly as native layers | adaptive | user | Existing | Reused verbatim from legacy showcase `ppt169_sqlite_everywhere/images/closing_file_stack_dim.jpg` | none | local |

## IX. Content Outline

### Part 1: Everywhere

#### Slide 01 - Cover

- **Audience move**: "SQLite is a toy DB for unit tests" → intrigued by sqlite.org's claim that it replaces `fopen()`, not Oracle
- **Relationships**: contrast — SQLite vs. `fopen()` vs. Oracle (competes with direct file I/O, not enterprise servers)
- **Cover impact**: hook = sqlite.org's defining framing "Not a replacement for Oracle — a replacement for fopen()"; composition Reference — full-bleed isometric exploded-file drawing on right, title block and kicker on quiet left drafting paper, native monospace callout labels registered into the four right-edge tags
- **Title**: Why SQLite Is Everywhere
- **Core message**: SQLite competes with fopen(), not Oracle — and that explains why it ships inside nearly every device on earth
- **Content**: kicker `SHEET 00 · ENGINEERING TECH TALK` with SQLite mark · title "Why SQLite Is Everywhere" · subtitle "Not a replacement for Oracle — a replacement for fopen()" · four blueprint callout tags (`PAGE 1`, `B-TREE`, `4096 B`, `ONE FILE`) · clickable source line citing `sqlite.org/about`
- **Images**: `cover_file_stack_fit.jpg` full-bleed drawing field
- **Hyperlinks**: `sqlite.org/about` → `https://www.sqlite.org/about.html`
- **Motion suggestion**: title, subtitle, and monospace callout tags settle in cleanly over the drafting sheet

#### Slide 02 - Most Deployed

- **Audience move**: skeptical of "most deployed" → sees the concrete ubiquitous host roster and the arithmetic behind over one trillion active databases
- **Relationships**: order/link — `>4.0 billion (4.0e9)` smartphones × `hundreds` of SQLite files each → `>1e12` (over one trillion) active databases; membership — named OS, browser, desktop, language, TV, and automotive hosts; contrast — SQLite vs. zlib for most deployed software library
- **Composition**: left arithmetic chain anchored by native equation symbols and hero `>1e12` numeral; right blueprint-framed brand-mark catalog ("IN EVERY..." and "ALSO IN...") plus zlib comparison callout; lower-right `SHEET 01` title block
- **Title**: SQLite likely outnumbers all other engines combined
- **Core message**: Shipped in every smartphone, major browser, Mac, and Windows 10/11 install, SQLite accounts for over one trillion active databases worldwide
- **Content**: arithmetic chain: `>4.0 billion` smartphones (`4.0e9`) × `hundreds` of SQLite files per phone = `>1e12` (over one trillion) active databases · In every: Android device · iPhone & iOS · Mac · Windows 10/11 · Firefox, Chrome, Safari · Skype · iTunes · Dropbox client · TurboTax & QuickBooks · Also in: PHP · Python · most TVs & set-top boxes · most automotive multimedia systems · countless millions more · zlib note: likely 2nd most deployed library after `zlib`, and because it is often statically linked multiple times per machine, it *might* be 1st · source `sqlite.org/mostdeployed`
- **Hyperlinks**: `sqlite.org/mostdeployed` → `https://www.sqlite.org/mostdeployed.html`
- **Motion suggestion**: arithmetic chain builds step by step with focal emphasis on `>1e12`, followed by host grids and zlib callout

#### Slide 03 - Serverless by Design

- **Audience move**: pictures every SQL database as a separate daemon → grasps SQLite as an in-process C library reading and writing one ordinary cross-platform disk file
- **Relationships**: contrast — client/server engine (application → network IPC → server process → managed data files) vs. SQLite (application with linked `sqlite3.c` library inside the same process → direct read/write to one disk file); membership — core properties of the single file
- **Composition**: left lane client/server stack with database cylinder; center lane SQLite in-process stack with separate root library group (Morph source into P04) and direct arrow to single-file document shape; right single-file specification column with blueprint bracket; lower-right `SHEET 02` title block
- **Title**: No server: the library is the database engine
- **Core message**: SQLite removes the server process and network hop — the application links `sqlite3.c` directly and opens one portable disk file
- **Content**: Client/server lane: application → SQL over network → server process → its data files (install, configure, administer) · SQLite lane: application hosting linked `SQLite library` (`sqlite3.c`, same process) → reads and writes directly → one ordinary disk file · Single-file specs: zero-configuration (nothing to install/administer) · holds all tables, indices, triggers, views · cross-platform 32/64-bit & big/little-endian · compact `< 900 KiB` library with all features · max database `281 TB` (`2^48` bytes), max row `1 GB` · US Library of Congress recommended storage format · source `sqlite.org/about`, `sqlite.org/whentouse`
- **Hyperlinks**: `sqlite.org/about` → `https://www.sqlite.org/about.html`; `sqlite.org/whentouse` → `https://www.sqlite.org/whentouse.html`
- **Motion suggestion**: client/server lane enters then dims to spotlight the in-process SQLite library and direct disk file; Morph candidate into P04 (`sqlite-library-box` expands into the eight-layer `stack-rail`)

### Part 2: How It Works

#### Slide 04 - The Layer Stack

- **Audience move**: treats SQLite as an opaque single file → holds a clear 8-layer architectural map grouped into Core, SQL Compiler, and Backend
- **Relationships**: order — 01 Interface → 02 Tokenizer → 03 Parser → 04 Code Generator → 05 Bytecode Engine (VDBE) → 06 B-tree → 07 Pager → 08 OS Interface (VFS); membership — Core (Interface, VDBE), SQL Compiler (Tokenizer, Parser, Code Generator), Backend (B-tree, Pager, VFS); link — `sqlite3_prepare_v2()` compiles, `sqlite3_step()` executes
- **Composition**: full-width eight-band layer stack on the left (`stack-rail`, Morph target from P03 and Morph source into P05), C source file column beside it, native right brackets/braces labeling the three architectural groups, and three concise execution summaries on the right; lower-right `SHEET 03` title block
- **Title**: SQLite compiles SQL to bytecode, then runs it on a VM
- **Core message**: Every SQL statement descends one clean stack: compile (Tokenizer → Parser → Code Generator), execute (VDBE), and store (B-tree → Pager → VFS)
- **Content**: 01 Interface (`main.c`, `legacy.c`, `vdbeapi.c`) · 02 Tokenizer (`tokenize.c`) · 03 Parser (`parse.y`, Lemon) · 04 Code Generator (`select.c`, `where*.c`, `expr.c`) · 05 Bytecode Engine / VDBE (`vdbe.c`) · 06 B-tree (`btree.c`) · 07 Pager (`pager.c`, `wal.c`, `pcache*.c`) · 08 OS Interface / VFS (`os_unix.c`, `os_win.c`) · group brackets: Core / SQL Compiler / Backend · right summaries: Compile (`sqlite3_prepare_v2()` → `sqlite3_stmt`), Execute (`sqlite3_step()` row by row), Store (B-trees → fixed-size pages via Pager → OS VFS) · source `sqlite.org/arch`
- **Hyperlinks**: `sqlite.org/arch` → `https://www.sqlite.org/arch.html`
- **Motion suggestion**: Morph from P03 (`sqlite-library-box` → `stack-rail`); Morph candidate into P05 (`stack-rail` shrinks into narrow left rail); source files, group braces, and summaries reveal sequentially

#### Slide 05 - Compile Path

- **Audience move**: knows the layer names → understands how SQL text becomes a `sqlite3_stmt` bytecode program and why SQLite inverts the classic YACC parser/tokenizer call direction
- **Relationships**: order — SQL text → Tokenizer → Parser (Lemon) → Code Generator / Query Planner → Bytecode Engine (VDBE); contrast — YACC/BISON (parser calls tokenizer) vs. SQLite (tokenizer calls parser: threadsafe and faster)
- **Composition**: narrow `stack-rail` on the left highlighting layers 02–04 in amber (Morph from P04, Morph into P06); top SQL input bar; four interlocking native directional stage carriers (`homePlate` + three `chevron`s) across the main field with C source annotations underneath; lower dimension brackets spanning `sqlite3_prepare_v2()` vs. `sqlite3_step()`; inversion callout at bottom left; lower-right `SHEET 04` title block
- **Title**: From SQL text to a bytecode program
- **Core message**: `sqlite3_prepare_v2()` compiles SQL through a hand-coded tokenizer, Lemon parser, and query planner into a `sqlite3_stmt` executed by `sqlite3_step()`
- **Content**: input SQL `SELECT name FROM users WHERE id = ?` · Stage 1 Tokenizer (`tokenize.c`): hand-coded; tokenizer calls the parser (threadsafe and faster than YACC/BISON) · Stage 2 Parser (`parse.y`, Lemon): reentrant, thread-safe, non-terminal destructors prevent leaks on syntax errors · Stage 3 Code Generator (`where*.c`, `select.c`): query planner chooses among hundreds, thousands, or millions of algorithms and emits bytecode · Stage 4 VDBE (`vdbe.c`): `sqlite3_stmt` holds one bytecode program; `sqlite3_step()` runs until done, a result row, a fatal error, or interrupt · API span brackets: `sqlite3_prepare_v2()` (compile) vs. `sqlite3_step()` (run) · source `sqlite.org/arch`
- **Hyperlinks**: `sqlite.org/arch` → `https://www.sqlite.org/arch.html`
- **Motion suggestion**: Morph from P04 (`stack-rail` docks left with layers 02–04 illuminated); Morph candidate into P06 (`stack-rail`); compile stages wipe left-to-right followed by API brackets and tokenizer-inversion highlight

#### Slide 06 - Storage Path and Page Anatomy

- **Audience move**: assumes the single `.db` file is opaque binary → can trace B-tree → Pager → VFS, read all six byte regions of a B-tree page, and inspect the exact 100-byte Page 1 header layout
- **Relationships**: order — B-tree → Pager → VFS, and the six sequential byte regions of a B-tree page (100 B DB header on Page 1 → 8/12 B page header → cell pointer array → unallocated space → cell content area → reserved region); parent — interior page holds `K` keys and `K+1` 32-bit child page pointers; contrast — table B-tree (64-bit signed rowid key, data in leaves) vs. index B-tree (arbitrary key, no data)
- **Composition**: narrow `stack-rail` on the left highlighting Backend layers 06–08 in amber (Morph from P05); top storage pipeline with native arrows and DB cylinder; middle six-region horizontal page-anatomy strip; bottom-left interior B-tree diagram plus key page-size facts; bottom-right native horizontal bar chart of the 100-byte Page 1 database header fields; lower-right `SHEET 05` title block
- **Title**: Down the stack: one file, many B-trees, fixed pages
- **Core message**: Every read and write happens in fixed-size pages (`4096 B` default, `512–65,536 B`) across table and index B-trees sharing one self-describing file
- **Content**: storage chain: B-tree asks for page N → Pager caches pages, provides atomic commit/locking → VFS performs OS I/O (`os_unix.c`, `os_win.c`) · 6-region page anatomy: 100 B DB header (Page 1 only), 8 B leaf / 12 B interior page header, cell pointer array (grows forward), unallocated space, cell content area (grows backward), reserved region (usually 0 B) · interior page: `K` keys + `K+1` child pointers · table B-tree (64-bit rowid, data in leaves) vs. index B-tree (arbitrary key, no data); `sqlite_schema` always rooted at Page 1; max `4.29e9` pages × `64 KiB` ≈ `281 TB` · 100-byte Database Header field sizes (bytes, exact from `fileformat2.html` §1.3): Magic string `"SQLite format 3\0"` (0–15) = `16`, Page/format/payload config (16–23) = `8`, Change counter/size/freelist (24–39) = `16`, Schema/cache/vacuum/encoding (40–59) = `20`, User ver/inc-vac/App ID (60–71) = `12`, Reserved for expansion (72–91) = `20`, Version-valid-for & SQLite ver (92–99) = `8` · source `sqlite.org/arch`, `sqlite.org/fileformat2`
- **Visualization**: `header-bytes-chart` (`chart/horizontal_bar_chart`): 100-byte Database File Header allocation in bytes across the 7 official offset ranges (sum = 100 B)
- **Native-ready**: `header-bytes-chart=yes`
- **Hyperlinks**: `sqlite.org/arch` → `https://www.sqlite.org/arch.html`; `sqlite.org/fileformat2` → `https://www.sqlite.org/fileformat2.html`
- **Motion suggestion**: Morph from P05 (`stack-rail` shifts amber spotlight to layers 06–08); storage chain and page anatomy wipe left-to-right, followed by interior B-tree diagram and 100-byte header chart

#### Slide 07 - Rollback Journal vs. WAL

- **Audience move**: knows "SQLite has WAL" vaguely → sees side-by-side how Rollback Journal copies old pages and overwrites in place while WAL leaves the DB untouched and appends new frames, plus the exact engineering trade-off table
- **Relationships**: contrast — Rollback Journal (default: copy original pages to journal → overwrite DB in place → COMMIT = delete journal; crash replays journal) vs. Write-Ahead Log (since 3.7.0, 2010-07-21: original DB preserved → append new pages to `-wal` → COMMIT = append commit record; readers keep reading unaltered DB); order within each mechanism
- **Composition**: top half side-by-side schematic lanes — left Rollback Journal lane (with native DB cylinder and journal copy flow), right WAL lane (with unaltered DB cylinder `wal-db` and `-wal` frame strip `wal-file`, both Morph endpoints into P08); bottom half full-width native semantic comparison matrix summarizing Write Target, COMMIT Event, Concurrency, and Disk Files & FS; lower-right `SHEET 06` title block
- **Title**: Two ways to commit atomically: rollback journal vs. WAL
- **Core message**: Rollback journal saves old pages and overwrites the DB file; WAL leaves the DB untouched and appends changes — ending reader/writer blocking
- **Content**: Rollback Journal (default): ① copy original pages to rollback journal → ② overwrite DB in place → ③ COMMIT when journal is deleted (crash/ROLLBACK replays journal) · Write-Ahead Log (since 3.7.0, 2010-07-21): DB file stays unaltered for readers → ① writer appends new pages to `-wal` → ② COMMIT appends a commit record to `-wal` · Comparison matrix rows (`Dimension | Rollback Journal (Default) | Write-Ahead Log (WAL)`): Write Target (`Copy old pages → overwrite DB in place` vs. `Leave DB intact → append frames to -wal`), COMMIT Event (`Delete rollback journal file` vs. `Append commit record to -wal`), Concurrency (`Writer blocks readers on commit` vs. `Readers & writer run concurrently (1 writer)`), Files & Filesystem (`Single DB + temp journal; works on NFS` vs. `Adds -wal & -shm; same-host shared memory`) · source `sqlite.org/wal`
- **Visualization**: `journal-wal-table` (`table/comparison_matrix`): Rollback Journal vs. Write-Ahead Log engineering comparison table
- **Native-ready**: `journal-wal-table=yes`
- **Hyperlinks**: `sqlite.org/wal` → `https://www.sqlite.org/wal.html`
- **Motion suggestion**: Rollback lane reveals then dims (`after_effect: dim`) as the WAL lane (`wal-db`, `wal-file`) highlights non-blocking commits; comparison table follows; Morph candidates into P08 (`wal-file` → `wal-file`, `wal-db` → `checkpoint-db`)

#### Slide 08 - WAL Concurrency and Checkpoints

- **Audience move**: knows WAL appends → understands reader end marks, shared-memory `wal-index`, automatic 1000-page checkpoints, and WAL's exact operational trade-offs
- **Relationships**: order — single writer appends frames to `-wal` → each reader pins its own end mark for snapshot isolation → checkpointer copies frames back to the database file, stopping at the oldest active reader's end mark → WAL rewinds when fully checkpointed and idle; contrast — WAL advantages vs. operational constraints
- **Composition**: top expanded `wal-file` frame timeline (Morph from P07) with reader A/B end marks and writer append callout; middle checkpoint sweep (`downArrow` preset) into `checkpoint-db` (Morph from P07 `wal-db`) plus an interactive click-to-inspect checkpoint rule button and reveal panel; bottom three concise engineering columns (Consistency, Why WAL, What It Costs); lower-right `SHEET 07` title block
- **Title**: WAL: readers never block the writer; checkpoints bring pages home
- **Core message**: Each reader pins an end mark in the `-wal` file while one writer appends; automatic checkpoints copy pages back at `1000 pages` (`~4 MB`)
- **Content**: `-wal` frame timeline in append order with commit record · Reader A & Reader B end marks = point-in-time snapshot isolation · single writer appends at end (one WAL file → one writer at a time) · interactive checkpoint inspection rule: copies WAL pages back into DB, stops at oldest active reader's end mark; auto-checkpoint at `1000 pages` (`~4 MB`); rewinds when idle; long reader can stall checkpointer · Consistency: shared-memory `wal-index` (`-shm`, rarely `>32 KiB`) locates pages fast → all processes must share one host · Why WAL: faster in most scenarios, concurrent readers + writer, sequential disk I/O, far fewer `fsync()` calls · What It Costs: same-host only (no network FS), extra `-wal` & `-shm` files, `1–2%` slower on read-mostly workloads, large tx (`>100 MB`) fixed in 3.11.0 · source `sqlite.org/wal`
- **Hyperlinks**: `sqlite.org/wal` → `https://www.sqlite.org/wal.html`
- **Motion suggestion**: Morph from P07 (`wal-file` expands into timeline; `wal-db` slides into `checkpoint-db`); end marks and writer note reveal; click-to-inspect trigger (`inspect-checkpoint-btn`) reveals the detailed checkpoint rule box (`checkpoint-detail`) on click

### Part 3: Why You Can Trust It

#### Slide 09 - Testing Culture

- **Audience move**: assumes a compact embedded library is lightly tested → confronts `590×` test-to-library code volume, 100% MC/DC coverage, and four independent harnesses
- **Relationships**: contrast — `155.8 KSLOC` active library vs. `92,053.1 KSLOC` total test code & scripts (`590×`), and compiled C code comparison (`TH3` `1,055.4 KSLOC` vs. library `155.8 KSLOC` vs. TCL C harness `27.2 KSLOC`); membership — four independent test harnesses (`TCL tests`, `TH3`, `SQL Logic Test`, `dbsqlfuzz`); link — TH3 delivers 100% branch + 100% MC/DC coverage of core
- **Composition**: left column top hero `590×` framed in a blueprint snipped plate (`92,053.1 KSLOC` vs. `155.8 KSLOC`, SQLite 3.42.0) above a native horizontal bar chart of compiled C source KSLOC (`1,055.4` / `155.8` / `27.2`); right column native semantic table comparing the four harnesses above an anomaly/soak verification strip; lower-right `SHEET 08` title block
- **Title**: The test code is 590 times larger than the library
- **Core message**: SQLite 3.42.0 pairs `155.8 KSLOC` of library C with `92,053.1 KSLOC` of tests across four independent harnesses achieving 100% branch and 100% MC/DC coverage
- **Content**: hero `590×` (`92,053.1 KSLOC` test code & scripts vs. `155.8 KSLOC` library, SQLite 3.42.0, 2023-05-16) · Compiled C KSLOC bar chart: TH3 C test suite `1,055.4`, SQLite core library `155.8`, TCL C harness `27.2` · Harness table (`HARNESS | SCALE | TEST CASES | GUARANTEE`): TCL tests (`1,390 files, 23.2 MB`, `51,445 distinct; millions of runs`, `Primary dev suite; 304.7K veryquick`), TH3 (`1,055.4 KSLOC C; proprietary`, `50,362 distinct; ~2.4 M instances`, `100% branch + 100% MC/DC coverage`), SQL Logic Test (`1.12 GB test data`, `7.2 M queries`, `Matches PostgreSQL, MySQL, SQL Server, Oracle 10g`), dbsqlfuzz (`336 seeds; proprietary`, `~1 billion mutations/day`, `Mutates SQL & DB file simultaneously`) · Verification extras: OOM, I/O-error, crash & power-loss simulation · `6,754 assert()` · `1,184 testcase()` · `248.5 M` pre-release TH3 soak · `~200` manual checklist items · source `sqlite.org/testing`
- **Visualization**: `code-scale-chart` (`chart/horizontal_bar_chart`): Compiled C source volume in KSLOC (TH3 C test suite `1,055.4`, SQLite core library `155.8`, TCL C harness `27.2`) · `harness-table` (`table/metric_table`): Four independent test harnesses matrix
- **Native-ready**: `code-scale-chart=yes; harness-table=yes`
- **Hyperlinks**: `sqlite.org/testing` → `https://www.sqlite.org/testing.html`
- **Motion suggestion**: `590×` hero plate zooms in with focal emphasis pulse/flash, followed by the C-code chart, harness table, and anomaly-testing strip

#### Slide 10 - Public Domain

- **Audience move**: worries about open-source license compliance or copyleft risk → understands there is no license at all, why SQLite stays open-source but not open-contribution, and how Warranty of Title handles strict jurisdictions
- **Relationships**: link — signed public-domain affidavits in Hwaci's firesafe → every line written from scratch and author-traceable → open-source, not open-contribution; link — jurisdictions not recognizing public domain → Hwaci sells a Warranty of Title
- **Composition**: breathing blueprint sheet with generous drafting grid — prominent quoted dedication framed by an amber vertical rule and snipped drafting corner accent; three-step provenance chain connected by native right arrows; concise Warranty of Title note below; lower-right `SHEET 09` title block
- **Title**: No license to comply with: SQLite is public domain
- **Core message**: Every author signed a public-domain affidavit kept on file at Hwaci, making SQLite free for any commercial or private use with zero license obligations
- **Content**: official quote: "Anyone is free to copy, modify, publish, use, compile, sell, or distribute the original SQLite code, either in source code form or as a compiled binary, for any purpose, commercial or non-commercial, and by any means." · 3-step chain: ① Every author & employer signs a public-domain affidavit (originals stored in a firesafe at Hwaci) → ② Every deliverable line written from scratch, traceable to its original author → ③ Open-source, not open-contribution (no external patches without an affidavit) · Warranty of Title footnote: where public domain is unrecognized or legal teams require indemnity, Hwaci sells a Warranty of Title funding ongoing development · source `sqlite.org/copyright`
- **Hyperlinks**: `sqlite.org/copyright` → `https://www.sqlite.org/copyright.html`
- **Motion suggestion**: pull quote enters calmly, then the three provenance steps and directional arrows chain left-to-right, closing with the Warranty of Title note

### Part 4: Choosing It

#### Slide 11 - When to Use It

- **Audience move**: understands SQLite's internals and reliability → can apply sqlite.org's official three-question checklist and traffic benchmarks to real architecture decisions
- **Relationships**: order — Q1 data separated by a network? → Q2 many simultaneous writers that cannot queue? → Q3 big data outgrowing one file (`281 TB` hard cap / TB-scale)? → Otherwise choose SQLite; contrast — SQLite sweet spots vs. Client/Server sweet spots across workload domains
- **Composition**: left half interactive 3-question decision flowchart built with native `flowChartDecision` diamonds and `flowChartTerminator` (`Otherwise → choose SQLite`), where clicking each question reveals its client/server verdict callout (`trigger_shape`); right half top native semantic decision table (`SQLite Fit` vs. `Client/Server Fit`) over bottom native horizontal bar chart of documented web-traffic scale (`100K` guideline, `400K`–`500K` live `sqlite.org`, `1,000K` demonstrated `10×`); lower-right `SHEET 10` title block
- **Title**: Three questions before you pick SQLite
- **Core message**: Choose client/server when data crosses a network, writers cannot queue, or datasets outgrow one file — otherwise SQLite is simpler, faster, and scales well past 100K hits/day
- **Content**: Interactive decision checklist (click each gate to inspect verdict): Q1 Data separated from the application by a network? → Yes: Client/Server (avoid NFS latency & buggy remote file locks) · Q2 Many concurrent writers that cannot take turns? → Yes: Client/Server (SQLite allows unlimited readers, 1 writer at a time in ms) · Q3 Big data beyond one disk file (`281 TB` max, TB range)? → Yes: Client/Server (spread across volumes) · Otherwise → Choose SQLite! · Workload decision table (`WORKLOAD | SQLITE FIT | CLIENT/SERVER FIT`): Local & Edge (Embedded, IoT, app file format, `fopen()` replacement | Multi-host shared SQL over network), Web & Server (`<100K`–`1M` hits/day; sharded per-user server DB | Write-heavy or multi-server web tiers), Concurrency (Unlimited readers; fast queued ms writes | Simultaneous multi-writer contention), Scale & Transfer (KB–GB single file, SQLite Archive, data transfer | Multi-TB shared enterprise repository) · Documented web traffic chart (`K req/day`, `whentouse.html` §1): Conservative guideline `100`, `sqlite.org` daily low (2015) `400`, `sqlite.org` daily high (2015) `500`, Demonstrated traffic (`10×`) `1,000` (note: `sqlite.org` runs on 1 shared VM of 24, load avg `< 0.1`) · source `sqlite.org/whentouse`
- **Visualization**: `use-case-table` (`table/comparison_matrix`): Workload domain fit matrix (SQLite vs. Client/Server) · `web-traffic-chart` (`chart/horizontal_bar_chart`): Documented SQLite web traffic capacity (`100K`, `400K`, `500K`, `1,000K` req/day)
- **Native-ready**: `use-case-table=yes; web-traffic-chart=yes`
- **Hyperlinks**: `sqlite.org/whentouse` → `https://www.sqlite.org/whentouse.html`
- **Motion suggestion**: checklist questions wipe downward, conclusion terminator zooms with amber emphasis, workload table and traffic chart appear; clicking `q1-trigger`, `q2-trigger`, or `q3-trigger` interactively reveals its matching `client/server` verdict card

#### Slide 12 - Closing

- **Audience move**: holds the complete mental model → leaves ready to reach for SQLite wherever local application data lives, with clickable links to every official sqlite.org reference
- **Relationships**: link — three verified pillars (Architecture: in-process single file, zero-config; Trust: `590×` test code, 100% MC/DC; Freedom: public domain, no license) → binding takeaway ("Reach for SQLite wherever you would have reached for fopen()"); membership — eight clickable official sqlite.org documentation sources
- **Closing impact**: binding takeaway = "Reach for SQLite wherever you would have reached for fopen()."; composition Reference — receded blueprint file-stack background under dark directional scrim, bold headline and takeaway on left, three snipped blueprint pillar plates, official motto, and a clean clickable `sqlite.org` documentation reference directory along the bottom (`SHEET 11`)
- **Title**: SQLite competes with fopen()
- **Core message**: Small. Fast. Reliable. Choose any three — reach for SQLite wherever you would have reached for `fopen()`
- **Content**: kicker `SHEET 11 · TAKEAWAY & REFERENCE SHEET` · title "SQLite competes with fopen()" · binding takeaway "Reach for SQLite wherever you would have reached for fopen()." · three blueprint pillar plates: Architecture (In-process, one cross-platform file, zero configuration) · Trust (`590×` test code, 100% branch & MC/DC coverage) · Freedom (Public domain — free for any purpose, no license) · motto "Small. Fast. Reliable. Choose any three." · clickable official documentation directory: `about.html` · `mostdeployed.html` · `arch.html` · `fileformat2.html` · `wal.html` · `testing.html` · `whentouse.html` · `copyright.html`
- **Images**: `closing_file_stack_dim.jpg` receded blueprint field
- **Hyperlinks**: `about.html` → `https://www.sqlite.org/about.html`; `mostdeployed.html` → `https://www.sqlite.org/mostdeployed.html`; `arch.html` → `https://www.sqlite.org/arch.html`; `fileformat2.html` → `https://www.sqlite.org/fileformat2.html`; `wal.html` → `https://www.sqlite.org/wal.html`; `testing.html` → `https://www.sqlite.org/testing.html`; `whentouse.html` → `https://www.sqlite.org/whentouse.html`; `copyright.html` → `https://www.sqlite.org/copyright.html`
- **Motion suggestion**: closing headline and takeaway settle cleanly, followed by the three blueprint pillar plates, official motto, and clickable documentation directory

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: explain every schematic, chart, table, and interactive inspection gate in natural speaking order; cite the exact sqlite.org source page aloud whenever presenting a remarkable figure; prose only (no bullet markup or metadata headers)
- **Total duration**: about 20 minutes
- **Notes style**: conversational, patient engineering explainer
- **Presentation purpose**: explain why SQLite is the most widely deployed database engine, teach its internal architecture and WAL trade-offs, and equip engineers to apply sqlite.org's decision checklist accurately
