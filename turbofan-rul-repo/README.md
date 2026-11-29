# Turbofan Engine Remaining Useful Life Prediction (NASA C-MAPSS)

Predicting how many operating cycles an aircraft engine has left before failure, using the NASA C-MAPSS turbofan engine degradation dataset. Built as the main machine learning project of the NTI Creativa *Machine Learning for Data Analysis* scholarship.

Given a stream of sensor readings from an engine, the model estimates its **remaining useful life (RUL)**: the number of cycles left before it fails. That is the core question in predictive maintenance, where a late prediction is far more expensive than an early one.

## Results

Held-out engines, 20% of the engines in each subset, never seen during training:

| Subset | Best model | MAE (cycles) | RMSE | R² |
|---|---|---|---|---|
| FD001 | XGBoost | 12.18 | 17.00 | 0.834 |
| FD002 | XGBoost | 14.40 | 19.80 | 0.775 |
| FD003 | LightGBM | 10.83 | 16.35 | 0.841 |
| FD004 | XGBoost | 14.56 | 20.60 | 0.746 |

On FD001 the best model is off by about 12 operating cycles on average, with R² of 0.83. FD002 and FD004 are harder because they mix six operating conditions.

> These are validation numbers from a held-out split of the training engines. The official C-MAPSS test-set scores (`test_FD00x` + `RUL_FD00x`) are not computed yet; that is the next step.

## Approach

1. **Data.** Four subsets (FD001-FD004), about 160,000 rows. Each row is one operating cycle of one engine: engine id, cycle, 3 operational settings and 21 sensor readings.
2. **Sensor screening.** Constant and near-constant sensors dropped. Each remaining sensor scored by Spearman correlation against the operating cycle, per engine and across subsets, so a sensor that only looks informative because engines are pooled gets exposed. 21 sensors reduced to the 13 that hold up across subsets.
3. **Target.** `RUL = max_cycle - cycle`, capped at 125 cycles, the usual convention for this dataset: early in an engine's life there is no signal distinguishing 180 cycles left from 200.
4. **Split and scaling.** Split **by engine**, 80/20, so no engine appears in both training and validation. `StandardScaler` fitted on training data only.
5. **Models.** Random Forest, XGBoost and LightGBM regressors, each trained per subset.
6. **Metrics.** MAE, RMSE, R², and the dataset's own asymmetric NASA score, which penalizes predicting more remaining life than the engine actually had (a late failure prediction) far more heavily than an early one.

## Repository structure

```
.
├── notebooks/
│   └── turbofan-rul-prediction.ipynb   # full analysis: EDA, feature selection, modeling, results
├── data/
│   └── README.md                       # where to get the data (not committed)
├── requirements.txt
└── .gitignore
```

## Running it

```bash
pip install -r requirements.txt
```

Download the C-MAPSS turbofan degradation data (`train_FD001..004.txt`, `test_FD001..004.txt`, `RUL_FD001..004.txt`) from the NASA Prognostics Center of Excellence repository:

- https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/ (Turbofan Engine Degradation Simulation Data Set)
- https://data.nasa.gov/dataset/cmapss-jet-engine-simulated-data

Put the `.txt` files in `data/`, then open the notebook:

```bash
jupyter notebook notebooks/turbofan-rul-prediction.ipynb
```

The notebook was originally run in Google Colab with the files in `/content`; set `DATA_DIR` in the first cell to point at `data/`.

## Limitations and next steps

- **Official test evaluation.** Score on `test_FD00x` + `RUL_FD00x` to compare against published C-MAPSS benchmarks.
- **Sequence models.** Rows are currently treated independently. Sliding windows with an LSTM or 1D CNN, plus rolling mean/slope features per engine, are the natural next improvement.
- **Operating conditions.** FD002 and FD004 mix six operating conditions; normalizing sensor readings within each condition is the obvious experiment.
- **Late predictions.** The NASA score punishes late predictions hardest; a cost-sensitive loss or asymmetric post-processing could target exactly that error.

## Author

Mohamed Eldahan — Computer and Control Systems Engineering, Mansoura University (2026)
[LinkedIn](https://linkedin.com/in/mohamed-el-dahan-1400b7169) · [GitHub](https://github.com/mohamed-eldahan)
