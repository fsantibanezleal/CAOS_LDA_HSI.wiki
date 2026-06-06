# HIDSAG Family D Workflows

HIDSAG is the public hyperspectral image database released by the same
team behind this repository. It is the **only Family D dataset** in the
project today that ships with measured per-sample response variables
under a CC-BY 4.0 license.

This page documents how HIDSAG enters the project, what subsets are
used, what response variables are exposed, and what the supervised
benchmarks already show.

## 1. Citation

> Ehrenfeld, A., Egaña, Á., Santibáñez-Leal, F. A., Garrido, F.,
> Navarro, F. (2023). *HIDSAG: Hyperspectral Image Database for
> Supervised Analysis in Geometallurgy*. **Scientific Data** 10, 164.
> [doi:10.1038/s41597-023-02061-x](https://doi.org/10.1038/s41597-023-02061-x).

The corresponding ORCID is
[0000-0002-0150-3246](https://orcid.org/0000-0002-0150-3246). The
database is hosted on Figshare under a CC-BY 4.0 license. The full
publication-quality description of the experimental design,
acquisition pipeline, and intended uses is in the *Scientific Data*
paper.

## 2. Database Layout

HIDSAG provides hyperspectral cubes of mineral samples, captured under
laboratory conditions, paired with per-sample laboratory
characterisations. The public release is organised in **subsets**
named by the experimental campaign that produced them.

The five subsets currently used by this repository are:

| Subset | Focus | Local pipeline status |
|---|---|---|
| `GEOMET` | Geometallurgical reference samples with bond-work-index style measurements | curated subset + region documents + preprocessing sensitivity |
| `MINERAL1` | Controlled mineral mixtures, batch 1 | curated subset + region documents + preprocessing sensitivity + group-aware splits |
| `MINERAL2` | Controlled mineral mixtures, batch 2 | curated subset + region documents + preprocessing sensitivity |
| `GEOCHEM` | Geochemistry-paired samples (XRF / XRD) | curated subset + region documents + preprocessing sensitivity |
| `PORPHYRY` | Porphyry-deposit samples with grade and mineralogy | curated subset + region documents + preprocessing sensitivity + group-aware splits |

Each subset ships hyperspectral cubes captured in up to **three
acquisition modes**:

| Acquisition mode | Wavelength range | Typical band count | Sensor characteristic |
|---|---|---|---|
| `SWIR_low` | ~1000–2500 nm | ~270 | low-resolution SWIR camera |
| `VNIR_low` | ~400–1000 nm | ~150 | low-resolution VNIR camera |
| `VNIR_high` | ~400–1000 nm | ~700–1000 | high-resolution VNIR camera |

The exact band count differs per subset and per cube. The repo records
the per-cube wavelength array as part of the curated subset payload.

## 3. Local Acquisition Pipeline

The local pipeline is gated by an explicit opt-in environment variable
to avoid downloading multi-gigabyte ZIP archives by accident:

```
CAOS_HIDSAG_DOWNLOAD_IDS=GEOMET,MINERAL1,MINERAL2,GEOCHEM,PORPHYRY
```

The end-to-end pipeline is:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 200" role="img" aria-label="HIDSAG local pipeline">
  <style>
    .box { fill: rgba(180,196,224,0.15); stroke: currentColor; stroke-width: 1.3; }
    .ttl { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 11px; font-weight: 600; fill: currentColor; }
    .txt { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 10px; fill: currentColor; }
    .ar { fill: none; stroke: currentColor; stroke-width: 1.3; marker-end: url(#arr5); }
  </style>
  <defs>
    <marker id="arr5" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="currentColor"/>
    </marker>
  </defs>
  <rect class="box" x="10"  y="60" width="120" height="60" rx="6"/>
  <text class="ttl" x="70"  y="88" text-anchor="middle">fetch_hidsag.py</text>
  <text class="txt" x="70"  y="104" text-anchor="middle">Figshare metadata + ZIPs</text>
  <rect class="box" x="160" y="20" width="140" height="50" rx="6"/>
  <text class="ttl" x="230" y="42" text-anchor="middle">inspect_hidsag_zip.py</text>
  <text class="txt" x="230" y="58" text-anchor="middle">subset inventory</text>
  <rect class="box" x="160" y="80" width="140" height="50" rx="6"/>
  <text class="ttl" x="230" y="102" text-anchor="middle">build_hidsag_</text>
  <text class="txt" x="230" y="118" text-anchor="middle">curated_subset.py</text>
  <rect class="box" x="160" y="140" width="140" height="50" rx="6"/>
  <text class="ttl" x="230" y="162" text-anchor="middle">build_hidsag_</text>
  <text class="txt" x="230" y="178" text-anchor="middle">band_quality.py</text>
  <rect class="box" x="330" y="80" width="170" height="50" rx="6"/>
  <text class="ttl" x="415" y="102" text-anchor="middle">build_hidsag_</text>
  <text class="txt" x="415" y="118" text-anchor="middle">region_documents.py</text>
  <rect class="box" x="530" y="80" width="220" height="50" rx="6"/>
  <text class="ttl" x="640" y="102" text-anchor="middle">run_hidsag_preprocessing_</text>
  <text class="txt" x="640" y="118" text-anchor="middle">sensitivity.py</text>
  <line class="ar" x1="130" y1="80"  x2="156" y2="45"/>
  <line class="ar" x1="130" y1="95"  x2="156" y2="105"/>
  <line class="ar" x1="130" y1="110" x2="156" y2="165"/>
  <line class="ar" x1="300" y1="105" x2="326" y2="105"/>
  <line class="ar" x1="500" y1="105" x2="526" y2="105"/>
</svg>
```

Each script writes a typed payload under `data/derived/core/`:

| Script | Output payload | Content |
|---|---|---|
| `inspect_hidsag_zip.py` | `hidsag_subset_inventory.json` | per-cube spatial shape, band count, min / max / mean reflectance, file sizes, modality tags |
| `build_hidsag_curated_subset.py` | `hidsag_curated_subset.json` | per-cube mean and std spectra plus wavelength metadata for each subset and acquisition mode |
| `build_hidsag_band_quality.py` | `hidsag_band_quality.json` | heuristic bad-band summary per cube (edge trim, MAD-based spike detection) |
| `build_hidsag_region_documents.py` | `hidsag_region_documents.json` + `.npz` | patch-level region documents (3×3 grid by default) for hierarchical validation |
| `run_hidsag_preprocessing_sensitivity.py` | `hidsag_preprocessing_sensitivity.json` | LDA topic-stability plus supervised metric variation across six preprocessing policies |

## 4. Curated Subset Payload Structure

The curated subset payload is the canonical compact entry-point to
HIDSAG for the public app. Its top-level structure is:

```
hidsag_curated_subset.json
├── subsets[]
│   ├── id                         "HIDSAG_GEOMET", …
│   ├── modality                   "SWIR_low" / "VNIR_low" / "VNIR_high"
│   ├── wavelengths_nm[]           per-band centres
│   ├── cubes[]
│   │   ├── id                     per-cube identifier
│   │   ├── sample_metadata        per-cube response variables
│   │   ├── mean_spectrum[]        spectral mean across spatial pixels
│   │   ├── std_spectrum[]         spectral standard deviation
│   │   └── bad_band_mask[]        booleans, length = wavelengths_nm
│   └── summary_statistics         per-subset aggregates
└── manifest                       provenance, license, source DOI
```

This payload is small enough to ship over the public API and large
enough to drive the **Family D evidence panel** in the public web app.

## 5. Region Documents

`hidsag_region_documents.json` (and the companion `.npz` for compact
binary storage) decomposes each cube into a regular grid of patches
(default 3×3). Each region carries:

- spatial bounding box inside the cube
- aggregated spectrum (mean + std)
- per-band quality flags
- recipe-V7 token preview (band-frequency, magnitude-bin, joint)
- inheritance of the cube's measured response variable

This is the document layout for the **hierarchical** supervised
benchmarks: each cube is a sample, each region is a sub-document.

## 6. Bad-Band Quality

`hidsag_band_quality.json` records, per cube and per acquisition mode:

- the edge bands trimmed (low-end VNIR / high-end SWIR)
- the spike-detected bands (median absolute deviation > threshold)
- the resulting bad-band mask

The current implementation is **heuristic**, not source-aware. The
explicit next step in the pending list of the `_CAOS_MANAGE/wip` plan
is to replace this heuristic with a per-acquisition-mode mask derived
from sensor calibration data.

## 7. Preprocessing Sensitivity

`hidsag_preprocessing_sensitivity.json` evaluates six preprocessing
policies on each subset:

| Policy code | Preprocessing | Bad-band mask |
|---|---|---|
| `raw_no_mask` | reflectance, no smoothing | none |
| `raw_heuristic_mask` | reflectance, no smoothing | heuristic |
| `sg_no_mask` | Savitzky–Golay smoothing | none |
| `sg_heuristic_mask` | Savitzky–Golay smoothing | heuristic |
| `snv_no_mask` | Standard Normal Variate | none |
| `snv_heuristic_mask` | SNV | heuristic |

For each policy the benchmark records:

- LDA fit metrics (perplexity, coherence, dominant-topic stability)
- supervised metrics for the per-subset response variable (Logistic /
  Ridge / PLS as appropriate)
- group-aware split metrics where the subset has natural groups
  (`MINERAL1`, `PORPHYRY`)

The first-pass results show that **preprocessing policy can dominate
selected measured-target tasks**, especially on `MINERAL2`, `GEOCHEM`,
and `PORPHYRY`. This is one of the strongest reasons the public app
shows preprocessing sensitivity as a first-class validation block, not
a hidden parameter.

## 8. Supervised Benchmarks

`run_local_core_benchmarks.py` produces the Family D supervised
benchmarks block of `local_core_benchmarks.json`. The current methods
covered for HIDSAG are:

- raw-spectrum logistic regression / ridge regression
- PCA-features logistic regression / ridge
- topic-mixture features (pixel / cube / region documents) logistic regression / ridge
- **topic-routed regression — soft θ-gated per-topic Ridge ensemble** (the
  central contribution: per-topic Ridge fit with `sample_weight = θ_k`,
  prediction `Σ_k θ_k · f_k(x)`, gated by the region-document representation;
  the older per-dominant-topic *hard* route is retained only as an ablation)
- PLS regression on raw spectra (classical mineralogy baseline)

Regression R² is only estimable on subsets with n ≥ 50 (GEOMET 146,
MINERAL1 99); the n = 20–28 subsets are excluded as statistically
unstable. On GEOMET the soft θ-gated ensemble is the best method
(R² 0.307 > raw 0.258 > PLS 0.227).

Group-aware splits are active for `MINERAL1` and `PORPHYRY`. They
already invalidated several earlier optimistic readings: when sample
groups are respected, several "wins" of topic-routed models against
PCA disappear or shrink. This is a feature, not a bug; it is the kind
of split discipline the validation framework is designed to enforce.

## 9. What HIDSAG Will Show In The Public App

The current plan for the **HIDSAG Family D card** in the public app:

- Evidence view: cube preview (false-colour), wavelength array,
  sample metadata, response-variable distribution, bad-band overlay.
- Corpus view: V1 / V3 / V7 region documents preview, vocabulary size,
  document length distribution.
- Topic view: topic-word distributions, topic mixture per cube and per
  region, sample-level mixture vs measured target.
- Comparison view: KMeans / GMM clusters in topic-mixture space,
  raw-spectrum vs topic-mixture supervised metrics.
- Inference view: target selector (which response variable), split
  selector (random / group-aware), baseline metrics, topic-mixture
  metrics, topic-routed metrics, failure cases.
- Validation view: preprocessing sensitivity, topic stability,
  bad-band sensitivity, summary caveats.

Until the public app reaches this layout, only the **first three
panels** are actively shown, and only with explicit caveats about
group-aware split discipline.

## 10. Open Tasks

- replace heuristic bad-band masks with source-aware masks per
  acquisition mode
- ~~port the cycle 126 band-mask sweep to HIDSAG~~ — **shipped in
  cycle 138**: `build_band_masked_topic_models_hidsag.py` is the
  HIDSAG companion builder. 5 subsets × 4 masks = 20 LDA refits,
  served at `/api/band-masks-hidsag` and
  `/api/band-masks-hidsag/{subset_code}/{mask_id}`. Adapted to the
  HIDSAG schema: no spatial grid (D × K theta matrix per subset
  instead of H × W × K sidecar), no per-pixel label
  (`top_50_fisher` mask replaced with `top_50_between_cov_variance`
  using sample-level covariate tags). UI surface lives in the
  `bandmask` Workspace tab — the same tab id automatically resolves
  to `HidsagBandMaskTab.tsx` when the current subset is HIDSAG.
- strengthen group-aware splits across all five subsets
- add absorption-feature (V5) and slope (V6) tokenisation pipelines
  for the SWIR cubes
- expose hierarchical supervised models (V8) as a research-only block
  in the public app
- explore PM-LDA (Zou & Zare 2017) on HIDSAG VNIR_high cubes as a
  representation-learning baseline

## 10.5 Band-Mask Sweep Surface (cycle 138)

The cycle 138 builder
[`build_band_masked_topic_models_hidsag.py`](https://github.com/fsantibanezleal/caos_lda_hsi/blob/main/data-pipeline/build_band_masked_topic_models_hidsag.py)
sweeps four band-restriction policies across all five HIDSAG
subsets:

| Subset | K | n_docs (band-mask) | swir/no_water bands | top-50 between-cov bands |
|---|---|---|---|---|
| GEOMET | 6 | 146 | 250 / 222 | 268 (single covariate, fallback) |
| MINERAL1 | 6 | 99 | 250 / 222 | 50 |
| MINERAL2 | 4 | 20 | 250 / 222 | 268 (single covariate, fallback) |
| GEOCHEM | 5 | 106 | 250 / 222 | 50 |
| PORPHYRY | 6 | 56 | 250 / 222 | 50 |

> **Document-granularity note.** The `n_docs` column above is the
> **band-mask** builder's document count — one document per
> (sample, crop ROI) tuple, matching the `sample_count` and
> `crop_count` fields of `hidsag_subset_inventory.json`. The
> **canonical** (non-masked) HIDSAG fit in `topic_variants/` uses a
> finer granularity — one document per (sample, crop, cube) tuple,
> which on the same five subsets yields 318 / 297 / 60 / 318 / 168
> documents respectively (GEOCHEM / MINERAL1 / MINERAL2 / GEOMET-then-
> 168-PORPHYRY ordering from the inventory's `cube_file_count`).
> The band-mask builder works at the coarser (sample, crop) level
> because the per-mask LDA refit shares the same masked
> document-term matrix across all cubes of a single ROI; the
> canonical fit can afford the finer per-cube granularity because
> there is only one canonical refit per subset. The journal paper
> Suppl E reports the canonical (cube-count) granularity; the wiki
> band-mask sweep above reports the band-mask (sample/crop) one.

The `top_50_fisher` mask in the labelled-scene sweep is replaced
here by `top_50_between_cov_variance` — HIDSAG has no per-pixel
ground-truth label, so we rank bands by the fraction of total
variance attributable to differences between covariate groups:

```
ratio[b] = between_cov_variance[b] / total_variance[b]
keep[b]  = b ∈ argtop_50(ratio)
```

When a subset has only one unique covariate (GEOMET, MINERAL2 in the
current curation), the mask falls back to "keep all bands" because
between-covariate variance is undefined; this is documented in the
generated summary as a `mask_description` caveat.

Endpoints:

```
GET /api/band-masks-hidsag                              # 20-entry index
GET /api/band-masks-hidsag/{subset_code}/{mask_id}      # per-tuple
```

Per-tuple summary payload differs from the labelled-scene contract:

- `theta_per_doc` (D × K, embedded in JSON) replaces the
  `theta_grid.bin` sidecar (no spatial grid on HIDSAG).
- `p_covariate_given_topic_dominant` (per-topic list of
  `{covariate, count, p}`) replaces `p_label_given_topic_dominant`.
- Doc-level metadata: `doc_names`, `sample_names`, `covariates`
  arrays parallel to the rows of `theta_per_doc`.

Frontend surface: Workspace `bandmask` tab. When the user is on a
HIDSAG subset, the tab automatically renders
`HidsagBandMaskTab.tsx` instead of the labelled-scene
`BandMaskTab.tsx`, with an additional per-doc θ stack visualisation
(D vertical stripes ordered by argmax θ).

## 11. Why HIDSAG Is Central To The Project

The original A39 paper validated the topic-routed inference scheme on
private mineral data (DB1, DB2). HIDSAG is the public, redistributable
counterpart that allows third parties to reproduce the same kind of
experiment under real laboratory measurements, with full transparency
of acquisition mode, sample provenance and license terms.

Without HIDSAG, the project's strongest experimental claim — *spectral
variability inside a sample carries supervised signal that beats global
baselines* — would remain a closed-data result. With HIDSAG, the claim
becomes reproducible by anyone with a Python environment and the
public CAOS_LDA_HSI repository.
