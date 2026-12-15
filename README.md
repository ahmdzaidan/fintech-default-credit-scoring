# Prediksi Gagal Bayar pada Layanan Fintech di Indonesia

**Capstone AKM Kelompok 9** · [Persiapan data](notebooks/01_Capstone_AKM_Data_Engineering_Revisi.ipynb) · [Pemodelan](notebooks/02_Capstone_AKM_Modelling_Revisi.ipynb) · [Grafik](outputs/figures) · [Tabel hasil](outputs/tables)

Proyek ini membandingkan empat model klasifikasi untuk menilai risiko gagal bayar pada layanan *peer-to-peer lending* dan *paylater*. Analisis mencakup kemampuan model mengurutkan debitur berdasarkan risiko serta dampak perubahan ambang klasifikasi terhadap jumlah kasus yang terlewat dan peringatan keliru.

## Hasil utama

**XGBoost mencatat *average precision* (AP) tertinggi, yaitu 0,8783.** Logistic Regression menyusul dengan AP 0,8752 dan menghasilkan skor F1 tertinggi pada ambang 0,5. [Interval kepercayaan 95% dari bootstrap](outputs/tables/02_mod_20_bootstrap_ci95_selisih_holdout.csv) untuk selisih AP kedua model mencakup nol, sehingga keunggulan XGBoost belum meyakinkan.

Hasil berikut berasal dari **2.000 debitur uji**, termasuk **508 kasus gagal bayar**, setelah penyetelan hiperparameter. Presisi, *recall*, dan F1 dihitung pada ambang 0,5.

| Model | AP | ROC-AUC | Presisi | Recall | F1 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| XGBoost | **0,8783** | **0,9440** | 0,6568 | 0,8327 | 0,7344 |
| Logistic Regression | 0,8752 | 0,9429 | **0,6901** | 0,8110 | **0,7457** |
| Random Forest | 0,8730 | 0,9420 | 0,6115 | **0,8583** | 0,7142 |
| Decision Tree | 0,8446 | 0,9312 | 0,6006 | 0,8524 | 0,7046 |

![Kurva ROC dan precision-recall untuk empat model pada data uji](outputs/figures/02_roc_pr.png)

[Bandingkan hasil sebelum dan sesudah penyetelan](outputs/tables/02_mod_09_kinerja_holdout_dasar_vs_optimasi.csv) · [Lihat matriks konfusi](outputs/figures/02_matriks_kebingungan.png)

### Dampak perubahan ambang klasifikasi

Dalam skenario ketika satu kasus gagal bayar yang terlewat berbobot lima kali lipat dari satu peringatan keliru, ambang XGBoost yang dipilih dari data latih adalah **0,315**. Pada data uji, penurunan ambang dari 0,5 ke 0,315 menghasilkan perubahan berikut.

| Hasil pada data uji | Ambang 0,5 | Ambang 0,315 |
| :--- | ---: | ---: |
| Kasus gagal bayar yang terlewat | 85 | 28 |
| Peringatan keliru | 221 | 400 |
| Total biaya relatif | 646 | 540 |

Model mendeteksi **57 kasus tambahan** dengan konsekuensi **179 peringatan keliru tambahan**. Pada rasio biaya 5:1, total biaya relatif turun **16,41%**. Besaran ini menggunakan bobot simulasi dan tidak menunjukkan penghematan dalam rupiah.

[Lihat hasil untuk 16 kombinasi model dan rasio biaya](outputs/tables/02_mod_16_expected_cost_holdout_16_skenario.csv)

## Data dan metode

- **Target.** Dari 10.000 debitur, [2.538 debitur (25,38%)](outputs/tables/01_de_05_distribusi_target_default.csv) masuk kategori gagal bayar dengan tunggakan lebih dari 90 hari. Jumlah hari tunggakan dikeluarkan dari prediktor untuk mencegah kebocoran target.
- **Fitur.** Model menggunakan usia, pendapatan bulanan, jumlah aplikasi pinjaman aktif, total sisa pinjaman, rasio utang terhadap pendapatan, status pekerjaan, dan tujuan utama pinjaman.
- **Validasi.** Pembagian data secara terstratifikasi menghasilkan 8.000 debitur latih dan 2.000 debitur uji. Penyetelan hiperparameter menggunakan pencarian acak dengan validasi silang lima lipatan.
- **Pemilihan ambang.** Prediksi *out-of-fold* pada data latih digunakan untuk memilih ambang pada rasio biaya 1:1, 2:1, 5:1, dan 10:1. Ambang ditetapkan sebelum evaluasi akhir pada data uji.

## Notebook dan hasil analisis

| Notebook | Cakupan | Hasil per sel |
| :--- | :--- | :--- |
| [01 · Data Engineering](notebooks/01_Capstone_AKM_Data_Engineering_Revisi.ipynb) | Audit kualitas data, pembentukan target, pembagian data, dan eksplorasi fitur | [6 grafik dan 12 tabel](outputs/logs/01_data_engineering.md) |
| [02 · Modelling](notebooks/02_Capstone_AKM_Modelling_Revisi.ipynb) | Pelatihan, validasi, analisis biaya, evaluasi akhir, dan interpretasi model | [12 grafik dan 20 tabel](outputs/logs/02_modelling.md) |

Grafik dan tabel dari eksekusi asli disimpan terpisah di `outputs/` agar ukuran notebook tetap kecil. Nomor sel pada log dimulai dari 1 dan mencakup sel Markdown. CSV mengikuti presisi tampilan notebook, termasuk tanda `...` pada teks yang terpotong. ID debitur pada tiga baris sampel telah disamarkan.

## Menjalankan ulang analisis

> **Prasyarat** — Siapkan Python 3.12 dan CSV sumber. Dataset sumber tidak disertakan dalam repositori. Seluruh hasil di atas dapat ditinjau tanpa menjalankan notebook.

**1. Siapkan lingkungan Python**

Dari direktori utama repositori, jalankan perintah berikut di lingkungan virtual yang sudah aktif.

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn scipy scikit-learn==1.8.0 xgboost
```

**2. Siapkan data**

Letakkan tepat satu berkas yang cocok dengan pola `indonesia_fintech_p2p_paylater_enriched_2026*.csv` di dalam folder `notebooks/`, lalu buka Jupyter.

```bash
cd notebooks
jupyter notebook
```

**3. Jalankan notebook secara berurutan**

Jalankan seluruh sel pada notebook **01** untuk menghasilkan `Dataset_Credit_Scoring.csv` dan `Data_Split_Indices.csv`. Setelah verifikasi kedua berkas berhasil, jalankan seluruh sel pada notebook **02** di direktori yang sama.

Eksekusi ulang menulis hasil baru ke direktori kerja. Salinan hasil asli di `outputs/` tetap tersedia untuk perbandingan.
