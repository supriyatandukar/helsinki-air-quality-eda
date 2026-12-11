# Helsinki Air Quality EDA

## Project Overview

This project explores hourly air pollution and weather data collected in Helsinki, Finland, throughout 2023.

The goal is to investigate how meteorological conditions, particularly temperature and relative humidity, are associated with changes in air pollutant concentrations.

## Research Question

**How are weather conditions associated with hourly air-pollution patterns in Helsinki throughout 2023?**

## Dataset

The analysis uses the outdoor Helsinki dataset from [AIRWISE](https://doi.org/10.5281/zenodo.20783874).

The dataset contains hourly observations of:

| Variable | Description |
|---|---|
| NO2 | Nitrogen dioxide |
| O3 | Ozone |
| PM25 | Fine particulate matter |
| Temp | Temperature |
| Humidity | Relative humidity |
| CO | Carbon monoxide |

The weather observations were collected at the Helsinki Kaisaniemi station, while air-quality observations came from the Helsinki Kallio 2 station.

**Period:** January to December 2023.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## Project Structure

```text
helsinki-air-quality-eda/
│
├── 01_EDA.ipynb
├── README.md
├── requirements.txt
└── data/
    └── dataset_helsinki_init.csv
```

## Analysis Performed

- Dataset inspection and structure
- Data types and missing-value analysis
- Data cleaning and quality checks
- Descriptive statistics
- Monthly and hourly pollution trends
- Seasonal patterns
- Correlation analysis between weather and pollutants
- Outlier investigation
- Data visualisation

## Key Findings

- NO2 concentrations were highest in December and lowest in July.
- O3 concentrations peaked in May and were lowest in December.
- PM25 showed less consistent monthly variation, with its highest monthly average in June.
- NO2 showed a moderate negative correlation with temperature.
- O3 showed a positive correlation with temperature and a negative correlation with humidity.
- PM25 had very weak overall linear correlations with temperature and humidity.

These findings describe associations in the dataset and do not establish causal relationships.

## Data Quality and Limitations

- CO measurements were entirely missing and excluded from the analysis.
- Some NO2, O3, PM25, temperature, and humidity observations were missing.
- Negative PM25 and O3 readings require cautious interpretation and further verification against measurement documentation.
- Weather and air-quality measurements came from two different monitoring stations.
- Correlation does not imply causation.

## Current Status

**Week 1: Exploratory Data Analysis (EDA)**

This project is currently focused on understanding the dataset, identifying patterns, investigating