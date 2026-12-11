<!-- ppt-master-schema: design-spec/v1 -->
# Attention Is All You Need - Design Spec

## I. Project Information

| Item | Value |
| --- | --- |
| Project Name | attention_is_all_you_need_v2 |
| Canvas Format | PPT 16:9 (1280×720) |
| Page Count | 15 |
| Primary Language | en-US |
| Target Audience | Machine learning engineers, AI researchers, and technical practitioners seeking a rigorous architectural and mathematical walkthrough of the Transformer paper |
| Communication Intent | Explain the Transformer architecture and its core attention mechanisms step by step, prove its complexity and compute-efficiency breakthroughs with paper benchmarks, and trace its lasting impact across modern AI |
| Desired Audience Outcome | Understand why pure self-attention replaces recurrence, trace how scaled dot-product, multi-head attention, FFN, and sinusoidal positional encoding fit together mathematically, and cite the exact WMT 2014 benchmarks, training recipe, and complexity bounds |
| Core Message / Ask / Action | By dispensing with recurrence and convolutions entirely, the Transformer achieves O(1) path length and full parallelization — reaching 28.4 EN-DE and 41.8 EN-FR BLEU in 3.5 days on 8 GPUs at a fraction of prior training FLOPs |
| Delivery Context | Hybrid — presenter-led technical seminar or paper reading group, doubling as a self-contained leave-behind reference deck |
| Artifact Afterlife | Archived flagship showcase and durable engineering reference with natively editable PowerPoint equations, charts, tables, and presenter notes |
| Reading Mode | balanced |
| Content Strategy | Balanced — re-architect the paper research brief into a progressive instructional blueprint while keeping every formula, hyperparameter, BLEU score, FLOPs figure, ablation finding, and citation strictly grounded in source facts |
| Design Style | Prussian-Navy Academic Blueprint / Cyanotype Drafting Sheet (custom instructional + blueprint) |
| AI Image Acquisition Path | not applicable |
| Generation Mode | continuous |
| Spec Refinement | disabled |
| Speaker Notes | enabled — explicit user instruction |
| Custom Animations | enabled — explicit user instruction (full-spectrum native object animations and cross-slide Morph transitions) |
| Narration Audio | disabled — workflow default |
| Created Date | 2026-12-11 |

## II. Canvas Specification

| Property | Value |
| --- | --- |
| Format | PPT 16:9 |
| Dimensions | 1280 × 720 |
| viewBox | `0 0 1280 720` |
| Margins | 56px left/right, 44px top, 48px bottom |
| Content Area | 1168 × 628 (x: 56..1224, y: 44..672) |

## III. Visual Theme

### Theme Style

- **Mode**: custom
- **Mode References**: instructional
- **Mode Behavior**: Progressive technical exposition: decompose the Transformer from the sequential bottleneck through full Encoder-Decoder architecture, core mathematical sub-layers, Table 1 complexity analysis, WMT 2014 benchmarks and FLOPs efficiency, training recipe, ablations, and 2017–2024 lineage, grounding every mechanism in an exact equation or annotated schematic before advancing.
- **Visual style**: custom
- **Visual Style References**: blueprint
- **Visual Style Behavior**: Prussian-Navy Academic Blueprint / Cyanotype Drafting Sheet: deep navy blueprint drafting grounds with subtle coordinate gridlines, crisp single-weight hairline rules and registration ticks, thin outlined schematic geometry and dataflow connectors, flat schematic precision rather than heavy card shadows, academic serif titles optically matched to Cambria Math formulas paired with clean sans body and monospace component codes/sheet stamps, and warm amber-gold highlighter strictly reserved for focal equations, Transformer SOTA breakthroughs, O(1) paths, and active states.
- **Theme**: Cyanotype architectural drafting sheet — recurring perimeter hairline registration ticks and a clean title-block sheet footer (`AIAYN · 2017 | SHEET NN / 15`) unify 15 varied technical plates while macro compositions change cleanly by page job.
- **Tone**: Rigorous, lucid, publication-grade engineering precision

### Color Scheme

| Role | HEX | Purpose |
| --- | --- | --- |
| Background | #0B1F3A | Deep Prussian-Navy cyanotype drafting sheet ground |
| Secondary background | #10284A | Lifted drafting zone and secondary analytical band |
| Surface | #15325A | Elevated schematic plate, formula bay, and table header fill |
| Grid | #1D3E6B | Subtle blueprint coordinate gridlines and minor registration ticks |
| Primary | #7FB3D5 | Cyanotype structural ink for schematic frames, connectors, baseline chart series, and section tags |
| Accent | #F5A623 | Warm amber-gold highlighter reserved strictly for focal formulas, Transformer SOTA results, O(1) paths, and key breakthroughs |
| Secondary accent | #38BDF8 | Luminous electric cyan for secondary data paths, cross-attention flow, and active comparison callouts |
| Body text | #E8F1FA | Crisp cyanotype ice-white primary text and titles |
| Secondary text | #B4CBE0 | Readable slate-ice captions, annotations, axis labels, and source notes |
| Divider | #3C5A80 | Hairline drafting rules, column dividers, leader lines, and frame borders |
| Positive | #4ADE80 | Semantic positive marker for O(1) complexity advantage and semi-supervised / scaling gains |
| Negative | #F87171 | Semantic bottleneck or warning marker for O(n) serial chains, causal masks, and ablation drops |

## IV. Typography System

### Font Plan

| Role | Character (Reference) | Primary | English if non-English | Fallback tail |
| --- | --- | --- | --- | --- |
| Title | Academic serif with lining figures matching Cambria Math | Cambria | — | serif |
| Body | Clean technical sans for prose and diagram labels | Segoe UI | — | sans-serif |
| Display | Academic serif for cover headline and hero metrics | Cambria | — | serif |
| Code | Technical monospace for tensor shapes, symbols, and Big-O bounds | Consolas | — | monospace |
| Annotation | Technical monospace for axis labels, dimension tags, and callouts | Consolas | — | monospace |
| Footer | Blueprint title-block monospace for sheet numbering and citations | Consolas | — | monospace |

- **Role rationale**: `Cambria` anchors titles and hero metrics with academic-paper authority optically matched to `Cambria Math` native OMML equations; `Segoe UI` keeps body prose and schematic labels clean and legible; `Consolas` renders component codes, tensor dimensions, axis labels, and drafting-sheet footers with authentic blueprint precision.
- **Title stack**: `'Cambria', serif`
- **Body stack**: `'Segoe UI', sans-serif`
- **Display stack**: `'Cambria', serif`
- **Code stack**: `'Consolas', monospace`
- **Annotation stack**: `'Consolas', monospace`
- **Footer stack**: `'Consolas', monospace`

### Font Size Hierarchy

| Purpose | Anchor Size (px) |
| --- | ---: |
| Cover Title | 56 |
| Display | 46 |
| Title | 34 |
| Subtitle | 24 |
| Lead | 22 |
| Body | 20 |
| Code | 16 |
| Annotation | 16 |
| Footnote | 14 |

## V. Layout Principles

### Deck-wide Direction

- **Hierarchy direction**: Left-to-right drafting plate scan for comparative/analytical sheets; top-equation or focal-diagram anchor down to operational evidence on mechanism plates.
- **Composition tendency**: Deliberately vary macro compositions across all 15 sheets — full-bleed blueprint cover, asymmetric index plate, split topology contrast, full-canvas architectural schematic with right spec ledger, hero equation + flow derivation, parallel projection diagram, open 3-bay vertical triptych, two-band horizontal FFN/PE plate, wide native complexity matrix, dual horizontal benchmark bars, scatter Pareto frontier plate, LR-curve + recipe split, asymmetric ablation ledger + parsing column bar, horizontal milestone timeline, and quiet closing blueprint echo. Avoid repeating boxed multi-card grids.
- **Cross-page continuity**: Consistent cyanotype hairline drafting-sheet border ticks, top-left monospace sheet/part kicker, bottom title-block footer (`AIAYN · 2017 | SHEET NN / 15`), and explicit Morph anchors bridging Cover→Index, Architecture→Scaled Attention→Multi-Head→Three Uses, and WMT Benchmarks→FLOPs Frontier.
- **Spacing posture**: Variable by page rhythm — generous breathing grid on cover, bottleneck contrast, Pareto frontier, and closing; measured dense engineering spacing on mechanism and benchmark plates.
- **Spacing anchors**: page margin 56px, block gap 24px, column gutter 28px, corner radius 4px, body leading 30px

## VI. Icon Usage Specification

- **Primary bundled library**: tabler-outline
- **Stroke Width**: 2

| Icon Path | Suitable Scenarios |
| --- | --- |
| `tabler-outline/cpu` | Hardware, NVIDIA P100 GPUs, per-layer compute, matrix execution |
| `tabler-outline/stack-2` | Stacked N=6 encoder/decoder layers, residual sub-layers |
| `tabler-outline/bolt` | Parallelism, O(1) constant steps, high-speed execution |
| `tabler-outline/clock` | Sequential RNN latency, training time (12h base / 3.5d big) |
| `tabler-outline/wave-sine` | Sinusoidal positional encoding and geometric wavelength spectrum |
| `tabler-outline/git-fork` | Multi-head subspace branching and Transformer model lineage |
| `tabler-outline/arrows-split` | Parallel projection into h=8 attention heads |
| `tabler-outline/lock` | Causal look-ahead mask blocking leftward flow in decoder |
| `tabler-outline/database` | WMT 2014 EN-DE (4.5M) and EN-FR (36M) corpora and token batches |
| `tabler-outline/chart-bar` | BLEU translation scores and WSJ parsing benchmarks |
| `tabler-outline/adjustments-horizontal` | Adam optimizer, dropout, label smoothing, and ablation knobs |
| `tabler-outline/brain` | Sequence transduction architecture and constituency parsing generalization |
| `tabler-outline/award` | State-of-the-art breakthroughs and 250,000+ citation milestone |
| `tabler-outline/world-code` | Machine translation language pairs and cross-modal AI foundation |

## VII. Visualization Reference List

| Page | Family | Template | Usage |
| --- | --- | --- | --- |
| P09 | table | comparison_matrix | Compare per-layer complexity, sequential operations, and max path length across four layer types (Paper Table 1) |
| P10 | chart | horizontal_bar_chart | Rank WMT 2014 EN-DE and EN-FR BLEU scores of Transformer Base and Big against prior single models and ensembles (Paper Table 2) |
| P11 | chart | scatter_chart | Plot WMT 2014 EN-DE BLEU against log10 training FLOPs to expose the Transformer compute Pareto frontier |
| P12 | chart | line_chart | Plot the analytical Adam learning-rate warmup (4,000 steps) and inverse-square-root decay curve for d_model=512 |
| P13 | chart | column_chart | Compare 4-layer Transformer English constituency parsing F1 on WSJ Section 23 (WSJ-only vs semi-supervised) |

## VIII. Image Resource List

| Filename | Dimensions | Ratio | Purpose | Type | Image pattern | Crop Policy | Acquire Via | Status | Reference | text_policy | page_role |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cover_transformer_blueprint.jpg | 1920×1072 | 1.79 | Full-bleed Prussian-Navy cyanotype drafting sheet for P01 Cover (left grid clear for title lockup, right half shows 6-layer isometric stack and 8-node amber attention graph) and quiet architectural echo on P15 Closing | Background | Full-bleed blueprint plate with quiet left drafting zone for native typography and subtle low-opacity architectural backdrop on closing | adaptive | user | Existing | Reused existing cyanotype blueprint illustration of a 6-layer isometric stack and 8-node amber-highlighted attention graph on Prussian-Navy grid paper | none | hero_page |

## IX. Content Outline

### Part 1: Problem & Architectural Blueprint

#### Slide 01 - Cover: Attention Is All You Need

- **Audience move**: Familiar paper title → anchored in exact 2017 NeurIPS provenance and the radical engineering premise of dispensing with recurrence and convolutions entirely
- **Relationships**: none (identity cover anchoring title, provenance metadata, and architectural schematic visual)
- **Cover impact**: Binding hook — "Dispensing with recurrence and convolutions entirely — 28.4 EN-DE and 41.8 EN-FR BLEU in 3.5 days on 8 GPUs." Recommended composition: full-bleed cyanotype blueprint cover (`cover_transformer_blueprint.jpg`) with native display title and provenance lockup positioned cleanly inside the quiet left drafting grid while the right isometric 6-layer stack and 8-node amber attention graph remain unobstructed.
- **Composition**: Full-bleed blueprint drafting plate; left quiet drafting-grid zone carries kicker, two-line academic serif display title, concise thesis subtitle, author roster, and bottom-left engineering sheet block; right half displays the existing isometric 6-layer Transformer stack and amber attention graph untouched.
- **Title**: Attention Is All You Need
- **Core message**: A sequence transduction blueprint built solely on attention mechanisms — dispensing with recurrence and convolutions entirely.
- **Content**:
  - Kicker: `ARXIV:1706.03762  ·  NEURIPS 2017  ·  GOOGLE`
  - Subtitle: Dispensing with recurrence and convolutions entirely — a blueprint explainer of the Transformer architecture.
  - Headline benchmark callout: 28.4 EN-DE BLEU · 41.8 EN-FR BLEU · 3.5 days on 8 NVIDIA P100 GPUs
  - Authors (in paper order): Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Łukasz Kaiser, Illia Polosukhin
  - Bibliographic stamp: Submitted 12 June 2017 · 31st NeurIPS (Dec 2017) · Title nod to "All You Need Is Love"
- **Images**: `cover_transformer_blueprint.jpg` — full-bleed cyanotype drafting plate (`adaptive`)
- **Motion suggestion**: Morph candidate into P02 (`blueprint-frame` perimeter motif and amber `title-accent-rule`); crisp sequential entrance of title lockup and author block on cover.
- **Fact IDs**: F001, F002, F003, F012, F020

#### Slide 02 - Blueprint Index & Walkthrough Roadmap

- **Audience move**: Unoriented listener → clear 4-part mental map linking architectural mechanisms to mathematical proofs, empirical benchmarks, and 2017–2024 legacy
- **Relationships**: Four sequential walkthrough parts (`order`: Part I → Part II → Part III → Part IV) spanning Sheets 03–14, each linked to its opening sheet
- **Composition**: Asymmetric drafting-sheet index plate — left architectural title pillar with paper identity metadata; right field divided into four open horizontal engineering-index strips separated by cyanotype hairlines (no boxed cards), each carrying a bold monospace part number, sheet range, title, and key takeaway.
- **Title**: Blueprint Index: Four Parts from Mechanism to Legacy
- **Core message**: Follow a single engineering arc — from why recurrence bottlenecks training to the equations, WMT 2014 proofs, and modern AI lineage.
- **Content**:
  - Part I · Sheets 03–04 — The Sequential Bottleneck & Architecture: Why RNNs block parallelization and how the 6-layer Encoder-Decoder replaces them.
  - Part II · Sheets 05–08 — Core Attention Mechanisms & Mathematics: Scaled Dot-Product, Multi-Head Attention, three routing topologies, FFN, and sinusoidal positional encoding.
  - Part III · Sheets 09–12 — Complexity, Benchmarks & Training Recipe: Table 1 O(1) bounds, WMT 2014 EN-DE/EN-FR BLEU, FLOPs Pareto frontier, and the 8× P100 Adam schedule.
  - Part IV · Sheets 13–15 — Ablations, Parsing & Lasting Legacy: Component ablations, WSJ Section 23 constituency parsing, and 250,000+ citations across BERT, GPT, ViT, and Sora.
- **Hyperlinks**: Part I → `#slide-3`; Part II → `#slide-5`; Part III → `#slide-9`; Part IV → `#slide-13`
- **Motion suggestion**: Morph continuation from P01 (`blueprint-frame` and `title-accent-rule`); clean progressive reveal of the four roadmap strips.
- **Fact IDs**: F001, F003, F004, F009, F012, F018

#### Slide 03 - The Sequential Bottleneck Recurrence Could Not Break

- **Audience move**: Assumes RNNs/LSTMs are sufficient for sequence modeling → recognizes the fundamental O(n) serial barrier and why direct all-to-all self-attention unlocks O(1) parallelism
- **Relationships**: Direct architectural `contrast` between Recurrent Sequence Processing (serial chain, O(n) sequential ops, O(n) max path length) and Pure Self-Attention (all-to-all mesh, O(1) sequential ops, O(1) max path length)
- **Composition**: High-breathing split engineering comparison plate — upper/left drafting bay renders a token-by-token serial chain ($x_1 \to h_1 \to h_2 \to \dots \to h_n$) with amber/red bottleneck dimension callouts; lower/right drafting bay renders an open all-to-all self-attention bipartite mesh with direct O(1) amber jumps; concise synthesis strip at bottom explaining the $n < d$ regime in machine translation.
- **Title**: Why Replace Recurrence? Breaking the O(n) Sequential Wall
- **Core message**: Recurrence forces step-by-step computation along sequence length n; pure self-attention connects every token pair directly in O(1) steps.
- **Content**:
  - Recurrent Bottleneck: Hidden state h_t depends strictly on h_(t-1), requiring O(n) sequential operations that preclude parallelization within training examples and stretch long-range dependencies across O(n) steps.
  - Pure Self-Attention Solution: Dispenses with recurrence and convolutions entirely — every position attends to every other position in O(1) sequential operations and O(1) maximum path length.
  - Speed Advantage in MT: Self-attention layers run faster than recurrent layers whenever sequence length n is smaller than representation dimension d — the typical regime for word-piece and BPE sentence representations.
- **Motion suggestion**: Sequential contrast — recurrent chain enters first with emphasis on the O(n) serial barrier, followed by the all-to-all self-attention mesh entering in parallel with O(1) emphasis; the self-attention block sets up visual continuity into P04.
- **Fact IDs**: F003, F009, F030

#### Slide 04 - Transformer Architecture: Encoder-Decoder Blueprint

- **Audience move**: Understands why pure attention is desirable → sees the complete N=6 Encoder-Decoder dataflow, residual LayerNorm wrapper, and exact Base vs. Big engineering parameters
- **Relationships**: `parent` / `order` dataflow from Input Embedding + Positional Encoding through N=6 Encoder stack (`link` via cross-attention keys/values) into N=6 Decoder stack and Output Softmax, paired with a `contrast` specification ledger comparing Base (65M) vs. Big (213M)
- **Composition**: Left 60% full-height technical blueprint schematic plate depicting both N=6 Encoder and N=6 Decoder stacks with residual bypass lines and highlighted Attention sub-layer; right 36% structured architectural specification column holding the native LayerNorm equation block, Base vs. Big dimension ledger, and key invariants.
- **Title**: Transformer Architecture: Full Encoder-Decoder Blueprint
- **Core message**: Six identical encoder and decoder layers stack attention and feed-forward sub-layers, every one wrapped in residual LayerNorm at uniform width d_model.
- **Content**:
  - Encoder Stack (N = 6): Each layer chains two sub-layers — Multi-Head Self-Attention and a Position-wise Feed-Forward Network — feeding keys and values to the decoder.
  - Decoder Stack (N = 6): Adds a third sub-layer — Masked Multi-Head Self-Attention (preserving auto-regression) → Encoder-Decoder Cross-Attention → Position-wise FFN → Linear & Softmax.
  - Residual & Norm Contract: Every sub-layer outputs dimension d_model (512 in Base) and is wrapped as LayerNorm(x + Sublayer(x)) for stable gradient flow.
  - Base Model (~65M params): N = 6 layers, d_model = 512, h = 8 heads, d_k = d_v = 64, d_ff = 2048.
  - Big Model (~213M params): N = 6 layers, d_model = 1024, h = 16 heads, d_ff = 4096.
- **Mathematical content**: \mathrm{LayerNorm}(x + \mathrm{Sublayer}(x))
- **Motion suggestion**: Morph Pair 1 (P04 → P05) — highlighted `morph-attn-core` Attention sub-layer block in the Encoder zooms cleanly into the Scaled Dot-Product Attention focus module on P05. Schematic layers build bottom-to-top before the Base/Big spec ledger appears.
- **Fact IDs**: F003, F004, F005, F024, F028

### Part 2: Core Mechanisms & Mathematics

#### Slide 05 - Scaled Dot-Product Attention

- **Audience move**: Sees "Attention" as a schematic block → derives the exact Q, K, V matrix operation and understands why dividing by sqrt(d_k) prevents softmax gradient collapse
- **Relationships**: `order` computation pipeline (Q, K → MatMul → Scale 1/sqrt(d_k) → Optional Mask → SoftMax → MatMul with V) and `link` causal justification between large d_k dot-product variance and 1/sqrt(d_k) stabilization
- **Composition**: Top-spanning hero native OMML equation centerpiece anchored on a lifted cyanotype formula bay with leader annotations to Q, K, V, and sqrt(d_k); lower-left crisp horizontal/stepped schematic pipeline; lower-right engineering rationale bay highlighting why unscaled dot products saturate softmax gradients.
- **Title**: Scaled Dot-Product Attention & the 1/√d_k Stabilizer
- **Core message**: Compatibility scores come from a single matrix multiply QKᵀ, scaled by 1/√d_k so large dimensions never push softmax into vanishing-gradient saturation.
- **Content**:
  - Matrix Formulation: Queries Q, Keys K (dimension d_k), and Values V (dimension d_v) are packed into matrices so attention computes simultaneously across all positions via highly optimized matrix multiplication.
  - Five-Stage Pipeline: MatMul(Q, Kᵀ) → Scale by 1/√d_k → Mask (optional −∞ in decoder) → SoftMax → MatMul with V.
  - Why Scale by 1/√d_k: For large d_k, dot products grow large in magnitude and push the softmax function into regions with extremely small gradients; dividing by √d_k counteracts variance growth.
- **Mathematical content**: \mathrm{Attention}(Q, K, V) = \mathrm{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
- **Motion suggestion**: Morph Pair 1 (arrives from P04 `morph-attn-core`) and Morph Pair 2 (P05 → P06 `morph-sdpa-unit` scales down into one parallel head inside Multi-Head Attention); targeted emphasis pulse on the 1/√d_k scaling step and variance warning.
- **Fact IDs**: F006, F022

#### Slide 06 - Multi-Head Attention: Parallel Subspace Representation

- **Audience move**: Understands single-head scaled dot-product attention → grasps how h=8 learned linear projections let the model attend to multiple representation subspaces at the same total compute cost
- **Relationships**: `parent` decomposition of MultiHead(Q, K, V) into h=8 parallel projected heads (`order`: Linear W_i projections → h parallel Scaled Dot-Product Attention units → Concat → Linear W^O)
- **Composition**: Left 56% vertical engineering flow schematic showing Q, K, V fanning out into h=8 parallel cyanotype attention lanes (one highlighted in amber as the Morph descendant from P05) converging into Concat and W^O; right 40% dual native OMML equation plates stacked cleanly above the constant-compute budget derivation (8 × 64 = 512).
- **Title**: Multi-Head Attention: Parallel Subspaces at Constant Cost
- **Core message**: Splitting d_model = 512 into h = 8 heads of d_k = d_v = 64 lets the Transformer attend jointly to distinct subspaces without exceeding single-head cost.
- **Content**:
  - Learned Linear Projections: Instead of running one 512-dim attention function, project Q, K, and V h times with learned matrices W_i^Q, W_i^K, W_i^V into reduced dimensions d_k = d_v = d_model / h = 64.
  - Joint Subspace Fusion: Run Scaled Dot-Product Attention in parallel across all 8 heads, concatenate the outputs back to 512 dims, and apply final projection W^O.
  - Compute Parity Insight: Because each head operates in a reduced dimension (64 instead of 512), total computational cost stays similar to single-head attention at full dimensionality.
- **Mathematical content**: \mathrm{MultiHead}(Q, K, V) = \mathrm{Concat}(\mathrm{head}_1, \dots, \mathrm{head}_h)W^O ; \mathrm{head}_i = \mathrm{Attention}(QW_i^Q, KW_i^K, VW_i^V)
- **Motion suggestion**: Morph Pair 2 (arrives from P05 `morph-sdpa-unit` into primary head inside the parallel array) and Morph Pair 3 (P06 → P07 `morph-qkv-anchor` Q/K/V routing bar moves to top of P07); parallel heads enter together to visualize simultaneous execution.
- **Fact IDs**: F004, F007, F023

#### Slide 07 - Three Uses of Attention Across the Architecture

- **Audience move**: Knows how Multi-Head Attention works internally → sees the exact three places it wires Encoder and Decoder together and how causal masking preserves auto-regression
- **Relationships**: Parallel `contrast` across three distinct attention routing topologies sharing the same Q/K/V engine (`membership`: Encoder Self-Attention, Masked Decoder Self-Attention, Encoder-Decoder Cross-Attention)
- **Composition**: Open three-bay architectural triptych separated by thin vertical blueprint rules (no enclosed boxy cards); top header carries the shared Q/K/V anchor bar; each bay pairs a bespoke schematic token-connection graph (bidirectional full mesh vs. lower-triangular causal mask with −∞ barrier vs. cross-layer decoder-to-encoder fan) above crisp Q/K/V source routing tags and role summary.
- **Title**: Three Uses of Attention: Routing Q, K, and V
- **Core message**: One Multi-Head Attention engine serves three distinct wiring roles simply by changing where Queries, Keys, and Values originate — and applying a causal mask.
- **Content**:
  - 1. Encoder Self-Attention: Q, K, and V all come from the previous encoder layer; every position in the encoder attends freely to all positions in the previous layer.
  - 2. Masked Decoder Self-Attention: Q, K, and V come from the previous decoder layer; illegal rightward connections are masked out (−∞ before softmax) to prevent leftward information flow and preserve auto-regressive generation.
  - 3. Encoder-Decoder Cross-Attention: Queries Q come from the previous decoder layer while Keys K and Values V come from the final encoder output — letting every decoder position attend over all input positions.
- **Motion suggestion**: Morph Pair 3 (arrives from P06 `morph-qkv-anchor`); three bays appear cleanly in sequence; interactive click trigger (`trigger_shape`) on the Causal Mask badge reveals/emphasizes the −∞ blocked future-token region in Bay 2.
- **Fact IDs**: F024

#### Slide 08 - Position-wise FFN & Sinusoidal Positional Encoding

- **Audience move**: Understands pure attention routing → sees how non-linear token-wise transformation (FFN) and sequence order (sinusoidal waves) complete the recurrence-free layer
- **Relationships**: Two complementary sub-layer mechanisms (`contrast` / `membership`): top band covers per-position non-linear processing (FFN 512→2048→512), bottom band covers injecting sequence order via geometric sinusoidal wavelengths (2π to 10000·2π)
- **Composition**: Two-band horizontal blueprint plate divided by a clean mid-canvas cyanotype hairline — Upper band pairs the native OMML FFN equation on left with a crisp bottleneck expansion schematic (512 → ReLU 2048 → 512) on right; Lower band pairs the dual native OMML sin/cos PE equations on left with a multi-wavelength sinusoidal wave plate (short 2π to long 10000·2π cycles) and relative-offset note on right.
- **Title**: Position-wise FFN & Sinusoidal Positional Encoding
- **Core message**: Identical per-position MLPs supply non-linear depth (d_ff = 2048), while multi-scale sinusoids inject order so any fixed offset k is a linear transformation.
- **Content**:
  - Position-wise FFN: Applied identically and independently to every token position — two linear transforms with a ReLU between them expanding width 4× from d_model = 512 to d_ff = 2048 and back to 512.
  - Sinusoidal Positional Encoding: With no recurrence or convolution, fixed sin/cos waves across dimension index i inject absolute and relative token positions into the embeddings.
  - Geometric Wavelength Progression: Wavelengths span a geometric progression from 2π to 10000·2π; for any fixed offset k, PE(pos + k) is a linear function of PE(pos), aiding relative-position learning and sequence extrapolation.
  - Empirical Parity: Learned positional embeddings achieved nearly identical results, so sinusoids were chosen for extrapolation potential without added learned parameters.
- **Mathematical content**: \mathrm{FFN}(x) = \max(0, xW_1 + b_1)W_2 + b_2 ; PE_{(pos, 2i)} = \sin\left(\frac{pos}{10000^{2i / d_{\mathrm{model}}}}\right) ; PE_{(pos, 2i+1)} = \cos\left(\frac{pos}{10000^{2i / d_{\mathrm{model}}}}\right)
- **Motion suggestion**: Top FFN band and expansion diagram enter first; bottom Positional Encoding equations and multi-frequency wave traces enter second, with emphasis on the linear-offset extrapolation takeaway.
- **Fact IDs**: F004, F008, F016, F025, F026, F029

### Part 3: Complexity, Benchmarks & Training Recipe

#### Slide 09 - Why Self-Attention? Complexity Analysis (Paper Table 1)

- **Audience move**: Appreciates the Transformer's design intuitively → verifies its theoretical superiority across all three computational criteria from Paper Table 1
- **Relationships**: Four layer types (`contrast`: Self-Attention, Recurrent, Convolutional, Self-Attention Restricted) evaluated across three complexity criteria (Complexity per Layer, Sequential Operations, Maximum Path Length)
- **Composition**: Dominant wide native blueprint engineering table spanning the upper two-thirds of the sheet (`table-1-complexity`), highlighting the Self-Attention row in luminous amber-gold (`O(1)` sequential ops and `O(1)` max path length); lower band holds three open takeaway columns decoding compute speed (`n < d`), full parallelism, and long-range gradient paths.
- **Title**: Why Self-Attention? Complexity Analysis (Table 1)
- **Core message**: Self-attention is the only unrestricted layer combining O(1) sequential operations with O(1) maximum path length between any two positions.
- **Content**:
  - Table 1 (4 layer types × 3 metrics):
    - Self-Attention: Complexity O(n²·d) | Sequential Ops O(1) | Max Path Length O(1)
    - Recurrent: Complexity O(n·d²) | Sequential Ops O(n) | Max Path Length O(n)
    - Convolutional (kernel k): Complexity O(k·n·d²) | Sequential Ops O(1) | Max Path Length O(log_k n)
    - Self-Attention (restricted window r): Complexity O(r·n·d) | Sequential Ops O(1) | Max Path Length O(n/r)
  - Faster When n < d: For typical machine translation sentences encoded with BPE or word-piece vocabularies, n < d holds, making self-attention faster per layer than recurrence.
  - Constant Path Length: Shorter paths between forward and backward signals make learning long-range dependencies substantially easier — O(1) beats O(log_k n) and O(n).
- **Visualization**: `table-1-complexity` (`table/comparison_matrix` — Paper Table 1 comparing all 4 layer types across 3 exact metrics)
- **Native-ready**: `table-1-complexity=yes`
- **Motion suggestion**: Native Table 1 enters cleanly; targeted emphasis highlights the Self-Attention O(1) advantage callout strip at bottom.
- **Fact IDs**: F009, F030

#### Slide 10 - WMT 2014 Machine Translation Benchmarks (Table 2)

- **Audience move**: Sees theoretical O(1) advantages → confirms decisive empirical SOTA on both WMT 2014 English-to-German and English-to-French translation benchmarks
- **Relationships**: Dual ranked performance `contrast` comparing Transformer (base & big) against prior single models and ensembles on WMT 2014 EN-DE (8 models) and WMT 2014 EN-FR (9 models)
- **Composition**: Twin side-by-side native horizontal bar chart plates (`wmt14-ende-bleu` left, `wmt14-enfr-bleu` right) on open blueprint axes — prior models in cyanotype blue, Transformer Base in luminous cyan, Transformer Big highlighted in warm amber-gold — anchored by a top-right headline badge (`28.4 BLEU` / `+2.04 vs best ensemble`) and bottom benchmark synthesis note.
- **Title**: WMT 2014 Translation Results: Surpassing Prior Ensembles
- **Core message**: A single Transformer Big model achieves 28.4 BLEU on EN-DE (>2 BLEU above prior ensembles) and a new single-model SOTA of 41.8 BLEU on EN-FR.
- **Content**:
  - WMT 2014 EN-DE (newstest2014 BLEU): ByteNet 23.75 · GNMT+RL 24.6 · ConvS2S 25.16 · MoE 26.03 · GNMT+RL Ensemble 26.30 · ConvS2S Ensemble 26.36 · Transformer (base) 27.3 · Transformer (big) 28.4.
  - WMT 2014 EN-FR (newstest2014 BLEU): Transformer (base) 38.1 · Deep-Att+PosUnk 39.2 · GNMT+RL 39.92 · Deep-Att Ensemble 40.4 · ConvS2S 40.46 · MoE 40.56 · GNMT+RL Ensemble 41.16 · ConvS2S Ensemble 41.29 · Transformer (big) 41.8.
  - Headline Breakthrough: Even Transformer Base (27.3) outperforms every prior EN-DE single model and ensemble; Transformer Big pushes EN-DE >2 BLEU past the best ensemble and sets a 41.8 single-model EN-FR record.
- **Visualization**: `wmt14-ende-bleu` (`chart/horizontal_bar_chart`, 8 models from F010); `wmt14-enfr-bleu` (`chart/horizontal_bar_chart`, 9 models from F011)
- **Native-ready**: `wmt14-ende-bleu=yes; wmt14-enfr-bleu=yes`
- **Motion suggestion**: Both benchmark charts enter side-by-side; emphasis pulse on the Transformer Big 28.4 / 41.8 breakthrough badge (`morph-hero-284`), establishing Morph Pair 4 into P11.
- **Fact IDs**: F010, F011, F012

#### Slide 11 - Compute Efficiency: Quality per Training FLOP

- **Audience move**: Knows Transformer wins on BLEU → appreciates the order-of-magnitude compute savings (20×–54× fewer FLOPs than prior ensembles)
- **Relationships**: Two-variable `contrast` plotting WMT 2014 EN-DE BLEU (y-axis) against log10(Training FLOPs) (x-axis) across 7 models with reported FLOPs, contrasting Prior SOTA/Ensembles against the Transformer Pareto frontier
- **Composition**: Breathing focal data plate — left 64% native XY scatter plot (`ende-bleu-vs-log-flops`) showing log10(FLOPs) on x (18.2 to 20.5) and EN-DE BLEU on y (24 to 29), visually exposing Transformer Base and Big dominating the upper-left frontier; right 32% quiet analytical margin holding the Morphed `28.4 BLEU` anchor badge and three high-contrast efficiency ratios derived strictly from Table 2.
- **Title**: Compute Efficiency: Higher BLEU at a Fraction of the FLOPs
- **Core message**: Transformer Base outperforms every prior EN-DE ensemble using 3.3×10¹⁸ FLOPs — over 23× less compute than ConvS2S Ensemble and 54× less than GNMT+RL Ensemble.
- **Content**:
  - Exact Table 2 EN-DE Data Points (BLEU vs. Training FLOPs, log10 scale):
    - Transformer (base): 27.3 BLEU @ 3.3×10¹⁸ FLOPs (log10 = 18.52)
    - Transformer (big): 28.4 BLEU @ 2.3×10¹⁹ FLOPs (log10 = 19.36)
    - ConvS2S: 25.16 BLEU @ 9.6×10¹⁸ FLOPs (log10 = 18.98)
    - MoE: 26.03 BLEU @ 2.0×10¹⁹ FLOPs (log10 = 19.30)
    - GNMT+RL: 24.60 BLEU @ 2.3×10¹⁹ FLOPs (log10 = 19.36)
    - ConvS2S Ensemble: 26.36 BLEU @ 7.7×10¹⁹ FLOPs (log10 = 19.89)
    - GNMT+RL Ensemble: 26.30 BLEU @ 1.8×10²⁰ FLOPs (log10 = 20.26)
  - Frontier Insight 1: At equal compute to single GNMT+RL (2.3×10¹⁹ FLOPs), Transformer Big gains +3.8 BLEU (28.4 vs. 24.6).
  - Frontier Insight 2: Prior EN-FR ensembles required up to 1.1–1.2×10²¹ FLOPs; Transformer Big reached 41.8 BLEU in just 3.5 days on 8 P100 GPUs.
- **Visualization**: `ende-bleu-vs-log-flops` (`chart/scatter_chart`, 2 series: Prior SOTA & Ensembles vs. Transformer Base & Big, exact F010 coordinates)
- **Native-ready**: `ende-bleu-vs-log-flops=yes`
- **Motion suggestion**: Morph Pair 4 (arrives from P10 `morph-hero-284` into top-right frontier KPI anchor); scatter plot enters, followed by emphasis on the Pareto-dominance efficiency callouts.
- **Fact IDs**: F010, F011, F012, F014

#### Slide 12 - Training Recipe & Inverse-Sqrt Warmup Schedule

- **Audience move**: Impressed by 12-hour / 3.5-day training speed → obtains the exact reproducible training recipe (corpora, 8× P100 hardware, Adam schedule, dropout, and label smoothing)
- **Relationships**: `order` learning-rate trajectory (linear 4,000-step warmup followed by inverse-sqrt decay) paired with `membership` of four engineering recipe pillars (Data, Hardware/Time, Optimizer, Regularization)
- **Composition**: Left 54% analytical curve plate — native OMML `lrate` equation at top above a crisp native line chart (`adam-lr-schedule`) plotting the exact analytical learning rate across steps 0 to 100,000 (peaking at step 4,000, ~6.99×10⁻⁴ for d_model=512); right 42% structured cyanotype specification ledger organized into four crisp open-ruled rows with `tabler-outline` icons (Data, 8× P100 Hardware, Adam Optimizer, Regularization).
- **Title**: Training Recipe: 8× P100 GPUs & the Noam LR Schedule
- **Core message**: A single 8-GPU P100 node trains Base in 12 hours and Big in 3.5 days using Adam, a 4,000-step linear warmup, residual dropout, and 0.1 label smoothing.
- **Content**:
  - Learning Rate Schedule (d_model = 512, warmup = 4,000): Ramps linearly for 4,000 steps to peak 0.00070, then decays proportionally to step⁻⁰·⁵ across 100,000 steps (Base) or 300,000 steps (Big).
  - Training Corpora & Batching: EN-DE ~4.5M sentence pairs (~37,000 shared BPE tokens); EN-FR 36M sentences (32,000 word-piece tokens); batches of ~25,000 source + ~25,000 target tokens.
  - Hardware & Wall-Clock Time: One machine with 8 NVIDIA P100 GPUs — Base: 0.4 s/step × 100,000 steps ≈ 12 hours; Big: 1.0 s/step × 300,000 steps ≈ 3.5 days.
  - Optimizer & Regularization: Adam (β₁ = 0.9, β₂ = 0.98, ε = 10⁻⁹); residual dropout P_drop = 0.1 (0.3 for big EN-FR); label smoothing ε_ls = 0.1.
- **Mathematical content**: \mathrm{lrate} = d_{\mathrm{model}}^{-0.5} \cdot \min\left(\mathrm{step\_num}^{-0.5},\ \mathrm{step\_num} \cdot \mathrm{warmup\_steps}^{-1.5}\right)
- **Visualization**: `adam-lr-schedule` (`chart/line_chart`, exact computed values of F027 formula at d_model=512, warmup=4000 across steps 0..100k, plotted in ×10⁻⁴ units)
- **Native-ready**: `adam-lr-schedule=yes`
- **Motion suggestion**: LR formula and native schedule curve appear first; right-hand recipe rows enter cleanly; emphasis highlights the 4,000-step warmup peak annotation.
- **Fact IDs**: F013, F014, F015, F027

### Part 4: Ablations, Generalization & Lasting Legacy

#### Slide 13 - Architectural Ablations & Constituency Parsing

- **Audience move**: Wonders which Transformer design choices truly matter and whether it generalizes beyond translation → reviews the paper's five core ablation takeaways plus strong WSJ Section 23 parsing F1
- **Relationships**: Five component ablation outcomes (`membership` / `contrast` on head count, d_k, scale, dropout, and positional encoding) juxtaposed with a two-regime generalization `contrast` on WSJ Section 23 constituency parsing (91.3 vs. 92.7 F1)
- **Composition**: Asymmetric 58/38 plate — Left 58% holds an open architectural engineering ledger of 5 ruled ablation rows with semantic status glyphs (negative red / positive green / neutral cyan); Right 38% houses a clean native column chart (`wsj-parsing-f1`) comparing 4-layer Transformer F1 on WSJ-only (91.3) vs. Semi-supervised (92.7), with an explicit axis note (scale 88–95).
- **Title**: Ablations & Generalization Beyond Translation
- **Core message**: Multi-head diversity, adequate key width d_k, scale, and dropout all drive quality — and a 4-layer Transformer generalizes directly to constituency parsing (92.7 F1).
- **Content**:
  - Ablation 1 — Head Count (h): Single-head attention is 0.9 BLEU worse than the best multi-head setting (and too many heads also degrades quality).
  - Ablation 2 — Key Dimension (d_k): Reducing d_k hurts translation quality, suggesting compatibility scoring benefits from richer projection width.
  - Ablation 3 — Model Scale: Bigger models consistently yield better quality (echoed by Base 65M → Big 213M).
  - Ablation 4 — Dropout Regularization: Dropout is very helpful in avoiding over-fitting across sub-layers.
  - Ablation 5 — Positional Encoding: Learned positional embeddings produce nearly identical results to fixed sinusoidal encodings.
  - English Constituency Parsing (WSJ Section 23): With minimal task-specific tuning, a 4-layer Transformer scores 91.3 F1 trained on WSJ only and 92.7 F1 semi-supervised.
- **Visualization**: `wsj-parsing-f1` (`chart/column_chart`, 2 bars: WSJ-only 91.3 vs. Semi-supervised 92.7, explicit y-axis 88–95)
- **Native-ready**: `wsj-parsing-f1=yes`
- **Motion suggestion**: Ablation ledger reveals cleanly alongside the WSJ parsing column chart; targeted emphasis on the 92.7 F1 semi-supervised bar and the −0.9 BLEU single-head ablation finding.
- **Fact IDs**: F016, F017

#### Slide 14 - Legacy: Nine Years of Transformer Foundations (2017–2026)

- **Audience move**: Understands the 2017 paper in isolation → grasps its historic citation magnitude (>250,000) and cross-modal expansion from NLP to vision, image synthesis, and video
- **Relationships**: Chronological lineage `order` (2017 → 2018 → 2021 → 2024 → 2026) anchored by a top hero citation metric (>250,000 citations, top 10 most-cited 21st-century papers) and author diaspora note
- **Composition**: Hero metric header band (`250,000+` citations in academic serif amber-gold alongside top-10 21st-century provenance) above a sweeping full-width horizontal cyanotype engineering timeline track with alternating/staggered milestone nodes (2017 Transformer → 2018 BERT & GPT → 2021 ViT & DALL-E → 2024 Stable Diffusion 3 & Sora) and a quiet bottom-strip author diaspora note.
- **Title**: Lasting Legacy: From Translation Paper to Universal Backbone
- **Core message**: Cited over 250,000 times as of 2026, the Transformer escaped machine translation to become the shared architecture of language, vision, and generative video.
- **Content**:
  - Hero Metric: >250,000 citations (as of 2026) — ranked among the top ten most-cited scientific papers of the 21st century.
  - 2017 — Transformer (NeurIPS): Pure attention Encoder-Decoder for machine translation (Vaswani et al., Google).
  - 2018 — Language Foundation Era: BERT (encoder-based representation) and the GPT series (decoder-based generative pre-training).
  - 2021 — Cross-Modal Leap: Vision Transformer (ViT) brings attention to image patches; DALL-E brings autoregressive text-to-image synthesis.
  - 2024 — Diffusion & Video Scale: Stable Diffusion 3 and Sora adopt Transformer backbones for high-fidelity image and video generation.
  - Author Diaspora: All eight Google co-authors subsequently left Google to join leading AI organizations or found startups across the ecosystem.
- **Motion suggestion**: Hero citation metric anchors first; horizontal timeline track wipes/draws left-to-right with milestone nodes stepping across 2017 → 2018 → 2021 → 2024; emphasis pulse on the 250,000+ citation callout.
- **Fact IDs**: F001, F002, F018, F019, F021

#### Slide 15 - Closing Blueprint: Three Enduring Architectural Principles

- **Audience move**: Holds the full 15-sheet walkthrough → leaves with three durable architectural principles and direct archival citation access to arXiv:1706.03762
- **Relationships**: Three parallel synthesis principles (`membership`: Parallelism via O(1) paths · Multi-Subspace Attention · Compute-Efficient Scaling) resolving the entire deck's thesis
- **Closing impact**: Binding takeaway — "Pure attention turned sequence modeling from a serial O(n) chain into an O(1) parallel engine — proving that parallelism, multi-subspace geometry, and clean scaling beat architectural complexity." Recommended composition: quiet architectural echo of `cover_transformer_blueprint.jpg` veiled under a deep Prussian-Navy drafting scrim, with three crisp unboxed principle pillars on left/center and an archival paper citation plate + arXiv hyperlink on the right/bottom.
- **Composition**: Quiet architectural blueprint finale — subtle veiled backdrop of `cover_transformer_blueprint.jpg` echoing P01; clean asymmetric synthesis zone presenting the three enduring design lessons with amber drafting numerals (`01`, `02`, `03`), anchored by a crisp archival reference block linking to `https://arxiv.org/abs/1706.03762`.
- **Title**: Three Enduring Principles of Attention Is All You Need
- **Core message**: Removing recurrence was not a shortcut — it aligned sequence modeling with parallel hardware, constant-length gradient paths, and scalable compute.
- **Content**:
  - 01 · Constant-Path Parallelism: Replacing O(n) sequential recurrence with O(1) self-attention unlocked massive GPU parallelism and direct long-range credit assignment.
  - 02 · Multi-Subspace Geometry: Scaling dot products by 1/√d_k and splitting width across h parallel heads delivered richer representations at full-dimension compute parity.
  - 03 · Compute-Efficient Scaling: Surpassing ensembles with 20×–54× fewer FLOPs in 3.5 days on 8 P100 GPUs set the scaling blueprint for modern foundation models.
  - Archival Citation: Vaswani et al., "Attention Is All You Need", NeurIPS 2017 · arXiv:1706.03762 (v1 June 2017 · v7 Aug 2023) · Read on arXiv.
- **Images**: `cover_transformer_blueprint.jpg` — low-opacity veiled architectural closing echo (`adaptive`)
- **Hyperlinks**: `arXiv:1706.03762` → `https://arxiv.org/abs/1706.03762`
- **Motion suggestion**: Quiet closing resolve — principles settle sequentially (`01` → `02` → `03`), followed by archival citation block; no flashy exit.
- **Fact IDs**: F001, F002, F003, F009, F012, F014, F018

## X. Speaker Notes Requirements

- **Generation**: enabled
- **Filename**: match each SVG filename under `notes/`
- **Content**: Grounded in each final SVG slide; patient, conversational technical explainer register that defines notation before equations, highlights why each architectural choice works, explains chart/table takeaways aloud, and signposts transitions cleanly across all 15 sheets without contradicting on-slide facts.
- **Total duration**: 20–25 minutes (approx. 1.5 minutes per sheet)
- **Notes style**: conversational
- **Presentation purpose**: Explain the Transformer architecture and its core attention mechanisms step by step, prove its complexity and compute-efficiency breakthroughs with paper benchmarks, and trace its lasting impact across modern AI
