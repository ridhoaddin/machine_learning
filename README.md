<div align="center">

# Machine Learning

Kumpulan notebook mata kuliah Machine Learning yang mencakup statistika, probabilitas, regresi, klasifikasi, clustering, PCA, dan Artificial Neural Network.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)

</div>

## Tentang Repository

Repository ini berisi latihan dan tugas mata kuliah Machine Learning Semester 3.

- **Praktikum** — latihan pembelajaran di kelas.
- **Mandiri** — tugas yang dikerjakan secara mandiri.

## Materi

- Statistika dan Probabilitas
- Regresi Linear dan Regresi Logistik
- Decision Tree dan Random Forest
- Support Vector Machine
- Naive Bayes dan K-Nearest Neighbors
- K-Means Clustering
- Principal Component Analysis
- Artificial Neural Network

## Struktur Repository

```text
machine_learning/
├── assets/
│   └── images/        # Gambar dan aset visual
├── data/
│   ├── raw/           # Dataset mentah
│   └── processed/     # Dataset hasil pengolahan
├── notebooks/
│   ├── mandiri/       # Daftar tugas mandiri
│   └── praktikum/     # Daftar notebook praktikum
├── requirements.txt
└── README.md
```

Notebook tetap tersimpan di root repository sementara. Folder dalam `notebooks/` berisi indeks agar materi dapat ditemukan berdasarkan jenis dan urutan.

## Teknologi

- Python 3
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- scikit-learn

## Menjalankan Repository

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```
