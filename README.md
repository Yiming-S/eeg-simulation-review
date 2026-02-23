# The Evolution of EEG Simulation: A Data-Driven Scoping Review of Computational Paradigms

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.9+](https://img.shields.io/badge/python-3.9+-blue.svg)](https://www.python.org/downloads/)
[![R 4.1+](https://img.shields.io/badge/R-4.1+-blue.svg)](https://www.r-project.org/)

This repository contains the complete data artifacts, source code, and manuscript files for the paper **"The Evolution of EEG Simulation: A Data-Driven Scoping Review of Computational Paradigms"**. The methodology utilizes an unsupervised Natural Language Processing (NLP) pipeline (Sentence-Transformers, UMAP, HDBSCAN, BERTopic) to categorize 1,986 EEG simulation publications. Theoretical frameworks for non-stationary drift modeling (fSDE) and covariance manifold evaluation (Log-Euclidean distance) are also provided.

## Authors
* **Yiming Shen** (University of Massachusetts Boston)
* **Xinmin Chu** (University of Massachusetts Boston)
* **David Degras-Valabregue** (University of Massachusetts Boston)

## Repository Structure

```text
eeg-simulation-review/
├── README.md                   # Repository documentation
├── LICENSE                     # MIT License
├── data/                       # Audited datasets and manifests
│   ├── preprocessing_manifest.json
│   ├── set_3000.csv            # Raw API retrieval cap
│   ├── set_1986.csv            # Post-abstract filtering
│   ├── set_1671.csv            # Post-noise exclusion
│   └── topic_cluster_assignment.csv
├── src/                        # Source code
│   ├── openalex_retrieval.py   # API extraction script
│   ├── run_bertopic.py         # Clustering and topic modeling pipeline
│   ├── fsde_generator.py       # Fractional SDE drift modeling
│   ├── log_euclidean.R         # R script for Riemannian manifold evaluation
│   └── requirements.txt        # Python dependencies
└── paper/                      # Manuscript files
    ├── main.pdf                # Compiled manuscript
    ├── main.tex                # LaTeX source
    ├── taxonomy_table.tex      
    ├── technical_comparison_table.tex
    └── figures/                # Manuscript graphics
