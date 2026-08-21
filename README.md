# A9-GT-ML-Discrepancy-Analysis

Reproducible dataset and machine-learning pipeline for identifying Gamow–Teller theory–experiment discrepancies in the A = 9 mirror triplet.

## Overview

This repository contains the data and computational materials associated with the study:

**Machine-Learning and Gradient-Boosted Identification of Gamow–Teller Theory–Experiment Discrepancies in the A = 9 Mirror Triplet**

The study analyzes Gamow–Teller B(GT) strengths for the A = 9 mirror systems:

- ⁹Li → ⁹Be
- ⁹Be → ⁹B
- ⁹C → ⁹B

The dataset contains **108 rows**, corresponding to 6 final states × 3 transitions × 6 shell-model calculation sets.

## Methods

The repository includes the analysis pipeline for:

- Random Forest classification
- XGBoost classification
- Leave-One-Out Cross-Validation (LOO-CV)
- Group-wise Leave-One-State-Out Cross-Validation (LOSO-CV)
- Block-bootstrap confidence intervals
- SHAP feature attribution
- Experimental B(GT) strength classification
- Weak-state identification
- Figure generation

The theoretical B(GT) values were obtained from NuShellX@MSU-related data files and the processed dataset was constructed from the supplied source data.

## Dataset

The main processed dataset is:

`data/processed/A9_GT_108_rows_verified.csv`

The repository also preserves the uploaded raw `.bln` and `.grf` files under:

`data/raw/`

The discrepancy criterion used in the analysis is:

`|log10(B(GT)_th / B(GT)_exp)| > 0.7`

which corresponds to a theoretical-to-experimental difference of approximately a factor of five.

## Repository Structure

```text
A9-GT-ML-Discrepancy-Analysis/
│
├── README.md
├── CITATION.cff
│
├── data/
│   ├── raw/
│   └── processed/
│
├── scripts/
│   ├── run_full_analysis.py
│   ├── block_bootstrap_ci.py
│   ├── run_shap.py
│   ├── generate_figures.py
│   └── validate_full_dataset.py
│
├── results/
├── figures/
├── docs/
└── environment/
    └── requirements.txt



