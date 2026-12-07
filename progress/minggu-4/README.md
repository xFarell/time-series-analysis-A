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

## Hasil — Metrik Forecasting (Pooled 3 Fold, N=518 per baris)
| Komoditas | Horizon | MAE | RMSE | MAPE | MASE |
|-----------|---------|-----|------|------|------|
| Beras Premium | 1 | 21.17 | 52.06 | 0.13% | 1.014 |
| Beras Premium | 7 | 44.01 | 87.50 | 0.28% | 2.080 |
| Beras Premium | 30 | 85.71 | 134.62 | 0.54% | 3.987 |
| Bawang Merah | 1 | 758.10 | 1,071.37 | 2.02% | 1.378 |
| Bawang Merah | 7 | 2,000.53 | 2,691.85 | 5.28% | 3.642 |
| Bawang Merah | 30 | 5,609.05 | 6,871.64 | 15.13% | 10.209 |
| Cabe Rawit | 1 | 3,034.53 | 6,246.06 | 5.67% | 1.724 |
| Cabe Rawit | 7 | 7,324.52 | 10,900.27 | 14.21% | 4.082 |
| Cabe Rawit | 30 | 18,341.49 | 23,080.08 | 40.55% | 10.128 |

> Catatan: angka memakai pasangan yang benar (`target = origin + h`). Notebook sudah dipatch
> dari `test_idx[i + h - 1]` menjadi `test_idx[i + h]`; detail di `progress/minggu-5/README.md`.

## Status
- [x] Notebook `04_xgboost.ipynb` dibuat
- [x] `xgboost` terpasang di environment (`ds`, v3.4.1)
- [x] Notebook dijalankan → artefak dihasilkan
- [x] README root & minggu-3 diperbarui (hasil RF/XGBoost)
