# Time Series Analysis & Forecasting

## Overview
Decomposes the classic Air Passengers time series into trend, seasonal, and residual components. Performs stationarity testing (ADF test), explores autocorrelation structures (ACF/PACF), and builds SARIMA models for forecasting.

## Dataset
| Property | Detail |
|----------|--------|
| Name | Monthly Airline Passengers |
| Period | 1949–1960 (144 observations) |
| Source | Box & Jenkins (1976) |
| Pattern | Upward trend + multiplicative seasonality |

## Methods
1. **Time series visualization** — Plot raw series, identify trend and seasonality
2. **Decomposition** — Separate trend, seasonal, and residual components
3. **Stationarity testing** — Augmented Dickey-Fuller (ADF) test
4. **ACF/PACF analysis** — Identify autocorrelation patterns for model selection
5. **SARIMA modeling** — Seasonal ARIMA for capturing both trend and seasonality
6. **Forecasting** — Out-of-sample predictions with confidence intervals

## Figures
| File | Description |
|------|-------------|
| `proyek4_deret_waktu.png` | Raw time series plot |
| `proyek4_dekomposisi.png` | Trend/seasonal/residual decomposition |
| `proyek4_acf_pacf.png` | ACF and PACF plots |
| `proyek4_prediksi_uji.png` | Test set predictions |
| `proyek4_forecast.png` | Future forecast with confidence intervals |

## Tech Stack
- Python, NumPy, Pandas
- statsmodels (seasonal_decompose, SARIMAX, adfuller, ACF/PACF)
- Matplotlib, Seaborn

## How to Run
```bash
cd 09-time-series-analysis
jupyter notebook time_series_analysis.ipynb
```
