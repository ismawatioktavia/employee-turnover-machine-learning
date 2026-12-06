# EMPLOYEE TURNOVER PREDICTION USING MACHINE LEARNING

## Informasi Penelitian

Repository ini dibuat sebagai bagian dari dokumentasi penelitian Tugas Akhir untuk memenuhi persyaratan penyelesaian studi di Universitas Pelita Harapan.

**Judul Tugas Akhir:**

PERBANDINGAN KINERJA MODEL MACHINE LEARNING UNTUK PREDIKSI TURNOVER KARYAWAN DENGAN INTERPRETASI MODEL BERBASIS EXPLAINABLE AI

**Identitas Peneliti:**
- Nama: Ismawati Oktavia
- NIM: 01088240002
- Program Studi: Sistem Informasi
- Fakultas: Fakultas Akal Imitasi dan Robotika
- Universitas: Universitas Pelita Harapan
- Tahun Akademik: 2026

**Dosen Pembimbing:**
- Pembimbing I: Calandra Alencia Haryani, S.E., S.SI., M.TI.
- Pembimbing II: Hery, S.Kom., M.MSI.

## Deskripsi Penelitian

Penelitian ini bertujuan membandingkan kinerja enam algoritma machine learning untuk memprediksi actual employee turnover serta menginterpretasikan kontribusi fitur menggunakan pendekatan Explainable Artificial Intelligence (XAI), khususnya SHAP.

Algoritma yang digunakan meliputi:
1. Logistic Regression
2. Random Forest
3. Support Vector Machine (SVM)
4. XGBoost
5. LightGBM
6. CatBoost

Penelitian juga mengevaluasi penerapan stacking ensemble dan melakukan validasi eksternal menggunakan data survei terhadap 169 responden di Indonesia.

## Struktur Repository

### 1. Dataset
Berisi dataset yang digunakan dalam penelitian, meliputi:
- Empat dataset sintetis.
- Satu dataset riil dari Arab Saudi.
- Dataset sebelum preprocessing.
- Dataset setelah preprocessing.
- Data survei validasi eksternal Indonesia.

### 2. Google Colab Notebooks
Berisi dua notebook utama:
- `1.Synthetics_Dataset_Modeling.ipynb`: proses pengolahan dan pemodelan menggunakan dataset sintetis.
- `2.Saudi_Arabia_Dataset_Modeling.ipynb`: proses pengolahan dan pemodelan menggunakan dataset riil Arab Saudi.

### 3. Metodologi

Penelitian menggunakan pendekatan kuantitatif dengan tahapan Cross-Industry Standard Process for Data Mining (CRISP-DM).

## Tools and Libraries

- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- SHAP
- Matplotlib
- Seaborn

## Tujuan Repository

Repository ini disediakan untuk mendokumentasikan dataset, kode pemodelan, dan proses analisis yang digunakan dalam penelitian Tugas Akhir.
