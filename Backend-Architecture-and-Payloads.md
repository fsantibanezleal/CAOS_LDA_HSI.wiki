# Backend Architecture and Payloads

This page describes the FastAPI backend that serves the public web
app. The backend is intentionally **stateless and read-only at
runtime**: it loads pre-computed JSON payloads from disk and returns
them as typed responses. All scientific computation happens offline in
`data-pipeline/` and is committed under `data/derived/`.

## 1. Why The Backend Is Read-Only

The repository is **local-first**. Heavy computation (LDA fits,
clustering, supervised benchmarks, NMF unmixing, topic-stability
sweeps) runs on the contributor's workstation against raw datasets
under `data/raw/` and produces compact derived JSON under
`data/derived/`. Those JSON files are committed and shipped with the
repo.

At runtime, the FastAPI backend:

- loads the manifests and derived JSON
- validates them against Pydantic schemas
- caches them in process memory
- exposes typed endpoints under `/api/...`
- serves the React SPA bundle and the `/generated/` static directory

This design keeps the production deploy small, fast, and cheap, and it
lets the frontend reason about data with strong typing through
`frontend/src/lib/api.ts`.

## 2. Top-Level Layout

```
app/
├── __init__.py
├── main.py            ASGI entrypoint, middleware, static mounts
├── config.py          Pydantic Settings; path resolution; payload paths
├── models/
│   ├── __init__.py
│   └── schemas.py     all typed Pydantic payload models
├── routers/
│   ├── __init__.py
│   └── content.py     /api endpoints
└── services/
    ├── __init__.py
    └── content.py     LRU-cached payload loaders
```

The split is conventional FastAPI: `main` configures, `routers`
declare endpoints, `services` load and cache, `models/schemas` define
shapes.

## 3. Configuration

`app/config.py` exposes a `Settings` instance built with
`pydantic-settings`. Configuration comes from environment variables
prefixed by `APP_` (or read from `.env.example` for local dev). The
shipped defaults are:

```ini
APP_ENV=development
APP_HOST=127.0.0.1
APP_PORT=8105
ALLOWED_ORIGINS=http://localhost:5173,http://127.0.0.1:8105
FRONTEND_DIST=frontend/dist
DATA_DIR=data
```

Production overrides are documented out-of-band (private deploy doc).
The `Settings` object resolves payload paths under `DATA_DIR` once at
startup, so the backend does not search the filesystem on every
request.

## 4. ASGI Entrypoint

`app/main.py`:

- creates the FastAPI app with ORJSON responses
- enables CORS for `ALLOWED_ORIGINS`
- enables GZip compression (compresses every JSON response > 1 KB)
- mounts `/api` from `routers/content.py`
- mounts `/assets` (frontend static bundles, hashed by Vite) and
  `/generated` (static files from `data/derived/` and `data/demo/`)
- adds health check endpoints `/health` and `/healthz`
- adds a SPA fallback that serves `frontend/dist/index.html` for any
  unmatched path so the React Router (or single-tab navigation) does
  not 404 on deep links

The SPA fallback is what allows the public app to ship as a single
deployable Python service.

## 5. API Endpoints

| Endpoint | Payload model | Source artifact | What the frontend uses it for |
|---|---|---|---|
| `GET /api/app` | `AppPayload` | aggregated meta | bundles overview, methodology, datasets, recipes, families, demo, scenes, field, library, analysis, corpus, baselines |
| `GET /api/demo` | `DemoPayload` | `data/demo/demo.json` | the synthetic deterministic LDA demo on the landing page |
| `GET /api/datasets` | `DatasetCatalog` | `data/manifests/datasets.json` | dataset card list, filters by name / modality / domain / supervision |
| `GET /api/data-families` | `DataFamiliesPayload` | `data/manifests/data_families.json` | family selector and family definitions |
| `GET /api/corpus-recipes` | `CorpusRecipesPayload` | `data/manifests/corpus_recipes.json` | recipe selector and recipe definitions |
| `GET /api/corpus-previews` | `CorpusPreviewsPayload` | `data/derived/corpus/corpus_previews.json` | concrete corpus previews per (dataset, recipe) |
| `GET /api/real-scenes` | `RealScenesPayload` | `data/derived/real/real_samples.json` | Family B / C scene previews and class summaries |
| `GET /api/field-samples` | `FieldScenesPayload` | `data/derived/field/field_samples.json` | MicaSense MSI field samples |
| `GET /api/spectral-library` | `SpectralLibraryPayload` | `data/derived/spectral/library_samples.json` | Family A USGS / ECOSTRESS samples |
| `GET /api/analysis` | `AnalysisPayload` | `data/derived/analysis/analysis.json` | PCA / KMeans diagnostics across scenes |
| `GET /api/segmentation-baselines` | `SegmentationBaselinesPayload` | `data/derived/baselines/segmentation_baselines.json` | SLIC superpixel baselines per scene |
| `GET /api/interactive-subsets` | `InteractiveSubsetsPayload` | `data/manifests/interactive_subsets.json` | the public subset registry |
| `GET /api/local-validation-matrix` | `LocalValidationMatrixPayload` | `data/manifests/local_validation_matrix.json` | validation block coverage per dataset |
| `GET /api/local-core-benchmarks` | `LocalCoreBenchmarksPayload` | `data/derived/core/local_core_benchmarks.json` | the supervised, clustering, stability benchmarks |
| `GET /api/local-dataset-inventory` | `LocalDatasetInventoryPayload` | `data/derived/core/local_dataset_inventory.json` | local raw / derived inventory |
| `GET /api/hidsag-subset-inventory` | `HidsagSubsetInventoryPayload` | `data/derived/core/hidsag_subset_inventory.json` | HIDSAG ZIP-level inventory |
| `GET /api/hidsag-curated-subset` | `HidsagCuratedSubsetPayload` | `data/derived/core/hidsag_curated_subset.json` | HIDSAG curated cubes + wavelengths |
| `GET /api/hidsag-region-documents` | `HidsagRegionDocumentsPayload` | `data/derived/core/hidsag_region_documents.json` | HIDSAG patch / region documents |
| `GET /api/hidsag-band-quality` | `HidsagBandQualityPayload` | `data/derived/core/hidsag_band_quality.json` | HIDSAG bad-band heuristic summary |
| `GET /api/hidsag-preprocessing-sensitivity` | `HidsagPreprocessingSensitivityPayload` | `data/derived/core/hidsag_preprocessing_sensitivity.json` | HIDSAG preprocessing-policy benchmark |
| `GET /healthz` | none | static | smoke check |
| `GET /generated/...` | none | `data/derived/...` and `data/demo/...` | static delivery of preview PNGs and large JSONs |

> The table above lists the **bootstrap** endpoints used by the
> Overview / Databases / Methodology / Landing pages. The
> Workspace and Benchmarks pages consume per-scene endpoints
> registered in `app/routers/content.py`, documented in §13 below.
> The full live surface as of c384 (2026-05-27) is **62 endpoints**
> after the c351 dead-route cleanup and the c606 V-sweep additions.
> The earlier wiki claim of "~110 endpoints" predates the cleanup.

## 5b. Workspace-Tab Endpoint Mapping

Each Workspace tab consumes one or more per-scene endpoints. The
authoritative wiring lives in `frontend/src/pages/Workspace.tsx`
around lines 640-870 (one `useQuery` per tab); the table below
mirrors that wiring so the wiki stays usable as a directory.

| Tab (slug) | Endpoint(s) | Cycle introduced |
|---|---|---|
| `raw` | `/api/eda/per-scene/<scene>` + `/api/spectral-browser/<scene>` (false-colour samples) | 14 + 100 |
| `browser` | `/api/spectral-browser/<scene>` (and `.bin` spectra) | 14 |
| `topics` | `/api/topic-views/<scene>` | 14, extended c105 |
| `topiclabel` | `/api/topic-to-data/<scene>` | 14, extended c104 |
| `routed` | `/api/topic-routed-classifier/<scene>` | 14 |
| `interpret` | `/api/interpretability/<scene>/{topic_cards,band_cards,document_cards}` | 74 |
| `supertopics` | `/api/super-topics` | 90 |
| `raster` | `/api/topic-to-data/<scene>` + `/generated/topic_to_data/<scene>_dominant_topic_map.bin` | 14, compare overlay c103 |
| `embed3d` | `/api/topic-to-data/<scene>` (theta_embedding_pca_3d) | 14 |
| `repfit` | `/api/representations/<rep>/<scene>` | 71 |
| `compare3d` | `/api/representations/<rep>/<scene>` × N | 72 |
| `recipes` | `/api/wordifications` + `/api/wordifications/<scene>/<recipe>/<scheme>/<q>` | **102** |
| `spatial` | `/api/topic-spatial-continuous/<scene>` + `/api/topic-spatial-full/<scene>` + `/api/groupings/felzenszwalb/<scene>` | 76 + 89 |
| `stability` | `/api/topic-stability/<scene>` (+ k_offset query) + `/api/classical-seed-stability/<scene>` | 34 + 39 |
| `deep` | `/api/deep-seed-stability/<scene>` | 43 |
| `anomaly` | `/api/topic-anomaly/<scene>` + `/api/deep-anomaly/<scene>` | 75 |
| `neural` | `/api/neural-topic-comparison/<scene>` + `/api/neural-topic-seed-stability/<scene>` | 87 |
| `gating` | `/api/embedded-baseline/<scene>` + `/api/topic-routed-deep-gate/<scene>` | 88 |
| `unmixing` | `/api/endmember-baseline/<scene>` | 73 |
| `llm` | `/api/llm-tea-leaves/<scene>` | 78 |
| `probe` | `/api/linear-probe-panel/<scene>` | 78 |
| `robust` | `/api/quantization-sensitivity/<scene>` + `/api/cross-scene-transfer` | 79 |
| `qkexplore` | `/api/lda-sweep/<scene>` | **107** |
| `agreement` | `/api/cross-method-agreement/<scene>` + `/api/narratives/<scene>` | 77 |
| `applydoc` | `/api/topic-to-data/<scene>` + `/api/interpretability/<scene>/document_cards` + `/api/topic-views/<scene>` | **101** |
| `usgs` | `/api/topic-to-usgs-v7/<scene>` | 35 |
| `metrics` | `/api/rate-distortion-curve/<scene>` + `/api/mutual-information/<scene>` | 36 + 48 |

Cycles 100..108 added 3 new tabs (`recipes`, `applydoc`, `qkexplore`)
plus in-tab affordances on `raw`, `topics`, `topiclabel`, `raster`.
The endpoints serving the new tabs are documented in §13.14a
(wordifications) and §13.14b (lda-sweep).

## 6. Pydantic Models

`app/models/schemas.py` is the single source of truth for every API
shape. It is also imported by the data pipeline scripts when they
write JSON, so any drift between the writer and the reader is
detected at load time.

Highlights:

- `LocalizedText { en: str, es: str }` for every user-facing string
- `RepoLink`, `Citation`, `Principle`, `ProjectSection` for content
  blocks
- `DatasetEntry`, `DatasetCatalog` for dataset cards
- `RealSceneSnapshot`, `RealScenesPayload` for Family B / C scene
  evidence with class summaries and topic mixtures
- `FieldSamplePayload`, `SpectralLibrarySample`, `SpectralLibraryPayload`
  for Family A and field MSI evidence
- `DemoPayload` for the synthetic landing demo
- `CorpusPreview`, `CorpusPreviewsPayload` for recipe previews
- `SegmentationBaseline`, `SegmentationBaselinesPayload` for SLIC
  baselines
- `LocalValidationMatrixPayload`, `LocalCoreBenchmarksPayload` for the
  validation-block coverage and metric arrays
- the `Hidsag*Payload` family for HIDSAG-specific data
- `InteractiveSubset`, `InteractiveSubsetsPayload` for the public
  subset registry

The frontend mirrors every model in `frontend/src/api/client.ts`
(the typed `request<T>` wrapper + per-endpoint methods on `api`).

## 7. Service Layer

`app/services/content.py` exposes one loader function per payload, all
wrapped in `functools.lru_cache`. On first call, the loader:

- reads the JSON file from the path resolved by `Settings`
- validates it against the matching Pydantic model
- caches the result in process memory

Subsequent calls return the cached object instantly. The cache is
invalidated only by restarting the process, which is the intended
deployment model — the derived assets are immutable between deploys.

## 8. Static File Serving

The backend mounts two static directories:

- `/assets` → `frontend/dist/assets/` (hashed JS, CSS, fonts)
- `/generated` → `data/`. This is a deliberate broad mount: it gives
  the frontend deterministic URLs for every preview PNG, every demo
  JSON and every derived artifact without per-file routes.

The SPA fallback at `/{path:path}` serves `index.html` for any path
that does not match an API or static route, with cache-control headers
set so the browser always picks up the latest deployed bundle.

## 9. Smoke Tests

`scripts/local.ps1 smoke` (and `local.sh smoke`) hit the canonical
endpoints:

```
GET /healthz                                  → 200
GET /api/app                                  → 200, application/json
GET /api/spectral-library                     → 200
GET /api/analysis                             → 200
GET /api/interactive-subsets                  → 200
GET /api/local-core-benchmarks                → 200
GET /api/hidsag-curated-subset                → 200 (when HIDSAG payloads exist)
GET /generated/spectral/library_samples.json  → 200
GET /generated/analysis/analysis.json         → 200
```

Production smoke checks add:

```
GET /generated/real/previews/cuprite-aviris-reflectance-rgb.png → 200
```

## 10. Performance Notes

- All payloads fit comfortably in memory; `local_core_benchmarks.json`
  is the largest at a few MB after gzip.
- ORJSON encoding is ~2–3× faster than the default `json` module on the
  payload sizes we ship.
- GZip middleware is cheaper than client-side decompression for our
  payload distribution; it is enabled at the default 1 KB threshold.
- The frontend uses HTTP/1.1 keep-alive and a small in-memory cache in
  `frontend/src/lib/api.ts` so payloads load once per session.

## 11. Local Development

`scripts/local.ps1 dev` (and `local.sh dev`) spin up:

- `uvicorn app.main:app --reload --host 127.0.0.1 --port 8105`
- `vite` on `localhost:5173` proxying `/api/*` to the FastAPI server

`scripts/local.ps1 build` produces the production bundle into
`frontend/dist/`. `scripts/local.ps1 preview` builds the bundle and
serves it through FastAPI on `127.0.0.1:8105`, which mirrors the
production deployment topology.

## 12. Where The Backend Does Not Compute

The backend explicitly does **not**:

- fit LDA at request time
- run clustering
- regenerate previews
- read raw cubes
- access the network

Those are all responsibilities of the data pipeline scripts. This split
keeps the public app reproducible: every byte the frontend renders has
a deterministic, regenerable provenance.

## 13. Endpoint Additions From Cycles 14-37 (Multi-Axis Addendum B)

The cycles that landed the multi-axis evaluation framework added
the following endpoints. All return JSON; all are typed in the
React client (`frontend/src/api/client.ts`).

### 13.1 Representations (PCA / NMF / ICA / dense-AE / CAE / β-VAE)

```
GET /api/representations
GET /api/representations/{method}/{scene_id}
```

Available methods (auto-discovered from `data/local/representations/`):

```
pca_3, pca_4, pca_8, pca_10, pca_16, pca_30, pca_32
nmf_4, nmf_8, nmf_12, nmf_20, nmf_32
ica_4, ica_8, ica_10, ica_16, ica_32
dense_ae_4, dense_ae_8, dense_ae_16, dense_ae_32
cae_1d_4, cae_1d_6, cae_1d_8, cae_1d_10, cae_1d_12, cae_1d_16, cae_1d_32
cae_2d_4, cae_2d_8, cae_2d_16, cae_2d_32
cae_3d_4, cae_3d_8, cae_3d_16, cae_3d_32
beta_vae_4, beta_vae_8, beta_vae_16, beta_vae_32
beta_vae_b1_8, beta_vae_b2_8, beta_vae_b8_8, beta_vae_b16_8
```

Per-method × scene payload:

```json
{
  "scene_id": "salinas-corrected",
  "method": "cae_1d_8",
  "n_documents": 3520,
  "latent_dim": 8,
  "fit_meta": {
    "architecture": "Conv1d(1->16,k5)->Pool2->Conv1d(16->32,k5)->AdaptiveAvgPool(8)->Linear(256->L)->Linear(L->B)",
    "epochs": 80,
    "final_loss": 0.000205,
    "reconstruction_rmse": 0.014241
  },
  "silhouette_label": { "overall": 0.272, "per_class": { "1": 0.759, ... } },
  "downstream_kmeans_vs_label": { "ari": 0.550, "nmi": 0.747 },
  "scatter_pca_3d_explained_variance": [0.976, 0.022, 0.001],
  "scatter_2d_3d_subsample": [
    {"i":1052,"label_id":5,"x_2d":0.91,"y_2d":0.12,"x_3d":0.91,"y_3d":0.12,"z_3d":0.003}
  ]
}
```

The `scatter_*_subsample` field caps at 2000 points per scene to
keep payloads bounded.

### 13.2 B-1 Linear Probe Panel

```
GET /api/linear-probe-panel/{scene_id}
```

Auto-discovers every available representation and reports a 5-fold
StratifiedKFold logistic regression macro-F1 / accuracy / balanced-
accuracy with bootstrap CI95.

### 13.3 B-2 Rate-Distortion Curve

```
GET /api/rate-distortion-curve/{scene_id}
```

LDA / NMF / PCA reconstruction RMSE on a 20% held-out test split
across `K ∈ {4, 6, 8, 10, 12, 16}`.

### 13.4 B-3 Topic-Routed Classifier

```
GET /api/topic-routed-classifier/{scene_id}
GET /api/topic-routed-deep-gate/{scene_id}
```

Two complementary endpoints serve the **gating-mechanism** axis of
the multi-axis battery. The classifier is

```math
\hat{p}(y\,|\,x) \;=\; \sum_{k=1}^{K}\,g_k(x)\,P_k(y\,|\,x),
```

where `P_k(\cdot)` is a per-topic logistic-regression specialist
trained on the raw spectrum with `sample_weight = g_k(x_i)`, and
`g(x) ∈ Δ^{K-1}` is a per-document **gate** living on the
(K−1)-simplex. The two endpoints differ in how the gate is
constructed.

#### Original B-3 — `/api/topic-routed-classifier/{scene_id}`

Five methods compared via 5-fold StratifiedKFold logistic on raw
spectrum:

| Method | Gate `g(x)` |
|---|---|
| `raw_logistic` | n/a (single multinomial logistic, no gating) |
| `pca_K_logistic` | n/a (logistic on `pca_K` features) |
| `theta_logistic` | n/a (logistic on `θ_d(k)` flat features) |
| `topic_routed_hard` | one-hot of `argmax_k θ_d(k)` |
| `topic_routed_soft` | `θ_d(k)` (LDA mixture, native Dirichlet simplex) |

Output:

```json
{
  "scene_id": "indian-pines-corrected",
  "K": 12,
  "n_classes": 16,
  "n_documents": 2812,
  "method_metrics": {
    "raw_logistic":      {"macro_f1": {"per_fold": [...], "mean": .., "ci95_lo": .., "ci95_hi": ..}, "accuracy": {...}, "balanced_accuracy": {...}},
    "topic_routed_soft": {...},
    ...
  },
  "ranking_by_macro_f1_mean": [{"method":..., "macro_f1_mean":..., "macro_f1_ci95":[..,..]}, ...]
}
```

Headline (cycle 26): `topic_routed_soft` matches or beats
`raw_logistic` on **5 of 6 labelled scenes** (it ties within 0.001 on Salinas-A and Botswana); `theta_logistic`
loses by 30–50 percentage points everywhere — confirming the
master-plan thesis that **theta is a gate, not a feature**.

#### B-3 follow-up — `/api/topic-routed-deep-gate/{scene_id}` (cycle 51)

Tests whether **any K-dim encoder, projected onto the simplex via
softmax, can replace θ as the gate**. Five candidates:

| Gate | Construction |
|---|---|
| `raw_logistic` | no gate (baseline, K=1 specialist) |
| `theta_routed` | LDA θ — natively on the K−1 simplex |
| `pca_8_routed` | `softmax(PCA_8(x))` — K-dim PCA latents projected onto simplex |
| `cae_1d_8_routed` | `softmax(CAE-1D_8(x))` — deep latents projected onto simplex |
| `beta_vae_8_routed` | `softmax(\mu_{\beta\text{-VAE}_{8}}(x))` — variational mean, softmaxed |

Same payload schema as the original B-3 but with the deep-gate
method names. The hypothesis "K-dim compression alone explains
θ's gating advantage" is **decisively falsified** by
[`/api/bayesian-comparison/classification-labelled-deep`](#1314-cross-method--statistics)
(cycle 54): `raw_logistic > θ_routed > {pca_8, cae_1d_8, beta_vae_8}`
at `P(\mu_a > \mu_b) \ge 0.999` across 150 observations.

Mechanistic interpretation: softmax projects K-dim latents onto
the simplex **geometrically** (the components sum to 1), but
LDA's posterior θ is also **structurally** simplex-constrained:
sparse, basis-aligned, low effective rank. The per-topic
specialists implicitly assume a sparse gate so each P_k sees a
coherent subset of the data; almost-uniform softmaxed deep
latents break this assumption.

### 13.4b B-3 Neural Topic Comparison (cycles 61–63)

```
GET /api/neural-topic-comparison/{scene_id}
GET /api/neural-topic-seed-stability/{scene_id}
```

The neural-topic-model family (LDA / ProdLDA / ETM) is compared
**directly** on the same canonical 220-per-class stratified
sample, on two separate axes:

1. **Clustering quality** — KMeans(theta, K=n_classes) ARI / NMI
   vs ground-truth label.
2. **Topic coherence** — c_v / c_npmi / u_mass (gensim
   `CoherenceModel`) on the top-15 words per topic.

#### Neural Topic Comparison — single-seed canonical (cycle 61–62)

```json
{
  "scene_id": "indian-pines-corrected",
  "n_documents": 2812,
  "n_classes": 16,
  "methods": {
    "lda":     {"K":12, "downstream_kmeans_vs_label":{"ari":..,"nmi":..,"silhouette":..,"n_classes":..},
                "theta_entropy":{"K":12,"max_entropy_uniform":..,"doc_entropy_mean":..,"doc_entropy_std":..,"doc_entropy_normalised_mean":..},
                "coherence":{"top_n":15,"c_v":..,"c_npmi":..,"u_mass":..}},
    "prodlda": {...},
    "etm":     {...}
  },
  "ranking_by_ari": [{"method":..,"ari":..}, ...]
}
```

`theta_entropy.doc_entropy_normalised_mean` is `\bar{H}(\theta_d) /
\log K` — values close to 1.0 mean nearly uniform topic mixtures,
close to 0.0 mean peaked distributions.

#### Neural Topic Seed Stability — N=5 multi-seed (cycle 63)

```json
{
  "scene_id": "indian-pines-corrected",
  "K": 12,
  "n_seeds": 5,
  "methods": {
    "prodlda": {"K":12, "n_seeds":5,
                "per_seed":[{"seed":0,"ari":..,"nmi":..,"c_v":..}, ...],
                "ari_mean":.., "ari_std":.., "ari_min":.., "ari_max":..,
                "c_v_mean":.., "c_v_std":..},
    "etm":     {...}
  },
  "ranking_by_ari_mean": [{"method":.., "ari_mean":..}, ...]
}
```

LDA does not appear in the seed-stability payload because LDA
seed stability is served separately via
[`/api/topic-stability/{scene}`](#137-b-6-stability-endpoints)
with its native Hungarian-matched cosine over the K topic
vectors.

#### Headline findings exposed by these endpoints

The two endpoints surface the **coherence-vs-discriminability
tradeoff** in a single Benchmarks card. Across the 6 labelled
scenes:

| Axis | LDA | ProdLDA | ETM |
|---|---|---|---|
| ARI vs label (single-seed, cycle 61) | wins 4/6 | wins 1/6 (KSC) | wins 1/6 (Pavia) |
| ARI vs label (mean N=5, cycle 63 head-to-head ProdLDA vs ETM) | n/a (single-seed canonical) | loses 0/6 | wins 6/6 |
| c_v coherence top-15 (single-seed, cycle 62) | 0/6 | wins 6/6 | 0/6 |

This is the textbook coherence-vs-discriminability tension: free-form
ProdLDA topics are internally tight (high c_v) but do not align
with class structure; LDA's symmetric Dirichlet prior produces
less coherent but more class-aligned θ; ETM's
`(rho \in \mathbb{R}^{V \times E}, \alpha \in \mathbb{R}^{K \times E})`
low-rank decoder is the safe middle. Operational rule shipped in
the Benchmarks card:

- **Class clustering / inference** → LDA (or neural fallback when
  LDA collapses on a scene like KSC, where it produces
  ARI ≈ 0.000)
- **Interpretability cards / topic-vocabulary tables** → ProdLDA
  for higher coherence
- **Both matter / safe middle** → ETM

References:

- Srivastava & Sutton (2017), *Autoencoding Variational Inference
  for Topic Models*, ICLR. (ProdLDA, the underlying neural variant.)
- Dieng, Ruiz & Blei (2020), *Topic Modeling in Embedding Spaces*,
  TACL. (ETM with low-rank `\rho \alpha^\top` decoder.)
- Röder, Both & Hinneburg (2015), *Exploring the Space of Topic
  Coherence Measures*, WSDM. (c_v sliding-window NPMI used
  throughout.)

#### Backbone × wordification factorial (2026-05-28 update)

The Benchmarks card surfaces only LDA × {V1, V12} as the
backbone-vs-wordification comparison; the full factorial table is
maintained in
[`internal_tech_report/03_v_sweep_results.md`](https://github.com/fsantibanezleal/CAOS_LDA_HSI_Paper/blob/develop/internal_tech_report/03_v_sweep_results.md).
The current backbone × wordification F-2 c_v mean across 6 scenes:

| V    | LDA  | HDP   | ProdLDA | ETM   |
|------|------|-------|---------|-------|
| V1   | 0.81 | 0.540 | 0.752   | 0.664 |
| V3   | 0.88 | 0.311 | 0.863   | 0.793 |
| V7   | 0.32 | 0.615 | 0.509   | 0.255 |
| V12  | 0.85 | 0.337 | 0.825   | 0.816 |
| V14  | 0.63 | 0.312 | 0.469   | 0.616 |
| V18  | 0.57 | 0.421 | 0.480   | 0.579 |
| V20  | 0.85 | 0.383 | 0.744   | 0.770 |

Reading: no recipe dominates every backbone. LDA + ETM agree on
V12 / V3 / V20. HDP picks V7 (sparse absorption tokens). ProdLDA
picks V3 with V20 close behind. The V13..V20 backbone extension
(c397 + c400) confirms V20 as the most versatile new recipe across
non-HDP backbones.

### 13.5 B-4 Mutual Information

```
GET /api/mutual-information/{scene_id}
GET /api/mutual-information/hidsag/{subset_code}
```

Per-feature MI between every K-dim compression and the label
(labelled scenes) or every measurement target (HIDSAG geochemistry).

### 13.6 B-5 Embedded Baseline

```
GET /api/embedded-baseline/{scene_id}
```

5-fold logistic on raw / theta / pca_K / `[theta | pca_K]` concat.

### 13.7 B-6 Stability Endpoints

```
GET /api/topic-stability/{scene_id}?k_offset={-2..2}
GET /api/deep-seed-stability/{scene_id}?method={cae_1d_8|beta_vae_8|cae_2d_8|cae_3d_8}&n_seeds={7|15|30}
GET /api/classical-seed-stability/{scene_id}?method={pca_8|nmf_8|ica_8|dense_ae_8}
```

All three share the same payload shape:

```json
{
  "scene_id": "...", "method": "cae_1d_8", "n_seeds": 7,
  "ari_vs_gt_per_seed": [...],
  "ari_vs_gt_summary": {"mean":..., "std":..., "min":..., "max":...},
  "seed_pair_ari": [[ ... ]],
  "seed_pair_procrustes_dist": [[ ... ]],
  "off_diagonal_summary": {
    "ari_mean":..., "ari_min":..., "ari_std":...,
    "procrustes_mean":..., "procrustes_max":...
  }
}
```

The K-offset query lets the LDA endpoint serve the K-sensitivity
sweep (K-2..K+2 around canonical).

The `n_seeds` query parameter on `/api/deep-seed-stability/` was
extended in cycle 60 from `{7, 15}` to `{7, 15, 30}`. The N=30
sweep was made tractable by cycle 59 GPU acceleration: at ~30 s
per fit on RTX 4070 Laptop, a 4-method × 6-scene × 30-seed
matrix completes in ~30 min on GPU; on CPU it would have taken
~6 h. **Higher N gives tighter standard errors on the
inter-seed off-diagonal ARI mean** (`SE \propto 1/\sqrt{N}`):
N=30 ≈ ½ the SE of N=7.

The seed-pair Procrustes distance for each `(i, j)` pair is
defined on Hungarian-matched latent embeddings:

```math
d_{P}(Z_i, Z_j) \;=\; \min_{R \in O(K)} \, \lVert Z_i - Z_j R \rVert_F
```

with `O(K)` the orthogonal group; `\Z_i \in \mathbb{R}^{D \times K}`
the centred latent matrix from seed `i`. The per-method cell
exposes the `(N \times N)` matrix so the Workspace can render it
as a heatmap.

### 13.8 B-7 USGS Library Alignment

```
GET /api/topic-to-usgs-v7/{scene_id}
```

Per-topic top-20 nearest splib07 spectra (cosine + SAM), best-match-
per-chapter, top-50 chapter histogram.

### 13.9 B-8 Cross-Scene Transfer

```
GET /api/cross-scene-transfer
```

Single payload — 5×5 transfer matrix of macro-F1 scores between the
five AVIRIS-class scenes resampled to a common 224-band 400-2500 nm
grid. Pavia U excluded (ROSIS).

### 13.10 B-9 Anomaly

```
GET /api/topic-anomaly/{scene_id}
GET /api/deep-anomaly/{scene_id}
```

LDA: per-doc `1 - max(theta)`, reconstruction NLL, Spearman ρ vs
theta-logistic misclassification.
Deep: per-doc reconstruction RMSE for CAE-1D and reconstruction
RMSE + KL for β-VAE.

### 13.11 B-10 Spatial Coherence

```
GET /api/topic-spatial-continuous/{scene_id}
GET /api/topic-spatial-full/{scene_id}
```

Moran's I and Geary's C on per-topic θ_k abundance maps. Continuous
version uses the sampled basis; full version refits LDA on the
full-pixel mask and adds Boundary Displacement Error vs GT.

### 13.12 B-11 Endmember Baseline

```
GET /api/endmember-baseline/{scene_id}
```

Per-endmember best-matched LDA topic + reconstruction RMSE.

### 13.13 B-12 LLM Tea-Leaves

```
GET /api/llm-tea-leaves/{scene_id}
```

Per-topic word-intrusion outcome and LLM-generated label. Two
builders are available:

* `data-pipeline/build_b12_llm_tea_leaves.py` — API-driven, calls
  Anthropic Claude via the official SDK. Gated by
  `ANTHROPIC_API_KEY`.
* `data-pipeline/build_b12_self_judge.py` — bypasses the API and
  performs both probes via deterministic spectral-region rules.
  Word-intrusion = wavelength-outlier rule (the candidate whose
  wavelength deviates farthest from the median of the candidate
  set is identified as the intruder). Label = weighted-centroid
  wavelength → 14-region spectral atlas
  (VNIR-visible / NIR water / SWIR-1 short / SWIR atmospheric /
  SWIR Al-OH / SWIR-2 carbonate / SWIR-2 long / etc.). Encoded by
  Claude Opus 4.7 (1M context) as a stand-in. **This is the
  builder currently shipped in production**, so the deployed B-12
  panel does not require an API key.

Both builders write to the same path
`data/derived/llm_tea_leaves/<scene>.json` and the route returns
the same envelope shape.

Headline intrusion accuracies under V1 (canonical topics, 6
labelled scenes): Botswana 0.75, Pavia U 0.56, Indian Pines 0.25,
Salinas 0.17, Salinas-A / KSC 0.00 — a *coherence* diagnostic that
matches F-2 c_v and F-7 NMI patterns. See the internal tech report
`03_v_sweep_results.md` §B-12 for the per-topic breakdown.

### 13.13a V-sweep endpoints (workspace `/workspace/methods/...`)

```
GET /api/v-sweep/status
GET /api/v-sweep/methods/{recipe}?scheme=uniform&q=8
GET /api/v-sweep/f1-win-matrix
```

The `methods/{recipe}` route returns a per-scene record with all
available F-axis cells (F-1, F-2, F-7, F-13, F-14, F-18, F-22) plus
the three backbone (HDP / ProdLDA / ETM) F-2 c_v values. Whitelist
covers V1..V15, V17..V20 (19 recipes); V16 reserved as scaffold.

Coverage matrix (as of 2026-05-30 / c426 — **100%**):

| Axis | Cells | % |
|---|---|---|
| F-1 macro-F1 | 114 / 114 | **100%** |
| F-2 c_v | 114 / 114 | **100%** |
| F-7 NMI | 114 / 114 | **100%** |
| F-13 SHAP | 114 / 114 | **100%** |
| F-14 jaccard | 114 / 114 | **100%** |
| F-15 LLM-judge | 114 / 114 | **100%** |
| F-17 portable transfer | 120 / 120 (V2/V10/V11/V14) | **100%** |
| F-18 reliability | 114 / 114 | **100%** |
| F-22 counterfactual | 114 / 114 | **100%** |
| HDP backbone | 114 / 114 | **100%** |
| ProdLDA backbone | 114 / 114 | **100%** |
| ETM backbone | 114 / 114 | **100%** |
| B-12 LLM tea-leaves | 6 scenes | **100%** |

**Total: 1140 / 1140 numeric cells = 100%**, plus 120 cross-scene
transfer pairs and 6 per-scene B-12 / 6 per-scene F-15 LLM-judge
records.

**Headline findings (c437 — full 4-backbone × 19-recipe F-7 NMI sweep)**:

- **V8 (NFINDR endmember-fraction) is the cross-backbone F-7 champion**
  (mean 0.431 across LDA/HDP/ProdLDA/ETM, σ = 0.06). V8 never wins
  outright under any backbone but lands top-5 under all four. Most
  cross-prior-portable label-aligned recipe in the sweep.

- **V20 (MI-weighted bands) is the second-most cross-backbone-consistent
  recipe** (mean 0.397) and the **only label-aware recipe in the
  cross-backbone top-3**. Wins under no backbone outright, but lands
  top-3 in LDA and ETM, and top-6 in HDP+ProdLDA. Additionally:

  - **Indian Pines** under LDA: wins F-2 c_v (0.88) and F-7 NMI (0.44)
    together; F-1 macro-F1 is a non-discriminating tie (~0.86, V2
    nominally highest), so this is a two-axis win, not three.
  - **Most counterfactually robust topic basis** in the sweep:
    F-22 mean median L1 = 26.3 (V12 24.5, V3 23.5).
  - Top-3 c_v under LDA / ProdLDA / ETM.

- **V11 (product quantisation, vocab M·K = 32) is the surprise**: wins
  HDP and ETM outright (0.571 / 0.530) but bombs LDA (0.292) and
  ProdLDA (0.088). Backbone-specialist profile.

- **Per-backbone F-7 winners**:

  | Backbone | Winner | F-7 NMI |
  |---|---|---|
  | LDA | V12 (GMM-token) | 0.534 |
  | HDP | V11 (product quantisation) | 0.571 |
  | ProdLDA | V8 (NFINDR endmember) | 0.328 |
  | ETM | V11 (product quantisation) | 0.530 |

- **V18 (graph-Laplacian eigenvectors)** — most reseed-reliable
  recipe among those with non-trivial vocabulary (F-18 = 0.722
  fraction of seed-pair topics with cosine >= 0.7, well above V1's
  0.255).
- **V1 (canonical band-frequency)** — never wins F-7 on any scene
  under any backbone, ranks mid-pack on F-22 (6.08), and is bypassed
  by both V20 (label-aware) and V18 (structure-aware) on the headline
  coherence / robustness / reliability axes simultaneously.

### 13.14 Cross-Method / Statistics

```
GET /api/cross-method-agreement/{scene_id}
GET /api/method-statistics-hidsag/{subset_code}
GET /api/bayesian-comparison/{regression|classification|classification-labelled|classification-labelled-deep}
GET /api/super-topics
GET /api/optuna-search/{scene_id}
GET /api/dmr-lda-hidsag/{subset_code}
GET /api/hidsag-preprocessing-sensitivity
GET /api/hidsag-cross-preprocessing-stability/{subset_code}
GET /api/neural-topic-comparison/{scene_id}
GET /api/neural-topic-seed-stability/{scene_id}
```

All from the multi-method comparison panels described in
[Multi-Axis Addendum B](Multi-Axis-Addendum-B) and
[Bayesian Method Comparison](Bayesian-Method-Comparison).

The four `/api/bayesian-comparison/*` task types are:

- `regression` — HIDSAG regression posterior (7 methods × 2 subsets
  with n≥50 — GEOMET + MINERAL1 — × their targets; 63 R²
  observations. The three small-n subsets are excluded: their R²
  explode and would dominate the pool).
- `classification` — original 5-method classification posterior
  (legacy, predates cycle 26 topic-routed-soft).
- `classification-labelled` — 5-method labelled-scene posterior
  including `topic_routed_soft` (150 observations of macro-F1).
- `classification-labelled-deep` — **cycle 54 follow-up** with the
  five gate methods from `/api/topic-routed-deep-gate/`. Decisive
  result: `raw > θ > {pca_8, cae_1d_8, beta_vae_8}` at HDI94 +
  pairwise dominance levels.

### 13.14a Wordifications (cycle 14, browsable in cycle 102)

```
GET /api/wordifications                               → index of all configs
GET /api/wordifications/{scene}/{recipe}/{scheme}/{q} → per-config payload
```

The corpus pipeline writes one JSON per
`(scene, recipe, scheme, Q)` tuple under
`data/derived/wordifications/`. The index endpoint enumerates the
available files; the per-config endpoint returns the corpus
statistics for one combination. Used by the Workspace `recipes`
tab to render the V1..V12 × {U, Q, L} × {8, 16, 32} availability
grid and per-config detail card.

**Index payload** (`WordificationsIndex` in `frontend/src/api/client.ts`):

```ts
{
  count: number,
  items: Array<{
    id: string,    // "<scene>_<recipe>_<scheme>_Q<q>"
    path: string,  // "/generated/wordifications/<id>.json"
    bytes: number,
  }>
}
```

**Per-config payload** (`WordificationPayload`):

```
scene_id, recipe, scheme, Q,                  // identification
B, D, V_full, V_actual,                       // corpus dimensions
doc_length_distribution: { mean, std, min, p25, p50, p75, max },
zero_token_doc_rate?,                         // optional
corpus_marginal_entropy_bits?,                // optional
top_tokens_by_count?: [{ token, count, p_global }, ...],
wavelengths_nm_first_last?, local_doc_term_path?, generated_at?, builder_version?
```

**Honest caveat**: only the canonical (`V1`, `uniform`, `Q=8`)
tuple has a fitted topic model behind it. The other 107 tuples
expose corpus-level statistics so the user can reason about
vocabulary granularity / sparsity / entropy, but the per-tuple
topic model is not refit on demand (that would require minutes of
server compute per click). This caveat is surfaced in the
Workspace `recipes` tab copy.

### 13.14c Per-Pixel Theta Grid (cycle 121)

Per-pixel inspection sidecar for the topic-routed-soft prediction.
For every labelled scene the pipeline writes:

```
GET /generated/topic_to_data/<scene>_theta_grid.bin
```

- Format: `binary_float32`, little-endian
- Shape: `(H, W, K)` per `topic_to_data.<scene>.theta_grid.shape`
- Stride layout: row-major `(row * W + col) * K`
- Sentinel: all-zero vector for any pixel not in the LDA training
  sample (illegal LDA simplex value, so the frontend can detect it
  by `theta.sum() < 1e-6`)

Sizes per scene (canonical V1 / Q=12 fit, per-scene
`K = max(4, min(12, n_classes))` — `Shape` column carries the actual
per-scene K):

| Scene | Shape | K | Size |
|---|---|---|---|
| Indian Pines | 145×145×12 | 12 | 986 KB |
| Salinas-A | 83×86×6 | 6 | 168 KB |
| Salinas | 512×217×12 | 12 | 5.1 MB |
| Pavia U | 610×340×9 | 9 | 7.2 MB |
| KSC | 614×512×12 | 12 | 15 MB |
| Botswana | 1476×256×12 | 12 | 18 MB |

The earlier wiki header "K=12 fit" was an over-generalisation that
mis-stated the per-scene K rule. Salinas-A (6 classes) ships at K=6;
Pavia U (9 classes) ships at K=9. The canonical formula is
`K = max(4, min(12, n_classes))` applied per scene.

Used by the Workspace `raster` tab pixel-click handler (cycle 122):
given any (row, col), the frontend reads `K` floats at the offset
above and computes the topic-routed-soft prediction
`P(L|d) = Σ_k θ_d[k] · P(L|k)` client-side (same helper as c120).

The JSON metadata stub at `topic_to_data.<scene>.theta_grid` is
shaped:

```ts
{
  format: "binary_float32",
  shape: [H, W, K],
  dtype: "float32",
  sentinel: "all_zero_vector",
  byte_order: "little_endian",
  path: "data/local/topic_to_data/<scene>_theta_grid.bin",  // legacy
  served_path: "data/derived/topic_to_data/<scene>_theta_grid.bin"
}
```

### 13.14e Segmentation Assignment Binaries (cycle 76, served in cycle 123)

For every grouping method × labelled scene the pipeline writes a
per-pixel segment-id sidecar:

```
GET /generated/groupings/<method>/<scene>/assignment.bin
```

with `method ∈ {felzenszwalb, slic_500, slic_2000, patch_7,
patch_15, pixel}`. The sidecar is `(H, W)` little-endian `uint16`
(or `uint32` when n_groups exceeds 65535, declared in the JSON
metadata at `groupings/<method>/<scene>.json.assignment_format`).

Used by the Workspace `raw` tab segmentation overlay panel (cycle
123): the panel offers a method picker, fetches the corresponding
assignment.bin, and renders it as a colored canvas raster with each
segment-id mapped to a deterministic hue via a 32-bit Knuth hash so
adjacent segments stay visually distinct.

Per-scene sizes:

| Scene | Felzenszwalb / SLIC / Patch | Pixel baseline |
|---|---|---|
| Indian Pines | 42 KB | 42 KB |
| Salinas-A | 14 KB | 14 KB |
| Salinas | 222 KB | 444 KB |
| Pavia U | 415 KB | 830 KB |
| KSC | 629 KB | 1.26 MB |
| Botswana | 756 KB | 1.51 MB |

Total: 36 (method × scene) assignment files mirrored from
`data/local/groupings/` to `data/derived/groupings/` so the FastAPI
static-file route can serve them without an additional endpoint
declaration.

The per-method JSON summary at
`groupings/<method>/<scene>.json` already carried the assignment
metadata (`assignment_format`, `assignment_dtype_max_id`,
`spatial_shape`) since cycle 76; cycle 123 added `served_path` so the
frontend can construct the canonical URL without scraping the wiki.

### 13.14f Band-Mask Refit Sweep (cycle 126)

Implements Step 8 *band-mask tweak* from `web-app-spec.md`. Four
band-restricted LDA refits per labelled scene:

| Mask id | Definition |
|---|---|
| `vnir` | bands with wavelength ∈ [400, 1100] nm |
| `swir` | bands with wavelength ∈ [1100, 2500] nm |
| `no_water` | drop bands ∈ [1350, 1430] ∪ [1800, 1950] ∪ [2480, 2500] nm |
| `top_50_fisher` | the 50 bands with the largest Fisher discriminant ratio (read from `interpretability/<scene>/band_cards.json`) |

For each (scene, mask) tuple the builder
`build_band_masked_topic_models.py` rebuilds the canonical
*band-frequency* doc-term matrix on the restricted band set, fits
LDA with the same hyperparameters as the canonical fit (online VB,
α=0.45, η=0.20, seed=42, max_iter=60, K = `max(4, min(12, n_classes))`),
and writes:

```
data/derived/band_masks/<scene>/<mask>/
  summary.json
  dominant_topic_map.bin   uint8 (H * W)   sentinel 255
  theta_grid.bin           float32 (H * W * K)   sentinel all-zero
```

plus a master `data/derived/band_masks/index.json` listing every
(scene, mask) tuple with `n_bands_kept / n_bands_full`,
`perplexity_train`, and `ari_dominant_vs_label`.

Endpoints:

```
GET /api/band-masks                              # index
GET /api/band-masks/{scene}/{mask}               # per-tuple summary
GET /generated/band_masks/{scene}/{mask}/dominant_topic_map.bin
GET /generated/band_masks/{scene}/{mask}/theta_grid.bin
```

The summary payload mirrors the canonical `topic_views.json`
contract except scoped to a single λ=0.5 top-words list (one λ is
enough for comparative inspection; the canonical fit keeps the
full 5-λ grid). It additionally reports `kept_band_indices`,
`wavelengths_nm_kept`, the `perplexity_train` and ARI diagnostics,
and the per-pixel sidecar metadata. Frontend `bandmask` tab consumes
this for the Step 8 explorer.

**Honest caveats**:

- Skipped automatically for any (scene, mask) where `n_bands_kept < 8`
  (too few bands for a sensible K=12 topic model). Pavia U (430-860
  nm) skips `swir` entirely because it has no SWIR bands; the
  `no_water` mask is a no-op there for the same reason.
- The `top_50_fisher` mask depends on
  `interpretability/<scene>/band_cards.json` having been built. If
  missing, the mask falls back to "keep all bands" silently.
- Per-pixel inspection works the same way as the canonical fit: the
  cycle-122 `PixelDetailCard` would read this `theta_grid.bin`
  instead of the canonical one. (Wiring the bandmask tab to the
  raster click-handler is a follow-up; today the bandmask tab is
  a standalone summary view with top-words + P(L|t) tables.)

### 13.14g Band-Mask Canonical Comparison (cycle 127 post-processor)

Read-only post-processor that compares each (scene, mask) refit
from §13.14f against the canonical no-mask fit:

```
GET /api/band-masks/canonical-comparison
```

For every successful (scene, mask) tuple it reports:

- `paired_ari_dominant_topics` — adjusted Rand index of the
  canonical-vs-masked dominant-topic maps on pixels labelled in
  both (1.0 = identical assignment; 0.0 = unrelated).
- `swap_rate_under_hungarian_alignment` — after Hungarian-aligning
  the masked topic ids to the canonical ones (via the confusion
  matrix of dominant-topic assignments), the fraction of paired
  pixels whose mapped dominant topic differs.
- `n_topic_swaps` — absolute count of paired pixels whose topic
  changed under the Hungarian alignment.
- `kl_p_label_given_topic_{mean,max}` — for each Hungarian-aligned
  topic pair, the KL divergence between canonical `P(L | t)` and
  masked `P(L | t)`. Reported as the mean and max across the K
  topic pairs (a high `max` flags a single topic whose meaning
  shifted dramatically; a high `mean` flags pervasive drift).
- `hungarian_assignment` — explicit dict `str(canonical_k) →
  masked_k` so the frontend can show the matching as chips.

Used by the Workspace `bandmask` tab in two places:

1. A `BandMaskComparisonOverview` table at the top of the per-scene
   view enumerates all 4 masks with paired ARI, swap rate, KL mean,
   KL max, ARI vs label, and perplexity — answering "which mask
   shifts the topics most?".
2. Inside `BandMaskDetailCard` a "vs canonical fit" panel shows the
   same metrics for the currently-selected mask plus the Hungarian
   assignment chips (`t1→t7`, `t2→t3`, …) so the user can read off
   exactly which masked topic corresponds to which canonical one.

**Sample paired ARI** (cycle 127 build, all 24 tuples):

| Scene | vnir | swir | no_water | top_50_fisher |
|---|---|---|---|---|
| Indian Pines | 0.43 | 0.53 | 0.50 | 0.40 |
| Salinas | 0.54 | 0.43 | 0.50 | 0.51 |
| Salinas-A | 0.52 | **0.77** | 0.53 | 0.35 |
| Pavia U | 0.41 | (skip) | 0.41 | 0.39 |
| KSC | 0.009 | 0.011 | 0.007 | 0.013 |
| Botswana | 0.11 | 0.013 | 0.13 | 0.12 |

The KSC + Botswana row stands out: paired ARI ≈ 0.01 means the
masked fit gives a fundamentally different topic assignment from
the canonical fit on those scenes, while Salinas-A under SWIR-only
keeps topics largely stable (paired ARI 0.77). This is a real
empirical finding the band-mask post-processor surfaces for the
first time.

### 13.14b LDA K-Sweep (cycle 14, browsable in cycle 107)

```
GET /api/lda-sweep/{scene}
```

Precomputed K-sweep over the canonical (V1 / uniform / Q=8)
corpus on the 6 labelled scenes. Used by the Workspace
`qkexplore` tab to render the perplexity / topic-diversity /
matched-cosine curves over `K ∈ {4, 6, 8, 10, 12, 16}` with
canonical K=12 highlighted.

**Payload** (`LdaSweep` in `frontend/src/api/client.ts`):

```
scene_id, K_grid, seeds, samples_per_class, wordification,
quantization_scale, train_fraction,
grid: Array<{
  K, n_seeds,
  perplexity_test_mean, perplexity_test_std,
  npmi_mean?,                                  // null when NPMI builder skipped
  topic_diversity_mean,
  matched_cosine_mean?, matched_cosine_min?,
  per_seed?: Array<{ seed, perplexity_train, perplexity_test, npmi, topic_diversity }>,
}>,
recommended_K?, recommendation_method?,
generated_at?, builder_version?
```

**Honest caveat**: live refit of LDA at user-selected K is not
supported. Each (Q, K) combination would require ~minutes of
server compute. The Workspace `qkexplore` tab presents the
offline-precomputed sweep results, which is enough to support
model-selection reasoning.

## 14. Total Endpoint Surface

As of c384 (2026-05-27) the public API exposes **62 endpoints**
after the c351 dead-route cleanup and the c606 V-sweep additions.
(Earlier drafts of this page claimed ~110, which was the pre-cleanup
count.) The breakdown below is approximate post-c606:

- 6 labelled scenes × ~17 per-scene endpoints ≈ 102 cells (adds
  cycle 51 `/api/topic-routed-deep-gate/{scene}`, cycle 61
  `/api/neural-topic-comparison/{scene}`, cycle 63
  `/api/neural-topic-seed-stability/{scene}`)
- 5 HIDSAG subsets × ~6 per-subset endpoints ≈ 30 cells
- ~12 cross-scene / cross-method / index endpoints (including
  cycle-54 `/api/bayesian-comparison/classification-labelled-deep`,
  cycle-102 `/api/wordifications` index)
- 1 K-sweep endpoint per labelled scene (cycle 107)

The smoke harness (`scripts/smoke.sh`, `scripts/smoke.ps1`)
asserts HTTP 200 on **109/109** of the most-used endpoints in
<10 seconds; runs as part of every `deploy/update.sh`. **Cycle 108**
added four SPA-shell content assertions on top of the path loop:

1. GET `/` body length ≥ 500 chars (catches empty / missing dist)
2. Body contains `<div id="root"` (catches non-React shell)
3. Body contains `<script type="module" src="...">` (catches missing build)
4. GET the entry chunk (or any modulepreload chunk) and verify
   it contains a `cycle N` version marker (catches stale bundle,
   cache issues, version.ts dropped from inclusion)

These four assertions close the empty-body deploy class that
escaped in cycles 99-101 (xstate matching bug shipped with the
old smoke harness returning 84/84 green).

Since cycle 14 (2026-05-04) the smoke count has grown:

| Cycle | Count | Endpoint added |
|---|---|---|
| 14 | 80 | initial Vite/React rebuild surface |
| 17 | 81 | super-topics |
| 19+20+21 | 82 | deep-seed-stability |
| 26 | 83 | deep-anomaly |
| 39 | 84 | classical-seed-stability |
| 53 | 85 | (deep-gate viz only — endpoint already live) |
| 54 | 85 | (Bayesian deep posterior — task_type extension, no new path) |
| 61 | 86 | neural-topic-comparison |
| 63 | 87 | neural-topic-seed-stability |
| 102 | 98 | + 10 wordification configs + index endpoint |
| 107 | 99 | + 1 wordification (V8/uniform/Q=8) for the recipes tab smoke |
| 108 | 109 | added remaining wordification combos referenced by `recipes` tab + entry-chunk content check |

## 14.1 GPU performance characteristics (cycle 59)

Five PyTorch-based heavy builders (`build_representations`,
`build_deep_seed_stability`, `build_deep_anomaly`,
`build_neural_topic_models`) auto-detect CUDA via
`torch.device("cuda" if torch.cuda.is_available() else "cpu")`
and fall back transparently to CPU when no GPU is present. On a
**reference RTX 4070 Laptop (8 GB VRAM, CUDA 12.6)**:

| Compute | CPU baseline | GPU | Speedup |
|---|---|---|---|
| `cae_3d_full` K=32 single scene | ~60 min | ~30 s | ~120× |
| Full `cae_3d_full` K-curve {4, 8, 16, 32} × 6 scenes | ~9-12 h | ~10 min | ~50× |
| 4-method × 2-N × 6-scene `deep_seed_stability` (cycles 19-37) | several hours | ~25 min | ~10-30× |
| 4-method × 6-scene × N=30 `deep_seed_stability` (cycle 60) | ~6 h estimated | ~30 min | ~12× |
| ProdLDA + ETM single (K, scene) cell | ~5-30 min | ~30 s | ~10-60× |
| ProdLDA + ETM × 5 seeds × 6 scenes (cycle 63) | ~5 h estimated | ~25 min | ~12× |

**GPU vs CPU determinism**: PyTorch with the same seed produces
deterministic results within a single device class but **not**
byte-identical across devices, because cuDNN reorders
floating-point sums for parallelism. Empirical drift on
`cae_3d_full` K=8 across 6 scenes is **±0.010 ARI** — well below
the per-seed σ ≈ 0.05 measured by `deep_seed_stability`. None of
the methodological conclusions in cycles 14-63 change between
CPU and GPU runs.

Builders that **do not benefit from a GPU** are intentionally
left CPU-only:

- `gensim_vb`, `gensim_multicore`, `tomotopy_*`
  (Gibbs / variational LDA implementations have no CUDA backend)
- `sklearn` decomposition (`pca_K`, `nmf_K`, `ica_K`, `dense_ae`)
- Bayesian builders (`build_bayesian_*`) — these use PyMC's
  default C compiled NUTS sampler. Porting to NumPyro/JAX for GPU
  sampling would be a separate cycle.

See [`scripts/GPU_SETUP.md`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/scripts/GPU_SETUP.md)
for install instructions, sanity checks, and the device-agnostic
fallback.

## 15. Where To Read Next

- [Multi-Axis Addendum B](Multi-Axis-Addendum-B) — the framework
  every B-axis endpoint serves
- [Deep Representations](Deep-Representations) — the encoders behind
  `/api/representations/{cae_1d_*|beta_vae_*|cae_2d_*|cae_3d_*}/`
- [Seed Stability and Reproducibility](Seed-Stability-and-Reproducibility) —
  the methodology behind the three stability endpoints
- [Bayesian Method Comparison](Bayesian-Method-Comparison) — the
  PyMC posteriors behind `/api/bayesian-comparison/*`
- [Analysis Workflow Architecture](Analysis-Workflow-Architecture) —
  how endpoints fit into the five-layer system
