# Guwahati Airport RWY02 Weather Forecasting

This repository contains research workflows for forecasting VERVIS obscuration and cloud-base layers from Guwahati Airport runway RWY02 weather observations.

> **Status: research prototypes.** The models have not been validated on live operational data. Do not use them as the sole basis for aviation safety or operational decisions.

## Cloud-base prediction workflow

The CloudBase pipeline forecasts the presence and height of **BASE1, BASE2, and BASE3** 30 minutes ahead (120 observations at a nominal 15-second cadence). It uses a dual-head LSTM to predict layer presence and height. For operational output, layers predicted as absent default to **25,000 ft**, and predicted heights are constrained to non-decreasing order from BASE1 to BASE3. BASE4 is not a model output.

Run the CloudBase notebooks in order from the repository root:

| Notebook | Purpose | Main output |
|---|---|---|
| [00 - CloudBase HIS to CSV](notebooks/00_CloudBase_HIS_to_CSV.ipynb) | Extract the CLOUD, PTU, PW, and WIND records needed by this workflow. | `data/raw_csv_cloudbase/*.csv` |
| [01 - CloudBase Ingestion and QC](notebooks/01_CloudBase_Ingestion_and_QC.ipynb) | Quality-check cloud observations and align the selected sensors. | `data/interim_cloudbase/01_cloudbase_merged.parquet` and metadata |
| [02 - CloudBase Feature Engineering](notebooks/02_CloudBase_Feature_Engineering.ipynb) | Create features and 30-minute targets, split chronologically, and fit preprocessing on training data. | `data/processed_cloudbase/02_{train,val,test}.parquet` and `artifacts/scalers_cloudbase/` |
| [03 - CloudBase LSTM Training](notebooks/03_CloudBase_LSTM_Training.ipynb) | Train the three-layer dual-head model. | `artifacts/models_cloudbase/best_cloudbase_lstm.pt` and training history |
| [04 - CloudBase Evaluation and Inference](notebooks/04_CloudBase_Evaluation_and_Inference.ipynb) | Select per-layer thresholds on validation data, evaluate against persistence, and define inference. | [Metrics](artifacts/reports/cloudbase_test_metrics.json), predictions, plots, and operational thresholds |

The inference helper, `predict_cloud_bases_next_30_minutes`, expects a preprocessed 120-row feature window in the feature order used during training. This pipeline is a research prototype; evaluate it on prospective data and validate the full input pipeline before any operational use.

### CloudBase inputs and tracked files

Provide authorized `.his` source files locally under `data/raw_his/<year>/<month>/`. The CloudBase ingestion notebook uses CLOUD, PTU, PW, and WIND records; it does not use VIS records. Raw source files and generated CSV/Parquet datasets under `data/` are not included in this branch.

The `.gitignore` rules exclude data and generated artifact files by default and allow `.gitkeep` placeholders to preserve directory structure. This branch includes selected CloudBase model, scaler, and evaluation files under `artifacts/models_cloudbase/`, `artifacts/scalers_cloudbase/`, and `artifacts/reports/`. Re-running the notebooks may regenerate local data and outputs.

### CloudBase data and training statistics

The merged CloudBase timeline contains **3,084,231 rows**, covering **2024-08-11 18:55:15 through 2026-01-31 10:08:45**. Notebook 02 assigns chronological splits by target time:

| Split | Rows | Share |
|---|---:|---:|
| Train | 2,156,159 | 69.91% |
| Validation | 464,306 | 15.05% |
| Test | 463,646 | 15.03% |

The training run selected the checkpoint at **epoch 1**; its [saved history](artifacts/models_cloudbase/cloudbase_lstm_training_history.csv) records validation macro PR-AUC **0.6881** (BASE1 **0.9322**, BASE2 **0.7661**, BASE3 **0.3659**). Training loss fell from **0.4142** at epoch 1 to **0.1574** at epoch 11, while validation loss rose from **0.0841** to **0.2294**. This divergence indicates worsening validation performance during training; the selected checkpoint and reported test results should be treated as research results, not operational validation.

### CloudBase held-out test results

The [saved test report](artifacts/reports/cloudbase_test_metrics.json) evaluates **452,772 overlapping forecast windows**. Active target counts were **98,275 (21.71%)** for BASE1, **13,329 (2.94%)** for BASE2, and **1,116 (0.25%)** for BASE3. The operational thresholds (**0.73, 0.89, 0.80**) were selected separately for BASE1–BASE3 by maximizing F1 on validation data; see the [threshold report](artifacts/reports/cloudbase_operational_thresholds.json).

Validation metrics at the selected thresholds:

| Layer | Threshold | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| BASE1 | 0.73 | 0.9178 | 0.8085 | 0.8597 |
| BASE2 | 0.89 | 0.7925 | 0.7316 | 0.7608 |
| BASE3 | 0.80 | 0.3532 | 0.8393 | 0.4972 |

Classification results at those thresholds, compared with persistence:

| Layer | Threshold | Model PR-AUC / ROC-AUC | Model precision / recall / F1 | Persistence PR-AUC / ROC-AUC | Persistence precision / recall / F1 |
|---|---:|---:|---:|---:|---:|
| BASE1 | 0.73 | 0.8725 / 0.9088 | 0.9498 / 0.6682 / 0.7845 | 0.7072 / 0.8825 | 0.8182 / 0.8153 / 0.8167 |
| BASE2 | 0.89 | 0.3463 / 0.9466 | 0.4157 / 0.0259 / 0.0487 | 0.1892 / 0.6980 | 0.4157 / 0.4135 / 0.4146 |
| BASE3 | 0.80 | 0.0532 / 0.9693 | 0.1880 / 0.0224 / 0.0400 | 0.0207 / 0.5670 | 0.1362 / 0.1362 / 0.1362 |

Active-cloud height errors (only windows where that target layer is present):

| Layer | Active windows | Model MAE / RMSE (ft) | Persistence MAE / RMSE (ft) |
|---|---:|---:|---:|
| BASE1 | 98,275 | 996.9 / 1,290.5 | 4,333.9 / 9,909.7 |
| BASE2 | 13,329 | 1,833.7 / 2,048.8 | 13,881.9 / 18,086.5 |
| BASE3 | 1,116 | 2,601.7 / 2,811.4 | 20,786.3 / 22,349.0 |

Operational height errors include both active-height predictions and the **25,000 ft** clear-sky default:

| Layer | Model MAE / RMSE (ft) | Persistence MAE / RMSE (ft) |
|---|---:|---:|
| BASE1 | 1,974.0 / 6,533.1 | 1,844.8 / 6,499.3 |
| BASE2 | 701.7 / 4,061.7 | 812.3 / 4,379.3 |
| BASE3 | 63.2 / 1,226.3 | 102.5 / 1,570.0 |

The model has higher test PR-AUC than persistence for all three layers, but the selected thresholds yield very low BASE2 and BASE3 recall and F1. Persistence has higher classification F1 for all layers; the model has lower active-height MAE and RMSE for all layers. For operational height errors, the model is slightly worse than persistence on BASE1 and better on BASE2 and BASE3. These are overlapping-window metrics, not counts of independent cloud events or prediction guarantees.

## VERVIS workflow overview

The workflow combines five Vaisala/AviMet sensor export families:

- **CLOUD** — cloud and VERVIS observations
- **PW** — present weather and precipitation
- **PTU** — pressure, temperature, humidity, and dew point
- **VIS** — visibility and runway visual range
- **WIND** — wind speed, direction, and gusts

The consolidated observations are sampled on the cloud timeline. The current source coverage is **2024-08-11 18:55:15 through 2026-01-31 10:08:45**, with a nominal **15-second** observation interval. The target is **120 samples (30 minutes) ahead**. The LSTM uses a 120-row preprocessed feature window to produce:

1. A probability that the future VERVIS target is active.
2. A normalized VERVIS height estimate, reported in feet.

The model has a two-layer, 128-hidden-unit LSTM with 0.2 dropout, LayerNorm, and separate classification and height-regression heads. It has **236,034 trainable parameters**. Training uses a dual-head loss, AdamW (learning rate `0.001`, weight decay `0.0001`), gradient clipping, and early stopping based on validation PR-AUC.

## Current data and preprocessing

Notebook 00 found **538 daily files per sensor family**. It streams the selected RWY02 `.his` exports into these consolidated CSVs:

| CSV | Rows written |
|---|---:|
| `cloud_rwy02.csv` | 6,176,712 |
| `pw_rwy02.csv` | 3,088,356 |
| `ptu_rwy02.csv` | 772,099 |
| `vis_rwy02.csv` | 3,088,356 |
| `wind_rwy02.csv` | 3,088,356 |

Notebook 01 removes invalid and duplicate timestamps, applies ceilometer quality checks, and aligns the other sensors to the cloud timeline using nearest timestamps within 15 seconds. It retains VERVIS missing values as missing rather than forward-filling them. The resulting merged dataset contains **3,084,231 rows**. The cloud quality audit reported **2,247,385 healthy** and **836,846 unhealthy** rows.

The VERVIS source column is `VERVIS (FT)`. The current pipeline uses **1,922 ft** as its normalization scale because that is the maximum observed value in this dataset. **This is not a confirmed equipment reporting limit or sensor cap.** Confirm the unit and operational range against sensor documentation before interpreting or deploying height predictions.

Notebook 02 creates weather, visibility, wind, cloud, cyclic time, and trend features. It fits median imputation and a `RobustScaler` on training data only, then applies those fitted transforms to validation and test data. Splits are chronological and assigned by future target time:

| Split | Rows | Active targets |
|---|---:|---:|
| Train | 2,156,159 | 20,409 |
| Validation | 464,306 | 73 |
| Test | 463,646 | 6,167 |

The target prevalence over the complete target dataset is **0.86407%**. The test report evaluates **452,772 valid windows**, of which **6,167 (1.3621%)** are active. Validation has far fewer active targets than test, which makes the validation-selected operating threshold uncertain.

The evaluation window checks retain **461,978 validation windows** from the 464,306 validation rows and **452,772 test windows** from the 463,646 test rows.

## VERVIS workflow: notebooks 00–04

Run the notebooks in order from the repository root, using the `weather_pipe` Jupyter kernel:

| Notebook | Purpose | Main output |
|---|---|---|
| [00 - HIS to CSV Consolidation](notebooks/00_HIS_to_CSV_Consolidation.ipynb) | Discover and stream daily RWY02 `.his` files into sensor CSVs. | `data/raw_csv/*.csv` |
| [01 - Data Ingestion and QC](notebooks/01_Data_Ingestion_and_QC.ipynb) | Clean timestamps, quality-check cloud observations, align sensors, audit VERVIS, and merge records. | `data/interim/01_merged_guwahati_rwy02.parquet` and metadata |
| [02 - Feature Engineering and Split](notebooks/02_Feature_Engineering_and_Split.ipynb) | Create causal features and +30-minute targets, split chronologically, fit preprocessing on train only. | `data/processed/02_{train,val,test}.parquet`, split metadata, scalers |
| [03 - LSTM Training and Tuning](notebooks/03_LSTM_Training_and_Tuning.ipynb) | Train the dual-head LSTM and save the best validation-PR-AUC checkpoint. | `artifacts/checkpoints/best_vervis_lstm.pt`, training history |
| [04 - Evaluation and Inference](notebooks/04_Evaluation_and_Inference.ipynb) | Select a provisional threshold on validation, evaluate the held-out test once, compare persistence, plot results, and define an inference helper. | Test metrics, predictions, plots, inference helper |

The notebooks use Python packages including PyTorch, pandas, NumPy, PyArrow, scikit-learn, SciPy, joblib, Matplotlib, Seaborn, tqdm, and ipykernel. The repository does not pin dependency versions in a requirements or environment file. The project guidance recommends **16 GB RAM or more**; CUDA is used when available, with CPU execution otherwise.

### Input files and generated artifacts

For the VERVIS workflow, place source files in `data/raw_his/<year>/<month>/` using the expected prefixes:

```text
CLOUD_RWY02_<day>.his
PW_RWY02_<day>.his
PTU_RWY02_<day>.his
VIS_RWY02_<day>.his
WIND_RWY02_KT_<day>.his
```

Raw source files and generated datasets are not included in the repository. The `.gitignore` rules exclude data and generated artifact files by default while allowing `.gitkeep` directory placeholders. The CloudBase branch separately includes the selected CloudBase artifacts listed above. You must provide the VERVIS source files and run its notebooks to generate its processed data, scalers, checkpoint, and reports locally.

The source coverage is not completely continuous: the available records begin in August 2024, have missing dates before the observed start and on 2024-12-11, cover 2025 daily, and end partway through 2026-01-31. The actual dates and split boundaries are regenerated from the files when Notebook 02 runs.

## Recorded training results

The saved checkpoint was selected at **epoch 1**, with validation PR-AUC **0.64136**. Training loss continued to fall, while validation PR-AUC remained well below its first-epoch value:

| Epoch | Training loss | Validation PR-AUC |
|---:|---:|---:|
| 1 | 0.4441 | 0.6414 |
| 2 | 0.3376 | 0.1159 |
| 3 | 0.2685 | 0.1527 |
| 4 | 0.2143 | 0.2016 |
| 5 | 0.1448 | 0.1172 |
| 6 | 0.1195 | 0.0441 |
| 7 | 0.0986 | 0.0487 |
| 8 | 0.0694 | 0.0267 |
| 9 | 0.0572 | 0.0176 |
| 10 | 0.0545 | 0.0199 |
| 11 | 0.0370 | 0.0169 |

This pattern is evidence of substantial overfitting or unstable validation generalization after the first epoch. The checkpoint uses the best validation epoch, but the result should still be treated cautiously, especially because validation contains only 73 active targets.

## Held-out winter test results

The reported test target period is **2025-11-11 19:09:30 through 2026-01-31 10:08:45**. The model classification threshold (**0.63**) was selected by maximizing F1 on validation data, not by tuning against test results. Persistence carries the current observed active state forward.

At the selected threshold, validation precision was **68.52%**, recall **50.68%**, and F1 **0.5827** (37 true positives, 17 false positives, and 36 false negatives). These values are based on only 73 active validation windows.

### Obscuration classification

| Metric | LSTM | Persistence |
|---|---:|---:|
| Threshold | 0.63 | 0.50 |
| Average precision (PR-AUC) | 0.6591 | 0.6129 |
| ROC-AUC | 0.9586 | 0.8887 |
| Precision | 63.80% | 78.15% |
| Recall | 81.45% | 78.04% |
| F1 | 0.7155 | 0.7810 |
| True positives | 5,023 | 4,813 |
| False positives | 2,850 | 1,346 |
| False negatives | 1,144 | 1,354 |

The LSTM has better ranking scores and recall, but persistence has better precision and F1. At the selected threshold, the LSTM generates substantially more false-positive windows.

### VERVIS height on active target windows

Metrics below are computed on the **6,167 active target windows**, not as end-to-end performance over all windows.

| Metric | LSTM | Persistence |
|---|---:|---:|
| MAE | 105.4 ft (32.1 m) | 69.5 ft (21.2 m) |
| RMSE | 229.7 ft (70.0 m) | 242.4 ft (73.9 m) |

The LSTM has a slightly lower RMSE but a higher MAE than persistence. These averages are not per-forecast guarantees or prediction intervals. Accuracy is omitted because the target is rare: predicting every window as inactive would be about **98.64% accurate** on the test set.

## Interpretation and limitations

- **Not operationally validated:** these are offline historical results from one airport runway, not a prospective live-data trial.
- **Overfitting signal:** validation PR-AUC falls substantially after epoch 1 as training loss declines.
- **Validation/test prevalence shift:** validation has 73 active targets (**0.0158%** of valid validation windows); test has 6,167 active targets (**1.3621%** of valid test windows). The **0.63** threshold is provisional.
- **Correlated windows:** predictions are made every 15 seconds with overlapping 120-row input windows. Window counts are not counts of independent weather events; event-level evaluation is still needed.
- **Mixed baseline comparison:** the LSTM improves test ranking and recall, but persistence performs better on F1, precision, and height MAE.
- **Input pipeline required:** the inference helper in Notebook 04 expects exactly 120 rows of already feature-engineered, median-imputed, RobustScaler-transformed data in the saved `feature_cols` order. It does not parse raw sensor records or implement a live ingestion service.
- **Scale confirmation required:** `1,922 ft` is the maximum observed in this dataset, not a verified instrument range.
- **Data rights:** the MIT license covers the project software. It does not establish rights to third-party sensor records; obtain and follow the data provider's applicable terms.

Before any operational use, evaluate on later prospective data, report event-level metrics, assess calibration and false-alarm costs, verify the sensor scale, and validate the complete live preprocessing pipeline.

## Local report files

Notebook 03 and Notebook 04 write these local outputs:

```text
artifacts/
├── checkpoints/
│   └── best_vervis_lstm.pt
├── scalers/
│   ├── feature_cols.json
│   ├── median_imputer.joblib
│   └── robust_scaler.joblib
└── reports/
    ├── vervis_lstm_training_history.csv
    ├── vervis_operational_threshold.json
    ├── vervis_winter_test_metrics.json
    ├── vervis_winter_test_predictions.csv
    ├── vervis_winter_test_episode.png
    └── vervis_actual_vs_predicted_test.png
```

## License

Project software is licensed under the [MIT License](LICENSE). Data files, third-party sensor records, and generated datasets are subject to their own applicable terms.
