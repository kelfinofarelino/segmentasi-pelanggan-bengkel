# Modeling Segmentasi Pelanggan — Trust Auto Care and Service

Repositori ini berisi tahap **Modeling dan Evaluasi** segmentasi pelanggan bengkel berdasarkan perilaku transaksi menggunakan fitur **RFM (Recency, Frequency, Monetary)** pada **418 pelanggan** valid.

## 1. Alur Pengerjaan (`modeling.ipynb`)
1. **Preprocessing Fitur:** Membaca `dataset_rfm_pelanggan.csv`, menerapkan `np.log1p()` pada fitur dengan *skewness* tinggi (`Frequency` dan `Monetary`), lalu melakukan standardisasi menggunakan `StandardScaler()`.
2. **Model Utama — K-Means (`K = 4`):** Mengevaluasi rentang `K = 2..10` menggunakan *Elbow Method* dan *Silhouette Score*, lalu melatih model final `K = 4` (`random_state=42`, `n_init=10`).
3. **Model Pembanding — DBSCAN:** Menggunakan *k-Distance Graph* (`min_samples = 5`) untuk menentukan radius `eps = 0.5`, kemudian menguji pengelompokan berbasis kepadatan (*density-based*).
4. **Visualisasi & Analisis Segmen:** Memetakan hasil klaster ke ruang PCA 2D (`perbandingan_kmeans_dbscan.png`) serta merangkum karakteristik RFM tiap segmen dan pelanggan *outlier*.

## 2. Perbandingan Model (K-Means vs DBSCAN)

| Aspek Perbandingan | K-Means (`K = 4`) — Model Utama | DBSCAN (`eps = 0.5, min_samples = 5`) — Pembanding |
| :--- | :--- | :--- |
| **Jumlah Klaster** | 4 Segmen Bisnis | 2 Klaster Kepadatan + 1 Kelompok *Noise* (`-1`) |
| **Cakupan Pelanggan** | 100% (seluruh 418 pelanggan terlabeli) | 392 pelanggan inti + 26 *outlier/noise* (6,22%) |
| **Silhouette Score** | **0,3902** (Davies-Bouldin: `0,8668`, Calinski-Harabasz: `366,22`) | 0,3111 (seluruh data) / 0,3657 (tanpa *noise*) |
| **Alasan Penggunaan** | Dipilih sebagai **acuan utama** karena membagi seluruh pelanggan ke dalam segmen yang terukur untuk strategi promo dan retensi bengkel. | Dijadikan **pembanding metodologis** untuk memvalidasi keberadaan pelanggan VIP/instansi bertransaksi ekstrem (`PAK CAHYANTO`, `DINDUKCAPIL BLORA`, `PDAM KAB.BLORA`). |

## 3. Cara Menjalankan
1. Letakkan `dataset_rfm_pelanggan.csv` sejajar dengan `modeling.ipynb` (tidak di-*track* Git demi kerahasiaan data).
2. Jalankan seluruh sel pada `modeling.ipynb`.