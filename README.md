# Recode 2030: Forecasting Global Renewable Energy Leaders to Advance Clean Energy Access

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/maratmartypasha/renewable-energy-2030-forecasting-sdg7/blob/main/renewable_energy_2030_forecasting.ipynb)

> 🥉 **3rd place (2nd runner-up), Data Science category, FIT Competition 2025**, organized by the Computer Science Student Association, Faculty of Information Technology, Satya Wacana Christian University. Theme: *Recode the Earth: Digital Innovation for Sustainable Future*.
> This repository contains our **preliminary-round submission**: the notebook and the technical report.

**Team RGM Data Hunters, Universitas Airlangga:** Muhammad Raka Falahdzaky Astyard, Gaida Salsabila Arden, Marat Martypasha

---

## Overview

The project uses machine learning to look at the global clean energy transition and SDG 7 (affordable and clean energy) from three angles:

1. **Goal 1: Forecasting.** Predict renewable electricity capacity per capita in 2030 with an XGBoost regressor, and rank the top 10 countries.
2. **Goal 2: Clean energy access.** Predict 2030 access to electricity and clean cooking fuels with Random Forest regressors, and classify each country's SDG 7 access level.
3. **Goal 3: Clustering.** Group countries into Leader, Emerging and Lagging with PCA + K-Means, and rank them with a weighted composite leadership score.

<img src="figures/methodology_flowchart.png" alt="Methodology flowchart" width="560">

## Data

[Global Data on Sustainable Energy (2000–2020)](https://www.kaggle.com/datasets/anshtanwar/global-data-on-sustainable-energy) on Kaggle: 176 countries and 21 indicators.

**Preprocessing:**
- Missing financial-flow values filled with the country mean, then the global median. Other missing values filled with the median.
- Outliers clipped with IQR-based winsorizing (1.5 × IQR).
- MinMaxScaler for the regression models, StandardScaler (z-score) for clustering.
- Two training windows compared: long-term (2000–2020) and recent (2010–2020).

## Results

### Goal 1: Renewable capacity per capita in 2030 (XGBoost)

The model was trained on years before 2020 and tested on 2020. Predictions for 2030 reuse each country's 2020 features as a conservative baseline.

| Training window | RMSE | R² |
|---|---|---|
| Long-term (2000–2020) | 250.98 | 0.267 |
| Recent (2010–2020) | 249.82 | 0.274 |

The R² is moderate, so the forecasts are best read as a **relative ranking** rather than exact values. The top 10 is almost identical in both windows:

| Rank | Long-term (W/person) | Recent (W/person) |
|---|---|---|
| 1 | Bhutan (3,006) | Bhutan (3,019) |
| 2 | Paraguay (1,222) | Paraguay (1,231) |
| 3 | Uruguay (1,056) | Uruguay (1,066) |
| 4 | Georgia (946) | Georgia (958) |
| 5 | New Caledonia (705) | Brazil (700) |
| 6 | Brazil (675) | New Caledonia (689) |
| 7 | Chile (666) | Chile (670) |
| 8 | Costa Rica (623) | China (617) |
| 9 | China (620) | Costa Rica (617) |
| 10 | Turkey (590) | Turkey (586) |

![Predicted renewable capacity per capita in 2030, long-term scenario](figures/renewable_capita_2030_map.png)

**Renewable energy share** is the strongest predictor in both windows (importance 0.268 long-term, 0.329 recent). Financial flows and GDP per capita follow in the long-term model, and access to clean fuels and financial flows in the recent model.

![XGBoost feature importance, 2000–2020](figures/feature_importance_long_term.png)

### Goal 2: Clean energy access in 2030 (Random Forest)

Predicted access levels are grouped as Very Low (0–25%), Low (25–50%), Moderate (50–75%), Nearly Universal (75–99%) and Universal (100%). Many countries in Sub-Saharan Africa are still in the lower groups for clean cooking fuels by 2030.

![Predicted share of population with access to clean cooking fuels in 2030](figures/clean_fuel_access_2030_map.png)

### Goal 3: Renewable energy leadership clusters (PCA + K-Means)

Seven 2020 indicators were standardized and clustered with K-Means (K = 3). PCA reduced them to two components to plot the clusters. Each cluster was labeled Leader, Emerging or Lagging by its average composite score, which weights the standardized indicators as follows:

| Indicator | Weight |
|---|---|
| Access to electricity | +0.15 |
| Access to clean fuels | +0.15 |
| GDP per capita | +0.20 |
| Financial flows | +0.15 |
| Renewable capacity per capita | +0.20 |
| Energy intensity | −0.10 |
| CO₂ emissions | −0.05 |

![Global renewable energy leadership clusters, 2020](figures/leadership_clusters_2020_map.png)

![Top 10 countries by composite leadership score](figures/top10_composite_score.png)

### Key insights

- **Hydropower-rich countries lead the forecasts.** Bhutan and Paraguay top the 2030 renewable capacity ranking.
- **Clean fuel access gaps persist**, especially in least-developed countries.
- **Composite scoring rewards balanced progress.** Some countries rank high without leading any single indicator.
- **Macroeconomic data alone has limits.** The moderate R² shows that policy shifts, conflict or technology changes can move the trends.

## Repository structure

```
├── renewable_energy_2030_forecasting.ipynb   # full notebook with outputs
├── requirements.txt                          # Python packages used
├── docs/
│   └── technical_report_rgm_data_hunters.pdf # technical report submitted to the competition
└── figures/                                  # figures used in this README
```

## How to run

1. Click **Open In Colab** above.
2. Download `global-data-on-sustainable-energy (1).csv` from the [Kaggle dataset page](https://www.kaggle.com/datasets/anshtanwar/global-data-on-sustainable-energy).
3. Run all cells (**Runtime → Run all**). When the first code cell asks for a file, upload the CSV. The notebook reads it under the name `global-data-on-sustainable-energy (1).csv`, so rename your file if it differs.

The world maps are interactive Plotly charts. They appear when the notebook runs in Colab but not in GitHub's notebook preview, so static copies are in `figures/`.

**Tech stack:** Python, pandas, NumPy, scikit-learn, XGBoost, matplotlib, seaborn, Plotly
