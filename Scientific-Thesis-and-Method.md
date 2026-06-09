# Scientific Thesis and Method

This page states **what the project claims, what it does not claim, and
why** in technical terms. It is the entry point for any reader who
wants to understand the methodology before reading the data, validation
or engineering pages.

## 1. The Hypothesis

Classical hyperspectral analysis pipelines compress a sample, region,
or scene into a small set of representative spectra: a mean, a few
endmembers, or a class prototype. Pixels that disagree with that summary
are usually filtered out as noise (acquisition artifacts, illumination,
shadow, sensor dropouts).

This project takes the opposite view:

> **Spectral variability inside a sample, region, or scene is not noise.
> It is the most informative thing about the sample. The full
> distribution of spectra is a richer object than any single summary
> statistic.**

If that view is right, then the natural object to model is not "the
spectrum of the sample" but "the *distribution* of spectra produced by
the sample". This is exactly the situation that probabilistic topic
models were invented for in natural language processing: a document is
not a single word, it is a distribution of words; a corpus is not a
single document, it is a distribution of documents.

## 2. The NLP / HSI Analogy

The mapping is direct once we accept that a spectral object emits many
spectra and that intensities can be quantised into a finite alphabet:

| Natural language | Hyperspectral |
|---|---|
| Letter / character | Quantised reflectance level |
| Vocabulary (set of letters or words) | Set of possible quantised tokens — see [Corpus Construction](Corpus-Construction-and-Spectral-Wordification) |
| Word | One emitted spectral token (band, intensity bin, or band×intensity pair) |
| Document | One sampled object: a single spectrum, a patch, a sample, a region of interest, a class slice, a SLIC superpixel, or a sample's full hyperspectral cube |
| Corpus | All comparable documents built under one recipe |
| Topic | A probability distribution over spectral tokens (a recurring spectral regime) |
| Topic mixture θ | A probability distribution over topics for one document |
| Topic-routed model | A specialised classifier or regressor per dominant topic |

The choice of alphabet, word, and document is *the* design decision of
the project. It is treated as a first-class workflow step in the public
web product. The page
[Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification)
formalises every accepted recipe.

## 3. The LDA Generative Model

Latent Dirichlet Allocation (Blei, Ng, Jordan 2003) is the simplest
probabilistic topic model. It is the model this project uses as a
baseline; richer models such as PM-LDA (Zou & Zare 2017) and embedded
topic models (Dieng et al. 2020) are tracked as research extensions.

The plate notation of the model:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 220" role="img" aria-label="Plate notation of Latent Dirichlet Allocation">
  <style>
    .lbl { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 13px; fill: currentColor; }
    .sym { font-family: ui-serif, Georgia, serif; font-style: italic; font-size: 18px; fill: currentColor; }
    .node { fill: none; stroke: currentColor; stroke-width: 1.6; }
    .obs  { fill: rgba(180,196,224,0.45); stroke: currentColor; stroke-width: 1.6; }
    .plate { fill: none; stroke: currentColor; stroke-width: 1.2; stroke-dasharray: 4 4; }
    .arrow { fill: none; stroke: currentColor; stroke-width: 1.4; marker-end: url(#arr); }
  </style>
  <defs>
    <marker id="arr" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="currentColor"/>
    </marker>
  </defs>
  <circle class="node" cx="60"  cy="110" r="22"/>
  <text class="sym" x="60"  y="115" text-anchor="middle">α</text>
  <circle class="node" cx="170" cy="110" r="24"/>
  <text class="sym" x="170" y="115" text-anchor="middle">θ_d</text>
  <circle class="node" cx="320" cy="110" r="22"/>
  <text class="sym" x="320" y="115" text-anchor="middle">z_dn</text>
  <circle class="obs"  cx="450" cy="110" r="22"/>
  <text class="sym" x="450" y="115" text-anchor="middle">w_dn</text>
  <circle class="node" cx="600" cy="110" r="22"/>
  <text class="sym" x="600" y="115" text-anchor="middle">φ_k</text>
  <circle class="node" cx="700" cy="110" r="22"/>
  <text class="sym" x="700" y="115" text-anchor="middle">β</text>
  <line class="arrow" x1="84"  y1="110" x2="146" y2="110"/>
  <line class="arrow" x1="194" y1="110" x2="296" y2="110"/>
  <line class="arrow" x1="344" y1="110" x2="426" y2="110"/>
  <line class="arrow" x1="676" y1="110" x2="478" y2="110"/>
  <line class="arrow" x1="700" y1="88"  x2="600" y2="88"/>
  <rect class="plate" x="278" y="60" width="200" height="120" rx="8"/>
  <text class="lbl" x="468" y="170" text-anchor="end">N (words in d)</text>
  <rect class="plate" x="138" y="40" width="350" height="160" rx="10"/>
  <text class="lbl" x="478" y="194" text-anchor="end">D (documents)</text>
  <rect class="plate" x="568" y="60" width="64" height="120" rx="8"/>
  <text class="lbl" x="600" y="194" text-anchor="middle">K (topics)</text>
</svg>
```

Inside the **D** plate (one per document), the model draws a
topic-mixture vector and then, for every word position `n` in document
`d`, a latent topic and the observed word. Inside the **K** plate, the
model draws one word distribution per topic. Shaded nodes are observed,
unshaded are latent.

The full generative process is:

1. For each topic `k = 1, …, K`, draw a word distribution over the
   vocabulary of size `V`:
   `φ_k ~ Dirichlet(β)`, with `β ∈ R^V_{>0}`.
2. For each document `d = 1, …, D`:
   - Draw a topic mixture `θ_d ~ Dirichlet(α)`, with `α ∈ R^K_{>0}`.
   - For each token position `n = 1, …, N_d`:
     - Draw a latent topic `z_{d,n} ~ Categorical(θ_d)`.
     - Draw an observed word `w_{d,n} ~ Categorical(φ_{z_{d,n}})`.

The joint distribution is:

```
p(w, z, θ, φ | α, β) = ∏_k p(φ_k | β) · ∏_d p(θ_d | α) · ∏_n p(z_{d,n} | θ_d) · p(w_{d,n} | φ_{z_{d,n}})
```

LDA does **not** know that a word is a wavelength, an absorption depth,
or a quantised reflectance level. It only sees integer tokens drawn
from a vocabulary of size `V`. The whole scientific challenge of this
project is therefore the **choice of vocabulary and document
boundaries**: that is what makes the topics physically interpretable —
or not — once they are learned.

### What The Hyperparameters Control

- **α** (Dirichlet prior on θ). Small `α < 1` produces sparse topic
  mixtures (each document is dominated by a few topics). Large `α > 1`
  produces nearly uniform mixtures. The A39 paper used gensim's
  asymmetric `alpha='auto'` which learns this from data.
- **β** (Dirichlet prior on φ). Small `β` produces topics that
  concentrate probability mass on a few words; large `β` produces
  topics that spread mass uniformly. For spectral data, sparse topics
  are usually desired because each "regime" should select a few
  characteristic bands or intensity levels.
- **K** (number of topics). The paper used coherence score sweeps to
  pick `K`; the public app currently registers per-dataset choices in
  `data/derived/core/local_core_benchmarks.json`.

### Inference

LDA inference is the inverse of the generative process: given observed
words `w`, recover the posterior over topics `z`, mixtures `θ` and
word distributions `φ`. Two practical inference engines are used in
this project:

- **Gibbs sampling** — collapsed Gibbs (Heinrich 2005) integrates out
  `θ` and `φ` and samples directly from `p(z | w, α, β)`. This is what
  the original A39 notebook used through `gensim.LdaModel`.
- **Variational Bayes** — `scikit-learn`'s `LatentDirichletAllocation`
  uses online variational Bayes (Hoffman, Blei, Bach 2010), which is
  faster and what `data-pipeline/run_local_core_benchmarks.py` uses for
  reproducibility.

The two engines approximate the same target posterior but in
fundamentally different ways and do **not** share a common limit.
Collapsed Gibbs is asymptotically-exact MCMC: its samples converge in
distribution to the true posterior `p(z | w, α, β)`. Online variational
Bayes instead minimises `KL(q‖p)` over a fully-factorised (mean-field)
family and converges to the best in-family approximation `q*`, which
differs systematically from the true posterior (it typically
under-estimates posterior variance and locks onto a single mode). Because
the engines embody this structural approximation gap — not merely
finite-run sampling noise — checking **topic stability across seeds and
engines** is one of the validation blocks of the project: agreement of
topic claims under two differently-biased inference schemes is evidence of
robustness.

## 4. Why This Helps Spectral Inference

Once we have a topic mixture `θ_d` for each document `d`, the original
spectral / image classification or regression task can be enriched in
three concrete ways:

### 4.1 Topic-Mixture Features

Replace or complement raw-spectrum features with the `K`-dimensional
topic mixture `θ_d`. This compacts hundreds of spectral bands into a
small number of regime-aware coordinates. The `local_core_benchmarks`
runs explicitly compare *raw spectra*, *PCA features* and *topic
mixtures* as alternative features for the same downstream classifier
or regressor.

### 4.2 Topic-Routed Models (Hierarchical Inference)

Each document gets a dominant topic
`k* = arg max_k θ_{d,k}`. Train a separate local model `f_k` on
documents whose dominant topic is `k`. For a new document, predict by
either:

- the local model `f_{k*}` of its dominant topic (hard routing), or
- a topic-weighted mix `ŷ = Σ_k θ_{d,k} · f_k(x_d)` (soft routing).

This is the central idea of the **A39** paper and of the
**Egaña et al. 2020** *Minerals* paper. On private mineral data it
reduced the mean absolute error on copper recovery from ~4.57 (naive
per-spectrum baseline) to ~0.42 (LDA-V1 hard routing).

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 240" role="img" aria-label="Hierarchical topic-routed inference">
  <style>
    .box { fill: rgba(180,196,224,0.18); stroke: currentColor; stroke-width: 1.3; }
    .ttl { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 12px; font-weight: 600; fill: currentColor; }
    .txt { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 11px; fill: currentColor; }
    .arrow { fill: none; stroke: currentColor; stroke-width: 1.3; marker-end: url(#arr2); }
  </style>
  <defs>
    <marker id="arr2" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="currentColor"/>
    </marker>
  </defs>
  <rect class="box" x="10"  y="20" width="150" height="60" rx="6"/>
  <text class="ttl" x="20" y="42">New document d</text>
  <text class="txt" x="20" y="60">spectra → tokens</text>
  <text class="txt" x="20" y="74">via recipe R</text>
  <rect class="box" x="200" y="20" width="170" height="60" rx="6"/>
  <text class="ttl" x="210" y="42">LDA inference</text>
  <text class="txt" x="210" y="60">θ_d ∈ Δ^K</text>
  <text class="txt" x="210" y="74">topic mixture</text>
  <line class="arrow" x1="160" y1="50" x2="196" y2="50"/>
  <rect class="box" x="410" y="20"  width="160" height="40" rx="6"/>
  <text class="ttl" x="420" y="44">f_1 (topic 1 model)</text>
  <rect class="box" x="410" y="80"  width="160" height="40" rx="6"/>
  <text class="ttl" x="420" y="104">f_2 (topic 2 model)</text>
  <rect class="box" x="410" y="140" width="160" height="40" rx="6"/>
  <text class="ttl" x="420" y="164">…</text>
  <rect class="box" x="410" y="200" width="160" height="30" rx="6"/>
  <text class="ttl" x="420" y="220">f_K (topic K model)</text>
  <line class="arrow" x1="370" y1="50"  x2="406" y2="40"/>
  <line class="arrow" x1="370" y1="60"  x2="406" y2="100"/>
  <line class="arrow" x1="370" y1="70"  x2="406" y2="160"/>
  <line class="arrow" x1="370" y1="80"  x2="406" y2="215"/>
  <rect class="box" x="610" y="100" width="140" height="60" rx="6"/>
  <text class="ttl" x="620" y="124">ŷ = Σ_k θ_{d,k} f_k(x_d)</text>
  <text class="txt" x="620" y="142">soft topic routing</text>
  <line class="arrow" x1="572" y1="40"  x2="608" y2="115"/>
  <line class="arrow" x1="572" y1="100" x2="608" y2="125"/>
  <line class="arrow" x1="572" y1="160" x2="608" y2="135"/>
  <line class="arrow" x1="572" y1="215" x2="608" y2="145"/>
</svg>
```

### 4.3 Topic-Library Alignment

Compute the topic-word distribution `φ_k` and project it back onto a
spectrum-like signal (using the inverse of the wordification recipe).
Compare the resulting signals against external spectral libraries
(USGS, ECOSTRESS, HIDSAG library spectra, mineralogy references). The
overlap is **not** identification — a topic is not a mineral — but it
is a calibrated statement about which library references are closest
to each topic regime.

This is the design rationale behind the
[Offline Validation block 5](Offline-Validation-and-Benchmarks#35-block-5--spectral-library-alignment).

## 5. The Four Dataset Families

To keep the methodology honest, the project insists on classifying
every dataset into one of four families *before* any topic chart is
shown. Each family answers different questions and admits different
recipes. The full taxonomy is in
[Dataset Families and Sources](Dataset-Families-and-Sources).

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 220" role="img" aria-label="Four-family dataset taxonomy">
  <style>
    .box  { fill: rgba(180,196,224,0.18); stroke: currentColor; stroke-width: 1.4; }
    .ttl  { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 14px; font-weight: 600; fill: currentColor; }
    .txt  { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 11.5px; fill: currentColor; }
  </style>
  <rect class="box" x="10"  y="20" width="170" height="170" rx="8"/>
  <text class="ttl" x="20" y="44">Family A</text>
  <text class="txt" x="20" y="64">Individual labelled spectra</text>
  <text class="txt" x="20" y="82">e.g. USGS, ECOSTRESS</text>
  <text class="txt" x="20" y="106">document = one spectrum</text>
  <text class="txt" x="20" y="124">supervision = material label</text>
  <text class="txt" x="20" y="142">recipes = V1, V2, V3,</text>
  <text class="txt" x="20" y="158">absorption tokens</text>
  <text class="txt" x="20" y="178">supervised target = optional</text>
  <rect class="box" x="200" y="20" width="170" height="170" rx="8"/>
  <text class="ttl" x="210" y="44">Family B</text>
  <text class="txt" x="210" y="64">Labelled HSI/MSI scenes</text>
  <text class="txt" x="210" y="82">e.g. Indian Pines, Salinas, Pavia</text>
  <text class="txt" x="210" y="106">document = pixel, patch,</text>
  <text class="txt" x="210" y="124">class region, or superpixel</text>
  <text class="txt" x="210" y="142">supervision = pixel labels</text>
  <text class="txt" x="210" y="160">topic vs SLIC vs KMeans</text>
  <text class="txt" x="210" y="178">classification baselines</text>
  <rect class="box" x="390" y="20" width="170" height="170" rx="8"/>
  <text class="ttl" x="400" y="44">Family C</text>
  <text class="txt" x="400" y="64">Unlabelled HSI/MSI scenes</text>
  <text class="txt" x="400" y="82">e.g. Cuprite, Samson, Urban</text>
  <text class="txt" x="400" y="106">document = pixel, patch, ROI</text>
  <text class="txt" x="400" y="124">supervision = none</text>
  <text class="txt" x="400" y="142">topic regimes,</text>
  <text class="txt" x="400" y="160">SLIC, NMF unmixing,</text>
  <text class="txt" x="400" y="178">spectral-library alignment only</text>
  <rect class="box" x="580" y="20" width="170" height="170" rx="8"/>
  <text class="ttl" x="590" y="44">Family D</text>
  <text class="txt" x="590" y="64">Regions with measurements</text>
  <text class="txt" x="590" y="82">e.g. HIDSAG (this project)</text>
  <text class="txt" x="590" y="106">document = sample, patch,</text>
  <text class="txt" x="590" y="124">region; hierarchical</text>
  <text class="txt" x="590" y="142">supervision = lab measurements</text>
  <text class="txt" x="590" y="160">topic-routed regression,</text>
  <text class="txt" x="590" y="178">A39 hierarchical pipeline</text>
</svg>
```

The same recipe can be applied to multiple families, but the **claims
that can be drawn are family-dependent**. Only Family B and Family D
permit supervised inference. Only Family A and Family D permit material
or measurement-anchored interpretation. Family C is reserved for
exploratory regime visualisation, with an explicit caveat layer.

## 6. The Validation Discipline

Topic models are *attractive* to read: any visualisation of topic-word
distributions looks meaningful. That is why this project enforces a
**nine-block validation framework** before any claim is allowed in the
public app. Each visible chart in the public app must declare which
validation blocks have been run on its underlying data and which have
not. The full framework is in
[Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks).

The nine blocks at a glance:

1. **Corpus integrity** — vocabulary size, document count, length
   distribution, reversibility
2. **Topic stability** — across seeds, engines and random initial
   conditions
3. **Quantisation sensitivity** — across `Q` levels and binning schemes
4. **Document-definition sensitivity** — across pixel, patch, ROI,
   region, SLIC
5. **Spectral-library alignment** — for material and clay
   interpretation
6. **Spatial coherence and segmentation** — for image families
7. **Supervised downstream value** — for Family B and D
8. **Preprocessing and bad-band sensitivity** — for absorption-driven
   workflows
9. **Cross-scene transfer** — fit on one scene, evaluate on another

A claim that has not survived its applicable blocks is presented in
the public app as a **hypothesis**, not as a result.

## 7. What This Project Will Not Claim

- A topic is not a mineral, a class, a vegetation type, or a material.
  Topics are *probability distributions over spectral tokens*. Material
  interpretation is allowed only when external evidence supports it.
- Topic mixtures are not abundance fractions. NMF / unmixing baselines
  are present specifically to make this distinction explicit.
- A clustering or topic map of an unlabelled scene is not a
  classification map. Family C results are framed as exploratory.
- A coherent-looking topic chart on a single seed is not evidence.
  Multi-seed stability is a precondition for any topic claim.
- Better metrics on a single dataset are not evidence of generalisation.
  Cross-scene transfer is a separate validation block.

## 8. What This Project Will Claim

- That the **A39 corpus recipes** can be reproduced on public data,
  with their qualitative behaviour preserved.
- That **HIDSAG** allows a public, supervised reproduction of the
  hierarchical pipeline, with explicit per-family results and explicit
  caveats.
- That the topic-mixture pipeline is **competitive but not always
  dominant** against PCA-feature and raw-spectrum baselines, depending
  on family, dataset, preprocessing and split discipline.
- That spectral variability inside a sample is, in some quantifiable
  cases, an information source rather than noise — and that the cases
  where it is or is not so are the contribution of the project.

## 9. The Multi-Axis Evaluation Position

A topic model is a learned, interpretable, mixed-membership `K`-dim
compression. To establish that the topic space is useful as an
**intermediate representation**, the project ships a **multi-axis
battery** of evaluations rather than a single linear-probe verdict.
The full framework is documented in
[Multi-Axis Addendum B](Multi-Axis-Addendum-B); the position is:

> The fair comparison is **not theta vs raw** — that conflates
> compression with semantic structure — but theta against **other
> K-dim compressions** (PCA-K, NMF-K, ICA-K, dense-AE-K, CAE-1D-K,
> CAE-2D-K, CAE-3D-K, β-VAE-K) on the same task panel, evaluated
> along multiple methodologically-distinct axes:
>
> 1. **Coherence** (B-2 reconstruction RMSE; B-7 USGS library
>    alignment)
> 2. **Downstream readout family** — direct, routed, embedded,
>    hierarchical, linear-probe (B-1, B-3, B-5)
> 3. **Information-theoretic compression** (B-4 mutual information)
> 4. **Cross-scene transfer** (B-8)
> 5. **Reconstruction quality** vs PCA / NMF / AE at the same K (B-2)
> 6. **Interpretability** via LLM tea-leaves (B-12)
> 7. **Robustness** — seed stability + K-sensitivity (B-6)
> 8. **HSI-credibility** — anomaly, spatial coherence, endmember
>    fair-baseline (B-9, B-10, B-11)

A representation that wins on most axes is genuinely useful. A
representation that wins on one axis but loses on five others is
over-fitted to that single test. The Addendum B framework is the
operationalisation of this position.

## 10. The Headline Result

Empirically, on the six labelled scenes:

- **theta as a flat classification feature is dominated by other
  K-dim compressions** (B-1: ICA-10 wins everywhere). This is the
  honest read of the linear-probe axis.
- **theta as a *gate* over per-topic specialists matches or beats
  raw_logistic on 5 of 6 scenes** (B-3 topic_routed_soft; on Salinas-A
  it ties within 0.001 — soft 0.996 vs raw 0.997). This is
  the master-plan thesis: *theta as a gate, never as a feature*.
- **LDA topic stability is among the best** (off-diag matched
  cosine ≥ 0.958 across N=15 seeds; CAE-1D drops to 0.71-0.97 at
  N=15; β-VAE collapses to 0.27-0.90 at N=15 on the labelled
  scenes — Botswana β-VAE lower bound is 0.27 at N=15 and 0.18 at
  N=7). All three method bounds quoted at N=15 for direct
  comparison; see Seed-Stability-and-Reproducibility §N=7-vs-N=15
  for the full per-scene table. Stability is a real advantage of
  the topic basis.
- **Reconstruction-loss anomaly indicators do not transfer to deep
  encoders** (B-9 negative ρ on most scenes). Deep encoders
  concentrate capacity on rare informative spectra, breaking the
  "high recon = unfamiliar" heuristic that holds for LDA.
- **Salinas posterior collapse on β-VAE at β ≥ 8** is the textbook
  failure mode in action (ARI = 0.000 on Salinas — KL overpowers
  reconstruction).
- **Topic identity is not robust to band-restriction on KSC +
  Botswana** (cycle 127 paired ARI ≈ 0.01 across all four masks
  tested — vnir, swir, no_water, top_50_fisher). The canonical-fit
  topics on those two scenes flip under any sensible band-mask, so
  any "interpretable spectral basis" claim must be **scene-scoped**
  — strong on Salinas-A (paired ARI = 0.77 under SWIR-only) and
  Indian Pines / Salinas / Pavia U (median paired ARI 0.41-0.51,
  with Salinas SWIR + no-water both near 0.50 and Indian Pines
  SWIR at 0.53), weak on KSC / Botswana. This is the c126 + c127 band-mask
  observatory's signature finding; see
  [Bayesian Method Comparison §10](Bayesian-Method-Comparison) for
  how this should temper readings of the per-scene posteriors.

These are not cherry-picked; every one is backed by a public
endpoint and a JSON payload that any reader can re-fetch and
re-validate.

## 11. The Master-Plan Thesis Summarised

*The topic basis is useful as an interpretable intermediate
representation that gates specialised regressors and classifiers
on the raw spectrum, even when it loses to other K-dim compressions
on direct linear classification.*

The wiki defends this sentence on every axis the framework defines.

## 12. Reading Order

If you are entering the project for the first time:

1. This page.
2. [Mathematical Background](Mathematical-Background) — formal
   Dirichlet / LDA / hierarchical inference / Hungarian / Procrustes /
   Bayesian comparison.
3. [Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification)
   — V1-V20 wordification recipes (V1-V12 corpus-served; V13-V20 sweep-layer).
4. [Deep Representations](Deep-Representations) — the four torch
   encoders that join LDA in the multi-axis battery.
5. [Multi-Axis Addendum B](Multi-Axis-Addendum-B) — the framework
   that decides which method wins which axis.
6. [Dataset Families and Sources](Dataset-Families-and-Sources) — how
   data is selected and tagged.
7. [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks)
   — headline numbers per axis.
8. [Seed Stability and Reproducibility](Seed-Stability-and-Reproducibility)
   — the nine-method ladder.
9. [Bayesian Method Comparison](Bayesian-Method-Comparison) — the
   PyMC posterior that closes the multi-method comparison.
10. [Analysis Workflow Architecture](Analysis-Workflow-Architecture)
    — the five-layer system.
11. [Backend Architecture and Payloads](Backend-Architecture-and-Payloads)
    — every endpoint, every typed payload.
12. [Web App Workflow and GUI](Web-App-Workflow-and-GUI) — how the
    public surface translates the methodology into a navigable
    workspace.
