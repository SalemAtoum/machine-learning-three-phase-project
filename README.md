# Machine Learning Group Project - Three Phases

A consolidated academic project applying machine learning to three different prediction problems: **classification, regression, and time-series forecasting**. The original archive mixed final project materials with lecture chapters, practice notebooks, duplicate files and unrelated exercises. This repository keeps the three project phases and their supporting datasets and final report materials only.

## Project overview

| Phase | Problem | Dataset | Main models | Recorded result |
|---|---|---|---|---|
| 1 | Customer churn classification | Bank customer churn data | Logistic Regression, tuned XGBoost | Final report: 86.65% accuracy and ROC-AUC 0.88; saved notebook reports test ROC-AUC 0.883 and accuracy rounded to 0.86 |
| 2 | NYC taxi fare regression | First 500,000 rows of taxi trips | Linear Regression, KNN, Random Forest, XGBoost | XGBoost test R² 0.8319; RMSE $3.8871 |
| 3 | Hourly energy consumption forecasting | PJME hourly energy data | Naive baseline, LSTM, GRU | Baseline R² 0.9558; LSTM R² 0.9946; GRU R² 0.9955 (saved notebook outputs) |

## Repository structure

```text
Machine-Learning-Three-Phase-Project/
├── data/
│   └── raw/
│       ├── bank_customer_churn.csv
│       ├── nyc_taxi_train_500k.csv
│       └── pjme_hourly.csv
├── notebooks/
│   ├── phase1_customer_churn_classification.ipynb
│   ├── phase2_nyc_taxi_fare_regression.ipynb
│   └── phase3_energy_consumption_forecasting.ipynb
├── docs/
│   ├── final_project_report.pdf
│   ├── phase3_presentation.pdf
│   ├── DATASET_NOTES.md
│   └── PROJECT_STATUS_AND_LIMITATIONS.md
├── requirements.txt
├── requirements-phase1.txt
├── requirements-phase2.txt
└── requirements-phase3.txt
```

## Setup

Use Python 3.10 or 3.11 for the pinned package versions. From the repository root:

```bash
python -m venv .venv
```

**Windows PowerShell**

```powershell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
jupyter lab
```

For a smaller environment, install only the phase-specific requirements file instead:

```powershell
python -m pip install -r requirements-phase1.txt
# or requirements-phase2.txt / requirements-phase3.txt
```

Open the relevant notebook under `notebooks/`. The notebooks look for datasets under `data/raw/` whether Jupyter is started from the repository root or from the `notebooks/` directory.

## Phase details

### Phase 1 - Customer Churn Prediction

A binary classification task predicting the `Exited` target. The retained notebook cleans the selected columns, creates stratified train/validation/test sets, imputes missing values, standardizes features, applies SMOTE to the training set only, trains Logistic Regression as a baseline, and tunes XGBoost with GridSearchCV. The package's bank dataset contains only the 13 model input features and target; direct surname and unused surname-derived columns were removed because they were not used by the model.

### Phase 2 - NYC Taxi Fare Prediction

A regression task estimating `fare_amount` from passenger count, trip distance and pickup-time features. The notebook filters implausible fares, passenger counts and coordinates, calculates Haversine distance, extracts year/month/day/hour, splits the data into train/validation/test sets and compares four regressors. The packaged CSV contains the first 500,000 source rows, matching the original experiment's sampling step.

### Phase 3 - Energy Consumption Forecasting

A one-step time-series task predicting the next hourly PJME energy value from the previous 24 hours. The notebook resamples to hourly frequency, interpolates missing values, creates 24-step sequences, and compares a Naive forecast with LSTM and GRU models.

## Reports

- `docs/final_project_report.pdf` is the submitted overall report.
- `docs/phase3_presentation.pdf` contains the final Phase 3 presentation.

## Important status notes

This repository preserves the submitted experimental work; it is not a fully productionized package. Review `docs/PROJECT_STATUS_AND_LIMITATIONS.md` before citing results. In particular, the Phase 3 scaler was originally fitted before the time split, which can leak information from future periods; Phase 2 has no recorded hyperparameter search in the retained notebook; and the final test metrics should be treated as results from the saved experiments, not independent guarantees.

## Dataset source and usage

The source URLs, access dates and licenses for the original CSV files were not included in the supplied archive. Verify the original dataset sources and redistribution permissions before making this repository public. Until then, keep the repository private.
