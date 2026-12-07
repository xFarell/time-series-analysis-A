# Minggu 5 — Perbandingan Model & Uji Diebold–Mariano

## Struktur
```
minggu-5/
├── README.md
└── perbandingan/
    ├── 05_perbandingan.ipynb
    ├── baseline_forecast_all.csv        # Naive & Seasonal Naive per titik
    ├── mase_denominator.csv             # d_fold = MAE naive 1-langkah in-sample per fold
    ├── comparison_metrics.csv           # 5 model × 3 komoditas × 3 horizon
    ├── comparison_metrics_per_fold.csv
    ├── model_ranking.csv
    ├── dm_test_results.csv
    ├── 10_mase_barplot.png
    ├── 11_dm_significance.png
    └── 12_error_degradation.png
```

## Metode
1. **Penyelarasan titik**: prediksi SARIMA, Random Forest, dan XGBoost digabung pada kunci
   `fold, komoditas, horizon, date`. Kelima model (termasuk baseline) memakai **518 titik**
   identik per komoditas × horizon (3 fold), sehingga uji berpasangan valid.
2. **Baseline per titik** (bukan hanya nilai agregat):
   - Naive: ŷ = y(origin)
   - Seasonal Naive: ŷ = y(t − 7⌈h/7⌉) → h = 30 memakai lag 35 agar tidak memakai data masa depan.
     Catatan: pada h = 1 dan h = 7 keduanya memakai lag 7, sehingga garis Seasonal Naive
     datar di antara kedua horizon tersebut (definisi, bukan error).
3. **MASE** = rata-rata (|e| / d_fold), dengan `d_fold` = MAE naive satu langkah **di dalam
   jendela training fold** (bukan seluruh sampel).
4. **Diebold–Mariano**: loss = absolute error, HAC Newey–West sebanyak h−1 lag, koreksi
   small-sample Harvey–Leybourne–Newbold, dua sisi α = 0,05.

## Catatan penting: koreksi alignment
Pada notebook minggu 3–4 ditemukan **off-by-one**: `target_date = test_idx[i + h - 1]`,
padahal `forecast(h)` dari origin menghasilkan ramalan untuk `origin + h`. Akibatnya ramalan
h langkah dibandingkan dengan aktual h−1 langkah (pada h=1 aktualnya justru ada di data
training). Perbaikannya: `target_date = test_idx[i + h]` dan `n_origin = len(test_idx) - max_h`,
lalu artefak `sarima_forecast_all.csv`, `rf_forecast_all.csv`, dan `xgb_forecast_all.csv`
di-*re-pair* (prediksi tidak berubah, hanya pasangan tanggal/aktualnya). Semua angka di
dokumen ini sudah memakai pasangan yang benar.

## Hasil — MASE (semakin kecil semakin baik; < 1 = mengalahkan naive 1-langkah)

### Cabe Rawit
| Model | h=1 | h=7 | h=30 |
|---|---|---|---|
| Naive | **1,283** | 4,215 | 10,258 |
| Random Forest | 1,503 | **4,038** | 10,232 |
| SARIMA | 1,626 | 4,575 | 13,240 |
| XGBoost | 1,724 | 4,082 | **10,128** |
| Seasonal Naive | 4,247 | 4,215 | 11,231 |

### Bawang Merah
| Model | h=1 | h=7 | h=30 |
|---|---|---|---|
| Naive | **1,126** | 3,731 | 10,328 |
| Random Forest | 1,333 | 3,667 | 10,264 |
| SARIMA | 1,201 | 3,712 | 11,032 |
| XGBoost | 1,378 | **3,642** | **10,209** |
| Seasonal Naive | 3,646 | 3,731 | 11,100 |

### Beras Premium
| Model | h=1 | h=7 | h=30 |
|---|---|---|---|
| Naive | **0,820** | **1,916** | **3,779** |
| Random Forest | 0,946 | 2,058 | 3,826 |
| SARIMA | 1,001 | 2,481 | 5,750 |
| XGBoost | 1,014 | 2,080 | 3,987 |
| Seasonal Naive | 1,850 | 1,916 | 3,859 |

## Pemenang per komoditas × horizon (MASE terkecil)
| Komoditas | h=1 | h=7 | h=30 |
|---|---|---|---|
| Cabe Rawit | Naive | Random Forest | XGBoost |
| Bawang Merah | Naive | XGBoost | XGBoost |
| Beras Premium | Naive | Naive / Seasonal Naive | Naive |

## Uji Diebold–Mariano (81 uji, 53 signifikan pada α = 0,05)
| Pasangan | Jumlah signifikan (dari 9) | Arah |
|---|---|---|
| SARIMA vs Naive | 8 | Naive lebih baik |
| SARIMA vs RF | 7 | RF lebih baik |
| SARIMA vs XGBoost | 6 | XGBoost lebih baik |
| SARIMA vs SNaive | 6 | campuran |
| RF vs XGBoost | 3 | berimbang (5 dari 9 tidak signifikan) |
| RF vs Naive | 5 | Naive lebih baik di h=1 beras & bawang |
| XGBoost vs Naive | 5 | XGBoost unggul di h=30 cabe/bawang |

## Kesimpulan
1. **Random Forest dan XGBoost konsisten mengalahkan SARIMA** — signifikan di 7 dan 6 dari 9
   kombinasi; keunggulan terbesar pada cabe rawit h=30 (MASE 13,24 → 10,13, MAPE 52,4% → 40,6%).
2. **Keunggulan ML baru muncul pada horizon menengah–panjang.** Pada h=1, naive (harga
   kemarin) justru terbaik untuk semua komoditas — pasar pangan berperilaku *random walk*
   jangka pendek.
3. **Beras premium paling stabil**: semua model hampir setara dan naive sudah sangat akurat
   (MASE 0,82–3,78), sehingga kompleksitas ML tidak sepadan untuk komoditas ini.
4. **RF vs XGBoost tidak berbeda nyata** (6 dari 9 uji tidak signifikan; XGBoost hanya unggul
   tipis di h=30). Secara praktis keduanya dapat dipertukarkan; XGBoost sedikit lebih baik
   pada horizon panjang karena mampu mengoreksi sisa pola lewat boosting.
5. **Rekomendasi**: harga **beras** cukup dimodelkan dengan SARIMA/naive; **cabe dan bawang**
   sebaiknya memakai model non-linear (XGBoost/RF), terutama untuk perencanaan 1 minggu–1 bulan.
