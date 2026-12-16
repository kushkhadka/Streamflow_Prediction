# Predicting Spring Streamflow of the Red River at Emerson, Manitoba

Season-ahead forecast of mean March–May flow from fall and winter hydroclimatic predictors, using Principal Component Regression (PCR) compared with Multiple Linear Regression (MLR).

**Course:** CIVL 7740 Hydroclimatology for Water Resources Management, Fall 2026
**Author:** Kushal Khadka, M.Eng. Candidate, Civil Engineering, University of Manitoba
**Instructor:** Donghoon Lee, Ph.D.

---

## 1. Overview

Spring floods on the Red River are driven mainly by conditions that are already in place before the melt: how wet the basin was in the fall, and how much snow accumulated over the winter. This project asks:

> Can fall and winter conditions known by the end of February predict mean March–May flow at Emerson?

The model is calibrated on 1981–2010 and tested once on 15 unseen springs (2011–2025).

## 2. Study area and data

| Item | Detail |
|---|---|
| Gauge | Red River at Emerson, WSC station 05OC001 |
| Basin area | 103,133 km² (area draining to Emerson) |
| Target | Mean March–May discharge (m³/s), 45 springs (1981–2025) |
| Streamflow | Water Survey of Canada daily discharge |
| Climate predictors | ERA5-Land monthly means (temperature, precipitation, snow water equivalent), averaged over the 1,241 grid cells inside the basin |
| Basin boundary | Shapefile of the Emerson drainage area |

Unit conversions: temperature K to °C, snow water equivalent m to mm, precipitation scaled by days in the month. The spring of 2026 is excluded because it is incomplete.

## 3. Predictors

Eight candidates were built for each spring year:

- Precipitation and mean temperature for December, January and February (`P_Dec`, `T_Dec`, `P_Jan`, `T_Jan`, `P_Feb`, `T_Feb`)
- `SWE_Feb`: snow water equivalent at the start of February
- `API`: fall wetness index, a weighted May–October precipitation of the previous year with weights 0.5^(10 − month), so October counts most

**Screening:** Pearson correlation with spring flow on the calibration years only, threshold |r| ≥ 0.30. Five predictors passed: `SWE_Feb` (0.63), `P_Dec` (0.46), `API` (0.45), `P_Jan` (0.32) and `T_Dec` (−0.30). The largest correlation between any two selected predictors is 0.53.

## 4. Method

1. Standardise predictors using calibration statistics only.
2. Run PCA on the five predictors. Keep **three components**, which explain 84% of the predictor variance.
3. Regress spring flow on the three components, then map the coefficients back to the original predictors (PCR).
4. Fit MLR on the same five predictors for comparison.
5. Repeat PCR and MLR with a log-transformed target (back-transformed with `exp`).
6. Evaluate on 2011–2025. A benchmark that predicts the 1981–2010 mean (381.5 m³/s) every year is used as the no-skill reference.
7. Calibration leave-one-out cross-validation (LOOCV) is reported as a second check.

Metrics: NSE, RMSE, MAE, bias, correlation, and a 2×2 contingency table for above/below the calibration mean.

## 5. Results

Validation, 2011–2025 (m³/s):

| Model | NSE | RMSE | MAE | Bias |
|---|---|---|---|---|
| Benchmark (calibration mean) | −0.01 | 284.8 | 232.9 | −28.2 |
| PCR | 0.50 | 199.7 | 171.3 | −58.8 |
| MLR | 0.69 | 156.7 | 132.4 | −51.9 |
| PCR, log target | 0.39 | 222.0 | 166.7 | −22.0 |
| MLR, log target | 0.08 | 271.7 | 154.8 | +10.3 |

- RMSE is about **30% (PCR)** and **45% (MLR)** below the benchmark.
- PCR correctly classifies **13 of 15** years as above or below the calibration mean. The two misses are 2013 and 2023.
- In calibration LOOCV the ranking reverses slightly (NSE 0.37 PCR, 0.32 MLR), so the PCR-versus-MLR ranking is not firm with only 15 validation years.
- The largest errors are underpredictions in 2022 and 2023.
- Raw models predict negative flow in dry years (2021, 2024, and essentially zero in 2012). A log target avoids this (minimum 61 m³/s) but scores lower and overshoots 2020.
- Strongest signal: first component, a cold, snowy, wet winter (`SWE_Feb`, `P_Dec`, low `T_Dec`), with r = 0.65 against spring flow. In MLR, `SWE_Feb` and `API` carry the largest coefficients.

## 6. Limitations

- Only 30 calibration years, so coefficients are uncertain and were not tested for significance.
- Predictors end in February, so spring snowfall and rainfall are not seen. This is a likely, but untested, reason for missing 2022 and 2023.
- ERA5-Land is reanalysis output, not direct observation.
- A linear model on raw flow can go negative.
- The number of components was set by a variance criterion (84%), not tuned.

## 7. Repository contents

| File | Description |
|---|---|
| `final_prj3.ipynb` | Full analysis notebook (Google Colab) |
| `Red_River_spring_streamflow_prediction.pptx` | Term presentation slides with speaker notes |
| `annual_table_1981_2025.csv` | Predictor and target table written by the notebook |
| `fig_loadings.png`, `fig_coefficients.png`, `fig_validation_scatter.png`, `fig_validation_timeseries.png` | Figures written by the notebook |

Input data (not included): WSC daily discharge CSV for 05OC001, ERA5-Land monthly NetCDF, and the Emerson basin shapefile.

## 8. How to run

1. Open the notebook in Google Colab and mount Google Drive.
2. Set `base` to the folder containing the input files, and check the file names for the flow CSV (`flow_file`) and the NetCDF (`nc_file`).
3. Run all cells in order. The notebook builds the annual table, fits the models, prints the metrics and saves the figures.

Python libraries used: `numpy`, `pandas`, `xarray`, `geopandas`, `shapely`, `matplotlib`, `seaborn`, `scikit-learn`.

## 9. Key references

- Rasmussen, P. F. (2016). Assessing the impact of climate change on the frequency of floods in the Red River basin. *Canadian Water Resources Journal*, 41(1–2), 331–342.
- Rosenberg, E. A., Wood, A. W., and Steinemann, A. C. (2011). Statistical applications of physically based hydrologic models to seasonal streamflow forecasts. *Water Resources Research*, 47, W00H14.
- Dibike, Y. B., Shrestha, R. R., Johnson, C., Bonsal, B., and Coulibaly, P. (2021). Assessing climatic drivers of spring mean and annual maximum flows in western Canadian river basins. *Water*, 13, 1617.

The basin map in the slides is adapted from Rasmussen (2016), Figure 1.
