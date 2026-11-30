# Minggu 4 — XGBoost Modeling & Forecasting

## Struktur
```
minggu-4/
├── README.md
└── xgboost/
    ├── 04_xgboost.ipynb
    ├── xgb_tuning_results.csv
    ├── xgb_forecast_all.csv
    ├── xgb_metrics_summary.csv
    ├── xgb_metrics_per_fold.csv
    ├── xgb_feature_importance_*.csv
    ├── 08_xgb_forecast_vs_actual.png
    └── 09_xgb_feature_importance_*.png
```

## Rancangan
- **Feature**: identik dengan Random Forest (lag 1/2/3/7/14/30, rolling mean & std 7/14/30, dayofweek, month, is_weekend) agar perbandingan adil.
- **Tuning**: 6 kombinasi hyperparameter, dievaluasi dengan `TimeSeriesSplit(n_splits=3)` pada data Fold 1, metrik RMSE.
- **Validasi**: rolling origin 3 fold (identik SARIMA & RF), horizon h = 1, 7, 30, refit setiap origin (expanding window), paralel per fold × komoditas.
- **Evaluasi**: MAE, RMSE, MAPE (pooled + per fold) dan feature importance.

## Status
- [x] Notebook `04_xgboost.ipynb` dibuat
- [x] `xgboost` terpasang di environment (`ds`, v3.4.1)
- [ ] Notebook dijalankan → artefak dihasilkan
- [ ] Update README root & minggu-3 (hasil RF/XGBoost)
