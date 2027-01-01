# Data Cleaning & Feature Selection

## Overview
This experiment evaluates how different data cleaning and feature selection techniques impact classification model performance. Two datasets — **Oil Spill Detection** and **Iris** — are used to demonstrate a systematic cleaning pipeline.

## Datasets
| Dataset | Source | Instances | Features |
|---------|--------|-----------|----------|
| Oil Spill | UCI ML Repository | 937 | 49 |
| Iris | UCI ML Repository | 150 | 4 |

## Methods
The notebook walks through a progressive cleaning pipeline, measuring model accuracy at each stage:

1. **Baseline model** — Raw features with feature scaling (Logistic Regression)
2. **Remove constant features** — Drop columns with zero variance
3. **Remove low-variance features** — Variance threshold filtering
4. **Remove duplicate rows** — Eliminate exact duplicates
5. **Remove correlated features** — Drop highly correlated feature pairs (threshold-based)

## Key Results
- Baseline accuracy on Oil Spill: ~96.8%
- Each cleaning step is evaluated for its contribution to Sensitivity, Precision, and overall accuracy
- The Iris dataset serves as a comparison benchmark

## Tech Stack
- Python, NumPy, Pandas
- scikit-learn (LogisticRegression, VarianceThreshold, cross-validation)
- Matplotlib

## How to Run
```bash
cd 01-data-cleaning-oil-spill
jupyter notebook data_cleaning_feature_selection.ipynb
```
