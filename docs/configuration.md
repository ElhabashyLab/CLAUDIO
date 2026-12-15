# Configuration reference

CLAUDIO can be configured through command-line options or a configuration file. The repository provides `config/config.txt` and `config/config_description.txt`; the latter contains explanatory comments for the settings. The full pipeline accepts `-c/--config` and also exposes command-line options. Review `claudio --help` for the definitive options of the installed version.

## Core input/output settings

| Setting | Meaning | Repository default |
|---|---|---|
| `input_filepath` | Input CSV file | `test/sample_data_random.csv` |
| `input_temppath` | Temporary-file directory; use a different directory for concurrent runs | `None` |
| `output_directory` | Output directory | `test/out/sample/` |
| `projections` | Eight comma-separated source-column names in the order documented in [Input format](input-format.md) | `peptide1,peptide2,position1,position2,k_pos1,k_pos2,entry1,entry2` |

## External-tool paths

| Setting | Meaning | Repository default |
|---|---|---|
| `blast_bin` | BLAST binary directory, or `None` when executable is on `PATH` | `None` |
| `blast_db` | Directory for the BLAST `pdbaa` database | `claudio/data/pdbaa` |
| `topolink_bin` | TopoLink binary directory, or `None` when executable is on `PATH` | `None` |
| `hhsearch_bin`, `hhsearch_db` | HH-suite executable/database paths exposed by the configuration and some module interfaces | `None` / `$HHDB` |

## Cross-link chemistry and distance range

| Setting | Meaning | Repository default |
|---|---|---|
| `xl_residues` | Cross-linkable residue definitions, optionally specifying atom and terminal position | `K,M:N:1` |
| `linker_minimum` | Lower linker-distance bound in Å; config comments say this bound is excluded | `5.0` |
| `linker_maximum` | Upper linker-distance bound in Å; config comments say this bound is included | `35.0` |

The residue syntax is `RESIDUE:ATOM:POSITION`:

- `RESIDUE`: one-letter amino-acid code.
- `ATOM`: one of `N`, `CA`, `C`, `O`, or `CB`; if omitted, the config comments specify `CB` as the default.
- `POSITION`: `0` for any sequence position, `1` for the N-terminus, or `-1` for the C-terminus.

Examples documented in `config/config_description.txt` include `K:CB:0` and `M::1,M::-1`. When specifying a position or atom, retain both colon separators. Confirm that this definition matches the chemistry of the cross-linker used in the experiment.

## Structure search and confidence settings

| Setting | Meaning | Repository default |
|---|---|---|
| `search_tool` | Structure-search tool; code/docs identify `blastp` as the supported choice | `blastp` |
| `e_value` | BLASTP E-value threshold | `0.00001` |
| `query_id` | Query identity threshold (%) | `90.0` |
| `coverage` | Sequence coverage threshold (%) | `50.0` |
| `res_cutoff` | Maximum accepted structure resolution (Å) | `4` |
| `plddt_cutoff` | AlphaFold pLDDT cutoff | `70.0` |

## Advanced settings

| Setting | Meaning | Repository default |
|---|---|---|
| `read_temps` | Reuse temporary results from a previous run | `False` |
| `compute_scoring` | Enable experimental scoring and XL-type evaluation | `False` |
| `verbose_level` | Console output level, 0–5 | `2` |
| `euclidean_strictness` | Adjustment applied to linker range for Euclidean scoring; `None` disables that score component per config comments | `None` |
| `distance_maximum` | Maximum distance used in confidence scoring to limit outlier influence | `50.0` |
| `cutoff` | Confidence-score cutoff used for inter-protein classification | `0.0` |

The configuration comments describe verbosity levels as: 0 no command-line output; 1 initialization and elapsed time; 2 progress bars where implemented; 3 additional process information; 4 alignments during data processing and UniProt-to-PDB position translation; 5 verification details during position translation.

## AlphaFold complex options

The current full-pipeline and Module 02 source exposes `--af-complex-model` and `--af-complex-auto/--no-af-complex-auto`. The code indicates automatic complex discovery is enabled by default when a specific model is not supplied. These options are not represented in the supplied `config/config_description.txt`; use the installed CLI help and source implementation as the authoritative reference for this newer pathway.

## Temporary-result safety

The configuration comments warn that temporary files are overwritten and must only be reused with the same parameters as the earlier run. For parallel runs, set a unique `input_temppath` per run. When in doubt, disable temporary reuse and perform a fresh analysis.
