# Analysis Workflow Architecture

This page describes the **end-to-end pipeline architecture** of the
project — from raw HSI cube ingestion to public web visualisation —
as a coherent sequence of stages with well-defined inputs and
outputs. It is the system-level companion to:

- [Scientific Thesis and Method](Scientific-Thesis-and-Method) — the
  *what* and *why*
- [Backend Architecture and Payloads](Backend-Architecture-and-Payloads) —
  the API surface and JSON schemas
- [Web App Workflow and GUI](Web-App-Workflow-and-GUI) — the
  user-facing experience

The architecture is intentionally **stage-functional**: each stage
reads from a well-defined upstream artifact and writes to a
well-defined downstream artifact, so any single stage can be
re-run, validated, or replaced without touching the others.

## 1. Macro Architecture — Five Layers

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 460" role="img" aria-label="Five-layer architecture">
  <style>
    .ttl { font: 600 14px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 12px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10.5px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.75; }
    .ly  { stroke: currentColor; stroke-width: 1.4; }
    .ly1 { fill: rgba(31,119,180,0.18); }
    .ly2 { fill: rgba(255,127,14,0.18); }
    .ly3 { fill: rgba(40,160,80,0.18); }
    .ly4 { fill: rgba(214,39,40,0.18); }
    .ly5 { fill: rgba(148,103,189,0.18); }
    .arr { fill: none; stroke: currentColor; stroke-width: 1.4; marker-end: url(#aw); }
  </style>
  <defs>
    <marker id="aw" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 Z" fill="currentColor"/>
    </marker>
  </defs>
  <text class="ttl" x="380" y="22" text-anchor="middle">Five layers from raw cube to web app</text>

  <g transform="translate(60,50)">
    <rect class="ly ly1" x="0"   y="0"  width="640" height="60"/>
    <text class="lbl" x="20"  y="26">L1 — Raw / Source Layer</text>
    <text class="sub" x="20"  y="48">data/raw/<scene>.{mat,zip,fits}, fetcher scripts, license / provenance manifests</text>

    <rect class="ly ly2" x="0"   y="80" width="640" height="60"/>
    <text class="lbl" x="20"  y="106">L2 — Curated Per-Scene Layer (research_core)</text>
    <text class="sub" x="20"  y="128">load_scene(scene_id) → (cube, gt, wavelengths) — band rejection, valid-spectrum mask</text>

    <rect class="ly ly3" x="0"   y="160" width="640" height="60"/>
    <text class="lbl" x="20"  y="186">L3 — Pipeline / Builders (data-pipeline/build_*.py, 67 builders)</text>
    <text class="sub" x="20"  y="208">topic models, deep encoders, validation panels, statistics, anomaly</text>

    <rect class="ly ly4" x="0"   y="240" width="640" height="60"/>
    <text class="lbl" x="20"  y="266">L4 — Derived Layer (data/derived/&lt;builder&gt;/&lt;scene&gt;.json)</text>
    <text class="sub" x="20"  y="288">curate_for_web.py manifests every artifact, audit_manifest.py validates byte sizes / orphans</text>

    <rect class="ly ly5" x="0"   y="320" width="640" height="60"/>
    <text class="lbl" x="20"  y="346">L5 — App Layer (FastAPI + Vite/React SPA)</text>
    <text class="sub" x="20"  y="368">~62 typed endpoints (post-c351 cleanup), smoke harness covers ~75 paths + SPA shell</text>

    <line class="arr" x1="320" y1="60"  x2="320" y2="80"/>
    <line class="arr" x1="320" y1="140" x2="320" y2="160"/>
    <line class="arr" x1="320" y1="220" x2="320" y2="240"/>
    <line class="arr" x1="320" y1="300" x2="320" y2="320"/>
  </g>
  <text class="sub" x="380" y="430" text-anchor="middle">Each layer has a strict contract with adjacent layers; reruns are local to one layer.</text>
</svg>
```

### 1.1 Layer 1 — Raw / Source

The unchanged source data. Public HSI scenes are ingested via
`data-pipeline/fetch_public_hsi.py` (UPV/EHU's public Indian Pines /
Salinas / Pavia / KSC / Botswana matlab files) and friends. HIDSAG
geometallurgy data lives in a private subset under `data/raw/HIDSAG/`
with explicit licence metadata.

The raw layer is **never modified by the pipeline**. Re-running the
fetcher is idempotent. The `data/raw/` tree is gitignored;
provenance manifests under `data/manifests/raw_sources.json` are
committed and tracked.

### 1.2 Layer 2 — Curated Per-Scene

`research_core/raw_scenes.py` provides a uniform `load_scene(scene_id)`
function that returns `(cube, gt, wavelengths_nm)` for every
catalogued scene. Band rejection (water-absorption bands per AVIRIS
recommendation), saturation flags, and the valid-spectrum mask
(`valid_spectra_mask`) are applied here once and consumed by every
downstream builder.

The curated layer is **what the rest of the project sees as "the
data"**. A single edit here propagates to all builders consistently.

### 1.3 Layer 3 — Pipeline / Builders

The builders are independent Python modules in `data-pipeline/`,
one per analytical surface. Convention:

```
data-pipeline/
├── build_eda_per_scene.py           # exploratory data analysis
├── build_topic_views.py             # canonical LDA fit + LDAvis
├── build_topic_to_data.py           # P(label|topic), top docs
├── build_topic_to_library.py        # USGS spectral library matching
├── build_spectral_browser.py        # binary float32 sampled spectra
├── build_validation_blocks.py       # blocked validation contracts
├── build_wordifications.py          # V1..V12 corpus recipes
├── build_groupings.py               # Felzenszwalb / SLIC / patch
├── build_cross_method_agreement.py  # ARI/NMI/V-measure pairwise
├── build_quantization_sensitivity.py # B-axis quantisation block
├── build_topic_model_variants.py    # 9 LDA-family variants
├── build_neural_topic_models.py     # ProdLDA via Pyro
├── build_dmr_lda_hidsag.py          # DMR-LDA on HIDSAG covariates
├── build_bayesian_method_comparison.py  # PyMC NUTS regression
├── build_bayesian_classification_labelled.py  # PyMC NUTS classification
├── build_optuna_hyperparam_search.py   # Optuna TPE over (K, α, η)
├── build_representations.py         # PCA/NMF/ICA/AE/CAE-1D/2D/3D/β-VAE
├── build_linear_probe_panel.py      # B-1 fair-baseline panel
├── build_rate_distortion_curve.py   # B-2 K ∈ {4..16}
├── build_topic_routed_classifier.py # B-3 topic-as-gate
├── build_mutual_information.py      # B-4 MI(z; y)
├── build_embedded_baseline.py       # B-5 [θ | PCA-K] concat
├── build_topic_stability.py         # B-6 LDA Hungarian-matched cosine
├── build_deep_seed_stability.py     # B-6 deep encoders
├── build_classical_seed_stability.py # B-6 sklearn methods
├── build_topic_to_usgs_v7.py        # B-7 USGS splib07 alignment
├── build_cross_scene_transfer.py    # B-8 fit on A, infer on B
├── build_topic_anomaly.py           # B-9 LDA recon NLL
├── build_deep_anomaly.py            # B-9 deep recon RMSE
├── build_topic_spatial_continuous.py # B-10 sampled basis
├── build_topic_spatial_full.py      # B-10 full-pixel mask
├── build_endmember_baseline.py      # B-11 NFINDR + ATGP
├── build_b12_llm_tea_leaves.py      # B-12 LLM (gated)
├── build_hidsag_cross_preprocessing_stability.py  # B-6 follow-up HIDSAG
├── build_hierarchical_super_topics.py  # cross-scene super-topics
├── build_lda_sweep.py                  # K-sweep K∈{4..16}, recommended_K (c107)
├── build_band_masked_topic_models.py   # Step 8 — 4 masks × 6 scenes (c126)
├── build_band_mask_canonical_comparison.py  # paired ARI / Hungarian / KL (c127)
└── ...
```

**Cycle-100+ builder additions**:

- `build_lda_sweep.py` (cycle 107) computes K-sweep over K ∈ {4, 6,
  8, 10, 12, 16} × 5 seeds with `perplexity_test_mean ± std`,
  `npmi_mean`, `topic_diversity_mean`, `matched_cosine_{mean,min}`,
  and a composite `recommended_K` per scene. Output:
  `data/derived/lda_sweep/<scene>.json`.
- `build_band_masked_topic_models.py` (cycle 126) refits canonical-K
  LDA on band-restricted corpora for 4 masks (`vnir`, `swir`,
  `no_water`, `top_50_fisher`) × 6 scenes. Outputs per (scene, mask):
  `summary.json` + `dominant_topic_map.bin` (uint8 H×W) +
  `theta_grid.bin` (float32 H×W×K). Plus master index. Pavia U
  `swir` auto-skipped (no SWIR bands at 430-860 nm).
- `build_band_mask_canonical_comparison.py` (cycle 127, read-only
  post-processor) compares each (scene, mask) refit against the
  canonical no-mask fit. Computes paired ARI, swap rate under
  Hungarian topic-id alignment, n_topic_swaps, and Hungarian-aligned
  KL on P(L|t). Output: `data/derived/band_masks/canonical_comparison.json`.

`build_topic_to_data.py` also gained a per-pixel **theta_grid sidecar**
in cycle 121 — see Layer 4 below.

Builders are written so that:

- Their input is the `load_scene(scene_id)` interface or another
  builder's `data/derived/<other-builder>/<scene>.json` payload.
- Their output is a **single JSON file per scene** under
  `data/derived/<this-builder>/<scene>.json` (some emit per-method
  subdirs, e.g. `data/derived/representations/<method>/<scene>.json`).
- The output schema is documented in
  [Backend Architecture and Payloads](Backend-Architecture-and-Payloads).
- They are idempotent: a re-run produces a byte-identical artifact
  given the same seed.

### 1.4 Layer 4 — Derived / Manifest

`data-pipeline/curate_for_web.py` walks the `data/derived/` tree
and emits `data/derived/manifests/index.json`, which is the
**single source of truth** for what artifacts exist, how many
files each builder produced, total bytes, and which **claims** the
project commits to (e.g. *"the canonical fit at K = 12 on Indian
Pines reaches matched-cosine ≥ 0.95 across 7 seeds"*).

`data-pipeline/audit_manifest.py` then validates the manifest:

- Every artifact path exists on disk with the declared bytes
- Per-builder `files_count` and `total_bytes` are internally
  consistent
- No `data/derived/*` JSON / PNG / BIN / NPY file is missing from
  the manifest (orphan check)
- Every claim resolves to ≥ 1 artifact

A clean audit is a precondition for `deploy/update.sh`.

**Cycle-100+ derived-layer additions** (beyond the per-builder JSON
outputs documented in Layer 3):

| Path | Producer | Shape / size | What |
|---|---|---|---|
| `data/derived/topic_to_data/<scene>_theta_grid.bin` | `build_topic_to_data.py` (c121) | float32 H×W×K | per-pixel θ sidecar; sentinel all-zero for non-sampled pixels |
| `data/derived/topic_to_data/<scene>_dominant_topic_map.bin` | `build_topic_to_data.py` | uint8 H×W | per-pixel argmax θ; sentinel 255 |
| `data/derived/groupings/<method>/<scene>/assignment.bin` | `build_groupings.py` (c123 mirror) | uint16 / uint32 H×W | segmentation-overlay per-pixel id |
| `data/derived/band_masks/<scene>/<mask>/dominant_topic_map.bin` | `build_band_masked_topic_models.py` (c126) | uint8 H×W | masked-fit per-pixel argmax |
| `data/derived/band_masks/<scene>/<mask>/theta_grid.bin` | `build_band_masked_topic_models.py` (c126) | float32 H×W×K | masked-fit per-pixel θ |
| `data/derived/band_masks/<scene>/<mask>/summary.json` | `build_band_masked_topic_models.py` (c126) | ~10-25 KB | masked-fit per-tuple summary (top-words, P(L|t), perplexity, ARI, lda_config) |
| `data/derived/band_masks/index.json` | `build_band_masked_topic_models.py` (c126) | ~10 KB | 24-entry master index of (scene, mask) tuples |
| `data/derived/band_masks/canonical_comparison.json` | `build_band_mask_canonical_comparison.py` (c127) | 13.7 KB | 24-entry paired-ARI / swap-rate / KL diff vs canonical |

`curate_for_web.py` registers all of these in the `claims_allowed`
list so the auditor accepts them. Manifest count went from 1592
(pre-c100) to 1705 (post-c127) to 3895 (current, post-HIDSAG/v-sweep band-mask
sweep).

### 1.5 Layer 5 — App

The FastAPI backend (`app/main.py` + `app/routers/content.py`)
mounts `data/derived/` as `/generated/*` static files for direct
binary access (spectra `.bin`, density `.bin`, preview `.png`) and
exposes ~62 typed endpoints (as of c384) on `/api/*` that load specific JSON
artifacts via the typed service layer (`app/services/content.py`).

The Vite + React SPA (`frontend/`) is the same-origin client. In
production it is built into `frontend/dist/` and served by FastAPI
via `app.mount("/", StaticFiles(...))` with the SPA-fallback route.

## 2. The Per-Scene Data Flow

The deepest single flow is the per-scene canonical fit. Reading a
labelled scene like Indian Pines from raw to backend payload:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 480" role="img" aria-label="Per-scene data flow">
  <style>
    .ttl { font: 600 14px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.75; }
    .raw { fill: rgba(31,119,180,0.18); stroke: rgba(31,119,180,1); stroke-width: 1.4; rx: 6; }
    .cur { fill: rgba(255,127,14,0.18); stroke: rgba(255,127,14,1); stroke-width: 1.4; rx: 6; }
    .pip { fill: rgba(40,160,80,0.18); stroke: rgba(40,160,80,1); stroke-width: 1.4; rx: 6; }
    .der { fill: rgba(214,39,40,0.18); stroke: rgba(214,39,40,1); stroke-width: 1.4; rx: 6; }
    .arr { fill: none; stroke: currentColor; stroke-width: 1; marker-end: url(#fl); }
  </style>
  <defs>
    <marker id="fl" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
      <path d="M 0 0 L 10 5 L 0 10 Z" fill="currentColor"/>
    </marker>
  </defs>
  <text class="ttl" x="380" y="22" text-anchor="middle">Per-scene flow — Indian Pines (illustrative)</text>

  <g transform="translate(40,50)">
    <rect class="raw" x="0"   y="0"   width="160" height="60"/>
    <text class="lbl" x="80"  y="22"  text-anchor="middle">Raw .mat cube</text>
    <text class="sub" x="80"  y="38"  text-anchor="middle">(145, 145, 200) float32</text>
    <text class="sub" x="80"  y="52"  text-anchor="middle">UPV/EHU mirror</text>

    <rect class="cur" x="200" y="0"   width="160" height="60"/>
    <text class="lbl" x="280" y="22"  text-anchor="middle">load_scene</text>
    <text class="sub" x="280" y="38"  text-anchor="middle">drop water bands</text>
    <text class="sub" x="280" y="52"  text-anchor="middle">valid_spectra_mask</text>

    <rect class="cur" x="400" y="0"   width="160" height="60"/>
    <text class="lbl" x="480" y="22"  text-anchor="middle">stratified sample</text>
    <text class="sub" x="480" y="38"  text-anchor="middle">220 per class</text>
    <text class="sub" x="480" y="52"  text-anchor="middle">N ≈ 2812</text>

    <rect class="cur" x="600" y="0"   width="120" height="60"/>
    <text class="lbl" x="660" y="22"  text-anchor="middle">spectra_norm</text>
    <text class="sub" x="660" y="38"  text-anchor="middle">min-max per row</text>

    <line class="arr" x1="160" y1="30" x2="200" y2="30"/>
    <line class="arr" x1="360" y1="30" x2="400" y2="30"/>
    <line class="arr" x1="560" y1="30" x2="600" y2="30"/>

    <!-- Wordification fan-out -->
    <rect class="pip" x="0"   y="100" width="160" height="60"/>
    <text class="lbl" x="80"  y="122" text-anchor="middle">Wordification V3</text>
    <text class="sub" x="80"  y="138" text-anchor="middle">band-frequency tokens</text>
    <text class="sub" x="80"  y="152" text-anchor="middle">scheme=uniform, Q=12</text>

    <rect class="pip" x="200" y="100" width="160" height="60"/>
    <text class="lbl" x="280" y="122" text-anchor="middle">LDA canonical fit</text>
    <text class="sub" x="280" y="138" text-anchor="middle">K=max(4,min(12,classes))</text>
    <text class="sub" x="280" y="152" text-anchor="middle">α=0.45, η=0.20 (sklearn)</text>

    <rect class="pip" x="400" y="100" width="160" height="60"/>
    <text class="lbl" x="480" y="122" text-anchor="middle">Deep encoders</text>
    <text class="sub" x="480" y="138" text-anchor="middle">CAE-1D, β-VAE</text>
    <text class="sub" x="480" y="152" text-anchor="middle">CAE-2D, CAE-3D</text>

    <rect class="pip" x="600" y="100" width="120" height="60"/>
    <text class="lbl" x="660" y="122" text-anchor="middle">PCA / NMF / ICA</text>
    <text class="sub" x="660" y="138" text-anchor="middle">K-multi sweep</text>

    <line class="arr" x1="660" y1="60"  x2="80"  y2="100"/>
    <line class="arr" x1="660" y1="60"  x2="280" y2="100"/>
    <line class="arr" x1="660" y1="60"  x2="480" y2="100"/>
    <line class="arr" x1="660" y1="60"  x2="660" y2="100"/>

    <!-- B-axis fan-out -->
    <rect class="der" x="0"   y="200" width="160" height="60"/>
    <text class="lbl" x="80"  y="222" text-anchor="middle">B-1 linear probe</text>
    <text class="sub" x="80"  y="240" text-anchor="middle">θ vs all K-dim</text>

    <rect class="der" x="200" y="200" width="160" height="60"/>
    <text class="lbl" x="280" y="222" text-anchor="middle">B-3 topic-routed</text>
    <text class="sub" x="280" y="240" text-anchor="middle">soft + hard mixture</text>

    <rect class="der" x="400" y="200" width="160" height="60"/>
    <text class="lbl" x="480" y="222" text-anchor="middle">B-6 stability</text>
    <text class="sub" x="480" y="240" text-anchor="middle">N=7, N=15 seeds</text>

    <rect class="der" x="600" y="200" width="120" height="60"/>
    <text class="lbl" x="660" y="222" text-anchor="middle">B-9 anomaly</text>
    <text class="sub" x="660" y="240" text-anchor="middle">ρ vs misclass</text>

    <line class="arr" x1="280" y1="160" x2="80"  y2="200"/>
    <line class="arr" x1="280" y1="160" x2="280" y2="200"/>
    <line class="arr" x1="280" y1="160" x2="480" y2="200"/>
    <line class="arr" x1="280" y1="160" x2="660" y2="200"/>

    <!-- Curate + serve -->
    <rect class="der" x="100" y="300" width="280" height="60"/>
    <text class="lbl" x="240" y="324" text-anchor="middle">curate_for_web.py</text>
    <text class="sub" x="240" y="342" text-anchor="middle">data/derived/manifests/index.json</text>
    <text class="sub" x="240" y="356" text-anchor="middle">+ audit_manifest.py</text>

    <rect class="der" x="420" y="300" width="280" height="60"/>
    <text class="lbl" x="560" y="324" text-anchor="middle">FastAPI /api/*</text>
    <text class="sub" x="560" y="342" text-anchor="middle">Vite SPA /workspace/&lt;scene&gt;</text>
    <text class="sub" x="560" y="356" text-anchor="middle">smoke ~75/75 green (post-c351)</text>

    <line class="arr" x1="240" y1="260" x2="240" y2="300"/>
    <line class="arr" x1="380" y1="330" x2="420" y2="330"/>
  </g>
</svg>
```

The diagram covers the **canonical** flow. In practice, the same
`spectra_norm` matrix is the input to **40+ downstream builders**
that each produce one JSON per scene per method per K. The
fanout is what gives the project its multi-axis evaluation
capacity.

## 3. The Two Document Constructions — A Note On Design

The most critical design choice in the project is the **document
constructor** — how a continuous spectrum becomes the discrete
"document" LDA expects. The project uses **two parallel families**
of constructors, both consumed by topic models simultaneously:

1. **Spectral wordification (V1-V12)**: each spectrum becomes a
   sequence of discrete tokens. The 12 recipes vary by which feature
   of the spectrum they encode (raw band intensity, derivative,
   wavelet coefficient, endmember fraction, region-mean SAM, GMM
   component, etc.). See
   [Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification).
2. **Spatial groupings**: each pixel is replaced by a region
   identifier from a segmentation (Felzenszwalb, SLIC at multiple
   scales, patch-7, patch-15). The resulting "documents" are super-
   pixels, and per-method ARI / NMI / V-measure pairwise agreement
   matrices quantify which segmentation best matches the ground-
   truth class boundaries.

These two families are orthogonal — a topic model can be fit on
band-frequency tokens *within* SLIC super-pixel documents, etc.
The current canonical fit uses the V3 band-frequency tokenisation
on per-pixel documents because that combination has the cleanest
match to the LDA generative story (each document is one
spectrum's word counts; topics are spectral modes).

## 4. The Two Compute Tiers

The project is architected to run on **commodity laptop hardware**.
There are two compute tiers:

- **Light tier** (≤ 2 minutes per scene): EDA, wordification, LDA
  canonical fits, PCA/NMF/ICA representations, statistics builders
  (Friedman / Wilcoxon / Cliff δ), validation blocks, manifest
  curation, smoke harness. These run in `python` with the venv at
  `data-pipeline/.venv-pipeline`.
- **Heavy tier** (≤ 30 minutes per scene): Optuna sweeps, deep
  encoders (`build_representations.py` with torch CAE / β-VAE),
  DMR-LDA via `tomotopy`, Bayesian NUTS posteriors via `pymc`. Same
  venv; deliberately CPU-only torch so the canonical results are
  reproducible without GPU access.

There is no third tier. The project is intentionally
"scientific-laptop scale".

## 5. The Reproducibility Contract

Three artifacts together pin down the contract that any
re-runner has to satisfy:

1. **`research_core/raw_scenes.py`** — locks `load_scene` semantics.
   Changing it breaks every downstream builder.
2. **`data-pipeline/<builder>.py`** — each builder's main function
   is deterministic given the (curated input, seed). The seed is
   either a module constant (`RANDOM_STATE = 42`) or an env-var
   override (`CAOS_*` family).
3. **`data/derived/manifests/index.json`** — declares the public
   contract. Bytes counts, file paths, claims-allowed entries, and
   a `git_sha` field that records the source commit.

A reproducer who pulls this repo at a given `git_sha`, installs
the pinned `data-pipeline/requirements.txt`, runs the relevant
builders, runs `curate_for_web.py`, and runs `audit_manifest.py`
should hit zero issues and a manifest byte-for-byte identical to
the published one.

## 6. The Web App As A Thin Surface

The web app is intentionally a **thin client**. The SPA does not
rerun any analysis; it only reads JSON / binary payloads from the
backend, renders them, and stores user-facing UI state (theme,
language, navigation step) locally.

The architectural consequence is that **the wiki, the Python data
pipeline, and the React SPA can all be developed independently**.
The pipeline produces a JSON contract; the SPA consumes that
contract; the wiki documents the contract.

## 7. Public Surfaces

| Surface | URL / path | Audience |
|---|---|---|
| Live web app | https://lda-hsi.fasl-work.com/ | Public |
| API root | https://lda-hsi.fasl-work.com/api/* | Programmatic clients |
| Static derived | https://lda-hsi.fasl-work.com/generated/* | Direct artifact downloads |
| GitHub source | https://github.com/fsantibanezleal/CAOS_LDA_HSI | Developers |
| GitHub wiki | https://github.com/fsantibanezleal/CAOS_LDA_HSI/wiki | Researchers |

## 8. The Continuous Integration Loop

Every code change goes through:

```
task/<id>/<desc> branch
  → PR to develop (pytest + smoke harness in CI)
  → merge into develop
  → PR develop → main (only when something deploy-worthy is ready)
  → merge into main
  → ssh + bash deploy/update.sh on hetzner-fasl-prod
  → smoke harness ~75/75 green (post-c351) on 127.0.0.1:8105
```

The smoke harness (`scripts/smoke.sh` / `scripts/smoke.ps1`)
exercises the 84 most important endpoints with a single GET each and
asserts HTTP 200. It runs in <10 seconds and is part of every
deploy.
