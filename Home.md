# CAOS LDA HSI Wiki

CAOS LDA HSI is a local-first research and validation project about
probabilistic topic modelling over multispectral and hyperspectral data.

The project thesis is not "topic modelling looks interesting on spectral
data." The real question is whether spectral variability can be
represented as a corpus, compared with non-topic baselines, and used
carefully for explanation or inference when labels or measurements exist.

## What This Wiki Covers

This public wiki is the deep public documentation layer for:

- theory and methodological framing
- dataset families, source strategy, and acquisition constraints
- corpus construction and spectral wordification
- offline validation and benchmark interpretation
- backend architecture and typed payload structure
- the public interactive subset layer that gates what actually reaches
  the app
- local reproduction of public results
- current and target GUI/workspace design

## What This Wiki Does Not Cover

This wiki intentionally excludes:

- deployment procedures
- VPS or infrastructure details
- credentials, tokens, or private operational runbooks
- any instruction that would leak private maintenance state

The public repositories are `CAOS_LDA_HSI` and `CAOS_LDA_HSI.wiki`.
Operational deployment documentation is maintained separately and is not
mirrored here.

## Read By Track

### If you want the scientific idea first

1. [Scientific Thesis and Method](Scientific-Thesis-and-Method)
2. [Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification)
3. [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks)

### If you want to understand the datasets

1. [Dataset Families and Sources](Dataset-Families-and-Sources)
2. [HIDSAG Family D Workflows](HIDSAG-Family-D-Workflows)
3. [References](References)

### If you want to reproduce results locally

1. [Local Reproduction Guide](Local-Reproduction-Guide)
2. [Backend Architecture and Payloads](Backend-Architecture-and-Payloads)
3. [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks)

### If you want the product and GUI view

1. [Web App Workflow and GUI](Web-App-Workflow-and-GUI)
2. [Backend Architecture and Payloads](Backend-Architecture-and-Payloads)
3. [Scientific Thesis and Method](Scientific-Thesis-and-Method)

## Current Public State

- the backend, data pipeline, and local validation core are more mature
  than the current public SPA
- the live web app is a technical checkpoint, not the final accepted
  product workflow
- the next major product milestone is to rebuild the app around dataset
  families, evidence, corpus definition, topic results, baseline
  comparison, inference, and validation

## Project Structure At A Glance

- `app/`: FastAPI backend
- `frontend/`: React + Vite SPA
- `research_core/`: reusable local validation helpers
- `data/`: manifests, derived payloads, and ignored raw-data location
- `data-pipeline/`: acquisition, derivation, and benchmark scripts
- `docs/`: repository-local technical documents
- `legacy/`: historical material not treated as active product truth

## Public Documentation Principles

- all technical documentation is written in English
- only the web UI is bilingual through i18n
- strong claims require explicit caveats and validation
- unlabeled exploratory structure must never be presented as semantic
  truth
- compact public assets must remain traceable to reproducible local
  workflows

## Main Wiki Pages

- [Scientific Thesis and Method](Scientific-Thesis-and-Method)
- [Dataset Families and Sources](Dataset-Families-and-Sources)
- [Corpus Construction and Spectral Wordification](Corpus-Construction-and-Spectral-Wordification)
- [Offline Validation and Benchmarks](Offline-Validation-and-Benchmarks)
- [HIDSAG Family D Workflows](HIDSAG-Family-D-Workflows)
- [Backend Architecture and Payloads](Backend-Architecture-and-Payloads)
- [Public Interactive Subset Layer](Public-Interactive-Subset-Layer)
- [Local Reproduction Guide](Local-Reproduction-Guide)
- [Web App Workflow and GUI](Web-App-Workflow-and-GUI)
- [References](References)

