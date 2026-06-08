# Deep Representations

This page is the deep-learning companion to
[Mathematical Background](Mathematical-Background) and
[Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks).
It documents the four torch-based representations introduced as
**fair-baseline compressions** alongside LDA in the multi-axis
Addendum B framework: 1D / 2D / 3D convolutional autoencoders
(CAE-1D, CAE-2D, CAE-3D) and a Kingma-Welling β-variational
autoencoder (β-VAE).

The methodological position is explicit. A topic model is a learned,
interpretable, mixed-membership `K`-dimensional compression. To claim
the topic space adds value, it has to be evaluated not against the
raw spectrum but against **other learned `K`-dimensional
compressions** on the same task panel: PCA-`K`, NMF-`K`, ICA-`K`,
and the four deep encoders below. Each of these compressions is
trained on the same canonical 220-per-class stratified sample of
labelled pixels per scene.

## 1. Why Add Deep Encoders At All?

The first cycle of the project established a multi-axis battery
([Offline Validation](Offline-Validation-and-Benchmarks#7-multi-axis-addendum-b-headline-numbers)):
linear-probe (B-1), rate-distortion (B-2), topic-routed classifier
(B-3), mutual information (B-4), embedded baseline (B-5), seed
stability (B-6), USGS spectral library alignment (B-7), cross-scene
transfer (B-8), anomaly detection (B-9), continuous-spatial
coherence (B-10), endmember baseline (B-11), and LLM tea-leaves
(B-12).

The deep encoders close three specific gaps in that battery:

1. **Capacity gap**: PCA / NMF / ICA / sklearn-AE saturate quickly
   in their reconstruction error for these scenes. A torch CNN with
   60-80 epochs of Adam optimisation reaches lower per-pixel RMSE
   and richer latent geometry, particularly on scenes with subtle
   absorption features.
2. **Prior gap**: β-VAE adds an explicit Gaussian prior on the
   latent code through the ELBO. This lets us study the
   *disentanglement-vs-expressivity tradeoff* directly, including
   the textbook posterior-collapse phenomenon at large β.
3. **Spatial gap**: CAE-2D and CAE-3D bring spatial neighbourhood
   information into the encoder, which is unavailable to the
   per-pixel topic basis. They quantify how much extra signal lives
   in the cube structure beyond the spectrum at a single pixel.

## 2. Common Pre-Processing

> **Scope note** (added 2026-05-13). The cycle 126 band-mask refit
> sweep documented in
> [Multi-Axis Addendum B §6.5](Multi-Axis-Addendum-B) and
> [Seed Stability §7.5](Seed-Stability-and-Reproducibility) applies
> **only to the canonical LDA family**. Deep encoders (CAE-1D /
> CAE-2D / CAE-3D / β-VAE) always consume the full B-band cube as
> input — re-training them per (vnir / swir / no_water /
> top_50_fisher) band-mask was deemed out of scope because the
> deep encoders' inductive bias is convolutional over the full
> spectral axis, and band selection would require redesigning the
> kernel widths. The band-mask sensitivity finding (KSC + Botswana
> paired ARI ≈ 0.01) is therefore an LDA-specific result and does
> not transfer to the deep family.

Every deep encoder consumes the same input pipeline used by the LDA
canonical fit:

```
load_scene(scene_id)              # full HSI cube, GT mask
valid_spectra_mask(flat)          # drop bad pixels
labelled_mask = valid & gt > 0    # keep only labelled
stratified_sample_indices(labels, # 220 per class
    SAMPLES_PER_CLASS=220,
    random_state=42)
spectra = spectra_raw[sample_idx_local]
spectra_norm = (spectra - min)/(max - min)   # per-row min-max
```

Latent dimension defaults to `K = 8` for direct comparison with the
canonical LDA fit. Multi-K sweeps cover `K ∈ {4, 6, 8, 10, 12, 16, 32}`
for CAE-1D and `K ∈ {4, 8, 16, 32}` for the others.

All encoders are trained with **Adam** (`lr = 1e-3`), batch size
**64** (1D, β-VAE) or **32** (2D, 3D), and **80 epochs** for 1D and
β-VAE / **60 epochs** for 2D and 3D. Loss curves are deterministic
once the `torch.manual_seed(seed)` is fixed.

## 3. CAE-1D — One-Dimensional Convolutional Autoencoder

CAE-1D treats each spectrum as a 1D signal of length `B` (number of
bands) and applies convolutions along the spectral axis. This is the
most direct deep analogue of LDA: same input shape `(B,)`, same
latent budget, but a non-linear encoder.

### 3.1 Architecture

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 240" role="img" aria-label="CAE-1D architecture">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .blk { fill: rgba(60,120,200,0.15); stroke: rgba(60,120,200,0.9); stroke-width: 1.4; rx: 4; }
    .blk2 { fill: rgba(200,80,60,0.15); stroke: rgba(200,80,60,0.9); stroke-width: 1.4; rx: 4; }
    .lat { fill: rgba(40,160,80,0.18); stroke: rgba(40,160,80,1); stroke-width: 1.6; rx: 4; }
    .arr { fill: none; stroke: currentColor; stroke-width: 1.2; marker-end: url(#a); }
  </style>
  <defs>
    <marker id="a" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 Z" fill="currentColor"/>
    </marker>
  </defs>
  <text class="ttl" x="380" y="20" text-anchor="middle">CAE-1D — encoder + decoder</text>

  <g transform="translate(0,40)">
    <rect class="blk"  x="20"  y="40" width="80" height="50"/>
    <text class="lbl" x="60"  y="62" text-anchor="middle">Input</text>
    <text class="sub" x="60"  y="78" text-anchor="middle">(N, 1, B)</text>

    <rect class="blk"  x="120" y="20" width="100" height="90"/>
    <text class="lbl" x="170" y="50" text-anchor="middle">Conv1d 1→16</text>
    <text class="sub" x="170" y="66" text-anchor="middle">k=5, pad=2, ReLU</text>
    <text class="sub" x="170" y="80" text-anchor="middle">MaxPool1d(2)</text>

    <rect class="blk"  x="240" y="20" width="100" height="90"/>
    <text class="lbl" x="290" y="50" text-anchor="middle">Conv1d 16→32</text>
    <text class="sub" x="290" y="66" text-anchor="middle">k=5, pad=2, ReLU</text>
    <text class="sub" x="290" y="80" text-anchor="middle">AdaptiveAvgPool1d(8)</text>

    <rect class="lat"  x="360" y="35" width="100" height="60"/>
    <text class="lbl" x="410" y="58" text-anchor="middle">Linear 256→K</text>
    <text class="sub" x="410" y="74" text-anchor="middle">latent z (K)</text>

    <rect class="blk2" x="480" y="35" width="100" height="60"/>
    <text class="lbl" x="530" y="58" text-anchor="middle">Linear K→B</text>
    <text class="sub" x="530" y="74" text-anchor="middle">decoder head</text>

    <rect class="blk2" x="600" y="40" width="120" height="50"/>
    <text class="lbl" x="660" y="62" text-anchor="middle">Reconstruction</text>
    <text class="sub" x="660" y="78" text-anchor="middle">(N, B)</text>

    <line class="arr" x1="100" y1="65" x2="120" y2="65"/>
    <line class="arr" x1="220" y1="65" x2="240" y2="65"/>
    <line class="arr" x1="340" y1="65" x2="360" y2="65"/>
    <line class="arr" x1="460" y1="65" x2="480" y2="65"/>
    <line class="arr" x1="580" y1="65" x2="600" y2="65"/>
  </g>

  <text class="sub" x="380" y="220" text-anchor="middle">Loss: MSE between (N, B) reconstruction and the input spectrum.</text>
</svg>
```

Formally, with `x ∈ R^B` an input spectrum, the encoder is

```
h_1 = ReLU(Conv1D(x, 1→16, k=5, pad=2))      ∈ R^{16 × B}
h_2 = MaxPool1D(h_1, 2)                       ∈ R^{16 × B/2}
h_3 = ReLU(Conv1D(h_2, 16→32, k=5, pad=2))    ∈ R^{32 × B/2}
h_4 = AdaptiveAvgPool1D(h_3, output=8)        ∈ R^{32 × 8}
z   = Linear(flatten(h_4), in=256, out=K)     ∈ R^K
```

and the decoder is a single linear lift

```
x̂ = Linear(z, in=K, out=B)                    ∈ R^B
L  = ‖x − x̂‖² / B                             # per-pixel MSE
```

The encoder is intentionally lightweight (~13k parameters at K=8)
and runs on CPU torch in seconds per scene. The single-linear
decoder is a deliberate choice: a richer decoder would memorise the
training distribution and obscure the geometric meaning of `z`.

### 3.2 Multi-K Behaviour — Capacity-Driven Scaling

Across all six labelled scenes, CAE-1D macro-F1 on a 5-fold logistic
probe of the latent (B-1 fair-baseline panel) scales **almost
monotonically** with K:

| Scene | K=4 | K=6 | K=8 | K=10 | K=12 | K=16 | K=32 |
|---|---|---|---|---|---|---|---|
| Indian Pines | 0.245 | 0.330 | 0.341 | 0.378 | 0.387 | 0.405 | **0.435** |
| Salinas | 0.580 | 0.640 | 0.764 | 0.803 | 0.820 | 0.833 | **0.852** |
| Salinas-A | 0.776 | 0.801 | 0.818 | 0.860 | 0.867 | 0.884 | **0.923** |
| Pavia U | 0.711 | 0.722 | 0.749 | 0.740 | 0.758 | 0.771 | **0.793** |
| KSC | 0.495 | 0.519 | 0.590 | 0.594 | 0.636 | 0.679 | **0.710** |
| Botswana | 0.499 | 0.661 | 0.652 | 0.738 | 0.736 | 0.752 | **0.779** |

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 720 320" role="img" aria-label="CAE-1D K curve macro F1">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .ax  { fill: none; stroke: currentColor; stroke-width: 1; }
    .gd  { fill: none; stroke: currentColor; stroke-width: 0.5; opacity: 0.25; }
    .tk  { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lg  { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .l1  { fill: none; stroke: rgba(31,119,180,1);  stroke-width: 1.6; }
    .l2  { fill: none; stroke: rgba(255,127,14,1);  stroke-width: 1.6; }
    .l3  { fill: none; stroke: rgba(44,160,44,1);   stroke-width: 1.6; }
    .l4  { fill: none; stroke: rgba(214,39,40,1);   stroke-width: 1.6; }
    .l5  { fill: none; stroke: rgba(148,103,189,1); stroke-width: 1.6; }
    .l6  { fill: none; stroke: rgba(140,86,75,1);   stroke-width: 1.6; }
  </style>
  <text class="ttl" x="360" y="22" text-anchor="middle">CAE-1D macro F1 vs latent dimensionality K (B-1 panel)</text>
  <g transform="translate(60,40)">
    <line class="ax" x1="0"  y1="240" x2="600" y2="240"/>
    <line class="ax" x1="0"  y1="0"   x2="0"   y2="240"/>
    <line class="gd" x1="0"  y1="48"  x2="600" y2="48"/>
    <line class="gd" x1="0"  y1="96"  x2="600" y2="96"/>
    <line class="gd" x1="0"  y1="144" x2="600" y2="144"/>
    <line class="gd" x1="0"  y1="192" x2="600" y2="192"/>
    <text class="tk" x="-5" y="244" text-anchor="end">0.0</text>
    <text class="tk" x="-5" y="196" text-anchor="end">0.2</text>
    <text class="tk" x="-5" y="148" text-anchor="end">0.4</text>
    <text class="tk" x="-5" y="100" text-anchor="end">0.6</text>
    <text class="tk" x="-5" y="52"  text-anchor="end">0.8</text>
    <text class="tk" x="-5" y="4"   text-anchor="end">1.0</text>
    <!-- K positions: 4=0, 6=86, 8=171, 10=257, 12=343, 16=429, 32=600 -->
    <text class="tk" x="0"   y="256" text-anchor="middle">K=4</text>
    <text class="tk" x="86"  y="256" text-anchor="middle">K=6</text>
    <text class="tk" x="171" y="256" text-anchor="middle">K=8</text>
    <text class="tk" x="257" y="256" text-anchor="middle">K=10</text>
    <text class="tk" x="343" y="256" text-anchor="middle">K=12</text>
    <text class="tk" x="429" y="256" text-anchor="middle">K=16</text>
    <text class="tk" x="600" y="256" text-anchor="middle">K=32</text>
    <!-- Indian Pines (l1) y values: 0.245→181, 0.330→160, 0.341→158, 0.378→149, 0.387→147, 0.405→143, 0.435→136 -->
    <polyline class="l1" points="0,181 86,160 171,158 257,149 343,147 429,143 600,136"/>
    <!-- Salinas (l2): 0.580→100, 0.640→86, 0.764→57, 0.803→47, 0.820→43, 0.833→40, 0.852→36 -->
    <polyline class="l2" points="0,100 86,86 171,57 257,47 343,43 429,40 600,36"/>
    <!-- Salinas-A (l3): 0.776→54, 0.801→48, 0.818→44, 0.860→34, 0.867→32, 0.884→28, 0.923→18 -->
    <polyline class="l3" points="0,54 86,48 171,44 257,34 343,32 429,28 600,18"/>
    <!-- Pavia U (l4): 0.711→69, 0.722→67, 0.749→60, 0.740→62, 0.758→58, 0.771→55, 0.793→50 -->
    <polyline class="l4" points="0,69 86,67 171,60 257,62 343,58 429,55 600,50"/>
    <!-- KSC (l5): 0.495→121, 0.519→115, 0.590→98, 0.594→97, 0.636→87, 0.679→77, 0.710→70 -->
    <polyline class="l5" points="0,121 86,115 171,98 257,97 343,87 429,77 600,70"/>
    <!-- Botswana (l6): 0.499→120, 0.661→81, 0.652→84, 0.738→63, 0.736→63, 0.752→59, 0.779→53 -->
    <polyline class="l6" points="0,120 86,81 171,84 257,63 343,63 429,59 600,53"/>
    <!-- Legend -->
    <g transform="translate(420, 6)">
      <rect width="14" height="2" y="6" class="l1" fill="rgba(31,119,180,1)"/>
      <text class="lg" x="20" y="11">Indian Pines</text>
      <rect width="14" height="2" y="22" class="l2" fill="rgba(255,127,14,1)"/>
      <text class="lg" x="20" y="27">Salinas</text>
      <rect width="14" height="2" y="38" class="l3" fill="rgba(44,160,44,1)"/>
      <text class="lg" x="20" y="43">Salinas-A</text>
      <rect width="14" height="2" y="54" class="l4" fill="rgba(214,39,40,1)"/>
      <text class="lg" x="20" y="59">Pavia U</text>
      <rect width="14" height="2" y="70" class="l5" fill="rgba(148,103,189,1)"/>
      <text class="lg" x="20" y="75">KSC</text>
      <rect width="14" height="2" y="86" class="l6" fill="rgba(140,86,75,1)"/>
      <text class="lg" x="20" y="91">Botswana</text>
    </g>
  </g>
</svg>
```

The most striking single result in the multi-K curve is on KSC, the
collapse-prone scene where the canonical LDA fit produces a
theta-logistic macro-F1 of `0.021`. CAE-1D at `K=32` recovers
`F1 = 0.710` on the same labelled subset — a 33× improvement. The
spectra carry the discriminative signal; the failure on KSC is in
the topic basis, not the data.

## 4. CAE-2D — Spatial-Patch Autoencoder

CAE-2D operates on `5 × 5` spatial patches around each labelled
pixel, with the `B` bands as channels. The hypothesis is that
neighbourhood context provides discriminative signal that a strict
per-pixel encoder cannot access.

### 4.1 Architecture

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 240" role="img" aria-label="CAE-2D architecture">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .blk { fill: rgba(60,120,200,0.15); stroke: rgba(60,120,200,0.9); stroke-width: 1.4; rx: 4; }
    .blk2 { fill: rgba(200,80,60,0.15); stroke: rgba(200,80,60,0.9); stroke-width: 1.4; rx: 4; }
    .lat { fill: rgba(40,160,80,0.18); stroke: rgba(40,160,80,1); stroke-width: 1.6; rx: 4; }
    .arr { fill: none; stroke: currentColor; stroke-width: 1.2; marker-end: url(#b); }
  </style>
  <defs>
    <marker id="b" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 Z" fill="currentColor"/>
    </marker>
  </defs>
  <text class="ttl" x="380" y="20" text-anchor="middle">CAE-2D — 5×5 patches, B channels</text>
  <g transform="translate(0,40)">
    <rect class="blk"  x="20"  y="35" width="100" height="60"/>
    <text class="lbl" x="70"  y="62" text-anchor="middle">Patch</text>
    <text class="sub" x="70"  y="80" text-anchor="middle">(N, B, 5, 5)</text>

    <rect class="blk"  x="140" y="20" width="120" height="90"/>
    <text class="lbl" x="200" y="50" text-anchor="middle">Conv2d B→64</text>
    <text class="sub" x="200" y="66" text-anchor="middle">k=3, pad=1, ReLU</text>

    <rect class="blk"  x="280" y="20" width="120" height="90"/>
    <text class="lbl" x="340" y="50" text-anchor="middle">Conv2d 64→128</text>
    <text class="sub" x="340" y="66" text-anchor="middle">k=3, pad=1, ReLU</text>
    <text class="sub" x="340" y="80" text-anchor="middle">AdaptiveAvgPool2d(1)</text>

    <rect class="lat"  x="420" y="35" width="100" height="60"/>
    <text class="lbl" x="470" y="58" text-anchor="middle">Linear 128→K</text>
    <text class="sub" x="470" y="74" text-anchor="middle">latent z (K)</text>

    <rect class="blk2" x="540" y="35" width="100" height="60"/>
    <text class="lbl" x="590" y="58" text-anchor="middle">Linear K→B·25</text>
    <text class="sub" x="590" y="74" text-anchor="middle">decoder lift</text>

    <rect class="blk2" x="660" y="35" width="80" height="60"/>
    <text class="lbl" x="700" y="58" text-anchor="middle">Recon.</text>
    <text class="sub" x="700" y="74" text-anchor="middle">(N, B, 5, 5)</text>

    <line class="arr" x1="120" y1="65" x2="140" y2="65"/>
    <line class="arr" x1="260" y1="65" x2="280" y2="65"/>
    <line class="arr" x1="400" y1="65" x2="420" y2="65"/>
    <line class="arr" x1="520" y1="65" x2="540" y2="65"/>
    <line class="arr" x1="640" y1="65" x2="660" y2="65"/>
  </g>
</svg>
```

`B` is the per-channel input depth (e.g. 200 for Indian Pines), so
the first Conv2d layer projects from `B` channels to 64 feature
channels regardless of scene; the second Conv2d takes 64 → 128
channels (visible in the diagram above). After global average
pooling to `1 × 1`, the linear head 128 → K produces the latent.
Patches are extracted with reflection-free zero padding at the
edges of the labelled mask.

The decoder reshapes a `B × 5 × 5 = 25B` linear lift back to the
patch and computes MSE against the input. Borders pad with zeros
at the cube edge.

## 5. CAE-3D — Spectral-Spatial 3D Autoencoder

CAE-3D treats the patch as a single-channel 3D volume of shape
`(1, B, 5, 5)` — the spectral dimension is treated as the depth
axis with explicit 3D convolutions that span both spatial
neighbours and adjacent bands.

### 5.1 Architecture

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 250" role="img" aria-label="CAE-3D architecture">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .blk { fill: rgba(60,120,200,0.15); stroke: rgba(60,120,200,0.9); stroke-width: 1.4; rx: 4; }
    .blk2 { fill: rgba(200,80,60,0.15); stroke: rgba(200,80,60,0.9); stroke-width: 1.4; rx: 4; }
    .lat { fill: rgba(40,160,80,0.18); stroke: rgba(40,160,80,1); stroke-width: 1.6; rx: 4; }
    .arr { fill: none; stroke: currentColor; stroke-width: 1.2; marker-end: url(#c); }
  </style>
  <defs>
    <marker id="c" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 Z" fill="currentColor"/>
    </marker>
  </defs>
  <text class="ttl" x="380" y="20" text-anchor="middle">CAE-3D — single-channel 3D volume (1, B, 5, 5)</text>
  <g transform="translate(0,40)">
    <rect class="blk"  x="10"  y="35" width="100" height="60"/>
    <text class="lbl" x="60"  y="60" text-anchor="middle">Volume</text>
    <text class="sub" x="60"  y="78" text-anchor="middle">(N, 1, B, 5, 5)</text>

    <rect class="blk"  x="125" y="15" width="135" height="100"/>
    <text class="lbl" x="192" y="40" text-anchor="middle">Conv3d 1→8</text>
    <text class="sub" x="192" y="56" text-anchor="middle">k=(5,3,3), pad=(2,1,1)</text>
    <text class="sub" x="192" y="72" text-anchor="middle">ReLU</text>
    <text class="sub" x="192" y="88" text-anchor="middle">MaxPool3d(2,1,1)</text>

    <rect class="blk"  x="275" y="15" width="135" height="100"/>
    <text class="lbl" x="342" y="40" text-anchor="middle">Conv3d 8→16</text>
    <text class="sub" x="342" y="56" text-anchor="middle">k=(5,3,3), pad=(2,1,1)</text>
    <text class="sub" x="342" y="72" text-anchor="middle">ReLU</text>
    <text class="sub" x="342" y="88" text-anchor="middle">AdaptiveAvgPool3d(4,1,1)</text>

    <rect class="lat"  x="425" y="35" width="100" height="60"/>
    <text class="lbl" x="475" y="58" text-anchor="middle">Linear 64→K</text>
    <text class="sub" x="475" y="74" text-anchor="middle">latent z (K)</text>

    <rect class="blk2" x="540" y="35" width="100" height="60"/>
    <text class="lbl" x="590" y="58" text-anchor="middle">Linear K→B</text>
    <text class="sub" x="590" y="74" text-anchor="middle">centre-pixel head</text>

    <rect class="blk2" x="655" y="35" width="100" height="60"/>
    <text class="lbl" x="705" y="60" text-anchor="middle">Centre x</text>
    <text class="sub" x="705" y="78" text-anchor="middle">(N, B)</text>

    <line class="arr" x1="110" y1="65" x2="125" y2="65"/>
    <line class="arr" x1="260" y1="65" x2="275" y2="65"/>
    <line class="arr" x1="410" y1="65" x2="425" y2="65"/>
    <line class="arr" x1="525" y1="65" x2="540" y2="65"/>
    <line class="arr" x1="640" y1="65" x2="655" y2="65"/>
  </g>
  <text class="sub" x="380" y="230" text-anchor="middle">Decoder predicts only the centre-pixel spectrum (anchor): keeps compute manageable on CPU torch.</text>
</svg>
```

The decoder of CAE-3D is intentionally **asymmetric**: rather than
reconstructing the entire `(B, 5, 5)` patch (which would dominate
CPU compute), it reconstructs only the centre-pixel spectrum that
the patch surrounds. The centre-pixel anchor preserves the
self-supervised objective without the quadratic cost of a full 3D
deconvolution.

This design choice has a measurable effect on stability — see
[Seed Stability](Seed-Stability-and-Reproducibility#deep-encoder-seed-stability-4-methods-x-2-n-values).

### 5.2 CAE-3D Full-Patch Decoder Variant (`cae_3d_full_K`)

A natural follow-up question: **does the asymmetric anchor decoder
deprive the latent of useful spatial information, or is it a
neutral compute-saving choice?**

The companion variant `cae_3d_full_K` keeps the encoder identical
but **changes the decoder target from the centre-pixel spectrum to
the entire `(B, 5, 5)` patch**:

```
Decoder: Linear(K → B*P*P) — full-patch reconstruction
                            (vs. anchor's Linear(K → B))
```

This forces the latent to encode local spatial structure, not
just the centre spectrum. We ran the variant at `K=4` (cycle 55)
and `K=8` (cycle 52) across all 6 labelled scenes and compared
downstream KMeans-vs-label ARI against the anchor at the same `K`:

| Scene | full K=4 | anchor K=4 | ΔK=4 | full K=8 | anchor K=8 | ΔK=8 |
|---|---|---|---|---|---|---|
| Indian Pines | +0.284 | +0.221 | **+0.063** | +0.296 | +0.233 | **+0.063** |
| Salinas | +0.389 | +0.433 | -0.044 | +0.399 | +0.436 | -0.037 |
| Salinas-A | +0.420 | +0.520 | **-0.100** | +0.438 | +0.555 | **-0.117** |
| Pavia U | +0.456 | +0.431 | **+0.026** | +0.402 | +0.425 | **-0.023** |
| Kennedy SC | +0.244 | +0.195 | +0.049 | +0.214 | +0.199 | +0.015 |
| Botswana | +0.350 | +0.279 | +0.070 | +0.401 | +0.286 | +0.115 |

**Net mean ΔARI K=4 = +0.011** (essentially neutral, slightly
positive). **Net mean ΔARI K=8 = +0.003** (essentially neutral).
At both capacities, the full-patch decoder is **neutral on
average**, with scene-dependent direction.

**Findings:**

1. **Direction is consistent across capacity** on 5/6 scenes (IP,
   Salinas, Salinas-A, KSC, Botswana) — the cycle-52 conclusion
   that the decoder target is itself a hyperparameter generalises
   down in capacity.
2. **Pavia U switches direction with capacity**: at K=4 the
   full-patch helps (+0.026), at K=8 it hurts (-0.023). This is a
   single-scene capacity-dependent inversion worth flagging — at
   low capacity the latent is forced to encode broad spatial
   structure, which Pavia U benefits from; at higher capacity the
   anchor decoder uses the extra parameters more efficiently for
   the centre spectrum.
3. **Salinas family is persistently harmed** by full-patch at both
   K, with magnitude growing with K (Salinas-A: -0.100 at K=4 →
   -0.117 at K=8). The compact 6-class structure on Salinas-A is
   locally homogeneous, so reconstructing the surrounding patch
   forces the encoder to spend capacity on irrelevant spatial
   variance.
4. **IP and Botswana persistently benefit** by similar margins at
   both K (IP +0.063 at both; Botswana +0.070 → +0.115). The
   scenes where neighbourhood structure carries class-relevant
   information benefit reliably from the full-patch loss.

**Honest read**: the centre-anchor decoder is **not a
pessimisation**. It is a **different inductive bias** that wins on
some scenes and loses on others, and the per-scene direction is
broadly stable across capacity. The decoder reconstruction target
is therefore itself a **hyperparameter** worth surfacing per
scene, not a default to flip globally.

**Compute note**: the K=16 and K=32 cae_3d_full sweeps remain
deferred. The full-patch decoder's `Linear(K → B*P*P)` parameter
count grows quadratically and saturates a single CPU core for
>30 minutes per scene at K≥16. Will be revisited when GPU is
available.

### 5.3 Can Deep Encoders Replace θ As The Gating Mechanism?

The B-3 follow-up (`build_topic_routed_deep_gate.py`, cycle 51)
asks whether **any deep encoder, projected onto a simplex via
softmax, can replace θ as the gate** in topic-routed
classification. The hypothesis: if θ's gating advantage is purely
about K-dim compression, then PCA-K, CAE-1D-K and β-VAE-K should
all gate similarly.

The frequentist 5-fold means already disfavoured this hypothesis,
but cycle 54 sealed it with a **decisive Bayesian posterior**
(see [Bayesian-Method-Comparison §2.5](./Bayesian-Method-Comparison.md)):

| Method | μ posterior | HDI94 |
|---|---|---|
| `raw_logistic` | **+0.680** | [+0.320, +1.082] |
| `theta_routed` | +0.638 | [+0.281, +1.039] |
| `cae_1d_8_routed` | +0.615 | [+0.251, +1.007] |
| `pca_8_routed` | +0.610 | [+0.242, +1.000] |
| `beta_vae_8_routed` | +0.600 | [+0.243, +1.004] |

Pairwise dominance is decisive (P ≥ 0.999):

- `raw_logistic` > everything
- `theta_routed` > all three deep gates
- The three deep gates are statistically tied with each other

**Operational consequence for deep representations**: do **not**
substitute a deep encoder for θ in topic-routed classifiers. The
Bayesian evidence against the substitution is decisive. The deep
latents (CAE-1D, CAE-2D, CAE-3D, β-VAE) are still useful as
**flat readouts** in B-1 (linear probe) and B-4 (mutual
information), where they compete favourably with θ on some scenes
— but they cannot serve as gates.

Why? θ's gating advantage rests on the **structural Dirichlet
simplex constraint** LDA imposes — sparse, basis-aligned,
low-effective-rank distributions over K topics. Softmax projects
deep latents onto a simplex *geometrically* (they sum to one) but
not *structurally* — the latent geometry is dense, isotropic, and
rotation-equivariant. Per-topic specialists trained against
θ-weighted samples implicitly assume the gate is sparse enough to
make each specialist see a coherent subset of the data. Softmaxed
deep latents are **almost-uniform** on average and break this
assumption.

This is one of the cleaner negative results in the project: a
falsifiable hypothesis ("any K-dim simplex projection should
work") that the Bayesian posterior decisively falsifies.

## 6. β-VAE — Variational Autoencoder With KL Regularisation

β-VAE replaces the deterministic latent with a Gaussian variational
posterior `q(z | x) = N(μ(x), σ²(x))` and an isotropic Gaussian
prior `p(z) = N(0, I)`. The training objective is the
**β-weighted Evidence Lower Bound**:

```
ELBO_β(x) = E_{q(z|x)} [ log p(x | z) ]  −  β · KL[ q(z|x) || p(z) ]
```

with `β = 4` as the default and a sweep over `β ∈ {1, 2, 4, 8, 16}`
to study the disentanglement-vs-expressivity tradeoff.

### 6.1 Architecture

```svg
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 760 240" role="img" aria-label="beta-VAE architecture">
  <style>
    .ttl { font: 600 13px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .lbl { font: 500 11px ui-sans-serif, system-ui, sans-serif; fill: currentColor; }
    .sub { font: 400 10px ui-sans-serif, system-ui, sans-serif; fill: currentColor; opacity: 0.7; }
    .blk { fill: rgba(60,120,200,0.15); stroke: rgba(60,120,200,0.9); stroke-width: 1.4; rx: 4; }
    .blk2 { fill: rgba(200,80,60,0.15); stroke: rgba(200,80,60,0.9); stroke-width: 1.4; rx: 4; }
    .mu  { fill: rgba(40,160,80,0.18); stroke: rgba(40,160,80,1); stroke-width: 1.6; rx: 4; }
    .arr { fill: none; stroke: currentColor; stroke-width: 1.2; marker-end: url(#d); }
  </style>
  <defs>
    <marker id="d" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
      <path d="M 0 0 L 10 5 L 0 10 Z" fill="currentColor"/>
    </marker>
  </defs>
  <text class="ttl" x="380" y="20" text-anchor="middle">β-VAE — Linear MLP encoder → variational posterior → Linear decoder</text>
  <g transform="translate(0,40)">
    <rect class="blk"  x="10"  y="40" width="80"  height="50"/>
    <text class="lbl" x="50"  y="60" text-anchor="middle">x</text>
    <text class="sub" x="50"  y="78" text-anchor="middle">(N, B)</text>

    <rect class="blk"  x="105" y="20" width="100" height="90"/>
    <text class="lbl" x="155" y="50" text-anchor="middle">Linear B→128</text>
    <text class="sub" x="155" y="64" text-anchor="middle">ReLU</text>
    <text class="sub" x="155" y="78" text-anchor="middle">Linear 128→64</text>
    <text class="sub" x="155" y="92" text-anchor="middle">ReLU</text>

    <rect class="mu"   x="220" y="10"  width="80" height="40"/>
    <text class="lbl" x="260" y="32" text-anchor="middle">μ ∈ R^K</text>
    <rect class="mu"   x="220" y="80"  width="80" height="40"/>
    <text class="lbl" x="260" y="102" text-anchor="middle">log σ² ∈ R^K</text>

    <rect class="mu"   x="320" y="40" width="80" height="50"/>
    <text class="lbl" x="360" y="62" text-anchor="middle">z = μ + σ⊙ε</text>
    <text class="sub" x="360" y="78" text-anchor="middle">ε ~ N(0,I)</text>

    <rect class="blk2" x="420" y="20" width="100" height="90"/>
    <text class="lbl" x="470" y="50" text-anchor="middle">Linear K→64</text>
    <text class="sub" x="470" y="64" text-anchor="middle">ReLU</text>
    <text class="sub" x="470" y="78" text-anchor="middle">Linear 64→128</text>
    <text class="sub" x="470" y="92" text-anchor="middle">ReLU</text>

    <rect class="blk2" x="540" y="35" width="120" height="60"/>
    <text class="lbl" x="600" y="58" text-anchor="middle">Linear 128→B</text>
    <text class="sub" x="600" y="74" text-anchor="middle">x̂ reconstruction</text>

    <line class="arr" x1="90"  y1="65" x2="105" y2="65"/>
    <line class="arr" x1="205" y1="40" x2="220" y2="30"/>
    <line class="arr" x1="205" y1="90" x2="220" y2="100"/>
    <line class="arr" x1="300" y1="30" x2="320" y2="55"/>
    <line class="arr" x1="300" y1="100" x2="320" y2="75"/>
    <line class="arr" x1="400" y1="65" x2="420" y2="65"/>
    <line class="arr" x1="520" y1="65" x2="540" y2="65"/>
  </g>
</svg>
```

Mathematically, `μ` and `log σ²` parameterise a per-input
posterior. The reparameterisation trick rewrites the random sample
as a deterministic function of an external noise variable so that
the gradient flows through `μ` and `σ`:

```
z = μ + σ ⊙ ε,    σ = exp(0.5 · log σ²),    ε ~ N(0, I)
```

### 6.2 The β-Sweep — Posterior Collapse Phenomenology

For a fixed latent dimension `K=8`, the β-VAE is trained for
`β ∈ {1, 2, 4, 8, 16}`. The K-means(latent) ARI vs label is:

| Scene | β=1 | β=2 | β=4 | β=8 | β=16 |
|---|---|---|---|---|---|
| Indian Pines | 0.239 | 0.234 | 0.234 | 0.199 | **0.285** |
| Salinas | 0.460 | 0.457 | 0.434 | **0.000** | **0.000** |
| Salinas-A | 0.597 | 0.571 | 0.570 | 0.616 | **0.659** |
| Pavia U | 0.484 | 0.456 | 0.422 | 0.406 | 0.333 |
| KSC | 0.200 | 0.157 | 0.191 | 0.187 | 0.206 |
| Botswana | 0.181 | 0.178 | 0.193 | 0.185 | 0.168 |

The two cells in **bold zero** on Salinas are not artifacts. They
are the textbook **posterior-collapse failure mode** of β-VAE:
when the KL term overwhelms the reconstruction term, the encoder
converges on `q(z|x) ≈ p(z)` for every input and the latent code
contains no information about `x`. A K-means clustering on a
constant latent produces ARI = 0.

The reverse pattern on Salinas-A is also informative. There the
strong, compact 6-class signal dominates the KL regulariser at any
β — the encoder has to emit informative `z` to satisfy the
reconstruction term, and a higher β actually **promotes** cleaner
class separation (ARI 0.597 → 0.659 from β=1 to β=16). On Pavia U
the urban-texture class boundaries are much weaker, so the same β
ramp **degrades** ARI monotonically (0.484 → 0.333).

The β=4 default chosen for the canonical run sits at the inflection
point: rich enough to retain class signal, regularised enough that
β-VAE remains comparable to a deterministic AE in latent capacity.

## 7. Latent Initialisation And Seed Sensitivity

A non-trivial finding of this project is that the four deep encoders
are substantially **less stable across PRNG seeds** than LDA at the
same `K`, despite their richer latents. The full nine-method matrix
is in [Seed Stability and Reproducibility](Seed-Stability-and-Reproducibility);
the deep-method summary at `K=8`, `N=15` torch seeds is:

| Scene | LDA | CAE-1D | β-VAE | CAE-2D | CAE-3D |
|---|---|---|---|---|---|
| Indian Pines | 0.980 | 0.762 | 0.419 | 0.850 | 0.633 |
| Salinas | 0.979 | 0.877 | 0.867 | 0.943 | 0.788 |
| Salinas-A | 0.985 | 0.968 | 0.896 | 0.968 | 0.953 |
| Pavia U | 0.958 | 0.891 | 0.780 | 0.923 | 0.863 |
| KSC | 0.967 | 0.731 | 0.545 | 0.819 | (in flight) |
| Botswana | 0.978 | 0.712 | 0.266 | 0.719 | (in flight) |

(values are off-diagonal cluster ARI between K-means(latent) on each
seed pair; LDA is at canonical K, deep methods at K=8)

The key observations:

- **β-VAE is the most seed-sensitive method** in the project.
  Botswana off-diag ARI of `0.266` at N=15 is the lowest cell in
  the entire matrix; KL stochasticity plus reparameterisation noise
  amplify variance across initialisations.
- **CAE-2D consistently outperforms CAE-1D in stability**. The
  spatial-patch context regularises the encoder against
  initialisation-driven drift; the Indian Pines value rises from
  CAE-1D 0.762 to CAE-2D 0.850.
- **CAE-3D is less stable than CAE-2D**, attributed to the
  centre-pixel-anchor reconstruction objective. A single anchor pixel
  is a low-information target compared with a full patch
  reconstruction, so the encoder picks any of many low-loss minima.

## 8. Anomaly Indicators — A Surprising Negative Result

The B-9 framework asks whether per-document reconstruction error
correlates with classifier misclassification: a high-error document
is one the model fails to reproduce, suggesting it lives outside
the training manifold. For LDA the correlation is positive across
every labelled scene (Pavia U `ρ = +0.306`, KSC `+0.226`, Indian
Pines `+0.214`).

For the deep encoders the same Spearman correlation is
**predominantly negative**:

| Scene | CAE-1D ρ | β-VAE ρ_rmse | β-VAE ρ_kl |
|---|---|---|---|
| Indian Pines | -0.161 | -0.359 | -0.343 |
| Salinas | -0.263 | +0.156 | +0.160 |
| Salinas-A | +0.167 | -0.402 | +0.032 |
| Pavia U | -0.055 | -0.164 | -0.394 |
| KSC | -0.385 | -0.477 | -0.429 |
| Botswana | +0.058 | -0.388 | -0.464 |

Interpretation: deep encoders concentrate capacity on
**rare informative spectra** (high reconstruction error) which the
latent then discriminates well. The high-error documents are the
non-confused ones. The "high reconstruction error means unfamiliar"
heuristic that holds for LDA does **not** transfer to deep
non-linear encoders.

This is the practical consequence of a known property of
non-degenerate autoencoders established by Alain &
Bengio ([2014](References#5-hyperspectral--multispectral-foundations),
*JMLR* 15:3563–3593): under a sufficiently expressive encoder,
the gradient of the reconstruction loss locally encodes the score
of the data-generating distribution, so reconstruction loss tracks
data-manifold volume rather than class discriminability. Anomaly
detection on deep latents therefore needs different signals — local
density estimates, classifier-margin proxies, or the encoder
log-Jacobian — not the recon loss.

## 9. Tools And Libraries

| Concern | Tool |
|---|---|
| Tensor + autograd | `torch 2.11.0` (CPU or CUDA 12.6 build — auto-detect) |
| Optimiser | `torch.optim.Adam` |
| Data loading | `torch.utils.data.DataLoader`, `TensorDataset` |
| Reproducibility | `torch.manual_seed` + `numpy` PRNG |
| Latent geometry | `numpy.linalg.qr`, `scipy.linalg.orthogonal_procrustes` |
| Downstream cluster ARI | `sklearn.cluster.KMeans`, `sklearn.metrics.adjusted_rand_score` |
| Linear probe | `sklearn.linear_model.LogisticRegression`, `StratifiedKFold` |
| Patch extraction | `numpy.pad`, raster index arithmetic in
[`build_representations.py`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/data-pipeline/build_representations.py) |

The deep encoders **auto-detect GPU** when CUDA is available (cycle
59, deploy `aeebffa`). Each fit uses

```python
device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
```

with model parameters and tensors moved transparently. On a
reference RTX 4070 Laptop (8 GB VRAM, CUDA 12.6) we measured

| Compute | CPU baseline | GPU | Speedup |
|---|---|---|---|
| `cae_3d_full` K=32 single scene | ~60 min | ~30 s | ~120x |
| Full `cae_3d_full` K-curve {4, 8, 16, 32} × 6 scenes | ~9-12 h | ~10 min | ~50x |
| 4-method × 2-N × 6-scene `deep_seed_stability` | hours | ~25 min | ~10-30x |
| ProdLDA + ETM × 6 scenes | ~30 min | ~1-2 min | ~20x |

GPU vs CPU determinism: cae_3d_full K=8 differs by ±0.010 ARI between
the two devices — well below the per-seed σ ≈ 0.05 that the
seed-stability matrix establishes. Methodological conclusions
(rankings, posterior dominance, ratios) are unchanged.

Without a GPU the same code runs end-to-end on CPU; only the
`cae_3d_full` K=16/K=32 cells become impractical (the full-patch
decoder grows quadratically in `K · B · P · P`). See
[`scripts/GPU_SETUP.md`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/scripts/GPU_SETUP.md)
for install instructions, sanity checks, and the device-agnostic
fallback path.

## 9.1 ETM — Embedded Topic Model (cycle 59)

The Dieng-Ruiz-Blei 2020 **Embedded Topic Model** ships alongside
ProdLDA in `build_neural_topic_models.py`. It replaces ProdLDA's
free-form `(K × V)` topic-word matrix with a **low-rank
factorisation** through learned word embeddings:

```
rho   ∈ R^{V × E}     # word embeddings (V vocab × E embed-dim)
alpha ∈ R^{K × E}     # topic embeddings (K topics × E embed-dim)
β_k   = softmax(rho @ alpha_k.T)   # topic-word distribution

theta = softmax(z),   z ~ Encoder(x)
recon ∝ theta @ β
```

The encoder is identical to ProdLDA's 2-layer MLP → (μ, logvar) of
latent z. Trained end-to-end via amortised variational inference
with the standard ELBO; no Pyro dependency, pure torch.

**Why ETM matters on hyperspectral band-frequency tokens**: the word
embeddings `rho` are constrained to be smooth in the embedding
space, which acts as a regulariser on the topic-word distributions.
On small vocabularies (V = 103-204 bands) this typically produces
**more semantically coherent topics** than ProdLDA's free-form
basis, where two arbitrary disjoint band subsets could carry
almost the same likelihood.

ETM outputs are written to
`data/derived/topic_variants/etm/<scene>.json` with the same
`phi` / `theta` / `top_words_per_topic` schema as ProdLDA, so
downstream comparisons (`build_cross_method_agreement`,
`build_topic_to_data`, the Workspace Topics tab) pick the variant
up automatically through the `topic_variants/<variant>/<scene>.json`
pattern.

## 9.2 Head-to-Head: LDA vs ProdLDA vs ETM (cycle 61)

Cycle 61 added [`build_neural_topic_comparison`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/data-pipeline/build_neural_topic_comparison.py)
to compute a direct head-to-head ranking of the three topic models on
the canonical 220-per-class stratified sample. Output:
`data/derived/neural_topic_comparison/<scene>.json` served at
`/api/neural-topic-comparison/{scene_id}`.

The builder loads each variant's `theta.npy` (LDA from
`data/local/lda_fits`, ProdLDA + ETM from
`data/local/topic_variants/<variant>`) — all on the same pixel set
because every fit uses `RANDOM_STATE = 42` for the stratified
sample. Per method it computes:

- KMeans(theta, K=n_classes) → ARI / NMI / silhouette vs ground-
  truth label
- Per-document theta entropy summary, normalised by log(K) to
  expose how "peaked" each variant's topic mixtures are

### KMeans-vs-label ARI ranking

| Scene | LDA | ProdLDA | ETM | Winner |
|---|---|---|---|---|
| Indian Pines | **+0.287** | +0.213 | +0.255 | LDA |
| Salinas | **+0.536** | +0.310 | +0.379 | LDA |
| Salinas-A | **+0.734** | +0.544 | +0.575 | LDA |
| Pavia U | +0.345 | +0.420 | **+0.426** | ETM |
| Kennedy SC | -0.000 | **+0.223** | +0.222 | ProdLDA (LDA collapses) |
| Botswana | **+0.367** | +0.167 | +0.258 | LDA |

Wins: **LDA 4/6, ETM 1/6, ProdLDA 1/6**.

### Three honest findings

1. **LDA is the strong baseline** for spectral topic modelling on
   band-frequency tokens. The symmetric Dirichlet prior + collapsed-
   Gibbs / variational inference on the `(K × V)` topic-word matrix
   already produces measurably more class-discriminative theta than
   either neural variant on most scenes. The neural variants do not
   reliably dominate.

2. **Kennedy SC topic-collapse rescue**: LDA on KSC produces ARI
   ≈ 0.000 — this is the same KSC topic-collapse issue documented
   since cycle 5, where the canonical LDA fit allocates >91% of
   probability mass to a single dominant topic. **Both neural
   variants rescue clustering quality to ~+0.22 ARI**. Practical
   implication: when the symmetric Dirichlet prior fails, neural
   topic models are the correct fallback rather than tuning α / η.

3. **ETM beats ProdLDA on 5/6 scenes**: word-embedding
   regularisation (low-rank V × E factorisation) is measurably more
   class-discriminative than ProdLDA's free-form (K × V) topic-word
   matrix, particularly on broad-class scenes (Botswana +0.091,
   Salinas +0.069). The smoothing in embedding space prevents the
   degenerate "two random disjoint band subsets carry similar
   likelihood" failure mode that ProdLDA can fall into.

### Operational consequence for the multi-axis framework

The existing rule "evaluate θ on the multi-axis battery, not on a
one-shot linear probe" continues to hold. But within the **topic
model family**:

- **Default to LDA** (Mallet / gensim canonical) for all 6 labelled
  scenes except KSC.
- **Use ETM as a second-pass option** when LDA struggles or when a
  smoother embedding-aligned topic basis is desired.
- **Use ProdLDA only on collapse-prone scenes** (KSC, where it
  marginally beats ETM) — otherwise it is dominated by ETM.

The deep encoders (CAE-1D / 2D / 3D, β-VAE) remain a **separate**
methodological axis: they compete with theta as flat compressions
in B-1 / B-4, not as topic models. See
[Bayesian Method Comparison §2.5](Bayesian-Method-Comparison) for
the decisive Bayesian evidence that softmaxed deep latents do not
recover θ's gating advantage.

## 9.3 Coherence-vs-Discriminability Tradeoff (cycle 62)

Cycle 62 extends `build_neural_topic_comparison` (v0.2) to compute
**topic coherence** (c_v / c_npmi / u_mass via gensim
`CoherenceModel`) on the top-15 words per topic for each variant,
on the same canonical 220-per-class stratified sample. The
expected metric on band-frequency tokens is **c_v** (Röder 2015
sliding-window) — the doc-cooccurrence-based c_npmi and u_mass
saturate to ≈ 0 because almost every document contains every
band-token.

c_v topic coherence (top-15, single-seed):

| Scene | LDA | ProdLDA | ETM |
|---|---|---|---|
| Indian Pines | +0.450 | **+0.648** | +0.363 |
| Salinas | +0.407 | **+0.640** | +0.295 |
| Salinas-A | +0.409 | **+0.484** | +0.396 |
| Pavia U | +0.637 | **+0.666** | +0.649 |
| Kennedy SC | +0.556 | **+0.821** | +0.590 |
| Botswana | +0.473 | **+0.788** | +0.411 |

**ProdLDA wins coherence on every scene (6/6).**

This is the **textbook coherence-vs-discriminability tradeoff
exposed at scene level**:

- **ProdLDA** wins coherence (6/6) but loses ARI (4/6 to LDA in
  cycle 61). Free-form `(K × V)` learning produces internally
  tight topics that do not align with class structure.
- **LDA** wins ARI (4/6) but loses coherence (0/6). The symmetric
  Dirichlet prior produces less coherent but more class-aligned
  theta.
- **ETM** lands between on both axes — slight ARI gain over
  ProdLDA, slight c_v regression. The word-embedding regulariser
  smooths ϕ in `(rho × alpha.T)` space but does not push
  coherence past ProdLDA's free-form maximum.

**Operational rule shipped in the Benchmarks card**: pick the
topic family by the **downstream task**, not by coherence alone:

- Class clustering / inference → **LDA** (or neural fallback when
  LDA collapses on a scene like KSC)
- Interpretability cards / topic-vocabulary tables / Workspace
  Topics tab → **ProdLDA** for higher coherence
- Both matter / safe middle → **ETM**

## 9.4 Multi-Seed Stability for Neural Topic Models (cycle 63)

The cycle 61 + 62 single-seed numbers leave open whether per-scene
rankings are robust to seed initialisation. Cycle 63 closes this
gap with a multi-seed sweep:

[`build_neural_topic_seed_stability.py`](https://github.com/fsantibanezleal/CAOS_LDA_HSI/blob/main/data-pipeline/build_neural_topic_seed_stability.py)
runs **N=5 seeds** per scene for both ProdLDA and ETM,
parametrised by `CAOS_NEURAL_TOPIC_SEEDS`. `fit_prodlda` and
`fit_etm` accept an explicit `seed` argument (default
`RANDOM_STATE` for back-compat). Per seed it computes:

- KMeans(theta, K=n_classes) → ARI / NMI vs ground-truth label
- c_v topic coherence on top-15 words per topic
  (`processes=1` to avoid pthread errors that surface in long
  multi-seed sweeps)

Then aggregates **mean / std / min / max** across seeds. Output:
`data/derived/neural_topic_seed_stability/<scene>.json` served at
`/api/neural-topic-seed-stability/{scene_id}`.

GPU-accelerated via cycle 59 — full 60-fit sweep
(2 methods × 5 seeds × 6 scenes) completes in **~25 min on RTX
4070 Laptop**.

Mean ± std across N=5 seeds:

| Scene | ProdLDA ARI | ETM ARI | ProdLDA c_v | ETM c_v |
|---|---|---|---|---|
| Indian Pines | +0.165 ± 0.003 | **+0.257 ± 0.003** | **+0.630 ± 0.012** | +0.357 ± 0.019 |
| Salinas | +0.306 ± 0.008 | **+0.456 ± 0.027** | **+0.616 ± 0.011** | +0.354 ± 0.132 |
| Salinas-A | +0.552 ± 0.015 | **+0.584 ± 0.017** | **+0.465 ± 0.010** | +0.351 ± 0.015 |
| Pavia U | +0.413 ± 0.015 | **+0.458 ± 0.023** | **+0.786 ± 0.050** | +0.694 ± 0.047 |
| Kennedy SC | +0.195 ± 0.017 | **+0.209 ± 0.008** | **+0.654 ± 0.037** | +0.603 ± 0.003 |
| Botswana | +0.169 ± 0.004 | **+0.267 ± 0.007** | **+0.780 ± 0.002** | +0.412 ± 0.020 |

### Findings under variance estimation

1. **ETM beats ProdLDA on ARI on every scene (6/6)** — the cycle
   61 single-seed "5/6" finding was conservative. With variance
   estimates, ETM dominates clustering quality everywhere; margins
   range from +0.014 (KSC) to +0.150 (Salinas).

2. **ProdLDA beats ETM on c_v on every scene (6/6)** — the cycle
   62 finding holds with seed averaging.

3. **Variance is small** (all ARI σ ≤ 0.03; all c_v σ ≤ 0.05
   except ETM Salinas σ=0.13 indicating one outlier seed). Both
   methods are stable across initialisations on band-frequency
   tokens.

4. **The coherence-vs-discriminability tradeoff is robust to seed
   averaging** — not a single-seed artifact. ETM ⪰ ProdLDA on ARI
   while ProdLDA ⪰ ETM on c_v decisively across all 6 scenes.

The Benchmarks `NeuralTopicComparisonSection` now displays mean ±
std for ProdLDA / ETM; LDA stays single-seed (per-seed LDA
stability is in the Workspace stability tab via `topic_stability`
and `deep_seed_stability` for the deep encoders).

## 10. Public Endpoints

| Endpoint | Returns |
|---|---|
| `/api/representations` | Index of all method × scene combinations available |
| `/api/representations/{method}/{scene_id}` | Latent stats, reconstruction RMSE, K-means ARI vs label, PCA-projected scatter |
| `/api/deep-seed-stability/{scene_id}?method=cae_1d_8` | Pairwise seed-pair ARI + Procrustes for the requested method |
| `/api/deep-anomaly/{scene_id}` | Per-document recon RMSE + Spearman ρ vs misclassification |
| `/api/linear-probe-panel/{scene_id}` | B-1 fair-baseline panel including all deep K-variants |
| `/api/mutual-information/{scene_id}` | B-4 MI between every K-dim compression and the label |

See [Backend Architecture](Backend-Architecture-and-Payloads) for the
exact payload schemas.

## 11. Reproducibility Recipe

To reproduce the canonical multi-K + multi-method sweep on a fresh
machine:

```bash
# 1. Create the pipeline venv with torch + sklearn + scipy
python -m venv .venv-pipeline
.venv-pipeline/Scripts/pip install -r data-pipeline/requirements.txt

# 2. Run the canonical K=8 sweep (4 deep methods × 6 scenes)
.venv-pipeline/Scripts/python.exe data-pipeline/build_representations.py

# 3. Multi-K sweep (CAE-1D, β-VAE at K∈{4,6,8,10,12,16,32};
#    CAE-2D, CAE-3D at K∈{4,8,16,32}). Use the env var to filter:
CAOS_REPR_FILTER=cae_1d_4,cae_1d_16,cae_1d_32 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_representations.py

# 4. Seed stability with N seeds:
CAOS_DEEP_SEED_METHOD=cae_1d_8 \
CAOS_DEEP_SEED_N=15 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_deep_seed_stability.py

# 5. β-sweep:
CAOS_REPR_FILTER=beta_vae_b1_8,beta_vae_b2_8,beta_vae_b8_8,beta_vae_b16_8 \
    .venv-pipeline/Scripts/python.exe data-pipeline/build_representations.py

# 6. Anomaly indicators:
.venv-pipeline/Scripts/python.exe data-pipeline/build_deep_anomaly.py

# 7. Refresh the manifest and audit:
.venv-pipeline/Scripts/python.exe data-pipeline/curate_for_web.py
.venv-pipeline/Scripts/python.exe data-pipeline/audit_manifest.py
```

All four deep encoders fix `torch.manual_seed(seed)` per fit and
keep the sklearn PRNG fixed in the K-means and probe steps.
Outputs are deterministic given the seed.
