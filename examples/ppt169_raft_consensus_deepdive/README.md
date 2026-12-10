# ppt169_raft_consensus_deepdive

- Canvas format: ppt169 (1280×720, 14 slides, Simplified Chinese `zh-CN`, `technology`)
- Updated: 2026-12-10
- Source: Diego Ongaro & John Ousterhout, *In Search of an Understandable Consensus Algorithm (Extended Version)*, Stanford University / USENIX ATC '14 (`sources/raft.pdf`)
- Workflow: Default 3-stage pipeline (upgraded from legacy Quick single-export build); reuses 5 isometric 3D technical assets with native DrawingML vectors, charts, tables, and Office Math (OMML)
- Visual style: Stanford Paper Blueprint × 3D Isometric (`#0D1623` deep engineering slate, `#38BDF8` RPC cyan, `#34D399` committed emerald, `#F59E0B` election amber, `#F87171` conflict/safety alert red, `Microsoft YaHei` + `Consolas`)
- Native craft:
  - 2 native PowerPoint charts (`P12` Figure 15 controlled user study clustered columns, `P13` Figure 16 election downtime CDF on a uniform 50ms numeric grid), 2 native semantic tables (`P04` Figure 2 state/RPC contract, `P09` Figure 3 five safety invariants), and 1 native Office Math (OMML) equation (`P13` `broadcastTime << electionTimeout << MTBF`)
  - 38 synced icons + 5 isometric 3D specimens
  - Full-spectrum native PowerPoint motion (`animations.json`): 7 transition types, a 4-slide chained `term-state-hud` Morph (`P05→P08`), 5 entrance types, 4 emphasis types, 2 dedicated-lane zero-collision RPC packet motion paths (`P06` `RequestVote(T2)` `path_right`, `P07` `AppendEntries` `path_down`), 3 log-truncation exits (`exit_fade` / `exit_dissolve`), 1 dim, and 2 interactive `trigger_shape` proof-by-contradiction Q&A drawers (`P09`)
  - Complete 14-slide Simplified Chinese speaker notes (`notes/total.md` + per-slide `.md`)

## Exports

- `exports/ppt169_raft_consensus_deepdive.pptx` — shape-based native DrawingML export (with native OMML equation)
- `exports/ppt169_raft_consensus_deepdive_native_charts_tables.pptx` — editable native PowerPoint charts, tables, and OMML equation export
