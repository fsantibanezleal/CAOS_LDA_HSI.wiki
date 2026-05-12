# Local Reproduction Guide

This page is the **end-to-end recipe** for reproducing the public
results of `CAOS_LDA_HSI` from a clean clone. It targets contributors
on Linux, macOS, and Windows. Operational deployment details are
intentionally excluded.

## 1. Prerequisites

| Tool | Version | Why |
|---|---|---|
| Git | recent | clone the repo |
| Python | 3.12 | backend, data pipeline, research_core |
| Node.js | 22 LTS | frontend dev server, build, smoke |
| pnpm | 9+ (optional) | faster install; npm is also supported |
| disk | ~40 GB free | raw datasets are large |
| RAM | 8 GB+ | comfortable LDA fits on UPV/EHU scenes |
| network | reasonable | first fetch downloads multi-GB datasets |

The repository ships two virtual environments by design:

- `.venv` — light, holds the FastAPI backend dependencies
  (`requirements.txt`)
- `.venv-pipeline` — heavy, holds the scientific stack used by the
  data pipeline (`data-pipeline/requirements.txt` — numpy, scipy,
  scikit-learn, scikit-image, gensim, pyLDAvis, etc.)

Splitting the environments keeps the production app small (~30 MB of
deps) while the local pipeline can pull in scientific packages without
bloating the deploy image.

## 2. Clone

```bash
git clone https://github.com/fsantibanezleal/CAOS_LDA_HSI.git
cd CAOS_LDA_HSI
```

## 3. First Setup

The local runner takes care of bootstrapping both venvs on demand:

```powershell
# Windows / PowerShell
.\scripts\local.ps1 dev
```

```bash
# Linux / macOS
./scripts/local.sh dev
```

What this does on first run:

- creates `.venv/` and installs `requirements.txt`
- creates `.venv-pipeline/` and installs `data-pipeline/requirements.txt`
- runs `pnpm install` (or `npm install`) under `frontend/`
- regenerates the synthetic demo payload (`data/demo/demo.json`)
- generates derived assets that are missing but reproducible from
  whatever is already under `data/raw/`
- starts FastAPI on `127.0.0.1:8105` and Vite on `localhost:5173`
- opens the live frontend with hot reload

If you only need the bundled SPA (no dev server), use:

```powershell
.\scripts\local.ps1 preview
```

This builds the frontend, regenerates the demo payload, and serves the
production bundle through FastAPI on `127.0.0.1:8105`. This mirrors
the production deploy topology.

## 4. Acquiring Public Datasets

All raw data lives under `data/raw/`, which is git-ignored. The
acquisition scripts produce reproducible directory layouts under that
path. A typical first-time fetch:

```powershell
.\scripts\local.ps1 fetch-all
```

`fetch-all` runs every fetch script in sequence:

```
fetch_public_hsi.py             UPV/EHU scenes (Indian Pines, Salinas, Pavia U/C, KSC, Botswana)
fetch_public_msi.py             MicaSense RedEdge field samples
fetch_public_spectral_libraries.py  USGS Spectral Library v7 compact archives
fetch_public_unmixing.py        Borsoi Samson, Jasper Ridge, Urban
fetch_hidsag.py                 HIDSAG metadata (and ZIPs if opted-in)
fetch_ecostress_metadata.py     ECOSTRESS catalogue (bulk download is gated)
```

For HIDSAG, ZIP downloads are opt-in to avoid surprising you with
multi-gigabyte traffic. Set:

```bash
export CAOS_HIDSAG_DOWNLOAD_IDS=GEOMET,MINERAL1,MINERAL2,GEOCHEM,PORPHYRY
.\scripts\local.ps1 fetch-hidsag
```

(or the equivalent PowerShell `$env:CAOS_HIDSAG_DOWNLOAD_IDS = "..."`).

## 5. Building Compact Derived Assets

After fetching, regenerate the compact JSON the public app reads:

```powershell
.\scripts\local.ps1 build-real          # UPV/EHU scenes → real_samples.json
.\scripts\local.ps1 build-field         # MicaSense MSI → field_samples.json
.\scripts\local.ps1 build-spectral      # USGS slices → library_samples.json
.\scripts\local.ps1 build-analysis      # PCA / KMeans diagnostics
.\scripts\local.ps1 build-corpus        # corpus previews per recipe
.\scripts\local.ps1 build-baselines     # SLIC segmentation per scene
.\scripts\local.ps1 build-inventory     # unified local inventory
.\scripts\local.ps1 inspect-hidsag      # HIDSAG ZIP-level metadata
.\scripts\local.ps1 build-hidsag        # HIDSAG curated subset
.\scripts\local.ps1 build-hidsag-band-quality
```

Each script is idempotent: running it twice produces the same JSON
modulo timestamps in the manifest header.

The `dev` runner already calls a "build derived if missing" helper,
so on a clean clone with `fetch-all` already run, `dev` will rebuild
derived files in the right order on first launch.

## 6. Running The Local Validation Core

The supervised, clustering, stability, SAM, and NMF benchmarks live
in `data/derived/core/local_core_benchmarks.json`. To regenerate them:

```powershell
.\scripts\local.ps1 run-core
```

For HIDSAG-specific preprocessing sensitivity:

```powershell
.\scripts\local.ps1 run-hidsag-sensitivity
```

The shortcut for "rebuild inventory + full local-core benchmarks" is:

```powershell
.\scripts\local.ps1 build-local-core
```

`run_local_core_benchmarks.py` is the heaviest script in the repo;
allow several minutes on a modern laptop and somewhat more on machines
with limited RAM.

## 7. Sanity Smoke Test

After `dev` or `preview` are running, verify the API surface:

```powershell
.\scripts\local.ps1 smoke
```

The smoke script hits the canonical endpoints and the canonical
static assets, asserting `200`. Failure means a payload is missing —
usually because a derived script has not been run yet.

**Cycle 108 contract** (added 2026-05-12). The smoke harness now
runs two layers of assertions, both of which must pass for a
deploy to be considered green:

1. **Status loop**: GET every path in the `paths=(...)` list
   (currently 109 paths) and assert each returns a 2xx response.
   This is the layer the harness has had since cycle 14.
2. **SPA shell content loop**: four targeted assertions on the
   served HTML + entry chunk:
   - GET `/` body length ≥ 500 chars (catches an empty / missing
     `frontend/dist`)
   - body contains `<div id="root"` (catches a non-React shell)
   - body contains `<script type="module" src="..."`> (catches a
     missing build artefact)
   - GET the entry chunk (or, if not found there, any
     modulepreload chunk listed in the shell) and assert it
     contains a `cycle N` version marker baked in by Vite

These four extra checks close the empty-body deploy class that
escaped in cycles 99-101 (xstate matching bug shipped to
production while the harness reported the old 84/84 GET endpoints
green). The harness exits with code 1 on any failure and prints
the offending URL.

The bash and PowerShell implementations are kept in sync:

```bash
bash scripts/smoke.sh http://127.0.0.1:8105
```

```powershell
.\scripts\smoke.ps1 -BaseUrl http://127.0.0.1:8105
```

Expected final line on success:

```
OK shell 1611B + entry bundle 85237B at http://127.0.0.1:8105/assets/index-XXXX.js (version marker in entry)
Smoke checks passed for http://127.0.0.1:8105
```

## 8. Running The Synthetic Demo Only

If you want to render the public app without downloading any third-party
data, only the synthetic demo is needed:

```powershell
.\scripts\local.ps1 demo
.\scripts\local.ps1 preview
```

The synthetic demo (`data/demo/demo.json`) is fully public, deterministic,
and self-contained. It exists so the app shell stays usable on any
machine. The `Workspace` tab will be limited to the demo subset until
real derived assets exist.

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `404` on `/generated/...` | derived asset missing | run the corresponding `build_*` script |
| smoke fails with `500 /api/local-core-benchmarks` | benchmark JSON missing | run `run-core` |
| smoke fails with `500 /api/hidsag-curated-subset` | HIDSAG download or build skipped | run `fetch-hidsag` (with opt-in env var) and then `build-hidsag` |
| `vite` reports CORS errors | dev backend not running on `127.0.0.1:8105` | start backend first or use `preview` |
| `pip install` fails on `gensim` | mismatched Python version or missing wheels | use Python 3.12 and pre-install `wheel` |
| `npm` complains about missing dist | ran `clean` recently | run `build` again |
| stale frontend bundle in browser | service worker cache | hard reload (`Ctrl+F5`) or clear site data |

## 10. Cleaning Up

```powershell
.\scripts\local.ps1 stop      # kills dev processes from this repo
.\scripts\local.ps1 clean     # removes frontend/dist, frontend/.vite, __pycache__
```

The venvs (`.venv`, `.venv-pipeline`) and the raw data (`data/raw/`) are
**not** removed by `clean`. Delete them manually if you want a clean
slate.

## 11. Reproducible Provenance

Every committed artifact under `data/derived/` is reproducible from
two inputs:

- the scripts under `data-pipeline/`
- the raw data under `data/raw/` (which is reproducible via `fetch_*`
  scripts and the manifests under `data/manifests/`)

If a derived artifact ever drifts from its sources, the local
validation pipeline will detect the inconsistency through corpus-integrity
or topic-stability changes. Contributors are expected to flag and
investigate such drifts before publishing new claims.

## 12. Reproducing The Multi-Axis Battery (Cycles 14-37)

The full multi-axis battery requires running the deep encoders, the
seed-stability builders, the Bayesian posteriors, and the B-axis
panels. Commands assume the pipeline venv at
`data-pipeline/.venv-pipeline`:

```bash
# 1. Canonical LDA + classical reps
.venv-pipeline/Scripts/python.exe data-pipeline/build_topic_views.py
.venv-pipeline/Scripts/python.exe data-pipeline/build_representations.py

# 2. Multi-K sweep on each parameterised method
for kf in cae_1d_4 cae_1d_6 cae_1d_10 cae_1d_12 cae_1d_16 cae_1d_32 \
          beta_vae_4 beta_vae_16 beta_vae_32 \
          beta_vae_b1_8 beta_vae_b2_8 beta_vae_b8_8 beta_vae_b16_8 \
          cae_2d_4 cae_2d_16 cae_2d_32 \
          cae_3d_4 cae_3d_16 cae_3d_32 \
          dense_ae_4 dense_ae_16 dense_ae_32 \
          nmf_4 nmf_12 nmf_32 \
          ica_4 ica_8 ica_16 ica_32 \
          pca_4 pca_8 pca_16 pca_32; do
    CAOS_REPR_FILTER=$kf \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_representations.py
done

# 3. B-axis panels (auto-discover representations)
.venv-pipeline/Scripts/python.exe data-pipeline/build_linear_probe_panel.py    # B-1
.venv-pipeline/Scripts/python.exe data-pipeline/build_rate_distortion_curve.py # B-2
.venv-pipeline/Scripts/python.exe data-pipeline/build_topic_routed_classifier.py # B-3
.venv-pipeline/Scripts/python.exe data-pipeline/build_mutual_information.py    # B-4
.venv-pipeline/Scripts/python.exe data-pipeline/build_embedded_baseline.py     # B-5
.venv-pipeline/Scripts/python.exe data-pipeline/build_topic_to_usgs_v7.py      # B-7
.venv-pipeline/Scripts/python.exe data-pipeline/build_cross_scene_transfer.py  # B-8
.venv-pipeline/Scripts/python.exe data-pipeline/build_topic_anomaly.py         # B-9 LDA
.venv-pipeline/Scripts/python.exe data-pipeline/build_deep_anomaly.py          # B-9 deep
.venv-pipeline/Scripts/python.exe data-pipeline/build_topic_spatial_continuous.py # B-10
.venv-pipeline/Scripts/python.exe data-pipeline/build_topic_spatial_full.py    # B-10 full
.venv-pipeline/Scripts/python.exe data-pipeline/build_endmember_baseline.py    # B-11
ANTHROPIC_API_KEY=$KEY \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_b12_llm_tea_leaves.py  # B-12

# 4. Stability — LDA at canonical K, K-sensitivity, deep, classical
.venv-pipeline/Scripts/python.exe data-pipeline/build_topic_stability.py
CAOS_TOPIC_STABILITY_N_SEEDS=15 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_topic_stability.py
for o in -2 -1 1 2; do
    CAOS_TOPIC_STABILITY_K_OFFSET=$o \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_topic_stability.py
done
for m in cae_1d_8 beta_vae_8 cae_2d_8 cae_3d_8; do
    CAOS_DEEP_SEED_METHOD=$m \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_deep_seed_stability.py
    CAOS_DEEP_SEED_METHOD=$m CAOS_DEEP_SEED_N=15 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_deep_seed_stability.py
done
for m in pca_8 nmf_8 ica_8 dense_ae_8; do
    CAOS_CLASSICAL_SEED_METHOD=$m \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_classical_seed_stability.py
done

# 5. Bayesian comparisons (4 chains)
CAOS_NUTS_CHAINS=4 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_bayesian_method_comparison.py
CAOS_NUTS_CHAINS=4 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_bayesian_classification_labelled.py

# 6. Curate + audit
.venv-pipeline/Scripts/python.exe data-pipeline/curate_for_web.py
.venv-pipeline/Scripts/python.exe data-pipeline/audit_manifest.py

# 7. Smoke harness against the local FastAPI dev server
bash scripts/smoke.sh http://127.0.0.1:8105
```

The full sweep runs in **~6-8 hours on commodity laptop CPU** (no
GPU needed); the deep encoders are CPU-only so the canonical
results are reproducible without specialised hardware.

## 13. Reproducibility Pin

Three artifacts together pin down the contract any re-runner has
to satisfy:

1. **`research_core/raw_scenes.py`** — locks the `load_scene`
   semantics (band rejection, valid-spectrum mask, stratified
   sample). Changing it breaks every downstream builder.
2. **`data-pipeline/<builder>.py` + `requirements.txt`** — each
   builder is deterministic given the curated input, the seed,
   and the pinned package versions.
3. **`data/derived/manifests/index.json`** — declares the public
   contract. Bytes counts, file paths, claims-allowed entries, and
   a `git_sha` field that records the source commit.

A reproducer who pulls this repo at the recorded `git_sha`,
installs the pinned `data-pipeline/requirements.txt`, runs the
relevant builders, runs `curate_for_web.py`, and runs
`audit_manifest.py` should hit zero issues and a manifest byte-
for-byte identical to the published one.

## 14. Where To Read Next

- For what each script does in detail, see
  [Backend Architecture and Payloads](Backend-Architecture-and-Payloads).
- For why the offline validation matters, see
  [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks).
- For the methodology, see
  [Scientific Thesis and Method](Scientific-Thesis-and-Method) and
  [Mathematical Background](Mathematical-Background).
- For deep encoder architectures and reproducibility recipes, see
  [Deep Representations](Deep-Representations).
- For the multi-axis framework that all the B-axis panels serve,
  see [Multi-Axis Addendum B](Multi-Axis-Addendum-B).
