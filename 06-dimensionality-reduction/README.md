# Dimensionality Reduction with PCA

## Overview
Applies Principal Component Analysis (PCA) to reduce a 30-dimensional breast cancer feature space while evaluating the trade-off between dimensionality and classification accuracy. Includes scree plots, 2D projections, and systematic component-count evaluation.

## Dataset
| Property | Detail |
|----------|--------|
| Name | Breast Cancer Wisconsin (Diagnostic) |
| Source | UCI Machine Learning Repository |
| Instances | 569 |
| Features | 30 numeric (cell nucleus measurements) |
| Target | Malignant / Benign |

## Methods
1. **Correlation analysis** — Heatmap of feature correlations to motivate dimensionality reduction
2. **PCA decomposition** — Scree plot of explained variance ratios
3. **2D visualization** — Project data onto first 2 principal components
4. **Component sweep** — Train classifiers with 1 to 30 components, plot accuracy vs. number of components
5. **Comparison** — Original features vs. PCA-reduced features

## Figures
| File | Description |
|------|-------------|
| `proyek1_korelasi.png` | Feature correlation heatmap |
| `proyek1_scree_plot.png` | Scree plot (explained variance) |
| `proyek1_pca_2d.png` | 2D PCA projection |
| `proyek1_performa_vs_komponen.png` | Accuracy vs. number of components |
| `proyek1_perbandingan.png` | Original vs. PCA comparison |

## Tech Stack
- Python, NumPy, Pandas
- scikit-learn (PCA, Pipeline, StandardScaler, classification models)
- Matplotlib, Seaborn

## How to Run
```bash
cd 06-dimensionality-reduction
jupyter notebook dimensionality_reduction_pca.ipynb
```
