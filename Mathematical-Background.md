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
result for uniform quantisation, see Gersho & Gray 1992). For `Q = 64`
the rms error is `~0.0036`; for `Q = 256` it drops to `~0.0009`.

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
The Hungarian algorithm (Kuhn 1955, Munkres 1957) solves this in
**O(K³)** time. The project uses the SciPy implementation:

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
permutation. The Procrustes problem is:

```
R* = argmin_{R ∈ O(K)}  ‖ Z_a R − Z_b ‖_F²
```

where `O(K)` is the orthogonal group of `K × K` matrices. The
closed-form solution uses the SVD of the cross-product:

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

Spearman ρ is the Pearson correlation of the **ranks** of the two
variables:

```
rho = 1 - 6 Σ d_i² / (n(n² - 1))
```

where `d_i` is the difference between the rank of `recon_error_i`
and the rank of `is_misclassified_i ∈ {0, 1}`.

Implementation: `scipy.stats.spearmanr`.

## 17. Hierarchical Bayesian Comparison Of Methods

For the multi-method comparison panels (B-3 + classification
benchmarks; HIDSAG regression panel) the per-method effects are
compared using a hierarchical normal model in PyMC. With 5
methods × 6 scenes × 5 folds = 150 observations of macro-F1, the
model is:

```
μ_method[m]  ~  Normal(0, 1)            for m = 1 .. 5
α_scene[s]   ~  Normal(0, 1)            for s = 1 .. 6
γ_fold[f]    ~  Normal(0, 0.5)          for f = 1 .. 5
σ            ~  HalfNormal(0.5)
y_i          ~  Normal(μ_method[m_i] + α_scene[s_i] + γ_fold[f_i], σ)
```

The hierarchical structure exploits two empirical facts: (i) the
fold-level variance is a nuisance, and (ii) the scene-level
variance is informative (Pavia U is harder than Salinas-A). Pooling
the per-method effect after the scene offset gives a sharper
posterior than any per-scene comparison.

Sampling: **NUTS** (No-U-Turn Sampler) at **4 chains × 1000 tune +
1000 draws = 8000 effective draws**; r-hat ≤ 1.01 across all
parameters. The posterior summary reports per-method `μ` and the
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

## 19. References For This Page

The original LDA paper, the variational Bayes online algorithm, the
coherence proxies, and the PM-LDA reference are listed on the
[References](References) page. The hierarchical inference scheme is
introduced in Egaña et al. 2020 and reformulated in Santibáñez-Leal et
al. 2022 (the A39 paper); see [Scientific Thesis and Method](Scientific-Thesis-and-Method)
section 4 for the project-level statement.
