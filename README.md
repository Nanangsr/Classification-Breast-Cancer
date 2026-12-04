# Klasifikasi Tumor Payudara: Audit dan Perbaikan Evaluasi

Klasifikasi tumor ganas vs jinak pada dataset Breast Cancer Wisconsin (Diagnostic), 569 sampel. Repo ini berisi dua versi:

| Notebook | Isi |
|---|---|
| `Projek_PDM.ipynb` | Versi 1, tugas mata kuliah. Dibiarkan apa adanya sebagai catatan. |
| `breast_cancer_v2.ipynb` | Versi 2: audit versi 1 dan evaluasi ulang tanpa kebocoran data. **Pakai versi ini.** |

## Kenapa ada versi 2
Versi 1 membuang outlier (aturan IQR) sebelum membagi data latih dan uji. Langkah itu membuang 171 dari 569 baris, termasuk **114 dari 212 kasus ganas** (hanya 46,2% tersisa). Model lalu diuji pada kasus ganas yang "mudah" saja, dan ROC-AUC dihitung dari label 0/1, bukan probabilitas.

## Hasil versi 2
Validasi silang berstrata 5-fold × 10 pengulangan pada semua data, 16 fitur, threshold 0,5:

| Model | ROC-AUC | Recall ganas | Presisi ganas | Akurasi |
|---|---|---|---|---|
| Regresi logistik | 0,992 ± 0,007 | 0,945 ± 0,035 | 0,983 ± 0,020 | 0,973 ± 0,015 |
| Random forest | 0,991 ± 0,006 | 0,932 ± 0,041 | 0,961 ± 0,028 | 0,960 ± 0,020 |
| KNN (k=5) | 0,983 ± 0,012 | 0,903 ± 0,044 | 0,966 ± 0,024 | 0,952 ± 0,018 |
| Decision tree (depth 3) | 0,937 ± 0,028 | 0,867 ± 0,051 | 0,910 ± 0,055 | 0,917 ± 0,025 |

Data uji yang disisihkan (114 sampel, 42 ganas), regresi logistik dengan threshold yang dipilih dari data latih: recall ganas 0,952 (2 kasus ganas terlewat), 1 alarm palsu, ROC-AUC 0,996, Brier score 0,023.

Odds ratio per 1 simpangan baku (interval bootstrap 95%) terbesar: `area_se` 12,5 (6,8–25,3), `area_mean` 10,4 (4,4–19,8), `concavity_mean` 4,9 (3,1–7,3).

## Menjalankan
```bash
pip install -r requirements.txt
jupyter notebook breast_cancer_v2.ipynb
```

## Keterbatasan
Dataset kecil dan historis dari satu institusi. Proyek ini latihan metodologi statistik, bukan alat diagnosis.

## Data
Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). *Breast Cancer Wisconsin (Diagnostic)*. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B — lisensi CC BY 4.0.
