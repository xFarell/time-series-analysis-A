# Evaluasi Performa SARIMA vs Tree-Based Machine Learning pada Deret Waktu Harga Pangan di Kota Surabaya

Tugas akhir mata kuliah **Analisis Deret Waktu (ADW)** — Program Studi Sains Data, UPN "Veteran" Jawa Timur.

Penelitian ini membandingkan performa model statistik klasik (**SARIMA**) dengan machine learning (**Random Forest** dan **XGBoost**) untuk memprediksi harga bahan pokok harian di Surabaya.

---

## 1. Latar Belakang & Masalah

Harga pangan di pasar tradisional sering kali naik-turun secara drastis. Proyek ini bertujuan untuk:
1. Menganalisis karakteristik data harga harian (tren, pola musiman, dan volatilitas).
2. Membandingkan akurasi model SARIMA, Random Forest, dan XGBoost untuk prediksi 1 hari ($h=1$), 7 hari ($h=7$), dan 30 hari ($h=30$) ke depan.
3. Mengetahui pada kondisi volatilitas seperti apa model statistik unggul dibanding machine learning.

---

## 2. Dataset

* **Sumber:** Data laporan harga harian dari 7 pasar tradisional di Surabaya.
* **Periode:** 1 Januari 2023 – 31 Agustus 2026 (1.339 hari).
* **Pengolahan:** Harga dihitung dari rata-rata 7 pasar per hari.
* **Komoditas Terpilih (purposive sampling berdasarkan CV):**
  - **Cabe Rawit** (CV = 0,42) — Volatilitas tinggi
  - **Bawang Merah Lokal** (CV = 0,23) — Volatilitas sedang  
  - **Beras Premium** (CV = 0,07) — Volatilitas rendah

---

## 3. Metode

| Model | Jenis | Keterangan |
|-------|-------|------------|
| Naive / Seasonal Naive | Baseline | Tebakan sederhana |
| SARIMA | Statistik Klasik | Orde dipilih via AIC/BIC, cek residual Ljung-Box, BDS test |
| Random Forest | ML (Bagging) | Feature: lag, rolling stats, calendar |
| XGBoost | ML (Boosting) | Hyperparameter tuning + feature engineering |

---

## 4. Validasi & Evaluasi

* **Validasi:** Rolling Origin 3 Fold (Walk-forward)
  - Fold 1: Train 2023–2024 → Test Jan–Jun 2025
  - Fold 2: Train 2023–Jun 2025 → Test Jul–Des 2025
  - Fold 3: Train 2023–2025 → Test Jan–Agu 2026
* **Horizon:** $h = 1, 7, 30$ hari
* **Metrik Utama:** **MASE** (Mean Absolute Scaled Error)
* **Metrik Pendukung:** RMSE, MAE, MAPE
* **Uji Statistik:** Diebold-Mariano (paired, per horizon)

---

## 5. Struktur Repositori

```text
repo-root/
├── README.md
├── requirements.txt
├── progress/
│   ├── minggu-1/          # ETL, EDA, Baseline, Stasioneritas
│   │   ├── 00_etl.ipynb
│   │   ├── 01_eda.ipynb
│   │   ├── seri_harian.csv
│   │   ├── etl_log.csv / etl_konflik.csv
│   │   ├── statistika_deskriptif.csv
│   │   ├── uji_stasioneritas.csv
│   │   ├── baseline_metrik.csv
│   │   ├── ringkasan_mutu_data.csv
│   │   ├── 01_tren_harga_historis.png
│   │   ├── 02_boxplot_tahunan.png
│   │   └── README.md
│   ├── minggu-2/          # Poster Infografis
│   │   └── progress2_poster.png
│   ├── minggu-3/          # SARIMA & Random Forest
│   │   ├── README.md
│   │   ├── sarima/        # 02_sarima.ipynb + orders, forecast, metrik, diagnostik, 3 grafik
│   │   └── random_forest/ # 03_random_forest.ipynb + forecast, metrik, importance, 4 grafik
│   ├── minggu-4/          # XGBoost
│   │   ├── README.md
│   │   └── xgboost/       # 04_xgboost.ipynb + tuning, forecast, metrik, importance, 4 grafik
│   └── minggu-5/          # Perbandingan & Uji Diebold-Mariano
│       ├── README.md
│       └── perbandingan/  # 05_perbandingan.ipynb + metrik, ranking, DM test, 3 grafik
```

---

## 6. Cara Menjalankan

1. Clone repositori:
   ```bash
   git clone https://github.com/xFarell/time-series-analysis-A.git
   cd time-series-analysis-A
   ```
2. Install dependencies (Python 3.12+):
   ```bash
   pip install -r requirements.txt
   ```
3. Jalankan notebook per minggu:
   - Minggu 1: `progress/minggu-1/00_etl.ipynb` → `01_eda.ipynb`
   - Minggu 3: `progress/minggu-3/sarima/02_sarima.ipynb` → `progress/minggu-3/random_forest/03_random_forest.ipynb`
   - Minggu 4: `progress/minggu-4/xgboost/04_xgboost.ipynb`
   - Minggu 5: `progress/minggu-5/perbandingan/05_perbandingan.ipynb`

---

## 7. Hasil (Minggu 1-5)

**MAPE h=30** (semakin kecil semakin baik):

| Model | Cabe | Bawang | Beras |
|-------|------|--------|-------|
| SARIMA | 52.39% | 16.44% | 0.82% |
| Random Forest | 41.06% | 15.23% | 0.52% |
| XGBoost | **40.57%** | **15.11%** | 0.54% |
| Naive | 41.42% | 15.33% | **0.51%** |

**MASE (metrik utama)** — pemenang per komoditas × horizon:

| Komoditas | h=1 | h=7 | h=30 |
|-----------|-----|-----|------|
| Cabe Rawit | Naive (1.283) | RF (4.025) | XGBoost (10.130) |
| Bawang Merah | Naive (1.126) | XGBoost (3.658) | XGBoost (10.198) |
| Beras Premium | Naive (0.820) | Naive/SNaive (1.916) | Naive (3.779) |

**Temuan utama:**
- RF & XGBoost mengalahkan SARIMA secara signifikan (uji Diebold–Mariano: 6/9 dan 6/9 kombinasi), terutama cabe h=30.
- Pada h=1, *naive* (harga kemarin) justru terbaik untuk semua komoditas → pasar pangan berperilaku *random walk* jangka pendek.
- RF vs XGBoost tidak berbeda nyata (6/9 uji tidak signifikan).
- Beras paling stabil → model sederhana (SARIMA/naive) sudah memadai; cabe & bawang butuh model non-linear.
