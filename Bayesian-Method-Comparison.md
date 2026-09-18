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

The project ships four such posteriors:

1. **Classification on labelled scenes**: pools 5 methods × 6
   scenes × 5 folds = 150 observations of macro-F1 from B-3
   topic_routed_classifier (§2).
2. **Deep-gate classification on labelled scenes**: the same design
   for the θ gate against three deep gates (§2.5).
3. **Regression on HIDSAG geochemistry**: pools 7 methods over the
   two n≥50 subsets (GEOMET, MINERAL1) × their targets = 63
   observations of R² from `build_method_statistics_hidsag.py`. The
   three small-n subsets (PORPHYRY, MINERAL2, GEOCHEM) are excluded:
   their per-target R² explode (PORPHYRY ≈ −12 500) and would dominate
   the pool. See §3.1.
4. **Classification on HIDSAG**: 5 methods × 19 targets over the five
   subsets = 95 observations of macro-F1 (§3.4).

Both are sampled with **NUTS** (No-U-Turn Sampler) on the PyMC
model, run by numpyro on JAX (CPU): **4 chains × (1000 tune + 1000
draws)** per posterior (`CAOS_NUTS_CHAINS=4`, the enforced minimum;
`CAOS_NUTS_DRAWS=1000`, `CAOS_NUTS_TUNE=1000`). Every reported quantity
carries its rank-normalised R̂ and bulk / tail effective sample size
(§4). The scene (or subset) and fold (or target) effects are
constrained to sum to zero, so each method location is that method's
mean score over the study (§2.1). The first version of these models
had no such constraint and ran 2 chains (issue #817; see §2.1).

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
μ_method[m]  ~  Normal(0, 1)              for m = 1 .. 5
α_scene      ~  ZeroSumNormal(0.5)        6 scene offsets, Σ_s α_scene[s] = 0
γ_fold       ~  ZeroSumNormal(0.2)        5 fold offsets,  Σ_f γ_fold[f] = 0
σ            ~  HalfNormal(0.5)

y_i  ~  Normal(μ_method[m_i] + α_scene[s_i] + γ_fold[f_i], σ)
```

The priors are deliberately weak. The point of the model is the
pooling, not strong prior information.

**Why the zero-sum constraints.** Without them, adding a constant
to every `μ_method` and subtracting it from every `α_scene` leaves
the likelihood unchanged, so the method locations are fixed only by
their priors. That was the first version of this model (independent
`Normal(0, 0.5)` offsets, 2 chains): every `μ_method` sat about 0.17
below its observed mean, all five shared one posterior sd of about
0.19, and the HDI94s ran above 1.0 for a macro-F1; only differences
between methods were meaningful. Refitting that version on the same
150 observations with 4 chains gives R̂ = 1.01 and a bulk ESS of about
450 on every `μ_method` (the unidentified direction mixes slowly).
With the constraints, `μ_method[m]` is method m's mean macro-F1 over
the 6 × 5 (scene, fold) cells and is identified by the data. The
model still treats the five methods of one cell as independent
observations, so its differences are wider than a paired comparison
of the same cells.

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
  <text class="ttl" x="380" y="20" text-anchor="middle">Hierarchical Bayesian classification comparison: plate notation</text>

  <g transform="translate(40,50)">
    <circle class="ot" cx="60"  cy="40"  r="22"/>
    <text class="lbl" x="60" y="44" text-anchor="middle">μₘ</text>
    <text class="sub" x="60" y="80" text-anchor="middle">method mean</text>

    <circle class="ot" cx="190" cy="40"  r="22"/>
    <text class="lbl" x="190" y="44" text-anchor="middle">αₛ</text>
    <text class="sub" x="190" y="80" text-anchor="middle">scene offset, Σ αₛ = 0</text>

    <circle class="ot" cx="320" cy="40"  r="22"/>
    <text class="lbl" x="320" y="44" text-anchor="middle">γf</text>
    <text class="sub" x="320" y="80" text-anchor="middle">fold offset, Σ γf = 0</text>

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

From the labelled-scene artefact
`data/derived/method_statistics_labelled/cross_classification_bayesian.json`
(NUTS, 4 chains × 1000 draws on 150 observations, σ ~ HalfNormal(0.5)).
Per-method posterior mean μ (the method's mean macro-F1), the 94%
highest-density interval, the observed mean over the 30 cells, the
rank-normalised R̂ and the bulk / tail ESS:

| Method | μ posterior | HDI94 | observed mean | R̂ | ESS bulk / tail |
|---|---|---|---|---|---|
| `topic_routed_soft` | **0.915** | [0.896, 0.934] | 0.915 | 1.002 | 7119 / 2796 |
| `raw_logistic` | 0.910 | [0.891, 0.930] | 0.910 | 1.000 | 6140 / 2963 |
| `topic_routed_hard` | 0.909 | [0.891, 0.928] | 0.909 | 1.000 | 5762 / 3203 |
| `pca_K_logistic` | 0.847 | [0.827, 0.866] | 0.847 | 1.002 | 7000 / 2655 |
| `theta_logistic` | 0.586 | [0.567, 0.604] | 0.586 | 1.000 | 6514 / 2864 |

Differences from `raw_logistic` (posterior mean, HDI94):
`topic_routed_soft` +0.005 [−0.023, +0.031], `topic_routed_hard`
−0.001 [−0.029, +0.025], `pca_K_logistic` −0.064 [−0.089, −0.035],
`theta_logistic` −0.325 [−0.351, −0.298]. Pairwise probabilities:
`P[topic_routed_soft > raw_logistic] = 0.632`,
`P[topic_routed_hard > raw_logistic] = 0.468`,
`P[topic_routed_soft > topic_routed_hard] = 0.668`. σ = 0.055
[0.049, 0.062]. Scene offsets (they sum to zero): Botswana +0.042,
Indian Pines −0.131, KSC −0.026, Pavia U −0.043, Salinas-A +0.108,
Salinas +0.051; fold offsets −0.006 to +0.008. Numbers are read from
the artefact keys `method_posteriors`, `pairwise_differences`,
`pairwise_p_a_gt_b` and `nuisance_posteriors`.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 260" role="img" aria-label="classification posterior means and HDI94 on the labelled-scene artefact">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .ax  { fill: none; stroke: currentColor; stroke-width: 1; }
    .gd  { fill: none; stroke: currentColor; stroke-width: 0.5; opacity: 0.25; }
    .hdi { stroke: rgba(31,119,180,1); stroke-width: 6; }
    .mu  { fill: rgba(214,39,40,1); }
    .obs { fill: currentColor; }
  </style>
  <!-- x axis maps macro-F1 0.5 .. 1.0 onto 0 .. 540 px (1 unit = 1080 px). -->
  <text class="ttl" x="380" y="22" text-anchor="middle">Classification posterior: μ and HDI94 per method (labelled-scene block)</text>

  <g transform="translate(180,50)">
    <line class="ax" x1="0"  y1="180" x2="540" y2="180"/>
    <line class="gd" x1="0"   y1="0" x2="0"   y2="180"/>
    <line class="gd" x1="108" y1="0" x2="108" y2="180"/>
    <line class="gd" x1="216" y1="0" x2="216" y2="180"/>
    <line class="gd" x1="324" y1="0" x2="324" y2="180"/>
    <line class="gd" x1="432" y1="0" x2="432" y2="180"/>
    <line class="gd" x1="540" y1="0" x2="540" y2="180"/>
    <text class="sub" x="0"   y="195" text-anchor="middle">0.5</text>
    <text class="sub" x="108" y="195" text-anchor="middle">0.6</text>
    <text class="sub" x="216" y="195" text-anchor="middle">0.7</text>
    <text class="sub" x="324" y="195" text-anchor="middle">0.8</text>
    <text class="sub" x="432" y="195" text-anchor="middle">0.9</text>
    <text class="sub" x="540" y="195" text-anchor="middle">1.0</text>

    <text class="lbl" x="-10" y="20" text-anchor="end">topic_routed_soft</text>
    <line class="hdi" x1="427.5" y1="20" x2="468.7" y2="20"/>
    <circle class="mu" cx="448.4" cy="20" r="4"/>
    <circle class="obs" cx="448.6" cy="20" r="2"/>
    <text class="lbl" x="-10" y="50" text-anchor="end">raw_logistic</text>
    <line class="hdi" x1="422.7" y1="50" x2="464.0" y2="50"/>
    <circle class="mu" cx="443.1" cy="50" r="4"/>
    <circle class="obs" cx="443.2" cy="50" r="2"/>
    <text class="lbl" x="-10" y="80" text-anchor="end">topic_routed_hard</text>
    <line class="hdi" x1="422.0" y1="80" x2="462.0" y2="80"/>
    <circle class="mu" cx="441.8" cy="80" r="4"/>
    <circle class="obs" cx="441.9" cy="80" r="2"/>
    <text class="lbl" x="-10" y="110" text-anchor="end">pca_K_logistic</text>
    <line class="hdi" x1="353.3" y1="110" x2="395.3" y2="110"/>
    <circle class="mu" cx="374.5" cy="110" r="4"/>
    <circle class="obs" cx="374.4" cy="110" r="2"/>
    <text class="lbl" x="-10" y="140" text-anchor="end">theta_logistic</text>
    <line class="hdi" x1="71.8" y1="140" x2="112.0" y2="140"/>
    <circle class="mu" cx="92.4" cy="140" r="4"/>
    <circle class="obs" cx="92.4" cy="140" r="2"/>
  </g>
  <text class="sub" x="380" y="240" text-anchor="middle">Bars: HDI94. Red dot: posterior mean. Small dot: observed mean over the 30 (scene, fold) cells.</text>
</svg>
```

### 2.3 Reading The Result

1. **The locations are the observed means.** With the zero-sum
   constraints the posterior mean of each method equals its mean
   macro-F1 over the 30 cells to three decimals, and the HDI94s are
   about ±0.02 wide (σ = 0.055 over 30 cells per method).
2. **The top three methods (`topic_routed_soft`, `raw_logistic`,
   `topic_routed_hard`) are within 0.006 of each other**, and the
   model gives `P[topic_routed_soft > raw_logistic] = 0.632`: weak
   directional evidence. The model does not pair the cells; a paired
   bootstrap over the same 30 cells puts the soft-minus-raw difference
   at +0.005 [+0.003, +0.007] (manuscript P1, Sec. VI-A).
3. **`theta_logistic` trails raw by 0.325** (HDI94 [−0.351, −0.298])
   and `pca_K_logistic` by 0.064: the flat θ readout discards
   information that the raw spectrum, or the per-topic specialists
   that keep the raw spectrum as input, still exploit.

The scene offsets span −0.131 (Indian Pines) to +0.108 (Salinas-A),
more than twenty times the spread of the top three method means: on
labelled HSI scenes the choice of scene moves macro-F1 far more than
the choice among raw, soft and hard routing.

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

The same identified hierarchical normal model as §2.1, with the five
deep-gate methods as columns:

```
score_i = μ_method[m_i] + α_scene[s_i] + γ_fold[f_i] + N(0, σ)

μ_method ~ N(0, 1)             [m ∈ {raw_logistic, theta_routed,
                                 pca_8_routed, cae_1d_8_routed,
                                 beta_vae_8_routed}]
α_scene  ~ ZeroSumNormal(0.5)   (Σ_s α_scene[s] = 0)
γ_fold   ~ ZeroSumNormal(0.2)   (Σ_f γ_fold[f] = 0)
σ        ~ HalfNormal(0.5)
```

Sample budget: 4 chains × (1000 tune + 1000 draws) = 4000 retained
draws over 150 observations (5 methods × 6 scenes × 5 folds);
`CAOS_NUTS_CHAINS` defaults to 4 and the builder refuses fewer.
0 divergences, largest R̂ 1.004, smallest bulk / tail ESS 3757 / 2663.

### 2.5.2 Posterior Means And HDI94

| Method | μ posterior | HDI94 | R̂ | ESS bulk / tail |
|---|---|---|---|---|
| `raw_logistic` | **0.816** | [0.807, 0.825] | 1.001 | 5893 / 3006 |
| `theta_routed` | 0.774 | [0.765, 0.783] | 1.002 | 6804 / 2861 |
| `cae_1d_8_routed` | 0.750 | [0.741, 0.760] | 1.001 | 5872 / 2822 |
| `pca_8_routed` | 0.745 | [0.737, 0.755] | 1.001 | 6976 / 2922 |
| `beta_vae_8_routed` | 0.736 | [0.727, 0.746] | 1.002 | 6722 / 3019 |

Each μ is the method's mean macro-F1 over the 30 (scene, fold) cells
of the deep-gate run (K = 8).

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
| `cae_1d_8_routed` > `beta_vae_8_routed` | **0.981** |

Differences behind them: raw − theta_routed +0.042 [+0.028, +0.055];
theta_routed − cae_1d_8 +0.024 [+0.011, +0.038]; theta_routed − pca_8
+0.028 [+0.015, +0.041]; theta_routed − beta_vae_8 +0.038
[+0.025, +0.051]; cae_1d_8 − beta_vae_8 +0.014 [+0.001, +0.027]. The
other comparisons (cae_1d_8 against pca_8, pca_8 against beta_vae_8)
return P between 0.08 and 0.92.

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
3. **The deep gates are close to each other** at the
   posterior level. CAE-1D-8 beats β-VAE-8 by 0.014 (P = 0.981), reflecting β-VAE's known posterior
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

**Degenerate-subset exclusion.** The pool is restricted to subsets with
`n ≥ 50`, **GEOMET (n=146)** and **MINERAL1 (n=99)**, for the same reason the
benchmark display applies the cut: on the three small-n subsets the per-target
R² explodes (PORPHYRY reaches R² ≈ −12 500, MINERAL2 ≈ −9.7) and would dominate
the pooled posterior. Excluding them gives **63 observations** over 9
(target × subset) combinations; with the identified model of §3.2 the HDI94 of
each method location spans about ±0.25 R².

### 3.2 Posterior Means And HDI

Model: `score = μ_method[m] + α_subset[s] + τ_target[t] + N(0, σ)` with
μ ~ N(0, 1), σ ~ HalfNormal(1), the subset offsets on the plane
Σ_s n_s α_subset[s] = 0 (n_s = targets in subset s) and the target
effects zero-sum within each subset, so the cell effects α + τ sum to
zero over the targets and μ_method is the method's mean R² over the 9
targets. 4 chains × 1000 draws; 0 divergences, largest R̂ 1.003,
smallest bulk / tail ESS 3651 / 2377.

| Method | μ posterior | HDI94 | observed mean | R̂ | ESS bulk / tail |
|---|---|---|---|---|---|
| `raw_ridge_regression` | **−0.049** | [−0.288, +0.197] | −0.052 | 1.000 | 5919 / 3140 |
| `topic_routed_linear_regression` *(soft, proposed)* | −0.106 | [−0.345, +0.159] | −0.107 | 1.003 | 6432 / 3063 |
| `pls_regression` | −0.215 | [−0.458, +0.042] | −0.217 | 1.001 | 5056 / 2377 |
| `region_topic_mixture_linear_regression` | −0.312 | [−0.554, −0.047] | −0.319 | 1.002 | 5510 / 2854 |
| `cube_topic_mixture_linear_regression` | −0.424 | [−0.686, −0.181] | −0.432 | 1.002 | 5432 / 2949 |
| `topic_mixture_linear_regression` | −0.526 | [−0.770, −0.272] | −0.536 | 1.000 | 6309 / 3272 |
| `topic_routed_hard_linear_regression` *(hard ablation)* | −0.543 | [−0.787, −0.286] | −0.554 | 1.000 | 5865 / 3086 |

The locations sit within 0.011 of the observed means (the N(0, 1)
prior pulls them slightly toward zero; their posterior sd is about
0.13). σ = 0.405 [0.334, 0.486]; subset offsets GEOMET +0.401,
MINERAL1 −0.501.

Two reads of this table:

- **The soft θ-gated ensemble and raw ridge are not separated**: raw
  − soft = +0.057 [−0.274, +0.410], P[raw > soft] = 0.616. Both HDIs
  straddle zero, as does PLS's.
- **The soft gate beats its own hard ablation**: soft − hard = +0.437
  [+0.065, +0.772], P = 0.988, and it beats the plain topic-mixture
  regression by +0.419 [+0.068, +0.761]. Raw ridge beats the hard
  ablation by +0.494 [+0.154, +0.858].

### 3.3 Reading The Result

In the master-plan terms, the regression posterior says:

- **Pooled across GEOMET + MINERAL1, raw ridge, the soft θ-gated
  ensemble and PLS are not separated**; the three topic-mixture
  readouts and the hard ablation sit lower (their HDI94s lie below
  zero).
- **The win is subset-specific, not universal.** On the largest valid subset,
  GEOMET (n=146), the soft θ-gated ensemble is the *best* method per-subset
  (R² = 0.307 > raw_ridge 0.258 > PLS 0.227; see
  [Offline-Validation-and-Benchmarks](Offline-Validation-and-Benchmarks#82-regression-hidsag-mineral-assays)).
  Pooling with MINERAL1 (4 regressable mineralogy fractions, where
  raw_ridge is stronger) dilutes that win.
- **Soft gating over hard routing.** The proposed soft ensemble
  outranks its hard ablation by 0.44 R² units and every other
  topic-mixture variant.

The Bayesian view and the per-target frequentist view are
complementary: the per-target view sees stronger effects because it
can pick out the targets where one method clearly wins, while the
Bayesian pooled view averages them with the weaker targets.

### 3.4 Classification Posterior On HIDSAG

Same nested model on macro-F1 (19 targets over GEOCHEM, GEOMET,
MINERAL1, MINERAL2, PORPHYRY; σ ~ HalfNormal(1)); μ_method is the
method's mean macro-F1 over the 19 targets. 0 divergences, largest R̂
1.005, smallest bulk / tail ESS 2946 / 2493.

| Method | μ posterior | HDI94 | observed mean | P[μ > μ_raw] | R̂ | ESS bulk / tail |
|---|---|---|---|---|---|---|
| `raw_logistic_regression` | **0.699** | [0.637, 0.755] | 0.699 | ref. | 1.000 | 5099 / 3081 |
| `pca_logistic_regression` | 0.673 | [0.615, 0.731] | 0.674 | 0.280 | 1.001 | 4173 / 3037 |
| `topic_logistic_regression` | 0.430 | [0.374, 0.489] | 0.430 | 0.000 | 1.001 | 5186 / 2965 |
| `region_topic_logistic_regression` | 0.392 | [0.332, 0.448] | 0.392 | 0.000 | 1.003 | 4982 / 2830 |
| `cube_topic_logistic_regression` | 0.360 | [0.302, 0.414] | 0.360 | 0.000 | 1.002 | 4657 / 2710 |

The θ-only logistic regression trails raw by 0.268 [0.186, 0.350],
the same kind of deficit as on the labelled scenes (0.325).

## 4. Convergence Diagnostics

Each posterior is sampled with:

```
chains        = 4        (CAOS_NUTS_CHAINS; the builders refuse fewer)
tune          = 1000     (warm-up iterations, discarded)
draws         = 1000     (post-warm-up retained samples per chain)
target_accept = 0.9
sampler       = numpyro NUTS on JAX (CPU), chain_method "sequential", x64
```

Every artefact stores, for each method location, each pairwise
difference, each scene / subset / fold / target effect and σ: the
posterior mean, sd, HDI94, the rank-normalised split R̂ and the bulk
and tail effective sample sizes of Vehtari et al. (2021)
(`arviz.rhat`, `arviz.ess`), the Monte Carlo standard error, and per
run the number of divergent transitions and of draws that hit the
maximum tree depth (`diagnostics`).

| Posterior | divergences | largest R̂ | smallest ESS bulk / tail |
|---|---|---|---|
| Labelled classification (§2) | 0 | 1.0024 | 5043 / 2486 |
| Labelled deep gates (§2.5) | 0 | 1.0036 | 3757 / 2663 |
| HIDSAG regression (§3) | 0 | 1.0033 | 3651 / 2377 |
| HIDSAG classification (§3.4) | 0 | 1.0046 | 2946 / 2493 |

R̂ ≤ 1.01 and ESS ≥ 400 are the conventional acceptance thresholds;
`tests/test_bayes_identification.py` checks them on the committed
artefacts.

## 5. On Chain Count And Sampler

Four chains is the minimum Vehtari et al. (2021) recommend for a
reliable rank-normalised R̂ (*Bayesian Analysis* 16(2), 667–718), and
the builders enforce it. The NUTS runs use numpyro because PyTensor
on the reference Windows workstation has no C++ compiler, so PyMC's
default sampler would run in pure Python; `CAOS_NUTS_BACKEND=pymc`
selects PyMC's own sampler where a compiler is available. On the
reference workstation (loaded by other jobs) each posterior takes 56 to
100 s, including JAX compilation. Reruns with the same seed are
bit-identical.

## 6. Reproducing The Posteriors

```bash
# HIDSAG regression (63 obs over n>=50 subsets) and classification (95 obs)
.venv-pipeline/Scripts/python.exe data-pipeline/build_bayesian_method_comparison.py

# Labelled-scene classification (150 obs) and deep gates (150 obs)
.venv-pipeline/Scripts/python.exe data-pipeline/build_bayesian_classification_labelled.py
.venv-pipeline/Scripts/python.exe data-pipeline/build_bayesian_classification_deep.py

# Override draws / tune / chains via env vars (defaults 1000 / 1000 / 4; at least 4 chains):
CAOS_NUTS_CHAINS=8 CAOS_NUTS_DRAWS=2000 CAOS_NUTS_TUNE=2000 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_bayesian_classification_labelled.py
```

The HIDSAG builder writes
`data/derived/method_statistics_hidsag/cross_{regression,classification}_bayesian.json`
and the labelled-scene builders write
`data/derived/method_statistics_labelled/cross_classification_bayesian{,_deep}.json`.

## 7. Public Endpoints

| Endpoint | Returns |
|---|---|
| `/api/bayesian-comparison/regression` | HIDSAG regression posterior (model spec, μ + HDI94 per method, pairwise `P(μ_a > μ_b)`) |
| `/api/bayesian-comparison/classification` | HIDSAG classification posterior |
| `/api/bayesian-comparison/classification-labelled` | Labelled-scene classification posterior (4 chains, with R̂ / ESS) |
| `/api/bayesian-comparison/classification-labelled-deep` | Labelled-scene deep-gate posterior |

## 8. Tools And Libraries

| Concern | Tool |
|---|---|
| Hierarchical model | `pymc 5.x` (`ZeroSumNormal` for the zero-sum effects), `research_core/bayes_compare.py` |
| NUTS sampler | `numpyro` on `jax` (CPU), through `pm.sample(nuts_sampler="numpyro")` |
| Posterior summaries | `arviz.hdi`, `arviz.rhat`, `arviz.ess`, `arviz.mcse` |
| Pairwise probability `P(μ_a > μ_b)` | `numpy` on the joint draws |
| Visualisation | inline SVG (project convention), Observable Plot in the web app |

## 9. Notes On Priors And Robustness

The `Normal(0, 1)` prior on `μ_method` is diffuse relative to a
macro-F1 whose posterior sd is about 0.01 on the labelled block: the
posterior means equal the observed means to three decimals there.
On the HIDSAG regression block, where R² spreads more (posterior sd
about 0.13), the prior pulls each location toward zero by at most
0.011. `HalfNormal(0.5)` (labelled) and `HalfNormal(1)` (HIDSAG) on σ
sit well above the fitted residual scales (0.055, 0.027, 0.136,
0.405). No alternative prior was run for this page.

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
