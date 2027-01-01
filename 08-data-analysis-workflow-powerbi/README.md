# Data Analysis Workflow & Visualization

## Overview
A complete data analysis workflow on NYC air quality data, covering data cleaning, transformation, aggregation, and comprehensive visualizations. The project analyzes pollution trends (PM2.5, NO2, and other pollutants) across New York City boroughs over time.

## Dataset
| Property | Detail |
|----------|--------|
| Name | Air Quality of New York City |
| Source | NYC OpenData via catalog.data.gov |
| Records | ~19,827 |
| Key Metrics | PM2.5, NO2, Ozone, and other pollutants |
| Geography | NYC boroughs |

## Analysis Pipeline
1. **Data loading & inspection** — Structure, types, missing values
2. **Data cleaning** — Handle nulls, standardize columns
3. **Aggregation** — Compute borough-level and time-period summaries
4. **Visualization suite:**
   - PM2.5 trend over time
   - Average PM2.5 by borough
   - PM2.5 heatmap (borough × time)
   - PM2.5 boxplot distribution
   - NO2 trend analysis
   - Multi-pollutant comparison

## Figures
| File | Description |
|------|-------------|
| `viz1_tren_pm25.png` | PM2.5 trend over time |
| `viz2_avg_pm25_borough.png` | Average PM2.5 by borough |
| `viz3_heatmap_pm25.png` | PM2.5 heatmap |
| `viz4_boxplot_pm25.png` | PM2.5 distribution boxplot |
| `viz5_tren_no2.png` | NO2 trend |
| `viz6_all_pollutants.png` | All pollutants comparison |

## Tech Stack
- Python, NumPy, Pandas
- Matplotlib, Seaborn
- Power BI (dashboard companion — `.pbix` file in original project)

## How to Run
```bash
cd 08-data-analysis-workflow-powerbi
jupyter notebook data_analysis_workflow.ipynb
```
