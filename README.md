# Model Comparison for IMDB Sentiment Analysis

## 1. SVM untuk IMDB: Baseline Cepat & Andal

### Hubungan dengan Data
Teks ulasan film di IMDB seringkali cukup panjang dan kaya kosakata. Representasinya menggunakan TF-IDF, yang menghasilkan data berdimensi tinggi dan sparse.

### Keunggulan SVM
- Mampu menangani ratusan ribu fitur (kata)
- Cepat dilatih
- Jarang overfitting

### Kapan Digunakan
- Ideal saat Anda butuh baseline cepat dan efisien untuk membandingkan model lain
- Cocok untuk skenario baseline atau sistem real-time sederhana

## 2. ANN untuk IMDB: Menangkap Pola Bahasa Kompleks

### Hubungan dengan Data
Bahasa dalam review film bisa ambigu dan non-linear, seperti:
> "The story was slow and boring, but the acting saved it."

### Keunggulan ANN
- Menangkap pola seperti ironi, kontras, atau struktur kalimat rumit
- Belajar interaksi antar kata secara non-linear
- Meskipun ANN sederhana hanya pakai TF-IDF sebagai input, ia tetap bisa belajar pola yang tidak bisa ditangkap SVM

### Kapan Digunakan
- Mendeteksi sentimen kompleks
- Kalimat ambigu
- Saat kualitas lebih diutamakan dari kecepatan

## 3. XGBoost untuk IMDB: Akurasi Tinggi + Kontrol Regularisasi

### Hubungan dengan Data
Review IMDB tidak selalu konsisten — kadang sangat positif, kadang sangat negatif, kadang campuran.

### Keunggulan XGBoost
- Belajar pola dari review-review ekstrem atau ambigu
- Mencegah overfitting walau datanya besar
- Menyediakan performa top-tier secara umum
- Sering menjadi juara di kompetisi NLP berbasis fitur manual (seperti TF-IDF)
- Kuat dalam menangani noise, outlier, dan fitur penting otomatis

### Kapan Digunakan
- Proyek produksi
- Saat akurasi tertinggi sangat dibutuhkan