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
| Beras Premium | 1 | 21.64 | 51.85 | 0.14% | 1.033 |
| Beras Premium | 7 | 44.14 | 87.10 | 0.28% | 2.086 |
| Beras Premium | 30 | 85.85 | 134.28 | 0.54% | 3.991 |
| Bawang Merah | 1 | 757.55 | 1,062.43 | 2.01% | 1.376 |
| Bawang Merah | 7 | 2,009.47 | 2,693.10 | 5.30% | 3.658 |
| Bawang Merah | 30 | 5,603.10 | 6,869.92 | 15.11% | 10.198 |
| Cabe Rawit | 1 | 3,043.27 | 6,239.29 | 5.65% | 1.729 |
| Cabe Rawit | 7 | 7,293.98 | 10,889.98 | 14.15% | 4.066 |
| Cabe Rawit | 30 | 18,343.40 | 23,071.89 | 40.57% | 10.130 |

> Catatan: angka memakai pasangan yang benar (`target = origin + h`). Notebook sudah dipatch
> dari `test_idx[i + h - 1]` menjadi `test_idx[i + h]`; detail di `progress/minggu-5/README.md`.

## Status
- [x] Notebook `04_xgboost.ipynb` dibuat
- [x] `xgboost` terpasang di environment (`ds`, v3.4.1)
- [x] Notebook dijalankan → artefak dihasilkan
- [x] README root & minggu-3 diperbarui (hasil RF/XGBoost)
