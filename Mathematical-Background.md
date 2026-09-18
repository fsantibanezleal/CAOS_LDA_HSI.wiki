# Mathematical Background

This page is the formal companion to
[Scientific Thesis and Method](Scientific-Thesis-and-Method). It
collects the probability-theoretic ingredients used by the project, in
enough depth that any decision in the data pipeline or in the public
web app can be traced to a precise definition.

It is intentionally self-contained for readers entering the project
from a remote-sensing or geometallurgical background, and it
intentionally avoids deep machine-learning jargon when a plain
formulation does the job.

## 1. The Dirichlet Distribution

The Dirichlet distribution is the conjugate prior of the categorical
distribution. It is the natural prior for **probability vectors** —
vectors whose entries sum to 1 and are non-negative. LDA uses it
twice: once over topic mixtures and once over topic-word distributions.

Let `Δ^{K-1}` denote the `(K-1)`-dimensional probability simplex:

```
Δ^{K-1} = { x ∈ R^K : x_k ≥ 0, Σ_k x_k = 1 }
```

A vector `α ∈ R^K_{>0}` parameterises a Dirichlet distribution with
density:

```
p(x | α) = (1 / B(α)) · ∏_k x_k^{α_k - 1}
```

where the normalising constant is the multivariate Beta function:

```
B(α) = ∏_k Γ(α_k) / Γ(Σ_k α_k)
```

Two limit behaviours that matter for the project:

- If all `α_k = α₀ > 1`, the distribution concentrates on the centroid
  of the simplex (uniform topic mixtures).
- If all `α_k = α₀ < 1`, the distribution concentrates on the
  vertices (sparse topic mixtures, each document dominated by a
  single topic).
- The expectation of the Dirichlet is `E[x_k] = α_k / Σ_j α_j`. A
  symmetric prior (`α_k = α₀`) produces a uniform expectation
  regardless of `α₀`; the concentration parameter only controls
  variance and sparsity.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 220" role="img" aria-label="Dirichlet sparsity behaviour">
  <style>
    .ttl { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 12px; font-weight: 600; fill: currentColor; }
    .txt { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 11px; fill: currentColor; }
    .tri { fill: none; stroke: currentColor; stroke-width: 1.4; }
    .pt  { fill: rgba(190,30,50,0.7); stroke: none; }
    .ax  { fill: none; stroke: currentColor; stroke-width: 1; }
  </style>
  <g transform="translate(20,30)">
    <text class="ttl" x="80" y="-8" text-anchor="middle">α = 0.3 (sparse)</text>
    <polygon class="tri" points="80,10 10,150 150,150"/>
    <circle class="pt" cx="80"  cy="10"  r="3"/>
    <circle class="pt" cx="78"  cy="14"  r="3"/>
    <circle class="pt" cx="13"  cy="148" r="3"/>
    <circle class="pt" cx="15"  cy="146" r="3"/>
    <circle class="pt" cx="148" cy="148" r="3"/>
    <circle class="pt" cx="146" cy="146" r="3"/>
  </g>
  <g transform="translate(260,30)">
    <text class="ttl" x="80" y="-8" text-anchor="middle">α = 1.0 (uniform on simplex)</text>
    <polygon class="tri" points="80,10 10,150 150,150"/>
    <circle class="pt" cx="65"  cy="60"  r="3"/>
    <circle class="pt" cx="95"  cy="80"  r="3"/>
    <circle class="pt" cx="40"  cy="120" r="3"/>
    <circle class="pt" cx="120" cy="115" r="3"/>
    <circle class="pt" cx="80"  cy="100" r="3"/>
    <circle class="pt" cx="55"  cy="90"  r="3"/>
    <circle class="pt" cx="105" cy="55"  r="3"/>
  </g>
  <g transform="translate(500,30)">
    <text class="ttl" x="80" y="-8" text-anchor="middle">α = 5.0 (concentrated)</text>
    <polygon class="tri" points="80,10 10,150 150,150"/>
    <circle class="pt" cx="76"  cy="92"  r="3"/>
    <circle class="pt" cx="80"  cy="98"  r="3"/>
    <circle class="pt" cx="85"  cy="95"  r="3"/>
    <circle class="pt" cx="78"  cy="100" r="3"/>
    <circle class="pt" cx="82"  cy="103" r="3"/>
    <circle class="pt" cx="75"  cy="97"  r="3"/>
  </g>
</svg>
```

For spectral data, sparse priors over topic-word distributions
(small `β`) are usually desired: each topic should be characterised by
a small number of bands or intensity bins, so that the topic remains
interpretable as a recurring spectral regime.

## 2. The LDA Model In Closed Form

Restating section 3 of [Scientific Thesis and Method](Scientific-Thesis-and-Method)
in closed form:

- `K` topics, `V` vocabulary tokens, `D` documents, `N_d` words in
  document `d`.
- Hyperparameters: `α ∈ R^K_{>0}` and `β ∈ R^V_{>0}`.
- Latent variables per document: `θ_d ∈ Δ^{K-1}`,
  `z_{d,n} ∈ {1,…,K}`.
- Latent variables per topic: `φ_k ∈ Δ^{V-1}`.
- Observed: `w_{d,n} ∈ {1,…,V}`.

Joint distribution:

```
p(w, z, θ, φ | α, β)
  = ∏_{k=1}^K Dirichlet(φ_k | β)
    · ∏_{d=1}^D Dirichlet(θ_d | α) · ∏_{n=1}^{N_d} θ_d[z_{d,n}] · φ_{z_{d,n}}[w_{d,n}]
```

Marginalising the observed words:

```
p(w | α, β)
  = ∏_d ∫ Dirichlet(θ_d | α) · ∏_n ( Σ_k θ_d[k] · ∫ Dirichlet(φ_k | β) · φ_k[w_{d,n}] dφ_k ) dθ_d
```

This integral is intractable in closed form; that is why approximate
inference (Gibbs sampling, variational Bayes, mean-field) is needed.

### 2.1 Collapsed Gibbs Sampling

Heinrich (2005) integrates out `θ` and `φ` analytically using
Dirichlet–multinomial conjugacy and samples directly from `p(z | w, α,
β)`. The collapsed conditional is:

```
p(z_{d,n} = k | z_{¬(d,n)}, w, α, β) ∝ ( n_{d,k}^{¬(d,n)} + α_k ) · ( n_{k,w_{d,n}}^{¬(d,n)} + β_{w_{d,n}} ) / ( Σ_v n_{k,v}^{¬(d,n)} + β_v )
```

where `n_{d,k}` counts how many tokens in document `d` are currently
assigned to topic `k`, and `n_{k,v}` counts how many times token `v` is
assigned to topic `k` across the corpus, both excluding the current
position `(d, n)`.

This is `gensim.LdaModel`'s default backend (with caveats; gensim uses
online VB by default but can fall back to Gibbs through `LdaMulticore`
configurations). The A39 notebook used gensim with `random_state=42`
for reproducibility.

### 2.2 Online Variational Bayes

`scikit-learn`'s `LatentDirichletAllocation` implements Hoffman, Blei,
Bach (2010) online VB with mini-batches. It optimises the Evidence
Lower Bound (ELBO) using a mean-field factorisation:

```
q(z, θ, φ) = ∏_d q(θ_d | γ_d) · ∏_n q(z_{d,n} | ϕ_{d,n}) · ∏_k q(φ_k | λ_k)
```

with variational parameters `γ_d`, `ϕ_{d,n}`, `λ_k`. Coordinate ascent
on ELBO yields update rules in closed form. The benchmark scripts in
this repo prefer scikit-learn's VB because it is faster and gives
reproducible posterior point estimates — at the price of slightly less
fidelity than long Gibbs runs.

The validation block **"topic stability across seeds and engines"**
(see [Offline Validation](Offline-Validation-and-Benchmarks)) compares
gensim Gibbs and scikit-learn VB outputs to make sure topic claims do
not depend on the inference engine.

## 3. Topic-Mixture Geometry

The mixture vectors `θ_d` live in the simplex `Δ^{K-1}`. Their geometry
is **non-Euclidean**: a Euclidean distance between two mixtures
underweights movements between the simplex's vertices. Three distance
options are used in this project:

- **Cosine distance** — orientation-only similarity, robust under
  scaling but ignores `Σ_k θ_k = 1`.
- **Symmetric Kullback–Leibler divergence**
  `D_KL(p || q) + D_KL(q || p)` — natural for probability vectors but
  unbounded.
- **Hellinger distance**
  `H(p, q) = (1/√2) · ‖√p − √q‖_2` — bounded in `[0, 1]` and well-suited
  to comparing simplex points.

The `local_core_benchmarks` payload reports topic-mixture similarity
under all three so that downstream charts can pick the most
appropriate one for each chart's question.

## 4. Hierarchical Inference

The A39 / 2020 *Minerals* hierarchical pipeline can be stated formally.
Let:

- `D = { (x_d, y_d) }_{d=1}^D` be a labelled training set, with `x_d`
  the spectral document and `y_d` the response variable.
- `θ_d = LDA.predict(x_d)` be the document's topic mixture.
- `k*(d) = arg max_k θ_{d,k}` be its dominant topic.

For each topic `k`, train a local model on the subset
`D_k = { (x_d, y_d) : k*(d) = k }`:

```
f_k = arg min_{f ∈ F_k} Σ_{d ∈ D_k} L( y_d, f(x_d) )
```

Hard-routing prediction at test time:

```
ŷ_test = f_{k*(test)}( x_test )
```

Soft-routing prediction at test time:

```
ŷ_test = Σ_k θ_{test,k} · f_k( x_test )
```

The loss `L` is family-dependent (squared error for regression,
cross-entropy for classification). The function class `F_k` is also
family-dependent: the public app currently uses logistic regression,
ridge regression and PLS as the per-topic models, with hyperparameters
tracked in `data/derived/core/local_core_benchmarks.json`.

A required diagnostic: **per-topic sample counts**. If `|D_k|` is too
small for some `k`, the local model `f_k` overfits and the hierarchical
gain disappears. The benchmark scripts therefore record `|D_k|`
explicitly, and routes with under-sampled topics fall back to the
global model.

## 5. Topic Coherence

The number of topics `K` is a free parameter. The original A39 paper
swept `K ∈ {5, 7, 10, 12, 15}` and selected `K` by **topic coherence**
(Röder, Both, Hinneburg 2015). Two coherence variants are used:

- **C_v**: combines NPMI between top words with cosine similarity over
  context vectors. Bounded in roughly `[0, 1]`.
- **U_mass**: log-conditional probability of co-occurrence of top
  words. Negative, with values closer to zero indicating better
  coherence.

For spectral data, classical text-coherence proxies are weak:
co-occurrence is mechanically high inside a single spectrum (every band
co-occurs with every other band). The repo therefore complements text
coherence with **spectral coherence**:

- the entropy of the topic-word distribution (sparser is better)
- the wavelength concentration of each topic (Σ_l φ_k(l)·δ(l ∈ region))
- the consistency of dominant topics across multi-seed runs

## 6. Stability And Topic Matching

When LDA is fit twice with different seeds, the resulting topics need
not be in the same order. To compare two topic sets `{φ_k^{(1)}}` and
`{φ_k^{(2)}}` we solve a maximum-weight matching:

```
M* = arg max_M Σ_{(k_1, k_2) ∈ M} sim( φ_{k_1}^{(1)}, φ_{k_2}^{(2)} )
```

over bijections `M : {1,…,K} → {1,…,K}`. The implementation uses the
Hungarian algorithm (`scipy.optimize.linear_sum_assignment`) with
similarity `sim` either as cosine or Hellinger.

After matching, three stability scores are reported:

- **mean matched similarity** — average similarity across matched pairs
- **dominant-topic consistency** — fraction of documents whose dominant
  topic in run 1 matches the matched dominant topic in run 2
- **topic-mixture variance** — average per-document variance of `θ_d`
  across seeds

Topic stability is **block 2** of the validation framework.

## 7. Vocabulary Sensitivity

The choice of quantisation level `Q` and binning scheme directly
determines the vocabulary size `V`. For a dataset of `D` documents
each containing `N_d` tokens, the relevant counting argument is:

- Vocabulary fragments faster than data accumulates when `V` grows.
  Sparse-LDA estimation requires `Σ_d N_d · log V` to be sufficient
  for the model to learn meaningful word distributions.
- Doubling `Q` from 64 to 128 typically doubles `V` for V1 and V3
  recipes (because the band axis is preserved); it doubles `V` for V2
  but halves the average count per token, weakening the Dirichlet–
  multinomial likelihood.

The repo runs an explicit **quantisation sensitivity** sweep
(`Q ∈ {16, 32, 64, 128, 256}`) for selected datasets and stores
results as part of validation block 3.

## 8. Document-Definition Sensitivity

A subtle but real risk: **two corpora built with different document
definitions are not directly comparable**. Topic identity, topic count,
and topic mixture geometry all depend on what a document is.

Concretely: a topic learned over pixel-as-document corpora tends to
represent local spectral regimes; a topic learned over patch-as-document
corpora tends to represent regional textures. Comparing topic-mixture
features across these two corpora is meaningless without an explicit
mapping between document granularities.

The repo handles this by:

- always tagging a corpus with its document definition in the manifest
- never plotting topic mixtures from different document-definitions in
  the same chart without a "different recipe" caveat
- providing the document-definition-sensitivity validation block as a
  first-class workflow step

## 9. Information Lost By Quantisation

Quantising a continuous spectrum with `Q` levels destroys information.
For uniform quantisation of a signal `s ∈ [0, 1]` into `Q` levels, the
quantisation error variance is bounded by `1 / (12 Q²)` (the standard
high-rate result for uniform quantisation; see
[Gersho & Gray 1992](References#5-hyperspectral--multispectral-foundations),
§5.4–5.5 of *Vector Quantisation and Signal Compression*). For
`Q = 64` the rms error is `~0.0036`; for `Q = 256` it drops to
`~0.0009`.

For absorption-feature analysis, this matters: a clay absorption depth
of 0.02 around 2200 nm is comparable to the quantisation noise at
`Q = 64`. That is one reason the planned **absorption-feature tokens**
operate at higher precision than uniform spectrum-wide quantisation.

## 10. Why The Project Does Not Yet Use HDP-LDA

Hierarchical Dirichlet Processes (Teh, Jordan, Beal, Blei 2006) and
infinite-vocabulary topic models (Zhai & Boyd-Graber 2013) would be
the principled answer to "what `K` should I use?" and "what `Q` should
I use?" because they integrate out those choices.

They are not currently in the repo because:

- the public app demands explicit `K` and `Q` for interpretability:
  users need to *see* a fixed number of topics to reason about them
- HDP-LDA's interpretability for non-text domains is not yet
  established in the literature
- nonparametric inference is heavier and harder to make reproducible
  with seeds

They are tracked as a research extension in the
[research memo](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/docs/research-memo-2026-05.md)
and may enter the public app once a deterministic exposition of "how
many topics did the model decide to use" is designed.

## 11. PM-LDA: Partial-Membership Topic Model

Zou & Zare (2017) introduced **PM-LDA** specifically for hyperspectral
unmixing. The key differences from vanilla LDA are:

- a document is allowed *partial* membership in multiple topics through
  a continuous latent assignment rather than a discrete `z`
- the observation model is a *spectral mixture* model, not a
  multinomial: `x_{d,n} = Σ_k z_{d,n,k} · μ_k + noise`
- topic-word distributions are replaced by topic-spectrum templates
  `μ_k`

PM-LDA is a strong candidate for Family C unmixing benchmarks. It is
listed as a **research baseline** in the validation framework but is
not yet exposed in the public app — first because the project insists
on a clean baseline (vanilla LDA) before claiming gains from richer
models, and second because PM-LDA needs careful validation against
NMF / VCA on the same datasets.

## 12. Summary Of Notation

| Symbol | Meaning |
|---|---|
| `K` | number of topics |
| `V` | vocabulary size (number of distinct tokens) |
| `D` | number of documents |
| `N_d` | number of tokens in document `d` |
| `α ∈ R^K_{>0}` | Dirichlet prior on topic mixtures |
| `β ∈ R^V_{>0}` | Dirichlet prior on topic-word distributions |
| `θ_d ∈ Δ^{K-1}` | topic mixture for document `d` |
| `φ_k ∈ Δ^{V-1}` | topic-word distribution for topic `k` |
| `z_{d,n} ∈ {1,…,K}` | latent topic of token at position `n` of document `d` |
| `w_{d,n} ∈ {1,…,V}` | observed token at position `n` of document `d` |
| `Q` | number of quantisation levels for reflectance |
| `L` | number of spectral bands in a recipe |
| `P` | number of spectra grouped into a single document |
| `f_k` | per-topic local model in hierarchical inference |
| `Δ^{K-1}` | probability simplex of dimension `K-1` |
| `B(·)` | multivariate Beta function (Dirichlet normaliser) |

## 13. The Hungarian Assignment Problem

When two LDA fits at different seeds produce topic vectors that
permute, comparing them naïvely (φ_1^a vs φ_1^b, φ_2^a vs φ_2^b,
etc.) underestimates similarity. The correct comparison solves the
**linear assignment problem**:

```
match(a, b) = argmax_{π ∈ S_K} (1/K) Σ_k cos(φ_k^a, φ_{π(k)}^b)
```

where `S_K` is the symmetric group of permutations of `K` items.
The Hungarian algorithm — introduced by Kuhn (1955) and refined to
**O(K³)** complexity by Munkres (1957) — solves this in cubic time;
both are listed under [References §6 (Topic-model evaluation)](References#6b-bayesian-inference--convergence-diagnostics).
The project uses the SciPy implementation:

```python
from scipy.optimize import linear_sum_assignment
cost = -cosine_similarity(phi_a, phi_b)   # negate to convert to minimisation
row_ind, col_ind = linear_sum_assignment(cost)
matched_cosine = -cost[row_ind, col_ind].mean()
```

Two important properties for stability analysis:

1. **Sign convention**: SciPy's `linear_sum_assignment` minimises a
   cost. The project encodes "high similarity = low cost" by
   negating the cosine matrix.
2. **Permutation, not rotation**: Hungarian only handles index
   permutations, not the rotations that arise in deep latent
   spaces. For deep methods, see § 14.

## 14. The Procrustes Alignment Problem

Two centred latent matrices `Z_a, Z_b ∈ R^{N × K}` from two seeds
of a deep encoder may be related by a rotation rather than a
permutation. The (orthogonal) Procrustes problem is:

```
R* = argmin_{R ∈ O(K)}  ‖ Z_a R − Z_b ‖_F²
```

where `O(K)` is the orthogonal group of `K × K` matrices. The
closed-form solution due to Schönemann (1966) uses the SVD of the
cross-product:

```
Z_a^T Z_b = U Σ V^T
R* = U V^T
```

This `R*` is the "best orthogonal rotation" that aligns `Z_a` with
`Z_b`. The aligned residual:

```
d_proc(a, b) = ‖ Z_a R* − Z_b ‖_F  /  ‖ Z_b ‖_F
```

is the **Procrustes distance**, scale-invariant and invariant to
the choice of axes within the latent space. A value of 0 means the
two latents are equivalent up to rotation; a value of `√2` means
they share no structure.

Implementation: `scipy.linalg.orthogonal_procrustes`.

See [Seed Stability and Reproducibility](Seed-Stability-and-Reproducibility)
for the full nine-method stability ladder.

## 15. The Adjusted Rand Index

The chance-corrected partition-agreement statistic of Hubert and
Arabie ([1985](References#3-lda--topic-modelling-foundations)).
The Rand index between two clusterings `(c_1, c_2)` of `n` items is

```
RI = (a + b) / C(n, 2)
```

where `a` is the number of pairs in the same cluster in both, and
`b` the number in different clusters in both. The naïve `RI` lives
in `[0, 1]` but its expected value under random clusterings is
non-zero, so the **Adjusted Rand Index** corrects for chance:

```
ARI = (RI - E[RI]) / (max(RI) - E[RI])
```

ARI is `1` for perfect agreement, `0` for chance, and can be
negative for systematic disagreement. The project uses ARI as the
**stability measure for deep latents** because it is invariant to
label permutation, rotation-invariant via the K-means step, and
bounded above by 1.

Implementation: `sklearn.metrics.adjusted_rand_score`.

## 16. Spearman Rank Correlation — Anomaly Indicators

For B-9 (anomaly detection) the question is: *does per-document
reconstruction error correlate with classifier misclassification?*
Spearman ρ is the right tool because the recon-error distribution
is heavy-tailed and a Pearson correlation would be dominated by
outliers.

Spearman ρ is the Pearson correlation of the **(mid-)ranks** of the two
variables:

```
rho = cov(R_x, R_y) / (σ_{R_x} · σ_{R_y})
```

where `R_x = rank(recon_error)` and `R_y = mid-rank(is_misclassified)`,
using mid-ranks for tied values — exactly what `scipy.stats.spearmanr`
computes.

> **Note.** The familiar closed form `rho = 1 - 6 Σ d_i² / (n(n² - 1))` is
> only valid when there are **no tied ranks**; it is *not* applicable here
> because `is_misclassified_i ∈ {0, 1}` is maximally tied (two rank
> blocks), and the shortcut disagrees numerically with the tie-corrected
> rank-Pearson value `scipy` returns. Use the rank-Pearson form above.

Implementation: `scipy.stats.spearmanr`.

## 17. Hierarchical Bayesian Comparison Of Methods

For the multi-method comparison panels (B-3 + classification
benchmarks; HIDSAG regression panel) the per-method effects are
compared using a hierarchical normal model in PyMC. With 5
methods × 6 scenes × 5 folds = 150 observations of macro-F1, the
model is:

```
μ_method[m]  ~  Normal(0, 1)              for m = 1 .. 5
α_scene      ~  ZeroSumNormal(0.5)        6 scene offsets, Σ_s α_scene[s] = 0
γ_fold       ~  ZeroSumNormal(0.2)        5 fold offsets,  Σ_f γ_fold[f] = 0
σ            ~  HalfNormal(0.5)
y_i          ~  Normal(μ_method[m_i] + α_scene[s_i] + γ_fold[f_i], σ)
```

The zero-sum constraints make the model identified: without them a
constant can move from every μ_method to every α_scene without changing
the likelihood, and μ_method is then set by its prior alone (the first
version of this model, with independent Normal(0, 0.5) and Normal(0, 0.2)
offsets, put every μ about 0.17 below its observed mean with HDI94s above
1.0). With them, μ_method[m] is method m's mean macro-F1 over the six
scenes and five folds. The HIDSAG panels use the nested analogue: subset
offsets with Σ_s n_s α_subset[s] = 0 (n_s targets in subset s) and target
effects zero-sum within each subset, so μ_method is the mean over the
targets. The code is `research_core/bayes_compare.py`, used by
`build_bayesian_classification_labelled.py`,
`build_bayesian_classification_deep.py` and
`build_bayesian_method_comparison.py`.

The hierarchical structure exploits two empirical facts: (i) the
fold-level variance is a nuisance, and (ii) the scene-level
variance is informative (Pavia U is harder than Salinas-A). Pooling
the per-method effect after the scene offset gives a sharper
posterior than any per-scene comparison.

Sampling: **NUTS** (No-U-Turn Sampler, numpyro on JAX) at **4 chains ×
(1000 tune + 1000 draws) = 4000 retained posterior draws**; the builders
refuse fewer than 4 chains. Every reported quantity carries its
rank-normalised R̂ and its bulk and tail effective sample size
(Vehtari et al. 2021); on the committed artefacts the largest R̂ is
1.005 and the smallest bulk / tail ESS 2946 / 2377, with no divergent
transitions. The posterior summary reports per-method `μ` and the
**94% highest-density interval (HDI)** as the canonical
uncertainty interval. See
[Bayesian Method Comparison](Bayesian-Method-Comparison).

## 18. Hierarchical Inference Scheme — Topic-Routed Regression

The Egaña et al. 2020 / Santibáñez-Leal et al. 2022 contribution is
a **two-level inference scheme**: fit one **per-topic** local model
and combine via the topic mixture, instead of a single regression
on flat features.

For a regression target `y ∈ R` and features `x ∈ R^B`, train `K`
per-topic local models `f_1, …, f_K` on the **raw spectrum** with
sample weights `θ_k(d)`. At test time:

```
ŷ(x) = Σ_k θ_k(x) · f_k(x)
```

The same scheme adapts to classification by replacing each `f_k`
with a logistic regression and using a soft mixture of class
probabilities — this is the **B-3 topic_routed_soft** classifier,
which on the labelled scenes matches or beats `raw_logistic` while
`theta_logistic` (flat features) loses by 30-50 points.

The mathematical content is that the scheme uses the topic mixture
as a **gate**, not as a feature. Gate-features carry discriminative
signal that flat-features cannot.

## 19. ProdLDA — Neural Variational Topic Model

ProdLDA (Srivastava & Sutton 2017) replaces LDA's collapsed-Gibbs
posterior over `(\theta, z, \phi)` with **amortised variational
inference** in a deep generative model. The generative story is:

```math
\begin{aligned}
z_d \;&\sim\; \mathcal{N}(\mu_0, \Sigma_0) \\
\theta_d \;&=\; \mathrm{softmax}(z_d) \\
\beta_k \;&=\; \mathrm{softmax}(\widetilde{\beta}_k) \quad \text{with } \widetilde{\beta} \in \mathbb{R}^{K \times V} \\
w_{d,n} \;&\sim\; \mathrm{Multinomial}\!\left(\sum_{k} \theta_{d,k} \beta_k\right)
\end{aligned}
```

Canonical ProdLDA uses a **logistic-normal prior** whose parameters are the
Laplace approximation to a symmetric `Dirichlet(α)`:
`μ_{0,k} = log α_k − (1/K)∑_j log α_j` (`= 0` for symmetric α) and diagonal
`Σ_{0,kk} = (1/α_k)(1 − 2/K) + (1/K²)∑_j 1/α_j` — chosen so `softmax(z)`
approximates `Dirichlet(α)` on θ, which is what transplants LDA's Dirichlet
sparsity into the latent space. The implementation here uses the common
simplification `z_d ∼ N(0, I_K)`, which keeps the (symmetric-α) zero mean
but drops the Dirichlet-matching covariance.

The key trick is **collapsing** topic assignment over its
categorical posterior: rather than sampling
`z_n \sim \mathrm{Cat}(\theta)` and `w_n \sim \mathrm{Cat}(\phi_z)`,
the model writes the document likelihood as
`w_d \sim \mathrm{Mult}(\theta_d^\top \beta)`. This is a **product
of experts** parameterisation (hence "Prod-LDA") — each topic is a
multiplicative factor over the vocabulary rather than a mixture
component.

The encoder is a 2-layer MLP that amortises inference:
`q(z_d \mid w_d) = \mathcal{N}(\mu_\phi(w_d), \mathrm{diag}\,\sigma^2_\phi(w_d))`.
Training maximises the standard ELBO

```math
\mathcal{L}(d) \;=\; \mathbb{E}_{q(z_d|w_d)}[\log p(w_d \mid z_d)] \;-\; \mathrm{KL}\!\big(q(z_d \mid w_d) \,\Vert\, p(z)\big)
```

with the reparameterisation trick `z = \mu + \sigma \odot \epsilon`,
`\epsilon \sim \mathcal{N}(0, I)`. The KL term against the (logistic-normal)
prior — `\mathcal{N}(0, I)` in the simplified implementation used here —
keeps the latent close to a Gaussian, and the softmax composition
produces a θ on the simplex without an explicit Dirichlet prior.

**Why this matters for HSI**: ProdLDA is faster to fit than LDA on
large corpora, supports any reparameterisable prior, and ships
end-to-end through PyTorch / Pyro on GPU. The **trade-off** is that
the symmetric Dirichlet prior on `\theta` is replaced by a Gaussian
prior on `z`; the resulting `\theta` distributions are typically
**less sparse** than canonical LDA's. Operationally this means
ProdLDA topics tend to be more coherent (high c_v) but **less
class-discriminative** when used as features — a tradeoff cycles 61–63
exposed empirically (see [Deep Representations §9.3](Deep-Representations#93-coherence-vs-discriminability-tradeoff-cycle-62)).

## 20. ETM — Embedded Topic Model

ETM (Dieng, Ruiz & Blei 2020) keeps ProdLDA's encoder + amortised VI
machinery but **factorises the topic-word matrix** through learned
**word embeddings**:

```math
\begin{aligned}
\rho \;&\in\; \mathbb{R}^{V \times E} \quad &&\text{(word embeddings)} \\
\alpha_k \;&\in\; \mathbb{R}^{E} \quad &&\text{(topic embedding for topic } k\text{)} \\
\beta_k \;&=\; \mathrm{softmax}(\rho \, \alpha_k) \;\in\; \Delta^{V-1}
\end{aligned}
```

The topic-word distribution `\beta_k` is a **softmax over inner
products** `\langle \rho_v, \alpha_k\rangle` rather than a free
parameter in `\mathbb{R}^V`. This is a low-rank factorisation:

```math
\widetilde{\beta} \;=\; \rho\, \alpha^\top \;\in\; \mathbb{R}^{V \times K}, \qquad
\mathrm{rank}(\widetilde{\beta}) \;\le\; E
```

with `E = 64` in this project (env `embed_dim`). For the typical
HSI vocabulary `V = 103` (Pavia U) to `V = 204` (Salinas / Salinas-A,
the largest among the labelled set after the canonical correction),
`E = 64` is a meaningful regulariser: the topic-word matrix is
constrained to live on a `64`-dimensional subspace of
`\mathbb{R}^{V \times K}`, **smoothing topics in embedding
space**.

The same ELBO as ProdLDA is optimised; only the decoder
parameterisation changes. In code:

```python
# encoder: identical to ProdLDA
mu, logvar = encoder(w_d)            # (B, K), (B, K)
z = mu + torch.randn_like(mu) * (0.5 * logvar).exp()
theta = F.softmax(z, dim=-1)         # (B, K)
# decoder: low-rank
beta = F.softmax(rho @ alpha.T, dim=0).T   # (K, V)
recon_logits = torch.log(theta @ beta + 1e-12)   # (B, V)
loss_recon = -(w_d * recon_logits).sum(-1).mean()
loss_kl    = -0.5 * (1 + logvar - mu.pow(2) - logvar.exp()).sum(-1).mean()
elbo       = -(loss_recon + loss_kl)
```

(see [`build_neural_topic_models.fit_etm`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/data-pipeline/build_neural_topic_models.py).)

**Why this matters for HSI**: on small spectral vocabularies
(`V` ≈ 100–250 bands), ETM's low-rank decoder prevents the
"two random disjoint band subsets carry similar likelihood" failure
mode that ProdLDA can fall into. Cycles 61 + 63 measured ETM > ProdLDA
on KMeans-vs-label ARI on **6/6 labelled scenes** with N=5 seed
averaging. The cost is a slight regression on c_v topic coherence
(ProdLDA wins c_v 6/6) — the embedding constraint smooths topics
**spatially** (in `\rho`-space) at the price of slightly less
peaked top-N word lists.

## 21. Topic Coherence (c_v) — Formal Definition

The c_v metric (Röder, Both & Hinneburg 2015) used throughout the
project — exposed at `/api/topic-variants/<variant>/<scene>.json`
and in cycle 62's `/api/neural-topic-comparison/<scene>` — is a
sliding-window NPMI-based measure. Given topic `k` with top-`N`
words `T_k = (w_{k,1}, \ldots, w_{k,N})`:

1. **Sliding-window co-occurrence** with window size `s = 110`
   (gensim default). For every word pair `(w_i, w_j)` count the
   number of windows in the corpus where both appear:
   `\#(w_i, w_j; s)`.
2. **Normalised Pointwise Mutual Information** for each pair:

   ```math
   \mathrm{NPMI}(w_i, w_j) \;=\; \frac{\log \frac{P(w_i, w_j)}{P(w_i) P(w_j)}}
                                 {-\log P(w_i, w_j)}
   ```

   bounded in `[-1, 1]`, with 1 = perfect co-occurrence and 0 = independence.
3. **Topic context vector** for each `w_i \in T_k`:
   `\vec{v}_{T_k}(w_i) \;=\; \big( \mathrm{NPMI}(w_i, w_j) \big)_{j=1}^{N}`.
4. **Cosine similarity** between each context vector and the
   topic centroid `\bar{v}_{T_k} = \frac{1}{N}\sum_j \vec{v}_{T_k}(w_j)`:
   `\cos(\vec{v}_{T_k}(w_i), \bar{v}_{T_k})`.
5. **c_v score** is the mean cosine over the top-`N` words:

   ```math
   c_v(T_k) \;=\; \frac{1}{N} \sum_{i=1}^{N} \cos\!\big(\vec{v}_{T_k}(w_i),\, \bar{v}_{T_k}\big)
   ```

   per-topic, then averaged over topics for the scene-level score.

**On dense band-frequency vocabularies** (every document contains
every band token at some count), the alternative coherence
metrics degenerate:

- `c_npmi` saturates near 0 because raw co-occurrence
  probabilities are uniformly high.
- `u_mass` (the log-conditional `\log \frac{P(w_i, w_j) + \epsilon}{P(w_j)}`)
  saturates near 0 for the same reason.

This is why cycle 62 reports **c_v as the meaningful coherence
metric** for HSI band-frequency tokens, with `c_npmi` and `u_mass`
included only for completeness.

## 22. Multi-Seed Stability Estimators (cycles 19, 60, 63)

Given `N` seed-trained fits of a method, with per-seed metrics
`\{m_1, m_2, \ldots, m_N\}` (e.g. KMeans-vs-label ARI), the project
reports four point summaries:

```math
\widehat{\mu}_N \;=\; \frac{1}{N} \sum_{i=1}^N m_i, \qquad
\widehat{\sigma}_N^2 \;=\; \frac{1}{N} \sum_{i=1}^N (m_i - \widehat{\mu}_N)^2
```

(biased σ² to match `numpy.std(..., ddof=0)` defaults), plus the
sample minimum and maximum. The **standard error of the mean**

```math
\mathrm{SE}(\widehat{\mu}_N) \;=\; \frac{\widehat{\sigma}_N}{\sqrt{N}}
```

is the headline uncertainty quantity for cross-method comparisons:
doubling N halves the SE. Cycle 60's bump from `N=15` to `N=30`
on `deep_seed_stability` therefore **reduces SE by `\sqrt{2} \approx 1.41×`**;
cycle 63's `N=5` ProdLDA + ETM sweep gives the first variance
estimate for those neural variants.

For **inter-seed agreement** (an instability proxy independent of
ground truth), the project uses the off-diagonal mean of the
seed-pair adjusted Rand index matrix:

```math
\mathrm{ARI_{off}^{(N)}} \;=\; \frac{1}{N(N-1)} \sum_{i \ne j} \mathrm{ARI}\!\big(\mathrm{cluster}(Z_i),\, \mathrm{cluster}(Z_j)\big)
```

with `Z_i` the per-seed latent matrix and `\mathrm{cluster}(\cdot)`
a fixed clustering algorithm (KMeans at K = n_classes). High
`ARI_{off}` means the method finds the same partition regardless
of seed; low means the latent geometry is seed-sensitive.

**Bayesian-decisive comparisons** between methods (cycles 22,
30, 54) sample a hierarchical normal posterior over per-fold or
per-seed observations:

```math
m_{i, j} \;=\; \mu_\text{method}[m_i] \;+\; \alpha_\text{scene}[s_i] \;+\; \gamma_\text{fold}[f_i] \;+\; \epsilon, \quad \epsilon \sim \mathcal{N}(0, \sigma)
```

with weakly informative priors `\mu_\text{method} \sim \mathcal{N}(0, 1)`,
`\alpha \sim \mathcal{N}(0, 0.5)`, `\gamma \sim \mathcal{N}(0, 0.2)`,
`\sigma \sim \mathrm{HalfNormal}(0.5)`. The decisive question is

```math
P\!\big(\mu_\text{method}[a] > \mu_\text{method}[b] \,\big|\, \mathrm{data}\big),
```

estimated by counting the fraction of posterior draws where the
inequality holds. Values `\ge 0.95` are reported as decisive
(see [Bayesian Method Comparison §2.5](Bayesian-Method-Comparison)
for the cycle-54 worked example).

## 23. Bayes Inversion · P(topic | label) From P(label | topic)

Cycle 104 added the inverse heatmap on the Workspace `topiclabel`
tab. It is computed **client-side** from the existing
`topic_to_data` payload — no new builder, no new API — using a
single application of Bayes' rule:

```
P(topic = k | label = l)
    = P(label = l | topic = k) · P(topic = k)  /  P(label = l)
    = N_k · P(L = l | k)
      / Σ_{k'} [ N_{k'} · P(L = l | k') ]
```

where:

- `P(L = l | k)` is `p_label_given_topic_dominant[k][l].p`,
  already in the JSON (the forward direction)
- `N_k = docs_per_topic_dominant[k]` is the canonical count
  estimate of `P(k)` up to a constant — also already in the JSON

The denominator `P(L = l)` is `Σ_{k'} N_{k'} · P(L = l | k')` and
cancels the unknown constants so the result is a proper
probability per label row (rows sum to 1 when at least one topic
has non-zero mass on that label).

**Why client-side.** The whole topic-to-data payload is loaded
by the `topiclabel` tab as the user opens it; recomputing the
K × n_classes inverse matrix with a `useMemo` block costs <1 ms
in the browser even on a phone. Adding a backend endpoint would
have introduced a network round-trip and an artifact that has to
be kept in sync with the forward direction. Both directions of
the joint distribution are now toggle-able from a single shared
computation. See the inline implementation in
`frontend/src/pages/Workspace.tsx` (TopicLabelTab).

## 24. Topic-Topic Cosine Similarity And The Threshold-Edge Graph

Cycle 105 added the topic↔topic similarity graph overlay on the
Workspace `topics` tab. The graph uses two precomputed
quantities from `topic_views.json`:

1. **Node positions** = `topic_intertopic_2d_js`, the classical
   MDS (`sklearn.manifold.MDS`) of the K × K
   Jensen-Shannon-distance matrix between `phi_k`. JS distance
   is the metric the LDAvis convention uses for the intertopic
   map, and the MDS embedding is bounded in [0, 1] · K-dependent
   units (rescaled to the SVG viewport in the React component).
2. **Edge weights** = derived from `topic_distance_cosine`, the
   K × K cosine-distance matrix on the L2-normalised topic
   spectra. The frontend converts each pair (i, j) to a
   similarity `s_{ij} = 1 − d_{ij}^{cos}` clamped to [0, 1].

The user controls a threshold `tau` ∈ [0.30, 0.95] (default 0.70)
via a slider. An edge between (i, j) is drawn iff
`s_{ij} ≥ tau`, with edge thickness encoding `s_{ij}^2` and edge
opacity boosted when either i or j is the currently-selected
topic.

**Honest framing.** The MDS coordinates already are a faithful
2D embedding of the topic relationships (under the JS metric).
What cycle 105 added is not "a new force-directed layout" but
the **explicit edge overlay and threshold control**, which lets
the reader ask "which pairs are similar enough to confuse?"
without having to read off precise positions in the cloud. The
co-installed top-6-pairs side panel lists the highest-similarity
pairs numerically — a tabular companion to the visual graph.

**Empirical typical regime** on Indian Pines and Salinas at
K = 12: max pairwise similarity is in the 0.85–0.92 range
between topics covering closely-related land covers (e.g.
*Corn-mintill* vs *Corn-notill*); the median is around
0.45–0.55; the bottom decile sits near 0.20. The default
threshold of 0.70 draws roughly 5–10 edges out of
K·(K−1)/2 = 66 possible pairs — the sweet spot for legibility.

The complementary "what distinguishes A from B?" view is
unlocked by `topic_pair_log_odds` (cycle 116 surface):
`l_{ij}(w) = log(P(w | k_i) / P(w | k_j))` ranked descending
gives the tokens most characteristic of topic i over topic j.
Together, §23 (Bayes inversion at the label level), §24 (cosine
similarity graph at the topic level), and the cycle-116
log-odds panel cover the three main "compare two topics"
questions: where do they overlap in label space, how close are
they in spectral space, and which words distinguish them.

## 25. Topic-Routed-Soft Prediction Per Document (cycle 120, 122)

The topic-routed-soft classifier surfaced at the dataset level
since cycle 26 (`/api/topic-routed-classifier/<scene>`) decomposes
into a simple per-doc inner product whenever the per-topic label
distribution is already available. Cycle 120 added the per-doc
view to the Workspace `raster` tab top-docs preview; cycle 122
extended it to any clickable pixel via the c121 theta_grid sidecar.

### 25.1 Formula

For a document `d` with K-simplex topic mixture vector
`θ_d ∈ Δ^{K-1}` and per-topic label distribution
`P(L | t = k) ∈ Δ^{|L|-1}` (the JSON field
`p_label_given_topic_dominant`):

```
P(L = l | d) = Σ_{k=0}^{K-1}  θ_d[k] · P(L = l | t = k)
```

This is the marginalisation of label over topic conditional on the
document. It is the *soft* version of the classical topic-routed
classifier: a hard router would pick `argmax_k θ_d[k]` and use the
dominant topic's `P(L | t = argmax)` directly.

### 25.2 Renormalisation

In edge cases — labels for which every topic ships an exactly-zero
posterior probability in the `topic_to_data` payload — the sum
`Σ_l P(L = l | d)` may fall slightly below 1.0. The implementation
explicitly renormalises:

```
P̃(L = l | d) = P(L = l | d) / Σ_{l'} P(L = l' | d)
```

so the rendered top-K predictions present clean per-cent values.

### 25.3 Cost

`O(K · |L|)` per document — well under 1 ms in JavaScript for K = 12
and |L| ≤ 20. Both the top-docs (c120, K × ≤8 docs per topic) and
the per-pixel handler (c122, K floats per click) recompute in place
on each render rather than caching.

### 25.4 Honest framing

This is not the same prediction the offline-validated supervised
benchmark uses for ARI / NMI / macro-F1 reporting (those go through
the full `build_topic_routed_classifier` pipeline including the
per-fold logistic regression on top of θ). The per-doc / per-pixel
panel exposes the *components* of the soft routed classifier so
the user can build intuition for what θ-routing predicts at a
specific location — useful for inspection, not as a replacement for
the cross-validated metric.

## 26. Band-Mask Refits (cycle 126)

The Step 8 band-mask sweep (`build_band_masked_topic_models.py`)
asks: how do the recovered topics change when the LDA fit only
sees a band-restricted view of the spectrum? The builder evaluates
four masks against the canonical V1 / band-frequency / uniform-Q=8
fit:

### 26.1 Mask definitions

Let `λ_b ∈ ℝ_+` denote the wavelength of band `b ∈ {0, …, B-1}`
in nanometres. The mask `m: {0,…,B-1} → {True, False}` selects
which bands enter the doc-term matrix.

| Mask | `m(b) = True` iff |
|---|---|
| `vnir` | `400 ≤ λ_b ≤ 1100` |
| `swir` | `1100 ≤ λ_b ≤ 2500` |
| `no_water` | `λ_b ∉ [1350, 1430] ∪ [1800, 1950] ∪ [2480, 2500]` |
| `top_50_fisher` | `b ∈ argtop_50 (F_b)` where `F_b` is the per-band Fisher discriminant ratio from `band_cards.json` |

### 26.2 Doc-term restriction

Given the canonical band-frequency wordification
`c_{d,b} = quantise(I_d(λ_b), Q=8) ∈ {0, …, Q}`, the masked
doc-term matrix is simply:

```
c'_{d,b'} = c_{d, σ(b')}     for b' ∈ {0, …, |m|-1}
```

where `σ` is the strictly-increasing reindexing of the kept band
positions. The corpus shape goes from `D × B` to `D × |m|`.

### 26.3 Refit + diagnostics

The LDA fit is reset (priors, online VB, seed all identical) so
the only changing axis is the band selection. The builder reports:

- **Perplexity (train)**: `exp(- 1/n_words · Σ log p(w_n | model))`
  on the same training corpus. Lower is better.
- **ARI(argmax θ_d, label)**: agreement between the dominant topic
  per pixel and the ground-truth label, via adjusted Rand index.
  Higher is better.

These two scalars are the most actionable summary: an *increase*
in ARI under a mask means the masked bands carry label-discriminative
signal that LDA was being distracted from. A *decrease* in ARI under
a mask means the masked bands were carrying label-discriminative
signal that the mask removed.

### 26.4 Skip rule

Any (scene, mask) with `|m| < 8` is skipped — a K=12 topic model
needs a vocabulary much larger than K to avoid degeneracy. Pavia U
(VNIR-only 430–860 nm) skips `swir` entirely and `no_water` is a
no-op (it's already inside the VNIR water-band-free window).

### 26.5 Honest framing

The masks are coarse research-grade selections, not calibrated
preprocessing. The `top_50_fisher` mask uses Fisher ratios computed
on the *un*masked spectrum, which means the band ranking is itself
informed by the full spectrum — this is fine for an exploratory
"which 50 bands matter most for labels?" probe but is *not* a clean
information-theoretic ablation. For a clean ablation one would need
to compute Fisher ratios per-mask, which we don't ship.

## 27. Band-Mask Canonical Comparison (cycle 127)

The cycle 126 band-mask sweep produces refits but no apples-to-apples
diff against the canonical fit. Cycle 127's post-processor closes
this gap with three pairing metrics:

### 27.1 Paired ARI on dominant-topic maps

Let `D_c[i] ∈ {0, …, K_c − 1}` and `D_m[i] ∈ {0, …, K_m − 1}` be
the canonical and masked dominant-topic maps at pixel `i`. On the
pixel subset `S` where both are labelled (neither carries the 255
sentinel), the paired adjusted Rand index is:

```
ARI_paired = ARI(D_c[S], D_m[S])
```

This is the cleanest summary of "how much did the topic assignment
shift?". `ARI = 1` means the two fits make identical clustering
decisions modulo a relabelling of topic ids. `ARI ≈ 0` means the
two clusterings are no more aligned than chance.

### 27.2 Hungarian topic-id alignment

ARI is invariant to topic-id permutations, but for *interpretation*
we want to know which masked topic corresponds to which canonical
one. Build the K_c × K_m confusion matrix `C[k, j] = #{i ∈ S :
D_c[i] = k ∧ D_m[i] = j}`, then solve

```
σ* = argmax_σ Σ_k C[k, σ(k)]
```

via Hungarian on `−C` (pad with low values when K_c ≠ K_m). The
solution σ\* maps each canonical topic id to its best-matched
masked topic id.

### 27.3 Swap rate under the alignment

```
swap_rate = (1 / |S|) Σ_i 𝟙[D_m[i] ≠ σ*(D_c[i])]
```

This is the fraction of pixels whose dominant topic changes after
the masked topics have been relabelled to match canonical ones.
Strictly stronger than raw paired ARI for diagnosis: it ignores
permutation noise and reports the *residual* assignment shift.

### 27.4 P(L | t) KL on aligned pairs

For each canonical topic `k` with σ*(k) = j, compute

```
KL_k = KL(P_c(L | t = k) || P_m(L | t = j))
```

with both distributions taken over the shared label set. Report
mean and max across the K topic pairs. A high `max KL_k` flags
a *single* topic whose label-distribution meaning shifted under
the mask; a high `mean KL_k` flags pervasive drift.

### 27.5 Empirical finding

Across the 23 successful (scene, mask) tuples, the most striking
result is that **KSC + Botswana have paired ARI ≈ 0.01 under every
mask** — their canonical-fit topic assignments are not robust to
band-restriction. The opposite extreme is **Salinas-A under SWIR-
only with paired ARI = 0.77** — keeping only SWIR bands recovers
nearly the same topic structure as the full-spectrum canonical fit.
This kind of robustness diagnostic is what the band-mask sweep was
designed to surface; cycle 127 reports it numerically.

## 28. Wordification Extension V13..V20 — Formal Definitions

The original twelve recipes (V1..V12) are documented in section 6 of
[Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification).
The 2026-05-28 extension adds seven new wordifications. We give the
formal mathematical construction for each below.

### 28.1 V14 — Continuous-Wavelet (Morlet) Tokens

The continuous wavelet transform (CWT) of a normalised spectrum
`x : [1, B] → ℝ` at scale `s` and band-position `τ` is

```
W_x(s, τ) = ∫ x(b) · (1 / √s) · ψ*((b - τ) / s) db
```

with `ψ` the complex Morlet mother wavelet
`ψ(t) = π^(-1/4) · exp(i·ω₀·t) · exp(-t²/2)` (`ω₀ = 6` in the
implementation). The build discretises 16 log-spaced scales
`{s_i}_{i=1..16}` and partitions the band axis into 8 equal-width
position buckets `{P_j}_{j=1..8}`; the per-cell magnitude is

```
C_{i,j} = max_{τ ∈ P_j} |W_x(s_i, τ)|
```

The 16 cells with the largest magnitude per pixel become tokens
`(i, j)`. Vocabulary `|V_{V14}| = 16 · 8 = 128`; document length is
exactly 16.

### 28.2 V17 — Sparse-Coding Dictionary Atoms

An over-complete dictionary `D ∈ ℝ^{B × K}` with `K = 64` atoms is
trained on the per-scene labelled-pixel matrix `X ∈ ℝ^{D × B}` via
`MiniBatchDictionaryLearning` minimising

```
L(D, A) = (1/(2D)) · ||X - A·Dᵀ||²_F + α · ||A||_1
```

with the LASSO-LARS solver constrained to `n_nonzero = 8` non-zero
coefficients per pixel (`α = 1.0`, `max_iter = 100`,
`random_state = 42`). The decoded sparse coefficients `α_{d,k}` are
absolute-valued and per-atom percentile-binned into `Q = 8` cells.
Each non-zero coefficient emits one token `(atom k, abundance bin)`,
yielding `|V_{V17}| = K · Q = 512` and document length up to 8.

### 28.3 V18 — Graph-Laplacian Eigenvector Tokens

Given the normalised pixel matrix `X ∈ ℝ^{D × B}`, build the k-NN
cosine-affinity graph (`K_NN = 10`):

```
A_{ij} = exp(-‖x_i - x_j‖² / σ²) · 1[j ∈ kNN(i) ∪ i ∈ kNN(j)]
```

with `σ = median(d_ij)` over the k-NN edges. The symmetric-normalised
Laplacian is

```
L_sym = I - D^(-1/2) · A · D^(-1/2)
```

with `D = diag(∑_j A_{ij})`. Following Belkin–Niyogi (2003) we **discard
the trivial smallest-eigenvalue eigenvector** (`λ ≈ 0`, the degree-weighted
constant `φ_0 = D^{1/2}·1`, which carries no manifold structure) and use the
next `K_e = 16` non-trivial eigenvectors `λ_1 ≤ λ_2 ≤ … ≤ λ_{K_e}` to
capture the manifold structure:

```
L_sym · φ_k = λ_k · φ_k,   0 = λ_0 < λ_1 ≤ λ_2 ≤ … ≤ λ_{K_e}   (φ_0 dropped)
```

For each pixel `d` and each eigenvector `k`, the projection
`φ_k(d) = φ_k[d]` is percentile-binned into `Q = 8` buckets. One
token is emitted per axis:

```
wordify_{V18}(x_d) = { (k, bin_Q(φ_k(d))) : k = 1..K_e }
```

Vocabulary `|V_{V18}| = K_e · Q = 128`; document length exactly 16.

### 28.4 V19 — UMAP Coordinate Tokens

A 3-D UMAP embedding `U(X) ∈ ℝ^{D × 3}` is computed with
`n_neighbors = 15`, `min_dist = 0.1`, `random_state = 42`. Each
coordinate axis is percentile-binned into `Q = 8` cells. One token
per axis per pixel: `(axis a, bin_Q(U_d^a))`. Vocabulary
`|V_{V19}| = 3 · Q = 24`; document length exactly 3.

UMAP itself optimises a fuzzy-simplicial-set cross-entropy
(McInnes–Healy 2018):

```
C(U) = ∑_{ij} [μ_{ij} log(μ_{ij}/ν_{ij}) + (1 − μ_{ij}) log((1 − μ_{ij})/(1 − ν_{ij}))]
```

with high-dimensional simplicial weights `μ_{ij}` and the embedding
weights `ν_{ij}(d) = (1 + a · d^{2b})^(-1)` at output distance `d`.

### 28.5 V20 — Mutual-Information-Weighted Bands

The only label-aware recipe in the sweep. **Step 1**: per-band mutual
information with labels via the Kraskov estimator (Kraskov–Stögbauer–
Grassberger 2004):

```
Î(x_b; y) = ψ(k) − ⟨ψ(n_x + 1) + ψ(n_y + 1)⟩ + ψ(N)
```

implemented in `sklearn.feature_selection.mutual_info_classif` with
`random_state = 42`. **Step 2**: normalise into integer copy counts

```
w_b = round((Î(x_b; y) / max_{b'} Î(x_{b'}; y)) · w_max),
w_max = 8
```

**Step 3**: emit MI-weighted **joint (band, bin) tokens** — i.e.
V3-alphabet tokens, with band `b` replicated `w_b` times (the V1
band-frequency *idea* re-emitted on the V3 alphabet; the MI weight acts on
band copy-counts, not on the token type)

```
wordify_{V20}(x_d) = ⨄_{b=1..B} w_b · {(b, bin_Q(x_{d,b}))}
```

Vocabulary matches V3 (the token is the joint `(band, bin)` type, not a
bare band): `|V_{V20}| = B · Q`. Document length is
`∑_b w_b`, typically a few × B. Bands with zero MI emit zero copies
and collapse out of the document, sharpening the LDA likelihood on
the discriminative subspectrum.

### 28.6 V13 — Vector-Quantised VAE Codebook

Briefly (full derivation in van den Oord–Vinyals–Kavukcuoglu 2017):
the encoder `f_φ : ℝ^B → ℝ^{M · D_z}` produces M sub-vectors per
pixel (`M = 4`, `D_z = 32`). A learnt codebook
`E ∈ ℝ^{K_c × D_z}` (`K_c = 32`) snaps each sub-vector to its
nearest codeword:

```
z_q^m(x_d) = argmin_{e ∈ E} ‖f_φ(x_d)^m − e‖²
```

Training minimises reconstruction + commitment loss with the
straight-through gradient estimator:

```
L = ‖x_d − g_θ(z_q(x_d))‖²
  + ‖sg[f_φ(x_d)] − z_q‖²
  + β · ‖f_φ(x_d) − sg[z_q]‖²,   β = 0.25
```

After training, each pixel emits M = 4 tokens `(m, codeword index)`,
yielding `|V_{V13}| = M · K_c = 128` and document length 4.

### 28.7 V15 — Spectral Indices

For a set of common remote-sensing indices `{NDVI, MNDWI, NBR, NDSI,
EVI, SAVI}`, each is computed from approximate VNIR/SWIR band
indices and percentile-binned into `Q = 8` cells. Example: NDVI =
`(NIR − RED) / (NIR + RED + ε)`; SAVI =
`((NIR − RED) / (NIR + RED + L)) · (1 + L)` with `L = 0.5`.
Vocabulary `|V_{V15}| ≤ N_idx · Q ≤ 48`; document length equals the
number of indices computable from the scene's wavelength range.

### 28.8 V16 — Foundation-Model Embedding Tokens (Scaffolded)

V16 is reserved for tokens derived from a frozen pre-trained
hyperspectral foundation model. The reference implementation targets
HyperSIGMA (Wang et al. 2024, TPAMI 2025; arXiv:2406.11519), a
billion-parameter ViT pre-trained on the HyperGlobal-450K dataset.
The pipeline is

```
z_d = HyperSIGMA(x_d) ∈ ℝ^{D_z}
```

with `D_z` model-dependent (typically 768 or 1024). The embedding is
then quantised into LDA-compatible tokens by one of three codebooks:

* Product quantisation (`M = 4`, `K_c = 64`): vocabulary 256
* Mini VQ-VAE codebook (`K_c = 128`): vocabulary 128
* k-means clusters (`k = 200`): vocabulary 200

V16 is implemented in `data-pipeline/build_wordifications_v16.py`
with the embedding call raising `NotImplementedError` until the
foundation-model weights are vendored.

### 28.9 Cross-Recipe Summary Table

| Recipe | Vocabulary size | Doc length | Learnt? | Label-aware? |
|---|---|---|---|---|
| V1 | B | B | no | no |
| V3 | B·Q | B | no | no |
| V12 | B·Q | B | unsupervised | no |
| V13 | M·K_c = 128 | M = 4 | unsupervised | no |
| V14 | 128 | 16 | no | no |
| V15 | ≤ 48 | ≤ 6 | no | no |
| V16 | 128–256 | 4–M | unsupervised (foundation) | no |
| V17 | K·Q = 512 | ≤ 8 | unsupervised | no |
| V18 | K_e·Q = 128 | 16 | unsupervised | no |
| V19 | 24 | 3 | unsupervised | no |
| V20 | B·Q | ∑_b w_b | no | **yes** |

V20 is the only label-aware recipe; on Indian Pines it wins F-2
coherence and F-7 NMI together (F-1 macro-F1 is a non-discriminating
tie at ~0.86, won nominally by V2). See
[Backend Architecture and Payloads](Backend-Architecture-and-Payloads)
§13.4 and the internal tech report 03 for the per-cell numbers.

## 29. References For This Page

The original LDA paper, the variational Bayes online algorithm, the
coherence proxies, and the PM-LDA reference are listed on the
[References](References) page. The hierarchical inference scheme is
introduced in Egaña et al. 2020 and reformulated in Santibáñez-Leal et
al. 2022 (the A39 paper); see [Scientific Thesis and Method](Scientific-Thesis-and-Method)
section 4 for the project-level statement.

Additional references introduced by §19–§22:

- Srivastava & Sutton (2017), *Autoencoding Variational Inference
  for Topic Models*, ICLR.
  [`arXiv:1703.01488`](https://arxiv.org/abs/1703.01488)
- Dieng, Ruiz & Blei (2020), *Topic Modeling in Embedding Spaces*,
  TACL 8, 439-453.
  [`arXiv:1907.04907`](https://arxiv.org/abs/1907.04907)
- Röder, Both & Hinneburg (2015), *Exploring the Space of Topic
  Coherence Measures*, WSDM '15.
  [`doi:10.1145/2684822.2685324`](https://doi.org/10.1145/2684822.2685324)
- Kingma & Welling (2014), *Auto-Encoding Variational Bayes*,
  ICLR. (The β-VAE backbone behind §11 and the encoder used in
  §19 and §20.) [`arXiv:1312.6114`](https://arxiv.org/abs/1312.6114)
- Higgins et al. (2017), *β-VAE: Learning Basic Visual Concepts
  with a Constrained Variational Framework*, ICLR. (β
  parameterisation in `build_representations.fit_beta_vae`.)
