# Prediksi gagal bayar fintech Indonesia

Capstone AKM ? Kelompok 9

Seberapa baik empat model klasifikasi mengenali risiko gagal bayar pada layanan P2P lending dan paylater? Analisis ini menggunakan tujuh fitur dari 10.000 debitur. Sebanyak 2.538 debitur (25,38%) masuk kelas gagal bayar. Fitur jumlah hari tunggakan dikeluarkan karena langsung mengungkap label target.

## Hasil pada data uji

Dari 2.000 debitur uji, 508 mengalami gagal bayar. Setelah penyetelan hiperparameter, XGBoost mencatat *average precision* (AP) tertinggi, yaitu **0,8783**. Logistic Regression mencapai **0,8752** dan menghasilkan F1 tertinggi pada ambang 0,5. [Interval bootstrap 95%](outputs/tables/02_mod_20_bootstrap_ci95_selisih_holdout.csv) untuk selisih AP kedua model mencakup nol, sehingga keunggulan XGBoost belum meyakinkan.

![Kurva ROC dan precision-recall pada data uji](outputs/figures/02_roc_pr.png)

Lihat [metrik lengkap sebelum dan sesudah penyetelan](outputs/tables/02_mod_09_kinerja_holdout_dasar_vs_optimasi.csv) dan [biaya kesalahan pada 16 kombinasi model dan rasio biaya](outputs/tables/02_mod_16_expected_cost_holdout_16_skenario.csv). Ambang dipilih dari prediksi *out-of-fold* pada data latih sebelum evaluasi di data uji.

## Notebook dan hasil

| Tahap | Isi | Output per sel |
| --- | --- | --- |
| [01 ? Data Engineering](notebooks/01_Capstone_AKM_Data_Engineering_Revisi.ipynb) | Audit data, definisi target, pembagian latih dan uji 80/20, eksplorasi fitur | [6 grafik dan 12 tabel](outputs/logs/01_data_engineering.md) |
| [02 ? Modelling](notebooks/02_Capstone_AKM_Modelling_Revisi.ipynb) | Logistic Regression, Decision Tree, Random Forest, XGBoost, validasi silang dan analisis biaya | [12 grafik dan 20 tabel](outputs/logs/02_modelling.md) |

[Grafik PNG](outputs/figures) dan [tabel CSV](outputs/tables) diekstrak dari tampilan yang tersimpan di notebook. Output dipisahkan agar tidak tersimpan dua kali. Nomor sel pada log dihitung mulai dari 1, termasuk sel Markdown. Angka mengikuti presisi tampilan dan tanda `...` menandai teks yang sudah terpotong di notebook. ID debitur pada tiga baris contoh disamarkan.

## Menjalankan ulang

1. Gunakan Python 3.12 dengan Jupyter. Pasang dependensi dengan `python -m pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn==1.8.0 xgboost`.
2. Letakkan tepat satu CSV yang cocok dengan pola `indonesia_fintech_p2p_paylater_enriched_2026*.csv` di folder `notebooks/`. Dataset sumber tidak disertakan.
3. Jalankan notebook 01 dari folder tersebut untuk menghasilkan `Dataset_Credit_Scoring.csv` dan `Data_Split_Indices.csv`. Jalankan notebook 02 di direktori kerja yang sama.

Folder `outputs/` menyimpan hasil dari eksekusi asli. Menjalankan ulang notebook akan menulis berkas baru di direktori kerja tanpa memperbarui salinan hasil di folder tersebut.
