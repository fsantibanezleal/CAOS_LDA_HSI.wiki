# Public Interactive Subset Layer

## Why This Layer Exists

The rebuilt app should not load "whatever data happens to be available."

It needs one explicit public gating layer that answers:

- which compact slices are actually fit for the app
- which slices are still prototypes
- which claims are supported
- which claims remain blocked
- which workflow steps are ready for each slice

That layer now lives in the repository as
`data/manifests/interactive_subsets.json` and is exposed through
`/api/interactive-subsets`.

## What The Payload Does

The payload is a compact registry of public subset descriptors.

Each subset descriptor records:

- methodological family
- primary dataset
- related datasets if the pack spans more than one compact asset
- recipe ids
- baseline ids
- workflow-step readiness:
  evidence, corpus, topics, baselines, inference, validation
- validation-block readiness
- concrete supporting artifacts and endpoints
- supported public claims
- blocked public claims
- caveats
- next steps

This is not a benchmark dump. It is the public translation layer between
the local validation core and the future GUI.

## Status Semantics

### `ready`

The compact slice already has enough public evidence to enter the rebuilt
workflow.

This does not mean the scientific problem is solved. It means the app can
show the slice honestly with compact evidence, explicit caveats, and
enough method metadata to make the workflow coherent.

### `prototype`

The slice is scientifically important and already represented in compact
artifacts, but one or more workflow steps are still missing a proper
public contract.

Typical reasons:

- topic summaries exist only inside large benchmark payloads
- validation is present but not yet distilled into compact cards
- inference metrics exist but no public model cards are approved
- region-document or preprocessing outputs are still too dense for the
  app

### `blocked`

This status appears at workflow-step or validation-block level when a
subset must not expose a capability yet.

Examples:

- unlabeled data must not expose supervised inference
- mineral identification claims are blocked without calibrated wavelength
  handling and stronger validation
- Family D predictive views are blocked until target cards and model
  cards exist

## Why This Matters For The GUI

The rebuilt app is meant to follow:

1. family
2. evidence
3. corpus
4. topics
5. baselines
6. inference
7. validation

Without a public subset registry, the GUI would have to infer readiness
from many unrelated payloads. That is fragile and easy to misrepresent.

With the registry:

- the left-side context can list only subsets that belong to the chosen
  family
- the workspace can enable only the workflow steps that are honest for
  the chosen subset
- the right-side explanation panel can state what is supported and what
  remains blocked

## Current First-Pass Public Subsets

The first-pass registry includes four curated entries.

### USGS Material-Reference Slice

Family:

- Family A, individual spectra

Role:

- compact one-spectrum documents
- tokenization preview
- reference-group alignment

Current status:

- evidence and corpus are ready
- topic and validation views are still prototype-level
- supervised inference is blocked

### Salinas Labeled Scene Pack

Family:

- Family B, labeled spectral images

Role:

- compact evidence-first labeled scene workflow
- corpus previews
- topic summaries
- SLIC baseline
- labeled-scene benchmark and stability anchor

Current status:

- this is the strongest current public pack for the full rebuilt flow

### Cuprite Exploratory Mineral Pack

Family:

- Family C, unlabeled spectral images

Role:

- exploratory topic structure
- spatial grouping
- reference alignment
- explicit no-ground-truth framing

Current status:

- ready for an exploratory app workflow
- supervised inference remains blocked
- topic-stability still needs a compact export

### HIDSAG Family D Validation Window

Family:

- Family D, regions or sample supports with measurements

Role:

- public-facing window into the strongest measured-target local workflow

Current status:

- still prototype-level
- valuable because it defines what a serious Family D app surface should
  become
- not ready for public predictive claims

## Design Consequences

The payload makes one design rule explicit:

The public app should navigate by compact validated subset, not by a flat
mixed list of everything the repository has ever touched.

That allows the app to be:

- more honest
- more stable
- easier to explain
- better aligned with the local validation core

## What This Payload Must Not Become

It should not become:

- a hidden benchmark warehouse
- a replacement for the local validation core
- a place to smuggle unsupported claims into the GUI
- a list of aspirational future datasets with no compact evidence

Its job is narrower:

Expose only the compact slices that have earned a place in the public
workflow, and state clearly why.
