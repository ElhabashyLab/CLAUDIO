# Workflow and methods overview

This page summarizes the analysis stages at the level supported by the repository's README files and source-code organization. It is a workflow guide, not a substitute for the primary methods publications or a full mathematical specification of every algorithm.

## Module 01 — preprocessing and protein identification

Module 01 maps the user's eight input columns to CLAUDIO's internal representation, checks cross-link and residue-position information, retrieves UniProt sequence information, and constructs a unique-protein list. Its standardized `.sqcs` output is the hand-off format for later stages. A log is also produced to report issues encountered while checking or correcting residue positions.

## Module 02 — structural analysis

Module 02 searches for suitable protein structures and evaluates the positions of cross-linked residues in those structures. The code is organized into structure-search and distance-reevaluation subpackages. The structure search is BLASTP-based, structure selection using sequence identity, coverage, E-value and resolution thresholds, and distance evaluation using TopoLink. AlphaFold-related structures and confidence information are also represented in the implementation and configuration.

Structural results depend on the available structures, sequence-to-structure mapping, chain assignment, residue mapping, structure quality, and configured thresholds. A missing structural match should not be interpreted as evidence that the cross-link is biologically impossible.

## Module 03 — overlapping peptide sequence analysis

Module 03 evaluates overlapping peptide-sequence signals associated with the cross-link observations. Its outputs include an OPS-annotated CSV and histograms describing peptide overlap and related signal distributions. The supplied module README describes this stage as evidence relevant to homo-signals.

## Module 04 — evidence integration and XL-type evaluation

Module 04 combines the structural and OPS outputs, retrieves known oligomeric-state information from SWISS-MODEL, and produces integrated outputs. The implementation includes optional experimental scoring, confidence-score handling, cross-link-type assignment, histograms, protein-specific restraints, FASTA outputs, PyMOL scripts, and Mol* visualization export depending on the selected settings and runtime environment.

## Interpretation cautions

- A computationally supported intra- or inter-protein assignment is an evidence-based evaluation, not direct experimental proof of a biological assembly.
- Structural coverage and confidence depend on the structures and database snapshots available at run time.
- Linker distance limits and residue/atom definitions must reflect the used cross-linker chemistry.
- OPS evidence and structural evidence are complementary; inspect the underlying fields and intermediate results rather than relying only on a final categorical label.
- For scientific interpretation and detailed method rationale, cite the CLAUDIO publications listed in the repository README and `CITATION.cff`.
