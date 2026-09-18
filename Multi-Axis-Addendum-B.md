# Multi-Axis Addendum B — Topic-Space Evaluation Framework

This page documents the **multi-axis evaluation battery** the
project uses to defend a methodological claim that is otherwise
fragile: *the topic space is useful as an intermediate
representation*.

The claim is fragile because a one-shot linear-probe comparison —
"is theta as discriminative as the raw spectrum?" — almost always
answers **no**. A topic basis is a `K`-dim compression with a
multinomial likelihood; the raw spectrum is `B`-dim. The unfair
comparison **conflates compression with semantic structure**.

The fair comparison is theta against **other K-dim compressions**
on the same task panel, evaluated along **multiple
methodologically-distinct axes**. Each axis answers a different
question. A representation that wins on most axes is genuinely
useful; a representation that wins on one axis but loses on five
others is over-fitted to that single test.

The Addendum B framework defines twelve axes, labelled **B-1**
through **B-12**. The project ships at least one builder per axis
and pools the results in the offline-validation surface.

> **B vs F axis disambiguation (added 2026-05-14).** This wiki page
> defines a **wiki-side B-1..B-12** taxonomy that originated in the
> cycle-100s evaluation battery (linear probe, rate-distortion,
> topic-routed classifier, mutual information, embedded baseline,
> seed stability, USGS alignment, cross-scene transfer, anomaly,
> spatial coherence, endmember, LLM tea-leaves). The companion
> manuscript at `github.com/fsantibanezleal/CAOS_LDA_HSI_Paper`
> defines a **paper-side F-1..F-12 Framework axes** taxonomy
> (classification, coherence, seed stability, capacity, band-mask,
> cross-method, topic-label, Hungarian, HIDSAG preproc, cross-scene
> transfer, rate-distortion, external baseline). The two frameworks
> are **distinct**; they share three concepts (seed stability,
> rate-distortion, cross-scene transfer) but assign them different
> ordinals. Wiki readers should use the B-N taxonomy below; paper
> readers should use F-N from the manuscript Section III.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 460" role="img" aria-label="multi-axis Addendum B framework">
  <style>
    .ttl { font: 600 14px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .ax  { fill: rgba(31,119,180,0.18); stroke: rgba(31,119,180,1); stroke-width: 1.4; rx: 6; }
    .ax2 { fill: rgba(40,160,80,0.18); stroke: rgba(40,160,80,1); stroke-width: 1.4; rx: 6; }
    .ax3 { fill: rgba(255,127,14,0.18); stroke: rgba(255,127,14,1); stroke-width: 1.4; rx: 6; }
    .ax4 { fill: rgba(214,39,40,0.18); stroke: rgba(214,39,40,1); stroke-width: 1.4; rx: 6; }
    .arr { fill: none; stroke: currentColor; stroke-width: 1; opacity: 0.45; marker-end: url(#aa); }
  </style>
  <defs>
    <marker id="aa" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 Z" fill="currentColor" opacity="0.6"/>
    </marker>
  </defs>
  <text class="ttl" x="380" y="22" text-anchor="middle">Twelve evaluation axes — what each one asks</text>

  <g transform="translate(40,50)">
    <rect class="ax" x="0"   y="0"  width="160" height="60"/>
    <text class="lbl" x="80"  y="22" text-anchor="middle">B-1 Linear probe</text>
    <text class="sub" x="80"  y="40" text-anchor="middle">θ vs PCA-K, NMF-K, ICA-K,</text>
    <text class="sub" x="80"  y="54" text-anchor="middle">AE-K, CAE-K, β-VAE-K</text>

    <rect class="ax" x="180" y="0"  width="160" height="60"/>
    <text class="lbl" x="260" y="22" text-anchor="middle">B-2 Rate-distortion</text>
    <text class="sub" x="260" y="40" text-anchor="middle">RMSE on held-out,</text>
    <text class="sub" x="260" y="54" text-anchor="middle">K ∈ {4..16}</text>

    <rect class="ax" x="360" y="0"  width="160" height="60"/>
    <text class="lbl" x="440" y="22" text-anchor="middle">B-3 Topic-routed clf</text>
    <text class="sub" x="440" y="40" text-anchor="middle">θ as gate vs raw, vs flat θ</text>

    <rect class="ax" x="540" y="0"  width="160" height="60"/>
    <text class="lbl" x="620" y="22" text-anchor="middle">B-4 Mutual information</text>
    <text class="sub" x="620" y="40" text-anchor="middle">MI(θ; label) per K-dim</text>
    <text class="sub" x="620" y="54" text-anchor="middle">compression</text>

    <rect class="ax2" x="0"   y="80" width="160" height="60"/>
    <text class="lbl" x="80"  y="102" text-anchor="middle">B-5 Embedded baseline</text>
    <text class="sub" x="80"  y="120" text-anchor="middle">[θ | PCA-K] concat vs PCA</text>

    <rect class="ax2" x="180" y="80" width="160" height="60"/>
    <text class="lbl" x="260" y="102" text-anchor="middle">B-6 Seed stability</text>
    <text class="sub" x="260" y="120" text-anchor="middle">Hungarian + Procrustes,</text>
    <text class="sub" x="260" y="134" text-anchor="middle">N ∈ {7, 15} seeds</text>

    <rect class="ax2" x="360" y="80" width="160" height="60"/>
    <text class="lbl" x="440" y="102" text-anchor="middle">B-7 USGS library</text>
    <text class="sub" x="440" y="120" text-anchor="middle">topic ↔ AVIRIS-1997</text>
    <text class="sub" x="440" y="134" text-anchor="middle">spectral library cosine</text>

    <rect class="ax2" x="540" y="80" width="160" height="60"/>
    <text class="lbl" x="620" y="102" text-anchor="middle">B-8 Cross-scene</text>
    <text class="sub" x="620" y="120" text-anchor="middle">fit on A, infer on B,</text>
    <text class="sub" x="620" y="134" text-anchor="middle">on common 224-band grid</text>

    <rect class="ax3" x="0"   y="160" width="160" height="60"/>
    <text class="lbl" x="80"  y="182" text-anchor="middle">B-9 Anomaly</text>
    <text class="sub" x="80"  y="200" text-anchor="middle">recon NLL ↔ misclass</text>
    <text class="sub" x="80"  y="214" text-anchor="middle">Spearman ρ</text>

    <rect class="ax3" x="180" y="160" width="160" height="60"/>
    <text class="lbl" x="260" y="182" text-anchor="middle">B-10 Spatial coherence</text>
    <text class="sub" x="260" y="200" text-anchor="middle">Moran I, Geary C,</text>
    <text class="sub" x="260" y="214" text-anchor="middle">BDE on θ_k</text>

    <rect class="ax3" x="360" y="160" width="160" height="60"/>
    <text class="lbl" x="440" y="182" text-anchor="middle">B-11 Endmember</text>
    <text class="sub" x="440" y="200" text-anchor="middle">NFINDR + ATGP fair</text>
    <text class="sub" x="440" y="214" text-anchor="middle">baseline vs LDA topics</text>

    <rect class="ax4" x="540" y="160" width="160" height="60"/>
    <text class="lbl" x="620" y="182" text-anchor="middle">B-12 LLM tea-leaves</text>
    <text class="sub" x="620" y="200" text-anchor="middle">word-intrusion + label</text>
    <text class="sub" x="620" y="214" text-anchor="middle">via Anthropic Claude</text>
  </g>

  <text class="sub" x="380" y="305" text-anchor="middle">Blue = downstream. Green = robustness / transfer / external. Orange = HSI-credibility. Red = automated interpretability.</text>

  <g transform="translate(60,335)">
    <text class="lbl" x="0" y="14">P0 (required to defend the framework):</text>
    <text class="sub" x="0" y="32">B-1 linear probe · B-2 rate-distortion · B-3 topic-routed · B-4 mutual information.</text>
    <text class="lbl" x="0" y="56">P1 (story-completing):</text>
    <text class="sub" x="0" y="74">B-5 embedded baseline · B-6 seed stability · B-7 USGS library · B-8 cross-scene.</text>
    <text class="lbl" x="0" y="98">P2 (HSI-credibility):</text>
    <text class="sub" x="0" y="116">B-9 anomaly · B-10 spatial coherence · B-11 endmember baseline.</text>
    <text class="lbl" x="0" y="140">P3 (automated interpretability):</text>
    <text class="sub" x="0" y="158">B-12 LLM tea-leaves (gated by ANTHROPIC_API_KEY).</text>
  </g>
</svg>
```

Each axis is defined operationally below. For headline numbers see
[Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks).

## 1. B-1 — Linear Probe Panel

**Question**: at the same `K`, does theta linearly separate the
labels as well as PCA-K, NMF-K, ICA-K, dense-AE-K, CAE-1D-K,
CAE-2D-K, CAE-3D-K, β-VAE-K?

**Method**: 5-fold StratifiedKFold logistic regression on each
representation. Reports macro-F1, accuracy, balanced-accuracy with
bootstrap CI95, plus Wilcoxon-Holm + Cliff's δ pairwise vs theta.

**Builder**: `build_linear_probe_panel.py`. Auto-discovers every
representation under `data/local/representations/<method>/` and
runs the panel for it.

**Headline finding**: theta loses to ICA-10 on **every labelled
scene** in macro-F1. The fair-baseline question is therefore
answered honestly — theta as a flat classification feature is
dominated by other K-dim compressions, **and that is exactly why
the multi-axis battery is necessary**: the topic basis must justify
itself on the other axes (B-2 reconstruction, B-3 gating,
interpretability, stability), not on direct linear classification.

**Per-class precision / recall (c243, paper-side)**: the paper repo
ships per-class P/R/F1 tables for the topic-routed-hard classifier
under the canonical fit
(`CAOS_LDA_HSI_Paper/supplementary/journal/per_class_pr_table.tex`,
generated by `figures/source/build_per_class_pr_table.py`).
Macro F1 per scene:

- Indian Pines  → 0.244  (16 classes)
- Salinas       → 0.339  (16)
- Salinas-A     → 0.331  (11)
- Pavia U       → 0.251  (9)
- KSC           → **0.025** (13)
- Botswana      → 0.284  (14)

The KSC breakdown is the most informative: 12 of 13 classes carry
F1 < 0.05 — the canonical basis is genuinely unaligned to the KSC
label set rather than weakly aligned on a few classes. This is
consistent with the band-fragile result reported in
[Bayesian-Method-Comparison §10](Bayesian-Method-Comparison.md#10-robustness-under-band-restriction-cycle-127).

## 2. B-2 — Rate-Distortion Curve

**Question**: at varying `K`, how does the per-pixel reconstruction
RMSE compare across LDA, NMF, PCA on the band-frequency
doc-term matrix?

**Method**: 80/20 train/test split. Fit LDA, NMF, PCA at `K ∈ {4,
6, 8, 10, 12, 16}` on the train set; report RMSE on the test set
plus the perplexity of LDA only.

**Builder**: `build_rate_distortion_curve.py`.

**Headline finding**: PCA wins reconstruction RMSE at every K (it
is the L2-optimal compressor by definition). NMF a close second.
LDA last because it optimises a multinomial likelihood, not L2
RMSE. This is exactly the expected picture.

The point of B-2 is **honest framing**: anyone claiming LDA is good
at reconstruction is wrong. LDA is good at *interpretable*
compression where the reconstruction objective is the wrong
yardstick.

## 3. B-3 — Topic-Routed Classifier

**Question**: does theta as a **gate** over per-topic specialists
beat raw_logistic and theta_logistic?

**Method**: train per-topic logistic regressions on the **raw
spectrum** with `sample_weight = theta_d(k)`; at test time the
prediction is the soft mixture

```
P(y | x) = Σ_k θ_k(x) · P_k(y | x)
```

Compare against `raw_logistic`, `pca_K_logistic`, `theta_logistic`,
and `topic_routed_hard` (use the dominant-topic specialist only).

**Builder**: `build_topic_routed_classifier.py`.

**Headline finding**: `topic_routed_soft` matches or beats
`raw_logistic` on 5 of 6 labelled scenes (ties within 0.001 on Salinas-A and Botswana), while `theta_logistic`
loses by 30-50 percentage points everywhere:

| Scene | topic_routed_soft | raw_logistic | theta_logistic |
|---|---|---|---|
| Indian Pines | **0.839** | 0.833 | 0.368 |
| Salinas | **0.954** (tie) | 0.951 | 0.618 |
| Salinas-A | 0.996 | **0.997** | 0.728 |
| Pavia U | 0.819 (hard 0.834) | 0.805 | 0.663 |
| KSC | **0.921** | 0.914 | 0.574 |
| Botswana | **0.962** (tie) | 0.962 | 0.562 |

The pattern: theta as a **gate** over per-topic specialists on raw
spectra adds value beyond raw_logistic; theta as a **flat feature**
is dominated by raw_logistic by design.

### 3.1 B-3 follow-up — Can Any Deep Encoder Replace θ As The Gate?

The topic-routed result raised an obvious follow-up: **is it the
Dirichlet simplex constraint that θ enjoys, or just the K-dim
compression?** If the latter, then any K-dim encoder projected
onto a simplex via softmax should gate just as well as θ.

**Builder**: `build_topic_routed_deep_gate.py` (cycle 51). It runs
the same per-topic specialist sample-weight training, but with
`gate_d(k)` substituted for `θ_d(k)`, where the gate is one of:

- `theta_routed` — original LDA topic mixture (Dirichlet simplex
  natively)
- `pca_8_routed` — PCA-8 latents softmaxed onto a simplex
- `cae_1d_8_routed` — CAE-1D latent vectors softmaxed onto a
  simplex
- `beta_vae_8_routed` — β-VAE-8 latent means softmaxed onto a
  simplex
- `raw_logistic` — flat baseline (no gating)

Output: `data/derived/topic_routed_deep_gate/<scene>.json`,
served at `/api/topic-routed-deep-gate/{scene_id}`.

**Frequentist headline**: deep gates underperform θ_routed on every
scene; raw_logistic wins on most scenes.

**Bayesian-decisive headline** (identified hierarchical posterior on
150 obs at 4 chains × (1000 + 1000) draws; see
[Bayesian-Method-Comparison §2.5](./Bayesian-Method-Comparison.md)):

- `raw_logistic` (mean macro-F1 0.816) dominates every gate (P ≥ 0.999;
  raw − θ_routed = +0.042 [+0.028, +0.055])
- `theta_routed` (0.774) dominates every deep gate (P ≥ 0.999)
- The three deep gates sit within 0.014 of each other (0.736 to 0.750)

**Operational read**: θ's gating advantage comes from the structural
Dirichlet simplex constraint LDA imposes (sparse, basis-aligned,
low-effective-rank), not from K-dim compression alone. Softmax
projects deep latents onto a simplex *geometrically* but not
*structurally* — the gating mechanism does not transfer. Do not
try to replace θ with a deep encoder in topic-routed classifiers;
the Bayesian evidence against the substitution is decisive.

This matters for the multi-axis framework: if you want a non-θ
K-dim representation, use it as a **flat readout** in B-1 / B-4
where deep latents do compete favourably with θ on some scenes —
but **not** as a gate.

### 3.2 B-3 second follow-up — Family-wise neural-topic-model comparison (cycles 61–63)

The B-3 follow-up of §3.1 keeps the gating mechanism fixed (per-topic
specialists on the raw spectrum) and varies the gate `g(x)`. A
complementary question runs in the opposite direction: keep the
**clustering / readout machinery** fixed (KMeans on `θ`, plus c_v
coherence on `\phi` top-15) and vary the **topic model** that
produces `(\theta, \phi)`. Three families compete on the canonical
220-per-class stratified sample:

- **LDA** (gensim `LdaMulticore`) — symmetric Dirichlet prior,
  collapsed-Gibbs posterior, `(K \times V)` topic-word matrix.
- **ProdLDA** (Pyro, Srivastava-Sutton 2017) — Gaussian prior on
  latent `z`, softmax composition `\theta = \mathrm{softmax}(z)`,
  product-of-experts decoder, free `(K \times V)` topic-word matrix.
- **ETM** (Dieng-Ruiz-Blei 2020) — same encoder as ProdLDA but
  decoder factored through learned word embeddings:
  `\beta = \mathrm{softmax}(\rho \alpha^\top)` with
  `\rho \in \mathbb{R}^{V \times E}` and `\alpha \in \mathbb{R}^{K \times E}`,
  `E = 64` in this project.

**Builders**:
- [`build_neural_topic_models.py`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/data-pipeline/build_neural_topic_models.py) v0.2 (cycles 0+59+60) — fits ProdLDA + ETM at the canonical seed and writes
  `data/derived/topic_variants/<variant>/<scene>.json` with `\theta`,
  `\phi`, top-30 words per topic, and (cycle 60+) per-document
  `downstream_kmeans_vs_label`.
- [`build_neural_topic_comparison.py`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/data-pipeline/build_neural_topic_comparison.py) v0.2 (cycles 61+62) — head-to-head LDA / ProdLDA / ETM at the
  canonical seed; computes KMeans-vs-label ARI and c_v coherence
  on top-15 words. Output: `data/derived/neural_topic_comparison/<scene>.json`,
  endpoint `/api/neural-topic-comparison/{scene}`.
- [`build_neural_topic_seed_stability.py`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/data-pipeline/build_neural_topic_seed_stability.py) v0.1 (cycle 63) — N=5 seed sweep for ProdLDA + ETM, with mean
  / std / min / max aggregates. Output:
  `data/derived/neural_topic_seed_stability/<scene>.json`, endpoint
  `/api/neural-topic-seed-stability/{scene}`.

**Headline findings** (single-card surfacing on Benchmarks):

```math
\begin{aligned}
\text{ARI vs label} \;&\Rightarrow\; \text{LDA wins 4/6} \,>\, \text{ETM wins 1/6 (Pavia U)} \,>\, \text{ProdLDA wins 1/6 (KSC)} \\
\text{c\_v top-15} \;&\Rightarrow\; \text{ProdLDA wins 6/6} \,>\, \text{ETM, LDA each 0/6} \\
\text{ARI head-to-head N=5} \;&\Rightarrow\; \text{ETM} > \text{ProdLDA on all 6 scenes}
\end{aligned}
```

The **coherence-vs-discriminability tradeoff** is exposed
decisively across N=5 seeds with σ ≤ 0.03 ARI: ProdLDA's
free-form `(K × V)` topic-word matrix learns internally tight
(high c_v) topics that do not align with class structure;
LDA's symmetric Dirichlet prior gives less coherent but more
class-aligned `\theta`; ETM's low-rank `\rho \alpha^\top`
decoder is the safe middle.

**Operational rule** (visible in the Benchmarks card):

| Downstream task | Recommended topic family |
|---|---|
| Class clustering / inference | LDA (or neural fallback when LDA collapses on a scene like KSC) |
| Interpretability cards / topic-vocabulary tables | ProdLDA for higher c_v |
| Both axes matter / safe middle | ETM |

**Why this matters for the framework**: B-3 originally asked
whether `\theta` from canonical LDA is a useful gate. The §3.1
follow-up answered "yes — and no deep encoder can replace it"
(softmaxed deep latents fail the structural simplex test). The
§3.2 follow-up answers a different question — "does any neural
topic-model variant beat canonical LDA on θ-as-output quality?"
— and the honest answer is "**LDA is hard to beat** on
discriminability, but ETM is competitive on coherence-aware
tasks and is the right pick when LDA collapses." The two B-3
follow-ups together stake out the **boundary of θ's
methodological territory**: cycle 51+54 establish that the
*mechanism* (Dirichlet simplex gate) is irreplaceable, while
cycle 61–63 establish that the *implementation* (canonical LDA
on band-frequency tokens) is robust but has known failure modes
that neural variants address.

## 4. B-4 — Mutual Information

**Question**: how much information does each K-dim compression
carry about the label?

**Method**: per-feature `MI(z_k; y)` via
`sklearn.feature_selection.mutual_info_classif` for the labelled
classification task; per-target `MI(z_k; y_continuous)` via
`mutual_info_regression` for HIDSAG geochemistry.

**Builder**: `build_mutual_information.py`.

**Headline finding**: per-feature MI distribution is the right
discriminative signal (the joint MI clipped to label entropy
saturates once `K ≥ 6`). The full MI table per scene per method per
feature is surfaced via `/api/mutual-information/{scene_id}`. On
HIDSAG the result is concrete: PORPHYRY-Bt(%) max_topic_MI = 0.553,
MINERAL2-Illite = 0.375, MINERAL1-Pyrite = 0.239 — the topic basis
carries discriminative MI on geochemistry targets where bulk
spectra are weakly correlated.

## 5. B-5 — Embedded Baseline

**Question**: does the concatenation `[theta | pca_K]` add value
over `pca_K` alone? If yes, theta carries information PCA does not.

**Method**: 5-fold StratifiedKFold logistic on raw / theta / pca_K
/ `[theta | pca_K]`. Wilcoxon-Holm + Cliff's δ on the
`(concat, pca_K)` pair.

**Builder**: `build_embedded_baseline.py`.

**Honest finding**: on Indian Pines the concat wins +0.018 F1
(small effect, Cliff δ = +0.280). On the other 5 scenes the concat
is essentially tied with pca_K (Δ ≤ +0.001). Wilcoxon p-values are
all 1.0 due to the small fold count. Conclusion: the **gating**
mechanism (B-3) is what helps; the **flat concat** does not.

## 6. B-6 — Seed Stability

**Question**: is the representation reproducible across pseudo-
random initialisations of the algorithm?

**Method**: refit the representation `N` times with different
seeds. For LDA: Hungarian-matched cosine on `phi`. For deep
methods: pairwise cluster ARI of K-means(latent) + Procrustes
distance.

**Builders**: `build_topic_stability.py`,
`build_deep_seed_stability.py`,
`build_classical_seed_stability.py`.

**Headline finding**: PCA = ICA (deterministic, 1.000) > LDA
(0.97-0.99) > NMF (0.67-1.00) > CAE-2D > CAE-1D > CAE-3D > dense-AE
> β-VAE (0.18-0.89). See
[Seed Stability](Seed-Stability-and-Reproducibility) for the full
discussion.

### 6.5 B-6 follow-up — K-sweep model-selection observatory (cycle 107)

The single-K seed stability above answers "given K, is the fit
reproducible?". The K-sweep observatory shipped in cycle 107 answers
the harder companion question: "what K should we have picked?".

The builder `build_lda_sweep.py` evaluates K ∈ {4, 6, 8, 10, 12, 16}
× 5 seeds against the canonical V1 band-frequency / Q=8 corpus on the
6 labelled scenes. Per-K aggregates: `perplexity_test_mean ± std`,
`npmi_mean`, `topic_diversity_mean`, `matched_cosine_mean` (Hungarian-
aligned across seeds, identical metric to B-6), `matched_cosine_min`.
A composite recommendation `recommended_K` picks the K that maximises
`(-perplexity_test_norm) + npmi_mean + matched_cosine_mean`, with
`perplexity_test_norm` rescaled to [0, 1] over the K grid before
negation. Exposed at `/api/lda-sweep/{scene}` (see
[Backend Architecture and Payloads §13.14b](Backend-Architecture-and-Payloads))
and visualised in the Workspace `qkexplore` tab.

**Honest framing**: the canonical fit uses
`K = max(4, min(12, n_classes))` per scene, so it caps to K=12 on
scenes with ≥12 classes (Indian Pines, Salinas, KSC, Botswana) and
drops to K=6 on Salinas-A (6 classes) and K=9 on Pavia U (9 classes).
The cap is for inter-scene comparability on the rich-class scenes,
not a mandate of K=12 everywhere. Many scenes have
`recommended_K < canonical_K` (Indian Pines yields
`recommended_K=4`); the composite is an observation, not a mandate.
In practice the composite score `(-perplexity_norm + npmi + matched_cosine)`
decreases monotonically with K on these band-frequency corpora — held-out
perplexity rises and topic stability falls as K grows, while NPMI is roughly
flat — so the argmax lands on the grid floor (K=4) for **all six** scenes.
The recommendation therefore says "smaller K is better-supported here," not
that K=4 is individually optimal per scene. (Earlier, NPMI was NaN on four
scenes, which made `recommended_K` a max-of-NaN fall-through; that builder bug
is fixed and the values above are now genuine argmaxes.)
See [Web App Workflow and GUI §13.2](Web-App-Workflow-and-GUI)
for the c107 paragraph and [Mathematical Background §22](Mathematical-Background)
for the formal multi-seed estimators.

## 7. B-7 — USGS Spectral Library Alignment

**Question**: do the topic basis vectors `phi_k` align with known
mineral / vegetation / artificial spectra in the USGS splib07
AVIRIS-1997 library?

**Method**: cosine similarity between each `phi_k` (interpolated
to the splib07 wavelength grid) and each library spectrum.
Reports per-topic top-20 nearest USGS spectra, best-match-per-
chapter (artificial / coatings / liquids / minerals / organics /
soils / vegetation), top-50 chapter histogram.

**Builder**: `build_topic_to_usgs_v7.py` (replaces the smaller
`build_topic_to_library.py` based on a 13-sample curated subset).

**Honest finding**: topics in the band-frequency LDA fit recover
**broad smooth envelopes** (Orthoclase, Halite, feldspar matches
with cosine ≥ 0.99 on AVIRIS scenes) rather than narrow absorption
features. Pavia U is the most differentiated thanks to the urban
material diversity (plastic, nylon, galvanised metal in artificial
chapter; Butlerite in mineral; Calcite-Muscovite in soils).

## 8. B-8 — Cross-Scene Transfer

**Question**: does the topic basis fitted on scene A carry useful
discriminative structure to scene B?

**Method**: resample the AVIRIS-class scenes (Indian Pines,
Salinas, Salinas-A, KSC, Botswana — Pavia U excluded as ROSIS) to
a common 224-band 400-2500 nm grid. Fit LDA on source A. Compute
theta on target B. Train a 5-fold StratifiedKFold theta-logistic
on B. Report macro-F1.

**Builder**: `build_cross_scene_transfer.py`.

**Headline finding**: **within-scene F1 on the common grid matches
the native-grid B-3 numbers within 0.025** — the resampling itself
is honest. Salinas → Salinas-A = 0.747 is the strongest off-
diagonal (same campaign, overlapping fields explains it). KSC's
collapsed topics neither transfer well (KSC → others ≤ 0.405) nor
receive well (others → KSC ≤ 0.405).

## 9. B-9 — Anomaly Detection

**Question**: does per-document reconstruction error correlate with
classifier misclassification?

**Method**: for LDA, compute the per-document negative log-
likelihood (`-Σ_w doc_w · log((θ_d Φ)_w)`) and the softmax
confidence (`1 - max_k θ_d(k)`). Compute Spearman ρ between each
indicator and theta-logistic misclassification. For deep methods,
substitute the per-document reconstruction RMSE.

**Builders**: `build_topic_anomaly.py`, `build_deep_anomaly.py`.

**Headline finding for LDA**: reconstruction NLL is the more
reliable indicator (positive ρ on every scene: Pavia U +0.306,
Salinas-A +0.298, KSC +0.226, Indian Pines +0.214); softmax
confidence is inconsistent.

**Surprising finding for deep methods**: ρ is **mostly negative**
on every scene for CAE-1D, β-VAE-rmse, β-VAE-kl. Deep encoders
concentrate capacity on rare informative spectra (high recon error)
which the latent then discriminates well. The "high recon = anomaly"
heuristic does **not transfer** to deep nonlinear encoders — see
[Deep Representations § 8](Deep-Representations#8-anomaly-indicators-a-surprising-negative-result).

## 10. B-10 — Continuous Spatial Coherence

**Question**: are the per-topic abundance maps `θ_k` spatially
smooth?

**Method**: Moran's I and Geary's C on the continuous `θ_k(i, j)`
maps with 4-neighbour rook contiguity. Plus Boundary Displacement
Error vs ground-truth class boundaries.

**Builders**: `build_topic_spatial_continuous.py` (220-per-class
sampled basis), `build_topic_spatial_full.py` (full-pixel mask).

**Headline finding**: band-frequency LDA produces spatially-
coherent abundance maps on 5/6 scenes (mean Moran's I: Salinas-A
0.996, Pavia U 0.964, Indian Pines 0.949, Salinas 0.890, Botswana
0.802). KSC's 220-per-class subsampling produces a **misleading**
mean I = 0.064; refitting LDA on the **full** ~5200 KSC labelled
pixels lifts mean I to **0.837** — KSC's "collapse" is a pipeline
artifact of stratified sampling on a sparse-class scene, not a
fundamental data problem.

## 11. B-11 — Endmember Baseline

**Question**: how do LDA topics compare with classical
endmember-extraction methods at the same `K`?

**Method**: NFINDR (Winter 1999) + ATGP (Ren-Chang 2003) endmember
extraction at `K = K_canonical`. Sum-to-one penalised NNLS for
abundance estimation. Per-endmember best-matched LDA topic.

**Builder**: `build_endmember_baseline.py`.

**Honest finding**: NFINDR and LDA at the same K land on the
**same spectral primitives** (topic ↔ endmember cosine 0.92-1.00
typical). The fair-baseline framing against NMF and LDA holds: at
the same K, all three methods recover comparable spectral
structure; their **interpretability** and **downstream gating
utility** (B-3, B-7) are what separates them.

## 12. B-12 — LLM Tea-Leaves

**Question**: can a large language model (Stammbach et al. TACL
2024 protocol) automatically score the coherence of each topic?

**Method**: for each topic and each scene, ask an LLM (Anthropic
`claude-haiku-4-5`) two questions:

1. **Word-intrusion**: given the top-N words of the topic with one
   "intruder" slipped in from a different topic, identify the
   intruder.
2. **Coherent label**: given the top-N words, suggest a short
   scientific label.

Score: per-scene intrusion accuracy + the per-topic label string.

**Builder**: `build_b12_llm_tea_leaves.py`. **Gated by**
`ANTHROPIC_API_KEY` env var. Without the env var the builder
prints a one-line skip and exits 0; the curate pipeline never
breaks on missing B-12 data.

**Status**: builder shipped (PR #80), API + viz wired (PR #82),
deployed; execution deferred to a session where the env var is set.

## 13. The Master-Plan Position

The defensible position the framework supports is, verbatim from
the master plan §B.4:

> A topic model is a learned, interpretable, mixed-membership
> K-dim compression. To establish that the topic space is useful as
> an *intermediate representation*, we report a multi-axis battery:
> coherence, external alignment, downstream readout family
> (direct / routed / embedded / hierarchical / linear-probe /
> **cross-K compression baselines PCA-K / NMF-K / ICA-K / AE-K /
> CAE-K / β-VAE-K**), information-theoretic compression quality,
> transfer, reconstruction quality vs PCA / NMF / AE for the same
> K, interpretability, and robustness. The fair comparison is
> **not theta vs raw** — that conflates compression with semantic
> structure — but theta-vs-other-K-dim-compressions on the same
> task panel.

The Addendum B framework is the operationalisation of this
position. Every claim about the topic basis the project ships is
backed by at least one B-axis with named builder, public endpoint,
and reproducible payload.

## 14. Coverage Status

| Axis | Builder shipped | API endpoint | Headline written |
|---|---|---|---|
| B-1 | ✓ | `/api/linear-probe-panel/{scene}` | ✓ |
| B-2 | ✓ | `/api/rate-distortion-curve/{scene}` | ✓ |
| B-3 | ✓ | `/api/topic-routed-classifier/{scene}` | ✓ |
| B-4 | ✓ | `/api/mutual-information/{scene}` (+ `/hidsag/`) | ✓ |
| B-5 | ✓ | `/api/embedded-baseline/{scene}` | ✓ |
| B-6 | ✓ | `/api/topic-stability/{scene}` (+ `?k_offset=`) | ✓ |
| B-6 (deep) | ✓ | `/api/deep-seed-stability/{scene}?method=` | ✓ |
| B-6 (classical) | ✓ | `/api/classical-seed-stability/{scene}?method=` | ✓ |
| B-7 | ✓ | `/api/topic-to-usgs-v7/{scene}` | ✓ |
| B-8 | ✓ | `/api/cross-scene-transfer` | ✓ |
| B-9 (LDA) | ✓ | `/api/topic-anomaly/{scene}` | ✓ |
| B-9 (deep) | ✓ | `/api/deep-anomaly/{scene}` | ✓ |
| B-10 | ✓ | `/api/topic-spatial-{continuous,full}/{scene}` | ✓ |
| B-11 | ✓ | `/api/endmember-baseline/{scene}` | ✓ |
| B-12 | ✓ | `/api/llm-tea-leaves/{scene}` | gated; pending key |

## 15. Tools And Libraries

| Concern | Tool |
|---|---|
| Logistic / ridge baselines | `sklearn.linear_model.LogisticRegression`, `Ridge`, `BayesianRidge` |
| K-fold splits | `sklearn.model_selection.StratifiedKFold` |
| Bootstrap CI | numpy resampling, `scipy.stats.bootstrap` |
| Wilcoxon-Holm | `scipy.stats.wilcoxon`, manual Holm step-down |
| Cliff's δ | hand-rolled paired-comparison estimator |
| Mutual information | `sklearn.feature_selection.mutual_info_{classif,regression}` |
| Spearman ρ | `scipy.stats.spearmanr` |
| Hungarian | `scipy.optimize.linear_sum_assignment` |
| Procrustes | `scipy.linalg.orthogonal_procrustes` |
| Spatial autocorrelation | hand-rolled Moran's I / Geary's C with 4-neighbour rook |
| Endmember extraction | custom NFINDR + `pysptools.ATGP` |
| Linear unmixing | `scipy.optimize.nnls` with sum-to-one penalty |
| LLM | `anthropic` Python SDK, model `claude-haiku-4-5` |

The combined surface is large (~50 builder modules), but every axis
is independent — adding a new method to the project requires
running it through B-1, B-4, B-6 only, and the rest of the battery
absorbs it via auto-discovery at the next curate run.
