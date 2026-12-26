
# Provincial Demographic Analysis of Indonesia Using SUPAS 2025

A provincial-level demographic analysis of Indonesia using data from the 2025 Intercensal Population Survey (SUPAS 2025), published by Statistics Indonesia (BPS).

This project examines demographic characteristics and differences across 38 Indonesian provinces through statistical analysis, data visualization, and thematic mapping.

The analysis combines Python-based data processing in Google Colab with geospatial visualization using QGIS.

---

## 1. Project Overview

Indonesia has diverse demographic characteristics across its provinces. Differences in fertility, mortality, population ageing, dependency ratios, and migration provide important insights into regional demographic conditions.

This project aims to:

- Examine demographic indicators across 38 Indonesian provinces.
- Identify provinces with the highest and lowest values for selected indicators.
- Explore relationships between demographic variables using Spearman correlation.
- Visualize provincial demographic patterns through thematic maps.
- Present statistical outputs in figures and downloadable tables.

## 2. Data Source

**Primary source:**  
Statistics Indonesia (Badan Pusat Statistik/BPS).

**Dataset:**  
Hasil Survei Penduduk Antar Sensus (SUPAS) 2025.

The provincial dataset was compiled from relevant SUPAS 2025 tables and contains demographic indicators for 38 provinces in Indonesia.

**Geographical data:**  
Provincial administrative boundaries of Indonesia (38 provinces).

## 3. Demographic Indicators

The analysis covers nine demographic indicators:

| Indicator | Description |
|---|---|
| Dependency Ratio | Ratio of dependent-age population to working-age population |
| Elderly Population (60+) | Percentage of population aged 60 and above |
| Total Fertility Rate (TFR) | Average number of children per woman |
| Infant Mortality Rate (IMR) | Infant deaths per 1,000 live births |
| Child Mortality Rate (CMR) | Deaths among children aged 1–4 per 1,000 |
| Under-Five Mortality Rate (U5MR) | Under-five deaths per 1,000 live births |
| In-Migration | Total number of incoming migrants |
| Out-Migration | Total number of outgoing migrants |
| Net Migration | Difference between in-migration and out-migration |

## 4. Methodology

The project was conducted through the following stages:

### 4.1 Data Preparation

- Compiled provincial demographic indicators from BPS SUPAS 2025.
- Organized the data into a structured Excel dataset.
- Selected 38 provinces and excluded the national aggregate row from provincial analysis.
- Checked missing values and prepared the dataset for analysis.

### 4.2 Statistical Analysis Using Python

Python analysis was conducted in Google Colab using:

- Pandas for data processing.
- NumPy for numerical operations.
- Matplotlib and Seaborn for visualization.
- SciPy for statistical analysis.

The analysis includes:

1. Descriptive statistics.
2. Provincial ranking (top five and bottom five).
3. Spearman rank correlation analysis.
4. Heatmap visualization of demographic correlations.
5. Scatter plots to explore selected relationships between demographic indicators.

### 4.3 Geospatial Analysis Using QGIS

QGIS was used to:

- Prepare and join provincial demographic data with administrative boundaries.
- Conduct attribute and geometry checks.
- Classify demographic indicators.
- Create provincial thematic maps.
- Export map layouts for presentation.

## 5. Thematic Maps

The following maps illustrate the spatial distribution of demographic indicators across Indonesia's 38 provinces.

### 5.1 Dependency Ratio

![Dependency Ratio Map](maps/Dependency_Ratio_FINAL.jpeg)

### 5.2 Elderly Population (60+)

![Elderly Population Map](maps/Penduduk_Lansia_60.jpeg)

### 5.3 Total Fertility Rate (TFR)

![Total Fertility Rate Map](maps/TFR.jpeg)

### 5.4 Infant Mortality Rate (IMR)

![Infant Mortality Rate Map](maps/IMR.jpeg)

### 5.5 Net Migration

![Net Migration Map](maps/Migrasi_Neto.jpeg)

### 5.6 In-Migration

![In-Migration Map](maps/Migrasi_Masuk.jpeg)

### 5.7 Out-Migration

![Out-Migration Map](maps/Migrasi_Keluar.jpeg)

## 6. Statistical Analysis and Figures

The following figures present the statistical outputs generated using Python in Google Colab.

### 6.1 Dependency Ratio

![Dependency Ratio Figure](outputs/figures/Rasio_Ketergantungan.png)

### 6.2 Elderly Population (60+)

![Elderly Population Figure](outputs/figures/Lansia_60+.png)

### 6.3 Total Fertility Rate (TFR)

![TFR Figure](outputs/figures/TFR.png)

### 6.4 Infant Mortality Rate (IMR)

![IMR Figure](outputs/figures/IMR.png)

### 6.5 Under-Five Mortality Rate (U5MR)

![U5MR Figure](outputs/figures/U5MR.png)

### 6.6 In-Migration

![In-Migration Figure](outputs/figures/Migrasi_Masuk.png)

### 6.7 Out-Migration

![Out-Migration Figure](outputs/figures/Migrasi_Keluar.png)

### 6.8 Net Migration

![Net Migration Figure](outputs/figures/Migrasi_Neto.png)

### 6.9 Spearman Correlation Heatmap

![Spearman Correlation Heatmap](outputs/figures/Korelasi_Spearman_Heatmap.png)

## 7. Processed Dataset and Statistical Tables

The processed dataset and statistical outputs are available in CSV format.

### 7.1 Main Dataset and Descriptive Statistics

- [Dataset of 38 Provinces](outputs/tables/Dataset_38_Provinsi.csv)
- [Descriptive Statistics](outputs/tables/Statistik_Deskriptif.csv)
- [Spearman Correlation Matrix](outputs/tables/Korelasi_Spearman.csv)

### 7.2 Provincial Rankings

**Demographic indicators**

- [Dependency Ratio Ranking](outputs/tables/Ranking_Rasio_Ketergantungan.csv)
- [Elderly Population Ranking (60+)](outputs/tables/Ranking_Lansia_60+.csv)
- [TFR Ranking](outputs/tables/Ranking_TFR.csv)

**Mortality indicators**

- [IMR Ranking](outputs/tables/Ranking_IMR.csv)
- [CMR Ranking](outputs/tables/Ranking_CMR.csv)
- [U5MR Ranking](outputs/tables/Ranking_U5MR.csv)

**Migration indicators**

- [In-Migration Ranking](outputs/tables/Ranking_Migrasi_Masuk.csv)
- [Out-Migration Ranking](outputs/tables/Ranking_Migrasi_Keluar.csv)
- [Net Migration Ranking](outputs/tables/Ranking_Migrasi_Neto.csv)

## 8. Key Analytical Considerations

Several considerations are important when interpreting the results:

- The analysis covers 38 provinces in Indonesia.
- Migration indicators represent absolute numbers of migrants, not population-standardized migration rates.
- Missing migration values are retained as missing data and are not treated as zero.
- Spearman correlation describes the strength and direction of monotonic associations; it does not establish causality.
- Correlation results should be interpreted carefully, particularly where mortality indicators show very high correlations.
- The compiled dataset should be checked against the original BPS publication before being used for further research or policy conclusions.

## 9. Tools and Technologies

| Tool | Application |
|---|---|
| Python | Statistical analysis and data processing |
| Google Colab | Cloud-based Python environment |
| Pandas and NumPy | Data manipulation |
| Matplotlib and Seaborn | Statistical visualization |
| SciPy | Statistical analysis |
| QGIS | Geospatial analysis and thematic mapping |
| GitHub | Project documentation and version control |

## 10. Repository Structure

```text
indonesia-demographic-transition-supas2025/
│
├── maps/
│   ├── Dependency_Ratio_FINAL.jpeg
│   ├── IMR.jpeg
│   ├── Migrasi_Keluar.jpeg
│   ├── Migrasi_Masuk.jpeg
│   ├── Migrasi_Neto.jpeg
│   ├── Penduduk_Lansia_60.jpeg
│   └── TFR.jpeg
│
├── outputs/
│   ├── figures/
│   │   ├── IMR.png
│   │   ├── Lansia_60+.png
│   │   ├── Migrasi_Keluar.png
│   │   ├── Migrasi_Masuk.png
│   │   ├── Migrasi_Neto.png
│   │   ├── NamaFileHeatmap.png
│   │   ├── Rasio_Ketergantungan.png
│   │   ├── TFR.png
│   │   └── U5MR.png
│   │
│   └── tables/
│       ├── Dataset_38_Provinsi.csv
│       ├── Korelasi_Spearman.csv
│       ├── Ranking_CMR.csv
│       ├── Ranking_IMR.csv
│       ├── Ranking_Lansia_60+.csv
│       ├── Ranking_Migrasi_Keluar.csv
│       ├── Ranking_Migrasi_Masuk.csv
│       ├── Ranking_Migrasi_Neto.csv
│       ├── Ranking_Rasio_Ketergantungan.csv
│       ├── Ranking_TFR.csv
│       ├── Ranking_U5MR.csv
│       └── Statistik_Deskriptif.csv
│
├── Analisis_Demografi_SUPAS2025.ipynb
└── README.md
```

## 11. Reproducibility

The Python analysis notebook is available in this repository:

[Analisis_Demografi_SUPAS2025.ipynb](Analisis_Demografi_SUPAS2025.ipynb)

The notebook contains the data preparation, statistical analysis, visualization, and export procedures used in this project.

To reproduce the analysis, open the notebook using Google Colab and provide the required input dataset.

## 12. Author

Developed as an academic geospatial and demographic analysis project.

**Focus areas:**  
Demographic Analysis | GIS | Spatial Data Visualization | Python | Population Studies

---

**Data source:** Statistics Indonesia (BPS), SUPAS 2025.
