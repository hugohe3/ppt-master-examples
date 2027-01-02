# 01_cover

Welcome to this technical deep dive into Attention Is All You Need, published by Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan Gomez, Lukasz Kaiser, and Illia Polosukhin at Google for the thirty-first NeurIPS conference in December 2017, and first posted on arXiv as 1706.03762 in June 2017. In a playful nod to the Beatles song All You Need Is Love, the authors proposed the Transformer, the first sequence transduction architecture built entirely on attention mechanisms without recurrence or convolutions. Over the next fifteen slides, we will trace why recurrence hit a wall, walk through the Transformer architecture and attention mathematics, evaluate the WMT 2014 benchmarks and training efficiency, and examine the ablations and legacy that launched modern foundation models.

---

# 02_toc

Our walkthrough unfolds in four acts. First, we diagnose the sequential bottleneck of recurrent neural networks and unpack Table 1's complexity analysis. Second, we dissect the six-layer encoder and decoder architecture, scaled dot-product attention, multi-head projections, and sinusoidal positional encodings. Third, we review the exact training recipe on eight NVIDIA P100 GPUs and the WMT 2014 translation and compute efficiency breakthroughs. Finally, we examine the paper's ablations, its generalization to English constituency parsing, and the multi-modal lineage that followed.

---

# 03_recurrence_bottleneck

To understand why the Transformer mattered, consider how prior sequence models processed language. Recurrent layers such as LSTMs and GRUs compute each hidden state as a function of the previous hidden state and the current token, forcing order n sequential operations and an order n maximum path length between distant tokens. That inherent sequential dependency prevents parallelization across time steps within a training example and limits batch sizes on long sequences. Self-attention flips this geometry completely: every output token attends directly to every input token in a single parallel matrix operation, reducing both sequential operations and maximum path length to constant order one. As Table 1 summarizes, self-attention carries order n squared d per-layer complexity compared with order n d squared for recurrence and order k n d squared for convolutions, meaning self-attention is actually faster per layer than recurrence whenever sequence length n is smaller than representation dimension d — which is the typical regime for subword byte-pair and word-piece translation.

---

# 04_section_architecture

With the complexity motivation established, Act Two opens the blueprint of the Transformer itself. Over the next four slides, we will trace how the six-layer encoder and decoder stack operates, why scaling dot products by one over the square root of d k prevents gradient collapse, how eight parallel attention heads operate in three distinct routing roles, and how sinusoidal waves encode token order without any recurrent state.

---

# 05_transformer_architecture

Here is the complete macro-architecture from Figure 1 of the paper. Both the encoder on the left and the decoder on the right consist of a stack of six identical layers with a uniform output dimension of d model equal to 512 across every embedding and sub-layer. Each encoder layer pairs a multi-head self-attention sub-layer with a position-wise feed-forward network expanding to inner dimension d f f equal to 2048 via ReLU. The decoder inserts a third sub-layer in the middle — encoder-decoder cross-attention — which pulls keys and values from the top of the encoder stack while drawing queries from the masked decoder self-attention below. Every sub-layer is wrapped in a residual connection followed by layer normalization, written as LayerNorm of x plus Sublayer of x, yielding about 65 million parameters in the Base configuration and about 213 million in the Big model.

---

# 06_scaled_dot_product

Zooming inside each attention block brings us to Scaled Dot-Product Attention. Given packed matrices of queries Q, keys K, and values V, the model computes Q times K transpose, scales the dot products by one over the square root of d k, optionally applies a future-masking minus-infinity bias inside the decoder, passes the scores through softmax, and multiplies by V. Why is that scaling factor essential? When query and key components have zero mean and unit variance, their dot product has variance d k — sixty-four in the Base model. Without dividing by the square root of sixty-four, large dot-product magnitudes push softmax into flat saturated regions with vanishing gradients, stalling optimization. Scaling restores unit variance so gradients stay active, giving dot-product attention the same theoretical complexity as additive attention while running far faster through optimized matrix multiplication kernels.

---

# 07_multihead_attention

Rather than running a single attention function at full 512-dimensional width, the authors project Q, K, and V through h equal to eight learned linear projections into 64-dimensional subspaces, run scaled dot-product attention in parallel on each head, concatenate the results, and project back through W O. Because each head operates in a reduced dimension of d model divided by h, the total computational cost stays similar to single-head full-dimension attention while letting different heads attend jointly to distinct syntactic and semantic subspaces. Across the full architecture, this single module plays three roles: encoder self-attention where all keys, queries, and values come from the previous encoder layer; masked decoder self-attention that blocks leftward flow from future positions to preserve auto-regression; and encoder-decoder cross-attention where decoder queries attend over the full encoder memory.

---

# 08_positional_encoding

Because the Transformer contains neither recurrence nor convolutions, the network needs an explicit way to know token order. The authors add deterministic sinusoidal positional encodings directly to the input and output embeddings, pairing sine on even dimensions with cosine on odd dimensions so wavelengths form a geometric progression from two pi to ten thousand times two pi across the 512 channels. Notice the highlighted fixed offset k equal to eight on the wave plot: for any fixed offset k, the encoding at position plus k can be expressed as a linear transformation of the encoding at position, which the authors hypothesized helps the model learn relative positions and potentially extrapolate to sequences longer than those seen during training. In ablations, learned positional embeddings produced nearly identical accuracy, so sinusoids won for requiring zero extra parameters.

---

# 09_section_benchmarks

Now that the mathematical machinery is clear, Act Three turns from design to empirical proof. Next, we examine the exact training recipe on a single eight-GPU machine, compare WMT 2014 English-to-German and English-to-French BLEU scores against prior state-of-the-art ensembles, and plot accuracy directly against training FLOPs.

---

# 10_training_recipe

Training the Transformer relied on a remarkably lean, reproducible setup. On WMT 2014 English-to-German, the authors used about four point five million sentence pairs with a shared 37,000-token byte-pair vocabulary; on English-to-French, they trained on thirty-six million sentences with a 32,000 word-piece vocabulary, packing roughly 25,000 source and 25,000 target tokens into every batch. Optimization used Adam with beta one equal to zero point nine, beta two equal to zero point nine eight, and epsilon equal to ten to the minus nine, driven by the Noam schedule plotted on the left: learning rate climbs linearly over four thousand warmup steps to a peak near seven times ten to the minus four, then decays as the inverse square root of step count. Residual dropout of zero point one — raised to zero point three for Big English-to-French — plus label smoothing of zero point one prevented overfitting. Remarkably, on one machine with eight NVIDIA P100 GPUs, the 65-million-parameter Base model finished 100,000 steps in just twelve hours, and the 213-million-parameter Big model finished 300,000 steps in three point five days.

---

# 11_wmt14_results

The WMT 2014 translation results in Table 2 decisively overturned prior recurrent and convolutional benchmarks. On English-to-German newstest2014, plotted on the left, Transformer Base alone reached 27.3 BLEU, already surpassing every previous single model and ensemble including ConvS2S Ensemble at 26.36 and GNMT plus RL Ensemble at 26.30. Transformer Big then pushed the mark to 28.4 BLEU, improving over the best prior results including ensembles by more than two full BLEU points. On the much larger English-to-French benchmark on the right, Transformer Big set a new single-model state of the art of 41.8 BLEU, outperforming both the ConvS2S Ensemble at 41.29 and the GNMT plus RL Ensemble at 41.16 without ensembling a single extra checkpoint.

---

# 12_compute_efficiency

Even more striking than raw BLEU is the compute frontier shown here, plotting WMT 2014 English-to-German BLEU against log base ten of training FLOPs. Transformer Base occupies the far upper-left corner at just 3.3 times ten to the eighteen FLOPs — roughly fifty-five times less training compute than the GNMT plus RL Ensemble at 1.8 times ten to the twenty FLOPs — while beating it by a full BLEU point. Transformer Big achieves 28.4 BLEU at 2.3 times ten to the nineteen FLOPs, more than three times cheaper than ConvS2S Ensemble yet over two BLEU higher. A similar gap holds on English-to-French, where prior ensembles consumed up to 1.2 times ten to the twenty-one FLOPs, whereas Transformer Big achieved 41.8 BLEU in three point five days on eight P100 GPUs.

---

# 13_ablations_parsing

Table 3's systematic ablations on the left verify that each architectural piece pulls its weight. Collapsing to a single attention head loses zero point nine BLEU relative to the best eight-head setting, while shrinking key dimension d k degrades compatibility scoring. Bigger models consistently improve accuracy, dropout proves crucial against overfitting, and learned positional embeddings perform nearly identically to sinusoids. On the right, the authors test whether pure attention generalizes beyond translation to English constituency parsing on Wall Street Journal Section 23. Despite strict tree-structure output constraints and minimal task-specific tuning, a four-layer Transformer scores 91.3 F1 trained on WSJ alone and 92.7 F1 in a semi-supervised setting, matching or surpassing specialized recurrent parsers.

---

# 14_legacy_lineage

Few research papers have reshaped a field as completely as Attention Is All You Need. As of 2026, the paper has accumulated more than 250,000 citations, placing it among the top ten most-cited scientific papers of the twenty-first century, while all eight co-authors eventually left Google to join other companies or found startups. Looking across the lineage timeline, removing sequential recurrence created a modality-agnostic building block: in 2018 BERT and the GPT series adapted encoder-only and decoder-only Transformers for language pretraining; in 2021 Vision Transformer and DALL-E brought attention directly to image patches and text-to-image synthesis; and by 2024 Stable Diffusion 3 and Sora extended Transformer backbones to high-resolution diffusion imagery and video generation.

---

# 15_ending_legacy

To close, the Transformer endured for three interlocking engineering reasons. Constant order-one path length made long-range context directly addressable; eliminating sequential recurrence unlocked massive GPU parallelism at orders of magnitude lower compute; and casting inputs as unified token sequences let one clean architecture scale across language, vision, and video. Almost a decade after its 2017 NeurIPS debut, attention remains the foundational engine of modern AI. Thank you for joining this walkthrough.
