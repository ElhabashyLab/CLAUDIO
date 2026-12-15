# Output files and interpretation

Output names are based on the input filename and output directory. Exact files depend on the modules run, available structures, Python version, and enabled options.

## Module 01 outputs

The Module 01 README describes three outputs:

- A CSV containing unique proteins, UniProt sequences and retrieved information, PDB identifiers, and occurrence counts.
- A standardized `.sqcs` CSV used as input by Module 02 and Module 03.
- A log file reporting issues or corrections related to cross-linked residue positions.

## Module 02 outputs

The Module 02 README describes:

- A `structures` directory containing structure files used in the computation.
- A structural-analysis CSV with the `.sqcs_structdi.csv` suffix.
- Histograms of computed structural distances/differences and structure experimental method/resolution distributions.

The structural result table contains fields used downstream for structure identifiers, chains, mapped positions, AlphaFold confidence, and distance information. Consult the actual output header for the precise fields in a given release.

## Module 03 outputs

The Module 03 README describes:

- An OPS result CSV with the `.sqcs_ops.csv` suffix.
- Three histograms describing OPS results, including linked-residue adjacency, relative peptide overlap, and the TRUE/FALSE distribution for overlapping peptide sequences.

## Module 04 outputs

The Module 04 README and implementation describe:

- An integrated final CSV combining prior analyses and final evaluation fields.
- An extended CSV with detailed structural and evidence fields.
- A confidence-score histogram when relevant to the selected scoring configuration.
- A `homomers` directory containing protein-specific restraint CSV files and FASTA files for possible oligomeric states retrieved from SWISS-MODEL.
- PyMOL scripts associated with structure files.
- Mol* visualization assets on Python 3.10 and newer.

The final output includes an assigned cross-link type field; the Module 04 source explicitly renames `XL_type` to `assigned_XL_type` in an extended result table. It also writes fields such as `topo_dist`, `eucl_dist`, `homo_pep_overl`, `evidence`, `original_XL_type`, `XL_confirmed`, and `swiss_model_homology` in that extended table.

## Full-pipeline output

The full-pipeline implementation checks for Module 01 `.sqcs`, Module 03 `.sqcs_ops.csv`, and Module 02 `.sqcs_structdi.csv` outputs before proceeding. Module 04 then creates the integrated final result. The root README describes the final CSV as a summary of the stage-level CSV outputs.
