# Eksperimen Klasifikasi Citra: CNN from Scratch vs Transfer Learning

Repositori ini berisi implementasi, eksperimen, dan analisis perbandingan antara arsitektur Convolutional Neural Network (CNN) yang dibangun dari awal (_from scratch_) dengan model _Transfer Learning_ (MobileNetV2) untuk tugas klasifikasi citra dua kelas.

Proyek ini disusun untuk memenuhi Tugas Individu Pembelajaran Mesin.

**Penulis:** Suryatama Widyadhana
**Kelas:** A2

---

## 📁 Struktur Repositori

Struktur direktori repositori ini mengikuti standar ketentuan tugas:

- `/dataset`: Berisi informasi dan tautan sumber dataset.
- `/notebook`: Berisi file `cnn_vs_transfer_learning.ipynb` yang mencakup source code eksperimen lengkap.
- `/report`: Berisi laporan analisis komprehensif berformat PDF.
- `README.md`: Dokumentasi repositori ini.
- `requirements.txt`: Daftar dependensi library Python.

---

## 📊 Dataset yang Digunakan

Eksperimen ini menggunakan dua dataset berbeda:

1. **CNN from Scratch (CIFAR-10):** Difilter menjadi 2 kelas dengan ukuran 32x32 piksel.
2. **Transfer Learning (Cats vs Dogs):** Diunduh dari server publik TensorFlow, di-resize menjadi 160x160 piksel.

**Proporsi Pembagian Data:** 70% Training, 15% Validation, dan 15% Testing.

---

## 🚀 Cara Menjalankan Proyek

1. Install semua library yang dibutuhkan menggunakan perintah: `pip install -r requirements.txt`.
2. Buka dan jalankan file `cnn_vs_transfer_learning.ipynb` yang berada di dalam folder `/notebook` menggunakan Jupyter Notebook atau Google Colab secara berurutan (_Run All_). Kode sudah mencakup proses pengunduhan dataset otomatis, training, hingga visualisasi hasil.
