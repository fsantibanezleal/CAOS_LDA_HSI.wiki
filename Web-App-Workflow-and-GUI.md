# Web App Workflow and GUI

This page documents the **accepted design** of the public web app:
its information architecture, the navigation flow, the per-tab
contract, and the component split that the rebuild is targeting.

It is the design baseline. The implementation is being rebuilt in
parallel; until that rebuild lands, the live deployment serves a
technical checkpoint that does **not** reflect this design.

## 1. What The App Is Not

The public web app is **not** a research dashboard, **not** a blog,
**not** a hero-first marketing site, and **not** a flat catalogue of
charts. The reset of the project explicitly rejected those formats
because they encouraged the wrong reading: visitors saw colourful
charts before they understood what the charts meant.

The accepted design is a **navigable scientific workspace** organised
around six top-level tabs.

## 2. Top-Level Information Architecture

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 220" role="img" aria-label="Top-level tabs of the web app">
  <style>
    .tab { fill: rgba(180,196,224,0.18); stroke: currentColor; stroke-width: 1.3; }
    .ttl { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 12.5px; font-weight: 600; fill: currentColor; }
    .txt { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 11px; fill: currentColor; }
  </style>
  <rect class="tab" x="10"  y="20" width="115" height="180" rx="8"/>
  <text class="ttl" x="20" y="44">1. Landing</text>
  <text class="txt" x="20" y="64">hero, hypothesis,</text>
  <text class="txt" x="20" y="80">KPIs, CTA to Workspace</text>
  <text class="txt" x="20" y="100">paper / repo / ORCID links</text>
  <rect class="tab" x="135" y="20" width="115" height="180" rx="8"/>
  <text class="ttl" x="145" y="44">2. Overview</text>
  <text class="txt" x="145" y="64">concept, theory,</text>
  <text class="txt" x="145" y="80">recipes, methodology</text>
  <text class="txt" x="145" y="100">references inside</text>
  <text class="txt" x="145" y="116">subtabs</text>
  <rect class="tab" x="260" y="20" width="115" height="180" rx="8"/>
  <text class="ttl" x="270" y="44">3. Datasets</text>
  <text class="txt" x="270" y="64">family selector,</text>
  <text class="txt" x="270" y="80">dataset cards,</text>
  <text class="txt" x="270" y="100">provenance details</text>
  <rect class="tab" x="385" y="20" width="115" height="180" rx="8"/>
  <text class="ttl" x="395" y="44">4. Workspace</text>
  <text class="txt" x="395" y="64">Data → Corpus →</text>
  <text class="txt" x="395" y="80">Topics → Comparison</text>
  <text class="txt" x="395" y="100">→ Inference</text>
  <text class="txt" x="395" y="116">guided flow per subset</text>
  <rect class="tab" x="510" y="20" width="115" height="180" rx="8"/>
  <text class="ttl" x="520" y="44">5. Benchmarks</text>
  <text class="txt" x="520" y="64">cross-method,</text>
  <text class="txt" x="520" y="80">cross-recipe,</text>
  <text class="txt" x="520" y="100">cross-dataset tables</text>
  <text class="txt" x="520" y="116">with filters</text>
  <rect class="tab" x="635" y="20" width="115" height="180" rx="8"/>
  <text class="ttl" x="645" y="44">6. Usage</text>
  <text class="txt" x="645" y="64">how to clone, fetch,</text>
  <text class="txt" x="645" y="80">build, run, smoke</text>
  <text class="txt" x="645" y="100">links to scripts</text>
  <text class="txt" x="645" y="116">and reproduction guide</text>
</svg>
```

The header is persistent across all tabs and carries:

- project mark and title
- language toggle (`ES` / `EN`) backed by `react-i18next`
- theme toggle (light / dark) backed by Zustand
- an outbound link to the GitHub repository
- an outbound link to the canonical paper (A39 / HIDSAG)
- an outbound link to the author's ORCID

## 3. Tab 1 — Landing

A short page, not a blog. Its job is to:

- state the project hypothesis in one sentence
- show 3–4 compact KPIs (number of datasets, number of recipes,
  number of validated subsets, footprint of public assets)
- offer two clear calls to action: *Start exploring the Workspace* and
  *Read the methodology*
- list the canonical citations once

The Landing tab does **not** display any topic chart or evidence panel.
That is the job of subsequent tabs.

## 4. Tab 2 — Overview

The Overview tab is the only place where **static illustrative
images** are allowed in the app. Every other tab shows interactive,
data-bound surfaces only.

Subtabs:

- **Concept** — the NLP↔HSI analogy with an SVG mapping diagram, plus
  the four-family taxonomy diagram
- **Theory** — the LDA generative model in plate notation, the
  Dirichlet sparsity behaviour, the formal joint distribution, the
  variational vs Gibbs inference distinction
- **Representations** — the V1 / V2 / V3 / V4 / V5 / V6 / V7 / V8
  recipes with mathematical definitions and visual SVGs
- **Methodology** — the hierarchical inference scheme, the
  topic-routed regression diagram, the validation framework summary
- **References** — the bibliographic anchor (paper A39, HIDSAG, the
  Egaña 2020 Minerals paper, the LDA / NLP foundational works)

Each subtab is dense but navigable: section anchors, table of contents
on the right, deep links shareable by URL.

## 5. Tab 3 — Datasets

Family-first navigation:

- A primary family selector (A / B / C / D) at the top.
- Below it, the list of datasets *registered for that family*. Each
  dataset is a card with: name, sensor, modality, supervision type,
  availability state (local / derived / external / access-gated /
  planned), recipe compatibility chips, and a "Why this dataset
  matters" line.
- Selecting a dataset opens a detail panel beneath the card: full
  provenance, license, source URL or DOI, file size, checksum,
  date accessed, bad-band notes, calibration caveats, and a deep link
  to the corresponding wiki page.

The Datasets tab is intentionally a **catalogue with depth**, not a
flat dump. The frontend reads `/api/data-families` and `/api/datasets`
and filters dynamically by family.

## 6. Tab 4 — Workspace

The Workspace tab is the central interactive surface. It always
operates on a selected **interactive subset** from the
[Public Interactive Subset Layer](Public-Interactive-Subset-Layer).

Top of the workspace:

- a compact subset selector grouped by family
- the selected subset's title, status badge, and last-validated date
- the supported / blocked claims of the subset

Below the selector, a **stepwise flow** with sub-tabs:

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 200" role="img" aria-label="Workspace step flow">
  <style>
    .step { fill: rgba(180,196,224,0.20); stroke: currentColor; stroke-width: 1.3; }
    .ttl  { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 12px; font-weight: 600; fill: currentColor; }
    .txt  { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 10.5px; fill: currentColor; }
    .ar   { fill: none; stroke: currentColor; stroke-width: 1.4; marker-end: url(#arr6); }
  </style>
  <defs>
    <marker id="arr6" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 z" fill="currentColor"/>
    </marker>
  </defs>
  <rect class="step" x="10"  y="40" width="100" height="80" rx="6"/>
  <text class="ttl" x="20" y="64">a) Data</text>
  <text class="txt" x="20" y="82">scenes, spectra,</text>
  <text class="txt" x="20" y="98">labels, measurements</text>
  <rect class="step" x="135" y="40" width="100" height="80" rx="6"/>
  <text class="ttl" x="145" y="64">b) Corpus</text>
  <text class="txt" x="145" y="82">recipe selector,</text>
  <text class="txt" x="145" y="98">vocab, doc length</text>
  <rect class="step" x="260" y="40" width="100" height="80" rx="6"/>
  <text class="ttl" x="270" y="64">c) Topics</text>
  <text class="txt" x="270" y="82">φ_k, θ_d,</text>
  <text class="txt" x="270" y="98">stability metrics</text>
  <rect class="step" x="385" y="40" width="100" height="80" rx="6"/>
  <text class="ttl" x="395" y="64">d) Comparison</text>
  <text class="txt" x="395" y="82">SLIC, KMeans,</text>
  <text class="txt" x="395" y="98">SAM, NMF</text>
  <rect class="step" x="510" y="40" width="100" height="80" rx="6"/>
  <text class="ttl" x="520" y="64">e) Inference</text>
  <text class="txt" x="520" y="82">supervised metrics,</text>
  <text class="txt" x="520" y="98">routed models</text>
  <rect class="step" x="635" y="40" width="100" height="80" rx="6"/>
  <text class="ttl" x="645" y="64">f) Validation</text>
  <text class="txt" x="645" y="82">block status,</text>
  <text class="txt" x="645" y="98">caveats</text>
  <line class="ar" x1="110" y1="80" x2="134" y2="80"/>
  <line class="ar" x1="235" y1="80" x2="259" y2="80"/>
  <line class="ar" x1="360" y1="80" x2="384" y2="80"/>
  <line class="ar" x1="485" y1="80" x2="509" y2="80"/>
  <line class="ar" x1="610" y1="80" x2="634" y2="80"/>
</svg>
```

Each step is a distinct surface. The UI does **not** stack all steps
at once.

### 6.a Data

For image families: the scene preview (false-colour from any 3 selected
bands), an interactive band selector, an overlay toggle (RGB / labels /
topics / SLIC / clusters), the spectral curves of selected pixels or
patches, and a histogram of the measured response variable when
applicable.

For sample families: the spectrum viewer, the per-sample measurement
distribution, and a similarity matrix linking the sample to public
library references.

The Data step is the only one that reads from
`/api/real-scenes`, `/api/field-samples`, `/api/spectral-library` and
their associated PNG previews.

### 6.b Corpus

The recipe selector (V1 / V2 / V3 / V4 / V5 / V6 / V7 / V8 — limited
to the recipes registered for the selected subset). Each recipe shows:

- mathematical definition (a small formula card)
- alphabet, word, document, normalisation, quantisation declarations
- vocabulary size, document count, document-length distribution
- a concrete preview of generated tokens (top-N most frequent, with
  reversible token strings)

This step makes the wordification choice **visible** before any topic
chart appears.

### 6.c Topics

After Corpus is set, this step shows:

- the topic-word distributions `φ_k` (RankedBars + interactive
  selection)
- the topic-mixture matrix `θ_d` per document (heatmap, sortable by
  dominant topic)
- the reconstructed topic spectra (line plot, bands × topics)
- topic stability metrics across seeds

For image datasets, this step also exposes a **topic map**: each pixel
or patch coloured by its dominant topic, with the option to show the
corresponding topic mixture as alpha.

### 6.d Comparison

Side-by-side comparison of the topic structure against:

- SLIC / superpixel maps for image families
- KMeans / GMM / hierarchical clustering in topic-mixture space
- SAM (Spectral Angle Mapper) reference alignment for Family A / C
- NMF / unmixing for Family C
- raw / PCA supervised baselines for Family B / D

Each comparison block declares feature space, spatial use, supervision
use, and the question it answers.

### 6.e Inference

Hidden when the subset has no labels or measurements. When present,
it offers:

- target selector (label / measurement / discretised target)
- split selector (random / stratified / group-aware)
- baseline metrics (raw / PCA features)
- topic-mixture model metrics
- topic-routed metrics (hard and soft)
- per-topic error breakdown
- failure-case examples

This is the surface that closes the loop with the A39 paper's central
result.

### 6.f Validation

Compact summary of which validation blocks have been run on the current
subset, with current values and the comparison thresholds. Failed
blocks are visible and explicit; pending blocks are explicit too.

## 7. Tab 5 — Benchmarks

Cross-cutting comparison surface that aggregates results across the
selected interactive subsets:

- a filterable table: rows are `(dataset, recipe, K)`, columns are
  metrics (topic stability, supervised accuracy / F1 / MAE / RMSE,
  per-topic dispersion)
- per-row link back to the Workspace view that produced the metric
- a download button to export the visible table as CSV

This tab is consumed by readers who want to see the *evidence
landscape* before drilling into a specific subset.

## 8. Tab 6 — Usage

A reproduction-oriented page mirroring the
[Local Reproduction Guide](Local-Reproduction-Guide):

- prerequisites
- clone command
- script reference (`scripts/local.ps1` / `local.sh`)
- pipeline order
- smoke test commands
- a link to the wiki for the deeper walkthrough

This tab is intentionally light; the wiki is the canonical reference.

## 9. Layout And Visual Conventions

- Bilingual (EN / ES) through `react-i18next`. Every visible string
  has both translations.
- Dark / light theme through Zustand. The CSS-variable system supports
  both palettes; brand accent stays consistent.
- Visual primitives are SVG-based, vector-rendered, and theme-aware.
  No raster screenshots in the app shell (raster previews of scenes
  are limited to the Overview *Concept* page and to the Data step where
  they originate from `/generated/...` PNGs).
- No chart appears without a method tag declaring feature space,
  spatial use, supervision use, and validation status.

## 10. State Management

The frontend Zustand store holds **only**:

- selected language
- selected theme
- selected subset
- selected workflow step
- selected dataset / sample / topic IDs
- transient UI state (open inspector, hover state)

Heavy data lives in typed payload loaders under `frontend/src/lib/api.ts`,
fetched on tab transitions and cached for the session.

## 11. Component Split (Targeted Rebuild)

The current `frontend/src/App.tsx` is a 2000+ line monolith. The
target shape after the rebuild:

```
frontend/src/
├── main.tsx                       # bootstrap
├── App.tsx                        # router + frame
├── routes/
│   ├── Landing.tsx
│   ├── Overview/                  # subtab pages
│   ├── Datasets.tsx
│   ├── Workspace/
│   │   ├── index.tsx              # subset selector
│   │   ├── DataStep.tsx
│   │   ├── CorpusStep.tsx
│   │   ├── TopicsStep.tsx
│   │   ├── ComparisonStep.tsx
│   │   ├── InferenceStep.tsx
│   │   └── ValidationStep.tsx
│   ├── Benchmarks.tsx
│   └── Usage.tsx
├── components/
│   ├── chrome/                    # Header, ThemeToggle, LanguageToggle
│   ├── plots/                     # InteractiveLinePlot, Heatmap, etc.
│   ├── cards/                     # SectionCard, MethodTag, StatusBadge
│   └── primitives/                # buttons, inputs, tabs
├── lib/
│   ├── api.ts                     # typed payload loaders
│   ├── i18n.ts
│   └── format.ts
├── store/
│   └── useStore.ts
└── styles/
    ├── theme.css
    └── workspace.css
```

The split is enforced one route at a time as the rebuild progresses,
with each route landing in a separate pull request behind the existing
checkpoint deployment.

## 12. Acceptance Criteria For The Rebuilt App

The rebuilt app is acceptable only if:

1. the first interactive view begins with family and evidence, not a
   mixed list
2. the user can inspect alphabet, word, and document before any topic
   chart appears
3. inference appears only where supervision exists
4. validation is visible as a first-class step
5. compact publishable subsets are clearly distinguished from the
   local-only scientific depth
6. every chart names the validation block(s) and method tags it
   depends on
7. dark / light and EN / ES survive the rebuild
8. the smoke tests pass on every endpoint that the visible UI consumes

## 13. Production Status — 2026-05-08

The web app is deployed at https://lda-hsi.fasl-work.com on the
Hetzner VPS via `deploy/update.sh`. Current state:

- **Frontend stack**: Vite 6 + React 19 + TypeScript strict +
  Tailwind v4 + react-i18next + TanStack Query v5 + Zustand +
  XState v5
- **Defaults**: English (`<html lang="en">`, `fallbackLng: 'en'`);
  language switcher offers EN ⇄ ES
- **Pages live**: Overview · Methodology (Theory · Representations
  · Pipeline · Application) · Databases · Workspace · Benchmarks
- **Workspace steps live**: family picker · subset picker ·
  representation picker · explore raw · LDAvis topics · topic-vs-
  label heatmap · routed ranking · spatial map · 3D embedding ·
  spectral browser · stability · **deep latents (cycle 43)** · USGS
  library · reconstruction + MI
- **Workspace stability tab** (cycle 39+47): 9-method stability
  ladder (LDA + 4 deep + 4 classical, color-coded by family) +
  N=7/N=15 toggle + per-method seed-pair matrix view +
  **K-sensitivity bars at K-2..K+2 around canonical** + classical
  per-topic matched-cosine bars
- **Benchmarks sections live**:
  - HIDSAG regression deep dive (cycle 12)
  - HIDSAG preprocessing-sensitivity (cycle 16)
  - HIDSAG cross-preprocessing stability (cycle 11)
  - B-12 LLM tea-leaves (cycle 11)
  - Cross-scene super-topics (cycle 11)
  - **Multi-Axis Addendum B summary table** (cycle 40) — 8-col
    cross-scene grid for B-1, B-3, B-6
  - **Bayesian HDI forest plots** (cycle 41) — classification +
    regression posteriors with 4-chain HDIs
  - **Deep K-curve** (cycle 42) — CAE-1D ARI vs K, six lines (one
    per scene) on log x-axis
  - **β-VAE β-sweep heatmap** (cycle 42) — 6-scene × 5-β grid with
    posterior-collapse cells rendered black
  - **B-9 anomaly comparison** (cycle 44) — 6-column scene × ρ
    table, colour-coded green (positive ρ) / red (negative)
  - **B-8 cross-scene transfer matrix** (cycle 45) — 5×5 heatmap
    with diagonal highlighted white border
  - **B-2 rate-distortion curve** (cycle 46) — LDA / NMF / PCA test
    RMSE vs K
  - **B-4 mutual information heatmap** (cycle 48) — top-14 methods,
    per-feature MI per row, MI sum annotation
  - **B-11 endmember baseline** (cycle 49) — RMSE stat row + topic
    × NFINDR endmember cosine heatmap
  - **B-10 spatial coherence** (cycle 50) — per-scene Moran I +
    Geary C, subsampled vs full-pixel side-by-side
  - **B-3 deep-gate comparison** (cycle 53) — 6-scene × 5-method
    table comparing raw / θ_routed / PCA-8 / CAE-1D-8 / β-VAE-8 as
    candidate gates; per-row winner highlighted, wins-per-method
    footer; honest commentary on the simplex-constraint finding
  - **Bayesian deep-gate posterior** (cycle 54) — third forest
    plot inside the Bayesian HDI section, surfacing
    `/api/bayesian-comparison/classification-labelled-deep` (raw >
    θ > {PCA, CAE-1D, β-VAE} with P ≥ 0.999, decisive HDI94)
  - **CAE-3D anchor vs full-patch K-curve** (cycle 58) — 6-scene
    × 6-column table comparing the centre-anchor and full-patch
    decoders at K∈{4, 8} on `/api/representations/cae_3d_{K|full_K}/{scene}`;
    per-cell delta colouring (green/red) and net-mean ΔARI footer
    (+0.011 K=4, +0.003 K=8 — neutral with one Pavia U
    capacity-dependent inversion)
  - **Neural topic models — head-to-head LDA vs ProdLDA vs ETM**
    (cycles 61–63) — single Benchmarks card with two metrics
    side-by-side: KMeans-vs-label ARI (clustering quality) and
    c_v topic coherence (semantic quality, Röder 2015 sliding-
    window NPMI on top-15 words). ProdLDA + ETM cells show
    **mean ± std** across N=5 seeds (cycle 63 multi-seed sweep);
    LDA stays single-seed canonical. Per-row winner highlighted
    independently for each metric. Honest commentary surfaces
    the **coherence-vs-discriminability tradeoff**:
    ProdLDA wins c_v 6/6 yet loses ARI 6/6 to ETM under variance
    estimation; LDA wins ARI 4/6 but loses c_v 0/6
- **Smoke harness**: 87/87 GET endpoints return 200; runs as part
  of every deploy
- **systemd unit**: `fasl-lda-hsi.service`, RSS ~60 MB
- **Deploy cadence**: every cycle's PR `develop → main` triggers a
  manual `bash deploy/update.sh` over SSH

## 13.1 Cycles 53–63 — neural-topic + GPU stack

The most recent third of the Benchmarks page surfaces the four
new methodological axes added between cycles 53 and 63. The
cards stack vertically below the Multi-Axis Battery summary; each
card is built from a focused FastAPI endpoint and a self-
contained React section component.

### Information flow

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 820 360" role="img" aria-label="Cycles 53-63 Benchmarks information flow">
  <style>
    .ttl  { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl  { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub  { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .blk  { fill: rgba(60,120,200,0.15); stroke: rgba(60,120,200,0.9); stroke-width: 1.4; rx: 6; }
    .blk2 { fill: rgba(40,160,80,0.15); stroke: rgba(40,160,80,0.9); stroke-width: 1.4; rx: 6; }
    .blk3 { fill: rgba(214,140,40,0.15); stroke: rgba(214,140,40,0.9); stroke-width: 1.4; rx: 6; }
    .blk4 { fill: rgba(170,60,200,0.15); stroke: rgba(170,60,200,0.9); stroke-width: 1.4; rx: 6; }
    .arr  { fill: none; stroke: currentColor; stroke-width: 1.2; marker-end: url(#a); }
  </style>
  <defs>
    <marker id="a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 Z" fill="currentColor"/>
    </marker>
  </defs>
  <text class="ttl" x="410" y="18" text-anchor="middle">Cycles 53–63 Benchmarks card flow</text>

  <!-- Builders column -->
  <text class="sub" x="120" y="42" text-anchor="middle">data-pipeline/ (offline, GPU when available)</text>
  <rect class="blk"  x="20"  y="55"  width="200" height="42"/>
  <text class="lbl" x="120" y="73" text-anchor="middle">build_topic_routed_deep_gate</text>
  <text class="sub" x="120" y="88" text-anchor="middle">cycle 51 • 6 scenes × 5 gates</text>
  <rect class="blk"  x="20"  y="105" width="200" height="42"/>
  <text class="lbl" x="120" y="123" text-anchor="middle">build_bayesian_classification_deep</text>
  <text class="sub" x="120" y="138" text-anchor="middle">cycle 54 • PyMC NUTS 4×1000+1000</text>
  <rect class="blk"  x="20"  y="155" width="200" height="42"/>
  <text class="lbl" x="120" y="173" text-anchor="middle">build_representations (cae_3d_full)</text>
  <text class="sub" x="120" y="188" text-anchor="middle">cycles 52+55+58 • K∈{4, 8}</text>
  <rect class="blk"  x="20"  y="205" width="200" height="42"/>
  <text class="lbl" x="120" y="223" text-anchor="middle">build_neural_topic_comparison</text>
  <text class="sub" x="120" y="238" text-anchor="middle">cycles 61+62 • LDA / ProdLDA / ETM</text>
  <rect class="blk"  x="20"  y="255" width="200" height="42"/>
  <text class="lbl" x="120" y="273" text-anchor="middle">build_neural_topic_seed_stability</text>
  <text class="sub" x="120" y="288" text-anchor="middle">cycle 63 • N=5 seeds × 2 methods</text>

  <!-- API column -->
  <text class="sub" x="410" y="42" text-anchor="middle">app/routers/content.py (read-only)</text>
  <rect class="blk2" x="240" y="55"  width="340" height="42"/>
  <text class="lbl" x="410" y="73" text-anchor="middle">/api/topic-routed-deep-gate/{scene_id}</text>
  <text class="sub" x="410" y="88" text-anchor="middle">payload: 5×{macro_f1, accuracy} + ranking</text>
  <rect class="blk2" x="240" y="105" width="340" height="42"/>
  <text class="lbl" x="410" y="123" text-anchor="middle">/api/bayesian-comparison/classification-labelled-deep</text>
  <text class="sub" x="410" y="138" text-anchor="middle">payload: μ posterior + HDI94 + pairwise P</text>
  <rect class="blk2" x="240" y="155" width="340" height="42"/>
  <text class="lbl" x="410" y="173" text-anchor="middle">/api/representations/cae_3d_{K|full_K}/{scene_id}</text>
  <text class="sub" x="410" y="188" text-anchor="middle">payload: ARI, NMI, silhouette, scatter</text>
  <rect class="blk2" x="240" y="205" width="340" height="42"/>
  <text class="lbl" x="410" y="223" text-anchor="middle">/api/neural-topic-comparison/{scene_id}</text>
  <text class="sub" x="410" y="238" text-anchor="middle">payload: methods × {ari, c_v, entropy}</text>
  <rect class="blk2" x="240" y="255" width="340" height="42"/>
  <text class="lbl" x="410" y="273" text-anchor="middle">/api/neural-topic-seed-stability/{scene_id}</text>
  <text class="sub" x="410" y="288" text-anchor="middle">payload: per_seed + mean ± std</text>

  <!-- UI column -->
  <text class="sub" x="700" y="42" text-anchor="middle">frontend/src/pages/Benchmarks.tsx</text>
  <rect class="blk3" x="600" y="55"  width="200" height="42"/>
  <text class="lbl" x="700" y="73" text-anchor="middle">DeepGateSection</text>
  <text class="sub" x="700" y="88" text-anchor="middle">cycle 53 • table 6×5 + footer</text>
  <rect class="blk3" x="600" y="105" width="200" height="42"/>
  <text class="lbl" x="700" y="123" text-anchor="middle">BayesianHdiSection (3rd plot)</text>
  <text class="sub" x="700" y="138" text-anchor="middle">cycle 54 • forest plot HDI</text>
  <rect class="blk3" x="600" y="155" width="200" height="42"/>
  <text class="lbl" x="700" y="173" text-anchor="middle">Cae3dAnchorVsFullSection</text>
  <text class="sub" x="700" y="188" text-anchor="middle">cycle 58 • 6×6 K-curve table</text>
  <rect class="blk4" x="600" y="205" width="200" height="92"/>
  <text class="lbl" x="700" y="225" text-anchor="middle">NeuralTopicComparisonSection</text>
  <text class="sub" x="700" y="240" text-anchor="middle">cycles 61+62+63 • single card</text>
  <text class="sub" x="700" y="255" text-anchor="middle">ARI + c_v winners independent</text>
  <text class="sub" x="700" y="270" text-anchor="middle">mean ± std for ProdLDA + ETM</text>
  <text class="sub" x="700" y="285" text-anchor="middle">(LDA single-seed canonical)</text>

  <!-- Arrows: builder -> API -->
  <line class="arr" x1="220" y1="76"  x2="240" y2="76"/>
  <line class="arr" x1="220" y1="126" x2="240" y2="126"/>
  <line class="arr" x1="220" y1="176" x2="240" y2="176"/>
  <line class="arr" x1="220" y1="226" x2="240" y2="226"/>
  <line class="arr" x1="220" y1="276" x2="240" y2="276"/>

  <!-- Arrows: API -> UI -->
  <line class="arr" x1="580" y1="76"  x2="600" y2="76"/>
  <line class="arr" x1="580" y1="126" x2="600" y2="126"/>
  <line class="arr" x1="580" y1="176" x2="600" y2="176"/>
  <line class="arr" x1="580" y1="226" x2="600" y2="226"/>
  <line class="arr" x1="580" y1="276" x2="600" y2="276"/>

  <text class="sub" x="410" y="328" text-anchor="middle">offline build → committed JSON → FastAPI → React Query → SVG card</text>
  <text class="sub" x="410" y="346" text-anchor="middle">smoke harness exercises every endpoint on every deploy (87/87)</text>
</svg>
```

### Card schemas at a glance

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 820 460" role="img" aria-label="Cards 53-63 schemas">
  <style>
    .ttl  { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .hdr  { font: 600 11.5px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .cell { font: 400 10.5px ui-monospace, ui-sans-serif, monospace; fill: currentColor; }
    .pos  { fill: rgba(40,160,80,1); }
    .neg  { fill: rgba(214,39,40,1); }
    .neu  { fill: currentColor; opacity: 0.65; }
    .gd   { stroke: currentColor; stroke-opacity: 0.20; stroke-width: 0.5; fill: none; }
    .ax   { stroke: currentColor; stroke-width: 1; fill: none; }
    .frame { fill: none; stroke: currentColor; stroke-width: 0.7; rx: 4; }
  </style>

  <text class="ttl" x="410" y="18" text-anchor="middle">Schematic of the four new Benchmarks cards (data shapes only, not actual values)</text>

  <!-- Card 1: DeepGateSection -->
  <rect class="frame" x="10"  y="35"  width="395" height="195"/>
  <text class="hdr" x="20"  y="55"  >DeepGateSection (cycle 53) — 6 scenes × 5 gates</text>
  <line class="ax" x1="20" y1="75" x2="395" y2="75"/>
  <text class="cell" x="30"  y="92">scene</text>
  <text class="cell" x="105" y="92">raw</text>
  <text class="cell" x="155" y="92">θ_rt</text>
  <text class="cell" x="210" y="92">PCA-8</text>
  <text class="cell" x="265" y="92">CAE-1D-8</text>
  <text class="cell" x="345" y="92">β-VAE-8</text>
  <line class="ax" x1="20" y1="98" x2="395" y2="98"/>
  <text class="cell" x="30"  y="115">indian-pines</text>
  <text class="cell pos" x="105" y="115">+0.554</text>
  <text class="cell" x="155" y="115">+0.505</text>
  <text class="cell" x="210" y="115">+0.440</text>
  <text class="cell" x="270" y="115">+0.441</text>
  <text class="cell" x="345" y="115">+0.431</text>
  <text class="cell" x="30"  y="135">salinas</text>
  <text class="cell" x="105" y="135">+0.881</text>
  <text class="cell pos" x="155" y="135">+0.902</text>
  <text class="cell" x="210" y="135">+0.834</text>
  <text class="cell" x="270" y="135">+0.844</text>
  <text class="cell" x="345" y="135">+0.829</text>
  <text class="cell" x="30"  y="155">…</text>
  <line class="ax" x1="20" y1="180" x2="395" y2="180"/>
  <text class="cell neu" x="30"  y="195">wins (best/scene)</text>
  <text class="cell pos" x="105" y="195">5/6</text>
  <text class="cell" x="155" y="195">1/6</text>
  <text class="cell neu" x="210" y="195">0/6</text>
  <text class="cell neu" x="270" y="195">0/6</text>
  <text class="cell neu" x="345" y="195">0/6</text>
  <text class="cell neu" x="30"  y="218">honest commentary: simplex constraint, not K-dim compression</text>

  <!-- Card 2: BayesianHdi (3rd plot) -->
  <rect class="frame" x="415" y="35"  width="395" height="195"/>
  <text class="hdr" x="425" y="55"  >BayesianHdiSection 3rd plot (cycle 54) — forest of HDI94</text>
  <line class="ax" x1="425" y1="220" x2="800" y2="220"/>
  <text class="cell neu" x="425" y="232">−0.5</text>
  <text class="cell neu" x="525" y="232">0.0</text>
  <text class="cell neu" x="625" y="232">+0.5</text>
  <text class="cell neu" x="725" y="232">+1.0</text>
  <line class="gd" x1="525" y1="80" x2="525" y2="220"/>
  <!-- raw -->
  <text class="cell" x="425" y="100">raw_logistic</text>
  <line x1="608" y1="105" x2="755" y2="105" stroke="rgba(31,119,180,0.6)" stroke-width="6" stroke-linecap="round"/>
  <circle cx="660" cy="105" r="4" fill="rgba(214,39,40,1)"/>
  <text class="cell neu" x="565" y="100">μ=+0.680 HDI[+0.32, +1.08]</text>
  <!-- theta -->
  <text class="cell" x="425" y="125">theta_routed</text>
  <line x1="600" y1="130" x2="745" y2="130" stroke="rgba(31,119,180,0.6)" stroke-width="6" stroke-linecap="round"/>
  <circle cx="650" cy="130" r="4" fill="rgba(214,39,40,1)"/>
  <text class="cell neu" x="555" y="125">μ=+0.638 HDI[+0.28, +1.04]</text>
  <!-- pca -->
  <text class="cell" x="425" y="150">pca_8_routed</text>
  <line x1="588" y1="155" x2="725" y2="155" stroke="rgba(31,119,180,0.6)" stroke-width="6" stroke-linecap="round"/>
  <circle cx="635" cy="155" r="4" fill="rgba(214,39,40,1)"/>
  <text class="cell neu" x="555" y="150">μ=+0.610 HDI[+0.24, +1.00]</text>
  <!-- cae_1d -->
  <text class="cell" x="425" y="175">cae_1d_8_routed</text>
  <line x1="590" y1="180" x2="730" y2="180" stroke="rgba(31,119,180,0.6)" stroke-width="6" stroke-linecap="round"/>
  <circle cx="638" cy="180" r="4" fill="rgba(214,39,40,1)"/>
  <text class="cell neu" x="555" y="175">μ=+0.615 HDI[+0.25, +1.01]</text>
  <!-- beta_vae -->
  <text class="cell" x="425" y="200">beta_vae_8_routed</text>
  <line x1="585" y1="205" x2="725" y2="205" stroke="rgba(31,119,180,0.6)" stroke-width="6" stroke-linecap="round"/>
  <circle cx="630" cy="205" r="4" fill="rgba(214,39,40,1)"/>
  <text class="cell neu" x="555" y="200">μ=+0.600 HDI[+0.24, +1.00]</text>

  <!-- Card 3: Cae3dAnchorVsFull -->
  <rect class="frame" x="10"  y="245" width="395" height="200"/>
  <text class="hdr" x="20"  y="265">Cae3dAnchorVsFullSection (cycle 58) — K-curve {4, 8}</text>
  <line class="ax" x1="20" y1="285" x2="395" y2="285"/>
  <text class="cell neu" x="30"  y="300">scene</text>
  <text class="cell neu" x="105" y="300">full4</text>
  <text class="cell neu" x="150" y="300">anch4</text>
  <text class="cell neu" x="200" y="300">ΔK=4</text>
  <text class="cell neu" x="250" y="300">full8</text>
  <text class="cell neu" x="295" y="300">anch8</text>
  <text class="cell neu" x="345" y="300">ΔK=8</text>
  <line class="ax" x1="20" y1="306" x2="395" y2="306"/>
  <text class="cell" x="30" y="324">indian-pines</text>
  <text class="cell" x="105" y="324">+0.284</text>
  <text class="cell" x="150" y="324">+0.221</text>
  <text class="cell pos" x="200" y="324">+0.063</text>
  <text class="cell" x="250" y="324">+0.296</text>
  <text class="cell" x="295" y="324">+0.233</text>
  <text class="cell pos" x="345" y="324">+0.063</text>
  <text class="cell" x="30" y="342">salinas-a</text>
  <text class="cell" x="105" y="342">+0.420</text>
  <text class="cell" x="150" y="342">+0.520</text>
  <text class="cell neg" x="200" y="342">-0.100</text>
  <text class="cell" x="250" y="342">+0.438</text>
  <text class="cell" x="295" y="342">+0.555</text>
  <text class="cell neg" x="345" y="342">-0.117</text>
  <text class="cell" x="30" y="360">pavia-u</text>
  <text class="cell" x="105" y="360">+0.456</text>
  <text class="cell" x="150" y="360">+0.431</text>
  <text class="cell pos" x="200" y="360">+0.026</text>
  <text class="cell" x="250" y="360">+0.402</text>
  <text class="cell" x="295" y="360">+0.425</text>
  <text class="cell neg" x="345" y="360">-0.023</text>
  <text class="cell neu" x="30"  y="378">…</text>
  <line class="ax" x1="20" y1="395" x2="395" y2="395"/>
  <text class="cell neu" x="30"  y="412">net mean ΔARI</text>
  <text class="cell pos" x="200" y="412">+0.011</text>
  <text class="cell pos" x="345" y="412">+0.003</text>
  <text class="cell neu" x="30"  y="432">commentary: per-scene direction stable; Pavia U inverts</text>

  <!-- Card 4: NeuralTopicComparison -->
  <rect class="frame" x="415" y="245" width="395" height="200"/>
  <text class="hdr" x="425" y="265">NeuralTopicComparisonSection (cycles 61+62+63) — ARI + c_v</text>
  <line class="ax" x1="425" y1="285" x2="800" y2="285"/>
  <text class="cell neu" x="430" y="300">scene</text>
  <text class="cell neu" x="490" y="300">cls</text>
  <text class="cell neu" x="525" y="300">ARI vs label</text>
  <text class="cell neu" x="690" y="300">c_v top-15</text>
  <text class="cell neu" x="525" y="315">LDA</text>
  <text class="cell neu" x="565" y="315">ProdLDA(±)</text>
  <text class="cell neu" x="635" y="315">ETM(±)</text>
  <text class="cell neu" x="690" y="315">LDA</text>
  <text class="cell neu" x="725" y="315">ProdLDA(±)</text>
  <text class="cell neu" x="780" y="315">ETM(±)</text>
  <line class="ax" x1="425" y1="320" x2="800" y2="320"/>
  <text class="cell" x="430" y="338">indian-pines</text>
  <text class="cell neu" x="490" y="338">16</text>
  <text class="cell pos" x="525" y="338">+.287</text>
  <text class="cell" x="565" y="338">+.165±.003</text>
  <text class="cell" x="635" y="338">+.257±.003</text>
  <text class="cell" x="690" y="338">+.450</text>
  <text class="cell pos" x="725" y="338">+.630±.012</text>
  <text class="cell" x="780" y="338">+.357±.019</text>
  <text class="cell" x="430" y="356">salinas</text>
  <text class="cell neu" x="490" y="356">16</text>
  <text class="cell pos" x="525" y="356">+.536</text>
  <text class="cell" x="565" y="356">+.306±.008</text>
  <text class="cell" x="635" y="356">+.456±.027</text>
  <text class="cell" x="690" y="356">+.407</text>
  <text class="cell pos" x="725" y="356">+.616±.011</text>
  <text class="cell" x="780" y="356">+.354±.132</text>
  <text class="cell" x="430" y="374">kennedy-sc</text>
  <text class="cell neu" x="490" y="374">13</text>
  <text class="cell neu" x="525" y="374">−.000</text>
  <text class="cell" x="565" y="374">+.195±.017</text>
  <text class="cell pos" x="635" y="374">+.209±.008</text>
  <text class="cell" x="690" y="374">+.556</text>
  <text class="cell pos" x="725" y="374">+.654±.037</text>
  <text class="cell" x="780" y="374">+.603±.003</text>
  <text class="cell neu" x="430" y="392">…</text>
  <line class="ax" x1="425" y1="405" x2="800" y2="405"/>
  <text class="cell neu" x="430" y="422">wins</text>
  <text class="cell pos" x="525" y="422">4/6</text>
  <text class="cell" x="565" y="422">0/6 ARI</text>
  <text class="cell pos" x="635" y="422">2/6 ARI</text>
  <text class="cell neu" x="690" y="422">0/6</text>
  <text class="cell pos" x="725" y="422">6/6 c_v</text>
  <text class="cell" x="780" y="422">0/6 c_v</text>
  <text class="cell neu" x="425" y="438">tradeoff: coherence ≠ discriminability on band-frequency tokens</text>
</svg>
```

These four cards collectively expose the **B-3 follow-up** axis
(deep gates) in three complementary ways — direct comparison,
Bayesian decisive evidence, and topic-family family-wise
comparison — and the **B-7 follow-up** axis (decoder
reconstruction target as hyperparameter) in one. Together they
add ~250 lines of TypeScript to `Benchmarks.tsx` and ~720 lines
of new builder code (cycles 51–63), all served behind the same
read-only FastAPI endpoint pattern documented in
[Backend Architecture and Payloads §13](Backend-Architecture-and-Payloads).

## 14. The Rebuild Lineage

The current frontend is a complete rewrite (cycle 11+) of the
original Workspace, which had been flagged as "magazine-style" and
"not honest with the data". The rebuild sequence:

| Cycle | PR | Surface |
|---|---|---|
| 11 (skeleton) | #21 | Vite + React 19 + theme + i18n + 5-route nav |
| 12 (methodology) | #28-#35 | Theory + Representations + Pipeline + Application |
| 13 (databases) | #37-#45 | Family-tabbed inventory cards |
| 14 (workspace) | #39-#73 | 7-step laboratory + spatial + 3D + spectral browser + stability + USGS + reconstruction |
| 15 (benchmarks) | #41-#75 | Summary + HIDSAG regression deep dive + preprocessing |
| 16 (B-axis viz) | #77-#82 | HIDSAG cross-preprocessing + B-12 LLM tea-leaves |
| 17 (i18n + super-topics) | #85-#87 | Default language EN + cross-scene super-topics |
| 53 (deep-gate UI) | #209 | Benchmarks DeepGateSection (5-method gate comparison) |
| 54 (Bayesian deep) | #211 | Bayesian classification-labelled-deep posterior + 3rd forest plot |
| 56–57 (Workspace deep) | #214, #220 | CAE-3D K=4 + K=8 (full-patch) added to Deep Latents dropdown |
| 58 (anchor vs full) | #223 | Cae3dAnchorVsFullSection K-curve {4, 8} comparison |
| 59 (GPU + ETM) | #226 | scripts/GPU_SETUP.md + setup-pipeline-gpu + ETM in Workspace > Topics endpoint index |
| 61 (neural topic) | #231 | NeuralTopicComparisonSection — head-to-head LDA / ProdLDA / ETM ARI |
| 62 (coherence) | #234 | NeuralTopicComparisonSection extended with c_v + tradeoff commentary |
| 63 (multi-seed) | #237 | NeuralTopicComparisonSection extended with mean ± std for ProdLDA + ETM |

Every step ships with an issue, a task branch, a PR to develop,
a PR develop→main when deploy-worthy, and a smoke pass before
production is touched. See
[Analysis Workflow Architecture](Analysis-Workflow-Architecture)
for the full CI loop.

## 15. Where To Read Next

- For per-subset publication gating, see
  [Public Interactive Subset Layer](Public-Interactive-Subset-Layer).
- For payload structure, see
  [Backend Architecture and Payloads](Backend-Architecture-and-Payloads).
- For the validation framework that drives the Validation step, see
  [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks).
- For local development commands, see
  [Local Reproduction Guide](Local-Reproduction-Guide).
