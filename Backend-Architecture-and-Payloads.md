# Backend Architecture and Payloads

## Backend Role

The backend is deliberately lightweight at runtime.

It does not perform heavy topic-model training on request. Instead, it
serves typed, validated, compact artifacts produced by the local pipeline.

This design keeps the public app:

- fast
- deterministic
- inspectable
- compatible with compact public assets

## Repository Architecture

Relevant repository areas:

- `app/`: FastAPI backend
- `frontend/`: React + Vite SPA
- `research_core/`: reusable local validation code
- `data/`: manifests and derived assets
- `data-pipeline/`: acquisition, derivation, and benchmark scripts

## Backend Loading Model

The backend uses a static content-loading approach:

- JSON files are generated offline
- Pydantic schemas validate the content
- FastAPI exposes typed endpoints
- a combined `app-data` payload supports the current SPA

This is intentional. The public app is a viewer over validated compact
artifacts, not the primary training environment.

## Main Backend Modules

### `app/models/schemas.py`

Purpose:

- define typed models for manifests, corpus previews, segmentation
  baselines, HIDSAG summaries, real scenes, field scenes,
  spectral-library samples, and analysis diagnostics

Public importance:

- reveals the intended shape of the scientific contract
- keeps frontend and backend aligned through explicit fields

### `app/services/content.py`

Purpose:

- load JSON artifacts from disk
- validate them through Pydantic models
- cache results with `@lru_cache`
- build the aggregated app payload

Public importance:

- demonstrates that the app runtime depends on compact validated outputs,
  not on hidden training logic

### `app/routers/content.py`

Purpose:

- expose public API endpoints under `/api`

## Main Public Endpoints

The backend currently exposes:

- `/api/overview`
- `/api/datasets`
- `/api/data-families`
- `/api/corpus-recipes`
- `/api/interactive-subsets`
- `/api/corpus-previews`
- `/api/segmentation-baselines`
- `/api/local-validation-matrix`
- `/api/local-dataset-inventory`
- `/api/local-core-benchmarks`
- `/api/hidsag-subset-inventory`
- `/api/hidsag-curated-subset`
- `/api/hidsag-region-documents`
- `/api/hidsag-band-quality`
- `/api/hidsag-preprocessing-sensitivity`
- `/api/methodology`
- `/api/real-scenes`
- `/api/field-samples`
- `/api/spectral-library`
- `/api/analysis`
- `/api/demo`
- `/api/app-data`

## Payload Families

### Manifests

These live under `data/manifests/` and define durable conceptual state:

- project overview
- datasets
- data families
- corpus recipes
- interactive subset descriptors
- methodology
- local validation matrix

### Derived scientific assets

These live under `data/derived/` and represent compact outputs built from
local workflows:

- real scene summaries
- field MSI summaries
- spectral-library slices
- corpus previews
- segmentation baselines
- analysis diagnostics
- local inventory and benchmark artifacts
- HIDSAG compact summaries

## Why Typed Payloads Matter

Typed payloads make the product more robust because they force explicit
fields for:

- supervision state
- acquisition state
- public subset readiness
- recipe definitions
- validation blocks
- cluster diagnostics
- compact examples and caveats

That is more important here than building a flexible but opaque runtime.

## Current Architectural Boundary

The current public app still uses one large aggregated payload for much of
its interface. The reset direction is gradually moving toward a more
structured workflow where:

- dataset families are first-class
- interactive subsets are first-class
- corpus previews are first-class
- baseline and validation summaries are first-class
- the frontend state machine becomes clearer than the current checkpoint
  shell

## Frontend Contract

The frontend typed client mirrors the backend payload structure and knows
about:

- families
- corpus recipes
- segmentation baselines
- local-core validation summaries
- HIDSAG public summaries
- real scenes and field scenes
- spectral-library slices
- analysis diagnostics

This is important because the eventual GUI rebuild should not invent data
structures ad hoc. It should route through the typed public contract.

## Deliberate Non-Features

The public backend currently does not:

- perform heavy training jobs on request
- expose raw private archives
- expose deployment or infrastructure details
- pretend that compact outputs are equivalent to the full offline lab

Those omissions are deliberate design choices.

