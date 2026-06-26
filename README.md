# FoodGuard AI: Early Warning System Ketahanan Pangan Nasional Berbasis Machine Learning

## 📋 Deskripsi Proyek

FoodGuard AI adalah sistem peringatan dini (early warning system) untuk ketahanan pangan nasional yang menggunakan machine learning untuk memprediksi harga komoditas pangan dan menganalisis risiko ketahanan pangan di berbagai provinsi di Indonesia.

---

## 🎯 Tujuan Penelitian

Mengembangkan sistem yang dapat:
- Memprediksi harga komoditas pangan dengan akurat
- Mengidentifikasi potensi kenaikan harga dan inflasi pangan
- Mendeteksi risiko kekurangan komoditas
- Memberikan peringatan dini untuk daerah rawan pangan
- Menghitung Risk Score dan Food Security Index per provinsi

---

## 📊 Dataset

Dataset yang digunakan dalam penelitian ini berasal dari berbagai sumber dan mencakup:

- **Harga Komoditas Pangan** (`harga_clean.csv`)
- **Inflasi** (`inflasi_clean.csv`)
- **Konsumsi Pangan** (`konsumsi_clean.csv`)
- **Neraca Bahan Makanan** (`nbm_clean.csv`)
- **Data Komoditas** (`komoditas_clean.csv`)

### Kolom Data
- Tanggal
- Provinsi
- Komoditas
- Harga
- Inflasi
- Konsumsi
- Neraca

---

## 🔄 Metodologi Penelitian

Penelitian ini terbagi menjadi dua bagian utama:

### **Bagian A: Machine Learning Pipeline**
Fokus pada pengembangan model prediksi harga komoditas pangan.

### **Bagian B: Early Warning System**
Fokus pada analisis risiko dan sistem peringatan dini ketahanan pangan.

---

## 🚀 Pipeline FoodGuard AI

### **1. Data Collection (Pengumpulan Data)**

Mengumpulkan dataset dari berbagai sumber yang mencakup data harga komoditas pangan, inflasi, konsumsi pangan, dan neraca bahan makanan.

**Output:** Dataset mentah

---

### **2. Data Integration**

Menggabungkan data dari berbagai sumber menjadi satu dataset terintegrasi.

**Tahapan:**
- Merge dataset dari berbagai sumber
- Menyamakan format tanggal
- Menyamakan nama provinsi
- Menyamakan nama komoditas

**Output:** Dataset terintegrasi

---

### **3. Data Preprocessing**

Membersihkan dan mempersiapkan data untuk analisis lebih lanjut.

**Tahapan:**
- Menangani missing value
- Menghapus duplikat
- Mengubah format tanggal
- Mengurutkan data berdasarkan: Provinsi → Komoditas → Tanggal
- Menghapus data yang tidak valid

**Output:** Dataset bersih

---

### **4. Exploratory Data Analysis (EDA)**

Melakukan analisis data untuk memahami pola dan karakteristik dataset.

**Yang dilakukan:**

**Statistik Deskriptif:**
- Mean
- Median
- Standar deviasi

**Visualisasi:**
- Tren harga
- Tren inflasi
- Tren konsumsi

**Analisis Korelasi:**
- Hubungan antara Harga ↔ Inflasi
- Hubungan antara Harga ↔ Konsumsi
- Hubungan antara Harga ↔ Neraca

**Output:** Insight awal (misalnya: inflasi mempunyai korelasi positif terhadap harga)

---

### **5. Feature Engineering** ⭐

Tahapan paling penting dalam membangun model yang akurat.

**Ekstraksi Fitur dari Tanggal:**
- Tahun
- Bulan
- Quarter

**Lag Features dari Harga:**
- Lag_1 (harga 1 bulan sebelumnya)
- Lag_2 (harga 2 bulan sebelumnya)
- Lag_3 (harga 3 bulan sebelumnya)
- Lag_6 (harga 6 bulan sebelumnya)
- Lag_12 (harga 12 bulan sebelumnya)

**Moving Average dari Harga:**
- MA_3 (rata-rata 3 bulan)
- MA_6 (rata-rata 6 bulan)

**Encoding:**
- Provinsi → numerik
- Komoditas → numerik

**Output:** Dataset siap training

---

### **6. Feature Selection**

Menentukan fitur-fitur yang akan digunakan dalam model.

**Fitur yang Dipilih:**
- Provinsi
- Komoditas
- Inflasi
- Konsumsi
- Neraca
- Tahun
- Bulan
- Lag_1, Lag_3, Lag_6, Lag_12
- MA_3, MA_6

**Target:** Harga

---

### **7. Train-Test Split**

Membagi data menjadi data training dan testing dengan mempertimbangkan sifat time series.

**Strategi:**
```
2021 → 2022 → 2023 → 2024  ➜  Training
2025  ➜  Testing
```

**Catatan:** Tidak menggunakan random split karena data bersifat time series.

---

### **8. Model Development**

Melatih tiga model machine learning untuk prediksi harga.

**Model yang Digunakan:**
- XGBoost
- LightGBM
- CatBoost

Ketiga model menggunakan dataset yang sama sehingga hasilnya dapat dibandingkan secara adil.

---

### **9. Hyperparameter Tuning**

Mencari parameter terbaik untuk setiap model menggunakan teknik optimasi.

**Metode:**
- RandomizedSearchCV
- GridSearchCV

---

### **10. Model Evaluation**

Mengevaluasi performa model menggunakan berbagai metrik.

**Metrik Evaluasi:**
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error)
- R² (R-squared)

**Perbandingan Model:**

| Model      | MAE | RMSE | MAPE | R² |
|------------|-----|------|------|----|
| XGBoost    |     |      |      |    |
| LightGBM   |     |      |      |    |
| CatBoost   |     |      |      |    |

**Output:** Model terbaik dipilih berdasarkan metrik evaluasi

---

### **11. Forecasting**

Menggunakan model terbaik untuk memprediksi harga di masa depan.

**Periode Prediksi:**
- 1 bulan ke depan
- 3 bulan ke depan
- 6 bulan ke depan

**Output:** Prediksi harga komoditas pangan

---

### **12. Early Warning Analysis**

Tahapan yang membedakan FoodGuard AI dengan sistem prediksi harga biasa.

**Analisis yang Dilakukan:**

#### **a) Potensi Kenaikan Harga**
- Kategori: Naik >10% → **High Risk**

#### **b) Potensi Inflasi Pangan**
- Berdasarkan: Prediksi harga + Data inflasi

#### **c) Risiko Kekurangan Komoditas**
- Berdasarkan: Neraca + Konsumsi + Prediksi harga

#### **d) Daerah Rawan**
- Ranking provinsi berdasarkan tingkat risiko

#### **e) Risk Score**
- Skor risiko: 0 → 100
- Semakin tinggi skor → Semakin berisiko

#### **f) Food Security Index**
- Indeks ketahanan pangan setiap provinsi
- Menggambarkan kondisi ketahanan pangan secara komprehensif

---

### **13. Dashboard**

Visualisasi hasil analisis dalam dashboard interaktif.

**Komponen Dashboard:**
- Prediksi Harga
- Risk Score per Provinsi
- Food Security Index
- Daerah Rawan Pangan
- Tren Harga
- Tren Inflasi
- Analisis Korelasi

---

## 📈 Flowchart Metodologi

```
Pengumpulan Data
      │
      ▼
Integrasi Data
      │
      ▼
Preprocessing
      │
      ▼
Exploratory Data Analysis
      │
      ▼
Feature Engineering
      │
      ▼
Feature Selection
      │
      ▼
Train-Test Split
      │
      ▼
Training Model (XGBoost, LightGBM, CatBoost)
      │
      ▼
Hyperparameter Tuning
      │
      ▼
Evaluasi Model
      │
      ▼
Prediksi Harga
      │
      ▼
Early Warning Analysis
      ├── Potensi Kenaikan Harga
      ├── Potensi Inflasi Pangan
      ├── Risiko Kekurangan Komoditas
      ├── Daerah Rawan
      ├── Risk Score
      └── Food Security Index
      │
      ▼
Dashboard Nasional
```

---

## 🔍 Struktur Laporan

### **Bagian A: Machine Learning**
1. Data Preprocessing
2. Feature Engineering
3. Training XGBoost, LightGBM, CatBoost
4. Evaluasi Model
5. Prediksi Harga

### **Bagian B: Early Warning System**
1. Perhitungan Risk Score
2. Perhitungan Food Security Index
3. Penentuan Daerah Rawan
4. Dashboard

---

## 💡 Kontribusi Penelitian

Penelitian ini memberikan kontribusi dengan:
- Mengintegrasikan machine learning untuk prediksi harga pangan yang akurat
- Mengembangkan sistem peringatan dini yang komprehensif
- Menyediakan Risk Score dan Food Security Index untuk setiap provinsi
- Membantu pengambil keputusan dalam mengantisipasi krisis pangan

---

## 📁 Struktur Direktori

```
fiks/
│
├── dataset/
│   ├── harga_clean.csv
│   ├── inflasi_clean.csv
│   ├── konsumsi_clean.csv
│   ├── nbm_clean.csv
│   ├── komoditas_clean.csv
│   ├── dataset_feature_engineering.csv
│   └── dataset_final.csv
│
├── eda.ipynb
└── README.md
```

---

## 👥 Tim Peneliti

**Satria Data**
*Semester 6*

---

## 📝 Catatan

Alur metodologi ini konsisten dengan judul **"FoodGuard AI: Early Warning System Ketahanan Pangan Nasional Berbasis Machine Learning"** dan dirancang untuk memudahkan penjelasan saat seminar maupun sidang.

---

## 📅 Timeline Penelitian

_(Disesuaikan dengan jadwal penelitian)_

---

**© 2025 FoodGuard AI Project**
