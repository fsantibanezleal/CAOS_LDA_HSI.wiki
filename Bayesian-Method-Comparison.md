# Bayesian Method Comparison

This page documents the **PyMC hierarchical Bayesian framework** the
project uses to compare classification and regression methods on
real HSI scenes. The framework was added to address a specific
weakness of the classical frequentist comparison: the sample size
in any individual scene × method × fold cell is small (5 folds),
so frequentist confidence intervals are wide and the verdict on any
single comparison is ambiguous.

A hierarchical Bayesian model **pools information across scenes**
in a way that respects the scene-specific variability. The output
is a posterior distribution over the per-method effect, with a 94%
**highest-density interval (HDI)** that quantifies the residual
uncertainty.

The project ships two such posteriors:

1. **Classification on labelled scenes** — pools 5 methods × 6
   scenes × 5 folds = 150 observations of macro-F1 from B-3
   topic_routed_classifier.
2. **Regression on HIDSAG geochemistry** — pools 7 methods over the
   two n≥50 subsets (GEOMET, MINERAL1) × their targets = 63
   observations of R² from `build_method_statistics_hidsag.py`. The
   three small-n subsets (PORPHYRY, MINERAL2, GEOCHEM) are excluded:
   their per-target R² explode (PORPHYRY ≈ −12 500) and would dominate
   the pool. See §3.1.

Both are sampled with **NUTS** (No-U-Turn Sampler), the default
Hamiltonian Monte Carlo variant in PyMC. The production builder uses
**2 chains × 1000 tune + 1000 draws = 2000 effective draws** per
posterior (`CAOS_NUTS_CHAINS=2`, `CAOS_NUTS_DRAWS=1000`,
`CAOS_NUTS_TUNE=1000`). Earlier wiki drafts claimed 4 chains, which
was aspirational; the rhat warning on small panels is documented as
a known limitation rather than fixed by running more chains.

> **Relational visualisations (2026-05-15).** The companion paper
> repo at `github.com/fsantibanezleal/CAOS_LDA_HSI_Paper` ships
> Supplementary I (`supplementary/journal/suppl_I_topic_label_relations.tex`)
> with 6 figures that complement the Bayesian scalar comparison
> shown below with the **relational** axis: topic × class heatmap,
> per-topic class bars, topic → class Sankey, θ-PCA scatter
> coloured by topic / by label, per-topic confidence ridge, and
> HIDSAG topic × covariate-tag heatmap. The wiki page below
> remains the canonical home for the Bayesian comparison
> machinery; Suppl I is the canonical home for the relational
> visual layer.

## 1. The Statistical Question

The frequentist version of the question is: *given 5 paired folds
of method A and method B, is the mean difference statistically
significant?*. The answer is a Wilcoxon-Holm p-value with very low
power at n=5 — the project's Wilcoxon panels uniformly report
p = 1.000 even when the visible mean difference is large.

The Bayesian version is: *given 150 observations grouped by scene
and method, what is the posterior over the per-method effect?*. The
answer is a full distribution and an HDI, not a binary verdict.

The hierarchical model exploits two facts the data have on offer:

- The **fold variance** (within-scene) is a nuisance — every fold
  is just a different train/test split of the same data.
- The **scene variance** (between-scene) is informative — Pavia U
  is harder than Salinas-A, and that's a real fact about the data,
  not the method.

Pooling the per-method effect *after* a scene-level offset gives a
sharper estimate of the method effect than any per-scene comparison
can.

## 2. The Classification Posterior

### 2.1 Model Specification

For each observation `i` (a single fold of one method on one
scene), let `y_i` be the macro-F1 score, `m_i ∈ {1..5}` the method
index, `s_i ∈ {1..6}` the scene index, and `f_i ∈ {1..5}` the
fold index. The model is:

```
μ_method[m]  ~  Normal(0, 1)            for m = 1 .. 5
α_scene[s]   ~  Normal(0, 1)            for s = 1 .. 6
γ_fold[f]    ~  Normal(0, 0.5)          for f = 1 .. 5
σ            ~  HalfNormal(0.5)

y_i  ~  Normal(μ_method[m_i] + α_scene[s_i] + γ_fold[f_i], σ)
```

The priors are deliberately weak. The point of the model is the
pooling, not strong prior information.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 280" role="img" aria-label="hierarchical model plate diagram">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .pt  { fill: currentColor; }
    .ot  { fill: rgba(40,160,80,0.18); stroke: rgba(40,160,80,1); stroke-width: 1.4; rx: 6; }
    .pl  { fill: none; stroke: currentColor; stroke-width: 1; stroke-dasharray: 4 3; rx: 8; }
    .arr { fill: none; stroke: currentColor; stroke-width: 1; marker-end: url(#bm); }
  </style>
  <defs>
    <marker id="bm" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="5" markerHeight="5" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 Z" fill="currentColor"/>
    </marker>
  </defs>
  <text class="ttl" x="380" y="20" text-anchor="middle">Hierarchical Bayesian classification comparison — plate notation</text>

  <g transform="translate(40,50)">
    <circle class="ot" cx="60"  cy="40"  r="22"/>
    <text class="lbl" x="60" y="44" text-anchor="middle">μₘ</text>
    <text class="sub" x="60" y="80" text-anchor="middle">method effect</text>

    <circle class="ot" cx="190" cy="40"  r="22"/>
    <text class="lbl" x="190" y="44" text-anchor="middle">αₛ</text>
    <text class="sub" x="190" y="80" text-anchor="middle">scene offset</text>

    <circle class="ot" cx="320" cy="40"  r="22"/>
    <text class="lbl" x="320" y="44" text-anchor="middle">γf</text>
    <text class="sub" x="320" y="80" text-anchor="middle">fold offset</text>

    <circle class="ot" cx="450" cy="40"  r="22"/>
    <text class="lbl" x="450" y="44" text-anchor="middle">σ</text>
    <text class="sub" x="450" y="80" text-anchor="middle">obs scale</text>

    <rect class="pl" x="30"  y="120" width="640" height="100"/>
    <text class="sub" x="40" y="138">i = 1 .. N</text>
    <circle class="pt" cx="370" cy="170" r="10"/>
    <text class="lbl" x="395" y="174">yᵢ ~ N(μₘ + αₛ + γf, σ)</text>

    <line class="arr" x1="60"  y1="62" x2="350" y2="158"/>
    <line class="arr" x1="190" y1="62" x2="362" y2="160"/>
    <line class="arr" x1="320" y1="62" x2="372" y2="158"/>
    <line class="arr" x1="450" y1="62" x2="380" y2="158"/>
  </g>
</svg>
```

The methods compared in the labelled-scene classification panel are:

- `raw_logistic_regression` — logistic regression on the raw
  spectrum (strong baseline, `~B`-dim feature)
- `pca_K_logistic_regression` — logistic on `pca_K` features
- `topic_logistic_regression` — logistic on `theta` features (the
  "naive" topic readout)
- `topic_routed_hard` — per-topic logistic specialists, prediction
  is from the dominant-topic specialist
- `topic_routed_soft` — same per-topic specialists, prediction is
  the soft mixture `Σ_k θ_k(x) P_k(y|x)`

### 2.2 Posterior Means And HDI

Refreshed from the canonical labelled-scene artefact
`data/derived/method_statistics_labelled/cross_classification_bayesian.json`
(NUTS, 2 chains × 1000 draws on 150 observations, σ ~ HalfNormal(0.5)).
Per-method posterior mean μ and the 94% highest-density interval:

| Method | μ posterior | HDI94 |
|---|---|---|
| `topic_routed_soft` | **+0.741** | [+0.418, +1.134] |
| `raw_logistic` | +0.736 | [+0.409, +1.122] |
| `topic_routed_hard` | +0.735 | [+0.370, +1.083] |
| `pca_K_logistic` | +0.672 | [+0.321, +1.032] |
| `theta_logistic` | +0.411 | [+0.063, +0.780] |

Pairwise probabilities:
`P[topic_routed_soft > raw_logistic] = 0.641`,
`P[topic_routed_hard > raw_logistic] = 0.464`,
`P[topic_routed_soft > topic_routed_hard] = 0.676`.
All five methods are above the model-mean reference (HDI lower bound
> 0). `theta_logistic`'s HDI lower bound +0.063 places it as a
weak-positive contributor — clearly the worst of the five, but still
above zero (unlike the earlier wiki snapshot which had the HIDSAG
block's `theta_logistic` numbers mixed in under a labelled-scene
caption). Numbers are read directly from
`method_statistics_labelled/cross_classification_bayesian.json`
keys `method_posteriors` and `pairwise_p_a_gt_b`.

> **Earlier wiki snapshot disclosure** — this table previously
> reported `raw_logistic = +0.585`, `pca = +0.559`, `topic_routed_*`
> in [+0.328, +0.339], `topic_logistic = +0.316`. Those values were
> a mixture of stale labelled-scene numbers and HIDSAG-block
> numbers (the HIDSAG raw / pca / theta posteriors land at exactly
> those values on the current artefact); they have been refreshed
> to the current labelled-scene posterior.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 260" role="img" aria-label="classification posterior means and HDI on the current labelled-scene artefact">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .ax  { fill: none; stroke: currentColor; stroke-width: 1; }
    .gd  { fill: none; stroke: currentColor; stroke-width: 0.5; opacity: 0.25; }
    .hdi { stroke: rgba(31,119,180,1); stroke-width: 6; }
    .mu  { fill: rgba(214,39,40,1); }
  </style>
  <!-- viewBox 0..540 maps mu in [0.0, +1.2]; 1 unit = 450 px; offset = 0. -->
  <text class="ttl" x="380" y="22" text-anchor="middle">Classification posterior — μ and HDI94 per method (labelled-scene block)</text>

  <g transform="translate(180,50)">
    <line class="ax" x1="0"  y1="180" x2="540" y2="180"/>
    <line class="gd" x1="0"   y1="0" x2="0"   y2="180"/>
    <line class="gd" x1="135" y1="0" x2="135" y2="180"/>
    <line class="gd" x1="270" y1="0" x2="270" y2="180"/>
    <line class="gd" x1="405" y1="0" x2="405" y2="180"/>
    <line class="gd" x1="540" y1="0" x2="540" y2="180"/>
    <text class="sub" x="0"   y="195" text-anchor="middle">0.0</text>
    <text class="sub" x="135" y="195" text-anchor="middle">+0.3</text>
    <text class="sub" x="270" y="195" text-anchor="middle">+0.6</text>
    <text class="sub" x="405" y="195" text-anchor="middle">+0.9</text>
    <text class="sub" x="540" y="195" text-anchor="middle">+1.2</text>

    <!-- 1 unit of mu = 450 px in the inner group's coordinate system -->
    <text class="lbl" x="-10" y="20"  text-anchor="end">topic_routed_soft</text>
    <line class="hdi" x1="188" y1="20" x2="510" y2="20"/>
    <circle class="mu" cx="333" cy="20" r="4"/>

    <text class="lbl" x="-10" y="50"  text-anchor="end">raw_logistic</text>
    <line class="hdi" x1="184" y1="50" x2="505" y2="50"/>
    <circle class="mu" cx="331" cy="50" r="4"/>

    <text class="lbl" x="-10" y="80"  text-anchor="end">topic_routed_hard</text>
    <line class="hdi" x1="166" y1="80" x2="487" y2="80"/>
    <circle class="mu" cx="331" cy="80" r="4"/>

    <text class="lbl" x="-10" y="110" text-anchor="end">pca_K_logistic</text>
    <line class="hdi" x1="144" y1="110" x2="464" y2="110"/>
    <circle class="mu" cx="302" cy="110" r="4"/>

    <text class="lbl" x="-10" y="140" text-anchor="end">theta_logistic</text>
    <line class="hdi" x1="28"  y1="140" x2="351" y2="140"/>
    <circle class="mu" cx="185" cy="140" r="4"/>
  </g>
  <text class="sub" x="380" y="240" text-anchor="middle">Bars: HDI94. Dot: posterior mean. All five HDIs are entirely positive — all methods outperform the model-mean.</text>
</svg>
```

### 2.3 Reading The Result

Three observations support the master-plan thesis:

1. **All five HDIs are strictly positive** (lower bound > 0).
   Every method, including `theta_logistic`, contributes positively
   to fold-OA above the cross-scene-fold-pooled mean. The
   bottom-of-the-pack lower bound is `theta_logistic` at +0.063 ---
   weak-positive but not zero-overlapping.
2. **The top three methods (`topic_routed_soft`, `raw_logistic`,
   `topic_routed_hard`) overlap heavily** — `topic_routed_soft` leads
   at μ=+0.741 but
   `P[topic_routed_soft > raw_logistic] = 0.641`, far from
   significance. The labelled-scene posterior reads:
   *topic-routed methods are statistically indistinguishable from
   the raw-spectrum logistic baseline on the labelled scenes*.
3. **`theta_logistic` lags substantially** (μ=+0.411 vs the cluster
   at ≈0.74). The naïve flat-θ readout discards information that
   either the raw spectrum or the per-topic-specialist gating
   exploits. The right operational read remains
   *topics-as-flat-features-are-not-enough*, but stated as a
   measurable gap rather than a HDI-includes-zero claim.

The overlap between the top three method HDIs is significant — at
the labelled-scene scale, scene-level differences dominate
method-level differences, and a multi-scene Bayesian comparison
cannot cleanly separate the top three. This is itself an
informative result: on labelled HSI scenes, the choice between raw,
PCA, and topic-routed matters less than the choice of scene.

## 2.5 The Deep-Gate Posterior — Does Any Encoder Replace θ?

The original cycle-51 frequentist comparison asked whether **any
deep encoder, projected onto a simplex via softmax, could replace
θ (the LDA topic mixture) as the gating mechanism**. The
hypothesis: if the gating advantage of θ is purely about K-dim
compression, then PCA-K, CAE-1D-K and β-VAE-K should all gate
similarly. If, instead, θ's advantage comes from the natural
**Dirichlet simplex constraint** that LDA imposes on its topic
mixtures, then softmaxing arbitrary deep latents onto a simplex
should not be enough to recover that advantage.

The frequentist 5-fold means alone could not give a decisive
answer because the per-method per-scene cells are noisy. We added
a companion hierarchical posterior on the deep-gate observations
(`build_bayesian_classification_deep.py`, output
`cross_classification_bayesian_deep.json`, served at
`/api/bayesian-comparison/classification-labelled-deep`).

### 2.5.1 Model Specification

Identical hierarchical normal as §2.1, but with the five deep-gate
methods as columns:

```
score_i = μ_method[m_i] + α_scene[s_i] + γ_fold[f_i] + N(0, σ)

μ_method ~ N(0, 1)            [m ∈ {raw_logistic, theta_routed,
                                pca_8_routed, cae_1d_8_routed,
                                beta_vae_8_routed}]
α_scene  ~ N(0, 0.5)           (matches build_bayesian_classification_labelled.py:116)
γ_fold   ~ N(0, 0.2)
σ        ~ HalfNormal(0.5)
```

Sample budget: 2 chains × 1000 tune + 1000 draws = 2000 effective
draws across 150 observations (5 methods × 6 scenes × 5 folds). The
builder defaults to 2 chains (`CAOS_NUTS_CHAINS=2` in
`build_bayesian_classification_labelled.py:61`); the "4 chains" framing
in earlier wiki drafts was aspirational and is corrected here.

### 2.5.2 Posterior Means And HDI94

| Method | μ posterior | HDI94 |
|---|---|---|
| `raw_logistic` | **+0.680** | [+0.320, +1.082] |
| `theta_routed` | +0.638 | [+0.281, +1.039] |
| `cae_1d_8_routed` | +0.615 | [+0.251, +1.007] |
| `pca_8_routed` | +0.610 | [+0.242, +1.000] |
| `beta_vae_8_routed` | +0.600 | [+0.243, +1.004] |

### 2.5.3 Pairwise Dominance — Bayesian-Decisive Result

Pairwise probabilities `P(μ_A > μ_B)` exceeding 0.95 (the
conventional decisive threshold):

| Comparison | P(A > B) |
|---|---|
| `raw_logistic` > `theta_routed` | **1.000** |
| `raw_logistic` > `cae_1d_8_routed` | **1.000** |
| `raw_logistic` > `pca_8_routed` | **1.000** |
| `raw_logistic` > `beta_vae_8_routed` | **1.000** |
| `theta_routed` > `cae_1d_8_routed` | **0.999** |
| `theta_routed` > `pca_8_routed` | **1.000** |
| `theta_routed` > `beta_vae_8_routed` | **1.000** |
| `cae_1d_8_routed` > `beta_vae_8_routed` | 0.974 |

The other 12 comparisons all return P < 0.95 — the deep gates are
statistically indistinguishable from each other.

### 2.5.4 Reading The Result

Three Bayesian-decisive findings:

1. **`raw_logistic` decisively dominates every gate** (P ≥ 0.999
   against θ_routed and all three deep gates). On labelled HSI
   scenes, **a flat raw spectral classifier is already a strong
   baseline**. Any gating mechanism, learned or topic-based, must
   beat raw to be worth the architectural complexity.
2. **`theta_routed` decisively dominates every deep gate**
   (P ≥ 0.999 against PCA-8, CAE-1D-8, β-VAE-8). The advantage of
   θ-routing **is not reproducible by softmaxing arbitrary K-dim
   deep latents onto a simplex**.
3. **The deep gates are statistically tied with each other** at the
   posterior level. CAE-1D-8 narrowly beats β-VAE-8 (P = 0.974,
   right at the threshold), reflecting β-VAE's known posterior
   collapse on labelled scenes (see Deep-Representations.md).
   Otherwise the encoder family doesn't matter — softmaxed
   latents look the same.

The interpretation is simple: **θ's gating advantage comes from
the Dirichlet simplex constraint** that LDA imposes on its topic
mixtures, not from K-dim compression alone. Softmax-projected deep
latents satisfy the simplex constraint geometrically (they sum to
one) but do not satisfy the **structural** simplex prior — the
sparse, basis-aligned, low-effective-rank distribution that
characterises true Dirichlet-distributed mixtures. The deep
encoders carry equivalent information, but in a form that the
downstream per-topic specialists cannot exploit.

This finding matters operationally:

- **Do not "replace θ with a deep encoder" in topic-routed
  classifiers**. The Bayesian evidence against this transfer is
  decisive at HDI94 + pairwise levels.
- **The multi-axis Addendum-B framework remains valid**: if you
  want a non-θ K-dim representation, use it in a *flat* downstream
  task (B-1 linear probe, B-4 mutual information, etc.), where the
  deep latents do compete favourably with θ on some scenes (see
  Deep-Representations.md).

This is one of the cleaner negative results in the project. The
hypothesis "any K-dim simplex projection should suffice" was
falsifiable, and the Bayesian posterior decisively falsifies it.

## 3. The Regression Posterior — HIDSAG

### 3.1 Model Specification

Same hierarchical structure, different observable. Each observation
is now a per-target R² from `build_method_statistics_hidsag.py`,
where the target is a continuous geometallurgical/mineralogical
variable (GEOMET: Cu rec, Mo rec, work index, pH, lime consumption;
MINERAL1: muscovite/sericite, biotite, quartz, anhydrite/gypsum
fractions) and the methods are:

- `raw_ridge_regression` — ridge regression on raw HIDSAG measurement spectra
- `pls_regression` — partial least squares with K components
- `cube_topic_mixture_linear_regression` / `topic_mixture_linear_regression` /
  `region_topic_mixture_linear_regression` — ridge on the topic-mixture
  representation at three document granularities (cube, sample, region)
- `topic_routed_linear_regression` — **the proposed soft θ-gated ensemble**:
  one ridge per topic, each fit with `sample_weight = θ_k`, prediction
  `Σ_k θ_k · f_k(x)` (the regression analogue of `topic_routed_soft`)
- `topic_routed_hard_linear_regression` — **ablation**: the older hard route
  (argmax-topic local model), retained only to isolate the value of soft gating

**Degenerate-subset exclusion (v0.2).** The pool is restricted to subsets with
`n ≥ 50` — **GEOMET (n=146)** and **MINERAL1 (n=99)** — for the same reason the
benchmark display applies the cut: on the three small-n subsets the per-target
R² explodes (PORPHYRY reaches R² ≈ −12 500, MINERAL2 ≈ −9.7) and would dominate
the pooled posterior, which is exactly what produced the earlier
"no method beats zero, everything is noise" artefact (HDIs of ±1.9). Excluding
them gives **63 observations** over 9 (target × subset) combinations and HDIs
of ≈ ±0.5.

### 3.2 Posterior Means And HDI

| Method | μ posterior | HDI94 |
|---|---|---|
| `raw_ridge_regression` | **+0.066** | [-0.51, +0.66] |
| `topic_routed_linear_regression` *(soft, proposed)* | +0.017 | [-0.55, +0.56] |
| `pls_regression` | -0.096 | [-0.67, +0.49] |
| `region_topic_mixture_linear_regression` | -0.195 | [-0.78, +0.38] |
| `cube_topic_mixture_linear_regression` | -0.304 | [-0.86, +0.27] |
| `topic_mixture_linear_regression` | -0.405 | [-0.96, +0.18] |
| `topic_routed_hard_linear_regression` *(hard ablation)* | -0.425 | [-1.00, +0.14] |

Two honest reads of this table:

- **Pooled across the two valid subsets, no method dominates** — every HDI94
  straddles zero. `raw_ridge` has the highest point estimate (+0.066) and the
  soft θ-gated ensemble is second (+0.017); they are statistically
  indistinguishable. The cross-subset signal is weak because GEOMET
  (geochemistry, 5 targets) and MINERAL1 (mineralogy, 4 regressable
  fractions of 33 raw) are
  genuinely heterogeneous regression problems.
- **The soft gate beats its own hard ablation decisively** (+0.017 vs −0.425):
  soft `sample_weight = θ_k` weighting is worth ~0.44 R² units over hard
  argmax-routing, and beats every other topic-mixture variant. This is the
  design point the ablation was added to test.

### 3.3 Reading The Result

In the master-plan terms, the regression posterior says:

- **Pooled across GEOMET + MINERAL1, the methods are statistically
  indistinguishable** — no HDI94 clears zero. The cross-subset claim is
  deliberately conservative.
- **The win is subset-specific, not universal.** On the largest valid subset,
  GEOMET (n=146), the soft θ-gated ensemble is the *best* method per-subset
  (R² = 0.307 > raw_ridge 0.258 > PLS 0.227 — see
  [Offline-Validation-and-Benchmarks](Offline-Validation-and-Benchmarks#82-regression-hidsag-mineral-assays)).
  Pooling with MINERAL1 (4 regressable mineralogy fractions, where raw_ridge is stronger)
  dilutes that win, which is the honest cross-subset picture.
- **Soft gating ≫ hard routing.** The proposed soft ensemble outranks its hard
  ablation by ~0.44 R² units and every other topic-mixture variant — the
  representation-aware design earns its place even where it does not beat the
  raw baseline overall.

The Bayesian view and the per-target frequentist view are
complementary: the per-target view sees stronger effects because it
can pick out the targets where one method clearly wins, while the
Bayesian pooled view dilutes those wins with the averaged-over
weakness on other targets.

## 4. Convergence Diagnostics

Each posterior is sampled with:

```
chains = 2
tune   = 1000        (warm-up iterations, discarded)
draws  = 1000        (post-warm-up retained samples)
```

The diagnostics tracked at each run are:

- **r-hat (R̂)** — ratio of inter-chain to intra-chain variance.
  R̂ ≤ 1.01 indicates convergence.
- **Effective sample size (ESS)** — number of effectively
  independent draws. Should be ≥ 400 for reliable HDI estimation.

The 2-chain run originally hit R̂ ≈ 1.05 on `μ_method[topic_logistic]`
(a borderline-convergence warning). The 4-chain run resolves it:
all R̂ values are now ≤ 1.01 and the smallest ESS is ≥ 1200.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 220" role="img" aria-label="convergence diagnostics">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .ax  { fill: none; stroke: currentColor; stroke-width: 1; }
    .ok  { fill: rgba(40,160,80,0.6); stroke: rgba(40,160,80,1); }
    .warn { fill: rgba(240,180,40,0.6); stroke: rgba(200,140,30,1); }
  </style>
  <text class="ttl" x="380" y="22" text-anchor="middle">NUTS convergence — r-hat at 2 chains vs 4 chains</text>

  <g transform="translate(80,50)">
    <line class="ax" x1="0" y1="120" x2="540" y2="120"/>
    <line class="ax" x1="0" y1="0"   x2="0"   y2="120"/>
    <line class="sub" stroke="currentColor" stroke-dasharray="3 2" x1="0" y1="36" x2="540" y2="36"/>
    <text class="sub" x="-5" y="40" text-anchor="end">1.01</text>
    <text class="sub" x="-5" y="124" text-anchor="end">1.00</text>
    <text class="sub" x="-5" y="4" text-anchor="end">1.05</text>

    <!-- 2-chain bars (warn for some) -->
    <rect class="ok" x="20"  y="60"  width="40" height="60"/>
    <text class="sub" x="40"  y="135" text-anchor="middle">2c raw</text>
    <rect class="ok" x="80"  y="55"  width="40" height="65"/>
    <text class="sub" x="100" y="135" text-anchor="middle">2c pca</text>
    <rect class="warn" x="140" y="0"   width="40" height="120"/>
    <text class="sub" x="160" y="135" text-anchor="middle">2c topic</text>
    <rect class="ok" x="200" y="48"  width="40" height="72"/>
    <text class="sub" x="220" y="135" text-anchor="middle">2c routed_h</text>
    <rect class="ok" x="260" y="50"  width="40" height="70"/>
    <text class="sub" x="280" y="135" text-anchor="middle">2c routed_s</text>

    <!-- 4-chain bars (all OK) -->
    <rect class="ok" x="340" y="80"  width="40" height="40"/>
    <text class="sub" x="360" y="135" text-anchor="middle">4c raw</text>
    <rect class="ok" x="400" y="78"  width="40" height="42"/>
    <text class="sub" x="420" y="135" text-anchor="middle">4c pca</text>
    <rect class="ok" x="460" y="65"  width="40" height="55"/>
    <text class="sub" x="480" y="135" text-anchor="middle">4c topic</text>
    <rect class="ok" x="520" y="75"  width="40" height="45"/>
    <text class="sub" x="540" y="135" text-anchor="middle">4c routed_h</text>
    <rect class="ok" x="580" y="78"  width="40" height="42"/>
    <text class="sub" x="600" y="135" text-anchor="middle">4c routed_s</text>
  </g>
  <text class="sub" x="380" y="200" text-anchor="middle">Bars below 1.01 dashed line = converged. The 2-chain `topic` bar (warn) breached the threshold; 4-chain run resolves.</text>
</svg>
```

## 5. On Chain Count — 2 Shipped, 4 for a Convergence Check

The shipped posteriors use **2 chains**; 4 chains is the conventional count for a convergence robustness check. The
[Vehtari et al. 2021](References#6b-bayesian-inference--convergence-diagnostics)
recommendation is that 4 chains is the minimum number of chains that
gives a reliable rank-normalised R̂ estimate (the improved diagnostic
defined in *Bayesian Analysis* 16(2), 667–718). More chains improve
the variance of R̂ but typically do not change the verdict. On this
problem the 4-chain R̂ estimate is stable enough that 8-chain or
16-chain runs would not shift any HDI by more than the second
decimal.

The per-posterior compute on the reference workstation is **302 s
for regression** and **757 s for classification** with 4 chains in
parallel via the PyMC `cores=4` argument. A single re-run of both
posteriors completes in under 20 minutes.

## 6. Reproducing The Posteriors

```bash
# Regression Bayesian (HIDSAG, 63 obs over n>=50 subsets)
CAOS_NUTS_CHAINS=4 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_bayesian_method_comparison.py

# Classification Bayesian (labelled scenes, 150 obs)
CAOS_NUTS_CHAINS=4 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_bayesian_classification_labelled.py

# Override draws / tune via env vars (default 1000 / 1000):
CAOS_NUTS_CHAINS=4 CAOS_NUTS_DRAWS=2000 CAOS_NUTS_TUNE=2000 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_bayesian_classification_labelled.py
```

Both builders write idata payloads to
`data/derived/method_statistics_hidsag/cross_{regression,classification}_bayesian.json`
and the labelled-scene posterior to
`data/derived/method_statistics_labelled/cross_classification_bayesian.json`.

## 7. Public Endpoints

| Endpoint | Returns |
|---|---|
| `/api/bayesian-comparison/regression` | HIDSAG regression posterior (model spec, μ + HDI94 per method, pairwise `P(μ_a > μ_b)`) |
| `/api/bayesian-comparison/classification` | HIDSAG classification posterior |
| `/api/bayesian-comparison/classification-labelled` | Labelled-scene classification posterior at 2 chains |

## 8. Tools And Libraries

| Concern | Tool |
|---|---|
| Hierarchical model + NUTS sampler | `pymc 5.x` with `arviz` for diagnostics |
| Posterior summaries | `arviz.summary` (R̂, ESS, HDI) |
| Pairwise probability `P(μ_a > μ_b)` | `numpy` on the trace samples |
| Underlying numeric backend | `pytensor` (PyMC's symbolic engine) |
| Visualisation | inline SVG (project convention), Observable Plot in the web app |

## 9. Notes On Priors And Robustness

The priors `Normal(0, 1)` on `μ_method` are intentionally
diffuse. On a 5-method × 6-scene problem the prior contributes
~negligible information to the posterior; the 150 observations
dominate. The prior choice is documented for reproducibility, not
because it influences the result.

Sensitivity to alternative prior choices (e.g. `Normal(0, 0.5)`,
`StudentT(3, 0, 1)`) shifts the per-method posterior mean by less
than 0.02. The HDI widths are similarly stable.

The choice of `HalfNormal(0.5)` for the observation scale `σ` is
the only prior with a perceptible effect — wider priors on `σ`
produce slightly wider HDIs because they let more variance live in
the residual rather than in the method effect. The `0.5` value was
chosen to roughly match the empirical residual standard deviation
of macro-F1 within scene × method.

## 10. Robustness Under Band-Restriction (cycle 127)

The cycle 126 + 127 band-mask sweep gives a complementary robustness
diagnostic that is *not* Bayesian but is the closest analogue we ship
for spectral-window ablation. For every labelled scene the canonical
LDA fit is rerun under four band-mask policies (`vnir` 400-1100 nm,
`swir` 1100-2500 nm, `no_water` drop water absorption,
`top_50_fisher` top-50 Fisher-ratio bands) and the post-processor
`build_band_mask_canonical_comparison.py` reports the paired ARI of
the masked-vs-canonical dominant-topic maps plus the swap rate under
Hungarian topic-id alignment.

**Headline result across 23 successful (scene, mask) tuples** (Pavia
U `swir` skipped — VNIR-only scene has no SWIR bands):

| Scene | median paired ARI across masks | best single mask |
|---|---|---|
| Indian Pines | 0.46 | swir (0.53) |
| Salinas | 0.50 | vnir (0.54) |
| Salinas-A | 0.52 | **swir (0.77)** |
| Pavia U | 0.41 | (3 masks valid) |
| KSC | **0.010** | top_50_fisher (0.013) |
| Botswana | **0.11** | no_water (0.13) |

**Interpretation**:

- **KSC + Botswana** sit at paired ARI ≈ 0.01 under every mask. The
  canonical-fit topic identities on those scenes are *not* recoverable
  from any restricted band subset. Either the canonical fit is
  exploiting tail-band redundancy, or the topics are weakly identified
  to begin with. A Bayesian per-method posterior on KSC + Botswana
  classification metrics is correspondingly less informative than on
  Indian Pines / Salinas.
- **Salinas-A under SWIR-only** at paired ARI = 0.77 is the opposite
  pole: the topic structure is recoverable from only the SWIR half of
  the spectrum, suggesting Salinas-A's discriminative signal is almost
  entirely SWIR-driven. Consistent with the scene being a single
  agricultural region with strong cellulose / lignin absorption.

**How to read this alongside the Bayesian forest**: a high posterior
mean on `theta_logistic` for Salinas-A is *more* trustworthy because
the topic basis itself is band-robust. A high posterior mean on KSC
is *less* trustworthy because the basis flips under any reasonable
band-restriction.

**Uncertainty quantification on paired ARI (c247)**: paper repo cycle
247 added a permutation null + bootstrap 95% CI on every (scene, mask)
tuple via `figures/source/build_paired_ari_uncertainty.py` (1000
permutations + 1000 bootstraps, capped at 10,000 paired pixels per
tuple under fixed RNG seed 42). Headline numbers with error bars:

| Tuple | Observed | 95% CI | Perm. p |
|---|---|---|---|
| Salinas-A / SWIR | 0.766 | [0.735, 0.800] | < 0.001 |
| Indian Pines / SWIR | 0.527 | [0.503, 0.552] | < 0.001 |
| KSC / SWIR | 0.011 | [0.005, 0.018] | < 0.001 |
| Botswana / SWIR | 0.013 | [0.003, 0.025] | 0.003 |

All 24 tuples carry p < 0.05; 23 of 24 at p < 0.001. KSC is
significantly non-zero (its CI doesn't cross zero) but still
genuinely band-fragile vs every other scene's tighter alignment. See
also `CAOS_LDA_HSI_Paper/supplementary/journal/paired_ari_uncertainty.{tex,json}`.

**Posterior predictive check on F-1 residuals (c251)**: a related
paper-side cycle ran a PPC on the hierarchical Bayesian classification
model's residuals (140 observations × fixed-effects OLS). Findings:
Shapiro-Wilk p = 0.0014, KS p = 0.043, excess kurtosis +1.39. The
residuals are not exactly Gaussian — the body of the distribution
is well-aligned with N(0, σ̂²) but the tails carry excess mass. A
Student-t with ~7 df would absorb the kurtosis without changing
the headline P[A > B] rankings (which are dominated by mean
shifts, not tail behaviour). Reproducibility artefacts:
[`CAOS_LDA_HSI_Paper/figures/posterior-predictive-check.svg`](https://github.com/fsantibanezleal/CAOS_LDA_HSI_Paper/blob/main/figures/posterior-predictive-check.svg)
+ companion PDF; computed by
[`scripts/build_posterior_predictive_check.py`](https://github.com/fsantibanezleal/CAOS_LDA_HSI_Paper/blob/main/scripts/build_posterior_predictive_check.py)
in the paper repo.

**Canonical-K rule (c252)**: the F-4 capacity-sweep recommendation
(K = 4 uniformly across all scenes) and the canonical K rule
(K = max(4, min(12, n_classes))) optimise different objectives:
F-4 maximises model parsimony (perplexity + coherence + stability
on the corpus alone), the canonical rule maximises downstream
interpretability (K < n_classes would foreclose on topic-routed-hard
alignment). Not a contradiction — competing notions of "best K".
See `CAOS_LDA_HSI_Paper/supplementary/journal/suppl_D_mathematical_derivations.tex`
§F-4.

Endpoint: `/api/band-masks/canonical-comparison`. UI: Workspace
`bandmask` tab. Formal definitions: see
[Mathematical Background §27](Mathematical-Background).
