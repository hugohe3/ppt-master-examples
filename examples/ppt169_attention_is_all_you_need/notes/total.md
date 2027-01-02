# 01_cover

Welcome to our technical walkthrough of Attention Is All You Need, published by eight Google researchers at the thirty-first NeurIPS conference in December 2017 and first posted to arXiv on June twelfth, 2017. In a deliberate nod to the Beatles song All You Need Is Love, Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan Gomez, Lukasz Kaiser, and Illia Polosukhin proposed a radical architectural claim: sequence transduction does not need recurrence or convolutions at all. By building an encoder-decoder blueprint purely around self-attention, their Transformer reached twenty-eight point four BLEU on WMT 2014 English to German, more than two points above every prior model and ensemble, and forty-one point eight BLEU on English to French in just three and a half days on eight P100 GPUs.

---

# 02_roadmap

Before diving into equations, let us orient around the four acts of the paper, each directly clickable from this roadmap if you revisit the deck as a study reference. We start in Act One with the sequential bottleneck of recurrent networks and Paper Table One's asymptotic complexity proof. In Act Two we step inside the six-layer encoder-decoder stack, unpacking scaled dot-product attention, multi-head projections, autoregressive causal masking, position-wise feed-forward layers, and sinusoidal positional encoding. Act Three turns to the Noam training recipe, WMT 2014 translation benchmarks, and the training FLOPs Pareto frontier. Finally, Act Four examines verified ablations, parsing generalization, and how this 2017 blueprint became the backbone of modern artificial intelligence.

---

# 03_recurrence_bottleneck

Why did sequence modeling need a new blueprint in 2017? Recurrent architectures like LSTMs and GRUs factor computation sequentially along token positions, producing hidden state h_t as a function of h_{t-1} and input x_t. That strict step-by-step chain prevents parallelization within a single training example and stretches the path between distant tokens across O(n) steps, making long-range dependencies hard to preserve. Convolutional alternatives such as ByteNet and ConvS2S recovered parallel layer execution, yet still required O(log base k of n) stacked layers for distant words to interact. The Transformer removes both recurrence and convolutions, allowing every position to exchange information directly in one parallel matrix operation with constant O(1) sequential operations and O(1) path length.

---

# 04_complexity_table

Paper Table One makes that engineering trade-off precise across four layer families. Self-attention requires O(n squared times d) operations per layer, O(1) sequential operations, and an O(1) maximum path length between any two positions. Recurrent layers demand O(n times d squared) computation per layer, O(n) sequential steps, and O(n) path length, while convolutional layers of kernel width k require O(k times n times d squared) computation and O(log base k of n) path length. Crucially, in machine translation using byte-pair or word-piece vocabularies, sentence length n is typically much smaller than the representation dimension d of five hundred and twelve, so self-attention is actually faster per layer than recurrence in practice. And for extremely long sequences, restricting attention to a local window of size r lowers cost to O(r times n times d) with a bounded path length of O(n over r).

---

# 05_architecture_overview

Now let us step inside the full encoder-decoder blueprint. Both the encoder and decoder consist of six identical stacked layers sharing a uniform interface of d_model equal to five hundred and twelve in the Base model, or one thousand twenty-four in Transformer Big. Each encoder layer contains two sub-layers: multi-head self-attention followed by a position-wise feed-forward network. Each decoder layer inserts a third sub-layer in between—encoder-decoder cross-attention that lets decoder queries read the encoder's output keys and values—while masking its own self-attention to preserve autoregressive decoding. Every sub-layer is wrapped inside a residual skip connection and layer normalization, LayerNorm of x plus Sublayer of x, producing roughly sixty-five million parameters for Base and two hundred thirteen million for Big.

---

# 06_scaled_dot_product

Zooming into the shared computational engine across all three attention sites brings us to Scaled Dot-Product Attention. Given query matrix Q and key matrix K of dimension d_k alongside value matrix V of dimension d_v, we compute the dot products of queries with keys, divide by the square root of d_k, optionally apply a mask, pass through softmax to obtain attention weights, and multiply by V. Why is that one over square root of d_k factor essential? When the components of q and k are independent random variables with mean zero and variance one, their dot product grows to variance d_k, which is sixty-four per head in the Base model. Without scaling, those large magnitudes push softmax into flat saturation regions with vanishingly small gradients; dividing by the square root of d_k restores unit variance and keeps learning crisp.

---

# 07_multi_head_attention

Rather than running a single attention function across the full five-hundred-twelve-dimensional representation, the Transformer projects queries, keys, and values linearly h times into parallel subspaces—eight heads of dimension sixty-four in the Base configuration, or sixteen heads of sixty-four in Transformer Big. Each head computes scaled dot-product attention independently, after which all head outputs are concatenated back to five hundred and twelve dimensions and mixed by the output projection matrix W to the O. This design stops a single attention distribution from averaging away distinct syntactic and positional relationships. Even better, because each head operates in a reduced dimension d_k equal to d_model divided by h, the total computational cost of multi-head attention stays virtually identical to single-head attention at full dimensionality.

---

# 08_three_attention_modes

The architecture deploys multi-head attention in three distinct roles. In encoder self-attention, queries, keys, and values all originate from the previous encoder layer, letting every source token attend bidirectionally across the entire sentence. In encoder-decoder cross-attention, queries come from the previous decoder layer while keys and values arrive from the encoder output, allowing every target position to align over the whole source memory. In masked decoder self-attention, we must prevent leftward information flow so position i can never peek at future positions greater than i during parallel training. Clicking the inspector control reveals the upper-triangular causal mask matrix: adding negative infinity to illegal future logits before softmax forces their attention weights cleanly to zero while preserving full GPU parallelism across target tokens.

---

# 09_ffn_positional_encoding

Two additional mechanisms complete the layer anatomy. First, every encoder and decoder layer ends with a position-wise feed-forward network—two linear transformations around a ReLU activation, applied identically and independently at each token position, expanding width fourfold to two thousand forty-eight in Base and four thousand ninety-six in Big. Second, because self-attention contains no recurrence or convolution, the model injects token order by adding sinusoidal positional encodings to the embeddings. Even dimensions use sine and odd dimensions use cosine across wavelengths forming a geometric progression from two pi to ten thousand times two pi. Crucially, for any fixed offset k, the encoding at pos plus k is a linear function of the encoding at pos, aiding relative-position learning and extrapolation while matching learned positional embeddings in empirical quality.

---

# 10_training_recipe

Turning to Act Three, the paper's training recipe is remarkably clean and resource-modest by modern standards. The authors trained on WMT 2014 English to German with roughly four point five million sentence pairs using a shared byte-pair vocabulary of about thirty-seven thousand tokens, and English to French with thirty-six million sentences and a thirty-two thousand word-piece vocabulary, grouping batches of roughly twenty-five thousand source and twenty-five thousand target tokens. Optimization used Adam with beta one equal to zero point nine, beta two equal to zero point nine eight, and epsilon ten to the minus nine, coupled with residual dropout of zero point one, raised to zero point three for Big English-French, and label smoothing of zero point one. The iconic Noam schedule ramps the learning rate linearly over four thousand warmup steps to a peak near six point nine nine times ten to the minus four before decaying with the inverse square root of step count, finishing Base in twelve hours and Big in three point five days on a single machine with eight NVIDIA P100 GPUs.

---

# 11_wmt_benchmarks

Those architectural and optimization choices delivered sweeping gains across both WMT 2014 translation benchmarks on newstest2014. On English to German, Transformer Base reached twenty-seven point three BLEU—already beating every prior single model and ensemble—while Transformer Big climbed to twenty-eight point four BLEU, surpassing the best previously reported ConvS2S ensemble of twenty-six point three six by more than two full BLEU points. On the much larger English to French benchmark, Transformer Base scored thirty-eight point one and Transformer Big established a new single-model state of the art of forty-one point eight BLEU, outperforming even massive recurrent and convolutional ensembles such as GNMT plus RL at forty-one point one six and ConvS2S ensemble at forty-one point two nine after just three and a half days of training.

---

# 12_flops_pareto

Quality alone only tells half the story; the compute Pareto plot reveals the true paradigm shift. Plotting WMT 2014 English to German BLEU against log base ten training FLOPs places both Transformer models far into the upper-left efficiency frontier. Transformer Base achieved twenty-seven point three BLEU using just three point three times ten to the eighteen FLOPs—roughly fifty-four times fewer FLOPs than the GNMT plus RL ensemble at one point eight times ten to the twenty and twenty-three times fewer than the ConvS2S ensemble at seven point seven times ten to the nineteen, while scoring higher than both. Transformer Big used two point three times ten to the nineteen FLOPs, matching the compute cost of a single GNMT plus RL model while outperforming it by three point eight BLEU. Meanwhile, prior English to French single models consumed over ten to the twenty FLOPs and ensembles exceeded ten to the twenty-one.

---

# 13_ablations_generalization

In Act Four, the authors systematically tested which architectural ingredients matter most. Collapsing multi-head attention down to a single head loses zero point nine BLEU relative to the best multi-head setting, while scaling from Base at sixty-five million parameters to Big at two hundred thirteen million adds one point one BLEU on English to German and three point seven BLEU on English to French. Their broader Table Three ablations confirm that reducing key dimension d_k hurts compatibility quality, bigger models consistently win, residual dropout helps curb overfitting, and learned positional embeddings perform nearly identically to sinusoids. To test generalization beyond translation, a four-layer Transformer trained on Wall Street Journal Section twenty-three English constituency parsing reached ninety-one point three F1 with WSJ-only supervision and ninety-two point seven F1 in the semi-supervised setting with minimal task-specific tuning.

---

# 14_legacy_impact

Stepping back from the 2017 benchmarks, few architecture papers have reshaped computer science as deeply. By 2026, Attention Is All You Need had surpassed two hundred fifty thousand citations, placing it among the top ten most-cited scientific papers of the twenty-first century. The core self-attention blueprint rapidly crossed every modality: powering BERT and the GPT series starting in 2018, expanding into Vision Transformers and DALL-E in 2021, and underpinning modern diffusion-transformer media models such as Stable Diffusion 3 and Sora in 2024. Remarkably, all eight original Google authors eventually moved on to lead pioneering AI laboratories or found startups advancing the wave their blueprint launched.

---

# 15_closing_synthesis

To close, three durable engineering principles explain why attention truly was all we needed. First, trading sequential recurrence for O(1) parallel depth turned modern GPU clusters into an exponential scaling engine, delivering state-of-the-art translation in twelve hours to three and a half days. Second, constant-path multi-head routing let every token attend directly to any other across complementary subspaces. Third, a clean, uniform residual stack proved simple enough to generalize seamlessly from machine translation to syntactic parsing, vision, image synthesis, and video generation. For complete proofs and appendix tables, click the primary arXiv link to read revision seven of paper 1706.03762 directly, or jump back to the roadmap to revisit any section.
