# Dataset Families and Sources

This page is the canonical inventory of datasets used by the project.
Every dataset is classified into one of four families. The family
controls which recipes, baselines, and inference modes are valid; it
also controls what claims the public app may show.

The companion page [HIDSAG Family D Workflows](HIDSAG-Family-D-Workflows)
documents the project's own database in depth.

## 1. The Four Families

| Family | Definition | Supervision available | Valid recipes | Valid claims |
|---|---|---|---|---|
| **A** | Individual labelled or measured spectra | material label, sample ID, optional response variables | V1, V2, V3, V4, V5 | material similarity, library alignment, supervised regression / classification when targets exist |
| **B** | Spectral images with pixel labels | pixel / patch / ROI / class labels | V1, V3, V4, V6, V7 | classification baselines, topic-vs-cluster comparison, label-aware inference |
| **C** | Spectral images without labels | none | V1, V3, V4, V7 | exploratory regimes, library-alignment proxy, NMF / SAM comparison — explicit caveats only |
| **D** | Regions or samples with measured response variables | per-sample / per-region measured targets | V1, V3, V4, V7, V8 | hierarchical topic-routed regression and classification on real targets |

## 2. Local Inventory Snapshot

The current local inventory is exposed by the API at
`/api/local-dataset-inventory` and lives in
`data/derived/core/local_dataset_inventory.json`. As of 2026-05-02 it
records 21 catalogued datasets with 10 having local raw evidence and a
local raw footprint of approximately 31.6 GB.

A live snapshot of this inventory is shown in the public app
**Datasets** tab. The table below summarises the most relevant
publicly redistributable datasets actively used by the project.

## 3. Family A — Individual Labelled Or Measured Spectra

### USGS Spectral Library v7

- Source: U.S. Geological Survey Digital Spectral Library 07.
- Reference: Kokaly, R. F. et al. (2017). *USGS Spectral Library
  Version 7*. USGS Data Series 1035. [doi](https://doi.org/10.3133/ds1035).
- License: U.S. Government work, redistributable.
- Bands: covers the full VIS–TIR range; the project uses the AVIRIS
  (224 bands) and Sentinel-2 (10 / 20 m bands) convolved subsets.
- Local pipeline: `data-pipeline/fetch_public_spectral_libraries.py`
  → `data-pipeline/build_spectral_library_samples.py`.
- Public payload: `data/derived/spectral/library_samples.json`.
- Status: **ready** — public app exposes 26 compact samples spanning
  minerals, soils, vegetation, and synthetic mixtures.

### ECOSTRESS Spectral Library

- Source: NASA / Caltech ECOSTRESS Spectral Library (formerly known as
  ASTER Spectral Library v2.x).
- License: NASA public, *but bulk export currently requires an account
  / session*. The repo records this as an explicit access-gated source
  in `data-pipeline/fetch_ecostress_metadata.py`.
- Status: **planned**. Local metadata is reproduced; bulk reproducible
  download is an open task.

## 4. Family B — Spectral Images With Pixel Labels

The classic UPV/EHU benchmark scenes:

| Scene | Sensor | Bands B | Spatial | Classes | D (canonical) | K (canonical) | License | Status |
|---|---|---|---|---|---|---|---|---|
| Indian Pines (corrected) | AVIRIS | 200 | 145 × 145 | 16 | 2812 | 12 | research-public | **ready** |
| Salinas (corrected) | AVIRIS | 204 | 512 × 217 | 16 | 3520 | 12 | research-public | **ready** |
| Salinas-A (subscene) | AVIRIS | 204 | 86 × 83 | 6 | 1320 | 6 | research-public | **ready** |
| Pavia University | ROSIS | 103 | 610 × 340 | 9 | 1980 | 9 | research-public | **ready** |
| Pavia Centre | ROSIS | 102 | 1096 × 1096 | 9 | — | — | research-public | catalogued |
| Kennedy Space Center | AVIRIS | 176 | 512 × 614 | 13 | 2686 | 12 | research-public | **ready** |
| Botswana | Hyperion | 145 | 1476 × 256 | 14 | 2775 | 12 | research-public | **ready** |

**D / K columns** added 2026-05-14 — see paper Suppl C (conference)
and Suppl E (journal) for the per-scene sampling protocol. D = number
of documents entering the canonical fit (stratified 220-per-class
without replacement; classes with < 100 labelled pixels rejected).
K = canonical topic count under the rule
`K = max(4, min(12, n_classes))`.

Source: GIC research group, Universidad del País Vasco / Euskal Herriko
Unibertsitatea —
[ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes](https://www.ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes).

Local pipeline:
`data-pipeline/fetch_public_hsi.py` →
`data-pipeline/build_real_samples.py` →
`data-pipeline/build_segmentation_baselines.py` →
`data-pipeline/run_local_core_benchmarks.py`.

Public payloads: `data/derived/real/real_samples.json` and previews,
`data/derived/baselines/segmentation_baselines.json`,
`data/derived/core/local_core_benchmarks.json`.

### Future Family B Additions

- **WHU-Hi** — HanChuan, HongHu, LongKou. Wuhan University benchmark
  set with very dense per-pixel labels and high resolution. Considered
  for inclusion as compact subsets when license terms are satisfied.
- **HyRANK** — Dioni and Loukia (Greece) labelled scenes from IEEE
  GRSS 2018. Tracked.
- **Houston 2013 / 2018 / 2020** — IEEE GRSS Data Fusion Contest.
  Multi-modal HSI + LiDAR, urban material labels. Future work.
- **EuroSAT (Sentinel-2)** — labelled patches, 27 000 images, 10
  classes. Useful for satellite-scale Family B claims.

The full ranking and current status of these candidates is in the
[research memo](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/docs/research-memo-2026-05.md).

## 5. Family C — Spectral Images Without Labels

### Cuprite AVIRIS (UPV/EHU Reflectance Slice)

- Source: AVIRIS Cuprite Nevada flight, reflectance slice published by
  GIC research group UPV/EHU.
- Bands: 188–224 depending on the slice (the project uses a 224-band
  bad-band-trimmed version).
- Spatial: 614 × 512 (full Cuprite scene) or smaller crops.
- Reference labels: none distributed; mineralogical interpretation
  exists in the literature but is not redistributed.
- Status: **ready** — used as the canonical Family C exploratory
  scene.

### Borsoi Unmixing ROIs

The publicly redistributable hyperspectral unmixing benchmark by
Borsoi et al. (2020 / 2021):

- Source: GitHub repository [ricardoborsoi/MUA_GIST](https://github.com/ricardoborsoi/MUA_GIST_release).
- Scenes:
  - **Samson** — 3 endmembers, 95 × 95 pixels, 156 bands.
  - **Jasper Ridge** — 4 endmembers, 100 × 100 pixels, 198 bands.
  - **Urban** — 4 / 6 endmembers, 307 × 307 pixels, 162 bands.
- License: research-public.
- Status: **ready** — used for NMF / unmixing baselines and topic
  comparison. Topic claims are explicitly framed as exploratory.

### MicaSense RedEdge Field Samples

- Source: official MicaSense GitHub examples.
- Bands: 5 (Blue, Green, Red, Red-Edge, NIR).
- Status: **ready** — used as a Family C example with heuristic strata
  (NDVI bands, vegetation index thresholds). No verified ground-truth
  labels; topic claims are exploratory.

### Future Family C Additions

- **EnMAP, PRISMA** — public mission tiles with full SWIR coverage.
  Useful for satellite-scale Family C scenes.
- **NEON Airborne Observation Platform** — flight-line subsets with
  flux-tower correlation. Tracked but volume-heavy.
- **AVIRIS-NG** — high-resolution airborne flights, including some
  publicly available datasets for environmental monitoring.

## 6. Family D — Regions With Measurements Or External Variables

### HIDSAG (This Project)

- Source: Ehrenfeld, A., Egaña, Á., Santibáñez-Leal, F. A., Garrido,
  F., Navarro, F. (2023). *HIDSAG: Hyperspectral Image Database for
  Supervised Analysis in Geometallurgy*. **Scientific Data** 10,
  164. [doi:10.1038/s41597-023-02061-x](https://doi.org/10.1038/s41597-023-02061-x).
- License: CC-BY 4.0.
- Subsets currently used locally:
  - `GEOMET` — geometallurgical samples
  - `MINERAL1` and `MINERAL2` — controlled mineral mixtures
  - `GEOCHEM` — geochemical-response samples
  - `PORPHYRY` — porphyry-deposit samples
- Acquisition modes: `SWIR_low`, `VNIR_low`, `VNIR_high`.
- Response variables: per-sample mineralogical and geometallurgical
  measurements (composition, grade, recovery, hardness indicators
  depending on subset).
- Local pipeline: `data-pipeline/fetch_hidsag.py` →
  `data-pipeline/inspect_hidsag_zip.py` →
  `data-pipeline/build_hidsag_curated_subset.py` →
  `data-pipeline/build_hidsag_band_quality.py` →
  `data-pipeline/build_hidsag_region_documents.py` →
  `data-pipeline/run_hidsag_preprocessing_sensitivity.py`.
- Public payloads:
  - `data/derived/core/hidsag_subset_inventory.json`
  - `data/derived/core/hidsag_curated_subset.json`
  - `data/derived/core/hidsag_region_documents.json` and `.npz`
  - `data/derived/core/hidsag_band_quality.json`
  - `data/derived/core/hidsag_preprocessing_sensitivity.json`

The deep page is [HIDSAG Family D Workflows](HIDSAG-Family-D-Workflows).

### Future Family D Additions

- Additional public field datasets with measured XRF, mineralogy,
  moisture, yield, or geomechanical variables.
- Curated subsets of the original A39 DB1 / DB2 datasets *only* if a
  public license is obtained — currently those datasets are private.

## 7. Acquisition And Provenance Discipline

Every dataset card in the public app must record:

- direct source URL or DOI
- license note
- file size and checksum
- access mode (direct, login-gated, request-only, private)
- supervision status (none, material label, pixel label, class label,
  measurement vector)
- acquisition mode (sensor, wavelength range, spatial resolution)
- recipe compatibility (which V1–V8 are valid)
- baselines available (which clustering / unmixing methods make sense)
- date accessed and date validated
- notes on bad bands, calibration caveats, and known artifacts

The dataset card schema is enforced by the typed payload
`DatasetEntry` in `app/models/schemas.py` and rendered as a card list
in the public app's **Datasets** tab.

## 8. Why Some Datasets Are Cataloged But Not Used

The local inventory contains datasets that are catalogued for
traceability but not actively used in benchmarks. Reasons:

- **license unclear** — for example some commercial UAV scenes are
  catalogued but excluded from public app payloads.
- **size-prohibitive** — full SpectralEarth (3.3 TB) and full WHU-Hi
  cubes are too large for direct repo redistribution; sampled tiles
  are planned but not yet committed.
- **access-gated** — ECOSTRESS bulk export is currently login-gated.
- **wavelength calibration weak** — some MicaSense single-flight
  scenes lack documented calibration metadata for serious mineral
  comparison.

These exclusions are made explicit so contributors can decide whether
to invest time in unblocking a specific source.

## 9. Inventory Status — 2026-05-13 (post-c127)

The current `data/manifests/raw_sources.json` and
`research_core/inventory.py` track **21 catalogued datasets**
across the four families. Of these, **11 have local raw evidence**
and are usable for the canonical multi-axis battery; the rest
require a manual fetch step or remain access-gated.

**Cycle 121-127 derived-sidecar update** (applies to all 6 labelled
scenes — Indian Pines, Salinas, Salinas-A, Pavia U, KSC, Botswana):
each scene now also ships per-pixel `theta_grid.bin` (float32 H×W×K,
~1-18 MB) and `dominant_topic_map.bin` (uint8 H×W) under
`data/derived/topic_to_data/`, plus a `band_masks/<scene>/<mask>/`
directory per (scene, mask) tuple (4 masks × 6 scenes = 23 OK
directories, Pavia U `swir` auto-skipped because the scene is
VNIR-only at 430-860 nm). These are mechanical derivatives of the
canonical LDA fit; they are listed in the project manifest as
artifacts but do not undergo a separate publication gate. Total
derived footprint grew from ~250 MB to ~421 MB across cycles 121-127.

The six **labelled scenes** that drive every B-axis result are:

| Scene | Sensor | Bands B | Spatial | Classes | D (canonical) | K (canonical) | Source |
|---|---|---|---|---|---|---|---|
| Indian Pines (corrected) | AVIRIS | 200 | 145 × 145 | 16 | 2812 | 12 | UPV/EHU public mirror |
| Salinas (corrected) | AVIRIS | 204 | 512 × 217 | 16 | 3520 | 12 | UPV/EHU public mirror |
| Salinas-A (corrected) | AVIRIS | 204 | 86 × 83 | 6 | 1320 | 6 | UPV/EHU public mirror |
| Pavia University | ROSIS | 103 | 610 × 340 | 9 | 1980 | 9 | UPV/EHU public mirror |
| Kennedy Space Center | AVIRIS | 176 | 512 × 614 | 13 | 2686 | 12 | UPV/EHU public mirror |
| Botswana | Hyperion | 145 | 1476 × 256 | 14 | 2775 | 12 | UPV/EHU public mirror |

The **HIDSAG subsets** (Family D) cover five mineral subsets:
GEOMET, MINERAL1, MINERAL2, GEOCHEM, PORPHYRY. Each subset has
geochemistry covariates (Cu, Mb, Au, S, Al wt%; Bt, Qz, Mb percent
mineral fractions) that drive the HIDSAG regression panel and the
Bayesian regression posterior. The canonical HIDSAG references are
Ehrenfeld et al. (2023), *Scientific Data* 10:164,
doi:[10.1038/s41597-023-02061-x](https://doi.org/10.1038/s41597-023-02061-x)
for the descriptor paper; Ehrenfeld (2023), figshare collection
doi:[10.6084/m9.figshare.c.5983921.v1](https://doi.org/10.6084/m9.figshare.c.5983921.v1)
for the data release; and the reference implementation
[github.com/alges/hidsag](https://github.com/alges/hidsag). Felipe
Santibáñez-Leal is a co-author of the descriptor paper.

The **Cuprite reflectance scene** (UPV/EHU mirror of the AVIRIS
Cuprite f970619 file) is registered as `cuprite-upv-reflectance`
since cycle 10 (PR #78).

## 10. Gated / Manual Datasets

Eight datasets remain access-gated and need a manual login or
license signup before the fetcher will succeed:

| Dataset | Access mechanism |
|---|---|
| `bigearthnet-v2` | Zenodo / TU Berlin signup |
| `hyspecnet-11k` | Zenodo / TU Berlin signup |
| `houston-2013` | IEEE GRSS contest registration |
| `hyrank-cross-scene` | IEEE GRSS contest registration |
| `whu-hi-uav` | direct request to the WHU laboratory |
| `landsat-c2-l2` | USGS EarthExplorer login |
| `cave-multispectral` | Columbia signup |
| `ecostress` | NASA Earthdata login |

These are tracked as "blocked — manual" in the
`_CAOS_MANAGE/wip/caos-lda-hsi/pending.md` blocker list. Adding
any one of them is a matter of completing the registration and
setting the corresponding env var (`CAOS_<DATASET>_TOKEN`) before
running `data-pipeline/fetch_*.py`.

## 11. Where To Look Next

- For HIDSAG-specific details, see
  [HIDSAG Family D Workflows](HIDSAG-Family-D-Workflows).
- For how datasets are turned into corpora, see
  [Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification).
- For the validation framework that gates each dataset's claims, see
  [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks).
- For the actual local commands to fetch and rebuild datasets, see
  [Local Reproduction Guide](Local-Reproduction-Guide).
