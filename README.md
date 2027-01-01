# Data Processing & Visualization

A collection of 9 data science experiments covering the full spectrum of data processing, from raw data cleaning to time series forecasting. Each experiment is a self-contained Jupyter notebook with its own dataset and documentation.

## Experiments

| # | Experiment | Key Topics | Dataset |
|---|-----------|------------|---------|
| 01 | [Data Cleaning & Feature Selection](01-data-cleaning-oil-spill/) | Variance threshold, duplicate removal, correlation filtering | Oil Spill, Iris |
| 02 | [Data Cleaning — North Dataset](02-data-cleaning-north/) | Sentinel values, anomaly handling, feature selection | North (Environmental) |
| 03 | [Data Transformation & Regression](03-data-transformation/) | Scaling, encoding, cross-validation, schema alignment | Jakarta Traffic Speed |
| 04 | [Heart Disease Prediction](04-heart-disease-prediction/) | Classification, EDA, clinical data modeling | Heart Disease (Cleveland) |
| 05 | [Advanced Data Transformation](05-advanced-data-transformation/) | ETL pipeline, ColumnTransformer, mixed transformations | LPDP Scholarship |
| 06 | [Dimensionality Reduction (PCA)](06-dimensionality-reduction/) | PCA, scree plot, component analysis | Breast Cancer Wisconsin |
| 07 | [Imbalanced Data (SMOTE)](07-imbalanced-data-smote/) | SMOTE, ROC-AUC, fraud detection | Credit Card Fraud |
| 08 | [Data Analysis Workflow](08-data-analysis-workflow-powerbi/) | Data pipeline, aggregation, multi-chart visualization | NYC Air Quality |
| 09 | [Time Series Forecasting](09-time-series-analysis/) | Decomposition, SARIMA, ACF/PACF, stationarity testing | Air Passengers |

## Topics Covered

- **Data Cleaning** — Handling missing values, sentinel values, duplicates, constant/low-variance features
- **Feature Engineering** — Correlation-based selection, variance thresholds, encoding strategies
- **Data Transformation** — StandardScaler, MinMaxScaler, RobustScaler, One-Hot/Ordinal/Target Encoding
- **Classification** — Logistic Regression, Random Forest, model evaluation metrics
- **Dimensionality Reduction** — PCA, explained variance, component selection
- **Imbalanced Learning** — SMOTE oversampling, precision-recall trade-offs
- **Time Series** — Seasonal decomposition, stationarity tests, SARIMA modeling
- **Visualization** — Matplotlib, Seaborn, heatmaps, box plots, ROC curves

## Tech Stack

- **Language:** Python
- **Core Libraries:** NumPy, Pandas, Matplotlib, Seaborn
- **ML/Stats:** scikit-learn, imbalanced-learn, statsmodels
- **Environment:** Jupyter Notebook

## Repository Structure

```
.
├── README.md
├── 01-data-cleaning-oil-spill/
│   ├── README.md
│   ├── data_cleaning_feature_selection.ipynb
│   └── data/
├── 02-data-cleaning-north/
│   ├── README.md
│   ├── data_cleaning_north_dataset.ipynb
│   └── data/
├── 03-data-transformation/
│   ├── README.md
│   ├── data_transformation.ipynb
│   └── data/
├── 04-heart-disease-prediction/
│   ├── README.md
│   ├── heart_disease_prediction.ipynb
│   └── data/
├── 05-advanced-data-transformation/
│   ├── README.md
│   ├── advanced_data_transformation.ipynb
│   └── data/
├── 06-dimensionality-reduction/
│   ├── README.md
│   ├── dimensionality_reduction_pca.ipynb
│   ├── data/
│   └── figures/
├── 07-imbalanced-data-smote/
│   ├── README.md
│   ├── imbalanced_data_smote.ipynb
│   ├── data/
│   └── figures/
├── 08-data-analysis-workflow-powerbi/
│   ├── README.md
│   ├── data_analysis_workflow.ipynb
│   ├── data/
│   └── figures/
└── 09-time-series-analysis/
    ├── README.md
    ├── time_series_analysis.ipynb
    ├── data/
    └── figures/
```

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/data-processing-visualization.git
   cd data-processing-visualization
   ```

2. Install dependencies:
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn statsmodels openpyxl xlrd jupyter
   ```

3. Open any experiment:
   ```bash
   cd 06-dimensionality-reduction
   jupyter notebook dimensionality_reduction_pca.ipynb
   ```

## License

This project is for educational and portfolio purposes.
