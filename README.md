# Klasifikasi Status Gizi Balita Berdasarkan Data Antropometri Menggunakan KNN, Decision Tree, dan AdaBoost

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/edginasyafa273/PROJEK-PENGENALAN-POLA-/blob/main/PROJEK_PENGENALAN_POLA.ipynb)

> **Mata Kuliah:** Pengenalan Pola  
> **Dosen Pengampu:** Ucky Pradestha Novettralita S.Pd., M.Kom.

## Anggota Kelompok

| Nama | NIM |
| --- | --- |
| Melysa Ayu Wulan Sari | H1D024013 |
| Nindya Alif Romland | H1D024031 |
| Cut Alzena Rency Fadania | H1D024037 |
| Edgina Syafa Ayu Wicaksono | H1D024046 |

## Ringkasan Proyek

Proyek ini mengklasifikasikan status gizi balita (4 kelas: `normal`, `stunted`, `severely stunted`, `tinggi`) berdasarkan data antropometri (`Umur (bulan)`, `Jenis Kelamin`, `Tinggi Badan (cm)`) pada **120.999 data** (split 80:20). Preprocessing menggunakan `StandardScaler`, `OrdinalEncoder`, dan `SMOTENC` di dalam pipeline, lalu dievaluasi dengan **5-Fold Stratified Cross-Validation** dan data testing untuk tiga algoritma: **KNN**, **Decision Tree**, dan **AdaBoost**.

## Hasil Evaluasi Data Testing

| Model | Accuracy | Precision (Macro) | Recall (Macro) | F1 (Macro) |
| --- | :---: | :---: | :---: | :---: |
| **AdaBoost** | 0.9992 | 0.9988 | 0.9987 | 0.9988 |
| **Decision Tree** | 0.9989 | 0.9985 | 0.9983 | 0.9984 |
| **KNN** | 0.9982 | 0.9968 | 0.9983 | 0.9976 |

## File Utama

- [`PROJEK_PENGENALAN_POLA.ipynb`](PROJEK_PENGENALAN_POLA.ipynb): Notebook klasifikasi & evaluasi model (Cross Validation, Confusion Matrix, Perbandingan Model, Feature Importance, dan Fungsi Prediksi).
