# 🫀 Heart Attack Prediction - Kelompok 6

Proyek **Tugas Besar Data Mining** yang membangun sistem prediksi risiko serangan jantung menggunakan algoritma **Naive Bayes** dan **K-Means Clustering**, dilengkapi dengan dashboard interaktif berbasis Streamlit.

---

## 📋 Deskripsi Proyek

Sistem ini memprediksi risiko serangan jantung berdasarkan data medis dan gaya hidup masyarakat Indonesia. Dataset yang digunakan bersifat sintetis (1.000 sampel, 16 fitur prediktor) yang merepresentasikan kondisi kesehatan dengan mempertimbangkan faktor seperti usia, BMI, hipertensi, kolesterol, kebiasaan merokok, dan stres.

---

## 🗂️ Struktur Proyek

```
Heart Attack Prediction/
├── TUBES_HA.ipynb                          # Notebook analisis & pemodelan
├── app.py                                  # Aplikasi dashboard Streamlit
├── heart_attack_prediction_indonesia.csv   # Dataset
└── naive_bayes_heart_attack_model.pkl      # Model terlatih
```

---

## ⚙️ Metodologi

### 1. Data Understanding
- Dataset sintetis 1.000 sampel dengan 16 fitur prediktor dan 1 variabel target (`heart_attack`)
- Fitur mencakup data numerik (usia, BMI, jam tidur) dan kategorikal (jenis kelamin, wilayah, status merokok, dll.)
- Target ditentukan berdasarkan skor risiko dari kombinasi beberapa faktor kesehatan

### 2. Data Preparation
- **Data Cleaning**: penghapusan duplikat, imputasi nilai kosong
- **Data Balancing**: Random Undersampling untuk menyeimbangkan distribusi kelas
- **Data Reduction**: PCA (Principal Component Analysis) untuk reduksi dimensi
- **Data Transformation**: MinMaxScaler untuk normalisasi, LabelEncoder untuk fitur kategorikal

### 3. Modeling
- **K-Means Clustering**: pengelompokan berdasarkan fitur gaya hidup (6 fitur) untuk menemukan pola risiko
- **Naive Bayes (Gaussian NB)**: klasifikasi utama untuk prediksi serangan jantung

### 4. Evaluasi Model

| Metrik | Nilai |
|--------|-------|
| Accuracy | 0.715 |
| Precision | 0.650 |
| Recall | 0.610 |
| F1-Score | 0.630 |
| ROC AUC | 0.720 |

---

## 🚀 Cara Menjalankan Aplikasi

### Prasyarat
Pastikan sudah menginstall Python 3.8+ dan dependencies berikut:

```bash
pip install streamlit pandas numpy scikit-learn matplotlib seaborn
```

### Menjalankan Dashboard
```bash
streamlit run app.py
```

Aplikasi akan terbuka di browser pada `http://localhost:8501`.

---

## 📊 Fitur Aplikasi

- **Dashboard Performa Model** — menampilkan metrik evaluasi (Accuracy, Precision, Recall, F1, ROC AUC)
- **Visualisasi** — ROC Curve, Confusion Matrix, Feature Importance
- **Form Prediksi** — input data pasien untuk mendapatkan prediksi risiko secara real-time
- **Gauge Chart** — visualisasi tingkat risiko (Rendah / Sedang / Tinggi)
- **Faktor Risiko** — deteksi dan tampilkan faktor risiko yang teridentifikasi

---

## 🔬 Fitur Input Prediksi

| Kategori | Fitur |
|----------|-------|
| Data Demografis | Umur, Jenis Kelamin, Wilayah, Tingkat Pendapatan |
| Riwayat Medis | Hipertensi, Penyakit Jantung, Tekanan Darah, Kolesterol |
| Gaya Hidup | Status Merokok, Konsumsi Alkohol, Aktivitas Fisik, Kebiasaan Makan |
| Data Fisik & Lingkungan | BMI, Jam Tidur, Tingkat Stres, Paparan Polusi Udara |

---

## ⚠️ Disclaimer

Aplikasi ini dibuat untuk tujuan **demonstrasi dan edukasi** dalam mata kuliah Data Mining. Hasil prediksi **tidak menggantikan diagnosis medis profesional**. Selalu konsultasikan kondisi kesehatan dengan dokter yang kompeten.

---

## 👥 Tim

**Kelompok 6** — Tugas Besar Data Mining
