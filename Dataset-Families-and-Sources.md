# Dataset Families and Sources

## Dataset Philosophy

CAOS LDA HSI is local-first. That means three constraints are kept
separate:

1. `local validation`: raw files may be large if they are reproducible and
   scientifically useful
2. `public repository`: raw archives should not be committed blindly
3. `public app`: only compact, versioned, inspectable subsets should be
   shipped

The project organizes datasets by methodological family, not by one flat
catalog.

## Family A: Individual Spectra With Labels Or Measurements

### Definition

Each item is one spectrum or one aggregated spectrum. It may carry:

- a material label
- a class or sample ID
- a measured response variable

### Why this family matters

- simplest route to one-spectrum documents
- strongest route to spectral-library alignment
- good environment for controlled tokenization experiments
- relevant for minerals, clays, vegetation references, soils, and
  man-made materials

### Current public/local anchors

#### USGS Spectral Library Version 7

- role: compact material-reference workflows
- current use: curated AVIRIS and Sentinel-2 compatible slices
- public source:
  <https://www.usgs.gov/publications/usgs-spectral-library-version-7>

#### ECOSTRESS Spectral Library

- role: planned Family A expansion
- current state: public metadata path reproduced, bulk compact export path
  still not treated as anonymous and stable
- public source:
  <https://speclib.jpl.nasa.gov/library>

### Valid document recipes

- one spectrum as one document
- magnitude phrase
- band-frequency counts
- band-magnitude words
- absorption and shape words once wavelength handling is strong enough

### Main public caution

Nearest reference does not mean identification.

## Family B: Spectral Images With Pixel Labels

### Definition

Each dataset is an HSI or MSI cube with pixel-level or region-level class
labels available for validation.

### Why this family matters

- tests whether topic mixtures preserve class structure
- enables controlled comparison with supervised baselines
- allows patch, ROI, or superpixel document experiments

### Current local anchors

#### Indian Pines corrected

- role: compact agricultural benchmark
- supervision: pixel labels

#### Salinas corrected and Salinas-A

- role: agricultural and soil benchmark with richer spatial structure
- supervision: pixel labels

#### Pavia University

- role: urban material benchmark
- supervision: pixel labels

#### Kennedy Space Center

- role: wetland and vegetation benchmark
- supervision: pixel labels

#### Botswana

- role: wetland, vegetation, and soil benchmark
- supervision: pixel labels

### Official benchmark source

UPV/EHU Hyperspectral Remote Sensing Scenes:
<https://www.ehu.eus/ccwintco/index.php/Hyperspectral_Remote_Sensing_Scenes>

### Candidate expansions

- EuroSAT:
  <https://github.com/phelber/EuroSAT>
- BigEarthNet:
  <https://bigearth.net/>
- WHU-Hi:
  <https://rsidea.whu.edu.cn/e-resource_WHUHi_sharing.htm>
- HyRANK:
  see the ISPRS benchmark context summarized in
  <https://www.isprs.org/society/si/SI-2017/ISPRS-SI2017-TC3_WG4_Karantzalos_Report.pdf>
- Houston 2013:
  <https://www.grss-ieee.org/community/technical-committees/2013-ieee-grss-data-fusion-contest/>

### Main public caution

Topic maps should never be compared to labels without stating the document
definition, feature space, and supervision conditions.

## Family C: Spectral Images Without Labels

### Definition

Each dataset is an image-like spectral object without reliable bundled
ground truth for the intended workflow.

### Why this family matters

- exploratory topic or regime structure
- spatial coherence tests
- spectral-library neighborhood comparisons
- unmixing or NMF baseline comparisons

### Current local anchors

#### Cuprite AVIRIS reflectance

- role: mineral and clay exploratory scene
- supervision: no bundled ground-truth labels in the app workflow
- source path: UPV/EHU scene mirror plus AVIRIS context

#### Samson, Jasper Ridge, Urban ROIs

- role: compact unmixing-style comparison scenes
- source family: Borsoi MUA Sparse Unmixing set

#### MicaSense field samples

- role: field MSI transfer and heuristic stratum evidence
- current supervision: heuristic only
- public source:
  <https://sample.micasense.com/>

### Main public caution

These datasets are useful for exploratory structure and comparison, not
for unqualified semantic claims.

## Family D: Regions With Measurements Or External Variables

### Definition

Each document corresponds to a sample support, region, field plot, core
window, or grouped observation carrying real measured targets.

### Why this family matters

This is the strongest route from spectral variability to defendable
inference.

### Current anchor: HIDSAG

HIDSAG is the key Family D dataset in the current project state.

Its public paper:
<https://www.nature.com/articles/s41597-023-02061-x>

Current local subsets already integrated:

- `GEOMET`
- `MINERAL1`
- `MINERAL2`
- `GEOCHEM`
- `PORPHYRY`

Why it matters:

- sample-level geometallurgical or mineralogical targets exist
- VNIR and SWIR modalities are available
- hierarchical sample and measurement support structure is real
- it supports the hardest public question:
  can region-topic features contribute to measured-target prediction

### Main public caution

Family D is promising, but it is still under active validation. Topic
features do not automatically beat raw or PCA-style baselines.

## Availability States Used By The Project

The project distinguishes:

- `local raw`: raw source is available locally for regeneration
- `derived`: compact export exists and can be served publicly
- `external`: source is relevant but not locally reproduced
- `access-gated`: source exists but requires access workflow not treated as
  anonymous/public
- `planned`: candidate source not yet integrated

## Public Dataset Rules

- do not treat catalog entries as implemented datasets
- do not treat unlabeled exploratory scenes as semantic truth
- do not claim a reproducible public acquisition path when access is still
  blocked
- do not ship full archives if the product only needs compact subsets

