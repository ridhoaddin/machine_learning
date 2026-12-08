<div align="center">

# Machine Learning

Kumpulan notebook mata kuliah Machine Learning yang mencakup statistika, probabilitas, regresi, klasifikasi, clustering, PCA, dan Artificial Neural Network.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?logo=jupyter&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E?logo=scikitlearn&logoColor=white)

</div>

## Tentang Repository

Repository ini berisi hasil latihan dan tugas mata kuliah Machine Learning Semester 3. Materi terbagi menjadi:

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
├── notebooks/
│   ├── mandiri/
│   └── praktikum/
├── data/
│   ├── raw/
│   └── processed/
├── assets/
│   └── images/
├── requirements.txt
└── README.md
```

> Saat ini struktur folder aktif sedang dirapikan. Jalur notebook lama akan dipindahkan ke folder `notebooks/praktikum` atau `notebooks/mandiri` berdasarkan jenisnya.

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
# Clone repository
git clone https://github.com/ridhoaddin/machine_learning.git
cd machine_learning

# Buat dan aktifkan virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate

# Install dependency
pip install -r requirements.txt

# Jalankan Jupyter
jupyter notebook
```

Beberapa notebook menggunakan dataset eksternal. Pastikan dataset tersedia pada path yang sama atau sesuaikan path pada notebook sebelum dijalankan.
