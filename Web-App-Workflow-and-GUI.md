# Web App Workflow and GUI

## Public Product Status

The live app demonstrates that:

- FastAPI + React integration works
- compact scientific payloads can be served publicly
- bilingual UI and theming work

But the live app is still a checkpoint, not the final accepted workflow.

## The Rejected Direction

The project explicitly rejects:

- flat mixed dataset navigation
- center-panel chart dumping
- topic outputs shown before corpus definition
- generic decorative analytics with weak methodological framing

## The Accepted Direction

The accepted app must function as a scientific workspace with a guided
sequence.

The intended flow is:

1. choose a dataset family
2. inspect available evidence
3. inspect or choose a corpus recipe
4. inspect topic results only after the corpus is explicit
5. compare against non-topic baselines
6. inspect inference only when labels or measurements exist
7. inspect validation and caveats

The rebuilt GUI should anchor this sequence in the public interactive
subset registry exposed through `/api/interactive-subsets`.

## Core GUI Principle

One screen state should answer one methodological question.

The app should not try to show every chart at once.

## Current And Target Interface Models

### Current checkpoint shell

The current public shell still reflects an older workbench-style
integration of:

- scene evidence
- topic matrices
- spectral-library comparisons
- diagnostics

That shell is useful as a technical checkpoint, but it is too close to a
chart aggregation surface.

### Target reset shell

The target shell is based on `Context + Workspace`.

#### Context

Context answers:

- what family is active
- what dataset is active
- what recipe is active
- what workflow step is active

#### Workspace

Workspace answers:

- what scientific question is being inspected right now

Expected workspace views:

- evidence
- corpus builder
- topic results
- baseline comparison
- inference
- validation

## Required Public GUI Features

### Family selector

The first explicit decision should be methodological family, not a long
mixed dataset list.

Within each family, the GUI should list only compact subsets that are
already `ready` or intentionally shown as `prototype`.

### Dataset cards

Cards should expose:

- dataset name
- modality
- supervision state
- availability state
- why the dataset is useful

### Evidence-first surface

Before topic plots, the user should see:

- image preview if one exists
- spectra or spectral distributions
- label or measurement evidence if it exists
- caveats where supervision is absent

### Corpus builder

The app must make these visible:

- alphabet
- word
- document
- normalization
- quantization
- example tokens
- document count
- vocabulary size

### Topic result surface

Only after the corpus is explicit should the app show:

- topic-word distributions
- topic band profiles
- topic mixtures
- topic maps or region summaries

### Baseline comparison surface

Comparisons should include purpose and caveat.

Examples:

- SLIC superpixels
- KMeans or GMM
- SAM-style nearest references
- NMF or unmixing baselines
- raw or PCA supervised baselines

### Inference surface

This surface should appear only when:

- labels exist
- or measured targets exist

It should expose:

- target definition
- split definition
- metric summary
- baseline comparison
- failure notes

### Validation surface

This should summarize:

- topic stability
- quantization sensitivity
- document-definition sensitivity
- preprocessing sensitivity
- label or measurement alignment
- reference alignment caveats

## Public Content Rules For The GUI

- the GUI can be bilingual through i18n
- technical documents and code remain English
- the GUI must distinguish exploratory structure from validated evidence
- unlabeled results must keep visible caveats

## What The GUI Must Not Pretend To Be

The GUI is not:

- the only place where science happens
- a full replacement for the local validation lab
- a place to hide uncertainty behind visual polish

Its job is to make validated compact evidence inspectable and usable.

## Current Frontend Development Direction

The repository is moving toward:

- family-filtered navigation
- interactive subset gating before deeper payload loading
- evidence-first states
- corpus previews as first-class objects
- explicit baseline views
- explicit validation views

That is the correct direction for a robust public scientific product.

