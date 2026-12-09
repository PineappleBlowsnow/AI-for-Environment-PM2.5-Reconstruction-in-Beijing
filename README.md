# PM2.5 reconstruction in Beijing

Reconstructing hourly PM2.5 concentrations where direct measurements are missing, using co-pollutants, meteorology and station location. Inspired by *Reconstructing 6-hourly PM2.5 datasets from 1960 to 2020 in China* (2022), whose raw visibility data require formal authorization; this project uses an openly available substitute instead.

MVA course project: AI and Environment.

## Data

[Beijing Multi-Site Air-Quality Data](https://www.kaggle.com/datasets/aravindpcoder/beijing-multi-site-air-quality-data): hourly observations from 12 monitoring stations, March 2013 – February 2017 (420,768 rows). Pollutants come from the Beijing Municipal Environmental Monitoring Center; meteorology is matched to the nearest China Meteorological Administration station. Station longitude, latitude and elevation were added by hand.

## Pipeline

- Rows without PM2.5 are dropped; PM10 is removed to avoid target leakage (correlation 0.88 with PM2.5).
- Gaseous pollutants (CO, O3, NO2, SO2) are imputed with the station-level median; meteorological variables are linearly interpolated within each station; wind direction is forward-filled.
- Relative humidity is derived from temperature and dew point (Magnus–Tetens approximation).
- Wind direction, hour and month are encoded cyclically (sin/cos).
- Heavy-tailed pollutant variables and the target are transformed with log(1 + x). Extreme values were checked and kept, since they correspond to real haze episodes rather than sensor errors.

## Results

| Model | Evaluation | MAE | RMSE | R² |
|---|---|---|---|---|
| Linear regression (baseline) | 80/20 temporal split | 27.90 | 47.20 | 0.69 |
| LightGBM | 80/20 temporal split | 22.31 | 39.68 | 0.77 |
| LightGBM, no station identity | Leave-one-station-out, mean over 12 stations | 20.75 | 34.43 | 0.81 |

MAE and RMSE are in µg/m³. In the leave-one-station-out runs, R² ranges from 0.75 (Dingling) to 0.87 (Nongzhanguan), with a standard deviation of 0.03, so the learned relationships transfer to unseen stations fairly consistently. CO is by far the most important feature (73.5% of LightGBM gain), consistent with combustion sources (traffic, residential heating) driving urban PM2.5.

**Limitation:** sharp pollution peaks are still underestimated at held-out stations. Regional transport and satellite aerosol data would be natural next inputs.

## Files

- `mini_project_YING_JIN.ipynb` — full analysis, preprocessing, models and figures
- `project_pm2_5.pdf` — written report
