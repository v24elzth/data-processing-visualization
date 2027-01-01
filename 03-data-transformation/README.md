# Data Transformation & Regression

## Overview
This experiment combines 12 monthly CSV files of Jakarta traffic speed data, handles real-world data inconsistencies, applies various transformation techniques (scaling and encoding), and compares regression model performance using cross-validation.

## Dataset
| Property | Detail |
|----------|--------|
| Name | Jakarta Traffic Speed Data (2019) |
| Source | Jakarta Open Data |
| Files | 12 monthly CSVs (Jan–Dec 2019) |
| Coverage | 41 major road corridors during rush hours |

## Challenges Addressed
- **Column naming inconsistency** — One month used uppercase `W` in `pencapaian_Waktu_tempuh` vs lowercase `w` in the other 11 months
- **Case mismatch in categorical values** — `pagi` vs `Pagi` (morning) appearing as different categories
- **Data merging** — Concatenating monthly files with schema alignment

## Methods
1. **Data merging & schema alignment** across 12 monthly files
2. **Cross-validation** on Linear Regression without any transformation (baseline)
3. **Feature scaling** — StandardScaler, MinMaxScaler, RobustScaler
4. **Categorical encoding** — OrdinalEncoder, OneHotEncoder
5. **Combined transformations** — Scaling + Encoding together
6. **Comparison** of accuracy scores across all strategies

## Tech Stack
- Python, NumPy, Pandas, Matplotlib
- scikit-learn (LinearRegression, KFold cross-validation, scalers, encoders)

## How to Run
```bash
cd 03-data-transformation
jupyter notebook data_transformation.ipynb
```
