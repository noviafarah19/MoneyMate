**MoneyMate** adalah aplikasi Android yang dirancang untuk membantu pengguna mencatat aktivitas keuangan sehari-hari secara praktis. Aplikasi ini dapat digunakan untuk menyimpan data pemasukan dan pengeluaran, sekaligus menampilkan ringkasan saldo secara sederhana.

### Data Pembuat

* **Nama:** Novia Farah Harwati
* **NPM:** 24082010176
* **Kelompok:** 8

### Gambaran Aplikasi

Aplikasi ini dikembangkan sebagai proyek UAS mata kuliah Pemrograman Mobile. Dalam implementasinya, aplikasi telah memenuhi kebutuhan minimal empat antarmuka, yaitu:

* halaman input data,
* halaman pratinjau hasil input,
* halaman daftar data menggunakan **RecyclerView**,
* halaman detail data dari item yang dipilih.

### Fitur Utama

* Menambahkan data transaksi keuangan
* Menampilkan preview sebelum data disimpan
* Melihat seluruh daftar transaksi
* Menampilkan detail transaksi secara lengkap
* Menghapus transaksi yang tidak diperlukan
* Menghitung total pemasukan, total pengeluaran, dan saldo akhir

### Alur Halaman

* **MainActivity** → halaman awal / menu utama
* **InputActivity** → halaman untuk memasukkan transaksi
* **PreviewActivity** → halaman untuk melihat hasil input sementara
* **ListActivity** → halaman daftar seluruh transaksi
* **DetailActivity** → halaman informasi detail transaksi

### Teknologi yang Dipakai

* **Kotlin**
* **XML Layout Android**
* **RecyclerView**
* **Intent**
* **ViewModel**
* **Repository** sederhana untuk pengelolaan data

### Cara Menjalankan Aplikasi

1. Buka folder project melalui **Android Studio**
2. Tunggu hingga proses **Gradle Sync** selesai
3. Jalankan aplikasi menggunakan **emulator** atau **perangkat Android** secara langsung
