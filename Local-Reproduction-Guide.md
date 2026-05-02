# Local Reproduction Guide

## Scope

This guide explains how to reproduce the public local-first workflow from
the public repository.

It covers:

- local environment setup
- public-data acquisition paths that are already scripted
- compact derived-asset generation
- local-core benchmark generation
- local app build and preview

It intentionally excludes deployment and infrastructure operations.

## Prerequisites

- Windows + PowerShell or a Unix-like shell
- Python `3.12`
- Node.js `22`
- Git

## Repository Layout Needed For Reproduction

Core repo:

- `CAOS_LDA_HSI`

Optional but useful:

- the public wiki itself for detailed reading

## Local Environment Setup

From the repo root:

```powershell
cd D:\_Repos\_Web_Projects\CAOS_LDA_HSI
.\scripts\local.ps1 build
```

This installs frontend dependencies if needed and builds the current SPA.

For pipeline work:

```powershell
.\scripts\local.ps1 fetch-all
```

The local runner creates or reuses:

- `.venv`
- `.venv-pipeline`

Equivalent shell commands exist in `scripts/local.sh`.

## Publicly Scripted Acquisition Steps

The repository already provides public scripts for:

- public HSI scenes:
  `fetch_public_hsi.py`
- public MicaSense samples:
  `fetch_public_msi.py`
- public compact spectral-library slices:
  `fetch_public_spectral_libraries.py`
- public compact unmixing scenes:
  `fetch_public_unmixing.py`
- HIDSAG metadata and selected subset acquisition logic:
  `fetch_hidsag.py`
- ECOSTRESS public metadata:
  `fetch_ecostress_metadata.py`

PowerShell wrappers:

```powershell
.\scripts\local.ps1 fetch
.\scripts\local.ps1 fetch-msi
.\scripts\local.ps1 fetch-spectral
.\scripts\local.ps1 fetch-unmixing
.\scripts\local.ps1 fetch-hidsag
.\scripts\local.ps1 fetch-ecostress
.\scripts\local.ps1 fetch-all
```

## Important Acquisition Caveat

Not every scientifically relevant source is equally reproducible under
public anonymous access.

At the current documented state:

- USGS compact spectral slices are reproducible
- UPV/EHU scene acquisition is reproducible
- MicaSense sample acquisition is reproducible
- HIDSAG subset acquisition is publicly documented and locally scripted
- ECOSTRESS public metadata is reproducible, but the bulk compact export
  path is still treated as incomplete for anonymous public replication
- access-gated benchmark families such as some Houston paths remain
  external references rather than one-command public reproductions

## Building Compact Derived Assets

After public raw acquisition succeeds locally, the main compact artifact
builders are:

```powershell
.\scripts\local.ps1 build-real
.\scripts\local.ps1 build-field
.\scripts\local.ps1 build-spectral
.\scripts\local.ps1 build-analysis
.\scripts\local.ps1 build-corpus
.\scripts\local.ps1 build-baselines
.\scripts\local.ps1 build-inventory
.\scripts\local.ps1 build-hidsag
.\scripts\local.ps1 build-hidsag-band-quality
```

These generate compact files under `data/derived/`.

## Running The Local Core

The repository already provides benchmark entrypoints:

```powershell
.\scripts\local.ps1 run-core
.\scripts\local.ps1 run-hidsag-sensitivity
.\scripts\local.ps1 build-local-core
```

The broadest compact refresh path is:

```powershell
.\scripts\local.ps1 build-local-core
```

That regenerates inventory and the currently tracked local-core benchmark
artifacts.

## Inspecting Key Outputs

Once the pipeline runs, inspect at least:

- `data/derived/core/local_dataset_inventory.json`
- `data/derived/core/local_core_benchmarks.json`
- `data/derived/corpus/corpus_previews.json`
- `data/derived/baselines/segmentation_baselines.json`
- `data/derived/real/real_samples.json`
- `data/derived/field/field_samples.json`
- `data/derived/spectral/library_samples.json`

## Building And Previewing The App

Build:

```powershell
.\scripts\local.ps1 build
```

Preview the built app through FastAPI:

```powershell
.\scripts\local.ps1 preview
```

Or start the development flow:

```powershell
.\scripts\local.ps1 dev
```

## Smoke Testing

For a running local app:

```powershell
.\scripts\local.ps1 smoke
```

This checks a representative local base URL and verifies key routes.

## Public Reproduction Boundaries

The following are reproducible from the public repo and local environment:

- current compact HSI/MSI/spectral-library payloads
- corpus previews
- segmentation baselines
- current compact analysis diagnostics
- current local-core benchmark artifacts

The following are intentionally outside this public reproduction guide:

- deployment procedures
- VPS infrastructure
- private environment files
- operational credentials

## Recommended Reproduction Order

1. clone the repository
2. run `build`
3. run public fetch commands
4. build compact derived assets
5. run local-core benchmarks
6. inspect compact JSON outputs
7. preview the app locally

This order mirrors the actual local-first product philosophy.

