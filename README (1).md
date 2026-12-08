<div align="center">

# 🤖 Machine Learning

Kumpulan kode, eksperimen, dan latihan mata kuliah **Machine Learning** (Semester 3)
dalam bentuk Jupyter Notebook.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)

</div>

---

## 📖 Tentang Repository

Repository ini berisi hasil belajar saya di mata kuliah Machine Learning, mulai dari dasar statistik dan probabilitas, model regresi, klasifikasi, sampai clustering. Setiap notebook memuat kode Python, pengolahan data, visualisasi, dan analisis hasil model.

Materi dibagi menjadi dua jenis:

- **Praktikum**: latihan langsung di kelas, dikerjakan bertahap dari konsep sampai implementasi.
- **Mandiri**: tugas yang dikerjakan sendiri untuk memperdalam materi.

## 🧠 Materi yang Dibahas

| Topik | Yang Dipelajari |
|-------|-----------------|
| **Statistik & Probabilitas** | Dasar statistik deskriptif, distribusi data, dan probabilitas sebagai fondasi ML |
| **Regresi Linear** | Memprediksi nilai kontinu, evaluasi model (MSE, RMSE, R²) |
| **Regresi Logistik** | Klasifikasi biner, probabilitas kelas, confusion matrix |
| **Decision Tree** | Model klasifikasi berbasis aturan pohon keputusan |
| **Random Forest** | Ensemble dari banyak decision tree untuk hasil yang lebih stabil |
| **Support Vector Machine (SVM)** | Klasifikasi dengan hyperplane dan kernel |
| **Naive Bayes** | Klasifikasi probabilistik berdasarkan teorema Bayes |
| **K-Nearest Neighbors (KNN)** | Klasifikasi berdasarkan kedekatan data (jarak) |
| **K-Means** | Clustering data tanpa label (unsupervised learning) |
| **Artificial Neural Network (ANN)** | Jaringan saraf tiruan: layer, bobot, fungsi aktivasi, dan proses pelatihan (backpropagation) |

## 🔄 Alur Kerja di Setiap Notebook

1. Memuat dan melihat data (*data loading & exploration*)
2. Pembersihan dan persiapan data (*preprocessing*)
3. Membagi data latih dan data uji
4. Melatih model
5. Evaluasi dan visualisasi hasil
6. Analisis dan kesimpulan

## 📂 Struktur Konten

```
machine_learning/
├── Praktikum 01 – 13   → latihan praktikum (dasar sampai clustering dan neural network)
├── Mandiri 02 – 13     → tugas mandiri (statistik, regresi, tree, SVM, Naive Bayes, ANN)
└── README.md
```

Nama file mengikuti pola `Praktikum<nomor>_<topik>.ipynb` dan `Mandiri<nomor>_<topik>.ipynb`, contoh: `Praktikum13_Artificial_Neural_Network.ipynb` dan `Mandiri13_Artificial_Neural_Network.ipynb`.

## 🛠️ Teknologi

- **Python 3**
- **Jupyter Notebook / Google Colab**
- **NumPy** dan **Pandas** untuk pengolahan data
- **Matplotlib** dan **Seaborn** untuk visualisasi
- **scikit-learn** untuk membangun dan mengevaluasi model

## 🚀 Cara Menjalankan

1. Clone repository
   ```bash
   git clone https://github.com/ridhoaddin/machine_learning.git
   cd machine_learning
   ```
2. Install library yang dibutuhkan
   ```bash
   pip install numpy pandas matplotlib seaborn scikit-learn jupyter
   ```
3. Buka notebook
   ```bash
   jupyter notebook
   ```
   Atau upload file `.ipynb` ke [Google Colab](https://colab.research.google.com/) tanpa perlu install apa pun.

> 💡 Beberapa notebook memakai dataset tertentu. Pastikan file datanya ada di folder yang sama atau sesuaikan path di dalam kode.

---

<div align="center">
⭐ Kalau repository ini membantu, silakan beri star!
</div>
