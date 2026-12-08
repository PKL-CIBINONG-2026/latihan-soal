# Modul Latihan SQL Dasar (Peserta PKL)
## Studi Kasus: Transformasi Digital Kedai "Kopi Lokal"

---

### Latar Belakang Cerita
Selamat datang di hari pertama PKL kamu! Kamu baru saja diterima sebagai **Junior Data & Backend Intern** di sebuah kedai kopi yang sedang berkembang pesat bernama **Kopi Lokal**.

Selama ini, **Mas Raka** (Pemilik Kedai) dan **Mbak Dina** (Manajer Operasional) masih mencatat daftar menu, stok, dan transaksi harian menggunakan buku tulis dan file *spreadsheet* yang terpisah-pisah. Akibatnya, mereka sering mengalami masalah nyata:
* Harga menu sering salah ketik saat rekap bulanan.
* Sulit melacak menu mana yang paling laku dan mana yang belum terjual sama sekali.
* Pencarian riwayat transaksi terasa sangat lambat saat data mulai menumpuk.

Tugasmu selama **7 hari (7 misi)** ke depan adalah membangun sistem database SQL dari nol, menjaga integritas datanya, mengoptimalkan kecepatannya, hingga menyajikan laporan bisnis yang akurat untuk rapat manajemen.

---

## Misi Hari 1: Membangun Pondasi Database (DDL & Foreign Key)

### Skenario
Pagi ini, Mas Raka memintamu merancang ulang penyimpanan data agar tidak lagi digabung dalam satu tabel besar yang rawan duplikasi. Ia ingin data dipisah menjadi tiga tabel yang saling terhubung: **kategori**, **menu**, dan **transaksi**.

### Tugas Kamu
Buat sebuah database bernama `db_kopi_lokal`, lalu buat 3 tabel berikut lengkap dengan *Primary Key* dan relasi **Foreign Key**-nya:

1. **Tabel `kategori`**
   * `id_kategori`: angka bulat, otomatis bertambah (*Auto Increment*), *Primary Key*.
   * `nama_kategori`: teks maksimal 50 karakter, wajib diisi (`NOT NULL`), dan tidak boleh ada nama yang sama (`UNIQUE`).
2. **Tabel `menu`**
   * `id_menu`: angka bulat, otomatis bertambah, *Primary Key*.
   * `id_kategori`: angka bulat, wajib diisi, menjadi **Foreign Key** yang merujuk ke `kategori(id_kategori)`.
   * `nama_menu`: teks maksimal 100 karakter, wajib diisi.
   * `harga`: angka bulat, wajib diisi.
   * `stok`: angka bulat, bernilai awal `0` jika tidak diisi (`DEFAULT 0`).
   * `tanggal_rilis`: tipe data tanggal (`DATE`).
3. **Tabel `transaksi`**
   * `id_transaksi`: angka bulat, otomatis bertambah, *Primary Key*.
   * `id_menu`: angka bulat, wajib diisi, menjadi **Foreign Key** yang merujuk ke `menu(id_menu)`.
   * `nama_pelanggan`: teks maksimal 100 karakter, wajib diisi.
   * `jumlah_beli`: angka bulat, wajib diisi.
   * `tanggal_transaksi`: tipe data tanggal (`DATE`), wajib diisi.

> **Catatan Teknis:** Perhatikan urutan pembuatan tabel! Tabel induk (*parent table*) harus dibuat terlebih dahulu sebelum tabel anak (*child table*) yang memanggil *Foreign Key*-nya.

---

## Misi Hari 2: Mencegah Aplikasi Kasir Lemot (Optimasi Index)

### Skenario
Setelah melihat struktur tabelmu, seorang *senior developer* di tim mengingatkan satu masalah klasik di dunia nyata: *"Sekarang datanya memang masih sedikit. Tapi nanti saat transaksi sudah tembus puluhan ribu baris, pencarian nama menu di kasir dan filter laporan berdasarkan tanggal bakal sangat lambat karena database harus membaca semua baris dari atas sampai bawah (full table scan)."*

### Tugas Kamu
Pasang **Index** sejak awal untuk mempercepat pencarian yang paling sering dilakukan tim Kopi Lokal:
1. Buat index bernama `idx_nama_menu` pada kolom `nama_menu` di tabel `menu`.
2. Buat index bernama `idx_tanggal_transaksi` pada kolom `tanggal_transaksi` di tabel `transaksi`.
3. Buat *composite index* (index gabungan) bernama `idx_menu_tanggal` pada kolom `(id_menu, tanggal_transaksi)` di tabel `transaksi` untuk mempercepat pencarian histori penjualan per menu di tanggal tertentu.
4. Tampilkan daftar seluruh index yang sudah terpasang pada tabel `transaksi` untuk membuktikan bahwa index berhasil dibuat (contoh di MySQL: `SHOW INDEX FROM transaksi;`).

---

## Misi Hari 3: Migrasi Data, Insiden Salah Input & Uji Integritas (CRUD)

### Skenario
Saatnya memindahkan data asli dari buku kas ke database baru! Namun di tengah proses operasional, terjadi tiga kejadian nyata:
1. Kasir baru tidak sengaja mencoba menginput transaksi dengan kode menu `999` yang tidak pernah ada.
2. Harga biji kopi arabika naik, sehingga Mas Raka memutuskan menaikkan harga **Americano**.
3. Ada satu baris transaksi uji coba bertuliskan nama pelanggan **"Salah Input"** yang harus segera dibersihkan.

### Tugas Kamu
Pertama, masukkan seluruh data awal berikut ke dalam ketiga tabel secara berurutan:

**Data `kategori`:**

| id_kategori | nama_kategori |
| :---: | :--- |
| 1 | Kopi |
| 2 | Non-Kopi |
| 3 | Makanan |

**Data `menu`:**

| id_menu | id_kategori | nama_menu | harga | stok | tanggal_rilis |
| :---: | :---: | :--- | :---: | :---: | :---: |
| 1 | 1 | Es Kopi Susu Aren | 22000 | 30 | 2026-01-10 |
| 2 | 1 | Americano | 18000 | 25 | 2026-01-10 |
| 3 | 1 | Caramel Macchiato | 28000 | 15 | 2026-02-01 |
| 4 | 2 | Matcha Latte | 26000 | 20 | 2026-01-15 |
| 5 | 2 | Lemon Tea | 15000 | 18 | 2026-02-10 |
| 6 | 3 | Croissant Butter | 24000 | 12 | 2026-01-20 |
| 7 | 3 | Brownies Cokelat | 20000 | 10 | 2026-03-01 |

**Data `transaksi`:**

| id_transaksi | id_menu | nama_pelanggan | jumlah_beli | tanggal_transaksi |
| :---: | :---: | :--- | :---: | :---: |
| 1 | 1 | Budi | 4 | 2026-02-02 |
| 2 | 2 | Siti | 5 | 2026-02-05 |
| 3 | 4 | Andi | 4 | 2026-02-12 |
| 4 | 1 | Dewi | 6 | 2026-02-18 |
| 5 | 6 | Raka | 3 | 2026-03-01 |
| 6 | 5 | Nadia | 5 | 2026-03-03 |
| 7 | 4 | Budi | 3 | 2026-03-05 |
| 8 | 6 | Tono | 2 | 2026-03-06 |
| 9 | 2 | Salah Input | 1 | 2026-03-07 |

Setelah data masuk, selesaikan 3 insiden di atas:
1. **Uji Foreign Key:** Jalankan perintah `INSERT` ke tabel `transaksi` dengan `id_menu = 999`. Amati pesan error yang muncul dan tuliskan penjelasan singkat (1–2 kalimat) mengapa database menolak data tersebut.
2. **Update Harga:** Ubah harga menu `Americano` dari `18000` menjadi `20000`.
3. **Hapus Data Salah:** Hapus data transaksi atas nama `Salah Input` (`id_transaksi = 9`).

---

## Misi Hari 4: Laporan Cepat Evaluasi Mingguan (Built-in Functions)

### Skenario
Siang ini Mbak Dina harus ikut rapat singkat bersama investor. Ia belum butuh rincian panjang, cukup angka-angka ringkasan cepat dan daftar transaksi bulan Februari yang format teksnya rapi untuk langsung ditempel ke slide presentasi.

### Tugas Kamu
Gunakan fungsi bawaan (*built-in functions*) SQL lengkap dengan alias kolom (`AS`) yang mudah dibaca:
1. Dari tabel `menu`, buat **1 query** yang menampilkan:
   * Total jumlah menu (`COUNT`).
   * Harga menu termahal (`MAX`).
   * Harga menu termurah (`MIN`).
   * Rata-rata harga seluruh menu yang dibulatkan tanpa angka desimal (`ROUND` + `AVG`).
2. Dari tabel `transaksi`, tampilkan total seluruh unit produk yang terjual (`SUM`) dan jumlah transaksi yang terjadi (`COUNT`).
3. Tampilkan daftar transaksi khusus **bulan Februari 2026** (gunakan fungsi tanggal seperti `MONTH`/`YEAR` atau `EXTRACT`), lalu buat kolom baru bernama `label_pembelian` dengan format huruf kapital seperti `BUDI (4 ITEM)` menggunakan `UPPER` dan `CONCAT`.

---

## Misi Hari 5: Merapikan Katalog & Struk Lintas Tabel (INNER JOIN)

### Skenario
Mbak Dina mengeluh saat melihat tabel `transaksi` mentah: *"Ini yang tampil cuma `id_menu = 1` dan `id_kategori = 2`, aku tidak hafal kodenya! Bisa tidak ditampilkan langsung nama menu, nama kategori, dan total bayarnya?"*

### Tugas Kamu
Gunakan `INNER JOIN` (dan alias tabel agar query rapi) untuk menyatukan data dari beberapa tabel:
1. **JOIN 2 Tabel (Katalog Menu):** Gabungkan tabel `menu` dan `kategori` untuk menampilkan `nama_menu`, `nama_kategori`, dan `harga`. Urutkan dari harga termahal ke termurah.
2. **JOIN 3 Tabel (Laporan Struk):** Gabungkan tabel `transaksi`, `menu`, dan `kategori` untuk menampilkan:
   * `tanggal_transaksi`
   * `nama_pelanggan`
   * `nama_menu`
   * `nama_kategori`
   * `jumlah_beli`
   * `harga`
   * Kolom kalkulasi `subtotal` (`jumlah_beli * harga`)
   
   Urutkan hasilnya dari `tanggal_transaksi` paling baru.

---

## Misi Hari 6: Audit Menu "Sepi Peminat" untuk Promo (LEFT JOIN & NULL)

### Skenario
Menjelang akhir bulan, Mas Raka ingin mengadakan promo *"Beli 1 Gratis 1"* khusus untuk menu-menu yang kurang laku. Masalahnya, query `INNER JOIN` kemarin hanya menampilkan menu yang **pernah dibeli**, sehingga menu yang belum laku sama sekali malah hilang dari laporan!

### Tugas Kamu
Gunakan `LEFT JOIN` antara tabel `menu` dan `transaksi` untuk membantu Mas Raka melakukan audit:
1. Tampilkan **seluruh daftar menu** beserta total jumlah unit yang pernah terjual (`GROUP BY`). Pastikan menu yang belum pernah dibeli tetap muncul dengan angka `0`, bukan `NULL` (gunakan `COALESCE` atau `IFNULL`).
2. Tampilkan khusus daftar `nama_menu` dan `harga` untuk menu yang **belum pernah terjual sama sekali** (gunakan `LEFT JOIN` dengan filter `WHERE ... IS NULL`).

---

## Misi Hari 7: Presentasi Akhir PKL — Laporan Manajerial (GROUP BY, HAVING & Subquery)

### Skenario
Ini hari terakhirmu di minggu pertama! Mas Raka dan Mbak Dina memintamu menyiapkan dua analisis bisnis strategis untuk menentukan arah penjualan bulan depan. Mereka berpesan agar query kamu bersifat dinamis—**tidak boleh menuliskan angka rata-rata secara manual (*hardcode*)** supaya tetap akurat jika bulan depan ada menu baru.

### Tugas Kamu
1. **Analisis Performa Kategori:** Gabungkan tabel `kategori`, `menu`, dan `transaksi` untuk menampilkan setiap `nama_kategori` beserta:
   * Jumlah transaksi (`COUNT`).
   * Total unit terjual (`SUM`).
   * Rata-rata unit per transaksi yang dibulatkan 1 angka di belakang koma (`ROUND` + `AVG`).
   * Total omzet (`SUM(jumlah_beli * harga)`).
   * Saring hasilnya menggunakan `HAVING` agar hanya menampilkan kategori dengan total omzet **lebih dari Rp200.000**, diurutkan dari omzet tertinggi.
2. **Daftar Menu Premium:** Tampilkan `nama_menu`, `nama_kategori`, dan `harga` khusus untuk menu yang memiliki harga **di atas rata-rata harga seluruh menu** (kombinasikan `INNER JOIN` dengan *subquery* `AVG`).

---
