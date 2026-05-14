# Public Interactive Subset Layer

The public web app does not show *every* dataset, every recipe, or
every benchmark that lives in the local repository. It shows a curated
subset — the ones that have passed the
[Offline Validation framework](Offline-Validation-and-Benchmarks) and
that can be defended publicly.

This page documents the layer that gates the public app: the
**interactive subsets** manifest, what each subset must declare, and
the publication gates each subset must pass.

## 1. The Manifest

`data/manifests/interactive_subsets.json` is the declarative registry
of public subsets. It is exposed by the API at
`/api/interactive-subsets` and is the **first thing the frontend
loads** on the Workspace tab. The frontend never reads
`local_core_benchmarks.json` directly; instead it reads which subset
is `ready`, which is `prototype`, and which is `blocked`, then
requests the compact per-subset payloads referenced by that subset.

This indirection has three benefits:

- the frontend stays small and decoupled from benchmark depth
- new datasets can join the public app by adding a subset card without
  rewriting the UI
- prototype subsets can ship with caveats without leaking unstable
  charts

## 2. Subset Schema

Each subset is described by an `InteractiveSubset` record:

```
{
  "id":               "hidsag_family_d_validation",
  "title":            { "en": "HIDSAG Family D Validation Window", "es": "..." },
  "summary":          { "en": "...", "es": "..." },
  "family_id":        "D",
  "dataset_ids":      ["hidsag-geomet", "hidsag-mineral1"],
  "recipe_ids":       ["v1-band-frequency", "v3-concatenated-spectra"],
  "status":           "prototype",
  "last_validated":   "2026-05-01",
  "public_goal":      { "en": "...", "es": "..." },
  "supported_claims": [ { "id":"...", "title":..., "detail":... }, ... ],
  "blocked_claims":   [ { "id":"...", "title":..., "detail":... }, ... ],
  "artifacts":        [ { "id":"...", "title":..., "path":"data/...", "purpose":... }, ... ],
  "validation_status":[ { "block_id": "topic_stability", "status": "passed" }, ... ],
  "workflow_steps":   [ { "step": "evidence", "status": "ready" }, ... ],
  "next_steps":       [ { "en": "...", "es": "..." }, ... ]
}
```

Three of these fields drive the public app directly:

- `status` controls whether the subset card appears as `ready`,
  `prototype`, or `blocked` in the family selector
- `validation_status` lights up which validation blocks have been
  satisfied for the subset
- `workflow_steps` controls which workspace tabs are accessible for the
  subset (a subset whose `inference` step is `blocked` simply hides the
  Inference tab rather than showing an empty surface)

## 3. Status Vocabulary

Every subset is exactly one of:

- **ready** — the subset has passed the applicable validation blocks
  for its claimed scope, the artifacts referenced exist and are
  reproducible, and the chart inventory is stable. Ready subsets are
  shown without caveat banners (only with the per-chart method tags).
- **prototype** — the subset works end-to-end and is interactively
  navigable, but at least one applicable validation block is partial,
  pending, or not yet recorded. Prototype subsets are shown with an
  explicit caveat banner naming the missing blocks.
- **blocked** — the subset cannot ship publicly today. Common reasons:
  raw download is gated, license is unclear, the validation is not yet
  defendable, or required artifacts are too large for the public bundle.
  Blocked subsets are listed in the registry but not selectable in the
  app.

A subset's status is **never** higher than the lowest of its applicable
validation block statuses.

## 4. Current Public Subsets

As of 2026-05-13, the public registry exposes four first-pass subset
descriptors. The full descriptors live in
`data/manifests/interactive_subsets.json`.

**Important caveat (post-c102)**: the per-subset *Recipes* list below
records which recipes the **subset publication gate** has blessed.
Independently of that gate, the Workspace `recipes` tab (cycle 102)
exposes **all 108** combinations of V1..V12 × {uniform, quantile,
lloyd_max} × Q ∈ {8, 16, 32} via the public `/api/wordifications`
endpoint for **corpus-level inspection only** (D / V / entropy /
top tokens / doc-length distribution). The non-canonical combinations
do not have fitted topic models behind them — that constraint is the
honest disclaimer rendered on the recipes tab.

### USGS Material-Reference Slice (Family A — `ready`)

- Datasets: USGS Spectral Library v7 AVIRIS and Sentinel-2 convolutions.
- Recipes: V1, V2, V3.
- Public goal: demonstrate library-aligned material reference and
  controlled tokeniser experiments.
- Validation passed: corpus integrity, topic stability, library
  alignment. Quantisation sensitivity partial.
- Public goal: explain wordification on individual labelled spectra.
- Supported claims: tokeniser preserves wavelength identity for V1 / V3;
  V2 destroys it.
- Blocked claims: any material-identification claim from topic alone.

### Salinas Labeled Scene Pack (Family B — `ready`)

- Datasets: Salinas (corrected) and Salinas-A.
- Recipes: V1, V3, V7 (patch).
- Public goal: best current Family B public pack — demonstrate
  classification baseline competition between raw / PCA / topic-mixture
  feature spaces, and topic-vs-cluster comparisons.
- Validation passed: corpus integrity, topic stability, supervised
  downstream value, spatial coherence.
- Blocked claims: cross-scene transfer (block 9 not yet run).

### Cuprite Exploratory Mineral Pack (Family C — `ready`)

- Datasets: Cuprite AVIRIS reflectance.
- Recipes: V1, V3, V4 prototype.
- Public goal: demonstrate exploratory regimes on the canonical
  unlabelled mineral scene; align topic regimes against USGS 224-band
  references; compare against NMF on the Borsoi unmixing scenes.
- Validation passed: corpus integrity, topic stability, library
  alignment (caveat: USGS reference is approximate at this wavelength
  calibration).
- Blocked claims: any material identification of Cuprite minerals from
  topic alone.

### HIDSAG Family D Validation Window (Family D — `prototype`)

- Datasets: HIDSAG GEOMET, MINERAL1.
- Recipes: V1, V3, V7 (region documents).
- Public goal: first public reproduction of the A39 hierarchical
  inference pipeline on a redistributable dataset.
- Validation passed: corpus integrity, topic stability, document
  definition (partial), preprocessing sensitivity.
- Validation pending: cross-scene transfer, source-aware bad-band masks,
  full group-aware split sweep across all five subsets.
- Blocked claims: any per-subset accuracy claim without group-aware
  splits explicitly noted.

## 5. Publication Gates

A subset advances from `blocked` → `prototype` → `ready` only by
passing publication gates encoded in the offline validation plan:

| From → To | Required gates |
|---|---|
| `blocked` → `prototype` | dataset has a redistributable license; raw acquisition is reproducible from a script; first compact derived payload exists; the recipe set is registered in `corpus_recipes.json`; corpus-integrity (block 1) passes |
| `prototype` → `ready` | topic stability (block 2) passes; if Family B / D, supervised downstream value (block 7) passes with documented splits; if Family A / C, library alignment (block 5) passes; preprocessing sensitivity (block 8) explicitly run if absorption-driven; per-chart caveats are stable; chart inventory is frozen for the cycle |
| `ready` → `prototype` | a regression — discovered preprocessing sensitivity, missing split discipline, or new failure case forces a temporary downgrade |

These transitions are recorded in `next_steps` and `validation_status`
so the public app can always show *why* a subset is at its current
status.

## 6. Per-Subset Artifacts

Each subset's `artifacts` array points at the compact files it depends
on. Examples for the HIDSAG subset:

- `data/derived/core/hidsag_curated_subset.json`
- `data/derived/core/hidsag_region_documents.json`
- `data/derived/core/hidsag_band_quality.json`
- `data/derived/core/hidsag_preprocessing_sensitivity.json`

By shipping this list explicitly, the frontend can:

- expose direct download links to those JSON files
- display per-artifact provenance and regeneration commands
- compute a checksum-based status indicator if desired

### 6.1 Cycle-100+ per-pixel and per-method sidecars (Family B / C / D)

After cycles 121-127 the labelled-scene subsets (Family B and Family
C with labels) also ship the following sidecars in
`data/derived/topic_to_data/<scene>_*.bin` and
`data/derived/band_masks/<scene>/<mask>/*.bin`. They are pointed at
implicitly by the Workspace tabs but do not appear in the manifest
descriptors above — the manifest registry treats them as derivatives
of `topic_to_data` / `band_masks` rather than per-subset claims.

| Sidecar | Per-pixel grid | Producer | Used by |
|---|---|---|---|
| `<scene>_dominant_topic_map.bin` | uint8 H×W | `build_topic_to_data` | RasterTab dominant-topic visualiser (c14, c103) |
| `<scene>_theta_grid.bin` | float32 H×W×K | `build_topic_to_data` (c121) | RasterTab pixel-click handler (c122) |
| `groupings/<method>/<scene>/assignment.bin` | uint16 H×W (see `build_groupings.py` header) | `build_groupings` (mirror c123) | Raw tab segmentation overlay |
| `band_masks/<scene>/<mask>/dominant_topic_map.bin` | uint8 H×W | `build_band_masked_topic_models` (c126) | (reserved for future bandmask raster wiring) |
| `band_masks/<scene>/<mask>/theta_grid.bin` | float32 H×W×K | `build_band_masked_topic_models` (c126) | (reserved for future bandmask raster wiring) |

The subset-level publication gate does **not** apply to these
sidecars — they are produced by the canonical-fit pipeline as
mechanical derivatives, so they inherit whatever validation status
the canonical topic_views fit has. Future subset descriptors may
explicitly list the sidecars when the bandmask raster wiring lands
(per the cycle 127 wiki note in `Backend-Architecture-and-Payloads`).

## 7. Why The App Cannot Bypass This Layer

The public app intentionally cannot read `local_core_benchmarks.json`
directly. Reasons:

- the benchmark file is large and not all of it is public-ready
- the benchmark file's structure is allowed to drift as the local
  pipeline evolves; only the per-subset extraction is held to a stable
  schema
- not every benchmark in the file has passed its validation gates yet
- making the frontend depend on benchmark depth would re-create the
  tightly coupled monolith the project's reset is trying to leave
  behind

This is also why the **per-subset compact payload effort** is a current
priority in `_CAOS_MANAGE/wip/caos-lda-hsi/pending.md`: to extract
publishable summary cards from the deeper benchmark file so that the
frontend can stay narrow.

## 8. Roadmap For The Subset Layer

- per-subset compact `topic-cards` payload describing topics in a
  format the public app can reuse without benchmark coupling
- per-subset compact `validation-cards` payload summarising block 1–9
  status with concrete metric values
- per-subset compact `evidence-cards` payload bundling preview PNG,
  spectral curves, label maps, and measurement summaries

These payloads are the next step before the public app can split into
small focused components per workflow step.

## 9. How Contributors Add A Subset

1. Confirm the dataset family, license, and recipe compatibility.
2. Acquire raw data through a `data-pipeline/fetch_*` script or
   document the access blocker.
3. Build the compact derived assets (`build_*` and `run_*` scripts).
4. Verify the applicable validation blocks pass at the agreed
   threshold.
5. Add an `InteractiveSubset` record to
   `data/manifests/interactive_subsets.json` with `status: "prototype"`,
   filling `validation_status`, `workflow_steps`, `supported_claims`,
   `blocked_claims`, and `artifacts`.
6. Open a draft pull request and request review.
7. After review and at least one independent reproduction, the subset
   may transition to `ready`.

This process is deliberately heavier than "add a chart"; the goal is
that the public app's chart inventory stays defendable.
