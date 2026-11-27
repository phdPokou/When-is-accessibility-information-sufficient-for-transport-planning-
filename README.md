# When is accessibility information sufficient for transport planning?

### Decision certificates, targeted verification and spatial transfer

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-numerical%20computing-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-sparse%20routing-8CAAE6?logo=scipy&logoColor=white)](https://scipy.org/)
[![PyTorch](https://img.shields.io/badge/PyTorch-not%20required-EE4C2C?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Reproducibility](https://img.shields.io/badge/Reproducibility-code%20%2B%20data%20%2B%20outputs-286B87)](#reproduction)
[![Windows](https://img.shields.io/badge/Windows-PowerShell%205.1-0078D4)](#reproduction)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24601305.svg)](https://doi.org/10.5281/zenodo.24601305)

Research code and numerical evidence accompanying the manuscript prepared for *Transportation Research Part A: Policy and Practice*.

## Overview

Which unresolved network declarations must be verified before selecting a transport intervention? This study separates the sensitivity of reported accessibility, the existence of a common acceptable intervention portfolio, and the regret of decision rules transferred between spatial supports.

The implementation combines scheduled multimodal routing, deterministic minimax regret, collective conflict certificates, exact batch and adaptive verification benchmarks, additive intervention interfaces and bounds over broader declaration domains. The empirical study covers seven service categories in Lille, Rennes, Toulouse and Strasbourg, France.

## Main findings

| Result | Scope and interpretation |
| --- | --- |
| 35/186 positive minimax regrets | Public information, primary objective, at most one intervention, screened finite catalogues |
| 39.109 equivalent utility seconds | Maximum primary public minimax regret, below the analytical tolerance of 60 |
| 1.970 equivalent utility seconds | Maximum primary regret under fixed aggregate counts or category coverage |
| Zero regret | Modelled baseline category times, all five objectives, the 186 finite catalogues at one intervention slot |
| Three-state collective conflict | Toulouse, two intervention slots, tolerance of 15; pairwise compatibility does not imply a common acceptable portfolio |
| 131.790 equivalent utility seconds | Residual regret of a transferred rule after full revelation of selected uncertainties in a restrictive Toulouse scenario |
| Broader completion bounds | Sufficiency at 60 for fixed first-split catalogues in Lille and Rennes; inconclusive in Toulouse and Strasbourg |

Equivalent utility seconds are rescaled accessibility utility losses, not observed travel-time losses. The tolerance is analytical, not calibrated to public preferences. The cohort dependencies and interventions are hypothetical. All four systems were used during development; overlapping spatial splits do not constitute independent external validation.

## Archived data and results

**Version-specific DOI:** [10.5281/zenodo.24601305](https://doi.org/10.5281/zenodo.24601305) (v1, 27 November 2026).

**All versions:** [10.5281/zenodo.24601304](https://doi.org/10.5281/zenodo.24601304). For replication of the reported results, use the version-specific DOI above rather than the latest-version link.

Download the following files from the [Zenodo record](https://doi.org/10.5281/zenodo.24601305):

| Archive | Purpose |
| --- | --- |
| `Data TRE.zip` | Empirical data archive (approximately 1.45 GB) |
| `ADM_ENRICHED_78843993718b405eb678bc074ed3d37c.zip` | Archived experimental outputs (approximately 140 MB) |

The executable archive `ACCESSIBILITY_DECISION_MIRAGE_ENRICHED_Q1PP_NUMPY_FIX.zip` must also be obtained from this GitHub repository or its release assets. The two Zenodo archives listed above are not a substitute for that executable package.

The expected repository layout, once the release archive is added, is:

```text
README.md
ACCESSIBILITY_DECISION_MIRAGE_ENRICHED_Q1PP_NUMPY_FIX.zip
```

Keep the executable archive unchanged. The internal package manifest protects the source files; place this README outside the extracted, manifest-controlled package.

## Reproduction

Two routes are available: inspect archived results without rerunning routing, or run the original computational workflow from the fixed inputs. The latter requires local extraction, Python dependencies, sufficient disk space and computation time. The launcher does not download or update raw data.

### 1. Prepare the data

Extract `Data TRE.zip` so that the data root contains `RAW` directly. For example:

```text
%USERPROFILE%/OneDrive/Documents/Data TRE/
└── RAW/
    ├── ACCESLIBRE/
    ├── BAAC/
    ├── EMP2019/
    ├── GTFS/
    ├── INSEE_BPE/
    ├── INSEE_FILOSOFI/
    ├── NETEX/
    ├── OSM/
    └── TERRITORY/
```

Preserve the original internal filenames, directory structure and source snapshots. If extraction creates an extra `Data TRE` directory, use the directory immediately containing `RAW` as `-Root`. Do not replace the archived feeds with current downloads. OSM, GTFS, BPE, population and territorial inputs support the principal analysis; the presence of other inventories does not imply that they were used for calibration. RAW is treated as read-only by the workflow.

### 2. Prepare the Python environment

The reference execution used Windows 11 and Anaconda Python 3.12.16. PyTorch and CUDA are **not required**: the workflow is based on NumPy, SciPy and CPU routing. Use Anaconda Prompt or a PowerShell session with Conda initialized.

```powershell
conda create -n tre-v5-emp python=3.12 -y
conda activate tre-v5-emp
```

After extracting the executable archive (Step 3), install its declared dependencies if they are not already present:

```powershell
python -m pip install -r "$kit\requirements.txt"
python -m pip check
```

The requirements file specifies compatible version ranges, not an exact environment lock. For closer replication, consult `ENVIRONMENT.json` in the archived outputs and resolve the reference versions below where available. Do not silently upgrade the environment of a completed reference run.

| Package | Recorded reference version |
| --- | --- |
| Python | 3.12.16 |
| NumPy | 2.5.5 |
| pandas | 2.3.3 |
| SciPy | 1.18.1 |
| matplotlib | 3.11.2 |
| pyproj | 3.8.0 |
| osmium | 4.3.2 |
| PyYAML | 6.0.4 |
| psutil | 7.2.2 |
| NetworkX | 3.7 |

`tzdata` is also required by the Windows package for `Europe/Paris`; its exact reference version is not recorded in the supplied environment export.

### 3. Verify the executable archive and extract a fresh copy

Save the executable ZIP under its original name in Downloads. Run the following in the same PowerShell session. The SHA-256 value identifies the exact NumPy compatibility release used for this workflow.

```powershell
$ErrorActionPreference = 'Stop'
$zip = Join-Path $env:USERPROFILE 'Downloads\ACCESSIBILITY_DECISION_MIRAGE_ENRICHED_Q1PP_NUMPY_FIX.zip'
$expected = '32167af2ad2c94f4ec54e3706aae1e320b06e48dc978b5b9bf41828cb23c1f68'
if (!(Test-Path -LiteralPath $zip -PathType Leaf)) { throw 'PACKAGE_MISSING' }
$actual = (Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash.ToLowerInvariant()
if ($actual -ne $expected) { throw 'PACKAGE_SHA256_MISMATCH' }
$id = [guid]::NewGuid().ToString('N')
$install = Join-Path $env:USERPROFILE "Downloads\ADM_ENRICHED_INSTALL_$id"
Expand-Archive -LiteralPath $zip -DestinationPath $install
$kit = Join-Path $install 'ACCESSIBILITY_DECISION_MIRAGE_ENRICHED_Q1PP'
$launcher = Join-Path $kit 'RUN_PAPER_WINDOWS.ps1'
if (!(Test-Path -LiteralPath $launcher -PathType Leaf)) { throw 'LAUNCHER_MISSING' }
Write-Host 'PACKAGE ARCHIVE SHA256 PASS'
```

If using a new environment, now execute the dependency installation commands in Step 2. Continue in the same session so `$kit` and `$id` remain defined.

### 4. Check the environment and run the tests

```powershell
$root = Join-Path $env:USERPROFILE 'OneDrive\Documents\Data TRE'
$python = (Get-Command python.exe -ErrorAction Stop).Source
# Alternatively set $python explicitly to your Conda environment's python.exe.
if (!(Test-Path -LiteralPath (Join-Path $root 'RAW') -PathType Container)) { throw 'RAW_MISSING' }
$entry = Join-Path $kit 'paper.py'
& $python -B -X utf8 -u $entry verify-package
if ($LASTEXITCODE -ne 0) { throw 'PACKAGE_VERIFY_FAILED' }
& $python -B -X utf8 -u $entry test
if ($LASTEXITCODE -ne 0) { throw 'TEST_FAILURE' }
```

Check `python --version` and the executable path before running. The reference run recorded 21 tests passed and zero skipped. A skipped native dependency test is not equivalent to a complete test pass.

### 5. Launch the complete experiment

```powershell
$out = Join-Path $env:USERPROFILE "Documents\TRE_MIRAGE_RUNS\ADM_ENRICHED_$id"
if (Test-Path -LiteralPath $out) { throw 'OUTPUT_ALREADY_EXISTS' }
$env:PYTHONUNBUFFERED = '1'
$env:PYTHONDONTWRITEBYTECODE = '1'
$env:PYTHONUTF8 = '1'
& powershell.exe -NoProfile -ExecutionPolicy Bypass -File $launcher `
    -Root $root -Python $python -Out $out
$runCode = $LASTEXITCODE
Write-Host "EXIT CODE: $runCode"
Write-Host "OUTPUT: $out"
$decision = Join-Path $out 'FINAL_SCIENTIFIC_DECISION.json'
$handoff = "${out}_RESULTS_HANDOFF.zip"
if (Test-Path -LiteralPath $decision -PathType Leaf) {
    Get-Content -LiteralPath $decision
}
if (Test-Path -LiteralPath $handoff -PathType Leaf) {
    Get-FileHash -LiteralPath $handoff -Algorithm SHA256
}
if ($runCode -ne 0) { Write-Warning 'Partial or blocked run: preserve outputs and logs.' }
```

The fixed default configuration is `configs/adm_locked.yaml`. It includes ten spatial seeds (20261124–20261133), four metropolitan systems, the historical six-bit replay, enriched catalogues with at most four binary units and four candidate actions, and the prescribed sensitivity branches. Do not tune the configuration to obtain a favourable outcome.

The launcher verifies dependencies, invokes the workflow, and verifies the sealed release when its manifest exists. The workflow can require substantial time and disk space; per-city routing and time caps are not total-runtime guarantees.

### 6. Verify the full output release

```powershell
& $python -B -X utf8 -u $entry verify --release $out
if ($LASTEXITCODE -ne 0) { throw 'RELEASE_VERIFY_FAILED' }
```

For verification of the archived full output, extract the results ZIP separately, identify the directory containing `FINAL_SCIENTIFIC_DECISION.json` and `RELEASE_SHA256.json`, and pass that directory to `--release`. This command expects the full release; a reduced results handoff may omit files covered by the full release manifest.

For a reduced handoff containing `HANDOFF_SHA256.json`, the following standalone check verifies the declared handoff files (not the full release or its semantic certificates). Run from the extracted handoff root:

```powershell
@'
import hashlib, json
from pathlib import Path
root = Path.cwd()
manifest = json.loads((root / 'HANDOFF_SHA256.json').read_text(encoding='utf-8-sig'))
for name, expected in manifest.items():
    p = root / name
    if not p.is_file() or hashlib.sha256(p.read_bytes()).hexdigest() != expected:
        raise SystemExit(f'HANDOFF_HASH_MISMATCH: {name}')
print(f'HANDOFF_SHA256_PASS {len(manifest)}')
'@ | & $python -
if ($LASTEXITCODE -ne 0) { throw 'HANDOFF_VERIFY_FAILED' }
```

### 7. Resume only an interrupted, unsealed run

```powershell
& powershell.exe -NoProfile -ExecutionPolicy Bypass -File $launcher `
    -Root $root -Python $python -Out $out -Resume
```

Use the exact original output path, inputs, package and configuration. Do not resume a sealed release, including a sealed partial release. Some computations may be replayed during resume. Preserve `LOGS/run.log` and the handoff even on failure.

## Source package structure

```text
ACCESSIBILITY_DECISION_MIRAGE_ENRICHED_Q1PP/
├── paper.py                    # run, resume, test, verify, verify-package
├── RUN_PAPER_WINDOWS.ps1         # Windows launcher
├── PACKAGE_SHA256.json          # internal file integrity manifest
├── requirements.txt
├── configs/adm_locked.yaml       # fixed experimental settings
├── adm/                        # routing, decision models, audits, publication exports
├── mirage/                     # data, graph and I/O utilities
├── vendor/                     # provenance-documented supporting modules
├── tests/                      # unit and integration tests
├── historical/                 # original V1 results and provenance
├── docs/                       # implementation and scope documentation
└── README_FR.md
```

The NumPy compatibility release corrects a scalar conversion in `test_utility`; production numerical code, inputs, seeds and budgets are unchanged relative to its parent release, as documented in `docs/NUMPY_COMPATIBILITY_FIX.md`.

## Inspecting the results

| Output | Purpose |
| --- | --- |
| `FINAL_SCIENTIFIC_DECISION.json` | Overall status and per-city scientific scope |
| `RUN_CONFIG_LOCK.json` | Executed configuration |
| `ENVIRONMENT.json` | Recorded software environment |
| `SOURCE_SHA256.csv` | Input provenance and checksums |
| `TEST_EXECUTION.json` | Test summary |
| `RELEASE_SHA256.json` | Full release integrity manifest |
| `LOGS/run.log` | Execution log |
| `CITIES/` | Detailed city-level utilities, classes, policies and audits in the full release |
| `11_TABLE_DATA/` | Numerical table exports |
| `12_TABLES_LATEX/` | Generated LaTeX tables |
| `13_FIGURE_DATA/` | Plot-level numerical data |
| `17_MANUSCRIPT/` | Generated figure captions |
| `18_AUDIT/` | Claim registry and artifact status |
| `00_HISTORICAL/` | Historical replay and provenance |

The final manuscript's presentation tables and publication figures may be reformatted from these exports; the workflow does not promise pixel-identical reproduction of manually edited artwork. The numerical CSVs are the primary comparison targets.

### Evidence map

| Manuscript analysis | Primary numerical export |
| --- | --- |
| Data and experimental configuration (Tables 1–2) | `T01.csv`, `T02.csv`, `T04.csv`, `RUN_CONFIG_LOCK.json` |
| Reporting contrasts and finite sufficiency (Table 3) | `TE03_GLOBAL_DECLARATION_CONTRAST.csv`, `TE01_CATALOGUE_REGRET.csv`, `TE09_REPORTING_WEIGHTS.csv` |
| Collective conflict (Table 4) | Detailed `CONFLICTS.json`, `UTILITY.csv`, `DOMAIN.json` for the Toulouse marginal hypothetical cohort case, seed 20261127 |
| Minimum verification and policy transfer (Table 5) | `TE07_MINIMUM_VERIFICATION.csv`, `TE02_POLICY_EVAL.csv` |
| Global bounds and sensitivities (Table 6) | `TE10_GLOBAL_UNKNOWN_BOX.csv`, `TE05_PROFILE_ANCHOR_SENSITIVITY.csv`, `TE06_ALL_SITE_COUNTS.csv`, `TE11_CANDIDATE_COVERAGE.csv` |

Table CSVs are in `11_TABLE_DATA/`. Compare matched catalogue, support, objective, budget and representation keys, not row order alone. Retain explicit incomplete or capped statuses; never interpret them as zero regret. Runtime, memory and file metadata may differ across machines.

The reference handoff records `EXTENSION_COMPLETE_MODEL_ONLY`, with the main enrichment and local interface branches complete. Exit code 0 is a workflow completion indicator, not proof of novelty, field validation or publication readiness. Exit code 2 indicates a partial campaign with a handoff when finalization succeeds. The historical holdout remains closed.

## Licensing and attribution

The data archive contains third-party materials. Their original terms remain applicable; the repository does not grant additional rights to redistribute those materials. In particular, acknowledge [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and applicable ODbL terms, INSEE, the relevant GTFS providers and other original sources. Consult the Zenodo record and original resource licences. Do not assume a single licence covers all inputs or code. A code licence should be added only after confirming rights in the original and vendored modules.
