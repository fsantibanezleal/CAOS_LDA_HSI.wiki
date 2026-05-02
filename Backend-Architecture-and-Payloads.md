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

## 13. Where To Read Next

- For the dataset side, see [Dataset Families and Sources](Dataset-Families-and-Sources)
  and [HIDSAG Family D Workflows](HIDSAG-Family-D-Workflows).
- For the scientific side, see
  [Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification)
  and [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks).
- For local reproduction commands, see
  [Local Reproduction Guide](Local-Reproduction-Guide).
- For the planned UI structure, see
  [Web App Workflow and GUI](Web-App-Workflow-and-GUI).
- For the public subset gating, see
  [Public Interactive Subset Layer](Public-Interactive-Subset-Layer).
