# Instructions for Reproducing the Lucknow VERVIS Repository for Another Airport

This document is a reconstruction template for creating a second airport project that preserves the complete structure and logic of this repository. It is intentionally not a summary that may be redesigned; copy the notebooks, keep the six-stage execution order, preserve the data contracts, and change only the airport-specific configuration described below.

## 1. Required destination structure

Create a separate workspace. Do not overwrite this Lucknow repository.

```text
<another-airport-project>/
├── .gitignore
├── LICENSE
├── README.md
├── VERVIS_BTRS_updated.md
├── file_full_form.md
├── instructions.md
├── assets/
│   └── dual-axis-lstm-architecture.png
├── data/
│   ├── .gitkeep
│   ├── raw_his/
│   │   ├── .gitkeep
│   │   ├── <YYYY>/
│   │   │   ├── <Month>/
│   │   │   │   ├── <CLOUD files>.his
│   │   │   │   ├── <PW files>.his
│   │   │   │   ├── <PTU files>.his
│   │   │   │   ├── <VIS files>.his
│   │   │   │   └── <WIND files>.his
│   │   │   └── .gitkeep
│   │   └── <YYYY>/.gitkeep
│   ├── raw_csv/
│   │   ├── .gitkeep
│   │   ├── cloud_<runway-name>.csv
│   │   ├── pw_<runway-name>.csv
│   │   ├── ptu_<runway-name>.csv
│   │   ├── vis_<runway-name>.csv
│   │   └── wind_<runway-name>.csv
│   ├── interim/
│   │   ├── .gitkeep
│   │   ├── 01_merged_<airport>_<runway>.parquet
│   │   └── 01_merged_<airport>_<runway>_metadata.json
│   └── processed/
│       ├── .gitkeep
│       ├── 02_train.parquet
│       ├── 02_val.parquet
│       ├── 02_test.parquet
│       └── 02_split_metadata.json
├── notebooks/
│   ├── 00_HIS_to_CSV_Consolidation.ipynb
│   ├── 01_Data_Ingestion_and_QC.ipynb
│   ├── 02_Feature_Engineering_and_Split.ipynb
│   ├── 03_LSTM_Training_and_Tuning.ipynb
│   ├── 04_Evaluation_and_Inference.ipynb
│   └── 05_Overfitting_Improvement_Experiments.ipynb
└── artifacts/
    ├── .gitkeep
    ├── checkpoints/
    │   ├── .gitkeep
    │   └── best_vervis_lstm.pt
    ├── scalers/
    │   ├── .gitkeep
    │   ├── median_imputer.joblib
    │   ├── robust_scaler.joblib
    │   └── feature_cols.json
    ├── reports/
    │   ├── .gitkeep
    │   ├── vervis_lstm_training_history.csv
    │   ├── vervis_operational_threshold.json
    │   ├── vervis_winter_test_metrics.json
    │   ├── vervis_winter_test_predictions.csv
    │   ├── vervis_actual_vs_predicted_test.png
    │   └── vervis_winter_test_episode.png
    └── overfitting_experiments/
        ├── .gitkeep
        ├── exp1_dropout_04_best.pt
        ├── exp1_dropout_04_history.csv
        ├── exp2_weight_decay_001_best.pt
        ├── exp2_weight_decay_001_history.csv
        ├── exp3_hidden_64_best.pt
        ├── exp3_hidden_64_history.csv
        ├── exp4_hidden64_dropout04_best.pt
        ├── exp4_hidden64_dropout04_history.csv
        └── experiment_comparison.csv
```

The data and artifact directories are local/generated data. Commit `.gitkeep` files and directory structure, but not `data/**` or `artifacts/**` contents. Copy the repository `.gitignore` exactly.

## 2. Hardware and environment

Use the same `weather_pipe` environment and project conventions:

```text
16 GB RAM or more
Jupyter kernel: Python (weather_pipe)
PyTorch with CUDA where available
Pandas, NumPy, PyArrow, scikit-learn, SciPy, joblib
Matplotlib, Seaborn, tqdm, ipykernel
```

Mandatory memory rules:

1. Stream one `.his` file at a time. Never collect all `.his` files into a list of DataFrames.
2. Never create a pre-materialized 3D training array.
3. Convert float columns to `float32` and integer columns to `int32` where appropriate.
4. Use `gc.collect()` after merges and large transformations.
5. Set `num_workers=0` for PyTorch `DataLoader` instances on Windows.
6. Use mixed FP16 autocast with CUDA.
7. Keep the existing lazy, 2D-tensor dataset design.
8. Run the notebook sequence once, in numerical order.

## 3. Guwahati configuration and observed source coverage

The current data is for Guwahati Airport Runway 02. Do not copy Lucknow's paths, dates, split sizes, or sensor cap into this project.

| Item | Current Guwahati value |
|---|---|
| Project name | Guwahati Airport |
| ICAO code | Confirm from airport documentation before publishing project metadata |
| Runway and raw filename identifier | `RWY02` |
| Raw CSV names | `cloud_rwy02.csv`, `pw_rwy02.csv`, `ptu_rwy02.csv`, `vis_rwy02.csv`, `wind_rwy02.csv` |
| Interim name | `01_merged_guwahati_rwy02.parquet` |
| Raw cloud timeline start | `2024-08-11 18:55:15` |
| Raw cloud timeline end | `2026-01-31 10:08:45` |
| Raw file coverage | 538 daily files per sensor; all five sensor families are present |
| Coverage gaps | 2024 Jan–Jul absent; Aug 1–10 absent; Dec 11 absent for all five sensors; 2025 daily coverage is complete; Jan 2026 ends partway through Jan 31 |
| VERVIS unit | The source column is named `VERVIS (FT)`; confirm the unit in sensor documentation before saving |
| VERVIS sensor cap | Not yet confirmed; do not reuse Lucknow's `6500 ft` value |
| Sampling interval | 15 seconds in the inspected cloud records |
| Forecast horizon | 120 observations / 30 minutes |
| Split policy | Chronological 70% / 15% / 15% of the observed source-time span; assign rows by `TARGET_TIME` |
| Expected current-data split cutoffs | Train ends at `2025-08-23 03:10:42`; validation ends at `2025-11-11 18:39:43.500` (both exclusive; recomputed from actual timestamps by Notebook 02) |

The previous Lucknow notebook output starts on `2024-06-17`; Guwahati starts on `2024-08-11`, so June and July plus the first ten days of August are unavailable here. The exact split cutoffs above are reference values for the current files and will change if source coverage changes.

Do not infer the VERVIS unit or sensor cap from code output alone. Confirm both in sensor documentation and confirm the Guwahati raw-value audit before running the final save cell in Notebook 01.

## 4. Raw `.his` layout

Place daily Vaisala/AviMet exports below `data/raw_his/` in year/month directories. Supported filenames must identify sensor and runway. The current Guwahati naming conventions are:

```text
CLOUD_RWY02_<day>.his
PW_RWY02_<day>.his
PTU_RWY02_<day>.his
VIS_RWY02_<day>.his
WIND_RWY02_KT_<day>.his
```

For another airport, replace `RWY02` with the actual runway and update `SENSOR_FILE_PREFIXES` in Notebook 00. Keep all unrelated exports, such as RWY09 data, reports, events, status logs, or MID sensors, outside the consolidation selection unless the model explicitly requires them.

The notebook must find the header dynamically rather than hardcoding `skiprows`:

- Scan the first 30 lines.
- Require a line containing both `CREATEDATE` and `SITE`.
- If the line contains a tab, use tab.
- Otherwise try semicolon.
- Otherwise use comma.
- Strip whitespace from resulting column names.

## 5. Exact raw column selection

Preserve the selected data dictionary below. Missing columns in a daily file must be reintroduced as `NaN` by schema reindexing, not silently treated as healthy readings.

```python
selected_raw_columns = {
    "pw": [
        "CREATEDATE", "SITE", "VISIBILITY 1A", "VISIBILITY 10A", "WXNWS",
        "WMOINS", "WMO15A", "RAIN INTENSITY (MM/H)", "RAIN SUM (MM)",
        "SNOW SUM (MM)", "BACKGROUND LUMINANCE (CD/M²)", "ST",
    ],
    "ptu": [
        "CREATEDATE", "SITE", "PAINS (HPA)", "ST", "QNH AERODROME (HPA)",
        "TREND", "TENDENCY", "TEMP (°C)", "ST.1", "ST.2", "RH (%)", "DEWPOINT (°C)",
    ],
    "vis": [
        "CREATEDATE", "SITE", "RVR_1A", "ST", "RVR_10A", "MOR_1A",
        "MOR_10A", "VIS1A", "VIS10A", "BLINS",
    ],
    "wind": [
        "CREATEDATE", "SITE", "WS2A (KT)", "ST", "WS10A (KT)",
        "WD2A", "WD10A", "GUST_SPEED (KT)",
    ],
    "cloud": [
        "CREATEDATE", "SITE", "VERVIS (FT)", "ST", "DETSTAT",
        "CLOUDBASE (FT)", "BASE1 (FT)", "BASE2 (FT)", "BASE3 (FT)",
        "BASE4 (FT)", "OCTA1", "OCTA2", "OCTA3", "OCTA4", "TYPE1",
        "TYPE2", "TYPE3", "TYPE4", "STATUS", "CLOUD DATA A", "CLOUD DATA B",
    ],
}
```

Notebook 00 normalizes the observed Guwahati aliases `TEMP (Â°C)`, `DEWPOINT (Â°C)`, and `BACKGROUND LUMINANCE (CD/MÂ²)` before schema selection. Preserve both cloud payload columns and all three PTU status columns. Do not silently remove a column needed by the sensor merge or feature definitions.

## 6. Missing-value and quality-control strategies

Implement these strategies in the same precedence.

### 6.1 Timestamp cleaning

- Parse `CREATEDATE` with `errors="coerce"`.
- Drop invalid timestamps.
- Sort ascending.
- Keep the last row for duplicated timestamps.
- Downcast floats to `float32` and integers to `int32` where safe.

### 6.2 Ceilometer QC

Define a row as healthy only when all are true:

- `DETSTAT` is in `{0,1,2,3,4}`.
- `ST_cloud` is not an error flag.
- `STATUS` is not an error flag.
- Neither `CLOUD DATA A` nor `CLOUD DATA B` contains a `///` slash dropout when `DETSTAT` is missing.

On unhealthy rows:

- Set cloud-feature columns to `NaN`.
- Forward-fill the permitted cloud feature columns only.
- Use at most 4 observations.
- Do not bridge a timestamp gap greater than 15 seconds.
- Never forward-fill `VERVIS (FT)`.

The saved count fields in Notebook 01 must remain:

- Cloud rows.
- Healthy cloud rows.
- Unhealthy rows.
- Missing unhealthy feature values before short-gap fill.
- Missing unhealthy feature values after short-gap fill.

### 6.3 Sensor merge

Merge PW, PTU, VIS, and WIND to the cloud timeline using:

```python
pd.merge_asof(
    on="CREATEDATE",
    direction="nearest",
    tolerance=pd.Timedelta("15s"),
)
```

Rename status columns before merge:

- `ST` to `ST_<sensor>`.
- PTU `ST.1` to `ST_ptu_1` and `ST.2` to `ST_ptu_2`.

Record matched/unmatched counts for each sensor.

### 6.4 Explicit feature sentinels

For valid `DETSTAT` rows:

- Fill missing `CLOUDBASE (FT)` and `BASE1` through `BASE4` with **25,000 ft**.
- Fill missing `OCTA1` through `OCTA4` with **0.0**.
- Clip the sum of the four oktas to `0–8`.

These constants are missing-value representations, not sensor measurements.

### 6.5 VERVIS representation

Never encode missing VERVIS directly as zero height.

Preserve this dual representation:

- `vervis_current_active`: `1` if current VERVIS exists, else `0`.
- `vervis_current_scaled`: missing VERVIS filled temporarily with `0.0`, divided by confirmed sensor maximum.
- `target_active`: `1` if future VERVIS exists, else `0`.
- `target_vervis`: missing future VERVIS filled temporarily with `0.0`, divided by confirmed sensor maximum.

Remove rows for which the target timestamp 120 steps ahead does not exist.

### 6.6 Median imputation

After weather-specific fills and feature creation:

- Fit `sklearn.impute.SimpleImputer(strategy="median", keep_empty_features=True)` on training features only.
- Transform train, validation, and test with the training-fitted imputer.
- Fit `RobustScaler` only after training imputation.
- Apply the same scaler to validation and test.
- Save:
  - `artifacts/scalers/median_imputer.joblib`
  - `artifacts/scalers/robust_scaler.joblib`
  - `artifacts/scalers/feature_cols.json`

Do not fit the imputer or scaler across all chronological splits.

## 7. Notebook 00: HIS to CSV consolidation

Create exactly six code/markdown-related stages as in the Lucknow copy.

### Cell 0.1 — Overview markdown

Documents purpose and run sequence. States that only the designated runway sensor files are selected and that cloud blank `SITE` values are acceptable when the filename identifies the runway.

### Cell 0.2 — Setup

- Imports `pathlib`, `calendar`, `gc`, `re`, and `pandas`.
- Locates the project root whether the kernel starts at root or `notebooks/`.
- Creates `data/raw_csv/`.
- Defines the five sensor column dictionaries.
- Defines `SENSOR_FILE_PREFIXES`.
- Prints project paths.

### Cell 0.3 — Discovery and header detection

Purpose:

- Sort `.his` files by year, month, and daily suffix.
- Discover only sensor/runway filenames.
- Dynamically detect header row and delimiter.
- Confirm each sensor has files.
- Print a header preview.

No filename discovery may accidentally ingest reports, status, RWY09, MID, event, or AFTN exports.

### Cell 0.4 — Streaming consolidation

Purpose:

- Open each sensor output in write mode for the first file and append thereafter.
- Read one `.his` file at a time.
- Detect separator and header separately for each file.
- Strip column names.
- Filter runway values where the raw source supplies a `SITE` value.
- Retain blank cloud `SITE` values when the filename identifies the runway.
- Reindex to `selected_raw_columns[sensor]`.
- Append exactly one consolidated CSV per sensor.
- Print progress at 50-file intervals.
- Call `gc.collect()` per sensor.

### Cell 0.5 — Diagnostic inspection

Optionally load the cloud CSV and inspect `.info()`, `.shape`, and null totals. Remove only if the output count has already been checked; retain the same audit intent.

### Cell 0.6 — Run-sequence markdown

List the kernel, execution order, overwrite warning, and requirement to confirm five non-zero sensor counts.

## 8. Notebook 01: ingestion and quality control

Keep exactly eight cells in the same sequence: overview, setup/helpers, cloud load/QC, sensor merge, VERVIS audit, unit confirmation, save, run order.

### Cell 1.1 — Overview markdown

Describes the notebook, five CSV inputs, merged timeline, QC, and the rule that VERVIS is never forward-filled or encoded as zero.

### Cell 1.2 — Setup and helpers

- Imports required libraries.
- Locates project root.
- Defines output paths.
- Implements `downcast_numeric_columns`.
- Implements `load_clean_sensor`.
- Renames `ST` and `ST.1`.
- Configures regex-based sensor error flags.

### Cell 1.3 — Load cloud and perform QC

- Load the cloud CSV.
- Verify required `DETSTAT`, `ST_cloud`, `STATUS`, `CLOUD DATA A`, `CLOUD DATA B`, and `VERVIS` columns exist.
- Create the healthy/unhealthy masks.
- Set unhealthy cloud feature values to `NaN`.
- Apply grouped forward fill only within 15-second gaps and with a 4-row limit.
- Print before/after missing counts.
- Reassert that VERVIS remains missing on unhealthy rows.

### Cell 1.4 — Sensor merge

- Use cloud data as the master timeline.
- Merge PW, PTU, VIS, and WIND with nearest/15-second tolerance.
- Print match counts.
- Save merged columns after applying the explicit Guwahati schema aliases; do not assume the Lucknow column count.
- Free sensor DataFrames.

### Cell 1.5 — VERVIS audit

- Convert raw VERVIS to numeric `float32`.
- Drop missing VERVIS to inspect numeric values.
- Stop if no numeric values remain.
- Report minimum, median, mean, maximum, quantiles, and count.
- Inspect representative rows.

### Cell 1.6 — Unit and scale confirmation markdown

Require manual confirmation of unit and sensor maximum.

### Cell 1.7 — Save interim parquet

Set:

- `VERVIS_SOURCE_UNIT`
- `MAX_VERVIS_SCALE`

Save:

- `data/interim/01_merged_<airport>_<runway>.parquet`
- Matching metadata JSON containing unit, scale, timeline row count, source, and alignment policy.

### Cell 1.8 — Run-order markdown

Require the three QC checks: source unit, source cap, and sensor match counts.

## 9. Notebook 02: features and chronological split

Keep exactly six cells: overview, setup, load/normalize, features/targets, split/fit/export, run order.

### Cell 2.1 — Overview markdown

Describes causal features, 120-step future target, chronological split, training-only imputation, and VERVIS active flag.

### Cell 2.2 — Setup

- Load metadata.
- Validate unit and positive scale.
- Define the 120-step horizon and 15-second cadence.
- Define airport-specific train/validation/test dates.
- Create data, scaler, and interim directories.

### Cell 2.3 — Load and normalize

- Read interim parquet.
- Require `CREATEDATE`.
- Parse timestamps, drop invalid timestamps, sort ascending.
- Normalize encoded degree symbols and other known source encodings.
- Convert selected candidates to numeric `float32`.

### Cell 2.4 — Features and targets

Keep these causal features and definitions:

```text
dewpoint_spread = TEMP - DEWPOINT
spread_diff_15m = spread.diff(60)
spread_diff_30m = spread.diff(120)
temp_diff_15m = TEMP.diff(60)
rvr_diff_10m = RVR_1A.diff(40)
mor_diff_10m = MOR_1A.diff(40)
vis_ratio = VIS1A / (VIS10A + 1)
wind_sin = sin(WD2A)
wind_cos = cos(WD2A)
is_calm_wind = WS2A < 3 knots
is_wmo_fog = WMOINS 40–49
is_wmo_precip = WMOINS 50–99
has_convective = CB or TCU in TYPE1–TYPE4
sin/cos time of day
sin/cos day of year
```

Create explicit cloud-base/okta fills, current VERVIS active and scaled values, future target active and scaled values, and future target timestamp.

Shift VERVIS by 120 rows. Remove the last 120 rows that lack an observed future target.

### Cell 2.5 — Split, fit, and export

- Define diagnostic/non-feature columns.
- Select every remaining numeric column as a feature.
- Split by `TARGET_TIME`, not source timestamp:
  - Train `TARGET_TIME < validation start`
  - Validation
  - Test
- Print counts and active targets.
- Fit median imputer and robust scaler on train only.
- Transform all three splits.
- Save three Parquets.
- Save scaler/imputer/feature list.
- Save split metadata.

### Cell 2.6 — Run sequence

Require ordered execution and confirmation of three non-empty Parquet outputs and preprocessing artifacts.

## 10. Notebook 03: training and tuning

Keep exactly seven cells: overview, setup, lazy dataset, model/loss, smoke test, training loop, run order.

### Cell 3.1 — Overview markdown

States lazy 120-step windows, chronological training, PR-AUC checkpoint selection, strides, mixed precision, and warning not to interrupt final training.

### Cell 3.2 — Setup

- Locate project files.
- Require all train/validation/test files, feature list, and split metadata.
- Define 120-step windows, 3630-second maximum elapsed window, stride 4 training/stride 1 validation, batch 512, max 50 epochs, patience 10, seed 42.
- Select CUDA if available.
- Enable FP16 only for CUDA.
- Print root, device, GPU, feature count, and horizon.

### Cell 3.3 — Lazy sequence dataset

Implement `LazyVervisDataset`:

- Read the split once into a DataFrame.
- Keep only the required feature and target columns.
- Convert features and targets to CPU `float32` torch tensors.
- Convert timestamps to nanoseconds.
- Build valid end indices every stride.
- Require the source window start-to-target elapsed time to be positive and at most 3630 seconds.
- Store only the 2D feature tensor, never a 3D sequence array.
- Slice `X[start:end+1]` in `__getitem__` and clip model inputs to ±20 after robust scaling. Do not modify the stored features or persistence-baseline values.
- Return feature sequence, target-active flag, and target height.
- Report valid-window and active/inactive counts.

### Cell 3.4 — Model and loss

Use `VervisLSTM`:

- 2-layer LSTM.
- Input size equal to feature count.
- Hidden size 128.
- Dropout 0.2.
- LayerNorm on the final LSTM state.
- Linear classification head.
- Regression head: Linear 128→64, GELU, Linear 64→1, Sigmoid.
- Classification logits and normalized predicted height outputs.

Use:

- `BCEWithLogitsLoss` for classification.
- Positive weight `min(negative_count / positive_count, 50)`.
- Masked MSE for active targets only.
- Total loss = classification loss + 2.0 × masked MSE.

Initialize AdamW separately in the training cell:

- Learning rate `1e-3`.
- Weight decay `1e-4`.
- ReduceLROnPlateau, mode `max`, factor `0.5`, patience 2.

### Cell 3.5 — Smoke test

- Create train and validation `DataLoader`s.
- Batch size 512.
- `num_workers=0`.
- CUDA pin memory where available.
- Read one batch.
- Run model and loss under autocast.
- Verify output shape and finite loss.

### Cell 3.6 — Training loop

Implement training epoch and validation epoch.

Training:

- Put model in train mode.
- Use autocast.
- Zero gradients.
- Backpropagate finite total loss.
- Scale gradients with `torch.amp.GradScaler` on CUDA.
- Clip gradients with `clip_grad_norm_(model.parameters(), max_norm=1.0)` if this is present in the copied notebook.
- Print every 100 batches.

Validation:

- Put model in inference mode.
- Collect logits, probabilities, true active labels, and height residuals.
- Require both classes for PR-AUC.
- Calculate average precision.

For every epoch:

- Record train/validation classification loss and masked MSE.
- Record validation PR-AUC.
- Record learning rate and epoch seconds.
- Refresh history CSV.
- Save a best checkpoint atomically with `.tmp` then `replace`.
- Stop after 10 epochs without PR-AUC improvement.
- Save maximum 50 epochs.

Checkpoint must contain:

- `model_state_dict`
- `model_config`
- `feature_cols`
- `vervis_source_unit`
- `MAX_VERVIS_SCALE`
- `forecast_steps`
- `sampling_seconds`
- `model_config.input_clip_value`
- `best_val_pr_auc`
- `best_epoch`
- `pos_weight`

### Cell 3.7 — Run sequence

Warn that test data is never used by Notebook 03 and confirm checkpoint and history output files.

## 11. Notebook 04: evaluation and inference

Keep exactly ten cells: overview, setup/checkpoint, model/dataset, collect predictions/threshold, test evaluation/persistence, printed LSTM summary, episode/inference, run order, supplemental saved-prediction inspection, and supplemental actual-versus-predicted plot.

### Cell 4.1 — Overview markdown

States validation-only threshold tuning and final held-out test isolation.

### Cell 4.2 — Setup and checkpoint

- Require validation/test Parquets, scaler, feature list, metadata, and checkpoint.
- Restore robust scaler.
- Load checkpoint using the current device.
- Require matching feature order, unit, scale, horizon, and input clipping value.
- Print checkpoint epoch and PR-AUC.

### Cell 4.3 — Model and evaluation datasets

- Recreate `VervisLSTM` with the exact checkpoint architecture.
- Recreate the evaluation lazy dataset.
- Build validation and test `DataLoader`s.
- Never use test data for threshold selection.

### Cell 4.4 — Prediction collection and threshold calibration

- Run model with `torch.inference_mode()`.
- Collect probability and true active label.
- Evaluate thresholds from `0.10` through `0.90` at `0.01` steps.
- Calculate precision, recall, and F1.
- Select the threshold with maximum validation F1.
- Save operational threshold JSON.

### Cell 4.5 — Test evaluation and persistence

- Apply the selected validation threshold once to test.
- Calculate accuracy, confusion matrix, precision, recall, F1, PR-AUC, ROC-AUC.
- Use masked active-target predictions for MAE and RMSE in actual height units.
- Compare against persistence prediction `target height = current VERVIS`.
- Save test metrics and test prediction CSV.

### Cell 4.6 — Recorded result summary markdown

Contains the project’s observed test summary and must be regenerated rather than copied for another airport.

### Cell 4.7 — Episode plot and inference helper

- Select the 24-hour period containing the densest obscuration activity.
- Plot actual height, predicted height, and obscuration probability.
- Save an episode PNG.
- Define `forecast_from_feature_window(raw_or_scaled_window)` or equivalent only after applying saved median imputer and robust scaler.
- Clip the scaled model input to the checkpoint's `input_clip_value`; leave persistence-baseline feature values unchanged.
- Require a 120-row window and exact `feature_cols` order.
- Produce classification probability and normalized predicted height.

### Cell 4.8 — Run sequence

Instruct user to review validation threshold before test and to keep test untouched during threshold design.

### Cell 4.9 — Saved-prediction inspection

Load and display the saved test prediction CSV if useful for reviewing a recent run.

### Cell 4.10 — Actual-versus-predicted plot

Plot test actual/predicted VERVIS height and preserve output naming:

```text
artifacts/reports/vervis_actual_vs_predicted_test.png
```

## 12. Notebook 05: overfitting experiments

Preserve all 51 cells and the existing cell IDs or explicitly create new notebooks from the source copy. Do not simplify the experiment structure because experiment artifacts and historical outputs depend on its exact definitions.

### Cell 1–5 — Imports and project discovery

Purpose:

1. Import NumPy, Pandas, Torch, plotting and metric libraries.
2. Set reproducible random seeds.
3. Locate notebook/project paths.
4. Inspect data, checkpoint, and scaler directories.
5. List required files and folder status.

### Cells 6–10 — Configuration reconstruction

- Load checkpoint metadata.
- Print original model configuration.
- Read the original Notebook 03 file.
- Locate architecture/loss/configuration keywords.
- Reconstruct `VervisLSTM`.
- Reload `feature_cols.json`.
- Verify the Parquet columns and feature order.

### Cells 11–13 — Dataset and baseline validation

- Recreate 120-step lazy datasets.
- Apply the checkpoint's `model_config.input_clip_value` to model input windows; preserve stored features for audit.
- Recreate train stride 4 and validation stride 1.
- Create batch 512 loaders with `num_workers=0`.
- Load the original baseline model.
- Calculate baseline validation PR-AUC and ROC-AUC.

### Cells 14–16 — Experiment configuration and functions

Define at least:

```text
Original Baseline: hidden 128, dropout 0.2, weight decay 0.0001
Experiment 1: hidden 128, dropout 0.4, weight decay 0.0001
Experiment 2: hidden 128, dropout 0.2, weight decay 0.001
Experiment 3: hidden 64, dropout 0.2, weight decay 0.0001
Experiment 4: hidden 64, dropout 0.4, weight decay 0.0001
```

Define masked dual-head loss and fresh-model experiment runner. Use AdamW and validation PR-AUC checkpointing.

### Cells 17–49 — Run experiments and plots

Keep the experiment numbering and one execution section per run:

- Experiment 1: increased dropout.
- Experiment 2: increased weight decay.
- Experiment 3: reduced hidden size.
- Experiment 4: combined hidden-size/dropout change.
- One history visualization for each experiment.
- Save checkpoint and history for each experiment.

### Cells 50–51 — Comparison report

- Compare validation PR-AUC for all experiments.
- Calculate relative improvement over baseline.
- Print and save `experiment_comparison.csv`.

The notebook should not train on test data or tune test thresholds.

## 13. Exact model and data contracts

Do not alter these unless the destination airport requirements explicitly differ:

```text
Feature window length: 120 observations
Sampling frequency: 15 seconds
Forecast horizon: 30 minutes
Maximum window-to-target elapsed time: 3630 seconds
Training stride: 4 observations
Validation stride: 1 observation
Batch size: 512
Hidden size baseline: 128
LSTM layers: 2
Baseline dropout: 0.2
AdamW learning rate: 0.001
AdamW weight decay baseline: 0.0001
Maximum epochs: 50
Early-stopping patience: 10
Random seed: 42
Classification loss: weighted BCEWithLogits
Regression loss: masked MSE
Regression loss weight: 2.0
Positive weight cap: 50
Checkpoint metric: validation PR-AUC
Mixed precision: CUDA FP16, CPU FP32
Model-input clipping: ±20 after robust scaling
DataLoader workers: 0
```

Window validity rule:

```text
0 < (TARGET_TIME_at_end - CREATEDATE_at_start) <= 3630 seconds
```

The target is associated with the end of the 120-row sequence. The 120-row sequence itself is not pre-built.

## 14. Feature contract

Preserve feature names and order using `artifacts/scalers/feature_cols.json`. A checkpoint may only be loaded in an environment where:

- Feature order matches exactly.
- Robust scaler matches the training source.
- Median imputer matches the training source.
- VERVIS unit matches.
- VERVIS scale matches.
- Forecast steps equal 120.

## 15. Execution order

Run each notebook once in this exact order:

1. `00_HIS_to_CSV_Consolidation.ipynb`
2. `01_Data_Ingestion_and_QC.ipynb`
3. `02_Feature_Engineering_and_Split.ipynb`
4. `03_LSTM_Training_and_Tuning.ipynb`
5. `04_Evaluation_and_Inference.ipynb`
6. `05_Overfitting_Improvement_Experiments.ipynb`

Do not run Notebook 03 until Notebook 02 has created the train, validation, test, scaler, imputer, and feature artifacts.

Do not run Notebook 04 until Notebook 03 has created the checkpoint.

Do not run Notebook 05 until Notebook 03 and Notebook 04 artifacts exist.

## 16. Required generated outputs

Notebook 00:

- Five single-sensor runway CSVs in `data/raw_csv/`.

Notebook 01:

- Interim merged parquet.
- Interim VERVIS metadata JSON.

Notebook 02:

- `02_train.parquet`
- `02_val.parquet`
- `02_test.parquet`
- `02_split_metadata.json`
- Median imputer.
- Robust scaler.
- Feature column list.

Notebook 03:

- `best_vervis_lstm.pt`
- `vervis_lstm_training_history.csv`

Notebook 04:

- Operational threshold JSON.
- Winter test metrics JSON.
- Test prediction CSV.
- Episode visualization.
- Actual-versus-predicted visualization.

Notebook 05:

- Four experiment checkpoints.
- Four experiment history CSVs.
- One experiment comparison CSV.

## 17. Final README requirements

Regenerate the README for the second airport. It must include:

- Airport name and ICAO.
- Runway and source data coverage.
- Actual row counts.
- Actual chronological split counts.
- VERVIS unit and sensor maximum.
- Full notebook sequence.
- Current model metrics.
- Overfitting experiment comparison.
- Data disclaimers.
- License statement.

Do not copy Lucknow’s metrics or date counts into the new airport README.
