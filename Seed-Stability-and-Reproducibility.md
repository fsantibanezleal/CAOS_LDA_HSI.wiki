# Seed Stability and Reproducibility

This page is the formal companion to the **B-6 axis** of the
multi-axis Addendum B framework. It documents how the project
quantifies the reproducibility of every learned `K`-dimensional
representation across pseudo-random initialisations.

The methodological position is straightforward. Any topic model or
deep encoder is a function of (a) the data, (b) the algorithm, and
(c) the seed. Two of those are fixed by design. The seed is the
remaining degree of freedom, and a representation that is genuinely
reproducible should be **invariant up to permutation and rotation**
of the latent axes when the seed changes. Quantifying that
invariance is the question of this page.

Three independent measurement frameworks are used:

1. **Hungarian-matched cosine** (LDA topic basis, [B-6 § 3](#1-the-question-a-topic-model-can-be-asked-about-stability))
2. **Pairwise cluster ARI of K-means(latent)** (deep methods, [§ 3](#3-pairwise-cluster-ari))
3. **Procrustes distance** between centred latent matrices (deep methods, [§ 4](#4-procrustes-distance))

The three converge on a consistent ranking across the nine
representations the project ships:
**PCA = ICA (deterministic) > LDA > NMF > CAE-2D > CAE-1D > CAE-3D > dense-AE > β-VAE**.

## 1. The Question A Topic Model Can Be Asked About Stability

When a topic model is refit with a fresh seed, the topic indices
permute (topic 3 of seed 0 might be topic 7 of seed 1) and the
topic vectors `φ_k` may rotate within the simplex. A scientifically
useful stability measure must be invariant to both transformations.

The classical solution is the **Hungarian assignment**: solve the
linear-assignment problem that pairs the topics of seed `a` with
the topics of seed `b` so that the **cosine similarity between
matched `(φ_k^a, φ_{π(k)}^b)` pairs is maximised**:

```
match(a, b) = argmax_{π ∈ S_K} (1/K) Σ_k cos(φ_k^a, φ_{π(k)}^b)
```

The matched cosine is the average of those K cosines. For a stable
fit, every seed pair should produce a matched cosine close to 1.0.
This is the
[Greene-O'Callaghan-Cunningham 2014](References#3-lda--topic-modelling-foundations)
protocol used in the project (*How Many Topics? Stability Analysis
for Topic Models*, ECML-PKDD 2014, LNCS 8724, 498–513,
[doi:10.1007/978-3-662-44848-9_32](https://doi.org/10.1007/978-3-662-44848-9_32)).

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 240" role="img" aria-label="Hungarian topic matching">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .topa { fill: rgba(31,119,180,0.18); stroke: rgba(31,119,180,1); stroke-width: 1.2; rx: 3; }
    .topb { fill: rgba(214,39,40,0.18); stroke: rgba(214,39,40,1); stroke-width: 1.2; rx: 3; }
    .lnk { stroke: currentColor; stroke-width: 1; opacity: 0.4; }
    .mat { stroke: rgba(40,160,80,1); stroke-width: 1.6; }
  </style>
  <text class="ttl" x="380" y="20" text-anchor="middle">Hungarian assignment between seed-a and seed-b topics (K=4 illustration)</text>
  <g transform="translate(40,40)">
    <text class="lbl" x="0" y="-5">Seed a</text>
    <rect class="topa" x="0"  y="10" width="80" height="34"/>
    <text class="sub" x="40" y="32" text-anchor="middle">φ₁ᵃ</text>
    <rect class="topa" x="0"  y="50" width="80" height="34"/>
    <text class="sub" x="40" y="72" text-anchor="middle">φ₂ᵃ</text>
    <rect class="topa" x="0"  y="90" width="80" height="34"/>
    <text class="sub" x="40" y="112" text-anchor="middle">φ₃ᵃ</text>
    <rect class="topa" x="0"  y="130" width="80" height="34"/>
    <text class="sub" x="40" y="152" text-anchor="middle">φ₄ᵃ</text>

    <text class="lbl" x="600" y="-5" text-anchor="end">Seed b</text>
    <rect class="topb" x="540" y="10" width="80" height="34"/>
    <text class="sub" x="580" y="32" text-anchor="middle">φ₁ᵇ</text>
    <rect class="topb" x="540" y="50" width="80" height="34"/>
    <text class="sub" x="580" y="72" text-anchor="middle">φ₂ᵇ</text>
    <rect class="topb" x="540" y="90" width="80" height="34"/>
    <text class="sub" x="580" y="112" text-anchor="middle">φ₃ᵇ</text>
    <rect class="topb" x="540" y="130" width="80" height="34"/>
    <text class="sub" x="580" y="152" text-anchor="middle">φ₄ᵇ</text>

    <!-- Cost graph (faint = low cosine, bright = high cosine) -->
    <line class="lnk" x1="80" y1="27"  x2="540" y2="27"/>
    <line class="lnk" x1="80" y1="27"  x2="540" y2="67"/>
    <line class="lnk" x1="80" y1="27"  x2="540" y2="107"/>
    <line class="lnk" x1="80" y1="27"  x2="540" y2="147"/>
    <line class="lnk" x1="80" y1="67"  x2="540" y2="27"/>
    <line class="lnk" x1="80" y1="67"  x2="540" y2="67"/>
    <line class="lnk" x1="80" y1="67"  x2="540" y2="107"/>
    <line class="lnk" x1="80" y1="67"  x2="540" y2="147"/>
    <line class="lnk" x1="80" y1="107" x2="540" y2="27"/>
    <line class="lnk" x1="80" y1="107" x2="540" y2="67"/>
    <line class="lnk" x1="80" y1="107" x2="540" y2="107"/>
    <line class="lnk" x1="80" y1="107" x2="540" y2="147"/>
    <line class="lnk" x1="80" y1="147" x2="540" y2="27"/>
    <line class="lnk" x1="80" y1="147" x2="540" y2="67"/>
    <line class="lnk" x1="80" y1="147" x2="540" y2="107"/>
    <line class="lnk" x1="80" y1="147" x2="540" y2="147"/>
    <!-- Hungarian solution highlighted -->
    <line class="mat" x1="80" y1="27"  x2="540" y2="107"/>
    <line class="mat" x1="80" y1="67"  x2="540" y2="27"/>
    <line class="mat" x1="80" y1="107" x2="540" y2="147"/>
    <line class="mat" x1="80" y1="147" x2="540" y2="67"/>

    <text class="sub" x="310" y="180" text-anchor="middle">Bold edges = optimal assignment (max sum of cosines)</text>
  </g>
</svg>
```

The Hungarian algorithm runs in `O(K³)`. For `K ≤ 32` (the largest
latent the project ever fits) the cost is negligible. The
implementation uses
[`scipy.optimize.linear_sum_assignment`](References) which is the
fast Munkres variant.

Hungarian-matched cosine is the **canonical stability measure for
LDA** in the project. It maps directly to the master-plan B-6 axis.

## 2. Why Hungarian Doesn't Work For Deep Latents

Deep encoders produce latents `z ∈ R^K` that have neither the
simplex structure of LDA (`Σ_k z_k = 1`) nor a natural "axis"
interpretation. Two CAE-1D fits at different seeds may converge on
**equivalent latent geometries** that differ by a rotation,
reflection, or non-axis-aligned linear map. Hungarian assignment
between axes would call them inconsistent even when the underlying
representation is the same.

The two right things to do for deep latents are:

- Quantify **what the latent is for** (downstream cluster ARI), or
- Quantify **how much the latent itself moves** (Procrustes
  distance after rotation alignment).

Both are computed by the project for every seed-pair on every
labelled scene.

## 3. Pairwise Cluster ARI

For each scene and method, the seed-pair stability matrix is

```
ARI(i, j) = AdjustedRandIndex( KMeans(z_i).labels_,
                                KMeans(z_j).labels_ )
```

where `z_i, z_j` are the latents produced by training the same
method with two different torch seeds. K-means is fit with the
**number of clusters equal to the ground-truth class count of the
scene** (so the comparison is anchored to the true class structure).

The interpretation of cluster ARI is operational:

- ARI = 1.0 → the two seeds produce latents that K-means partitions
  identically.
- ARI = 0.0 → the two seeds produce K-means partitions no better
  than random.
- Negative ARI → the two seeds anti-correlate (rare in practice,
  corresponds to mode flips like the β-VAE posterior collapse).

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 320" role="img" aria-label="seed-pair ARI matrix illustration">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .ax  { fill: none; stroke: currentColor; stroke-width: 1; }
  </style>
  <text class="ttl" x="360" y="22" text-anchor="middle">Seed-pair cluster ARI matrix (illustrative N=7)</text>

  <g transform="translate(80,50)">
    <!-- LDA matrix - all close to 1.0 -->
    <text class="lbl" x="105" y="-8" text-anchor="middle">LDA</text>
    <text class="sub" x="105" y="220" text-anchor="middle">off-diag mean ≈ 0.98</text>
    <g>
      <rect x="0"   y="0"  width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="30"  y="0"  width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="60"  y="0"  width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="90"  y="0"  width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="120" y="0"  width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="150" y="0"  width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="180" y="0"  width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="0"   y="30" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="30"  y="30" width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="60"  y="30" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="90"  y="30" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="120" y="30" width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="150" y="30" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="180" y="30" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="0"   y="60" width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="30"  y="60" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="60"  y="60" width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="90"  y="60" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="120" y="60" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="150" y="60" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="180" y="60" width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="0"   y="90" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="30"  y="90" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="60"  y="90" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="90"  y="90" width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="120" y="90" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="150" y="90" width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="180" y="90" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="0"   y="120" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="30"  y="120" width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="60"  y="120" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="90"  y="120" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="120" y="120" width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="150" y="120" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="180" y="120" width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="0"   y="150" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="30"  y="150" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="60"  y="150" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="90"  y="150" width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="120" y="150" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="150" y="150" width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="180" y="150" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="0"   y="180" width="30" height="30" fill="rgb(85,85,205)"/>
      <rect x="30"  y="180" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="60"  y="180" width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="90"  y="180" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="120" y="180" width="30" height="30" fill="rgb(80,80,200)"/>
      <rect x="150" y="180" width="30" height="30" fill="rgb(95,95,210)"/>
      <rect x="180" y="180" width="30" height="30" fill="rgb(35,35,180)"/>
    </g>
  </g>

  <g transform="translate(360,50)">
    <text class="lbl" x="105" y="-8" text-anchor="middle">β-VAE</text>
    <text class="sub" x="105" y="220" text-anchor="middle">off-diag mean ≈ 0.27 (KL collapse)</text>
    <g>
      <rect x="0"   y="0"   width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="30"  y="0"   width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="60"  y="0"   width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="90"  y="0"   width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="120" y="0"   width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="150" y="0"   width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="180" y="0"   width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="0"   y="30"  width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="30"  y="30"  width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="60"  y="30"  width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="90"  y="30"  width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="120" y="30"  width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="150" y="30"  width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="180" y="30"  width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="0"   y="60"  width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="30"  y="60"  width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="60"  y="60"  width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="90"  y="60"  width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="120" y="60"  width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="150" y="60"  width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="180" y="60"  width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="0"   y="90"  width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="30"  y="90"  width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="60"  y="90"  width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="90"  y="90"  width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="120" y="90"  width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="150" y="90"  width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="180" y="90"  width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="0"   y="120" width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="30"  y="120" width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="60"  y="120" width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="90"  y="120" width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="120" y="120" width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="150" y="120" width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="180" y="120" width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="0"   y="150" width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="30"  y="150" width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="60"  y="150" width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="90"  y="150" width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="120" y="150" width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="150" y="150" width="30" height="30" fill="rgb(35,35,180)"/>
      <rect x="180" y="150" width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="0"   y="180" width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="30"  y="180" width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="60"  y="180" width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="90"  y="180" width="30" height="30" fill="rgb(180,80,80)"/>
      <rect x="120" y="180" width="30" height="30" fill="rgb(150,100,100)"/>
      <rect x="150" y="180" width="30" height="30" fill="rgb(220,160,160)"/>
      <rect x="180" y="180" width="30" height="30" fill="rgb(35,35,180)"/>
    </g>
  </g>
</svg>
```

The K-means step is fixed by `random_state=42` and `n_init=10` so
the variance in the matrix comes entirely from the seed-induced
variance in the latent itself.

## 4. Procrustes Distance

A second, more direct quantification of latent stability is the
Procrustes problem. Given two centred latent matrices `Z_a, Z_b ∈
R^{N × K}` from two seeds, find the orthogonal matrix `R ∈ R^{K × K}`
that aligns them:

```
R* = argmin_{R ∈ O(K)}  ‖ Z_a R − Z_b ‖_F²
```

The closed-form solution is `R* = U V^T` where `Z_a^T Z_b = U Σ V^T`
is the SVD. The aligned residual

```
d_proc(a, b) = ‖ Z_a R* − Z_b ‖_F  /  ‖ Z_b ‖_F
```

is the **Procrustes distance**. It measures how much `Z_a` differs
from `Z_b` *after the best possible orthogonal rotation*. A value
of 0 means the two latents are equivalent up to rotation; a value
of `√2` means they are uncorrelated.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 220" role="img" aria-label="Procrustes alignment">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .ax  { fill: none; stroke: currentColor; stroke-width: 1; }
    .pt1 { fill: rgba(31,119,180,0.7); }
    .pt2 { fill: rgba(214,39,40,0.7); }
  </style>
  <text class="ttl" x="360" y="22" text-anchor="middle">Procrustes alignment of two latent embeddings (K=2 illustration)</text>

  <g transform="translate(40,50)">
    <text class="lbl" x="80" y="-5" text-anchor="middle">Before alignment</text>
    <line class="ax" x1="0" y1="60" x2="160" y2="60"/>
    <line class="ax" x1="80" y1="0" x2="80" y2="120"/>
    <!-- Cluster 1 (seed a) -->
    <circle class="pt1" cx="40"  cy="40" r="3"/>
    <circle class="pt1" cx="50"  cy="35" r="3"/>
    <circle class="pt1" cx="55"  cy="50" r="3"/>
    <circle class="pt1" cx="120" cy="80" r="3"/>
    <circle class="pt1" cx="130" cy="85" r="3"/>
    <!-- Same data, seed b - rotated 90 deg -->
    <circle class="pt2" cx="120" cy="40" r="3"/>
    <circle class="pt2" cx="125" cy="50" r="3"/>
    <circle class="pt2" cx="110" cy="55" r="3"/>
    <circle class="pt2" cx="40"  cy="80" r="3"/>
    <circle class="pt2" cx="50"  cy="85" r="3"/>
    <text class="sub" x="80" y="140" text-anchor="middle">Cluster centroids match;</text>
    <text class="sub" x="80" y="155" text-anchor="middle">axes rotated.</text>
  </g>

  <g transform="translate(280,50)">
    <text class="lbl" x="80" y="-5" text-anchor="middle">After R* = UVᵀ</text>
    <line class="ax" x1="0" y1="60" x2="160" y2="60"/>
    <line class="ax" x1="80" y1="0" x2="80" y2="120"/>
    <circle class="pt1" cx="40"  cy="40" r="3"/>
    <circle class="pt1" cx="50"  cy="35" r="3"/>
    <circle class="pt1" cx="55"  cy="50" r="3"/>
    <circle class="pt1" cx="120" cy="80" r="3"/>
    <circle class="pt1" cx="130" cy="85" r="3"/>
    <circle class="pt2" cx="42"  cy="42" r="3"/>
    <circle class="pt2" cx="51"  cy="37" r="3"/>
    <circle class="pt2" cx="56"  cy="48" r="3"/>
    <circle class="pt2" cx="118" cy="78" r="3"/>
    <circle class="pt2" cx="128" cy="83" r="3"/>
    <text class="sub" x="80" y="140" text-anchor="middle">d_proc small ≈ 0.</text>
  </g>

  <g transform="translate(520,50)">
    <text class="lbl" x="80" y="-5" text-anchor="middle">Genuinely different latents</text>
    <line class="ax" x1="0" y1="60" x2="160" y2="60"/>
    <line class="ax" x1="80" y1="0" x2="80" y2="120"/>
    <circle class="pt1" cx="40"  cy="40" r="3"/>
    <circle class="pt1" cx="50"  cy="35" r="3"/>
    <circle class="pt1" cx="55"  cy="50" r="3"/>
    <circle class="pt1" cx="120" cy="80" r="3"/>
    <circle class="pt1" cx="130" cy="85" r="3"/>
    <circle class="pt2" cx="80"  cy="60" r="3"/>
    <circle class="pt2" cx="78"  cy="65" r="3"/>
    <circle class="pt2" cx="82"  cy="55" r="3"/>
    <circle class="pt2" cx="76"  cy="62" r="3"/>
    <circle class="pt2" cx="84"  cy="58" r="3"/>
    <text class="sub" x="80" y="140" text-anchor="middle">d_proc ≈ √2 (collapse).</text>
  </g>
</svg>
```

The implementation uses
[`scipy.linalg.orthogonal_procrustes`](References).

## 5. The Nine-Method Stability Ladder

The full nine-method × six-scene matrix at the canonical N=7 seed
budget and `K=8`:

| Scene | PCA | NMF | ICA | dense-AE | CAE-1D | β-VAE | CAE-2D | CAE-3D | LDA |
|---|---|---|---|---|---|---|---|---|---|
| Indian Pines | 1.000 | 0.803 | 1.000 | 0.651 | 0.813 | 0.413 | 0.850 | 0.605 | 0.980 |
| Salinas | 1.000 | 0.914 | 1.000 | 0.857 | 0.894 | 0.863 | 0.933 | 0.777 | 0.979 |
| Salinas-A | 1.000 | 1.000 | 1.000 | 0.981 | 0.971 | 0.890 | 0.974 | 0.953 | 0.985 |
| Pavia U | 1.000 | 0.944 | 1.000 | 0.758 | 0.893 | 0.732 | 0.896 | 0.866 | 0.958 |
| KSC | 1.000 | 0.986 | 1.000 | 0.651 | 0.740 | 0.534 | 0.849 | 0.822 | 0.967 |
| Botswana | 1.000 | 0.673 | 1.000 | 0.494 | 0.759 | 0.183 | 0.708 | 0.586 | 0.978 |

Read the table left-to-right by stability:

- **PCA, ICA**: deterministic on these inputs (the `random_state`
  only affects internal SVD ties that resolve identically). Off-diag
  ARI is exactly 1.0 in every cell. PCA / ICA are the **stability
  ceiling** of the project.
- **NMF**: stochastic via the `nndsvdar` initialisation. Mostly
  stable (≥ 0.94 on 5/6 scenes) but **Botswana drops to 0.673**.
  The NNDSVD random-row randomiser is sensitive to small data
  whose Frobenius norm is dominated by a few components.
- **LDA**: stochastic via the variational EM seed. Off-diag mean
  in `[0.958, 0.985]` across all scenes — the most stable model
  with non-trivial intrinsic stochasticity.
- **CAE-2D**: spatial-context regularises the encoder against
  initialisation drift. Range `[0.708, 0.974]`.
- **CAE-1D**: per-pixel encoder. Range `[0.740, 0.971]`.
- **CAE-3D**: lower than CAE-2D because the centre-pixel-anchor
  decoder is a low-information target (see
  [Deep Representations § 5](Deep-Representations#5-cae-3d-spectral-spatial-3d-autoencoder)).
- **dense-AE**: sklearn `MLPRegressor` with ReLU and a hard
  bottleneck. The most variable classical method — an Indian Pines
  K=4 fit collapses to ARI = 0.0 on some seed pairs.
- **β-VAE**: the **least stable** method in the project. Botswana
  off-diag mean of 0.183 (N=7) or 0.266 (N=15) is the lowest cell
  in the entire matrix. KL stochasticity plus the reparameterisation
  noise amplify variance across seeds.

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 380" role="img" aria-label="9-method stability ladder">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .ax  { fill: none; stroke: currentColor; stroke-width: 1; }
    .gd  { fill: none; stroke: currentColor; stroke-width: 0.5; opacity: 0.25; }
  </style>
  <text class="ttl" x="380" y="22" text-anchor="middle">Nine-method stability ladder — off-diag cluster ARI averaged across 6 scenes</text>

  <g transform="translate(120,60)">
    <line class="ax" x1="0" y1="280" x2="540" y2="280"/>
    <line class="ax" x1="0" y1="0"   x2="0"   y2="280"/>
    <line class="gd" x1="0" y1="56"  x2="540" y2="56"/>
    <line class="gd" x1="0" y1="112" x2="540" y2="112"/>
    <line class="gd" x1="0" y1="168" x2="540" y2="168"/>
    <line class="gd" x1="0" y1="224" x2="540" y2="224"/>
    <text class="sub" x="-10" y="284" text-anchor="end">0.0</text>
    <text class="sub" x="-10" y="228" text-anchor="end">0.2</text>
    <text class="sub" x="-10" y="172" text-anchor="end">0.4</text>
    <text class="sub" x="-10" y="116" text-anchor="end">0.6</text>
    <text class="sub" x="-10" y="60"  text-anchor="end">0.8</text>
    <text class="sub" x="-10" y="4"   text-anchor="end">1.0</text>

    <!-- Bars: PCA 1.000, ICA 1.000, LDA 0.974, NMF 0.886, CAE-2D 0.875, CAE-1D 0.845, CAE-3D 0.768, dense-AE 0.732, beta-VAE 0.602 -->
    <rect x="20"  y="0"    width="40" height="280" fill="rgba(40,160,80,0.85)"/>
    <rect x="80"  y="0"    width="40" height="280" fill="rgba(40,160,80,0.85)"/>
    <rect x="140" y="7"    width="40" height="273" fill="rgba(31,119,180,0.85)"/>
    <rect x="200" y="32"   width="40" height="248" fill="rgba(31,119,180,0.6)"/>
    <rect x="260" y="35"   width="40" height="245" fill="rgba(255,127,14,0.6)"/>
    <rect x="320" y="43"   width="40" height="237" fill="rgba(255,127,14,0.55)"/>
    <rect x="380" y="65"   width="40" height="215" fill="rgba(255,127,14,0.45)"/>
    <rect x="440" y="75"   width="40" height="205" fill="rgba(140,86,75,0.55)"/>
    <rect x="500" y="111"  width="40" height="169" fill="rgba(214,39,40,0.65)"/>

    <text class="lbl" x="40" y="300" text-anchor="middle">PCA</text>
    <text class="sub" x="40" y="315" text-anchor="middle">1.000</text>
    <text class="lbl" x="100" y="300" text-anchor="middle">ICA</text>
    <text class="sub" x="100" y="315" text-anchor="middle">1.000</text>
    <text class="lbl" x="160" y="300" text-anchor="middle">LDA</text>
    <text class="sub" x="160" y="315" text-anchor="middle">0.974</text>
    <text class="lbl" x="220" y="300" text-anchor="middle">NMF</text>
    <text class="sub" x="220" y="315" text-anchor="middle">0.886</text>
    <text class="lbl" x="280" y="300" text-anchor="middle">CAE-2D</text>
    <text class="sub" x="280" y="315" text-anchor="middle">0.875</text>
    <text class="lbl" x="340" y="300" text-anchor="middle">CAE-1D</text>
    <text class="sub" x="340" y="315" text-anchor="middle">0.845</text>
    <text class="lbl" x="400" y="300" text-anchor="middle">CAE-3D</text>
    <text class="sub" x="400" y="315" text-anchor="middle">0.768</text>
    <text class="lbl" x="460" y="300" text-anchor="middle">dense-AE</text>
    <text class="sub" x="460" y="315" text-anchor="middle">0.732</text>
    <text class="lbl" x="520" y="300" text-anchor="middle">β-VAE</text>
    <text class="sub" x="520" y="315" text-anchor="middle">0.602</text>
  </g>
</svg>
```

## 6. N-Sensitivity — Are 7 Seeds Enough?

The default of N=7 seeds was inherited from the
Greene-O'Callaghan-Cunningham 2014 protocol. Whether it is enough
to estimate the off-diagonal mean accurately is itself an empirical
question. The project re-runs the LDA topic-stability builder at
N=15 and the deep-method builders at N=15 to get a tighter answer.

| Scene | LDA N=7 | LDA N=15 | CAE-1D N=7 | CAE-1D N=15 | β-VAE N=7 | β-VAE N=15 |
|---|---|---|---|---|---|---|
| Indian Pines | 0.978 | 0.980 | 0.813 | 0.762 | 0.413 | 0.419 |
| Salinas | 0.978 | 0.979 | 0.894 | 0.877 | 0.863 | 0.867 |
| Salinas-A | 0.978 | 0.985 | 0.971 | 0.968 | 0.890 | 0.896 |
| Pavia U | 0.955 | 0.958 | 0.893 | 0.891 | 0.732 | 0.780 |
| KSC | 0.954 | 0.967 | 0.740 | 0.731 | 0.534 | 0.545 |
| Botswana | 0.978 | 0.978 | 0.759 | 0.712 | 0.183 | 0.266 |

Two patterns:

- **LDA off-diag is statistically tight at N=7**. Differences
  between N=7 and N=15 are all within ±0.02 — sampling more seeds
  doesn't change the reading because LDA is genuinely stable.
- **Deep methods drift slightly with N**. CAE-1D Indian Pines drops
  0.813 → 0.762 (more seeds expose more variance). β-VAE Botswana
  rises 0.183 → 0.266 (the 7-seed sample happened to include
  unusually-divergent pairs).

The qualitative ranking — LDA > CAE-2D > CAE-1D > CAE-3D > β-VAE —
holds at both N=7 and N=15. No conclusion of the project depends
on the specific seed budget.

## 7. K-Sensitivity — Is The Canonical-K Choice Brittle?

A separate sensitivity analysis swept the LDA topic-stability
builder over **K offsets from the canonical** (K-2, K-1, K, K+1,
K+2) on every scene. The result:

| Scene | K-2 | K-1 | K | K+1 | K+2 |
|---|---|---|---|---|---|
| Indian Pines | 0.982 | 0.983 | 0.980 | 0.978 | 0.976 |
| Salinas | 0.980 | 0.979 | 0.979 | 0.977 | 0.976 |
| Salinas-A | 0.994 | 0.989 | 0.985 | 0.985 | 0.983 |
| Pavia U | 0.961 | 0.969 | 0.958 | 0.972 | 0.959 |
| KSC | 0.976 | 0.954 | 0.967 | 0.958 | 0.958 |
| Botswana | 0.980 | 0.979 | 0.978 | 0.977 | 0.977 |

Every cell ≥ 0.954. The canonical-K choice is **not a brittle
hyperparameter** at the stability axis. K=K_canonical-2 is sometimes
slightly more stable than K_canonical itself (Salinas-A 0.994), but
the gap is operationally negligible.

This justifies fixing the canonical K at the master-plan default and
not running an exhaustive K-sweep for the stability axis specifically.

## 7.5. Band-Mask Sensitivity — Is The Spectral Window Brittle?

Beyond seeds (§5-§6) and K (§7), a third reproducibility axis is the
**spectral window**: does the topic recovery survive band-restriction?
Cycle 126 implements this as a 4-mask × 6-scene refit sweep, and
cycle 127's `build_band_mask_canonical_comparison.py` reports the
diff against canonical:

```
GET /api/band-masks                              # index
GET /api/band-masks/{scene}/{mask}               # per-tuple summary
GET /api/band-masks/canonical-comparison         # 24-entry diff
```

The four masks:

| Mask | Band selection |
|---|---|
| `vnir`           | 400-1100 nm only |
| `swir`           | 1100-2500 nm only (Pavia U auto-skipped) |
| `no_water`       | drop atmospheric water 1350-1430 + 1800-1950 + 2480-2500 nm |
| `top_50_fisher`  | top-50 bands by Fisher discriminant ratio (band_cards) |

For every (scene, mask) tuple the comparison computes:

- **paired ARI** of the masked-vs-canonical dominant-topic maps on
  pixels labelled in both
- **swap rate** of pixel assignments after a Hungarian topic-id
  alignment via the K×K confusion matrix
- **KL divergence** between canonical `P(L|t)` and masked `P(L|t)`
  on Hungarian-aligned pairs (mean + max)
- explicit canonical → masked **topic id assignment dict**

### Headline result across 23 successful tuples

| Scene | median paired ARI | best mask |
|---|---|---|
| Indian Pines | 0.46 | swir (0.53) |
| Salinas | 0.50 | vnir (0.54) |
| Salinas-A | 0.52 | **swir (0.77)** |
| Pavia U | 0.41 | (3 masks valid) |
| KSC | **0.010** | top_50_fisher (0.013) |
| Botswana | **0.11** | no_water (0.13) |

KSC + Botswana topic identities are **not** robust to band-restriction
under *any* of the four masks tested (paired ARI ≈ 0.01 — essentially
random alignment). Salinas-A under SWIR-only sits at 0.77 — the
canonical topic structure is almost entirely SWIR-driven on that
scene.

This is a meaningfully different reproducibility axis from the seed
stability of §5: a topic can be perfectly seed-stable (matched cosine
> 0.99 across 7 seeds) and still flip identity under band-restriction.
The two axes answer two questions ("is the optimisation reproducible?"
vs "is the basis spectrally-robust?") and disagree in informative ways.

Formal definitions: see
[Mathematical Background §27](Mathematical-Background). Visualisation:
the Workspace `bandmask` tab (cycle 126 picker + cycle 127 comparison
panel).

## 8. Public Endpoints

| Endpoint | Returns |
|---|---|
| `/api/topic-stability/{scene_id}?k_offset={offset}` | LDA Hungarian-matched cosine, off-diagonal mean / min / std, full N×N matrix |
| `/api/deep-seed-stability/{scene_id}?method={cae_1d_8\|beta_vae_8\|cae_2d_8\|cae_3d_8}&n_seeds=7\|15` | Deep encoder pairwise cluster ARI + Procrustes |
| `/api/classical-seed-stability/{scene_id}?method={pca_8\|nmf_8\|ica_8\|dense_ae_8}` | sklearn-method pairwise cluster ARI + Procrustes |

All three endpoints share the same payload schema for the off-diag
summary and the seed-pair matrix; only the method, scene, and
parameter set differ.

## 9. Tools And Libraries

| Concern | Tool |
|---|---|
| Hungarian assignment | `scipy.optimize.linear_sum_assignment` |
| Procrustes alignment | `scipy.linalg.orthogonal_procrustes` |
| K-means cluster ARI | `sklearn.cluster.KMeans` + `sklearn.metrics.adjusted_rand_score` |
| LDA fits | `sklearn.decomposition.LatentDirichletAllocation` (canonical) and `tomotopy.LDAModel` (variant) |
| Deep encoders | `torch 2.11.0` (CPU build) |
| sklearn classical methods | `sklearn.decomposition.{PCA, NMF, FastICA}`, `sklearn.neural_network.MLPRegressor` |
| Reproducibility | per-seed `torch.manual_seed`, `numpy.random.default_rng`, `random_state=42` on sklearn |

## 10. Reproducibility Recipe

```bash
# Hungarian-matched LDA topic stability (canonical N=7, also N=15 + K-sensitivity)
.venv-pipeline/Scripts/python.exe data-pipeline/build_topic_stability.py
CAOS_TOPIC_STABILITY_N_SEEDS=15 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_topic_stability.py
for o in -2 -1 1 2; do
    CAOS_TOPIC_STABILITY_K_OFFSET=$o \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_topic_stability.py
done

# Deep encoder seed stability (4 methods x 2 N values)
for m in cae_1d_8 beta_vae_8 cae_2d_8 cae_3d_8; do
    CAOS_DEEP_SEED_METHOD=$m \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_deep_seed_stability.py
    CAOS_DEEP_SEED_METHOD=$m CAOS_DEEP_SEED_N=15 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_deep_seed_stability.py
done

# Classical-method seed stability (4 methods)
for m in pca_8 nmf_8 ica_8 dense_ae_8; do
    CAOS_CLASSICAL_SEED_METHOD=$m \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_classical_seed_stability.py
done
```

All three builders write per-scene-per-method JSON payloads under
`data/derived/{topic_stability,deep_seed_stability,classical_seed_stability}/`
and are visible in production via the corresponding `/api/*`
endpoints.
