# CAOS LDA HSI — Public Wiki

`CAOS_LDA_HSI` is a public, local-first scientific repository that
reformulates **multispectral and hyperspectral image analysis** as a
**probabilistic topic modelling** problem in the style of Latent
Dirichlet Allocation (LDA, Blei et al. 2003).

The hypothesis is that the **statistical variability inside a sample
or scene** — the part that classical pipelines try to remove as noise —
is exactly the part that carries the most information about what the
sample is. A sample is then better described by a *distribution over
recurring spectral regimes* than by a single mean spectrum.

This wiki is the **deep public technical layer** of the project:
methodology, mathematics, dataset taxonomy, validation framework,
backend payloads, public subset layer, local reproduction recipes, and
the planned interactive workspace. Operational and infrastructure
details are intentionally excluded.

## Origin Of The Project

The repository is the public continuation of three peer-reviewed
contributions by Felipe A. Santibáñez-Leal and collaborators at ALGES /
AMTC, Universidad de Chile:

1. **Egaña et al. 2020** — *A Robust Stochastic Approach to Mineral
   Hyperspectral Analysis for Geometallurgy*, **Minerals** 10(12), 1139.
   [doi](https://doi.org/10.3390/min10121139). Introduced the
   hierarchical inference scheme over hyperspectral mineral samples.
2. **Santibáñez-Leal et al. 2022** — *Geometallurgical estimation of
   mineral samples from hyperspectral images and statistical topic
   modelling*. Procemin Geomet 2022 (the **A39 paper** internally). The
   original LDA-HSI corpus recipes V1, V2, V3 used by this repo.
3. **Ehrenfeld, Egaña, Santibáñez-Leal et al. 2023** — *HIDSAG:
   Hyperspectral Image Database for Supervised Analysis in
   Geometallurgy*, **Scientific Data** 10, 164.
   [doi](https://doi.org/10.1038/s41597-023-02061-x). The public
   hyperspectral image database used as Family D.

A complete bibliographic trail, including earlier geostatistical and
cell-imaging work that explains the design discipline of the project,
lives in the [References](References) page.

## What This Project Is Trying To Show

| Claim | Status today |
|---|---|
| Spectra grouped into documents can be modelled with LDA | **Demonstrated** in the A39 paper on private mineral data, partially reproduced on public data |
| Topic-mixture features beat global per-spectrum baselines on supervised tasks | **Partially demonstrated** on HIDSAG Family D in `local_core_benchmarks` |
| Topic-conditioned hierarchical regressors beat flat baselines | **Demonstrated** in A39 (10× MAE reduction on copper recovery) |
| The same recipe transfers across datasets and acquisition modes | **Open question** — explicit Validation Block 9 |
| Topic regimes correspond to mineral / land-cover concepts without explicit labels | **Carefully framed as hypothesis, not claim** |

The project intentionally stays in two registers: what is **shown** with
explicit validation, and what is **hypothesised** and being tested. No
visible chart in the public app should claim a regime is a mineral or a
class without external evidence.

## 2026-05-30 V-sweep program update (V1..V20 + Q-extension)

Since 2026-05-26 the project has extended P1's twelve-axis evaluation
framework into a multi-recipe (now V1..V20), multi-backbone factorial
study with a Q-sensitivity extension across Q in {8, 16, 32}. The
findings that survive the full nineteen-recipe sweep:

1. **V12 (Gaussian-mixture-component tokens) leads LDA at Q=8** on
   F-2 coherence, F-7 topic-label NMI, and F-14 diversity (Q=8). On the
   HIDSAG cross-domain corpus, **V18** leads sample-owner NMI (mean 0.204),
   with V12 a close second (0.200). F-1 macro-F1 is a flat tie across recipes
   (~0.86, non-discriminating); V12 does **not** lead F-22 at Q=8
   (that is V20, see item 3).
2. **V20 (MI-weighted bands, label-aware) overtakes V12 on F-7 at
   Q=32** (0.563 vs 0.533 — the ranking inverts from a 0.014 deficit
   at Q=8) and **ties** V12 on F-2 (0.910 vs 0.909, 3-3 per scene),
   with the steepest monotonic gain (F-2 +0.060, F-7 +0.043). V20,
   V2, V8 are the only three recipes that improve monotonically on
   both axes as Q refines.
3. **V20 has the most counterfactually robust topic basis at Q=8**
   (mean median L1 = 26.3, ahead of V12 24.5 and V3 23.5), with a
   non-monotonic peak at Q=16 (L1 41.8, +59%) before regressing.
4. **V8 (NFINDR endmember-fraction) is the cross-axis composite
   leader**: the cross-backbone F-7 NMI leader (mean 0.431 across LDA,
   HDP, ProdLDA, ETM, by a clear margin — V20 0.397 and V2 0.395 tie for
   second) AND F-18 mean matched cosine 0.957 at Q=8 / 0.962
   at Q=16. Unlike V2 / V6, V8's high reliability is geometric (convex
   hull over the spectral simplex), not a vocabulary-size artefact.
5. **V11 (product quantisation)** wins HDP and ETM outright but
   collapses under LDA and ProdLDA — backbone-specialist.
6. **V20 falls in the informative-but-seed-sensitive regime** on F-18
   (mean cosine ~0.45 across Q), mirroring V12: the MI-reweighting
   flattens the topic-word matrix in low-MI regions.

The cross-axis recommendation:
- V8 if the backbone is uncertain or reproducibility matters.
- V20 if LDA is fixed and one can afford Q >= 16.

The 4-backbone factorial and post-hoc interpretability findings are
the subject of two new manuscripts (P4, P5) in the paper repo.

## Reading Tracks

### If you want the science first

1. [Scientific Thesis and Method](Scientific-Thesis-and-Method)
2. [Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification)
3. [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks)

### If you want the data layer first

1. [Dataset Families and Sources](Dataset-Families-and-Sources)
2. [HIDSAG Family D Workflows](HIDSAG-Family-D-Workflows)
3. [References](References)

### If you want to reproduce results

1. [Local Reproduction Guide](Local-Reproduction-Guide)
2. [Backend Architecture and Payloads](Backend-Architecture-and-Payloads)
3. [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks)

### If you want to understand the public web product

1. [Web App Workflow and GUI](Web-App-Workflow-and-GUI)
2. [Public Interactive Subset Layer](Public-Interactive-Subset-Layer)
3. [Backend Architecture and Payloads](Backend-Architecture-and-Payloads)

## Repository At A Glance

```
CAOS_LDA_HSI/
├── app/                  FastAPI backend that serves typed payloads
├── frontend/             React + Vite single-page application
├── research_core/        Reusable local validation utilities (Python)
├── data/
│   ├── manifests/        dataset cards, families, recipes, subsets
│   ├── derived/          3895 compact reproducible JSON + binaries
│   │   ├── topic_to_data/         canonical LDA per-pixel θ + dominant maps
│   │   ├── band_masks/             24 mask-fits + canonical_comparison (c126/127)
│   │   ├── groupings/              SLIC / Felzenszwalb / patch assignment.bin (c123)
│   │   ├── lda_sweep/              K-sweep observatory (c107)
│   │   ├── wordifications/         108-config corpus index (c102)
│   │   └── (~50 other per-builder directories)
│   ├── raw/              ignored, holds third-party scenes locally
│   └── samples/          example pointers
├── data-pipeline/        67 build_*.py builders (79 .py modules total)
├── docs/                 repo-local technical documents
├── deploy/               systemd + nginx + certbot templates
├── scripts/              local dev, build, smoke, fetch, run commands
└── legacy/               source paper + first notebook (reference)
```

The **active scientific surfaces** are `data/derived/`, `docs/`, and the
backend payloads. The web app is a **compact projection** of those
surfaces, gated by the
[Public Interactive Subset Layer](Public-Interactive-Subset-Layer).

## Public Documentation Principles

- All technical artifacts are written in English. The web UI is the only
  bilingual surface (English + Spanish through `react-i18next`).
- Strong claims require explicit caveats and validation evidence.
- Unlabeled exploratory structure (clusters, topics, mixtures) is never
  presented as semantic truth.
- Compact public assets must remain traceable to a reproducible local
  workflow, with explicit provenance, license note, and regeneration
  command.
- The project favours interpretability and reproducibility over novelty.

## Wiki Layout

The wiki is organised in eight thematic sections. Each section is
self-contained and answers a different question.

### Theory — *what and why*

| Page | What you find there |
|---|---|
| [Scientific Thesis and Method](Scientific-Thesis-and-Method) | The hypothesis, the LDA generative model, the spectral analogy, validation philosophy |
| [Mathematical Background](Mathematical-Background) | Dirichlet distributions, plate notation, variational inference, Procrustes, Hungarian assignment, hierarchical Bayesian comparison |

### Methodology — *how the project actually computes*

| Page | What you find there |
|---|---|
| [Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification) | Recipes V1-V20 — band-frequency, derivative/wavelet bins, endmember-fraction, region-token, codebook-VQ, GMM, VQ-VAE, graph-Laplacian, MI-weighted tokens |
| [Deep Representations](Deep-Representations) | CAE-1D / CAE-2D / CAE-3D / β-VAE — architectures, training recipes, multi-K curves, β-collapse phenomenology, anomaly findings |
| [Seed Stability and Reproducibility](Seed-Stability-and-Reproducibility) | Hungarian-matched cosine, pairwise cluster ARI, Procrustes distance, the nine-method stability ladder |
| [Bayesian Method Comparison](Bayesian-Method-Comparison) | PyMC NUTS hierarchical model, 2-chain shipped posteriors (4-chain convergence re-run available), classification + regression |

### Databases — *the data we run on*

| Page | What you find there |
|---|---|
| [Dataset Families and Sources](Dataset-Families-and-Sources) | The four-family taxonomy and every public dataset currently registered |
| [HIDSAG Family D Workflows](HIDSAG-Family-D-Workflows) | The five HIDSAG subsets, acquisition modes, response variables, and curated workflows |

### Architecture — *how the system is wired*

| Page | What you find there |
|---|---|
| [Analysis Workflow Architecture](Analysis-Workflow-Architecture) | The five-layer system, per-scene flow, two compute tiers, reproducibility contract |
| [Backend Architecture and Payloads](Backend-Architecture-and-Payloads) | FastAPI structure, every endpoint, every typed payload |
| [Public Interactive Subset Layer](Public-Interactive-Subset-Layer) | The `interactive_subsets.json` manifest, publication gates, current `ready` set |

### Validation & Benchmarks — *what we trust and why*

| Page | What you find there |
|---|---|
| [Multi-Axis Addendum B](Multi-Axis-Addendum-B) | The B-1..B-12 framework, all 12 axes documented with builders + endpoints + headlines |
| [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks) | The validation blocks, what each one tests, and how the local benchmarks instantiate them |
| [Seed Stability and Reproducibility](Seed-Stability-and-Reproducibility) | Multi-seed, multi-K, and (cycle 126/127) **band-mask sensitivity** as three reproducibility axes |
| [Bayesian Method Comparison](Bayesian-Method-Comparison) | Hierarchical posterior over per-method macro-F1 + the cycle-127 **robustness-under-band-restriction** read |

The cycle 126 band-mask sweep (4 masks × 6 labelled scenes = 24 LDA
refits) + cycle 127 canonical-vs-masked comparison are the project's
first quantitative answer to *"do the recovered topics depend on the
choice of spectral window?"*. Headline: **KSC + Botswana topics are
not band-robust** (paired ARI ≈ 0.01 under every mask); **Salinas-A
under SWIR-only reaches paired ARI = 0.77** (band-robust). See the
linked pages for the full reading.

### Web App — *the public-facing interface*

| Page | What you find there |
|---|---|
| [Web App Workflow and GUI](Web-App-Workflow-and-GUI) | The accepted design of the public interactive workspace and how it maps to payloads |

### Reproduction & References

| Page | What you find there |
|---|---|
| [Local Reproduction Guide](Local-Reproduction-Guide) | End-to-end reproduction of the public results from a clean clone |
| [References](References) | All bibliographic sources, datasets, libraries, and external tools |

## Status Of This Wiki

- All pages are reviewed against the active branch state of the
  repository before each push.
- Diagrams are SVG-inline; they render as embedded vector graphics on
  GitHub and degrade to alt-text where SVG is not supported.
- Equations are rendered as Markdown / KaTeX-friendly text where
  possible, with explicit LaTeX-like notation where richer math is
  needed.
- Every claim that depends on numerical evidence cites the artifact in
  `data/derived/` that produced it.

## Citing This Project

Recommended primary citation:

> Santibáñez-Leal, F. A., Ehrenfeld, A., Garrido, F., Navarro, F.,
> Egaña, Á. (2022). *Geometallurgical estimation of mineral samples
> from hyperspectral images and statistical topic modelling*. 18th
> International Conference on Mineral Processing and Geometallurgy
> (Procemin Geomet).

For the public dataset:

> Ehrenfeld, A., Egaña, Á., Santibáñez-Leal, F. A., Garrido, F.,
> Navarro, F. (2023). *HIDSAG: Hyperspectral Image Database for
> Supervised Analysis in Geometallurgy*. **Scientific Data** 10, 164.
> [doi:10.1038/s41597-023-02061-x](https://doi.org/10.1038/s41597-023-02061-x).

For the open-source release:

> Santibáñez-Leal, F. A. (2026). *CAOS_LDA_HSI: probabilistic topic
> modelling over multispectral and hyperspectral data*. GitHub.
> <https://github.com/fsantibanezleal/CAOS_LDA_HSI>
