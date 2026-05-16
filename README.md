# Clustering Midterm - Machine Learning

Repository ini adalah submission UTS Machine Learning untuk topik customer clustering sesuai `Weekly Assignment - UTS.pdf`.
Project membangun pipeline end-to-end untuk mengelompokkan customer kartu kredit berdasarkan perilaku saldo, pembelian, cash advance, limit kredit, pembayaran, dan tenure.

## Identitas

- Nama: `Ardika Putra Hadian`
- NIM: `101032300240`
- Kelas: `TK-47-01`

## Ringkasan Project

Dataset `clusteringmidterm.csv` berisi 8.950 customer kartu kredit dengan `CUST_ID` sebagai ID unik dan 17 fitur numerik perilaku penggunaan kartu. Notebook menjalankan EDA, penanganan missing values, outlier capping, transformasi fitur skewed, scaling, baseline KMeans, DBSCAN sebagai pembanding, tuning KMeans dengan Optuna, evaluasi cluster, visualisasi, interpretasi segmen, dan tracking eksperimen menggunakan MLflow.

## Kesesuaian dengan Assignment

| Requirement PDF | Implementasi |
| --- | --- |
| Upload code dan file ke GitHub | Repository berisi PDF assignment, README, notebook, dataset clustering, output model, dan MLflow tracking. |
| Repository terpisah untuk Machine Learning | Repository ini difokuskan untuk tugas ML clustering. |
| Notebook berisi kode, hasil, dan penjelasan | `clustering/midterm_machine_learning_clustering.ipynb` berisi markdown penjelasan di setiap tahap pipeline. |
| Data cleaning dan preprocessing | Median imputation, percentile outlier capping, `log1p` untuk fitur skewed, dan standard scaling. |
| Model training unsupervised | KMeans sebagai model utama dan DBSCAN sebagai pembanding. |
| Pemilihan jumlah cluster | Sweep KMeans `k=2` sampai `k=10` dengan elbow plot dan Silhouette Score. |
| Hyperparameter tuning Optuna | Optuna memilih `n_clusters`, `init`, `n_init`, dan `max_iter` untuk KMeans. |
| Evaluasi clustering | Inertia, Silhouette Score, Davies-Bouldin Index, Calinski-Harabasz Index, dan noise ratio untuk DBSCAN. |
| Interpretasi cluster | `cluster_profiles.csv` dan notebook menjelaskan karakter tiap segmen customer. |
| Tracking MLflow | Parameter, metrik, model, dan artifact final dicatat di `clustering/mlruns_clustering/`. |

## Struktur Repository

```text
.
|-- README.md
|-- Weekly Assignment - UTS.pdf
|-- dataset/
|   |-- README.md
|   `-- clustering/
|       |-- README.md
|       `-- clusteringmidterm.csv
`-- clustering/
    |-- README.md
    |-- requirements.txt
    |-- midterm_machine_learning_clustering.ipynb
    |-- notebook_outputs_clustering/
    `-- mlruns_clustering/
```

## Notebook Utama

- `clustering/midterm_machine_learning_clustering.ipynb`: notebook final yang dapat dijalankan ulang.
- `clustering/notebook_outputs_clustering/`: artifact hasil run, termasuk model, preprocessing object, metrik, cluster assignment, dan visualisasi.
- `clustering/mlruns_clustering/`: tracking eksperimen MLflow untuk run final.

## Model dan Hasil Metrik

Model final dipilih dari tuning Optuna dengan objective `silhouette_score`.

| Model | Clusters | Inertia | Silhouette | Davies-Bouldin | Calinski-Harabasz |
| --- | ---: | ---: | ---: | ---: | ---: |
| KMeans Optuna Final | 2 | 113128.9133 | 0.2483 | 1.5046 | 3086.4031 |

KMeans dipilih sebagai model final karena hasilnya stabil, mudah dievaluasi dengan elbow/silhouette, dan profil clusternya dapat dijelaskan dengan jelas. DBSCAN tetap disertakan sebagai pembanding density-based, tetapi sebagian data menjadi noise sehingga kurang praktis untuk segmentasi customer utama.

## Interpretasi Cluster

| Cluster | Segment | Customers | Percent | Ringkasan |
| ---: | --- | ---: | ---: | --- |
| 0 | Frequent high-spending purchasers | 5.783 | 64.61% | Purchase, one-off purchase, installment purchase, purchase frequency, dan full payment lebih tinggi. |
| 1 | Cash advance heavy customers | 3.167 | 35.39% | Balance dan cash advance tinggi, purchase rendah, full payment rendah. |

## Cara Menjalankan

Aktifkan environment:

```powershell
conda activate deeplearning
```

Install dependency tambahan jika belum tersedia:

```powershell
python -m pip install -r clustering/requirements.txt
```

Buka notebook:

```powershell
jupyter notebook clustering/midterm_machine_learning_clustering.ipynb
```

Atau jalankan ulang notebook dari folder `clustering`:

```powershell
cd clustering
python -m nbconvert --to notebook --execute --inplace midterm_machine_learning_clustering.ipynb --ExecutePreprocessor.timeout=1200 --ExecutePreprocessor.kernel_name=python3
```
