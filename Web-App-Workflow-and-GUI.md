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
- **Smoke harness**: 85/85 GET endpoints return 200; runs as part
  of every deploy
- **systemd unit**: `fasl-lda-hsi.service`, RSS ~60 MB
- **Deploy cadence**: every cycle's PR `develop → main` triggers a
  manual `bash deploy/update.sh` over SSH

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
