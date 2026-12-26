# Pemodelan dan validasi

[Buka notebook](../../notebooks/02_Model_dan_Validasi.ipynb)

## Sel 4 · Kohor, skema dan lipatan tetap

```text
Latih: 8000 Uji disimpan: 2000 Default latih: 2030
```

## Sel 7 · Logistic Regression

```text
LogisticRegression(class_weight='balanced', max_iter=2000, random_state=42)
```

## Sel 10 · Decision Tree

```text
DecisionTreeClassifier(class_weight='balanced', random_state=42)
```

## Sel 13 · Random Forest

```text
RandomForestClassifier(class_weight='balanced', n_jobs=1, random_state=42)
```

## Sel 16 · XGBoost dan bobot per fit

```text
{'objective': 'binary:logistic', 'base_score': None, 'booster': None, 'colsample_bylevel': None, 'colsample_bynode': None, 'colsample_bytree': None, 'device': None, 'eval_metric': 'logloss', 'gamma': None, 'grow_policy': None, 'interaction_constraints': None, 'learning_rate': None, 'max_bin': None, 'max_cat_threshold': None, 'max_cat_to_onehot': None, 'max_delta_step': None, 'max_depth': None, 'max_leaves': None, 'min_child_weight': None, 'monotone_constraints': None, 'multi_strategy': None, 'n_jobs': 1, 'num_parallel_tree': None, 'random_state': 42, 'reg_alpha': None, 'reg_lambda': None, 'sampling_method': None, 'scale_pos_weight': None, 'subsample': None, 'tree_method': 'hist', 'validate_parameters': None, 'verbosity': None}
```

## Sel 19 · Praproses dan pembobotan

```text
Bobot latih per kelas: {0: 0.6700167504187605, 1: 1.9704433497536946}
Bobot positif XGBoost: 2.9408866995073892
```

## Sel 23 · Evaluasi baseline per lipatan

[Kinerja baseline 5fold cv](../tables/02_mod_01_kinerja_baseline_5fold_cv.csv)

## Sel 25 · Pola kinerja baseline

![baseline cv](../figures/02_baseline_cv.png)

## Sel 27 · Ruang pencarian dan audit aturan keputusan

```text
Metrik seleksi: AP. Skor tambahan: ['AP', 'ROC', 'F1', 'seri', 'beda', 'F1_eksplisit']
```

## Sel 29 · Konfigurasi hasil Randomized Search

[Hasil randomized search cv](../tables/02_mod_02_hasil_randomized_search_cv.csv)

## Sel 31 · Ruang dan nilai hiperparameter terpilih

[Hiperparameter terpilih](../tables/02_mod_03_hiperparameter_terpilih.csv)

```text
RF bootstrap, min_samples_split: True 2
```

## Sel 33 · Perubahan skor dan gap validasi

![gap AP](../figures/02_gap_AP.png)

[Perubahan skor dan gap ap](../tables/02_mod_04_perubahan_skor_dan_gap_ap.csv)

## Sel 36 · Prediksi OOF tersarang

[Metrik oof](../tables/02_mod_05_metrik_oof.csv)

[Ringkasan ap oof nested cv](../tables/02_mod_06_ringkasan_ap_oof_nested_cv.csv)

## Sel 38 · Kandidat ambang dan komponen biaya

```text
Jumlah kandidat: 1001 Rasio FN:FP: [1, 2, 5, 10]
```

## Sel 40 · Minimum biaya OOF

[Ambang dan biaya oof](../tables/02_mod_07_ambang_dan_biaya_oof.csv)

## Sel 42 · Kurva biaya, ambang, presisi dan recall

![biaya oof](../figures/02_biaya_oof.png)

![ambang rasio](../figures/02_ambang_rasio.png)

![presisi recall ambang](../figures/02_presisi_recall_ambang.png)

## Sel 44 · Pembekuan rekomendasi

```text
Peringkat AP OOF: {'XGB': 0.8910041056077692, 'RF': 0.8877312925787548, 'LR': 0.8873788305845984, 'DT': 0.864571409978357}
```

[Rekomendasi model berbasis oof](../tables/02_mod_08_rekomendasi_model_berbasis_oof.csv)

```text
Konfigurasi dibekukan: {'DT': {'model__min_samples_leaf': 20, 'model__max_depth': 8, 'model__criterion': 'gini'}, 'LR': {'model__C': np.float64(17.71884735480682), 'model__l1_ratio': 1, 'model__solver': 'liblinear'}, 'RF': {'model__n_estimators': 40, 'model__min_samples_leaf': 12, 'model__max_features': 0.7, 'model__max_depth': 5}, 'XGB': {'model__colsample_bytree': np.float64(0.719885823755426), 'model__learning_rate': np.float64(0.08050384505270129), 'model__max_depth': 2, 'model__n_estimators': 96, 'model__reg_lambda': 0.5, 'model__subsample': np.float64(0.8626406981655035)}}
```

## Sel 47 · Prediksi holdout dan ukuran klasifikasi

[Kinerja holdout dasar vs optimasi](../tables/02_mod_09_kinerja_holdout_dasar_vs_optimasi.csv)

[Biaya holdout 32 skenario](../tables/02_mod_10_biaya_holdout_32_skenario.csv)

![evaluasi holdout](../figures/02_evaluasi_holdout.png)

[Delta metrik holdout](../tables/02_mod_11_delta_metrik_holdout.csv)

## Sel 49 · Laporan klasifikasi dua kelas

[Laporan klasifikasi holdout](../tables/02_mod_12_laporan_klasifikasi_holdout.csv)

## Sel 51 · Verifikasi seri probabilitas

[Audit seri probabilitas holdout](../tables/02_mod_13_audit_seri_probabilitas_holdout.csv)

[Verifikasi f1 eksplisit vs predict](../tables/02_mod_14_verifikasi_f1_eksplisit_vs_predict.csv)

[Audit parameter](../tables/02_mod_15_audit_parameter.csv)

## Sel 53 · Matriks kebingungan

![matriks kebingungan](../figures/02_matriks_kebingungan.png)

## Sel 55 · Kurva ROC dan presisi–recall

![roc pr](../figures/02_roc_pr.png)

## Sel 57 · Perubahan biaya pada 16 pasangan model–rasio

![biaya holdout](../figures/02_biaya_holdout.png)

[Expected cost holdout 16 skenario](../tables/02_mod_16_expected_cost_holdout_16_skenario.csv)

## Sel 60 · Struktur pohon terpilih

![pohon tuning](../figures/02_pohon_tuning.png)

```text
0 angka__debt_to_income_ratio 1.4850000143051147 0.49999999999998657 8000 7999.9999999993315 [0.5 0.5]
1 kategori__primary_loan_purpose_Debt Refinancing / Gali Lubang 0.5 0.20028020047647221 4316 3124.56865608804 [0.88711742 0.11288258]
60 angka__num_active_lending_apps 4.5 0.37689675898426933 3684 4875.431343911434 [0.25190401 0.74809599]
Contoh daun aktual: 6 n: 2421 proporsi berbobot: [1. 0.] prediksi: 0
```

## Sel 62 · Kepentingan internal dan permutasi

[Permutation importance holdout](../tables/02_mod_17_permutation_importance_holdout.csv)

![kepentingan fitur](../figures/02_kepentingan_fitur.png)

## Sel 64 · Koefisien, satuan dan kontras kategori

[Koefisien odds ratio lr](../tables/02_mod_18_koefisien_odds_ratio_lr.csv)

![koefisien lr](../figures/02_koefisien_lr.png)

## Sel 67 · Manifest eksekusi

```text
Audit selesai. Jumlah debitur uji: 2000 Jumlah default aktual: 508
```

## Sel 69 · Seri probabilitas pada validasi baseline

[Audit seri baseline cv](../tables/02_mod_19_audit_seri_baseline_cv.csv)

## Sel 71 · Ketidakpastian selisih kinerja pada holdout

[Bootstrap ci95 selisih holdout](../tables/02_mod_20_bootstrap_ci95_selisih_holdout.csv)

## Sel 74 · 8. Analisis tambahan untuk menanggapi evaluasi penelitian

[Kalibrasi oof](../tables/kalibrasi_oof.csv)

## Sel 76 · 8.2 Sensitivitas biaya dan titik impas

[Sensitivitas oof](../tables/sensitivitas_oof.csv)

[Pilihan oof](../tables/pilihan_oof.csv)

[Impas oof](../tables/impas_oof.csv)

![sensitivitas ambang](../figures/02_sensitivitas_ambang.png)

## Sel 78 · 8.3 Evaluasi eksploratif pada 2.000 debitur uji

[Kalibrasi uji](../tables/kalibrasi_uji.csv)

[Reliabilitas uji](../tables/reliabilitas_uji.csv)

[Sensitivitas uji](../tables/sensitivitas_uji.csv)

[Impas uji](../tables/impas_uji.csv)

![reliabilitas uji](../figures/02_reliabilitas_uji.png)

## Sel 80 · 8.4 Kestabilan terhadap pengacakan

[Seed](../tables/seed.csv)

[Ringkasan seed](../tables/ringkasan_seed.csv)

## Sel 82 · 8.5 Perbandingan berpasangan dengan koreksi Holm

[Bootstrap holm](../tables/bootstrap_holm.csv)

## Sel 85 · 8.6 Rentang biaya yang mengubah pilihan model

[Interval ambang oof](../tables/interval_ambang_oof.csv)

[Interval model oof](../tables/interval_model_oof.csv)

![biaya minimum oof](../figures/02_biaya_minimum_oof.png)
