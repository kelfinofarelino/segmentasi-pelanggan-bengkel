# Segmentasi Pelanggan Bengkel — Trust Auto Care and Service

Repositori ini merupakan bagian dari proyek **Trust Auto Care and Service (Bengkel 2.0)** yang berfokus pada **pemodelan dan evaluasi segmentasi pelanggan** berbasis *Machine Learning* menggunakan pendekatan **RFM (Recency, Frequency, Monetary)**.

---

## 1. Permasalahan yang Diselesaikan
Bengkel **Trust Auto Care and Service** memiliki ribuan riwayat transaksi servis dan suku cadang yang mencakup beragam profil pelanggan—mulai dari pelanggan ritel sekali datang, pelanggan reguler berkala, hingga pelanggan VIP dan instansi pemerintahan dengan nilai transaksi sangat besar. Tanpa pemetaan perilaku transaksi yang terukur:
1. Manajemen bengkel kesulitan membedakan pelanggan loyal yang perlu dipertahankan (*retention*), pelanggan baru yang berpotensi ditingkatkan frekuensinya (*upselling*), dan pelanggan pasif yang perlu diaktifkan kembali (*win-back campaign*).
2. Strategi promosi dan pengingat servis berkala berisiko tidak tepat sasaran karena memperlakukan seluruh segmen pelanggan secara seragam.

Model *clustering* ini dibangun untuk mengelompokkan **418 pelanggan valid** ke dalam segmen-segmen berbasis pola transaksi RFM sehingga tim operasional, dashboard, dan sistem *chatbot* dapat memberikan rekomendasi layanan maupun penawaran yang dipersonalisasi.

---


## 2. Sumber Data, Dataset, Library, dan Referensi

### A. Sumber Data dan Dataset

Proyek ini menggunakan data transaksi operasional internal Trust Auto Care and Service sebagai dasar analisis segmentasi pelanggan.

Dataset yang digunakan meliputi:

| Nama File | Sumber | Keterangan |
|---|---|---|
| `dataset_rfm_pelanggan.csv` | Database internal Trust Auto Care and Service | Dataset hasil pengolahan transaksi pelanggan dengan fitur Recency, Frequency, dan Monetary |
| `TBLService.xlsx` | Database internal bengkel | Data utama transaksi servis |
| `TBLPelanggan.xlsx` | Database internal bengkel | Data master pelanggan |
| `TBLServiceJasaDt.xlsx` | Database internal bengkel | Detail jasa servis pelanggan |
| `TBLServiceItemDtFifo.xlsx` | Database internal bengkel | Detail penggunaan suku cadang |
| `TBLItem.xlsx` | Database internal bengkel | Data master barang dan suku cadang |

Data diolah melalui tahapan data cleaning, feature engineering, dan preprocessing sebelum digunakan dalam proses clustering.

### B. Library dan Tools

| Library | Fungsi | Sumber |
|---|---|---|
| Python | Bahasa pemrograman utama | https://www.python.org/ |
| Pandas | Pengolahan dan manipulasi data | https://pandas.pydata.org/ |
| NumPy | Operasi numerik dan transformasi data | https://numpy.org/ |
| OpenPyXL | Membaca dan mengolah file Excel | https://openpyxl.readthedocs.io/ |
| Scikit-learn | Implementasi algoritma clustering, preprocessing, dan evaluasi model | https://scikit-learn.org/stable/ |
| Matplotlib | Visualisasi hasil analisis | https://matplotlib.org/ |
| Seaborn | Visualisasi statistik dan eksplorasi data | https://seaborn.pydata.org/ |

### C. Referensi Metodologi

| Metode | Sumber |
|---|---|
| RFM Analysis | https://en.wikipedia.org/wiki/RFM_(market_research) |
| K-Means Clustering | https://scikit-learn.org/stable/modules/clustering.html#k-means |
| DBSCAN Clustering | https://scikit-learn.org/stable/modules/clustering.html#dbscan |
| StandardScaler | https://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.StandardScaler.html |
| Silhouette Score | https://scikit-learn.org/stable/modules/generated/sklearn.metrics.silhouette_score.html |

### D. Privasi dan Penggunaan Data

Dataset dalam proyek ini berasal dari data operasional internal bengkel dan digunakan untuk keperluan analisis serta pengembangan sistem segmentasi pelanggan.

Data pribadi pelanggan hanya digunakan sesuai izin dan ketentuan pengelolaan data yang berlaku. Dataset yang dibagikan secara publik harus melalui proses anonimisasi atau penghapusan atribut identitas pribadi yang tidak diperlukan.

---

## 3. Tahapan Preprocessing Data
Sebelum dimasukkan ke algoritma *clustering* berbasis jarak dan kepadatan, fitur RFM melalui tahapan *preprocessing* berikut:
1. **Seleksi Fitur Numerik:** Menggunakan tiga fitur perilaku transaksi (`Recency`, `Frequency`, dan `Monetary`), sedangkan `NoPelanggan` dan `NamaPelanggan` dipertahankan hanya sebagai *identifier*.
2. **Penanganan Distribusi Miring (*Skewness*) dengan `np.log1p()`:**
   * `Recency` memiliki *skewness* `-0,02` (mendekati simetris), sehingga tidak ditransformasi.
   * `Frequency` (*skewness* `11,72`) dan `Monetary` (*skewness* `5,24`) sangat condong ke kanan (*right-skewed* > 1) akibat keberadaan pelanggan instansi/VIP. Transformasi `np.log1p()` menurunkan *skewness* menjadi `0,97` (`Frequency`) dan `0,04` (`Monetary`) tanpa menghapus pelanggan VIP bernilai tinggi tersebut.
3. **Standardisasi Skala (`StandardScaler`):** Ketiga fitur dinormalisasi agar memiliki rata-rata `0` dan standar deviasi `1` (`X_scaled` berdimensi `418 × 3`) sehingga tidak ada satu fitur pun yang mendominasi perhitungan jarak Euclidean.

---

## 4. Perbandingan Model & Metrik Evaluasi

Dua algoritma *unsupervised clustering* dibandingkan pada matriks fitur yang sama (`X_scaled`) menggunakan **tiga metrik evaluasi internal yang identik**:
* **Silhouette Score (lebih tinggi lebih baik):** Mengukur seberapa mirip suatu titik dengan klaster sendiri dibandingkan klaster lain (rentang `-1` hingga `1`).
* **Davies-Bouldin Index / DBI (lebih rendah lebih baik):** Mengukur rasio rata-rata jarak intra-klaster terhadap jarak antar-klaster.
* **Calinski-Harabasz Index / CHI (lebih tinggi lebih baik):** Mengukur rasio dispersi antar-klaster terhadap dispersi di dalam klaster.

### Tabel Perbandingan K-Means vs DBSCAN

| Kriteria / Metrik Evaluasi | K-Means (`K = 4`) — Model Utama | DBSCAN (`eps = 0.5, min_samples = 5`) — Seluruh Data | DBSCAN (`eps = 0.5, min_samples = 5`) — Tanpa Noise |
| :--- | :---: | :---: | :---: |
| **Jumlah Kelompok Terbentuk** | **4 Segmen Bisnis** | 2 Kelas Inti + 1 Kelas *Outlier/Noise* (`-1`) | 2 Kelas Inti (mengabaikan `26` data `-1`) |
| **Cakupan Pelanggan Terlabeli** | **100% (`418` pelanggan)** | `392` inti (`93,78%`) + `26` *outlier* (`6,22%`) | `392` pelanggan (`93,78%`) |
| **Silhouette Score** | **0,3902** | 0,3111 | 0,3657 |
| **Davies-Bouldin Index** | **0,8668** | 3,6849 | 1,1658 |
| **Calinski-Harabasz Index** | **366,22** | 104,15 | 229,53 |

---

## 5. Interpretasi & Pelabelan Hasil Segmen

### A. Model Utama: K-Means (`K = 4`) — 4 Segmen Pelanggan
Penentuan `K = 4` didasarkan pada evaluasi *Elbow Method* dan *Silhouette Score* pada rentang `K = 2..10`, yang membagi seluruh **418 pelanggan** ke dalam 4 segmen operasional:

| Cluster | Label Segmen | Jumlah (%) | Median Recency | Median Frequency | Median Monetary | Karakteristik & Rekomendasi Aksi |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **0** | **Pelanggan Bernilai Tinggi** (*Loyal / High-Value*) | 89 (21,29%) | 626 hari | 15x | Rp22.355.500 | Pelanggan paling loyal dengan frekuensi & nilai belanja tertinggi (termasuk akun instansi/VIP). Prioritas program loyalti, *fast-track* servis, dan kontrak perawatan berkala. |
| **3** | **Pelanggan Frekuensi Rendah / Relatif Baru Bertransaksi** (*Recent / Promising*) | 114 (27,27%) | 864 hari | 2x | Rp2.279.000 | Pelanggan yang baru berkunjung dalam ~2 tahun terakhir dengan frekuensi masih rendah. Target utama pengingat servis berkala (*service reminder*) dan promo ganti oli berikutnya. |
| **2** | **Pelanggan Bernilai Menengah / Lama Tidak Bertransaksi** (*At-Risk Mid-Value*) | 97 (23,21%) | 3.111 hari | 5x | Rp4.260.500 | Dulu cukup sering servis dengan nilai menengah, tetapi sudah lama tidak kembali. Target kampanye *win-back* melalui diskon servis besar atau inspeksi kendaraan gratis. |
| **1** | **Pelanggan Bernilai Rendah / Lama Tidak Bertransaksi** (*Dormant / Lost Low-Value*) | 118 (28,23%) | 3.847 hari | 1x | Rp575.500 | Umumnya hanya datang 1 kali pada periode awal pencatatan data. Prioritas pemasaran terendah; cukup dijangkau melalui promo massal berbiaya rendah. |

### B. Model Pembanding: DBSCAN (`eps = 0.5, min_samples = 5`) — 2 Kelas Inti + 1 Kelas Outlier
Parameter `eps = 0.5` ditentukan melalui *k-Distance Graph* (`min_samples = 5`). DBSCAN membagi data berdasarkan kepadatan menjadi **2 kelas utama** dan **1 kelas *outlier/noise* (`-1`)**:

| Label DBSCAN | Nama Kelas / Segmen | Jumlah (%) | Median Recency | Median Frequency | Median Monetary | Interpretasi |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **1** | **Kelas Inti 1: Pelanggan Aktif / Relatif Baru Bertransaksi** | 173 (41,39%) | 744 hari | 4x | Rp5.256.000 | Kelompok kepadatan pelanggan ritel yang masih relatif aktif berkunjung dan berpotensi dinaikkan retensinya. |
| **0** | **Kelas Inti 0: Pelanggan Pasif / Lama Tidak Kembali** | 219 (52,39%) | 3.321 hari | 2x | Rp1.785.500 | Kelompok kepadatan mayoritas pelanggan ritel lama yang sudah tidak bertransaksi dalam jangka waktu panjang. |
| **-1** | **Outlier / Noise: Pelanggan VIP & Instansi Bertransaksi Ekstrem** | 26 (6,22%) | 1.450,5 hari | 6x | Rp16.475.875 *(Mean: Rp35,99 jt)* | Titik data berdensitas rendah karena volume transaksi jauh melampaui pola ritel normal, seperti `PAK CAHYANTO` (270x servis; Rp214,13 jt), `DINDUKCAPIL BLORA` (53x; Rp139,34 jt), `PAK PUJI` (45x; Rp103,13 jt), dan `PDAM KAB.BLORA` (Rp72,97 jt). |

---

## 6. Alasan Pemilihan Model Terbaik
**K-Means (`K = 4`) dipilih sebagai model terbaik dan acuan utama sistem**, sedangkan **DBSCAN** berperan sebagai **model pembanding dan validator anomali**, dengan pertimbangan berikut:
1. **Keunggulan Konsisten di Seluruh Metrik Evaluasi:** Pada data yang sama (`X_scaled`), K-Means mencatat **Silhouette Score lebih tinggi (`0,3902` vs `0,3111`)**, **Davies-Bouldin Index jauh lebih rendah (`0,8668` vs `3,6849`)**, serta **Calinski-Harabasz Index lebih tinggi (`366,22` vs `104,15`)**, yang menandakan pemisahan antar-klaster lebih rapat dan tegas.
2. **Cakupan 100% Pelanggan untuk Kebutuhan Bisnis:** K-Means memetakan seluruh **418 pelanggan** ke dalam 4 tingkatan segmen yang dapat langsung ditindaklanjuti. Sebaliknya, DBSCAN hanya membentuk 2 kelompok ritel besar (kurang granular untuk menyusun strategi promo berjenjang) dan melabeli 26 pelanggan paling menguntungkan sebagai *noise* (`-1`).
3. **Nilai Tambah Metodologis dari DBSCAN:** Meskipun bukan model utama, DBSCAN berhasil membuktikan secara objektif bahwa dataset bengkel memiliki **26 pelanggan VIP/instansi bertransaksi ekstrem (`6,22%`)** yang terpisah dari populasi ritel biasa—sehingga memperkuat alasan penggunaan transformasi `np.log1p()` pada tahap *preprocessing*.

---

## 7. Integrasi dalam Ekosistem Proyek
Hasil segmentasi pelanggan pada repositori ini menjadi fondasi analitik dalam ekosistem aplikasi **Trust Auto Care and Service**:
* **Data & Preprocessing:** Mengacu pada *pipeline* RFM tim Data Science (`dataset_rfm_pelanggan.csv`).
* **Serving & Backend:** Siap diintegrasikan ke layanan *backend* / REST API (FastAPI/Flask) untuk menyajikan informasi segmen pelanggan secara *real-time*.
* **Generative AI Chatbot:** Profil segmen pelanggan dapat dimanfaatkan oleh modul *chatbot* berbasis LLM untuk menyesuaikan gaya komunikasi dan rekomendasi promo servis.

---

## 8. Struktur Repositori & Cara Menjalankan

```text
segmentasi-pelanggan-bengkel/
├── modeling.ipynb                 # Notebook utama: scaling, K-Means, DBSCAN, evaluasi metrik, & visualisasi PCA
├── perbandingan_kmeans_dbscan.png # Grafik perbandingan sebaran klaster PCA 2D
├── dataset_rfm_pelanggan.csv      # Dataset input RFM bersih (418 pelanggan)
├── TBL*.xlsx                      # Data transaksi mentah bengkel pendukung
└── README.md                      # Dokumentasi lengkap proyek & perbandingan model
```

### Langkah Reproduksi
1. Clone repositori ini:
   ```bash
   git clone [https://github.com/kelfinofarelino/segmentasi-pelanggan-bengkel.git](https://github.com/kelfinofarelino/segmentasi-pelanggan-bengkel.git)
   cd segmentasi-pelanggan-bengkel
   ```
2. Instal dependensi yang diperlukan:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
   ```
3. Buka `modeling.ipynb` dan jalankan seluruh sel secara berurutan (**Run All**).
