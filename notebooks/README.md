# Notebooks

The complete notebooks of the thesis, in the order they were developed. Each notebook is documented at the top with what it does and what it needs.

For smaller, self-contained extracts of individual experiments, see [`../key_experiments/`](../key_experiments/).

## Overview

| Notebook | Purpose |
|---|---|
| [`01_flip_preprocessing`](01_flip_preprocessing.ipynb) | Preprocesses the FLIP database (unit conversion, removal of impossible values, log transform, deduplication) |
| [`02_transfer_evaluation`](02_transfer_evaluation.ipynb) | Core experiments: LEDA → FLIP transfer, retraining on FLIP, NOVA 3 error analysis, Food Processing Score, validation on Open Food Facts, AUC metrics |
| [`03_off_14nutrient_preprocessing`](03_off_14nutrient_preprocessing.ipynb) | Preprocesses Open Food Facts and FLIP with 14 nutrients, and builds the per-country Open Food Facts dataset |
| [`04_extended_experiments`](04_extended_experiments.ipynb) | Extended experiments: 14-nutrient transfer, feature sets, class balancing, algorithms, hyperparameter tuning, country analysis, FNDDS |

## How the notebooks connect

The notebooks form two chains. Notebook 01 preprocesses FLIP and produces `FLIP_processed.csv`, which notebook 02 needs. Notebook 03 produces the three files that notebook 04 needs: `flip_14nutrients_processed.csv`, `off_14nutrients_processed.csv` and `off_by_country_processed.csv`. The country analysis in notebook 04 also uses `flip_retrained_rf.pkl`, which is saved by notebook 02.

## Data availability

The notebooks are written for Google Colab and ask you to upload their input files when run.

Not included in this repository:
- The FLIP database and every file derived from it (FLIP is an academic research database maintained by the University of Toronto).
- The pretrained LEDA model, provided by van der Ben et al. (2025) and not publicly available. Access to LEDA can be inquired at [Voedingscentrum - Levensmiddelendatabank](https://www.voedingscentrum.nl/levensmiddelendatabank).
- Models trained on FLIP.

Publicly available:
- Open Food Facts: downloaded from the official website (notebook 03) and as a preprocessed subset from Hugging Face (`snae/off_subset`, notebook 02).
- FNDDS: loaded automatically from Hugging Face (`snae/fndds_subset`, notebook 04).
