# Offline Validation and Benchmarks

## Why Offline Validation Comes First

The web app is not the full scientific laboratory. It is a compact
projection of selected outputs.

That means the real method has to be validated offline first. The public
question is not whether one topic plot can be generated. It is whether the
representation, model, and interpretation remain defensible under
comparison and perturbation.

## Validation Contract

Every meaningful result should answer:

1. what family of data is being used
2. what recipe produced the corpus
3. what baseline methods were compared
4. what supervision exists
5. what validation checks passed or failed
6. what caveats still block stronger claims

## Current Versioned Validation Artifacts

The repository currently versions:

- `data/manifests/local_validation_matrix.json`
- `data/derived/core/local_dataset_inventory.json`
- `data/derived/core/local_core_benchmarks.json`
- `data/derived/core/hidsag_subset_inventory.json`
- `data/derived/core/hidsag_curated_subset.json`
- `data/derived/core/hidsag_region_documents.json`
- `data/derived/core/hidsag_band_quality.json`
- `data/derived/core/hidsag_preprocessing_sensitivity.json`
- `data/derived/corpus/corpus_previews.json`
- `data/derived/baselines/segmentation_baselines.json`

These files matter because they are compact, inspectable, and regenerate
from explicit local workflows.

## Current Coverage Snapshot

At the current documented checkpoint, the local validation core already
includes:

- `21` cataloged datasets
- `10` datasets with local raw evidence
- about `31.595 GB` of indexed local raw footprint
- `4` labeled scene benchmark runs
- `4` topic-stability runs
- `1` unlabeled scene benchmark run
- `3` NMF or unmixing-style runs
- `1` spectral-library grouping run
- `5` measured-target Family D runs

## Baseline Methods Used Or Planned

### Topic-side methods

- scikit-learn LDA over count-like corpora
- repeated multi-seed topic stability checks
- planned PM-LDA or semi-supervised PM-LDA comparisons

### Non-topic comparison methods

- raw spectral classifiers or regressors
- PCA-based models
- KMeans
- Gaussian Mixture Models
- hierarchical clustering
- SLIC superpixels
- SAM or cosine reference matching
- NMF or unmixing-style decompositions

Each baseline must answer a question, not just occupy screen space.

## Main Validation Blocks

### 1. Corpus integrity

Check:

- vocabulary size
- document count
- zero-token documents
- document-length distribution
- token reversibility

Fail when:

- token meaning cannot be reconstructed
- region documents lose geometry provenance

### 2. Topic stability

Check:

- repeated fits across seeds
- matched-topic similarity
- dead or collapsed topic counts
- topic-mixture variance

Fail when:

- a single seed is treated as definitive
- topic identities drift heavily with no reporting

### 3. Quantization sensitivity

Check:

- vocabulary growth
- sparsity changes
- topic stability changes
- label or target alignment changes

Fail when:

- a small quantization tweak changes the interpretation radically and the
  public result ignores it

### 4. Document-definition sensitivity

Check:

- pixel vs patch vs ROI vs superpixel vs measurement support
- spectra count per document
- class purity
- spatial coherence
- predictive value shifts

Fail when:

- region methods are shown without stating how regions were created

### 5. Reference alignment

Check:

- nearest material references
- agreement across normalized or raw comparisons
- wavelength calibration caveats

Fail when:

- reference neighbors are treated as final material IDs

### 6. Spatial coherence and segmentation

Check:

- superpixel statistics
- label purity when available
- segment size distribution
- qualitative topic-vs-segmentation behavior

Fail when:

- SLIC or clustering is decorative instead of comparative

### 7. Supervised downstream value

Check:

- train/test split definition
- target definitions
- raw baseline metrics
- topic-mixture metrics
- routed or hierarchical model metrics

Fail when:

- topic routing is presented as success while weaker than simpler models

### 8. Preprocessing and bad-band sensitivity

Check:

- band masking policy
- SNV or derivative policy
- target sensitivity to preprocessing changes
- topic activity changes

Fail when:

- preprocessing gains are confused with modelling gains

## HIDSAG-Specific Lessons Already Visible

Current Family D evidence already shows:

- stronger split design can collapse optimistic earlier scores
- preprocessing can dominate downstream results
- topic activity can remain partially collapsed even when raw baselines are
  strong
- region-topic features are promising but not yet uniformly defendable

That is precisely why offline validation must lead the project.

## Publication Gate

An offline artifact becomes a candidate for the public app only when it
is:

- compact
- reproducible
- interpretable
- tied to a clear methodological question
- backed by enough validation to avoid misleading claims

## Public Interpretation Rule

The app should expose a compact validation layer rather than hide it.

Users should be able to see:

- what is stable
- what is exploratory
- what is only heuristic
- what remains a research artifact

