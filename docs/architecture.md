# Software architecture

## Entry points

`setup.py` defines five console scripts:

| Command | Python entry point | Role |
|---|---|---|
| `claudio` | `claudio.claudio_m:main` | Orchestrates the full workflow |
| `claudio_lists` | `claudio.module01.src.main:main` | Module 01 preprocessing and UniProt retrieval |
| `claudio_structdi` | `claudio.module02.run_module02_intra:main` | Module 02 structure search and distance analysis |
| `claudio_ops` | `claudio.module03.src.main:main` | Module 03 OPS analysis |
| `claudio_xl` | `claudio.module04.src.main:main` | Module 04 result integration and XL evaluation |

## High-level data flow

```text
Raw XL-MS CSV
     |
     v
Module 01: validate/map columns, retrieve UniProt information
     |
     v
Standardized .sqcs dataset
     |------------------------------|
     v                              v
Module 02                        Module 03
structure search +                overlapping peptide
structural distances              sequence analysis
     |                              |
     v                              v
*_structdi.csv                  *_ops.csv
     |                              |
     +--------------+---------------+
                    v
          Module 04: integrate evidence,
          evaluate XL type, retrieve
          oligomeric-state information
                    |
                    v
             final integrated CSV
             plots / restraints /
             structure visualizations
```

The normal pipeline implementation in `claudio/claudio_m.py` runs Module 01, Module 03, Module 02, and Module 04 in that order. Module 02 itself wraps structure search followed by distance reevaluation.

## Package layout

```text
claudio/
├── claudio_m.py                 # Full-pipeline CLI
├── claudio_lists.py             # Module 01 command wrapper
├── claudio_structdi.py          # Module 02 command wrapper
├── claudio_ops.py               # Module 03 command wrapper
├── claudio_xl.py                # Module 04 command wrapper
├── data/                        # Runtime data and external database locations
├── module01/                    # Input validation, UniProt search, unique-list creation
├── module02/
│   ├── src_structure_search/    # Candidate structure search and retrieval
│   └── src_distance_reevaluation/ # Residue mapping and distance evaluation
├── module03/                    # OPS analysis and plots
├── module04/                    # Evidence integration, oligomeric states, output/visualization
└── utils/                       # Shared utilities and database-management scripts
```

## Module responsibilities

### Module 01

The main implementation imports input reading, temporary-result reading, UniProt search, data checks, unique-protein-list creation, and output writing. It creates the standardized intermediate `.sqcs` file consumed downstream.

### Module 02

`run_module02_intra.py` coordinates two sub-stages: structure search and distance reevaluation. The structure-search package contains BLASTP/PDB and AlphaFold-complex-related code. The distance-reevaluation package contains residue-position mapping, distance calculation, confidence filtering, and plot generation. TopoLink is configured as an external executable for structural/topological analysis.

### Module 03

The main implementation reads the `.sqcs` input, calls the OPS signal-analysis algorithm, creates histograms, and writes the OPS result CSV.

### Module 04

The main implementation reads the Module 02 and Module 03 results, combines the evidence, retrieves oligomeric states, creates plots and result files, and exports visualization assets. In the supplied source, Mol* visualization export is conditional on Python 3.10 or newer; PyMOL script generation is retained for older supported Python versions.

## Shared concerns

- `claudio/utils/utils.py` provides shared helpers used across modules.
- `claudio/utils/db_updater.py` manages updates to database resources used by the pipeline.
- `config/` contains example runtime configuration files.
- `benchmark_datasets/` contains benchmark CSV datasets.
- `test/` contains sample input data.

This architecture guide describes the repository's observed organization; it is not a guarantee that every internal function or submodule is a stable public API.
