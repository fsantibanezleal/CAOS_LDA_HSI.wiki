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

The frontend mirrors every model in `frontend/src/lib/api.ts`.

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

Two complementary endpoints:

- `/api/topic-routed-classifier/{scene_id}` — original B-3.
  Five methods compared via 5-fold logistic on raw spectrum:
  `raw_logistic`, `pca_K_logistic`, `theta_logistic`,
  `topic_routed_hard`, `topic_routed_soft`.
- `/api/topic-routed-deep-gate/{scene_id}` — B-3 follow-up
  (cycle 51). Five candidate **gates** compared on per-fold macro
  F1: `raw_logistic` (no gate), `theta_routed` (LDA topic mixture
  on the natural Dirichlet simplex), `pca_8_routed`,
  `cae_1d_8_routed`, `beta_vae_8_routed` (deep latents softmaxed
  onto a simplex). Tests whether any deep encoder can replace θ as
  the gating mechanism. Bayesian-decisive answer: **no** — see
  `/api/bayesian-comparison/classification-labelled-deep`.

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
GET /api/deep-seed-stability/{scene_id}?method={cae_1d_8|beta_vae_8|cae_2d_8|cae_3d_8}&n_seeds={7|15}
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

Per-topic word-intrusion outcome and LLM-generated label (Anthropic
`claude-haiku-4-5`). Returns 404 with hint when no
`ANTHROPIC_API_KEY` is set.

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
```

All from the multi-method comparison panels described in
[Multi-Axis Addendum B](Multi-Axis-Addendum-B) and
[Bayesian Method Comparison](Bayesian-Method-Comparison).

## 14. Total Endpoint Surface

After cycles 14-54 the public API exposes **~99 endpoints** across:

- 6 labelled scenes × ~16 per-scene endpoints ≈ 96 cells
- 5 HIDSAG subsets × ~6 per-subset endpoints ≈ 30 cells
- ~11 cross-scene / cross-method / index endpoints (now including
  the cycle-51 `/api/topic-routed-deep-gate/{scene}` and the
  cycle-54 `/api/bayesian-comparison/classification-labelled-deep`)

The smoke harness (`scripts/smoke.sh`, `scripts/smoke.ps1`)
asserts HTTP 200 on **85/85** of the most-used endpoints in <10
seconds; runs as part of every `deploy/update.sh`.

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
