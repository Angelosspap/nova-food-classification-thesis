# Transferability of Nutrient-Based Random Forest Models for NOVA Food Processing Classification

**Master's Thesis - Applied Data Science, Utrecht University**

Author: Angelos Papoutsis - June 2026

## Overview

This thesis investigates the transferability of machine learning models for classifying food products according to their level of processing using the NOVA classification system.

A nutrient-based Random Forest model, originally trained on the Dutch LEDA database, was evaluated across three additional food databases: FLIP (Canada), Open Food Facts (international), and FNDDS (US).

## Key Findings

- Direct cross-database transfer performed poorly (**Cohen's Kappa = 0.10**), while retraining on in-domain data substantially improved performance (**Kappa = 0.66**).
- **Dataset compatibility** had a stronger influence on transfer performance than feature expansion, class balancing, or algorithm choice.
- **NOVA 3** was the most challenging class to predict, with most misclassifications being assigned to NOVA 4.
- Bidirectional transfer between FLIP and Open Food Facts achieved **Kappa values of 0.38-0.54**, while transfer to FNDDS achieved **Kappa = 0.41**.
- A parallel ingredient-based BERT model (developed separately by a fellow researcher on the same FLIP dataset) generally outperformed the nutrient-based model, particularly for the more difficult processing categories.

## Selected Results

**Transfer vs retraining.** The pretrained LEDA model transfers poorly to FLIP (Cohen's Kappa 0.10). Retrained on FLIP data, the same model reaches 0.66.

![Overall metrics: transfer vs retrained](figures/overall_metrics_transfer_vs_retrained.png)

**Where the model still fails.** Even after retraining, NOVA 3 (processed foods) is the hardest class: 40.4% are classified correctly and 53.7% are predicted as NOVA 4.

![Confusion matrix of the model retrained on FLIP](figures/confusion_matrix_retrained_rf_on_flip.png)

**What drives transfer performance.** Switching to a more compatible database improves Kappa by 0.288. Changing the algorithm, balancing the classes, tuning hyperparameters or adding nutrients each change it by less than 0.03.

![Impact analysis](figures/impact_analysis.png)

**Transfer by country.** The FLIP model transfers best to Canadian products in Open Food Facts (Kappa 0.51), whose NOVA class distribution is closest to FLIP, and worst to the United Kingdom (Kappa 0.00, only 97 products). The code that produces this map is not runnable from the notebooks in this repository.

![Kappa by country](figures/cohen%27s_kappa_per_country.png)

## Methods

- Random Forest
- XGBoost
- LightGBM
- Logistic Regression
- SMOTE, class weighting, and undersampling
- Hyperparameter tuning with `RandomizedSearchCV`
- Cross-database transfer experiments
- Comparison with a parallel ingredient-based BERT model (developed by a fellow researcher)

## Datasets

- **LEDA** - Dutch food database
- **FLIP** - Food Label Information and Price database, Canada
- **Open Food Facts (OFF)** - International food database
- **FNDDS** - Food and Nutrient Database for Dietary Studies, US

## Technologies

Python · pandas · NumPy · scikit-learn · XGBoost · LightGBM · Hugging Face Datasets

## Thesis Report & Research Poster

- [Full Master's Thesis (PDF)](docs/Final_Report_Thesis.pdf)
- [Research Poster (PDF)](docs/Thesis_Poster.pdf)

The research poster provides a concise visual summary of the research questions, methodology, experiments, key findings, and conclusions.

## Repository Structure

* `docs/` - Full thesis report and research poster (PDF)
* `notebooks/` - The four complete notebooks, in the order they were developed (preprocessing and experiments). See the README in that folder for how they connect.
* `key_experiments/` - Self-contained extracts of the main experiments, one experiment per file, so each result can be read on its own. See the README in that folder for an overview of the results.
* `figures/` - Figures and plots

## Running the notebooks

The notebooks are written for Google Colab and ask you to upload their input files when run.

The pretrained LEDA model and the retrained FLIP model (`flip_retrained_rf.pkl`) were saved with scikit-learn 1.3.1, so the notebooks that load them install that exact version (`pip install scikit-learn==1.3.1`). This version supports Python 3.8 to 3.12 only. Colab currently runs Python 3.13, where the installation fails, so these notebooks need an environment with Python 3.12 or older. Notebooks that do not load a pretrained model run with current library versions.

## Data Availability

The datasets and the pretrained LEDA model are not included in this repository. The LEDA model was provided by van der Ben et al. (2025) and is not publicly available; access to LEDA can be inquired at [Voedingscentrum - Levensmiddelendatabank](https://www.voedingscentrum.nl/levensmiddelendatabank). FLIP is an academic research database maintained by the University of Toronto. Open Food Facts and FNDDS are publicly accessible from their original sources.

## Supervisors

**Dr. H. J. Hauptmann**  
**Dr. G. M. de Pinho**

Utrecht University
