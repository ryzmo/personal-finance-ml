# Proyek Machine Learning  
## Segmentasi dan Prediksi Pola Pengeluaran Keuangan

### Deskripsi Proyek
Proyek ini bertujuan untuk menganalisis pola pengeluaran keuangan individu dengan pendekatan *Machine Learning*. Analisis dilakukan untuk membantu memahami kecenderungan pengelolaan keuangan, seperti apakah seseorang cenderung boros, seimbang, atau hemat dalam mengatur anggarannya.

Pendekatan yang digunakan terdiri dari dua tahap utama, yaitu **clustering** dan **klasifikasi**.

---

### Tujuan
1. Melakukan segmentasi pola pengeluaran keuangan berdasarkan data transaksi dan anggaran.
2. Mengelompokkan individu ke dalam beberapa kategori keuangan.
3. Membangun model klasifikasi untuk memprediksi kategori keuangan pada data baru.

---

### Metodologi
1. **Exploratory Data Analysis (EDA)**  
   Digunakan untuk memahami struktur data, tipe data, dan statistik deskriptif dari dataset transaksi dan anggaran.

2. **Data Preprocessing**  
   Meliputi pembersihan data, penghapusan nilai kosong dan duplikat, penggabungan data transaksi dengan data anggaran, serta pembuatan fitur baru berupa rasio pengeluaran terhadap anggaran (*spending ratio*).

3. **Clustering (K-Means)**  
   Data dikelompokkan menggunakan algoritma K-Means. Jumlah cluster optimal ditentukan menggunakan **Elbow Method** berdasarkan nilai inertia.

4. **Klasifikasi (Decision Tree)**  
   Hasil clustering digunakan sebagai label (`Target`) untuk membangun model klasifikasi Decision Tree yang mampu memprediksi kategori keuangan pada data baru.

---

### Interpretasi Hasil Clustering
Berdasarkan hasil proses clustering, data pengeluaran terbagi ke dalam beberapa kelompok dengan karakteristik sebagai berikut:

- **Cluster 0 (Boros)**  
  Individu dalam cluster ini memiliki rasio pengeluaran terhadap anggaran yang tinggi. Hal ini menunjukkan bahwa pengeluaran sering melebihi anggaran yang telah ditetapkan, terutama pada kategori tertentu.

- **Cluster 1 (Seimbang)**  
  Cluster ini menunjukkan pola pengeluaran yang relatif sesuai dengan anggaran. Pengeluaran dan anggaran berada pada kondisi yang seimbang.

- **Cluster 2 (Hemat)**  
  Individu pada cluster ini memiliki pengeluaran yang lebih rendah dibandingkan anggaran yang tersedia, sehingga menunjukkan pengelolaan keuangan yang lebih terkontrol.

---

### Uji Coba Model
Model klasifikasi diuji menggunakan data baru dengan tahapan preprocessing yang sama seperti data latih. Hasil prediksi menunjukkan bahwa model mampu mengklasifikasikan data baru ke dalam kategori keuangan yang sesuai berdasarkan pola pengeluarannya.

---

### Kesimpulan
Proyek ini berhasil melakukan segmentasi dan prediksi pola pengeluaran keuangan menggunakan pendekatan clustering dan klasifikasi. Model yang dibangun dapat digunakan untuk membantu memahami kecenderungan pengelolaan keuangan individu serta memberikan gambaran awal apakah seseorang cenderung boros, seimbang, atau hemat dalam mengatur keuangannya.

---

### Struktur File
FINANCE-ML/
├── data/
│ ├── Budget.csv
│ ├── personal_transactions.csv
│ └── data_training_clustering.csv
│
├── model/
│ ├── model_clustering
│ └── decision_tree_model.h5
│
├── notebook.ipynb
└── requirements.txt


---

### Catatan
Model dan dataset pada proyek ini bersifat edukatif dan digunakan untuk keperluan pembelajaran Machine Learning.
