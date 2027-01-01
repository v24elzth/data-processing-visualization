# Advanced Data Transformation — LPDP Scholarship Prediction

## Overview
An ETL (Extract–Transform–Load) pipeline that predicts academic selection outcomes for LPDP scholarship candidates. The project compares multiple transformation strategies and evaluates their impact on model performance.

## Dataset
| Property | Detail |
|----------|--------|
| Name | LPDP Scholarship Selection Data |
| Period | Wave I, 2021 |
| Instances | 472 |
| Features | 11 (mix of numeric and categorical) |
| Target | Selection outcome (Pass/Fail) |

## Transformation Strategies Compared
| Strategy | Numeric | Nominal | Ordinal |
|----------|---------|---------|---------|
| Strategy 1 | StandardScaler | One-Hot Encoding | Ordinal Encoding |
| Strategy 2 | MinMaxScaler | One-Hot Encoding | Ordinal Encoding |
| Strategy 3 | StandardScaler | Target Encoding | Ordinal Encoding |

Each strategy produces a separate transformed CSV file (Load step of ETL).

## Key Concepts
- **StandardScaler** — For near-symmetric distributions (low skewness)
- **One-Hot Encoding** — For nominal categories without inherent order
- **Ordinal Encoding** — For ordered categories (e.g., education level)
- **ColumnTransformer** — Apply different transformations to different column groups

## Tech Stack
- Python, NumPy, Pandas
- scikit-learn (Pipeline, ColumnTransformer, various transformers)
- Matplotlib, Seaborn

## How to Run
```bash
cd 05-advanced-data-transformation
jupyter notebook advanced_data_transformation.ipynb
```
