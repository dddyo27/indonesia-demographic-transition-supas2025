# Indonesia Demographic Transition Analysis — SUPAS 2025

### Provincial Demographic Analysis Using Python, QGIS, and Geospatial Visualization

## 1. Project Overview

This project examines demographic characteristics and spatial variations across 38 provinces in Indonesia using data from the 2025 Intercensal Population Survey (SUPAS 2025), published by Statistics Indonesia (Badan Pusat Statistik/BPS).

The analysis combines statistical processing using Python and spatial visualization using QGIS to explore differences in population dependency, ageing, fertility, mortality, and migration patterns across Indonesian provinces.

The project aims to provide a provincial-level overview of demographic conditions through statistical summaries, correlation analysis, provincial rankings, and thematic maps.

## 2. Data Source

**Primary data source:**

- Institution: Statistics Indonesia (BPS)
- Publication: Penduduk dan Indikator Kependudukan Hasil Survei Penduduk Antar Sensus 2025
- Survey: SUPAS 2025
- Geographic coverage: 38 provinces in Indonesia
- Unit of analysis: Province

The dataset used in this project was compiled from the provincial statistical tables in the BPS publication.

## 3. Demographic Indicators

Nine demographic indicators were included in the analysis.

| Indicator | Description | Unit |
|---|---|---|
| Dependency Ratio | Population dependency ratio | Percent |
| Elderly Population (60+) | Share of population aged 60 and above | Percent |
| Total Fertility Rate (TFR) | Average number of children per woman | Children per woman |
| Infant Mortality Rate (IMR) | Infant deaths per 1,000 live births | Per 1,000 live births |
| Child Mortality Rate (CMR) | Deaths among children aged 1–4 | Per 1,000 |
| Under-Five Mortality Rate (U5MR) | Under-five deaths per 1,000 live births | Per 1,000 live births |
| In-Migration | Total number of incoming migrants | Persons |
| Out-Migration | Total number of outgoing migrants | Persons |
| Net Migration | Difference between in-migration and out-migration | Persons |

## 4. Methodology

The project was conducted through several stages:

1. **Data Collection:** Compiling provincial demographic indicators from the BPS SUPAS 2025 publication.
2. **Data Preparation:** Organizing the data into a structured dataset and checking missing values.
3. **Descriptive Statistics:** Calculating statistical summaries, including mean, standard deviation, minimum, and maximum.
4. **Provincial Ranking:** Identifying provinces with the highest and lowest values for each indicator.
5. **Correlation Analysis:** Applying Spearman rank correlation to examine relationships between demographic indicators.
6. **Statistical Visualization:** Producing comparative charts and a correlation heatmap using Python.
7. **Spatial Analysis:** Joining demographic attributes with provincial administrative boundaries in QGIS.
8. **Thematic Mapping:** Creating provincial-level maps to visualize geographical variations.

## 5. Statistical Analysis and Results

### 5.1 Descriptive Statistics

Descriptive statistics were calculated to summarize demographic variations across the 38 provinces.

| Indicator | Mean | Minimum | Maximum |
|---|---:|---:|---:|
| Dependency Ratio (%) | 46.23 | 35.83 | 75.40 |
| Elderly Population 60+ (%) | 10.28 | 6.71 | 17.83 |
| Total Fertility Rate (TFR) | 2.29 | 1.79 | 2.78 |
| Infant Mortality Rate (IMR) | 18.77 | 9.26 | 37.04 |
| Child Mortality Rate (CMR) | 3.77 | 1.47 | 10.37 |
| Under-Five Mortality Rate (U5MR) | 22.54 | 10.73 | 46.80 |

Complete descriptive statistics: [View CSV](outputs/tables/Statistik_Deskriptif.csv)

### 5.2 Provincial Ranking Analysis

Provincial rankings were generated to compare demographic indicators and identify geographical differences.

| Indicator | Output |
|---|---|
| Dependency Ratio | [View ranking](outputs/tables/Ranking_Rasio_Ketergantungan.csv) |
| Elderly Population 60+ | [View ranking](outputs/tables/Ranking_Lansia_60+.csv) |
| TFR | [View ranking](outputs/tables/Ranking_TFR.csv) |
| IMR | [View ranking](outputs/tables/Ranking_IMR.csv) |
| CMR | [View ranking](outputs/tables/Ranking_CMR.csv) |
| U5MR | [View ranking](outputs/tables/Ranking_U5MR.csv) |
| In-Migration | [View ranking](outputs/tables/Ranking_Migrasi_Masuk.csv) |
| Out-Migration | [View ranking](outputs/tables/Ranking_Migrasi_Keluar.csv) |
| Net Migration | [View ranking](outputs/tables/Ranking_Migrasi_Neto.csv) |

### 5.3 Correlation Analysis

Spearman rank correlation was used to examine statistical associations among the demographic indicators.

The correlation matrix provides an overview of the direction and strength of relationships between selected demographic variables.

![Spearman Correlation Heatmap](outputs/figures/Korelasi_Spearman_Heatmap.png)

Complete correlation matrix: [View Spearman Correlation CSV](outputs/tables/Korelasi_Spearman.csv)

### 5.4 Statistical Visualizations

The following figures present comparisons of demographic indicators across Indonesian provinces.

**A. Dependency Ratio**

![Dependency Ratio](outputs/figures/Rasio_Ketergantungan.png)

**B. Elderly Population (60+)**

![Elderly Population](outputs/figures/Lansia_60+.png)

**C. Total Fertility Rate (TFR)**

![Total Fertility Rate](outputs/figures/TFR.png)

**D. Infant Mortality Rate (IMR)**

![Infant Mortality Rate](outputs/figures/IMR.png)

**E. Under-Five Mortality Rate (U5MR)**

![Under-Five Mortality Rate](outputs/figures/U5MR.png)

**F. In-Migration**

![In-Migration](outputs/figures/Migrasi_Masuk.png)

**G. Out-Migration**

![Out-Migration](outputs/figures/Migrasi_Keluar.png)

**H. Net Migration**

![Net Migration](outputs/figures/Migrasi_Neto.png)

## 6. Spatial Analysis and Thematic Maps

Spatial analysis was conducted using QGIS by joining the demographic dataset with provincial administrative boundary data.

Seven thematic maps were produced to illustrate the geographical distribution of selected demographic indicators.

### 6.1 Dependency Ratio

![Dependency Ratio Map](<maps/Dependency Ratio FINAL.jpeg>)

### 6.2 Elderly Population (60+)

![Elderly Population Map](<maps/Penduduk Lansia Usia 60.jpeg>)

### 6.3 Total Fertility Rate (TFR)

![TFR Map](<maps/TFR.jpeg>)

### 6.4 Infant Mortality Rate (IMR)

![IMR Map](<maps/IMR.jpeg>)

### 6.5 Net Migration

![Net Migration Map](<maps/Migrasi Neto.jpeg>)

### 6.6 In-Migration

![In-Migration Map](<maps/Migras Masuk.jpeg>)

### 6.7 Out-Migration

![Out-Migration Map](<maps/Migrasi Keluar.jpeg>)

## 7. Processed Dataset

The processed dataset contains demographic indicators for 38 Indonesian provinces.

[View Processed Dataset — 38 Provinces](outputs/tables/Dataset_38_Provinsi.csv)

## 8. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data processing and statistical analysis |
| Google Colab | Cloud-based Python notebook environment |
| Pandas | Data manipulation and statistical summaries |
| NumPy | Numerical operations |
| Matplotlib | Statistical charts and visualization |
| Seaborn | Correlation heatmap visualization |
| SciPy | Statistical analysis |
| QGIS | Geospatial analysis and thematic mapping |
| GitHub | Project documentation and version control |

## 9. Repository Structure

```text
indonesia-demographic-transition-supas2025/
│
├── maps/
│   ├── Dependency Ratio FINAL.jpeg
│   ├── IMR.jpeg
│   ├── Migras Masuk.jpeg
│   ├── Migrasi Keluar.jpeg
│   ├── Migrasi Neto.jpeg
│   ├── Penduduk Lansia Usia 60.jpeg
│   └── TFR.jpeg
│
├── outputs/
│   ├── figures/
│   │   ├── Rasio_Ketergantungan.png
│   │   ├── Lansia_60+.png
│   │   ├── TFR.png
│   │   ├── IMR.png
│   │   ├── U5MR.png
│   │   ├── Migrasi_Masuk.png
│   │   ├── Migrasi_Keluar.png
│   │   ├── Migrasi_Neto.png
│   │   └── Korelasi_Spearman_Heatmap.png
│   │
│   └── tables/
│       ├── Dataset_38_Provinsi.csv
│       ├── Statistik_Deskriptif.csv
│       ├── Korelasi_Spearman.csv
│       └── Ranking_*.csv
│
├── Analisis_Demografi_SUPAS2025.ipynb
├── requirements.txt
└── README.md
```

## 10. Limitations

Several limitations should be considered when interpreting the results:

- Some provincial migration values are unavailable due to data reliability considerations in the original publication.
- Missing migration values are retained as missing values and are not treated as zero.
- Migration indicators represent absolute numbers of persons rather than population-standardized migration rates.
- The elderly population indicator refers to people aged 60 and above, not 65 and above.
- Spearman correlation indicates statistical association and does not establish causality.
- Correlation results among mortality indicators require further validation against the original BPS publication.
- The dataset was compiled from published tables and should be checked against the original source before being used for further research.

## 11. Conclusion

This project demonstrates how demographic data can be integrated with statistical computing and geospatial visualization to examine population characteristics across Indonesian provinces.

By combining Python-based statistical analysis and QGIS thematic mapping, the project provides a multidimensional overview of demographic variations in Indonesia based on SUPAS 2025.

The resulting repository serves as a reproducible academic portfolio showcasing data preparation, statistical analysis, visualization, and geospatial mapping workflows.

## 12. Author and Project Repository

**Project:** Indonesia Demographic Transition Analysis — SUPAS 2025

**Repository:** [GitHub Project](https://github.com/dddyo27/indonesia-demographic-transition-supas2025)

**Tools:** Python, Google Colab, QGIS, and GitHub

**Data Source:** Statistics Indonesia (BPS), SUPAS 2025.
