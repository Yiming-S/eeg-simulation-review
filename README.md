# The Evolution of EEG Simulation: A Data-Driven Scoping Review of Computational Paradigms

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Status:** This is the companion repository for the paper below. The data, code, and manuscript files have not been released yet; they will be added here when the materials are ready. At present the repository contains only this README, the license, and citation metadata.

The paper reviews the EEG simulation literature with an unsupervised natural language processing pipeline (Sentence-Transformers, UMAP, HDBSCAN, BERTopic) that groups 1,986 EEG simulation publications by computational paradigm. It also discusses frameworks for modeling non-stationary drift (fractional stochastic differential equations) and for evaluating simulated covariance structure (Log-Euclidean distance).

## Authors

* **Yiming Shen** (University of Massachusetts Boston)
* **Xinmin Chu** (University of Massachusetts Boston)
* **David Degras-Valabregue** (University of Massachusetts Boston)

## Planned contents

The planned release includes:

* **Data:** the retrieved and filtered publication sets, a preprocessing manifest, and topic-cluster assignments.
* **Code:** OpenAlex retrieval, the topic-modeling pipeline, the fractional SDE drift generator, and the Log-Euclidean evaluation script (Python and R).
* **Manuscript:** LaTeX source, tables, and figures.

---

**Maintainer:** [Yiming Shen](https://yimings.com.cn) · ORCID [0009-0004-6282-3755](https://orcid.org/0009-0004-6282-3755)
