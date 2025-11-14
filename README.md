Ringkasan Proyek Analisis Data Penjualan Toko Online

Proyek ini bertujuan untuk menganalisis data penjualan dari sebuah toko online menggunakan bahasa pemrograman Python dan beberapa library pendukung seperti pandas, numpy, matplotlib, dan seaborn. Analisis dilakukan dengan membaca data dari file CSV, melakukan pembersihan data, membuat visualisasi, serta menambahkan perhitungan baru untuk memahami performa penjualan dengan lebih baik.

Pertama, file Data_Penjualan_Toko_Online.csv diimpor ke dalam DataFrame menggunakan pandas. Setelah itu dilakukan data cleaning, termasuk pengecekan tipe data, nilai kosong (missing values), dan menghapus data yang tidak lengkap. Analisis deskriptif kemudian dilakukan untuk mengetahui statistik dasar, seperti nilai rata-rata, jumlah, dan tren penjualan.

Selanjutnya, proyek ini menambahkan dua kolom baru:

Diskon sebesar 10% untuk semua produk.

Pendapatan Bersih, yaitu hasil dari Pendapatan – (Pendapatan × Diskon).

Visualisasi data dibuat menggunakan grafik batang (bar chart) dan grafik garis (line chart) untuk menunjukkan pendapatan per produk serta tren pendapatan dari waktu ke waktu. Grafik tambahan juga dibuat untuk menampilkan total pendapatan bersih per produk.

Akhirnya, seluruh hasil analisis disimpan kembali dalam file CSV bernama analisis_diskon.csv, sehingga dapat digunakan untuk laporan atau analisis lanjutan.
