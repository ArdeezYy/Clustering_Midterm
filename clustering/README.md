# UTS Machine Learning - Customer Clustering

Folder ini berisi pengerjaan bagian clustering untuk assignment UTS Machine Learning. Tujuan project adalah membuat pipeline end-to-end untuk mengelompokkan customer kartu kredit berdasarkan perilaku saldo, pembelian, cash advance, limit kredit, pembayaran, dan tenure.

## Identitas

- Nama: `Ardika Putra Hadian`
- NIM: `101032300240`
- Kelas: `TK-47-01`

## Dataset

Dataset utama:

- `../dataset/clustering/clusteringmidterm.csv`

Dataset berisi 8.950 customer dan 18 kolom. `CUST_ID` adalah ID unik customer, sedangkan 17 kolom lain digunakan sebagai fitur numerik untuk clustering. Missing values ditemukan pada:

- `MINIMUM_PAYMENTS`: 313 baris
- `CREDIT_LIMIT`: 1 baris

## Notebook Utama

- `midterm_machine_learning_clustering.ipynb`

Isi pipeline:

- Load dataset dan EDA singkat
- Cek missing values dan ringkasan statistik
- Median imputation untuk nilai kosong
- Outlier capping pada percentile 1% dan 99%
- `log1p` untuk fitur amount/count yang skewed
- Standard scaling untuk fitur model
- Baseline KMeans untuk `k=2` sampai `k=10`
- DBSCAN pada PCA 8 komponen sebagai model pembanding
- Hyperparameter tuning KMeans menggunakan Optuna
- Evaluasi dengan inertia, Silhouette Score, Davies-Bouldin Index, dan Calinski-Harabasz Index
- Visualisasi elbow, silhouette, PCA 2D cluster, dan feature profile
- Interpretasi tiap cluster berdasarkan profil fitur asli
- Tracking eksperimen menggunakan MLflow

## Cara Menjalankan Lokal

Aktifkan environment:

```powershell
conda activate deeplearning
```

Masuk ke folder clustering:

```powershell
cd "C:\Users\ardik\SURAT BENCI\SMT 6\MATKUL\DeepLearning\UTS\clustering"
```

Buka notebook:

```powershell
jupyter notebook midterm_machine_learning_clustering.ipynb
```

Atau jalankan ulang notebook dari terminal:

```powershell
python -m nbconvert --to notebook --execute --inplace midterm_machine_learning_clustering.ipynb --ExecutePreprocessor.timeout=1200 --ExecutePreprocessor.kernel_name=python3
```

## Output

Notebook membuat folder:

- `notebook_outputs_clustering/`

Isi output utama:

- `cluster_assignments.csv`: mapping `CUST_ID` ke cluster final
- `clustering_metrics.csv`: tabel evaluasi KMeans, DBSCAN, dan model final
- `cluster_profiles.csv`: profil dan interpretasi tiap cluster
- `kmeans_elbow_silhouette.png`: plot elbow dan silhouette KMeans
- `pca_clusters.png`: visualisasi cluster dengan PCA 2D
- `cluster_feature_profile.png`: heatmap profil fitur cluster
- `final_kmeans_model.joblib`: model KMeans final
- `preprocessor.joblib`: objek preprocessing
- `best_params.json`: parameter terbaik dari Optuna

MLflow tracking disimpan di:

- `mlruns_clustering/`

## Hasil Model

Model final dipilih menggunakan Optuna dengan objective `silhouette_score`. Parameter final:

```json
{
  "n_clusters": 2,
  "init": "k-means++",
  "n_init": 20,
  "max_iter": 500,
  "random_state": 42
}
```

Metrik final:

| Model | Clusters | Inertia | Silhouette | Davies-Bouldin | Calinski-Harabasz |
| --- | ---: | ---: | ---: | ---: | ---: |
| KMeans Optuna Final | 2 | 113128.9133 | 0.2483 | 1.5046 | 3086.4031 |

Perbandingan singkat:

| Model | Konfigurasi terbaik | Catatan |
| --- | --- | --- |
| KMeans | `k=2` | Silhouette tertinggi di antara sweep KMeans dan paling mudah diinterpretasikan |
| DBSCAN PCA8 | `eps=1.25`, `min_samples=20` | Silhouette non-noise lebih tinggi, tetapi 19.50% data dianggap noise |

Karena assignment membutuhkan segmentasi customer yang dapat dijelaskan, KMeans dipilih sebagai model final.

## Interpretasi Cluster

| Cluster | Segment | Customers | Percent | Ringkasan |
| ---: | --- | ---: | ---: | --- |
| 0 | Frequent high-spending purchasers | 5.783 | 64.61% | Purchase, one-off purchase, installment purchase, purchase frequency, dan full payment lebih tinggi |
| 1 | Cash advance heavy customers | 3.167 | 35.39% | Balance dan cash advance tinggi, purchase rendah, full payment rendah |

Cluster 0 dapat dibaca sebagai customer yang lebih banyak memakai kartu untuk cash advance dan cenderung memiliki balance lebih tinggi. Cluster 1 adalah customer yang lebih aktif bertransaksi pembelian dan lebih sering melakukan full payment.

## Struktur Folder

```text
clustering/
|-- README.md
|-- midterm_machine_learning_clustering.ipynb
|-- mlruns_clustering/
`-- notebook_outputs_clustering/
    |-- best_params.json
    |-- cluster_assignments.csv
    |-- cluster_feature_profile.png
    |-- cluster_profiles.csv
    |-- clustering_metrics.csv
    |-- final_kmeans_model.joblib
    |-- kmeans_elbow_silhouette.png
    |-- pca_clusters.png
    `-- preprocessor.joblib
```
