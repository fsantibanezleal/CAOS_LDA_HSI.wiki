# HIDSAG Family D Workflows

## Why HIDSAG Matters

HIDSAG is the strongest current bridge between exploratory spectral topic
structure and real measured targets.

Unlike a pure spectral library or a purely labeled benchmark scene,
HIDSAG provides:

- sample-level geometallurgical or mineralogical variables
- VNIR and SWIR spectral data
- multiple measurement supports
- a natural route to hierarchical documents

Public paper:
<https://www.nature.com/articles/s41597-023-02061-x>

## Current Local Coverage

The current local workflow already covers five subsets:

- `GEOMET`
- `MINERAL1`
- `MINERAL2`
- `GEOCHEM`
- `PORPHYRY`

These subsets are not all identical in structure or difficulty.

## Why Family D Is Harder Than A Scene Demo

Family D asks stronger questions:

- can spectral variability support real prediction
- does region aggregation help
- do topic features add anything beyond raw or PCA-like baselines
- can hierarchical sample -> region -> spectrum design improve inference

Those questions are much harder than generating a visually interesting
topic map.

## Current Public Artifact Chain

The repository already versions compact HIDSAG-related outputs:

- `hidsag_subset_inventory.json`
- `hidsag_curated_subset.json`
- `hidsag_region_documents.json`
- `hidsag_band_quality.json`
- `hidsag_preprocessing_sensitivity.json`
- Family D sections inside `local_core_benchmarks.json`

This means the project can expose HIDSAG methodology publicly without
shipping the raw archives.

## Current Structure Captured Publicly

The public compact state already preserves:

- subset codes
- sample and measurement hierarchy
- selected target metadata
- wavelength vectors extracted from HDF5 attributes
- per-cube mean and standard-deviation spectra
- `3 x 3` patch-region document exports for local validation

## Current Reading By Subset

### MINERAL1

This subset currently demonstrates why split discipline matters.

Main lesson:

- naive cross-validation can look overly optimistic
- process-aware grouped splits reduce that optimism substantially

Public meaning:

- Family D claims need real split design, not just repeated random folds

### MINERAL2

This subset is small and difficult.

Main lesson:

- patch-region topic mixtures show some improvement on selected tasks
- sample scarcity makes strong conclusions dangerous

Public meaning:

- small measured-target datasets can be useful for methodology stress
  tests, but they do not justify broad public claims

### GEOMET

Main lesson:

- raw or PLS-style baselines remain strong
- topic-region structure is more active than in earlier collapsed passes
- activation is not the same as predictive superiority

Public meaning:

- topic structure can become more plausible without necessarily beating
  simpler baselines

### GEOCHEM

Main lesson:

- multi-measurement supports make hierarchical modelling meaningful
- positive regression signal exists on selected targets
- preprocessing effects are large

Public meaning:

- HIDSAG can support real region-based measured-target workflows, but the
  preprocessing caveat must remain visible

### PORPHYRY

Main lesson:

- group-aware validation is essential
- selected targets are highly preprocessing-sensitive
- current mineral-regression signal remains weak and unstable overall

Public meaning:

- dramatic gains under one preprocessing policy do not automatically
  validate the overall topic workflow

## Why Bad-Band Policy Matters

HIDSAG pushes the project into wavelength-aware, modality-aware behavior.

Bad-band handling is not just cleanup. It can alter:

- topic activity
- regression quality
- class balance behavior
- apparent success of region-topic features

The current public artifact chain already exposes a heuristic band-quality
summary and preprocessing-sensitivity benchmark. That is useful, but it is
not the final answer. Source-aware sensor masks remain a priority.

## Recommended Public Interpretation

The safest public framing today is:

- HIDSAG is the strongest measured-target validation family in the
  project
- compact public artifacts already show real hierarchical structure
- preprocessing and split design materially affect the outcome
- topic-routed and region-topic models are still active research, not
  finished product claims

## What Must Improve Before Stronger Public Claims

1. source-aware bad-band masks
2. stronger grouped split policies across all subsets
3. clearer model cards per selected target
4. better absorption and shape representations
5. more stable topic activity under preprocessing changes

