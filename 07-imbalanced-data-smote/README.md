# Handling Imbalanced Data with SMOTE

## Overview
Tackles extreme class imbalance (577:1 ratio) in credit card fraud detection. Compares baseline model performance against SMOTE-enhanced models using precision, recall, F1-score, and ROC-AUC metrics.

## Dataset
| Property | Detail |
|----------|--------|
| Name | Credit Card Fraud Detection |
| Source | Kaggle (ULB — Université Libre de Bruxelles) |
| Transactions | 284,807 |
| Fraud cases | 492 (0.17%) |
| Features | 30 (28 PCA-transformed + Time + Amount) |

## Class Distribution
- **Normal (Class 0):** 284,315 transactions (99.83%)
- **Fraud (Class 1):** 492 transactions (0.17%)
- **Imbalance Ratio:** ~577.9 : 1

## Methods
1. **Baseline model** — Train without addressing imbalance
2. **SMOTE (Synthetic Minority Over-sampling Technique)** — Generate synthetic fraud samples
3. **Model evaluation** — Compare confusion matrices, precision, recall, F1-score
4. **ROC-AUC analysis** — Evaluate discrimination ability

## Figures
| File | Description |
|------|-------------|
| `proyek2_distribusi_kelas.png` | Original class distribution |
| `proyek2_distribusi_smote.png` | Distribution after SMOTE |
| `proyek2_cm_baseline.png` | Confusion matrix (baseline) |
| `proyek2_cm_perbandingan.png` | Confusion matrix comparison |
| `proyek2_roc.png` | ROC curves |
| `proyek2_metrik_roc.png` | ROC-AUC metrics |

## Tech Stack
- Python, NumPy, Pandas
- scikit-learn (StandardScaler, train_test_split, classification models)
- imbalanced-learn (SMOTE)
- Matplotlib, Seaborn

## Data Setup
The `creditcard.csv` file (144MB) exceeds GitHub's file size limit. Download it from [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) and place it in the `data/` folder.

## How to Run
```bash
cd 07-imbalanced-data-smote
# Download creditcard.csv from Kaggle and place in data/
jupyter notebook imbalanced_data_smote.ipynb
```
