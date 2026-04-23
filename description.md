# Project Description

## Project Title
National PoU Trend Analysis in Indonesia (2018-2024)

## Overview
This project analyzes the Prevalence of Undernourishment (PoU) across Indonesian provinces from 2018 to 2024. The goal is to identify national trends, regional disparities, and province-level changes to support data-driven food security insights.

## Repository Files
1. `P0M1_Hernanda_Rifaldi.ipynb` - Main notebook containing data loading, cleaning, analysis, statistics, and visualizations.
2. `P0M1_Hernanda_Rifaldi_dataset.csv` - Source dataset used in the analysis.
3. `README.md` - Main project documentation.
4. `papua.png` - Supporting visual asset.

## Problem Background
PoU is an important indicator that measures the percentage of people whose calorie intake is below minimum dietary requirements. Monitoring this indicator helps evaluate food security conditions and identify regions that need policy attention.

## Project Output
- Yearly national PoU trend analysis (line chart)
- Province-level PoU distribution and variation analysis
- Statistical analysis (descriptive and inferential)
- Comparative insights for highest/lowest PoU provinces
- Tableau dashboards for communication and exploration

## Data Summary
- Rows: 242
- Columns: 5 (`No`, `Tahun`, `Provinsi`, `PoU`, `Jumlah_Penduduk`)
- Missing values: none
- Duplicate rows: none

## Methods
- Data cleaning and validation
- Grouping and aggregation by year and province
- Descriptive statistics (mean, spread, distribution pattern)
- Inferential statistics (Spearman correlation between population and PoU)
- Data visualization with Matplotlib and Seaborn

## Tech Stack
- Python 3
- pandas
- scipy
- matplotlib
- seaborn
- Jupyter Notebook

## References
- Dataset: [Data Indonesia](https://data.go.id/dataset/dataset/jumlah-penduduk-yang-mengalami-ketidakcukupan-konsumsi-pangan-provinsi-update-tahun-2024)
- Tableau Dashboard 1: [PoU Indonesia](https://public.tableau.com/app/profile/hernanda.rifaldi/viz/PoUIndonesia/Dashboard4)
- Tableau Dashboard 2: [PoU Change 2018-2024](https://public.tableau.com/app/profile/hernanda.rifaldi/viz/PerubahanPoU2018ke2024/Dashboard7)
- Tableau Dashboard 3: [Descriptive and Inferential Statistics](https://public.tableau.com/app/profile/hernanda.rifaldi/viz/StatifikdeskriptifdanInferentialPoUIndonesia/Dashboard5)
