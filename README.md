# Data-Driven PoU Trend Analysis in Indonesia (2018-2024)

> A data analysis project to examine Prevalence of Undernourishment (PoU) trends across Indonesian provinces from 2018 to 2024.

***
## Background

Food security remains a major challenge in Indonesia, especially when comparing western and eastern regions. This project analyzes provincial PoU data to identify yearly trends, regional inequality, and the relationship between population size and undernourishment.

The analysis is intended to support evidence-based decision making for policymakers, researchers, and social programs focused on reducing food insecurity.

***
## Objectives

### Questions
1. Which provinces experienced the sharpest PoU increase from 2018 to 2024?
2. In which year was the national average PoU at its worst level?
3. What are the minimum and maximum PoU values in the dataset?
4. How does PoU trend by province over time (2018-2024)?
5. Is PoU associated with population size?
6. How wide is PoU variation across provinces each year?
7. Which provinces improved the most and worsened the most between 2018 and 2024?

***
## Repository Structure

```text
├── README.md                           <- Project overview (this file)
├── description.md                      <- Project summary and references
├── P0M1_Hernanda_Rifaldi.ipynb         <- Main notebook (analysis + visualization)
├── P0M1_Hernanda_Rifaldi_dataset.csv   <- Raw dataset
├── papua.png                           <- Supporting image asset
└── assignment-rubrics.png              <- Course rubric image
```

***
## Dataset

- Source: [Data Indonesia (data.go.id)](https://data.go.id/dataset/dataset/jumlah-penduduk-yang-mengalami-ketidakcukupan-konsumsi-pangan-provinsi-update-tahun-2024)
- Shape: 242 rows x 5 columns
- Missing values: 0
- Duplicate rows: 0

### Columns
- `No`: row index from source file
- `Tahun`: year (2018-2024)
- `Provinsi`: province name
- `PoU`: prevalence of undernourishment (%)
- `Jumlah_Penduduk`: population count

***
## Analysis Highlights

- Descriptive statistics by year (mean, dispersion, skewness, kurtosis)
- Spearman correlation between PoU and population
- National PoU trend line (2018-2024)
- Provincial PoU heatmap
- Distribution comparison by year (spread and outliers)
- Top 3 highest-PoU and lowest-PoU provinces per year
- Province-level change analysis from 2018 to 2024

***
## Tech Stack

| Library | Purpose |
|---|---|
| `pandas` | Data cleaning, aggregation, and transformation |
| `scipy` | Spearman/Pearson statistical tests |
| `matplotlib` | Core plotting |
| `seaborn` | Statistical visualization styling |
| `jupyter` | Interactive notebook workflow |

***
## Getting Started

### 1. Clone this repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Install dependencies

```bash
pip install pandas scipy matplotlib seaborn jupyter
```

### 3. Run the notebook

```bash
jupyter notebook P0M1_Hernanda_Rifaldi.ipynb
```

***
## Key Results

| Metric | Value |
|---|---|
| Overall mean PoU | 11.61% |
| Overall median PoU | 9.36% |
| National worst year (highest avg PoU) | 2022 (13.68%) |
| National best year (lowest avg PoU) | 2019 (10.31%) |
| Spearman correlation (`PoU` vs `Jumlah_Penduduk`) | -0.456 |
| Most improved province (2018->2024) | Papua (-12.29 points) |
| Most worsened province (2018->2024) | Kepulauan Riau (+5.16 points) |

***
## Dashboard

- [PoU Indonesia Dashboard](https://public.tableau.com/app/profile/hernanda.rifaldi/viz/PoUIndonesia/Dashboard4)
- [PoU Change 2018 to 2024](https://public.tableau.com/app/profile/hernanda.rifaldi/viz/PerubahanPoU2018ke2024/Dashboard7)
- [Descriptive and Inferential Statistics Dashboard](https://public.tableau.com/app/profile/hernanda.rifaldi/viz/StatifikdeskriptifdanInferentialPoUIndonesia/Dashboard5)

***
## Recommendation

The findings indicate a persistent east-west gap in food security. Priority interventions should focus on provinces with consistently high PoU, while preserving and scaling successful strategies from provinces that achieved strong improvement between 2018 and 2024.

***
## Author

Hernanda Rifaldi

***
## License

This project is for educational and analytical purposes.
"# Evaluation-PoU-in-Indonesia-2018-2024" 
