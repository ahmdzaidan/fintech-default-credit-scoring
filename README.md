# Klasifikasi Gagal Bayar pada Layanan Fintech di Indonesia

**Capstone AKM Kelompok 9 · IPB University**

[Audit data](notebooks/01_Audit_Data.ipynb) · [Pemodelan dan validasi](notebooks/02_Model_dan_Validasi.ipynb) · [Grafik](outputs/figures) · [Tabel](outputs/tables)

Penelitian ini membandingkan empat algoritma untuk mengenali status gagal bayar pada 10.000 debitur layanan pinjaman daring dan *paylater*. Analisis menjawab tiga pertanyaan. Seberapa baik model mengurutkan risiko? Seberapa dekat skor dengan frekuensi gagal bayar yang diamati? Bagaimana biaya kesalahan memengaruhi pilihan model dan ambang?

## Hasil utama

**XGBoost mencatat average precision (AP) tertinggi**, sedangkan Logistic Regression menghasilkan F1 tertinggi pada ambang 0,5 di antara model hasil optimasi. Tabel berikut menggunakan 2.000 debitur uji, termasuk 508 kasus gagal bayar, sebelum kalibrasi.

| Model | AP | ROC-AUC | Presisi | Recall | F1 |
| :--- | ---: | ---: | ---: | ---: | ---: |
| XGBoost | **0,8794** | **0,9442** | 0,6488 | 0,8327 | 0,7293 |
| Logistic Regression | 0,8752 | 0,9429 | **0,6901** | 0,8110 | **0,7457** |
| Random Forest | 0,8730 | 0,9420 | 0,6115 | **0,8583** | 0,7142 |
| Decision Tree | 0,8446 | 0,9312 | 0,6006 | 0,8524 | 0,7046 |

[Hasil sebelum dan sesudah optimasi](outputs/tables/02_mod_09_kinerja_holdout_dasar_vs_optimasi.csv) · [Kurva ROC dan presisi–sensitivitas](outputs/figures/02_roc_pr.png) · [Matriks konfusi](outputs/figures/02_matriks_kebingungan.png)

XGBoost menempati peringkat pertama AP pada [lima pengacakan data latih](outputs/tables/ringkasan_seed.csv) dengan hiperparameter tetap. Pada data uji, [bootstrap berpasangan dan koreksi Holm](outputs/tables/bootstrap_holm.csv) menunjukkan bahwa hanya enam perbandingan yang melibatkan Decision Tree yang signifikan pada taraf 5%. Bukti belum cukup untuk menyatakan XGBoost lebih unggul daripada Logistic Regression atau Random Forest.

## Kalibrasi probabilitas

Regresi isotonik menghasilkan skor Brier terendah pada keempat model. Pada XGBoost, skor Brier membaik dari 0,0954 menjadi 0,0770, sementara AP turun dari 0,8794 menjadi 0,8721. Kalibrasi Platt mempertahankan AP XGBoost dan menurunkan skor Brier menjadi 0,0824.

![Kurva reliabilitas empat model sebelum dan sesudah kalibrasi](outputs/figures/02_reliabilitas_uji.png)

[Kalibrasi pada prediksi di luar lipatan](outputs/tables/kalibrasi_oof.csv) · [Brier, log loss, AP dan ROC-AUC pada data uji](outputs/tables/kalibrasi_uji.csv)

## Pilihan model berdasarkan biaya

Satu peringatan keliru (FP) bernilai satu satuan biaya. Pada rasio 5:1, satu kasus gagal bayar yang terlewat (FN) bernilai lima satuan. Untuk setiap rasio, model, metode kalibrasi, dan ambang dipilih berdasarkan biaya minimum pada prediksi *out-of-fold* (OOF) data latih. Kolom terakhir menunjukkan hasil ketika aturan tersebut diterapkan pada data uji.

| Biaya FN:FP | Model | Kalibrasi | Ambang | FN uji | FP uji | Biaya uji |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: |
| 1:1 | XGBoost | Tanpa kalibrasi | 0,780 | 156 | 51 | 207 |
| 2:1 | XGBoost | Tanpa kalibrasi | 0,624 | 125 | 115 | 365 |
| 5:1 | XGBoost | Platt | 0,079 | 26 | 402 | 532 |
| 10:1 | Logistic Regression | Tanpa kalibrasi | 0,154 | 9 | 523 | 613 |

Pada rasio 5:1, Platt hanya mengurangi biaya OOF XGBoost sebesar tiga satuan. Selisih kecil ini perlu diuji pada sampel baru. Analisis mencakup 39 rasio dari 1 hingga 20 dan 1.001 ambang per kombinasi. Biaya bersifat hipotetis dan tidak menyatakan kerugian dalam rupiah.

[Pilihan OOF](outputs/tables/pilihan_oof.csv) · [Sensitivitas pada data uji](outputs/tables/sensitivitas_uji.csv) · [Rentang pilihan model tanpa kalibrasi](outputs/tables/interval_model_oof.csv) · [Titik impas dua ambang tetap](outputs/tables/impas_uji.csv)

## Data dan rancangan evaluasi

- **Audit data.** Sebanyak 2.538 debitur masuk kelas gagal bayar. [Audit konsistensi](outputs/tables/audit_sumber.csv) dan [pemeriksaan profil](outputs/tables/profil.csv) tidak menemukan profil tujuh prediktor yang identik atau label yang bertentangan dengan aturan tunggakan lebih dari 90 hari. Hari tunggakan dikeluarkan dari prediktor untuk mencegah kebocoran target. Ketepatan anotasi berbantuan AI belum diverifikasi terhadap catatan pembayaran independen.
- **Pelatihan.** Pembagian terstratifikasi menghasilkan 8.000 debitur latih dan 2.000 debitur uji. Pencarian acak menilai 10 konfigurasi per algoritma dengan validasi silang lima lipatan berdasarkan AP.
- **Validasi tersarang.** Setiap putaran menyisihkan 1.600 debitur sebelum optimasi dan kalibrasi pada 6.400 debitur lainnya. Lima putaran menghasilkan satu skor OOF per debitur latih untuk masing-masing kombinasi.
- **Ketidakpastian.** Sebanyak 10.000 pengulangan bootstrap berpasangan digunakan untuk menguji selisih AP dan ROC-AUC. Koreksi Holm mencakup 12 pengujian. Analisis tambahan bersifat eksploratif karena hasil awal pada partisi uji yang sama telah diketahui. Data potong lintang membatasi kesimpulan pada klasifikasi status yang diamati.

## Notebook dan hasil eksekusi

| Notebook | Isi | Output per sel |
| :--- | :--- | :--- |
| [01 · Audit Data](notebooks/01_Audit_Data.ipynb) | Audit, pembentukan target, pembagian data, eksplorasi | [6 grafik dan 15 tabel](outputs/logs/01_data_engineering.md) |
| [02 · Model dan Validasi](notebooks/02_Model_dan_Validasi.ipynb) | Optimasi, kalibrasi, biaya, kestabilan dan inferensi | [15 grafik dan 33 tabel](outputs/logs/02_modelling.md) |

Output disimpan terpisah di `outputs/`. Sebagian tabel mengikuti presisi dan pemotongan teks dari tampilan notebook. Untuk inferensi terkoreksi gunakan [hasil Holm](outputs/tables/bootstrap_holm.csv). Tabel bootstrap 1.000 pengulangan di bagian 7 merupakan pembanding awal.

**Catatan reproduksi.** Pada eksekusi ulang, AP uji XGBoost berubah dari 0,8783 menjadi 0,8794 meskipun konfigurasi terpilih sama. Penyebabnya belum teridentifikasi. Angka di atas mengikuti eksekusi terbaru.

## Menjalankan ulang

Gunakan Python 3.11.15 dalam lingkungan virtual. Dari direktori utama repositori, pasang dependensi sesuai versi eksekusi.

```bash
python -m pip install notebook numpy==2.4.6 pandas==3.1.2 matplotlib==3.11.2 seaborn==0.13.2 scipy==1.17.1 scikit-learn==1.8.0 xgboost==3.2.0 ipython==9.19.1 ipykernel==7.4.0 nbformat==5.11.1 nbclient==0.11.0
cd notebooks
jupyter notebook
```

1. Unduh [Indonesia Fintech P2P Lending Paylater 2026 di Kaggle](https://www.kaggle.com/datasets/luthfimuthathohirin/indonesia-fintech-p2p-lending-paylater-default). Letakkan tepat satu CSV yang sesuai pola `indonesia_fintech_p2p_paylater_enriched_2026*.csv` di folder `notebooks/`.
2. Jalankan seluruh sel notebook 01 untuk membuat `Dataset_Credit_Scoring.csv` dan `Data_Split_Indices.csv`.
3. Jalankan notebook 02 di direktori yang sama. Bagian 8 memerlukan model yang dilatih pada bagian sebelumnya.

Eksekusi ulang menulis hasil ke direktori kerja, termasuk `figures/` dan `hasil_revisi/`. Simpan data mentah, indeks debitur, dan skor individual secara lokal. Salinan publik di `outputs/` tetap terpisah dari berkas kerja.
