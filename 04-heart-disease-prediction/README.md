# Heart Disease Prediction

## Overview
A classification project that builds a predictive model for early detection of heart disease using clinical examination data from the Cleveland Clinic. The project covers the full ML pipeline from EDA through model evaluation.

## Dataset
| Property | Detail |
|----------|--------|
| Name | Heart Disease Data Set (Cleveland) |
| Source | UCI Machine Learning Repository |
| Collector | Robert Detrano, M.D., Ph.D. — Cleveland Clinic Foundation |
| Target | Presence of heart disease (binary) |

## Pipeline
1. **Exploratory Data Analysis** — Target distribution, feature statistics
2. **Data Preprocessing** — Handling missing values, feature scaling
3. **Model Training** — Classification model for heart disease prediction
4. **Evaluation** — Accuracy, confusion matrix, classification metrics

## Key Results
- Built a model capable of predicting heart disease presence from routine clinical measurements
- Analyzed which clinical features contribute most to prediction

## Tech Stack
- Python, NumPy, Pandas
- scikit-learn
- Matplotlib, Seaborn

## How to Run
```bash
cd 04-heart-disease-prediction
jupyter notebook heart_disease_prediction.ipynb
```
