# Audit data

[Buka notebook](../../notebooks/01_Audit_Data.ipynb)

## Sel 4 · Konfigurasi analisis

```text
3.11.15 (main, Mar 24 2026, 22:57:51) [MSC v.1944 64 bit (AMD64)]
{'pandas': '3.1.2', 'numpy': '2.4.6', 'scikit-learn': '1.8.0', 'matplotlib': '3.11.2', 'seaborn': '0.13.2'}
```

## Sel 7 · Memuat data sumber

```text
(10000, 26)
```

[Sampel data awal](../tables/01_de_01_sampel_data_awal.csv)

## Sel 10 · Struktur dan penggunaan memori

```text
<class 'pandas.DataFrame'>
RangeIndex: 10000 entries, 0 to 9999
Data columns (total 26 columns):
 #   Column                              Non-Null Count  Dtype
---  ------                              --------------  -----
 0   borrower_id                         10000 non-null  str
 1   age                                 10000 non-null  int64
 2   gender                              10000 non-null  str
 3   province                            10000 non-null  str
 4   education_level                     10000 non-null  str
 5   employment_status                   10000 non-null  str
 6   monthly_income_idr                  10000 non-null  int64
 7   regional_minimum_wage_umr_idr       10000 non-null  int64
 8   num_active_lending_apps             10000 non-null  int64
 9   total_loan_outstanding_idr          10000 non-null  int64
 10  credit_limit_granted_idr            10000 non-null  int64
 11  loan_tenor_months                   10000 non-null  int64
 12  daily_interest_rate_pct             10000 non-null  float64
 13  primary_loan_purpose                10000 non-null  str
 14  debt_to_income_ratio                10000 non-null  float64
 15  income_to_umr_ratio                 10000 non-null  float64
 16  credit_limit_utilization_ratio      10000 non-null  float64
 17  monthly_installment_estimate_idr    10000 non-null  float64
 18  debt_service_ratio                  10000 non-null  float64
 19  disposable_income_after_debt_idr    10000 non-null  float64
 20  days_past_due                       10000 non-null  int64
 21  financial_distress_index            10000 non-null  float64
 22  twp90_default_status                10000 non-null  str
 23  primary_default_root_cause          10000 non-null  str
 24  cot_financial_psychology_rationale  10000 non-null  str
 25  confidence_score                    10000 non-null  float64
dtypes: float64(9), int64(8), str(9)
memory usage: 15.5 MB
```

## Sel 13 · Kamus dan fungsi tiap variabel

[Kamus variabel](../tables/01_de_02_kamus_variabel.csv)

## Sel 17 · Kelengkapan data

[Audit kelengkapan data](../tables/01_de_03_audit_kelengkapan_data.csv)

## Sel 20 · Duplikasi dan identitas

```text
Duplikasi baris: 0 ID unik: 10000 ID berulang: 0
```

## Sel 23 · Domain numerik dan label kategorik

```text
employment_status ['Civil Servant / BUMN', 'Digital Freelancer / Creator', 'Entry-Level / Jobseeker', 'Formal Private Employee', 'Gig Worker / Ojol', 'Micro-Entrepreneur / UMKM']
primary_loan_purpose ['Daily Living & Emergency Buffer', 'Debt Refinancing / Gali Lubang', 'Gadget & Electronics Paylater', 'Lifestyle, Concert & FOMO Travel', 'Micro-Business Working Capital', 'Online Gambling / Speculative Trading']
twp90_default_status ['Current-Performing', 'Default-Macet-TWP90', 'Doubtful-DPD61-90', 'Special-Mention-DPD1-30', 'Substandard-DPD31-60']
duplikat baris                 0
duplikat ID                    0
numerik takhingga              0
usia di luar 18–35             0
pendapatan nonpositif          0
saldo negatif                  0
jumlah aplikasi tidak valid    0
dtype: int64
```

## Sel 26 · Rekonsiliasi DTI

```text
Residu absolut DTI count    10000.000000
mean         0.002493
std          0.001450
min          0.000000
25%          0.001250
50%          0.002482
75%          0.003747
max          0.005000
dtype: float64 Di luar toleransi: 0
```

## Sel 29 · Audit kebocoran target

[Audit kebocoran dpd vs status](../tables/01_de_04_audit_kebocoran_dpd_vs_status.csv)

```text
Kesesuaian DPD > 90: 1.0
```

## Sel 33 · Indikator default dan distribusi label

```text
Ketidaksesuaian lima status: 0
Ketidaksesuaian biner: 0
```

![status](../figures/01_status.png)

[Distribusi target default](../tables/01_de_05_distribusi_target_default.csv)

## Sel 36 · Seleksi tujuh prediktor

```text
['age', 'monthly_income_idr', 'num_active_lending_apps', 'total_loan_outstanding_idr', 'debt_to_income_ratio', 'employment_status', 'primary_loan_purpose', 'target_default'] (10000, 8)
```

## Sel 39 · Partisi debitur berstrata

[Komposisi split latih uji](../tables/01_de_06_komposisi_split_latih_uji.csv)

[Proporsi split latih uji](../tables/01_de_07_proporsi_split_latih_uji.csv)

## Sel 43 · Statistika deskriptif numerik

[Statistika deskriptif numerik latih](../tables/01_de_08_statistika_deskriptif_numerik_latih.csv)

## Sel 46 · Frekuensi pekerjaan dan tujuan pinjaman

[Frekuensi status pekerjaan](../tables/01_de_09_frekuensi_status_pekerjaan.csv)

[Frekuensi tujuan pinjaman](../tables/01_de_10_frekuensi_tujuan_pinjaman.csv)

![frekuensi kategori](../figures/01_frekuensi_kategori.png)

## Sel 49 · Distribusi numerik per kelas

![distribusi latih](../figures/01_distribusi_latih.png)

## Sel 52 · Kuartil dan nilai ekstrem

![kuartil latih](../figures/01_kuartil_latih.png)

## Sel 55 · Hubungan bivariat dengan status kredit

```text
age median per kelas {0: 26.0, 1: 26.0}
monthly_income_idr median per kelas {0: 5295000.0, 1: 5280000.0}
num_active_lending_apps median per kelas {0: 3.0, 1: 6.0}
total_loan_outstanding_idr median per kelas {0: 6020000.0, 1: 12670000.0}
debt_to_income_ratio median per kelas {0: 1.16, 1: 2.43}
```

[Proporsi default status pekerjaan](../tables/01_de_11_proporsi_default_status_pekerjaan.csv)

[Proporsi default tujuan pinjaman](../tables/01_de_12_proporsi_default_tujuan_pinjaman.csv)

![proporsi kategori](../figures/01_proporsi_kategori.png)

## Sel 58 · Korelasi prediktor numerik

![korelasi](../figures/01_korelasi.png)

## Sel 61 · Ketidakseimbangan kelas

```text
Rasio kelas negatif terhadap positif: 2.9408866995073892
```

## Sel 65 · Penyimpanan dan validasi baca ulang

```text
Verifikasi baca ulang berhasil untuk kedua berkas.
```

## Sel 69 · 8. Audit tambahan atas data sumber

[Audit sumber](../tables/audit_sumber.csv)

```text
SHA-256 sumber f35791ee961a404eb6dda0187a1864c4dbd344df82be7728d5222fc7418b8463
```

## Sel 71 · 8.2 Profil berulang, nilai ekstrem dan pembulatan

[Profil](../tables/profil.csv)

[Sebaran](../tables/sebaran.csv)
