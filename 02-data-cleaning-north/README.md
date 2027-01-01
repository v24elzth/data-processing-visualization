# Data Cleaning — North Dataset

## Overview
A comprehensive data cleaning exercise on an environmental/climate dataset from the northern region. The notebook tackles real-world data quality issues including anomalous sentinel values, low-variance features, and multicollinearity.

## Dataset
| Property | Detail |
|----------|--------|
| Name | North (Environmental/Climate) |
| Format | `.xls` |
| Key Issue | Contains `-9999.0` as sentinel for missing values |

## Methods
1. **Remove constant-value columns** — Single-value columns provide no predictive power
2. **Remove index/identifier columns** — Non-informative columns (e.g., `region` with only one value)
3. **Handle anomalous values** — Replace `-9999.0` sentinels with `NaN`
4. **Low-variance feature removal** — Variance threshold after handling anomalies
5. **Duplicate row detection and removal**
6. **Correlation-based feature selection** — Remove redundant highly-correlated features

## Key Takeaways
- Sentinel values like `-9999.0` can severely distort variance calculations if not handled first
- Order of cleaning operations matters — anomaly handling must precede variance analysis

## Tech Stack
- Python, NumPy, Pandas
- scikit-learn (VarianceThreshold, LogisticRegression, RandomForestClassifier)

## Data Setup
The `north.xls` file exceeds GitHub's file size limit and is not included in the repository. Place it in the `data/` folder before running the notebook.

## How to Run
```bash
cd 02-data-cleaning-north
# Place north.xls in data/ folder
jupyter notebook data_cleaning_north_dataset.ipynb
```
