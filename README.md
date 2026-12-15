# European GNSS Heavy-Precipitation Station Explorer

Interactive Leaflet + Chart.js web map visualising per-station heavy-precipitation detection across **517 European GNSS test stations** (ETH Zurich Space Geodesy Semester Project 1).

**Live Map:** [devam29.github.io/gnss_map_visualization](https://devam29.github.io/gnss_map_visualization/)  
**Model Code:** [devam29/gnss-precipitation-detection](https://github.com/devam29/gnss-precipitation-detection)  
**Project Page:** [devam29.github.io/projects/gnss-precipitation.html](https://devam29.github.io/projects/gnss-precipitation.html)

## Features

- **517 European GNSS Stations:** Filterable by F1 score, True Detection Rate (TFR), False Alarm Rate (FFR), Missed Event Rate (MFR), Failure Rate Index (FRI), or sample count.
- **Per-Station Time Series Inspector:** Click any station (or search by station ID, e.g. `0BOR`, `0KOP`, `0ABI`) to compare **ERA5 rolling precipitation** against **Ground Truth**, **LSTM**, **1D U-Net**, and **XGBoost** predictions, plus per-model F1 / Precision / Recall metrics.
- **Basemap Switcher:** Esri Dark Gray Canvas, Esri Light Gray Canvas, OpenStreetMap, and Esri World Imagery (no API key required).

## Structure

```text
.
├── index.html          # Single-page Leaflet + Chart.js explorer
├── full_df_scores.csv  # Per-station evaluation metrics and coordinates
├── precip/             # Per-station ERA5 rolling precipitation CSVs
└── station_plots/      # Per-station model prediction CSVs (LSTM, U-Net, XGBoost)
```
