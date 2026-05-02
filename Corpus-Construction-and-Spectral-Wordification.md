# Corpus Construction and Spectral Wordification

## Why This Layer Matters

Topic models operate on discrete documents. Spectral data are not
discrete documents by default.

The translation from spectra to corpus is therefore the central modelling
problem in CAOS LDA HSI.

## Core Definitions

- `alphabet`: the set of spectral symbols that can be emitted
- `word`: one emitted token or weighted event
- `document`: one modelling object such as a spectrum, patch, ROI,
  superpixel, or measurement support
- `corpus`: the collection of comparable documents produced by one recipe
- `topic`: distribution over words
- `topic mixture`: distribution over topics for a document

Every public topic result must remain tied to these definitions.

## Design Questions

Any corpus recipe must answer:

1. what is the document boundary
2. what is the token vocabulary
3. what physical meaning does each token preserve
4. what normalization or preprocessing is applied before tokenization
5. how reversible is the representation
6. what information is lost

## Current Representation Families

### 1. Magnitude phrase

Each band emits a quantized intensity token.

Example intuition:

- wavelength order is preserved by position in the phrase
- magnitude is preserved only through quantized level

Strengths:

- simple
- small vocabulary
- useful as explanatory baseline

Risks:

- wavelength identity becomes weak if position is ignored
- subtle absorption structure may be lost

### 2. Band-frequency counts

Each band acts like a word and magnitude contributes count-like weight.

Strengths:

- maps naturally to classical count-vector LDA
- simple to compare across scenes

Risks:

- high-energy bands can dominate
- count construction must be normalized carefully

### 3. Band-magnitude words

Each token combines a band identity with a quantized magnitude.

Example style:

- `b042_q07`
- `2200nm_q03`

Strengths:

- preserves wavelength plus magnitude
- easy to explain
- currently the most practical general recipe

Risks:

- vocabulary grows quickly
- sparse corpora become harder to stabilize

### 4. Region documents

A document is not one spectrum but one aggregated support:

- patch
- ROI
- class region
- SLIC superpixel
- sample support

Strengths:

- directly tests the central project thesis
- preserves within-support variability
- suitable for Family D measured targets

Risks:

- semantics depend on region-generation policy
- mixed supports can blur supervision

### 5. Absorption and shape words

Planned tokens will encode:

- local slopes
- curvature
- continuum-removed absorption depth
- absorption center
- absorption width
- band ratios or shape bins

Strengths:

- more aligned with mineral and clay interpretation
- less dependent on raw reflectance alone

Risks:

- requires calibrated wavelengths
- bad-band handling becomes critical
- can inject too much prior structure if not controlled

## Document Choices

The project intentionally treats document definition as a scientific
variable.

Possible documents include:

- one pixel
- one sampled spectrum
- one fixed patch
- one ROI
- one class-conditioned region
- one SLIC superpixel
- one measurement support
- one hierarchical sample -> region -> spectrum object

Document choice strongly affects:

- document length
- class purity
- spatial coherence
- topic stability
- downstream predictive value

## Metadata Every Corpus Needs

At minimum, a corpus preview or build should carry:

- dataset id
- family id
- recipe id
- vocabulary size
- document count
- zero-token document count
- document-length distribution
- token examples
- reversible token examples
- caveats

For region documents, add:

- geometry provenance
- spectra count per document
- label or measurement coverage where available

## Current Public Artifacts

The repository already versions compact corpus previews in:

- `data/derived/corpus/corpus_previews.json`

These are intended to prove that topic charts do not have to be displayed
before the corpus is explicit.

Current preview coverage includes:

- USGS magnitude-phrase documents
- USGS band-frequency documents
- Salinas-A band-magnitude documents
- Salinas class-region documents
- Cuprite band-magnitude documents with unlabeled caveats

## Risks To Track Publicly

### Quantization sensitivity

Small bin changes can alter topic behavior. Public summaries should expose
that instability rather than hide it.

### Vocabulary explosion

Band-magnitude schemes can grow too fast without a sparsity strategy.

### Loss of wavelength meaning

Some compact token families simplify interpretation but weaken the
 physical link to the original spectrum.

### Boundary dependence

Region-document topic semantics depend on patch, ROI, or superpixel
 generation.

### Preprocessing leakage

Sometimes preprocessing policy drives more change than document design.
That is especially important for HIDSAG.

## Public Modelling Rule

No public topic result should appear without:

- the recipe name
- the alphabet definition
- the word definition
- the document definition
- the corpus caveat

