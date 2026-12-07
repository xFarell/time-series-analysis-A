# Minggu 3 — SARIMA & Random Forest Modeling

## Struktur
```
minggu-3/
├── README.md
├── sarima/              # SARIMA Modeling & Diagnostics
│   ├── 02_sarima.ipynb
│   ├── sarima_orders.csv
│   ├── sarima_forecast_all.csv
│   ├── sarima_metrics_summary.csv
│   ├── sarima_metrics_per_fold.csv
│   ├── sarima_residual_diagnostics.csv
│   ├── sarima_bds_test.csv
│   ├── sarima_model_summaries.txt
│   ├── grid_search_*.csv
│   ├── 03_acf_pacf_sarima.png
│   ├── 04_residual_diagnostics.png
│   └── 05_sarima_forecast_vs_actual.png
└── random_forest/       # Random Forest Modeling & Forecasting
    ├── 03_random_forest.ipynb
    ├── rf_forecast_all.csv
    ├── rf_metrics_summary.csv
    ├── rf_metrics_per_fold.csv
    ├── rf_feature_importance_*.csv
    ├── 06_rf_forecast_vs_actual.png
    └── 07_rf_feature_importance_*.png
```

## SARIMA — Orde Terpilih (AIC)
| Komoditas | Order (p,d,q)(P,D,Q)₇ |
|-----------|------------------------|
| Cabe Rawit | (3,1,1)(2,1,2)₇ |
| Bawang Merah | (3,1,3)(1,1,2)₇ |
| Beras Premium | (3,1,3)(0,1,2)₇ |

## SARIMA — Diagnostik Residual (Kesimpulan)
- **Ljung-Box**: Cabe lolos h=20/30; Bawang & Beras GAGAL (autokorelasi tersisa)
- **Jarque-Bera**: Semua GAGAL (residual tidak normal)
- **ARCH-LM**: Semua GAGAL (heteroskedastisitas)
- **BDS**: Reject H0 i.i.d. → residual mengandung non-linearitas
→ **Justifikasi kuat** untuk model non-linear (Random Forest, XGBoost)

## SARIMA — Metrik Forecasting (Pooled 3 Fold, N=518 per baris)
| Komoditas | Horizon | MAE | RMSE | MAPE |
|-----------|---------|-----|------|------|
| Beras Premium | 1 | 21.23 | 53.78 | 0.13% |
| Beras Premium | 7 | 53.74 | 86.68 | 0.34% |
| Beras Premium | 30 | 128.84 | 156.82 | 0.82% |
| Bawang Merah | 1 | 660.08 | 1,006.63 | 1.75% |
| Bawang Merah | 7 | 2,039.60 | 2,712.76 | 5.38% |
| Bawang Merah | 30 | 6,055.92 | 7,598.62 | 16.44% |
| Cabe Rawit | 1 | 2,872.89 | 6,023.95 | 5.72% |
| Cabe Rawit | 7 | 8,181.18 | 12,070.69 | 15.77% |
| Cabe Rawit | 30 | 23,862.28 | 30,218.56 | 52.39% |

> Catatan: angka di atas memakai pasangan yang benar (`target = origin + h`). Versi awal
> notebook memiliki *off-by-one* (`test_idx[i + h - 1]`); sudah diperbaiki dan artefak
> CSV di-*re-pair*. Detail ada di `progress/minggu-5/README.md`.

---

## Random Forest — Metrik Forecasting (Pooled 3 Fold, N=518 per baris)
| Komoditas | Horizon | MAE | RMSE | MAPE |
|-----------|---------|-----|------|------|
| Beras Premium | 1 | 19.95 | 49.74 | 0.13% |
| Beras Premium | 7 | 43.36 | 86.67 | 0.27% |
| Beras Premium | 30 | 82.12 | 133.24 | 0.52% |
| Bawang Merah | 1 | 740.88 | 1,068.69 | 1.97% |
| Bawang Merah | 7 | 2,015.73 | 2,726.21 | 5.32% |
| Bawang Merah | 30 | 5,641.01 | 6,903.26 | 15.23% |
| Cabe Rawit | 1 | 2,662.07 | 5,951.12 | 4.85% |
| Cabe Rawit | 7 | 7,222.91 | 10,794.19 | 14.03% |
| Cabe Rawit | 30 | 18,509.60 | 23,353.66 | 41.06% |

- Feature engineering: lag 1/2/3/7/14/30, rolling mean & std 7/14/30 (shift 1), fitur kalender
- Rolling origin 3 fold, h=1/7/30, fit ulang tiap origin (expanding window)
- Output: `rf_forecast_all.csv`, metrik summary/per fold, feature importance, 4 grafik
- RF mengalahkan SARIMA pada 7 dari 9 kombinasi (signifikan, lihat minggu-5)
