# Corpus Construction and Spectral Wordification

This page is the formal specification of how spectra become documents.
It is the **scientific contract** between the data pipeline, the LDA
model and the public web app: every chart in the public surface should
trace back to a recipe documented here.

It complements [Mathematical Background](Mathematical-Background)
(which covers the LDA model and inference) and
[Scientific Thesis and Method](Scientific-Thesis-and-Method) (which
covers the project-level hypothesis).

## 1. Why This Layer Is The Bottleneck

LDA only sees integer tokens drawn from a finite vocabulary `V`. The
choice of how spectra become integers controls everything downstream:

- if the alphabet erases wavelength identity, topics cannot align with
  spectral libraries
- if the alphabet erases shape information, topics cannot represent
  absorption regimes
- if documents are too short, LDA cannot estimate sparse `θ_d`
  reliably
- if documents are too long, the model averages over heterogeneous
  regions and loses structure
- if document boundaries are not reproducible, topic identity drifts
  across runs

The repo therefore treats wordification as a **first-class workflow
step**, with explicit declarations of alphabet, word, document,
normalisation and quantisation, exposed before any topic chart appears
in the public app.

## 2. Building Blocks

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 220" role="img" aria-label="Spectrum to corpus pipeline">
  <style>
    .box { fill: rgba(180,196,224,0.15); stroke: currentColor; stroke-width: 1.3; }
    .ttl { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 12px; font-weight: 600; fill: currentColor; }
    .txt { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 11px; fill: currentColor; }
    .arrow { fill: none; stroke: currentColor; stroke-width: 1.3; marker-end: url(#arr3); }
  </style>
  <defs>
    <marker id="arr3" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="currentColor"/>
    </marker>
  </defs>
  <rect class="box" x="20"  y="60" width="120" height="80" rx="6"/>
  <text class="ttl" x="80"  y="90" text-anchor="middle">Raw spectra</text>
  <text class="txt" x="80"  y="108" text-anchor="middle">[P × L] reflectance</text>
  <text class="txt" x="80"  y="124" text-anchor="middle">float, possibly raw</text>
  <rect class="box" x="170" y="60" width="120" height="80" rx="6"/>
  <text class="ttl" x="230" y="90" text-anchor="middle">Normalisation</text>
  <text class="txt" x="230" y="108" text-anchor="middle">per-spectrum,</text>
  <text class="txt" x="230" y="124" text-anchor="middle">per-band, calibrated</text>
  <rect class="box" x="320" y="60" width="120" height="80" rx="6"/>
  <text class="ttl" x="380" y="90" text-anchor="middle">Quantisation</text>
  <text class="txt" x="380" y="108" text-anchor="middle">uniform, quantile,</text>
  <text class="txt" x="380" y="124" text-anchor="middle">physical bins (Q levels)</text>
  <rect class="box" x="470" y="60" width="120" height="80" rx="6"/>
  <text class="ttl" x="530" y="90" text-anchor="middle">Wordification</text>
  <text class="txt" x="530" y="108" text-anchor="middle">V1, V2, V3,</text>
  <text class="txt" x="530" y="124" text-anchor="middle">absorption, shape, joint</text>
  <rect class="box" x="620" y="60" width="120" height="80" rx="6"/>
  <text class="ttl" x="680" y="90" text-anchor="middle">Documents</text>
  <text class="txt" x="680" y="108" text-anchor="middle">grouped by pixel,</text>
  <text class="txt" x="680" y="124" text-anchor="middle">patch, region, sample</text>
  <line class="arrow" x1="142" y1="100" x2="166" y2="100"/>
  <line class="arrow" x1="292" y1="100" x2="316" y2="100"/>
  <line class="arrow" x1="442" y1="100" x2="466" y2="100"/>
  <line class="arrow" x1="592" y1="100" x2="616" y2="100"/>
</svg>
```

Each block is a configurable, declarative step with its own metadata:

- **Normalisation** declares whether amplitude is preserved, removed or
  remapped (see section 3).
- **Quantisation** declares the level count `Q` and the binning scheme
  (uniform, quantile, physically anchored).
- **Wordification** declares the alphabet and the recipe (V1, V2, V3,
  absorption, shape, joint).
- **Document grouping** declares the boundary policy: pixel, patch,
  ROI, class region, SLIC, sample, hierarchical.

Every corpus the repo produces records all four declarations in
`data/derived/corpus/corpus_previews.json` and in the
`data/manifests/corpus_recipes.json` registry.

## 3. Normalisation Choices

Normalisation defines what counts as comparable amplitude.

### 3.1 Per-Spectrum Scaling

Each spectrum is scaled to `[0, 1]` independently. This emphasises
*shape* and removes absolute albedo differences.

```
x'_p = (x_p - min(x_p)) / (max(x_p) - min(x_p))
```

Use when: illumination varies strongly, absolute calibration is weak,
the goal is shape comparison.

Risk: erases meaningful brightness differences between materials. A
bright bare soil and a dark vegetation patch can become indistinguishable.

### 3.2 Per-Band Scaling (Per-Scene)

Each band is scaled across all spectra of a scene. Bands become
comparable as features but noisy bands can dominate.

```
x'_p[l] = (x_p[l] - min_q x_q[l]) / (max_q x_q[l] - min_q x_q[l])
```

Use when: scene calibration is stable, documents are long, the goal is
intra-scene classification.

Risk: scene-specific scaling poisons cross-scene transfer.

### 3.3 Reflectance-Preserving Scaling (Global)

The data is kept in physical reflectance units, possibly with a
documented bad-band mask but no scaling.

Use when: calibrated reflectance is available, spectral-library
alignment is planned, mineral / clay interpretation matters.

Risk: requires careful handling of outliers, sensor saturation, and
cross-sensor differences. Breaks if any cube ships in raw radiance
units instead of reflectance.

## 4. Quantisation Choices

Quantisation maps continuous reflectance to a finite alphabet of size
`Q`.

### 4.1 Uniform Bins

The reflectance range is divided into `Q` equal-width bins:

```
i(x) = floor( Q · (x - x_min) / (x_max - x_min) )
clip i(x) to [0, Q-1]
```

Simple, reproducible, scene-independent if `(x_min, x_max)` come from a
fixed dictionary (e.g. `[0, 1]` for reflectance).

Weakness: poor vocabulary use when the reflectance distribution is
skewed. Mineral SWIR distributions are usually skewed toward low
reflectance; uniform `Q = 64` would put most mass on bins 0–10.

### 4.2 Quantile Bins

Bins contain equal frequency of training reflectance values:

```
i(x) = number of training reflectance percentile points ≤ x · Q / 100
```

Strength: balanced word counts for LDA's Dirichlet–multinomial
likelihood, even for skewed reflectance.

Weakness: bin meaning becomes scene-dependent — quantile 0.3 of Cuprite
is a different reflectance level from quantile 0.3 of Indian Pines.
This breaks cross-scene transfer.

### 4.3 Physically Anchored Bins

Bins correspond to expert-chosen reflectance thresholds for the domain
of interest. Examples: VNIR oxide absorption depth ≥ 0.05, SWIR clay
depth bins, NDVI strata.

Strength: interpretable and stable across scenes once the thresholds
are documented.

Weakness: requires calibrated data, a domain decision per family, and
external validation that the thresholds make scientific sense.

## 5. The Three A39 Recipes

The 2022 A39 paper proposes three recipes that translate a hyperspectral
group of `P` spectra and `L` bands quantised to `Q` levels into LDA-ready
documents. They are the historical baseline of the project.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 320" role="img" aria-label="The three A39 corpus recipes">
  <style>
    .box  { fill: rgba(180,196,224,0.10); stroke: currentColor; stroke-width: 1.2; }
    .head { fill: rgba(180,196,224,0.30); stroke: currentColor; stroke-width: 1.2; }
    .ttl  { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 13px; font-weight: 600; fill: currentColor; }
    .txt  { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 11px; fill: currentColor; }
    .sym  { font-family: ui-serif, Georgia, serif; font-style: italic; font-size: 12px; fill: currentColor; }
    .grid { stroke: currentColor; stroke-width: 0.4; opacity: 0.4; }
  </style>

  <!-- V1 -->
  <g transform="translate(10,10)">
    <rect class="head" x="0" y="0" width="240" height="22"/>
    <text class="ttl" x="120" y="16" text-anchor="middle">Recipe V1 — wavelength-as-word</text>
    <rect class="box" x="0" y="22" width="240" height="280"/>
    <text class="txt" x="10" y="42">word: w ∈ {1, …, L}</text>
    <text class="txt" x="10" y="56">document size: L</text>
    <text class="txt" x="10" y="70">value at w_l: ΣI_p(w_l) over P</text>
    <text class="txt" x="10" y="84">vocabulary: L</text>
    <text class="txt" x="10" y="98">preserves wavelength: yes</text>
    <text class="txt" x="10" y="112">preserves shape: aggregated</text>
    <g transform="translate(20,140)">
      <rect class="grid" x="0" y="0" width="200" height="80" fill="none"/>
      <line class="grid" x1="0"   y1="80" x2="0"   y2="0"/>
      <line class="grid" x1="200" y1="80" x2="200" y2="80"/>
      <text class="sym" x="-2" y="92" text-anchor="end">0</text>
      <text class="sym" x="220" y="84" text-anchor="middle">L</text>
      <rect x="6"   y="60" width="6" height="20" fill="currentColor" opacity="0.7"/>
      <rect x="20"  y="40" width="6" height="40" fill="currentColor" opacity="0.7"/>
      <rect x="34"  y="48" width="6" height="32" fill="currentColor" opacity="0.7"/>
      <rect x="48"  y="20" width="6" height="60" fill="currentColor" opacity="0.7"/>
      <rect x="62"  y="34" width="6" height="46" fill="currentColor" opacity="0.7"/>
      <rect x="76"  y="56" width="6" height="24" fill="currentColor" opacity="0.7"/>
      <rect x="92"  y="68" width="6" height="12" fill="currentColor" opacity="0.7"/>
      <rect x="110" y="44" width="6" height="36" fill="currentColor" opacity="0.7"/>
      <rect x="128" y="28" width="6" height="52" fill="currentColor" opacity="0.7"/>
      <rect x="146" y="52" width="6" height="28" fill="currentColor" opacity="0.7"/>
      <rect x="166" y="64" width="6" height="16" fill="currentColor" opacity="0.7"/>
      <rect x="184" y="46" width="6" height="34" fill="currentColor" opacity="0.7"/>
      <text class="txt" x="100" y="106" text-anchor="middle">d : [ ΣI(w₁), …, ΣI(w_L) ]</text>
    </g>
  </g>

  <!-- V2 -->
  <g transform="translate(260,10)">
    <rect class="head" x="0" y="0" width="240" height="22"/>
    <text class="ttl" x="120" y="16" text-anchor="middle">Recipe V2 — intensity-as-word</text>
    <rect class="box" x="0" y="22" width="240" height="280"/>
    <text class="txt" x="10" y="42">word: i ∈ {0, …, Q-1}</text>
    <text class="txt" x="10" y="56">document size: Q</text>
    <text class="txt" x="10" y="70">value at i_q: ΣW(q) across P×L</text>
    <text class="txt" x="10" y="84">vocabulary: Q</text>
    <text class="txt" x="10" y="98">preserves wavelength: no</text>
    <text class="txt" x="10" y="112">preserves shape: histogram only</text>
    <g transform="translate(20,140)">
      <rect class="grid" x="0" y="0" width="200" height="80" fill="none"/>
      <line class="grid" x1="0"   y1="80" x2="0"   y2="0"/>
      <line class="grid" x1="200" y1="80" x2="200" y2="80"/>
      <text class="sym" x="-2" y="92" text-anchor="end">0</text>
      <text class="sym" x="220" y="84" text-anchor="middle">Q</text>
      <rect x="6"   y="76" width="14" height="4"  fill="currentColor" opacity="0.7"/>
      <rect x="22"  y="64" width="14" height="16" fill="currentColor" opacity="0.7"/>
      <rect x="38"  y="46" width="14" height="34" fill="currentColor" opacity="0.7"/>
      <rect x="54"  y="22" width="14" height="58" fill="currentColor" opacity="0.7"/>
      <rect x="70"  y="6"  width="14" height="74" fill="currentColor" opacity="0.7"/>
      <rect x="86"  y="14" width="14" height="66" fill="currentColor" opacity="0.7"/>
      <rect x="102" y="32" width="14" height="48" fill="currentColor" opacity="0.7"/>
      <rect x="118" y="50" width="14" height="30" fill="currentColor" opacity="0.7"/>
      <rect x="134" y="62" width="14" height="18" fill="currentColor" opacity="0.7"/>
      <rect x="150" y="70" width="14" height="10" fill="currentColor" opacity="0.7"/>
      <rect x="166" y="74" width="14" height="6"  fill="currentColor" opacity="0.7"/>
      <rect x="182" y="78" width="14" height="2"  fill="currentColor" opacity="0.7"/>
      <text class="txt" x="100" y="106" text-anchor="middle">d : [ ΣW(i₁), …, ΣW(i_Q) ]</text>
    </g>
  </g>

  <!-- V3 -->
  <g transform="translate(510,10)">
    <rect class="head" x="0" y="0" width="240" height="22"/>
    <text class="ttl" x="120" y="16" text-anchor="middle">Recipe V3 — joint (band, bin)</text>
    <rect class="box" x="0" y="22" width="240" height="280"/>
    <text class="txt" x="10" y="42">word: (band b, bin q)</text>
    <text class="txt" x="10" y="56">document size: B (one token / band)</text>
    <text class="txt" x="10" y="70">binds band identity to intensity</text>
    <text class="txt" x="10" y="84">vocabulary: B · Q</text>
    <text class="txt" x="10" y="98">preserves band: yes</text>
    <text class="txt" x="10" y="112">preserves intensity: quantised</text>
    <g transform="translate(20,140)">
      <!-- band × bin grid: exactly one highlighted (band, bin) cell per band column -->
      <text class="sym" x="-4" y="12" text-anchor="end">bins</text>
      <line class="grid" x1="0" y1="0"  x2="200" y2="0"/>
      <line class="grid" x1="0" y1="16" x2="200" y2="16"/>
      <line class="grid" x1="0" y1="32" x2="200" y2="32"/>
      <line class="grid" x1="0" y1="48" x2="200" y2="48"/>
      <line class="grid" x1="0" y1="64" x2="200" y2="64"/>
      <line class="grid" x1="0" y1="80" x2="200" y2="80"/>
      <line class="grid" x1="0"   y1="0" x2="0"   y2="80"/>
      <line class="grid" x1="33"  y1="0" x2="33"  y2="80"/>
      <line class="grid" x1="67"  y1="0" x2="67"  y2="80"/>
      <line class="grid" x1="100" y1="0" x2="100" y2="80"/>
      <line class="grid" x1="133" y1="0" x2="133" y2="80"/>
      <line class="grid" x1="167" y1="0" x2="167" y2="80"/>
      <line class="grid" x1="200" y1="0" x2="200" y2="80"/>
      <rect x="1"   y="49" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="18"  y="33" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="34"  y="65" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="51"  y="17" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="67"  y="33" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="84"  y="1"  width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="101" y="49" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="117" y="65" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="134" y="33" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="151" y="17" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="167" y="49" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <rect x="184" y="33" width="15" height="14" fill="currentColor" opacity="0.7"/>
      <text class="sym" x="100" y="96" text-anchor="middle">bands →</text>
      <text class="txt" x="100" y="110" text-anchor="middle">d : { (b, bin_d(b)) : b = 0…B-1 }</text>
    </g>
  </g>
</svg>
```

### 5.1 Recipe V1 — Band-Frequency (Wavelength-As-Word, Sum Of Quantised Intensities)

**Alias note.** This recipe is referred to in code, builder
docstrings (`data-pipeline/build_wordifications.py`), the
methodology page (`MethodologyRepresentations`), the recipe
schematic captions (`frontend/src/components/methodology/RecipeSchematics.tsx`)
and the i18n strings (`frontend/src/i18n/locales/en/pages.json`)
as **band-frequency** — short for "band as word, frequency =
intensity sum". The longer name **Wavelength-As-Word** is the
paper-aligned form used in this wiki and in the A39 reference.
Both names refer to the same recipe; treat them as synonyms.


```
word(w_l) = wavelength index l ∈ {1, …, L}
document d = [ ΣI(w_1), ΣI(w_2), …, ΣI(w_L) ]
where ΣI(w_l) = Σ_{p=1}^P I_p(w_l)
```

Each band of the document carries a count proportional to the *summed
quantised intensity* across the `P` spectra at that band.

**Vocabulary size:** `L` — typically 100–250 in current public scenes,
up to ~1077 in the original A39 VNIR+SWIR camera.

**Document length:** `Σ_l ΣI(w_l)`, which is `P · L · ⟨q⟩` for an
average quantised value `⟨q⟩`.

**Strengths:**

- preserves wavelength identity completely
- topics are interpretable as "which wavelengths dominate this regime"
- robust to outlier individual spectra (counts are aggregated)

**Risks:**

- collapses the within-document variability of individual spectra
  (which is exactly the variability the project hypothesises to be
  informative)
- high-albedo bands dominate counts unless preprocessing controls them
- noisy bands (water vapour absorption) inflate counts unless masked

**A39 paper result on DB1:** best recipe by MAE for RECCU, RECMO and
WI; tied with V3 elsewhere.

### 5.2 Recipe V2 — Intensity-As-Word, Bands Counted Per Bin

```
word(i_q) = quantised intensity level q ∈ {0, …, Q-1}
document d = [ ΣW(i_0), ΣW(i_1), …, ΣW(i_{Q-1}) ]
where ΣW(i_q) = | { (p, l) : I_p(w_l) = q } |
```

The document is the histogram of how many `(spectrum, band)` cells in
the group fall into each quantisation bin.

**Vocabulary size:** `Q` — typically 32–256.

**Document length:** `P · L`.

**Strengths:**

- compact vocabulary regardless of band count
- robust to band-permutation noise
- captures pure reflectance-distribution structure

**Risks:**

- *destroys* wavelength identity — topics cannot align with library
  references
- a sample dominated by reflectance level 0.4 looks the same regardless
  of *where* in the spectrum that level appears

**A39 paper result on DB1:** worst of the three recipes but still well
above the naive baseline; useful as a *control* recipe for sensitivity
analysis.

### 5.3 Recipe V3 — Joint (band, bin) Token, Band Identity Bound to Intensity

```
word(b, q) = (band index b, quantised intensity bin q),
             b ∈ {0, …, B-1},  q ∈ {0, …, Q-1}
document d = { (b, bin_d(b)) : b = 0 … B-1 }   — exactly one token per band
            (vocab label "b{b:03d}_q{q:02d}"; doc_term[d, b·Q+q] = 1)
```

Implemented by `wordify_v3_band_bin` in `build_wordifications.py` (the
"missing V3" from Procemin 2022). Each band emits a single joint token
that binds *where* (the band) to *what level* (its quantised bin). Unlike
V1 (band-as-word, intensity-as-count) and V2 (bin-as-word, count =
number of bands at that bin), V3's vocabulary distinguishes which band
carries a given intensity, so two documents that differ only in the
*location* of an intensity are no longer collapsed to the same bag.

**Vocabulary size:** `B · Q` (Cartesian product of bands and bins).

**Document length:** `B` (exactly one token per band → B non-zeros per row).

**Strengths:**

- the only V1–V3 recipe whose vocabulary separates "which band" from
  "what level" — strongest theoretical fit to the project hypothesis
- deterministic, fixed document length (`B`), no length variance across docs

**Risks:**

- vocabulary grows as `B · Q`, so per-token counts are sparser than V1/V2
- order-insensitive under LDA: it is the (band, bin) *join*, not any
  sequence, that carries the information

**Status:** the joint (band, bin) V3 is a post-A39 recipe (the "missing V3"
implemented after Procemin 2022); it was not part of the original A39/DB1
benchmark, so no A39 DB1 ranking is reported for it here.

### 5.4 Comparison At A Glance

| | V1 | V2 | V3 |
|---|---|---|---|
| Word | wavelength (band) | intensity bin | (band, bin) joint token |
| Vocabulary | `L` | `Q` | `B · Q` |
| Document length | `P · L · ⟨q⟩` | `P · L` | `B` (one token per band) |
| Band identity preserved | yes | no | yes |
| Intensity bound to band | no (count only) | no (aggregated) | yes |
| Robust to band-permutation noise | no | yes | no |
| Interpretable for material claims | yes | no | yes |
| A39 ranking on DB1 | best (tied) | worst | n/a (post-A39 recipe) |

## 6. Recipe Extensions V4 – V20 (Shipped)

Beyond the three A39 canonical recipes (V1–V3), the pipeline ships
sixteen additional wordification recipes (V4–V20; V16 is a
foundation-model scaffold, not built). The **corpus-served** recipes
**V4–V12** are exposed through the
`/api/wordifications/{scene}/{recipe}/{scheme}/{q}` endpoint and produce
one JSON artifact per `(scene × recipe × scheme × Q)` configuration —
across the six labelled HSI scenes that gives **12 recipes × 3 schemes ×
3 Q = 108 configurations per scene** (648 total). The remaining recipes
**V13–V20** are documented below but live in the F-axis *sweep* layer
(`data/derived/v_sweep/`), not the corpus-construction layer.

### 6.1 Recipe V4 — Derivative Bin

The first derivative of each spectrum is computed band-to-band and
the resulting series is quantised. Each token is `(band, derivative_bin)`.

```
d_l = I(w_{l+1}) − I(w_l)
token = ( band l, q( d_l ) )
```

Captures *direction-of-change* information rather than absolute
amplitude, which is robust to per-sample brightness drift.

**When to use:** vegetation red-edge analysis, soil moisture, ramp-like
absorption shoulders, MSI-quality data where amplitude calibration is
weak.

**Builder:** `data-pipeline/build_wordifications_v4plus.py`.

### 6.2 Recipe V5 — Second-Derivative Bin

Same construction as V4 but with the second difference. Highlights
local *curvature* (peaks and troughs) regardless of slope.

```
d2_l = I(w_{l+1}) − 2 · I(w_l) + I(w_{l−1})
token = ( band l, q( d2_l ) )
```

**When to use:** narrow absorption peaks, second-derivative reflectance
indices, geomorphology bands.

**Builder:** `data-pipeline/build_wordifications_v4plus.py`.

### 6.3 Recipe V6 — Wavelet-Coefficient Bin

Each spectrum is decomposed with a discrete wavelet transform
(`pywavelets` Daubechies-4 at level 4) and the per-coefficient magnitude
is quantised. Tokens are `(coefficient_index, magnitude_bin)`.

```
c_j = DWT_db4_level4( I )_j
token = ( j, q( |c_j| ) )
```

A multi-resolution token alphabet that captures both broad envelope
features and local absorption simultaneously.

**When to use:** materials with mixed slow-and-fast spectral structure,
mineral exploration where sharp absorption peaks coexist with broad
albedo trends.

**Builder:** `data-pipeline/build_wordifications_v6plus.py`.

### 6.4 Recipe V7 — Absorption-Feature Triplet

For each spectrum the upper convex hull of `(λ, I)` is computed (Clark
& Roush 1984) and the continuum-removed spectrum
`I_cr = I / hull_envelope` is searched for absorption features whose
depth `(1 − I_cr)` exceeds a threshold. Each feature contributes a
triplet token:

```
token = ( centroid_band_bucket, depth_bin, area_bin )
```

A small fixed number of wavelength buckets (`CENTROID_BUCKETS = 8`)
keeps the vocabulary compact. The implementation ships its own monotone-
stack convex-hull extractor (`pysptools.spectro.FeaturesConvexHullQuotient`
is fragile on noisy band-frequency-style spectra).

**When to use:** Family A material identification, Family C mineral
exploration, Family D HIDSAG mineralogy benchmarks.

**Builder:** `data-pipeline/build_wordifications_v7v11.py`.

### 6.5 Recipe V8 — Endmember-Fraction Bin

A K-endmember basis is extracted via custom NFINDR + NNLS (reusing the
endmember-baseline builder). Each spectrum is unmixed onto that basis
and the per-endmember abundance is quantised. Tokens are
`(endmember_id, abundance_bin)`.

```
α_k = NNLS( basis, I )
token = ( k, q( α_k ) )
```

The most compact recipe in the catalogue: vocabulary equals
`K_endmembers` regardless of band count.

**When to use:** when you want LDA topics to be expressed in the same
basis as a physically-interpretable unmixing.

**Builder:** `data-pipeline/build_wordifications_v6plus.py`.

### 6.6 Recipe V9 — Region Token (Felzenszwalb + SAM)

Each scene is partitioned with the Felzenszwalb segmentation algorithm
into a few hundred regions; per-region SAM (Spectral Angle Mapper)
distance to the region mean is quantised. Tokens are
`(region_id, sam_bin)` and each document has exactly one token.

**When to use:** spatially-coherent topic discovery on remote-sensing
scenes; the document granularity is the region, not the pixel.

**Builder:** `data-pipeline/build_wordifications_v6plus.py`.

### 6.7 Recipe V10 — Band-Group VNIR / SWIR-1 / SWIR-2

The spectrum is split into three coarse spectral regions (VNIR, SWIR-1,
SWIR-2) and the mean reflectance per region is quantised. Tokens are
`(group_id, mean_bin)` and each document has three tokens.

A deliberately *coarse* recipe — the entropy of the resulting doc-term
matrix is 1.85 – 2.91 bits per token (compare 6.7 – 7.6 bits for V1).

**When to use:** smoke-tests, baseline comparisons, sanity checks. Also
useful when only three broad bands are calibrated.

**Note on Pavia U:** the scene's 430 – 860 nm range covers VNIR only;
V10 collapses to a single bucket. The recipe degenerates *correctly*
to confirm the band-coverage check.

**Builder:** `data-pipeline/build_wordifications_v4plus.py`.

### 6.8 Recipe V11 — Codebook Vector Quantisation

Product Quantisation (Jegou-Douze-Schmid 2011) via `nanopq.PQ`. The
B-band spectrum is partitioned into `M` sub-vectors each of length
`B/M`, and a `Ks = Q` codebook is learned per sub-vector via k-means.
Each spectrum becomes `M` codes, vocabulary is `M × Q`.

```
sub_j = I[ j·B/M : (j+1)·B/M ]
code_j = nearest_codeword( sub_j, codebook_j )
token = ( j, code_j )
```

A learned discrete representation that adapts to the empirical
spectrum manifold. Less interpretable per-token than V1/V8 but typically
discriminative.

**Builder:** `data-pipeline/build_wordifications_v7v11.py`.

### 6.9 Recipe V12 — GMM Token

`sklearn.mixture.GaussianMixture(Q)` is fit on per-band intensities.
Each `(band, GMM-component)` pair is a token. Vocabulary is
`L × Q`.

**When to use:** when a soft, data-driven binning of intensities is
preferable to a uniform / quantile / Lloyd-Max scheme.

**Builder:** `data-pipeline/build_wordifications_v6plus.py`.

### 6.10 Recipe V13 — VQ-VAE Codebook

A PyTorch VQ-VAE with `M = 4` sub-vectors and `K = 32` codewords each
is trained on the per-scene labelled-pixel spectra with the
straight-through estimator. Each pixel emits one `(sub-vector_m,
codeword_c)` token per sub-vector. Vocabulary is `M × K = 128`.

**When to use:** when a learnt-codebook alternative to the
fixed-quantile binning of V1/V11 is required and the recipe should
be reconstruction-optimal.

**Caveat:** V13 has the lowest F-2 c_v mean (0.25) of any recipe in the
sweep — straight-through codes are reconstruction-optimal but not
LDA-friendly.

**Builder:** `data-pipeline/build_wordifications_v13.py`.

### 6.11 Recipe V14 — CWT-Morlet Token

A continuous wavelet transform with the Morlet mother wavelet at 16
log-scales × 8 position buckets is applied to each pixel spectrum.
The top-16 magnitude cells per pixel are kept. Vocabulary is
`16 × 8 = 128`.

**When to use:** as a multi-scale spectral alphabet that resolves
absorption-feature locations more finely than the Db4 wavelet of V6.

**Builder:** `data-pipeline/build_wordifications_v14.py`. Tracks
#672.

### 6.12 Recipe V15 — Spectral Indices

NDVI, MNDWI, NBR, NDSI, EVI and SAVI are computed per pixel from the
nearest VNIR/SWIR band approximations. Each index value is q-binned.
Vocabulary is `N_idx × Q`, ≤ 48.

**When to use:** when the topics need to map directly onto
remote-sensing semantic categories (vegetation, water, burn-scar,
snow).

**Caveat:** F-2 c_v is the lowest among the new recipes (0.36 mean);
V15 is a *semantic* baseline rather than a performance recipe.

**Builder:** `data-pipeline/build_wordifications_v15.py`.

### 6.13 Recipe V16 — Foundation-Model Embedding Tokens (#674, scaffold)

A frozen pretrained hyperspectral foundation model (HyperSIGMA,
arXiv:2406.11519, billion-parameter ViT pre-trained on 450K HSI scenes)
embeds each labelled pixel spectrum into a learnt latent space. The
embedding is then quantised into LDA-compatible tokens via product
quantisation, a small VQ-VAE codebook, or k-means.

**When to use:** when the basis must carry inter-scene priors learnt
from a large hyperspectral pre-training corpus. Highest novelty bet
in the V-extension space.

**Status (2026-05-28):** scaffolded in
`data-pipeline/build_wordifications_v16.py`; weights not vendored;
scoping doc at `wip/v16-scoping/`. GPU-only in practice.

**Builder:** `data-pipeline/build_wordifications_v16.py`.

### 6.14 Recipe V17 — Sparse-Coding Dictionary Atom

A `MiniBatchDictionaryLearning` over-complete dictionary
(`K_atoms = 64`, `lasso_lars`, `n_nonzero_coefs = 8`) is fit on the
per-scene labelled pixels. Each non-zero atom-abundance is q-binned.
Vocabulary is `K_atoms × Q = 512`.

**Caveat:** the 512-atom vocab combined with 8 non-zero coefficients
per pixel produces extreme sparsity that LDA struggles to fit topics
over (F-2 c_v mean 0.42, F-7 NMI mean 0.22).

**Builder:** `data-pipeline/build_wordifications_v17.py`. Tracks
#675.

### 6.15 Recipe V18 — Graph-Laplacian Eigenvector Tokens

A `K = 10` nearest-neighbour cosine-affinity graph is built over the
sampled pixels. The first 16 eigenvectors of the symmetric-normalised
Laplacian are extracted via `scipy.sparse.linalg.eigsh` and binned
per-axis. Each pixel emits one `(eigenvector_id, bin)` token per axis.
Vocabulary is `16 × Q = 128`.

**When to use:** on scenes where labelled classes correspond to
connected regions in the pixel-similarity graph (urban land-cover,
agricultural fields). V18 produces a mid-range c_v on Pavia U (0.66 —
not the highest among V13..V20; V14 and V20 score higher there) and
places third on F-7 mean (0.43).

**Builder:** `data-pipeline/build_wordifications_v18.py`. Tracks
#676.

### 6.16 Recipe V19 — UMAP Coordinate Tokens

3D UMAP embedding (`n_neighbors = 15, min_dist = 0.1, random_state = 42`)
of the labelled pixels; each axis is q-binned. Vocabulary is
`3 × Q = 24`.

**Caveat:** the 24-word vocabulary is too small to support 12 topics
on the labelled scenes; token names are abstract and carry no
semantic bridge.

**Builder:** `data-pipeline/build_wordifications_v19.py`. Tracks
#677.

### 6.17 Recipe V20 — Mutual-Information-Weighted Band Tokens

V20 is V1 (band-frequency) re-emitted with per-band weights derived
from the mutual information between band intensity and labels:

```
w_b = round((MI(x_b; y) / max_b MI) × MAX_COPIES)
```

with `MAX_COPIES = 8`. Bands with near-zero MI emit zero copies; high-MI
bands amplify. Vocabulary matches V3's `B × Q`.

**When to use:** as the simplest label-aware default. Wins F-2 (0.88)
and F-7 NMI (0.44) on Indian Pines outright; mean F-7 NMI 0.52 (top 3
overall) and matches V12 within 0.02 NMI mean across the labelled
scenes. The only label-aware wordification in the sweep.

**Builder:** `data-pipeline/build_wordifications_v20.py`. Tracks
#678.

### 6.18 Document Granularity Recipes (Region / Patch / Hierarchical)

The recipes in §6.1 – §6.9 control the *alphabet*. A separate
dimension of choice — *what counts as one document* — is handled by
`build_groupings.py` and produces SLIC, patch (7×7 and 15×15),
Felzenszwalb, pixel and topic-dominant constructors. These are
documented in [Local Reproduction Guide](Local-Reproduction-Guide)
and surfaced through `/api/groupings/{method}/{scene}` and
`/api/cross-method-agreement/{scene}`.

## 7. Document Granularity

For a fixed vocabulary, the choice of what counts as a single document
is the second most important decision after wordification.

| Document type | Best for | Main risk |
|---|---|---|
| One spectrum | Family A material reference, pixel-level demos | weak local context, high quantisation sensitivity |
| Fixed patch (e.g. 5×5) | satellite tiles, UAV strips, smooth scenes | patch size dictates topic semantics |
| ROI / class region | labelled benchmark summaries | within-class variability is averaged out |
| SLIC superpixel | spatial coherence baselines | standard SLIC ignores domain knowledge |
| Sample window | drill core, lab scans, field plots | requires reproducible geometry |
| Sample whole | Family D laboratory MSI/HSI of a drilled sample | strong assumption that one sample = one document |
| Hierarchical | Family D sample → region → spectrum | model and split design must mirror hierarchy |

## 8. Required Metadata Per Corpus

Every corpus produced by the data pipeline is tagged with:

- `recipe_id` — the registered ID in `data/manifests/corpus_recipes.json`
- `dataset_id` — the source dataset
- `scene_id` / `sample_id` — the source sample
- `band_count`, `wavelengths_nm` — bands kept after thinning / masking
- `quantisation_levels` — `Q`
- `binning_scheme` — `uniform`, `quantile`, or `physical`
- `normalisation_method` — see section 3
- `document_definition` — see section 7
- `vocabulary_size` — `V`
- `document_count` — `D`
- `document_length_distribution` — quartiles, mean, std
- `random_seed` — for any randomised aggregation step
- `bad_band_mask` — optional, list of excluded band indices

These are the only metadata that allow topic claims to be **reversed**:
given a topic-word distribution `φ_k`, contributors can recover the
band, intensity or absorption-feature meaning of every token without
external context.

## 9. Failure Modes And How They Are Detected

| Failure | Symptom | Detection |
|---|---|---|
| Vocabulary fragmentation | many low-count tokens, sparse `φ_k` | document-length and vocabulary diagnostics in `corpus_previews.json` |
| Document too short | unstable `θ_d` across seeds | block 2 of the validation framework |
| Document too long | flat `θ_d`, all topics ~ uniform | per-document mixture variance metric |
| Quantisation collapse | every document has nearly identical histogram | block 3 of the validation framework |
| Bad-band domination | one topic dominated by water-vapour bands | wavelength-region concentration of `φ_k` |
| Cross-scene drift | topic identity changes across scenes | block 9 of the validation framework |

The repository's `data-pipeline/build_corpus_previews.py` and
`run_local_core_benchmarks.py` produce these diagnostics
automatically.

## 10. Status Summary

All nineteen built recipes (V1..V15, V17..V20) are shipped and exposed
through the public API; V16 is scaffolded but its foundation-model
weights are not vendored. **2026-05-28 update**: V1..V15, V17..V20
evaluated systematically through F-1, F-2 and F-7 of the framework in
the V-sweep (issues #606, #672, #675, #676, #677, #678). Headline
result: V1 (current canonical) is *not* the best wordification on any
F-7 axis across the six labelled scenes. The top three on F-7 mean
NMI are V12 (0.534), V3 (0.524) and V20 (0.520) — within 0.014 of each
other. V20 (new, MI-weighted bands) wins both F-2 and F-7 on Indian
Pines. V18 (graph-Laplacian eigenvectors) places third on F-7 mean and
wins F-2 c_v on Pavia U within the V13..V20 subset. The backbone
factorial extension (HDP/ProdLDA/ETM × V14/V18/V20 × 6 scenes) is also
complete; V20 places top-3 on ProdLDA and ETM. Full per-recipe
per-scene per-axis tables live in the internal technical report at
[`internal_tech_report/03_v_sweep_results.md`](https://github.com/fsantibanezleal/CAOS_LDA_HSI_Paper/blob/develop/internal_tech_report/03_v_sweep_results.md)
of the paper repo. The V-sweep paper draft (P3) is at
[`journal_v_sweep/tex/main.tex`](https://github.com/fsantibanezleal/CAOS_LDA_HSI_Paper/blob/develop/journal_v_sweep/tex/main.tex).

**Two documentation discrepancies fixed during the sweep**: V3 was
historically described as "concat trigram" (3-band context) but the code
implements joint `(band, bin)` Cartesian product without context; V9
was described as "SLIC-500 superpixel" but the code uses Felzenszwalb
region segmentation + spectral-angle to region mean. The implementation
is the source of truth; the schematics in
[Representations.tsx](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/frontend/src/pages/methodology/Representations.tsx)
and the corresponding methodology page have been corrected.

| Recipe | Token | Implemented in | Public endpoint |
|---|---|---|---|
| V1 wavelength-as-word | `band` (sum of quantised intensities) | `build_wordifications.py` | `/api/wordifications/{scene}/V1/{scheme}/{q}` |
| V2 intensity-as-word | `intensity_bin` | `build_wordifications.py` | `/api/wordifications/{scene}/V2/{scheme}/{q}` |
| V3 joint (band, bin) | `(band, bin)` | `build_wordifications.py` | `/api/wordifications/{scene}/V3/{scheme}/{q}` |
| V4 derivative bin | `(band, d_bin)` | `build_wordifications_v4plus.py` | `/api/wordifications/{scene}/V4/{scheme}/{q}` |
| V5 second-derivative bin | `(band, d2_bin)` | `build_wordifications_v4plus.py` | `/api/wordifications/{scene}/V5/{scheme}/{q}` |
| V6 wavelet-coefficient bin | `(coef, mag_bin)` | `build_wordifications_v6plus.py` | `/api/wordifications/{scene}/V6/{scheme}/{q}` |
| V7 absorption-feature triplet | `(centroid_bucket, depth_bin, area_bin)` | `build_wordifications_v7v11.py` | `/api/wordifications/{scene}/V7/{scheme}/{q}` |
| V8 endmember-fraction bin | `(endmember_id, abundance_bin)` | `build_wordifications_v6plus.py` | `/api/wordifications/{scene}/V8/{scheme}/{q}` |
| V9 region token | `(region_id, sam_bin)` | `build_wordifications_v6plus.py` | `/api/wordifications/{scene}/V9/{scheme}/{q}` |
| V10 band-group | `(group_id, mean_bin)` | `build_wordifications_v4plus.py` | `/api/wordifications/{scene}/V10/{scheme}/{q}` |
| V11 codebook-VQ | `(subvector_j, code)` | `build_wordifications_v7v11.py` | `/api/wordifications/{scene}/V11/{scheme}/{q}` |
| V12 GMM token | `(band, gmm_component)` | `build_wordifications_v6plus.py` | `/api/wordifications/{scene}/V12/{scheme}/{q}` |
| V13 VQ-VAE codebook | `(m, code)` (M=4, K=32) | `build_wordifications_v13.py` | derived only |
| V14 CWT-Morlet | `(scale, position)` top-16 magnitudes | `build_wordifications_v14.py` | derived only |
| V15 spectral indices | `(index, q_bin)` | `build_wordifications_v15.py` | derived only |
| V16 foundation-model embedding | quantised HyperSIGMA latent — scaffolded only | `build_wordifications_v16.py` | _not yet built_ |
| V17 sparse-coding atom | `(atom, abundance_bin)` (K=64) | `build_wordifications_v17.py` | derived only |
| V18 graph-Laplacian eigvec | `(eigvec, bin)` (K_eigen=16) | `build_wordifications_v18.py` | derived only |
| V19 UMAP coord | `(axis, q_bin)` (3 axes) | `build_wordifications_v19.py` | derived only |
| V20 MI-weighted band | `(band, q_bin)` × MI-weighted copies | `build_wordifications_v20.py` | derived only |

The corresponding pipeline scripts are documented in
[Backend Architecture and Payloads](Backend-Architecture-and-Payloads)
and a reproducible local-run sequence is in
[Local Reproduction Guide](Local-Reproduction-Guide).
