# Key Experiments

Self-contained extracts of the main experiments of the thesis. Each notebook covers **one experiment** and can be read on its own, without going through the full notebooks.

The complete, original notebooks are in [`../notebooks/`](../notebooks/). These extracts contain the same code and results, split by experiment, with the setup cells needed to run them, given the input files.

## Overview

| Notebook | What it shows | Main result |
|---|---|---|
| [`02a_leda_to_flip_transfer_evaluation`](02a_leda_to_flip_transfer_evaluation.ipynb) | Pretrained LEDA Random Forest applied directly to FLIP | Kappa 0.10: poor transfer |
| [`02b_retraining_and_error_analysis`](02b_retraining_and_error_analysis.ipynb) | Retraining on FLIP, NOVA 3 error analysis, Food Processing Score | Kappa 0.66 in-domain. 90.1% of misclassified NOVA 3 products are predicted as NOVA 4 |
| [`02c_off_validation_and_auc`](02c_off_validation_and_auc.ipynb) | FLIP-trained model on an Open Food Facts subset, AUC-ROC / AUC-PRC | Kappa 0.16: transfer to OFF is also poor |
| [`04a_feature_sets_and_balancing`](04a_feature_sets_and_balancing.ipynb) | FLIP ↔ OFF transfer with 14 nutrients, 6 vs 10 vs 14 nutrients, class balancing | Kappa 0.38 (FLIP→OFF) and 0.54 (OFF→FLIP). More nutrients barely help |
| [`04b_country_level_analysis`](04b_country_level_analysis.ipynb) | Transfer to OFF products from six countries | Best for Canada (Kappa 0.51), whose NOVA distribution is closest to FLIP |
| [`04c_algorithms_and_tuning`](04c_algorithms_and_tuning.ipynb) | Hyperparameter tuning, RF / XGBoost / LightGBM / Logistic Regression, impact analysis | Dataset compatibility matters far more than algorithm, balancing or tuning |
| [`04d_fndds_transfer`](04d_fndds_transfer.ipynb) | Transfer between FLIP and the FNDDS dietary database | Kappa 0.41 (FLIP→FNDDS) and 0.28 (FNDDS→FLIP) |

## Running the notebooks

The notebooks are written for Google Colab and ask you to upload their input files when run. Each notebook lists its requirements at the top.

**Not included in this repository:**
- The **FLIP** database and the files derived from it. FLIP is an academic research database maintained by the University of Toronto.
- The **pretrained LEDA model**, which was provided by van der Ben et al. (2025) and is not publicly available. Access to LEDA can be inquired at [Voedingscentrum - Levensmiddelendatabank](https://www.voedingscentrum.nl/levensmiddelendatabank).

**Publicly available:** Open Food Facts and FNDDS (the latter is loaded automatically from Hugging Face in `04d`).

The input files are produced by the preprocessing notebooks `01_flip_preprocessing.ipynb` and `03_off_14nutrient_preprocessing.ipynb` in [`../notebooks/`](../notebooks/). The notebook `04b` also needs `flip_retrained_rf.pkl`, which is saved by `02_transfer_evaluation.ipynb`.

Notebooks that load a pretrained model (`02a`, `02b`, `02c`, `04b`) need scikit-learn 1.3.1, which supports Python 3.8 to 3.12 only. See the main README for details.
