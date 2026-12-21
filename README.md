# Climate-Based Prediction of Spring Streamflow in the Red River at Emerson, Manitoba

**Kushal Khadka**, Department of Civil Engineering, University of Manitoba
CIVL 7740 – T05 | Instructor: Dr. Donghoon Lee | December 2026

## Introduction
Spring flooding is a recurring hazard in the Red River basin, so advance estimates
of spring flow support flood preparedness and water management. This project
predicts March–May mean streamflow at Emerson (WSC station 05OC001) using only
information available by the end of February.

## Methodology
- Predictor screening: |r| ≥ 0.30 on the 1981–2010 calibration period
- Models: Multiple Linear Regression (MLR) and Principal Component Regression (PCR)
- Treatments: raw, log-target and all-log (six models in total)
- PCR components: fewest explaining more than 80% of predictor variance
- Evaluation: leave-one-out cross-validation (LOOCV, 1981–2010) and independent
  validation (2011–2025), using NSE, RMSE, MAE and bias
- Tools: Python (scikit-learn), Google Colab, ArcGIS 10.8

## Data
| Data | Source | Period |
|---|---|---|
| Daily streamflow | WSC HYDAT | 1981–2025 |
| Precipitation, 2 m temperature, SWE | ERA5-Land monthly | 1980–2025 |
| Basin boundary (103,133 km²) | WSC basin polygons | Static |

**Preprocessing:** basin-averaged over 1,241 grid points, units converted, and an
antecedent precipitation index (API) built from May–October precipitation.

**Limitations:** ERA5-Land is model-based, and basin averaging hides spatial variability.

## Results
| Model | LOOCV NSE | Val. NSE | Val. RMSE | Val. MAE | Val. Bias |
|---|---|---|---|---|---|
| Raw PCR | 0.371 | 0.504 | 199.72 | 171.33 | -58.83 |
| Raw MLR | 0.315 | 0.695 | 156.66 | 132.37 | -51.90 |
| Log-target PCR | 0.327 | 0.325 | 232.87 | 173.82 | -3.15 |
| Log-target MLR | 0.388 | 0.441 | 211.97 | 145.07 | -40.54 |
| All-log PCR | 0.579 | 0.655 | 166.49 | 129.29 | -24.54 |
| All-log MLR | 0.587 | 0.675 | 161.52 | 128.42 | -33.03 |

RMSE, MAE and bias are in m³/s.

![All-log model validation](figures/all%20log.png)

![Observed vs. predicted spring flow](figures/scatter%20plot.png)

## Discussion
- All-log models gave the most consistent skill across both periods.
- PCR showed no consistent advantage over MLR.
- Raw models produced negative flows in some dry years.
- High flows in 2022 were underpredicted by all models.

**With more time:** add March–May precipitation scenarios, test soil moisture and
sub-basin predictors, screen predictors within each LOOCV fold, and apply
back-transformation bias correction.

## References
- Araya et al. (2023). *HESS*, 27, 4385–4408. https://doi.org/10.5194/hess-27-4385-2023
- Dibike et al. (2021). *Water*, 13, 1617. https://doi.org/10.3390/w13121617
- Koster et al. (2010). *Nature Geoscience*, 3, 613–616. https://doi.org/10.1038/ngeo944
- Manitoba Transportation and Infrastructure (2026). *March flood outlook*. https://www.manitoba.ca/floodinfo/pdf/2026/march_2026_flood_outlook_report.pdf
- Pedregosa et al. (2011). Scikit-learn. *JMLR*, 12, 2825–2830.
- Rasmussen (2016). *Canadian Water Resources Journal*, 41, 331–342. https://doi.org/10.1080/07011784.2015.1025101
- Redoloza et al. (2025). USGS SIR 2025–5002. https://doi.org/10.3133/sir20255002
- Rosenberg et al. (2011). *Water Resources Research*, 47, W00H14. https://doi.org/10.1029/2010WR010101
- ERA5-Land monthly data: https://doi.org/10.24381/cds.68d2bb30
- WSC HYDAT: https://wateroffice.ec.gc.ca/
- WSC basin polygons: https://open.canada.ca/data/en/dataset/0c121878-ac23-46f5-95df-eb9960753375
