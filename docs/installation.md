# Installation

## Supported Python versions

Use a clean virtual environment and a Python version version between >=3.8 and <3.12.
The package metadata pins several dependencies; `requirements.txt` and `setup.py` should be reviewed together when changing dependency versions because their NumPy pins differ in the supplied repository.

## Create an environment

Using `venv` (example with Python 3.10):

```bash
python3.10 -m venv .venv
```

Activate it:

```bash
# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1
```

## Install the package

From the repository root:

```bash
python -m pip install --upgrade pip
python -m pip install .
```

This installs the Python package and registers the console commands declared in `setup.py`:

- `claudio` — full workflow
- `claudio_lists` — Module 01
- `claudio_structdi` — Module 02
- `claudio_ops` — Module 03
- `claudio_xl` — Module 04

## External programs

These external programs as required for the standard workflow:

- **NCBI BLAST+**, specifically `blastp`, for sequence-based structure searching.
- **TopoLink**, for structural/topological distance evaluation.

Install them using their official distribution and documentation. 
Ensure their executables are on the operating-system `PATH`, or provide the corresponding binary-directory options (`--blast-bin` and `--topolink-bin`).
The BLAST protein-structure database (`pdbaa`) is configured through `--blast-db`; the repository's database updater can update it.


## Network access and remote resources

The workflow uses online resources including UniProt, RCSB PDB, AlphaFold DB, and SWISS-MODEL.
A stable network connection is therefore expected. The repository also contains utilities for updating local PDB/SIFTS-related resources; a local PDB download is optional and is described in the root README as requiring substantial disk space (approximately 60 GB in that README).

## Verify installation

```bash
claudio --help
claudio_lists --help
claudio_structdi --help
claudio_ops --help
claudio_xl --help
```

If a command is not found, confirm that the environment is activated and that the environment's scripts directory is on `PATH`.

## Optional visualization dependency

`setup.py` includes `molviewspec` for Python versions 3.10 and newer. Module 04's source conditionally exports a Mol* visualization for Python 3.10+ and retains PyMOL script generation for older supported Python versions. The visualization-specific requirements file should be checked if visualization dependencies are installed separately.
