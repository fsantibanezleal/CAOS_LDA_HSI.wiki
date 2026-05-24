# Web App Workflow and GUI

This page documents the public web app: its information architecture,
the navigation flow, the per-tab contract, and the component split.

**The rebuild has landed.** The live deployment at
[lda-hsi.fasl-work.com](https://lda-hsi.fasl-work.com) reflects the
design described below. Cycles 11..108 progressively rebuilt every
top-level surface and every Workspace tab. The current state is
documented end-to-end in §13. The original "accepted design" was a
six-step linear flow; the shipped implementation collapses Data and
Corpus into a 4-step picker (Family → Subset → Representation →
Explore) and then offers **28 tabs grouped into 6 phases** (Data ·
Topics · Geometry · Drilldown · Manipulate · Stability — the c132
redesign that replaced the cycle-14 4-row 28-button wall with a
two-tier nav) inside the Explore step. Topic exploration,
comparison, inference, and validation all live as tabs under
Explore.

## 1. What The App Is Not

The public web app is **not** a research dashboard, **not** a blog,
**not** a hero-first marketing site, and **not** a flat catalogue of
charts. The reset of the project explicitly rejected those formats
because they encouraged the wrong reading: visitors saw colourful
charts before they understood what the charts meant.

The accepted design is a **navigable scientific workspace** organised
around five top-level pages (Overview · Methodology · Databases ·
Workspace · Benchmarks).

## 2. Top-Level Information Architecture

The app ships **five** top-level pages, mounted at:

| # | Page | Route | Source of truth |
|---|---|---|---|
| 1 | Overview | `/` | `frontend/src/pages/Overview.tsx` |
| 2 | Methodology | `/methodology` (with 4 sub-pages) | `frontend/src/pages/Methodology.tsx` |
| 3 | Databases | `/databases` | `frontend/src/pages/Databases.tsx` |
| 4 | Workspace | `/workspace` (with 28 tabs in 6 phases) | `frontend/src/pages/Workspace.tsx` |
| 5 | Benchmarks | `/benchmarks` | `frontend/src/pages/Benchmarks.tsx` |

(The earlier SVG in this section listed six tabs including a stand-alone
"Landing" and a stand-alone "Usage" — neither exists as a page in the
deployed app. Landing-style content lives at the top of Overview;
Usage instructions live in the README only.)

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 220" role="img" aria-label="Top-level pages of the web app">
  <style>
    .tab { fill: rgba(180,196,224,0.18); stroke: currentColor; stroke-width: 1.3; }
    .ttl { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 12.5px; font-weight: 600; fill: currentColor; }
    .txt { font-family: ui-sans-serif, system-ui, sans-serif; font-size: 11px; fill: currentColor; }
  </style>
  <rect class="tab" x="10"  y="20" width="140" height="180" rx="8"/>
  <text class="ttl" x="22" y="44">1. Overview /</text>
  <text class="txt" x="22" y="64">hero, hypothesis, KPIs,</text>
  <text class="txt" x="22" y="80">CTA to Workspace,</text>
  <text class="txt" x="22" y="100">paper / repo / ORCID</text>
  <text class="txt" x="22" y="116">links</text>
  <rect class="tab" x="160" y="20" width="140" height="180" rx="8"/>
  <text class="ttl" x="172" y="44">2. Methodology /m..</text>
  <text class="txt" x="172" y="64">theory, representations,</text>
  <text class="txt" x="172" y="80">pipeline, application</text>
  <text class="txt" x="172" y="100">— 4 sub-pages</text>
  <rect class="tab" x="310" y="20" width="140" height="180" rx="8"/>
  <text class="ttl" x="322" y="44">3. Databases /d..</text>
  <text class="txt" x="322" y="64">family selector,</text>
  <text class="txt" x="322" y="80">subset cards,</text>
  <text class="txt" x="322" y="100">provenance details</text>
  <rect class="tab" x="460" y="20" width="140" height="180" rx="8"/>
  <text class="ttl" x="472" y="44">4. Workspace /w..</text>
  <text class="txt" x="472" y="64">Data → Topics →</text>
  <text class="txt" x="472" y="80">Geometry → Drilldown</text>
  <text class="txt" x="472" y="100">→ Manipulate → Stability</text>
  <text class="txt" x="472" y="116">28 tabs in 6 phases</text>
  <rect class="tab" x="610" y="20" width="140" height="180" rx="8"/>
  <text class="ttl" x="622" y="44">5. Benchmarks /b..</text>
  <text class="txt" x="622" y="64">cross-method,</text>
  <text class="txt" x="622" y="80">cross-recipe,</text>
  <text class="txt" x="622" y="100">cross-dataset tables</text>
  <text class="txt" x="622" y="116">+ Bayesian forest</text>
</svg>
```

The header is persistent across all tabs and carries:

- project mark and title
- language toggle (`ES` / `EN`) backed by `react-i18next`
- theme toggle (light / dark) backed by Zustand
- an outbound link to the GitHub repository
- an outbound link to the canonical paper (A39 / HIDSAG)
- an outbound link to the author's ORCID

## 3. Page 1 — Overview (formerly "Landing")

> The deployed app consolidated the original "Landing" + "Overview"
> tabs into a single Overview page mounted at `/`. The text below
> describes the content originally split across both; today this all
> lives in `frontend/src/pages/Overview.tsx`.

A short page, not a blog. Its job is to:

- state the project hypothesis in one sentence
- show 3–4 compact KPIs (number of datasets, number of recipes,
  number of validated subsets, footprint of public assets)
- offer two clear calls to action: *Start exploring the Workspace* and
  *Read the methodology*
- list the canonical citations once

The Landing tab does **not** display any topic chart or evidence panel.
That is the job of subsequent tabs.

## 4. Page 2 — Methodology

> The deployed app moved the methodological content from the old
> "Overview" tab into a dedicated `/methodology` page with 4 sub-pages
> (Theory · Representations · Pipeline · Application). Source:
> `frontend/src/pages/Methodology.tsx` + `pages/methodology/*.tsx`.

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

## 5. Page 3 — Databases (formerly "Datasets")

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

## 6. Page 4 — Workspace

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

## 7. Page 5 — Benchmarks

Cross-cutting comparison surface that aggregates results across the
selected interactive subsets:

- a filterable table: rows are `(dataset, recipe, K)`, columns are
  metrics (topic stability, supervised accuracy / F1 / MAE / RMSE,
  per-topic dispersion)
- per-row link back to the Workspace view that produced the metric
- a download button to export the visible table as CSV

This tab is consumed by readers who want to see the *evidence
landscape* before drilling into a specific subset.

## 8. (Removed) Usage tab — README-only

> The deployed app does not have a "Usage" tab. Setup / reproduction
> instructions live in [README.md](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/README.md)
> and in `runbooks/`. The text below describes the content that was
> originally proposed for a sixth tab; it is preserved here for
> historical reference.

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

Heavy data lives in typed payload loaders under `frontend/src/api/client.ts`,
fetched on tab transitions and cached for the session.

## 11. Component Split (Shipped)

The 2000+ line `frontend/src/App.tsx` monolith was decomposed during
cycles 70–322. As of cycle 322 the file is **56 lines** (router +
suspense shell). The shipped shape:

```
frontend/src/
├── main.tsx                       # bootstrap
├── App.tsx                        # 56-line router + Suspense shell
├── pages/
│   ├── overview/                  # 6 lazy subtab pages
│   │   ├── HeadlineNumbers.tsx
│   │   ├── FindingsCarousel.tsx
│   │   ├── HighlightStrip.tsx
│   │   └── …
│   ├── methodology/               # Pipeline, Theory, Representations,
│   │   │                          #   Application, Crosswalk, Papers
│   ├── workspace/                 # subset selector + lazy step tabs
│   │   ├── tabs/                  # 28 React.lazy + Suspense tabs
│   │   │   ├── RawTab.tsx
│   │   │   ├── BandMaskTab.tsx
│   │   │   ├── TopicsTab.tsx
│   │   │   ├── NeuralTopicComparisonTab.tsx
│   │   │   ├── StabilityTab.tsx
│   │   │   ├── RoutedTab.tsx
│   │   │   ├── UnmixingTab.tsx
│   │   │   ├── UsgsTab.tsx
│   │   │   └── …                  # 28 in total
│   │   ├── components/            # shared workspace UI
│   │   ├── state/                 # XState v5 workspace machine
│   │   └── helpers/
│   └── benchmarks/                # 6 lazy benchmark tab clusters
├── components/
│   ├── plots/                     # InteractiveLinePlot, Heatmap, deck.gl
│   ├── methodology/               # MethodologyCard, Crosswalk row
│   └── …
├── api/
│   └── client.ts                  # typed payload loaders, per-family
│                                  #   modules (bandmask, eda, hidsag,
│                                  #   routed, rate-distortion,
│                                  #   lda-sweep)
├── i18n/
│   ├── i18n.ts
│   └── locales/{en,es}/*.json
├── stores/                        # Zustand
└── styles/                        # Tailwind v4 + theme tokens
```

Key shipped properties:

- **28 workspace tabs** are loaded via `React.lazy` + `<Suspense>`
  fallback, so the initial workspace bundle stays under the
  per-bundle code-splitting target.
- **Benchmarks** is split into 6 lazy tab clusters.
- **Typed payload loaders** sit in `api/client.ts` and per-family
  modules; tabs do not perform raw `fetch` calls.
- **State machine**: the workspace step controller is an XState v5
  machine in `pages/workspace/state/`. The Zustand store holds
  cross-tab selections (language, theme, subset, workflow step,
  dataset / sample / topic IDs, transient UI state).
- **Internationalisation** is implemented via `react-i18next` with
  EN / ES locale JSON in `i18n/locales/`.
- **Theme** (dark / light) is controlled by Tailwind v4 token files
  in `styles/`.

The component split is no longer in flight — subsequent cycles refine
content density and add evidence anchors rather than further
decomposing the routing layer.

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

## 13. Production Status — 2026-05-14

The web app is deployed at https://lda-hsi.fasl-work.com on the
Hetzner VPS via `deploy/update.sh`. Current state:

- **Frontend stack**: Vite 6 + React 19 + TypeScript strict +
  Tailwind v4 + react-i18next + TanStack Query v5 + Zustand +
  XState v5
- **Defaults**: English (`<html lang="en">`, `fallbackLng: 'en'`);
  language switcher offers EN ⇄ ES
- **Pages live**: Overview · Methodology (Theory · Representations
  · Pipeline · Application) · Databases · Workspace · Benchmarks
- **Workspace surfaces live**: a 4-stage picker (Family → Subset →
  Representation → Explore) followed by a 27-tab Explore step
  grouped into 4 categories:
  - **Raw data** (4 tabs) — `raw` (class distribution + spectral
    envelopes + false-colour band picker with 4 presets, c100),
    `browser` (8000-line spectral browser canvas),
    `routed` (topic-routed classifier ranking)
  - **Topic model** (7 tabs) — `topics` (LDAvis intertopic +
    spectral profiles + topic↔topic similarity graph with threshold
    slider, c105), `topiclabel` (P(label|topic) heatmap +
    P(topic|label) inverse toggle, c104; docs-per-topic; KL),
    `raster` (dominant-topic map + 2nd-topic compare overlay +
    Pairwise overlap card, c103), `embed3d` (θ-PCA 3D),
    `repfit` (representation-fit 3D), `compare3d` (multi-method 3D
    comparator), `recipes` (V1..V12 × scheme × Q corpus-construction
    explorer, c102)
  - **Spatial geometry** (3 tabs) — `spatial` (Moran's I + Geary's
    C + Felzenszwalb groupings + full-pixel refit card),
    `agreement` (8×8 ARI/NMI/V cross-method matrix + narratives),
    `supertopics` (cross-scene hierarchical clustering at
    K_super ∈ {4,6,8,10,12})
  - **Diagnostics** (13 tabs) — `interpret`, `applydoc` (c101 —
    Apply-to-document drill-in: DocPicker + DocDetailPanel +
    PerTopicLabelBars), `anomaly`, `neural`, `gating`, `llm`,
    `probe`, `robust` (Q-sensitivity + cross-scene transfer),
    `qkexplore` (c107 — K-sweep over K ∈ {4,6,8,10,12,16} with
    perplexity / topic-diversity / matched-cosine curves),
    `stability` (9-method seed-stability ladder, K-sensitivity,
    per-topic matched cosine), `deep` (deep-latents seed grid),
    `unmixing` (NFINDR + ATGP endmembers), `usgs` (top-N USGS
    library matches per topic), `metrics` (rate-distortion + MI)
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
- **Smoke harness** (`scripts/smoke.{sh,ps1}`): 109 GET endpoints
  return 200, **plus** four content assertions on the SPA shell
  added in cycle 108: body length ≥ 500 chars; body contains
  `<div id="root"`; body contains `<script type="module"
  src="...">`; the entry chunk (or any modulepreload chunk)
  contains a `cycle N` version marker. The content assertions
  close the empty-body deploy class that escaped in cycles 99-101
  (xstate matching bug shipped to prod with smoke 84/84 green).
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
  <text class="sub" x="410" y="346" text-anchor="middle">smoke harness exercises every endpoint on every deploy (109/109)</text>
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

## 13.2 Cycles 64-108 — Workspace expansion + Step-3..8 closure

Between cycles 64 and 108 the Workspace grew from a 14-surface
explorer into a 27-tab analytical lab and closed every step of the
`web-app-spec.md` flow. Highlights:

- **c64-79 — Workspace becomes a 16-tab lab.** HIDSAG Explorer
  (c70); representation picker → RepresentationFitTab driven by
  `/api/representations/{rep}/{scene}` (c71); version banner in
  footer via `lib/version.ts` (c71b); Unmixing (c73); Interpretability
  cards (c74); Anomaly (c75); Spatial (c76); Cross-method agreement
  (c77); LLM tea-leaves + Linear probe (c78); Robustness with
  quantization + transfer (c79); multi-method 3D comparator (c72).
- **c80-86 — EN-default language + Methodology rewrites + 14
  cycles ES→EN sweep** across Workspace, Benchmarks, Databases,
  Overview and the three Methodology pages.
- **c87-90 — Neural topic comparison N=5 multi-seed** (c87),
  Gating (c88), SpatialFullCard with full-pixel refit (c89), Super-
  topics with cross-scene clustering K_super ∈ {4,6,8,10,12} (c90).
- **c91-96 — Cross-tab `selectedTopic` shared state.** Topic
  selection now persists across every topic-aware tab (c91);
  TopicContextStrip with quick-jump buttons (c92); URL-shareable
  state `?family=&subset=&rep=&tab=&topic=` (c93); sticky tab nav
  (c94); coloured family headers in the rep picker (c95); TabFooter
  with wiki + source links per tab (c96).
- **c97-99 — Keyboard-first analytical lab.** SceneQuickSwitch
  chip bar at top of Explore (c97); Esc / `[` / `]` keyboard
  shortcuts (c98); floating `?` help overlay (c99).
- **c100 — FalseColorBandPicker** in Step 4 raw tab (3 R/G/B
  sliders + 4 presets: True colour 660/550/450, Vegetation NIR
  800/660/550, SWIR mineral 2200/1650/660, Water absorption
  1400/1900/2200). Renders 8000 stratified samples as 1×1 SVG
  rects coloured by per-channel normalised RGB.
- **c101 — ApplyToDocumentTab** (new `applydoc` tab) closes Step 7
  of the spec entirely. Uses `interpretabilityDocumentCards`
  (120 sample docs with `theta_full[K]`, dominant topic, label_id,
  label_name). `useMemoMarginal` averages θ → scene marginal θ̄.
  DocPicker filters by topic / label with sortable table;
  DocDetailPanel shows 4 stat tiles + ranked θ vs marginal ratio
  (green ≥2×, red ≤0.5×) + top-words + PerTopicLabelBars
  visualising P(label | dominant_topic) with the doc's own label
  starred.
- **c102 — RecipesTab** (new `recipes` tab) closes Step 4
  corpus-construction. 3 axis pickers (recipe V1..V12, scheme
  ∈ {uniform, quantile, lloyd_max}, Q ∈ {8, 16, 32}) with
  availability chips; on combo select queries
  `/api/wordifications/{scene}/{recipe}/{scheme}/{q}` and renders
  D / B / V_full / V_actual / corpus entropy / doc-length
  distribution / top-10 tokens with `p_global`. Honest disclaimer:
  topic-models are precomputed only for canonical V1/uniform/Q=8.
- **c103 — 2nd-topic compare overlay** on Step 5 dominant-topic
  raster. New "Compare with" chip-row + optional `compareTopic`
  prop in `DominantTopicRaster`; pixels matching either primary or
  compare topic stay at full alpha, others dim. Pairwise overlap
  card shows |A| dominant count + %, |B| dominant count + %, and
  4-neighbor adjacency count proxying spatial confusability.
- **c104 — P(topic | label) inverse heatmap toggle** on Step 6.
  Forward/inverse direction toggle; inverse computes
  `P(t|L) = N_t · P(L|t) / Σ_t' N_t' · P(L|t')` client-side from
  the already-loaded `topic_to_data` (no new API). Labels on rows,
  topics on columns; same colour scale; click column = select
  topic.
- **c105 — Topic↔topic similarity graph overlay** on Step 6
  topics tab. Nodes positioned at the existing JS-MDS 2D
  coordinates; edges drawn between every (i, j) with cosine
  similarity = 1 − `topic_distance_cosine[i][j]` ≥ threshold
  (slider 0.30 → 0.95, default 0.70); edge width ∝ similarity,
  node area ∝ prevalence; side panel lists top-6 most-similar
  pairs with numeric similarity. Honest framing: the MDS coords
  *are* the force-directed layout; what is new is the explicit
  edge overlay and threshold control.
- **c106 — Per-recipe V1..V12 SVG schematics** in
  Methodology > Representations (new
  `frontend/src/components/methodology/RecipeSchematics.tsx`).
  Twelve ~130×78 px illustrations + captions sketching each
  recipe's tokenisation concept (histogram bars for V1, single
  capsule for V2, long token vector for V3, derivative wave for
  V4, curvature wave for V5, wavelet basis for V6, three valleys
  for V7, weighted basis spectra for V8, spatial segments for V9,
  grouped band rectangles for V10, spectrum → centroid for V11,
  GMM ellipses for V12).
- **c107 — K-sweep model-selection explorer** (new `qkexplore`
  tab) closes Step 8 to the extent the backend permits. Three
  SVG curves over `/api/lda-sweep/<scene>` for
  K ∈ {4, 6, 8, 10, 12, 16}: perplexity test mean ± std envelope;
  topic diversity (fraction of unique top-words across topics);
  matched cosine (seed-to-seed). Canonical K=12 highlighted with
  larger marker + accent-soft row in the per-K detail table.
  Honest copy: live refit per (Q, K) combo is not supported
  because it would require minutes of server compute; the tab
  exposes the offline-precomputed sweep, which is enough to
  support model-selection reasoning. Q sensitivity stays in the
  existing `robust` tab and is cross-linked.
- **c108 — Smoke harness SPA-shell + bundle assertions** in
  `scripts/smoke.{sh,ps1}`. After the 109-path status-code loop
  the harness now verifies: (1) `/` body length ≥ 500 chars,
  (2) body contains `<div id="root"`, (3) body contains
  `<script type="module" src="...">`, (4) the entry chunk (or
  any modulepreload chunk) contains a `cycle N` version marker.
  Closes the empty-body deploy blind-spot from cycles 99-101.
- **c116 — Topic-pair distinguishing words panel** on `topics`
  tab. Uses `TopicViews.topic_pair_log_odds` (typed in c112,
  precomputed by `build_topic_views.py` since cycle 14). When a
  primary topic A and a paired topic B are selected, renders two
  side-by-side ranked lists: tokens most characteristic of A over
  B (left) and B over A (right) with |log_odds| / max bars and
  the numeric log-odds. Complements c103's 2nd-topic compare
  overlay: c103 = "do A and B occupy the same pixels?" / c116 =
  "what distinguishes A from B in spectral vocabulary?".
- **c117 — LDA config + held-out perplexity badge** on `topics`
  tab. Compact always-visible row above the intertopic map showing
  `fit=sklearn.LatentDirichletAllocation online · α=0.45 · η=0.20 ·
  max_iter=60 · seed=42 · samples/class=220 · held-out perplexity
  124.715`. Reader can confirm the LDA hyperparameters without
  inspecting `/api/topic-views/<scene>` in dev tools. A "more"
  toggle expands an extra row with wordification +
  quantization_scale.
- **c119 — Top-N documents preview card** on `raster` tab. When a
  topic is selected, the card lists the top-8 labelled-pixel
  documents ranked by θ at that topic with (row, col) coordinate,
  a normalised θ bar, and label colour swatch + name. Uses
  `TopicToData.top_documents_per_topic` (typed in c112,
  precomputed by `build_topic_to_data.py` since cycle 14).
- **c120 — Client-side topic-routed-soft prediction**. For each
  doc in the c119 list, the frontend now computes
  `P(L|d) = Σ_k θ_d[k] · P(L|k)` using existing topic_to_data
  fields, displays a Δ badge when the top-1 prediction disagrees
  with the ground-truth label, and on row-click opens a panel
  with the top-5 sorted predictions (★ on top-1, ● on ground
  truth). No new API, no backend touch.
- **c121 — Per-pixel theta sidecar.** `build_topic_to_data.py`
  now writes a `(H, W, K)` float32 sidecar at
  `data/derived/topic_to_data/<scene>_theta_grid.bin` (168 KB
  Salinas-A to 18 MB Botswana; ~48 MB total). Sampled labelled
  pixels carry their fitted θ vector; all other pixels carry an
  all-zero sentinel vector. Required for c122 click-any-pixel.
- **c122 — Click-any-pixel pixel-detail panel** on `raster` tab.
  Lazy-fetches the c121 theta_grid sidecar via TanStack Query.
  On pixel-click renders a PixelDetailCard showing: (row, col)
  coordinates with dominant-topic chip, top-6 of θ as a ranked
  horizontal bar chart (each topic chip clickable to isolate
  that topic on the raster), top-3 topic-routed-soft prediction
  (using the c120 helper), sum-check at the top right. Pixels
  hitting the sentinel get a "No LDA fit at pixel (r, c)" message
  instead. This is the per-pixel inference that web-app-spec.md
  Step 7 asked for.
- **c127 — Band-mask canonical comparison** (post-processor +
  UI). New `build_band_mask_canonical_comparison.py` reads each
  cycle-126 (scene, mask) refit and compares it against the
  canonical no-mask fit: paired ARI of dominant-topic maps, swap
  rate under Hungarian topic-id alignment, mean and max KL on the
  per-topic label distribution. New endpoint
  `/api/band-masks/canonical-comparison`. Bandmask tab now shows
  a `BandMaskComparisonOverview` table at the top listing all 4
  masks for the current scene, and `BandMaskDetailCard` gains a
  "vs canonical fit" panel with the same metrics + Hungarian
  alignment chips (e.g. `t1→t7`, `t2→t3`). Empirical finding
  surfaced: KSC + Botswana paired ARI ≈ 0.01 under every mask
  (topic assignments not robust to band restriction); Salinas-A
  under SWIR-only reaches paired ARI = 0.77 (robust).
- **c126 — Band-mask refit sweep** (`bandmask` tab, the
  remaining Step 8 axis). New
  `build_band_masked_topic_models.py` runs four
  band-restricted canonical-K LDA refits per labelled scene:
  `vnir` (400-1100 nm), `swir` (1100-2500 nm), `no_water`
  (drop atmospheric water bands 1350-1430 + 1800-1950 + 2480-2500
  nm), `top_50_fisher` (top-50 bands by Fisher ratio from
  `interpretability/band_cards.json`). For every (scene, mask)
  the builder writes `summary.json` + the canonical
  `dominant_topic_map.bin` + `theta_grid.bin` sidecars under
  `data/derived/band_masks/<scene>/<mask>/`, plus a master
  `data/derived/band_masks/index.json`. New backend endpoints
  `/api/band-masks` + `/api/band-masks/<scene>/<mask>`. Frontend
  `bandmask` tab is a 4-card picker showing the masks with their
  `bands_kept/full`, K, perplexity, and ARI, plus a per-mask
  detail card with top-words (λ=0.5) and P(L|t) tables. Skip
  rule: any (scene, mask) with `n_bands_kept < 8` is skipped;
  Pavia U skips `swir` (no SWIR bands at 430-860 nm).
- **c123 — Spatial segmentation overlay panel** on `raw` tab.
  Closes web-app-spec.md Step 3 last partial. Picker offers
  off / Felzenszwalb / SLIC-500 / SLIC-2000 / Patch-7 / Patch-15.
  Backend layer mirrored 36 assignment binaries from
  `data/local/groupings/` to `data/derived/groupings/` so the
  FastAPI static-file route can serve them; frontend lazily
  fetches the per-method JSON summary + assignment binary on
  selection. Canvas raster renders each segment-id with a
  deterministic hue from a 32-bit Knuth hash; side panel lists
  n_groups, size quartiles, between/within variance ratio, ARI
  vs ground-truth, NMI vs ground-truth.

- **c148** (PR #431, deploy 2026-05-14) — header link to the
  `CAOS_LDA_HSI_Paper` manuscript repository added to the right of
  the existing GitHub (code) icon (`lucide-react` `FileText`).
  EN/ES i18n labels disambiguate "GitHub (code)" / "GitHub (código)"
  vs "Paper (manuscript)" / "Paper (manuscrito)". External-link
  cluster: ORCID + GitHub + Paper + fasl-work.com.

- **c177 + c178** (PRs #432 + #434, deploy 2026-05-14) —
  `TopicSpectrumComparison.tsx` component (380 LOC) added to the
  Workspace > Topics tab below the existing single-curve
  `TopicSpectrum`. Multi-select up to 4 topics via chip toggles;
  selected `phi_k(λ)` curves overlaid on a single SVG axis with
  11 annotated physical absorption / reflectance features (Fe-oxide
  480, chlorophyll 530/680, veg red-edge 720, leaf-water 970/1200,
  atm water 1400/1900, cellulose 2100, Al-OH/kaolinite 2200,
  calcite/Mg-OH 2340 nm); pairwise cosine-distance mini-table
  reading from the existing `topic_distance_cosine` field of
  `TopicViews` (no new endpoint, no new builder). Toggle to
  hide/show the physical-feature overlay; initial selection
  auto-populates from `selectedTopic` when set. The c178 hotfix
  resolves an `exactOptionalPropertyTypes:true` prod-build break
  by switching to conditional render when `selectedTopic === null`.
  Mirrors the paper's Suppl H `topic-spectra-contrast.pdf` and
  `topic-pairwise-distance.pdf` figures inside the interactive
  web surface.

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
| 70-79 (16-tab lab) | #257-#287 | HIDSAG / RepresentationFit / Unmixing / Interpret / Anomaly / Spatial / Agreement / LLM / Probe / Robustness / multi-method 3D |
| 80-86 (EN default) | #289-#307 | EN-default i18n sweep + Methodology Theory/Representations/Pipeline/Application rewrites |
| 87-90 (multi-seed + super-topics) | #309-#319 | Neural N=5 / Gating / SpatialFullCard / Super-topics |
| 91-96 (UX shareable) | #321-#333 | Cross-tab topic state / TopicContextStrip / URL state / sticky nav / coloured family headers / TabFooter |
| 97-99 (keyboard-first) | #335-#341 | SceneQuickSwitch / Esc-`[`-`]` shortcuts / `?` help overlay |
| 100 (false-color) | #345 | FalseColorBandPicker on Step 4 raw + 4 presets |
| 101 (apply-to-doc) | #348 | ApplyToDocumentTab + DocPicker + DocDetailPanel + PerTopicLabelBars — Step 7 closed |
| 102 (recipes) | #354 | RecipesTab — V1..V12 × scheme × Q corpus-construction explorer |
| 103 (compare overlay) | #357 | 2nd-topic compare overlay + Pairwise overlap card on Step 5 |
| 104 (inverse heatmap) | #360 | P(topic\|label) inverse toggle on Step 6 topic-label tab |
| 105 (topic graph) | #363 | TopicGraph similarity overlay + threshold slider on Step 6 topics tab |
| 106 (recipe schematics) | #366 | 12 SVG schematics in Methodology > Representations |
| 107 (K-sweep) | #369 | QKExploreTab — `/api/lda-sweep` browse-only model-selection |
| 108 (smoke shell) | #372 | smoke harness adds SPA shell + entry-chunk content assertions |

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
