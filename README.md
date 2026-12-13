# SMILESCleaner

**A lightweight, notebook-based toolkit for SMILES validation, molecular standardisation, and chemical dataset quality control.**

SMILESCleaner provides a reproducible Google Colab/Jupyter workflow for processing chemical structures represented as SMILES. It combines structure validation, RDKit cleanup, canonicalisation, optional largest-fragment selection, duplicate detection, molecular descriptors, interactive quality-control plots, and CSV export.

[![Open in Colab](https://img.shields.io/badge/Open%20in-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/AdhishMazumder/SMILESCleaner/blob/main/SMILESCleaner_Colab.ipynb)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![RDKit](https://img.shields.io/badge/Cheminformatics-RDKit-2B7A78)](https://www.rdkit.org/)
[![Analysis](https://img.shields.io/badge/Analysis-SMILES%20%7C%20Molecules-168B83)](#features)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Notebook validation](https://github.com/AdhishMazumder/SMILESCleaner/actions/workflows/notebook-check.yml/badge.svg)](https://github.com/AdhishMazumder/SMILESCleaner/actions/workflows/notebook-check.yml)

## Overview

SMILESCleaner is designed as an accessible starting point for chemical structure preprocessing and dataset-level quality control. The main deliverable is a self-contained notebook that can be opened directly in Google Colab. It includes a demonstration dataset and an optional CSV upload workflow.

### Workflow

1. **SMILES input:** load the included example dataset or upload a CSV file containing a SMILES column.
2. **Structure parsing:** parse each input string with RDKit and identify invalid or missing records.
3. **Molecular cleanup:** apply RDKit's cleanup operations to successfully parsed molecules.
4. **Fragment handling:** optionally select the largest fragment. This setting is disabled by default.
5. **Canonicalisation:** generate canonical isomeric SMILES for processed structures.
6. **Duplicate detection:** identify repeated structures using the processed canonical SMILES.
7. **Descriptor calculation:** calculate molecular formula, molecular weight, TPSA, cLogP, hydrogen-bond counts, and InChIKey.
8. **Quality control and export:** summarise processing outcomes, visualise basic QC metrics, and export processed records as CSV files.

## Features

- Parse and validate SMILES strings using RDKit.
- Generate canonical isomeric SMILES.
- Apply RDKit molecular cleanup.
- Optionally retain the largest molecular fragment.
- Detect duplicate structures after processing.
- Calculate molecular formula and molecular descriptors.
- Generate InChIKeys.
- Summarise processing outcomes and visualise basic QC metrics.
- Export processed records and a QC summary as CSV files.
- Retain invalid and missing input records with an explicit processing status.

## Workflow

1. Load a CSV file containing a SMILES column.
2. Parse each SMILES string and flag invalid or missing entries.
3. Apply RDKit cleanup.
4. Optionally apply largest-fragment selection.
5. Generate canonical isomeric SMILES.
6. Calculate molecular identifiers and descriptors.
7. Identify duplicate canonical structures.
8. Export the processed dataset and QC summary.

## Quick start: Google Colab

1. Download `SMILESCleaner_Colab.ipynb` from this repository.
2. Open [Google Colab](https://colab.research.google.com/).
3. Select **File → Upload notebook** and upload the notebook.
4. Run the cells from top to bottom.
5. Start with the included demonstration dataset.
6. To process your own data, uncomment the CSV upload cell and set the correct SMILES and optional compound-ID column names.

The notebook installs RDKit, Pandas, and Matplotlib in the active runtime.

## Input format

A CSV file containing at least one SMILES column. An optional compound identifier column can also be provided.

Example:

| compound_id | smiles |
|---|---|
| CMPD_001 | `CCO` |
| CMPD_002 | `CC(=O)O` |
| CMPD_003 | `c1ccccc1` |

A small example dataset is included in `examples/example_smiles.csv`.

## Output files

The notebook generates:

- `smilescleaner_processed.csv`: original input SMILES, validation status, canonical SMILES, duplicate flag, molecular formula, molecular weight, exact molecular weight, heavy-atom count, TPSA, cLogP, hydrogen-bond donor and acceptor counts, and InChIKey.
- `smilescleaner_qc_summary.csv`: counts of input records, processed records, failed records, unique structures, and duplicates, together with the largest-fragment setting.

Invalid and missing records are retained in the processed output rather than silently discarded.

## Standardisation and interpretation

Largest-fragment selection is **disabled by default**. Enable it only when it is appropriate for the scientific question and dataset. Fragment selection can remove counterions, but it can also remove chemically meaningful components.

Duplicate detection is based on the processed canonical isomeric SMILES. It is therefore dependent on the selected processing settings and does not guarantee equivalence under every tautomer, protonation, stereochemistry, or salt-handling policy.

RDKit-generated canonical SMILES and descriptors are computational representations. Record the RDKit version, data provenance, and processing settings when reporting results.

## Limitations

SMILESCleaner is a preprocessing and dataset-QC utility. It does not perform pKa prediction, tautomer enumeration, reaction handling, QSAR modelling, activity prediction, or expert chemical curation. RDKit parsing success does not establish that an input structure is chemically appropriate for a particular study.

## Requirements

- Python 3.9 or later
- RDKit
- Pandas
- Matplotlib
- Jupyter Notebook or Google Colab

Install locally with:

```bash
python -m pip install -r requirements.txt
```

## Repository contents

```text
SMILESCleaner/
├── .github/
│   └── workflows/
│       └── notebook-check.yml
├── examples/
│   └── example_smiles.csv
├── SMILESCleaner_Colab.ipynb
├── CITATION.cff
├── LICENSE
├── README.md
├── requirements.txt
└── .gitignore
```

## Citation

If you use SMILESCleaner in academic work, cite the repository using the metadata in `CITATION.cff`. Please also cite RDKit and any external datasets used in your analysis.

## Author

**Adhish Mazumder**

- GitHub: https://github.com/AdhishMazumder
- Google Scholar: https://scholar.google.com/citations?user=gkdwT58AAAAJ&hl=en
- ResearchGate: https://www.researchgate.net/profile/Adhish-Mazumder-2
- Email: adhish.mazumder@gmail.com

## License

This project is released under the MIT License. See `LICENSE`.
