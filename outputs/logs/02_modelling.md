# Modelling

## Sel 4

```text
Latih: 8000 Uji disimpan: 2000 Default latih: 2030
```

## Sel 7

```text
LogisticRegression(class_weight='balanced', max_iter=2000, random_state=42)
```

## Sel 10

```text
DecisionTreeClassifier(class_weight='balanced', random_state=42)
```

## Sel 13

```text
RandomForestClassifier(class_weight='balanced', n_jobs=1, random_state=42)
```

## Sel 16

```text
{'objective': 'binary:logistic', 'base_score': None, 'booster': None, 'colsample_bylevel': None, 'colsample_bynode': None, 'colsample_bytree': None, 'device': None, 'eval_metric': 'logloss', 'gamma': None, 'grow_policy': None, 'interaction_constraints': None, 'learning_rate': None, 'max_bin': None, 'max_cat_threshold': None, 'max_cat_to_onehot': None, 'max_delta_step': None, 'max_depth': None, 'max_leaves': None, 'min_child_weight': None, 'monotone_constraints': None, 'multi_strategy': None, 'n_jobs': 1, 'num_parallel_tree': None, 'random_state': 42, 'reg_alpha': None, 'reg_lambda': None, 'sampling_method': None, 'scale_pos_weight': None, 'subsample': None, 'tree_method': 'hist', 'validate_parameters': None, 'verbosity': None}
```

## Sel 19

```text
Bobot latih per kelas: {0: 0.6700167504187605, 1: 1.9704433497536946}
Bobot positif XGBoost: 2.9408866995073892
```

## Sel 23

[02_mod_01_kinerja_baseline_5fold_cv.csv](../tables/02_mod_01_kinerja_baseline_5fold_cv.csv)

## Sel 26

![02_baseline_cv](../figures/02_baseline_cv.png)

## Sel 29

```text
Metrik seleksi: AP. Skor tambahan: ['AP', 'ROC', 'F1', 'seri', 'beda', 'F1_eksplisit']
```

## Sel 32

[02_mod_02_hasil_randomized_search_cv.csv](../tables/02_mod_02_hasil_randomized_search_cv.csv)

## Sel 35

[02_mod_03_hiperparameter_terpilih.csv](../tables/02_mod_03_hiperparameter_terpilih.csv)

```text
RF bootstrap, min_samples_split: True 2
```

## Sel 38

![02_gap_AP](../figures/02_gap_AP.png)

[02_mod_04_perubahan_skor_dan_gap_ap.csv](../tables/02_mod_04_perubahan_skor_dan_gap_ap.csv)

## Sel 42

[02_mod_05_metrik_oof.csv](../tables/02_mod_05_metrik_oof.csv)

[02_mod_06_ringkasan_ap_oof_nested_cv.csv](../tables/02_mod_06_ringkasan_ap_oof_nested_cv.csv)

## Sel 45

```text
Jumlah kandidat: 1001 Rasio FN:FP: [1, 2, 5, 10]
```

## Sel 48

[02_mod_07_ambang_dan_biaya_oof.csv](../tables/02_mod_07_ambang_dan_biaya_oof.csv)

## Sel 51

![02_biaya_oof](../figures/02_biaya_oof.png)

![02_ambang_rasio](../figures/02_ambang_rasio.png)

![02_presisi_recall_ambang](../figures/02_presisi_recall_ambang.png)

## Sel 54

```text
Peringkat AP OOF: {'XGB': 0.8907502678449003, 'RF': 0.8877312925787548, 'LR': 0.8873788305845984, 'DT': 0.864571409978357}
```

[02_mod_08_rekomendasi_model_berbasis_oof.csv](../tables/02_mod_08_rekomendasi_model_berbasis_oof.csv)

```text
Konfigurasi dibekukan: {'DT': {'model__min_samples_leaf': 20, 'model__max_depth': 8, 'model__criterion': 'gini'}, 'LR': {'model__C': np.float64(17.71884735480682), 'model__l1_ratio': 1, 'model__solver': 'liblinear'}, 'RF': {'model__n_estimators': 40, 'model__min_samples_leaf': 12, 'model__max_features': 0.7, 'model__max_depth': 5}, 'XGB': {'model__colsample_bytree': np.float64(0.719885823755426), 'model__learning_rate': np.float64(0.08050384505270129), 'model__max_depth': 2, 'model__n_estimators': 96, 'model__reg_lambda': 0.5, 'model__subsample': np.float64(0.8626406981655035)}}
```

## Sel 58

[02_mod_09_kinerja_holdout_dasar_vs_optimasi.csv](../tables/02_mod_09_kinerja_holdout_dasar_vs_optimasi.csv)

[02_mod_10_biaya_holdout_32_skenario.csv](../tables/02_mod_10_biaya_holdout_32_skenario.csv)

![02_evaluasi_holdout](../figures/02_evaluasi_holdout.png)

[02_mod_11_delta_metrik_holdout.csv](../tables/02_mod_11_delta_metrik_holdout.csv)

## Sel 61

[02_mod_12_laporan_klasifikasi_holdout.csv](../tables/02_mod_12_laporan_klasifikasi_holdout.csv)

## Sel 64

[02_mod_13_audit_seri_probabilitas_holdout.csv](../tables/02_mod_13_audit_seri_probabilitas_holdout.csv)

[02_mod_14_verifikasi_f1_eksplisit_vs_predict.csv](../tables/02_mod_14_verifikasi_f1_eksplisit_vs_predict.csv)

[02_mod_15_audit_parameter.csv](../tables/02_mod_15_audit_parameter.csv)

## Sel 67

![02_matriks_kebingungan](../figures/02_matriks_kebingungan.png)

## Sel 70

![02_roc_pr](../figures/02_roc_pr.png)

## Sel 73

![02_biaya_holdout](../figures/02_biaya_holdout.png)

[02_mod_16_expected_cost_holdout_16_skenario.csv](../tables/02_mod_16_expected_cost_holdout_16_skenario.csv)

## Sel 77

![02_pohon_tuning](../figures/02_pohon_tuning.png)

```text
0 angka__debt_to_income_ratio 1.4850000143051147 0.49999999999998657 8000 7999.9999999993315 [0.5 0.5]
1 kategori__primary_loan_purpose_Debt Refinancing / Gali Lubang 0.5 0.20028020047647221 4316 3124.56865608804 [0.88711742 0.11288258]
60 angka__num_active_lending_apps 4.5 0.37689675898426933 3684 4875.431343911434 [0.25190401 0.74809599]
Contoh daun aktual: 6 n: 2421 proporsi berbobot: [1. 0.] prediksi: 0
```

## Sel 80

[02_mod_17_permutation_importance_holdout.csv](../tables/02_mod_17_permutation_importance_holdout.csv)

![02_kepentingan_fitur](../figures/02_kepentingan_fitur.png)

## Sel 83

[02_mod_18_koefisien_odds_ratio_lr.csv](../tables/02_mod_18_koefisien_odds_ratio_lr.csv)

![02_koefisien_lr](../figures/02_koefisien_lr.png)

## Sel 87

```text
Audit selesai. Jumlah debitur uji: 2000 Jumlah default aktual: 508
```

## Sel 90

[02_mod_19_audit_seri_baseline_cv.csv](../tables/02_mod_19_audit_seri_baseline_cv.csv)

## Sel 93

[02_mod_20_bootstrap_ci95_selisih_holdout.csv](../tables/02_mod_20_bootstrap_ci95_selisih_holdout.csv)
