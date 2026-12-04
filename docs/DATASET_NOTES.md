# Dataset notes

This file describes exactly which data files were retained from the supplied archive.

## 1. `bank_customer_churn.csv`

- Source archive filename: `friance new.csv`.
- Used by Phase 1 for the `Exited` classification target.
- Retained columns: `CreditScore`, `Age`, `Tenure`, `Balance`, `NumOfProducts`, `HasCrCard`, `IsActiveMember`, `EstimatedSalary`, `France`, `Germany`, `Spain`, `Female`, `Male`, `Exited`.
- The original `Surname` field and surname-derived TF-IDF columns were removed because they are not model inputs in the final XGBoost pipeline. Other unused engineered columns were also omitted.
- The source archive did not include a reliable dataset URL, access date or license statement.

## 2. `nyc_taxi_train_500k.csv`

- Source archive filename: `train.csv`.
- Dataset schema includes taxi fare, pickup time, pickup/drop-off coordinates and passenger count.
- The Phase 2 notebook loaded only the first 500,000 rows. This package stores exactly that sample to match the saved experiment and reduce unnecessary data volume.
- The notebook uses the Haversine formula to derive trip distance and adds temporal features from pickup time.
- The source archive did not include a reliable dataset URL, access date or license statement.

## 3. `pjme_hourly.csv`

- Source archive filename: `PJME_hourly.csv`.
- Used in Phase 3 as a univariate hourly energy-consumption series (`Datetime`, `PJME_MW`).
- One copy is retained; the archive contained duplicate copies.
- The source archive did not include a reliable dataset URL, access date or license statement.

## Redistribution warning

Do not assume these datasets are licensed for redistribution. Confirm each original source's terms and add attribution before changing repository visibility to Public. The bank dataset has been reduced to the model's selected fields, but the remaining records are still derived from the original dataset.
