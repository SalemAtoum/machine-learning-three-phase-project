# Project status, results and limitations

This file separates recorded experiment results from items that still need technical review.

## Phase 1 - Customer churn classification

**Recorded workflow:** selected bank features; train/validation/test split with stratification; mean imputation; StandardScaler; SMOTE applied only to training data; Logistic Regression baseline; GridSearchCV over XGBoost parameters; final test evaluation with classification report, confusion matrix and ROC curve.

**Recorded results:** the saved XGBoost notebook output gives validation accuracy 0.8601 and best cross-validation F1 0.8574. Its final test classification report rounds accuracy to 0.86 and reports ROC-AUC 0.8830. The final PDF report states accuracy 86.65% and ROC-AUC 0.88. These are consistent at a high level, but the exact accuracy should be reconciled against the original confusion-matrix counts before quoting more than two significant digits.

## Phase 2 - NYC taxi fare regression

**Recorded workflow:** first 500,000 source rows; removal of implausible fare/passenger/coordinate values; Haversine distance; pickup year/month/day-of-week/hour; 70/15/15 random split; StandardScaler fitted on training features; Linear Regression, KNN, Random Forest and XGBoost comparison.

**Recorded results:**

| Model | Test R² | Test RMSE |
|---|---:|---:|
| Linear Regression | 0.7719 | 4.5279 |
| KNN Regressor | 0.8075 | 4.1595 |
| Random Forest | 0.8231 | 3.9876 |
| XGBoost | 0.8319 | 3.8871 |

**Limitation:** the retained notebook does not show a GridSearchCV or other hyperparameter search, although the course brief required tuning. It also reports RMSE and R² but not the full set of MSE and MAE metrics specified in the brief. Those should be added if the work is being reassessed or extended.

## Phase 3 - hourly energy forecasting

**Recorded workflow:** hourly resampling and interpolation; 24-hour look-back sequences; chronological 70/15/15 split; Naive baseline; two-layer LSTM and GRU models with 50 units, Dropout 0.2, Adam optimizer, batch size 64 and EarlyStopping.

**Recorded test results from the saved notebook:**

| Model | RMSE (MW) | MAE (MW) | R² |
|---|---:|---:|---:|
| Naive baseline | 1353.95 | 1054.17 | 0.9558 |
| LSTM | 472.72 | 355.04 | 0.9946 |
| GRU | 430.86 | 318.05 | 0.9955 |

**Important methodology issue:** the original notebook fits `MinMaxScaler` on the entire time series before making the train/validation/test split. The scaler therefore sees the future test period when learning its minimum and maximum. This is a form of data leakage and may make the reported test metrics optimistic. Refit the scaler using only the training period, then transform validation and test data, before presenting these metrics as final validated performance.

**Tuning gap:** the notebook uses one fixed 24-hour look-back and fixed network settings; it does not show a systematic hyperparameter search across sequence lengths, hidden sizes, learning rates or regularization settings, which the course brief requested.

## Files intentionally excluded from this package

- All lecture/chapter PDFs and slide decks under `ML Chapters/`, plus the duplicated introductory and linear-regression lecture PDFs.
- Course assignment brief PDFs; they are instructions, not project deliverables.
- Unrelated practice work: the car-price notebook, neural-network-from-scratch task and extra scratch notebooks.
- Duplicated and alternative experiments that do not match the final three problem phases, including the PJME load-category classification notebooks and duplicate data files.
- A draft DOCX report was excluded because its resource section referred to an automotive-market regression dataset, which conflicts with the final report and retained Phase 2 NYC taxi-fare notebook.

## No trained model files

The archive contains notebooks and saved notebook outputs but no exported `.pkl`, `.joblib`, `.keras` or `.h5` model files. Re-running the training cells is required to recreate the trained models.
