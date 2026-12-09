# Modul Latihan SQL Lanjutan (Peserta PKL - Level 3x)

## Studi Kasus: Sistem Order & Logistik Multi-Gudang "NusaMart"

### Latar Belakang Cerita

Setelah berhasil merapikan database kedai kopi di proyek sebelumnya, kamu kini dipindahkan ke proyek utama perusahaan sebagai **Backend & Data Engineer Intern** untuk **NusaMart**—sebuah platform *e-commerce* lokal yang memiliki beberapa gudang di berbagai kota.

Skala masalah di NusaMart jauh lebih rumit dibandingkan kedai kopi:

* Satu pesanan (*order*) bisa berisi **banyak produk sekaligus** dengan diskon yang berbeda-beda (*Many-to-Many*).

* Harga produk bisa berubah sewaktu-waktu, sehingga riwayat transaksi **wajib mencatat harga saat pembelian**, bukan sekadar mengambil harga terbaru dari tabel produk.

* Tim gudang sering mengeluhkan stok menjadi minus akibat transaksi bersamaan yang gagal di tengah jalan.

* Tim logistik kesulitan melacak paket yang sudah dibayar namun belum dikirim, serta menghitung performa *SLA* (lama waktu pengiriman) tiap kurir.

* Tim Growth dan Backend membutuhkan otomatisasi database (*Trigger* & *Stored Procedure*) serta analisis retensi pelanggan (*repeat order*).

Selama **10 hari (10 misi)**, kamu ditantang membangun sistem database relasional yang tangguh, aman secara transaksional, cepat, terotomatisasi, dan mampu menghasilkan analitik tingkat lanjut.

## Misi Hari 1: Arsitektur 6 Tabel, Many-to-Many & Aturan Constraint (DDL)

### Skenario

Lead Engineer memintamu merancang database `db_nusamart` dengan 6 tabel. Ia menekankan agar integritas data dijaga langsung di level database menggunakan `CHECK`, `UNIQUE`, `ON DELETE CASCADE`, dan `ON DELETE RESTRICT`.

### Tugas Kamu

Buat database `db_nusamart` beserta 6 tabel berikut:

1. **Tabel `pelanggan`**

   * `id_pelanggan`: INT, Auto Increment, Primary Key.

   * `nama`: VARCHAR(100), NOT NULL.

   * `kota`: VARCHAR(50), NOT NULL.

   * `tier`: VARCHAR(20), DEFAULT `'Regular'`, tambahkan constraint `CHECK (tier IN ('Regular', 'Silver', 'Gold'))`.

   * `tgl_daftar`: DATE, NOT NULL.

2. **Tabel `gudang`**

   * `id_gudang`: INT, Auto Increment, Primary Key.

   * `nama_gudang`: VARCHAR(100), NOT NULL.

   * `kota_gudang`: VARCHAR(50), NOT NULL.

3. **Tabel `produk`**

   * `id_produk`: INT, Auto Increment, Primary Key.

   * `id_gudang`: INT, NOT NULL, Foreign Key ke `gudang(id_gudang)`.

   * `sku`: VARCHAR(30), NOT NULL, `UNIQUE`.

   * `nama_produk`: VARCHAR(100), NOT NULL.

   * `kategori`: VARCHAR(50), NOT NULL.

   * `harga`: DECIMAL(12, 2), NOT NULL, `CHECK (harga > 0)`.

   * `stok`: INT, NOT NULL, DEFAULT `0`, `CHECK (stok >= 0)`.

4. **Tabel `pesanan`**

   * `id_pesanan`: INT, Auto Increment, Primary Key.

   * `id_pelanggan`: INT, NOT NULL, Foreign Key ke `pelanggan(id_pelanggan)`.

   * `tgl_pesan`: DATE, NOT NULL.

   * `status_pesanan`: VARCHAR(20), NOT NULL, `CHECK (status_pesanan IN ('PENDING', 'PAID', 'SHIPPED', 'COMPLETED', 'CANCELLED'))`.

   * `ongkir`: DECIMAL(10, 2), NOT NULL, DEFAULT `0`.

5. **Tabel `detail_pesanan`** *(Tabel penghubung Many-to-Many antara `pesanan` dan `produk`)*

   * `id_detail`: INT, Auto Increment, Primary Key.

   * `id_pesanan`: INT, NOT NULL, Foreign Key ke `pesanan(id_pesanan)` dengan aturan **`ON DELETE CASCADE`**.

   * `id_produk`: INT, NOT NULL, Foreign Key ke `produk(id_produk)` dengan aturan **`ON DELETE RESTRICT`**.

   * `qty`: INT, NOT NULL, `CHECK (qty > 0)`.

   * `harga_beli`: DECIMAL(12, 2), NOT NULL *(menyimpan harga historis saat transaksi terjadi)*.

   * `diskon_persen`: DECIMAL(5, 2), NOT NULL, DEFAULT `0`, `CHECK (diskon_persen >= 0 AND diskon_persen <= 100)`.

6. **Tabel `pengiriman`**

   * `id_pengiriman`: INT, Auto Increment, Primary Key.

   * `id_pesanan`: INT, NOT NULL, `UNIQUE` *(relasi 1-to-1)*, Foreign Key ke `pesanan(id_pesanan)` dengan **`ON DELETE CASCADE`**.

   * `kurir`: VARCHAR(50), NOT NULL.

   * `tgl_kirim`: DATE, NOT NULL.

   * `tgl_sampai`: DATE *(boleh `NULL` jika masih dalam perjalanan)*.

## Misi Hari 2: Strategi Indexing & Analisis Execution Plan (`EXPLAIN`)

### Skenario

Aplikasi NusaMart mulai mengalami pelambatan saat menampilkan halaman *"Pesanan Saya"* dan saat tim operasional memfilter pesanan berstatus `'PAID'` di rentang tanggal tertentu. Kamu diminta memasang index yang tepat sasaran dan membuktikan efektivitasnya.

### Tugas Kamu

1. Buat *composite index* `idx_pesanan_status_tgl` pada tabel `pesanan(status_pesanan, tgl_pesan)`.

2. Buat *composite index* `idx_produk_kat_harga` pada tabel `produk(kategori, harga)`.

3. Buat index `idx_pengiriman_kurir` pada tabel `pengiriman(kurir)`.

4. Jalankan query `EXPLAIN` untuk perintah pencarian berikut dan catat apakah kolom `key` / *Index Scan* berhasil menggunakan index yang kamu buat:

   ```sql
   EXPLAIN SELECT * FROM pesanan 
   WHERE status_pesanan = 'PAID' AND tgl_pesan >= '2026-03-01';
   ```

5. **Pertanyaan Analisis:** Mengapa index `idx_pesanan_status_tgl` mungkin **tidak terpakai secara optimal** jika seseorang melakukan filter hanya pada kolom `tgl_pesan` tanpa menyertakan `status_pesanan`? Jelaskan singkat (konsep *Leftmost Prefix Rule*).

## Misi Hari 3: Pengisian Data, Uji Constraint & Transaksi ACID (`COMMIT` / `ROLLBACK`)

### Skenario

Sebelum sistem resmi diluncurkan, kamu harus memasukkan data simulasi operasional bulan Februari–Maret 2026, menguji ketahanan *constraint* database, serta mempraktikkan **Database Transaction** agar insiden "pesanan masuk tapi stok gagal berkurang" tidak pernah terjadi lagi.

### Tugas Kamu

Masukkan data berikut ke dalam 6 tabel secara berurutan:

**1. `gudang`**

| id_gudang | nama_gudang | kota_gudang |
| :--- | :--- | :--- |
| 1 | Gudang Pusat Jakarta | Jakarta |
| 2 | Gudang Timur Surabaya | Surabaya |

**2. `pelanggan`**

| id_pelanggan | nama | kota | tier | tgl_daftar |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Ardiansyah | Jakarta | Gold | 2025-11-10 |
| 2 | Bella Pratama | Bandung | Silver | 2025-12-05 |
| 3 | Citra Lestari | Jakarta | Regular | 2026-01-12 |
| 4 | Dimas Saputra | Surabaya | Gold | 2026-01-20 |
| 5 | Eka Wijaya | Bandung | Regular | 2026-02-01 |

**3. `produk`**

| id_produk | id_gudang | sku | nama_produk | kategori | harga | stok |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | ELK-001 | Mouse Wireless Pro | Elektronik | 250000 | 15 |
| 2 | 1 | ELK-002 | Keyboard Mekanikal | Elektronik | 650000 | 8 |
| 3 | 1 | AKS-001 | Laptop Stand Aluminium | Aksesoris | 180000 | 20 |
| 4 | 2 | ELK-003 | Webcam HD 1080p | Elektronik | 400000 | 10 |
| 5 | 2 | AKS-002 | Desk Mat Kulit | Aksesoris | 120000 | 25 |
| 6 | 2 | KBL-001 | Kabel USB-C 2m | Kabel | 75000 | 30 |

**4. `pesanan`**

| id_pesanan | id_pelanggan | tgl_pesan | status_pesanan | ongkir |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 2026-02-05 | COMPLETED | 15000 |
| 2 | 2 | 2026-02-10 | COMPLETED | 20000 |
| 3 | 1 | 2026-02-18 | COMPLETED | 15000 |
| 4 | 3 | 2026-03-01 | SHIPPED | 15000 |
| 5 | 4 | 2026-03-03 | PAID | 12000 |
| 6 | 2 | 2026-03-05 | CANCELLED | 20000 |
| 7 | 4 | 2026-03-08 | COMPLETED | 12000 |

**5. `detail_pesanan`**

| id_detail | id_pesanan | id_produk | qty | harga_beli | diskon_persen |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | 1 | 2 | 250000 | 10 |
| 2 | 1 | 3 | 1 | 180000 | 0 |
| 3 | 2 | 2 | 1 | 650000 | 5 |
| 4 | 3 | 4 | 1 | 400000 | 0 |
| 5 | 3 | 5 | 2 | 120000 | 10 |
| 6 | 4 | 1 | 1 | 250000 | 0 |
| 7 | 4 | 5 | 1 | 120000 | 0 |
| 8 | 5 | 2 | 1 | 650000 | 0 |
| 9 | 6 | 3 | 2 | 180000 | 0 |
| 10 | 7 | 4 | 2 | 400000 | 15 |

**6. `pengiriman`**

| id_pengiriman | id_pesanan | kurir | tgl_kirim | tgl_sampai |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 1 | SiCepat | 2026-02-06 | 2026-02-08 |
| 2 | 2 | JNE | 2026-02-11 | 2026-02-15 |
| 3 | 3 | SiCepat | 2026-02-19 | 2026-02-20 |
| 4 | 4 | JNE | 2026-03-02 | NULL |
| 5 | 7 | SiCepat | 2026-03-09 | 2026-03-11 |

Setelah data masuk, kerjakan 3 skenario pengujian berikut:

1. **Uji `CHECK` Constraint:** Coba ubah stok `Mouse Wireless Pro` menjadi `-5`. Pastikan database menolaknya.

2. **Uji `ON DELETE RESTRICT`:** Coba hapus produk `Mouse Wireless Pro` (`id_produk = 1`). Jelaskan mengapa database melarang penghapusan ini.

3. **Simulasi Transaksi ACID (`ROLLBACK`):**

   * Mulai transaksi (`START TRANSACTION;` atau `BEGIN;`).

   * Kurangi stok `Keyboard Mekanikal` (`id_produk = 2`) sebanyak `3` unit.

   * Cek stoknya dengan `SELECT`, lalu batalkan perubahan dengan `ROLLBACK;`.

   * Cek kembali stoknya untuk memastikan angkanya kembali ke `8`.

## Misi Hari 4: Agregasi Kondisional (`CASE WHEN`) & Performa SLA Logistik

### Skenario

Manajer Keuangan dan Manajer Logistik membutuhkan dua laporan khusus: ringkasan status pesanan dalam format *pivot* (kolom menyamping) serta laporan rata-rata kecepatan pengiriman (*SLA*) tiap kurir.

### Tugas Kamu

1. **Ringkasan Status Pesanan (Conditional Aggregation):** Dalam **1 query** pada tabel `pesanan`, gunakan `COUNT` atau `SUM` yang dikombinasikan dengan `CASE WHEN` untuk menampilkan:

   * `total_pesanan`

   * `pesanan_selesai` (status `'COMPLETED'`)

   * `pesanan_proses` (status `'PAID'` atau `'SHIPPED'`)

   * `pesanan_batal` (status `'CANCELLED'`)

   * `persentase_batal` (dibulatkan 2 angka di belakang koma).

2. **Evaluasi SLA Kurir:** Dari tabel `pengiriman`, tampilkan setiap `kurir`, jumlah paket yang sudah sampai (`tgl_sampai IS NOT NULL`), rata-rata lama pengiriman dalam hari (`DATEDIFF(tgl_sampai, tgl_kirim)` di MySQL atau `tgl_sampai - tgl_kirim` di PostgreSQL), serta durasi pengiriman terlama (`MAX`) dan tercepat (`MIN`).

## Misi Hari 5: JOIN 5 Tabel & Audit Anomali Operasional

### Skenario

Tim Operasional menemukan laporan dari pelanggan bahwa ada pesanan yang sudah dibayar tetapi belum juga dikirim. Di sisi lain, tim Marketing ingin tahu pelanggan mana yang sudah mendaftar tetapi belum pernah belanja sama sekali, serta produk mana yang belum pernah terjual.

### Tugas Kamu

1. **Laporan Invoice Lengkap (INNER JOIN 5 Tabel):** Gabungkan `pesanan`, `pelanggan`, `detail_pesanan`, `produk`, dan `gudang` khusus untuk pesanan yang statusnya **bukan `'CANCELLED'`**. Tampilkan:

   * `id_pesanan`, `tgl_pesan`, `nama` (pelanggan), `nama_produk`, `nama_gudang`, `qty`, `harga_beli`, `diskon_persen`.

   * Kolom kalkulasi `net_subtotal` dengan rumus: `qty * harga_beli * (1 - diskon_persen / 100)`.
     Urutkan berdasarkan `id_pesanan` dan `net_subtotal` terbesar.

2. **Audit Anomali 1 (Paid Tapi Belum Dikirim):** Gunakan `LEFT JOIN` antara `pesanan` dan `pengiriman` untuk menemukan pesanan berstatus `'PAID'` yang belum memiliki data di tabel `pengiriman`.

3. **Audit Anomali 2 (Pelanggan & Produk Pasif):** Buat dua query terpisah menggunakan `LEFT JOIN ... IS NULL` untuk menemukan:

   * Pelanggan yang **belum pernah melakukan pesanan** sama sekali.

   * Produk yang **belum pernah masuk ke `detail_pesanan`** sama sekali.

## Misi Hari 6: Analitik Lanjutan dengan CTE (`WITH`) & Window Functions

### Skenario

Tim Data ingin membuat dashboard peringkat produk terlaris per kategori dan grafik tren pertumbuhan omzet kumulatif (*Running Total*) dari waktu ke waktu. Query `GROUP BY` biasa tidak cukup rapi untuk menampilkan peringkat per grup tanpa menghilangkan detail barisnya.

### Tugas Kamu

1. **Top Produk Per Kategori (`CTE` + `DENSE_RANK`):**

   * Buat CTE bernama `omzet_produk` yang menghitung total `net_subtotal` dan total `qty` terjual untuk setiap produk (abaikan pesanan berstatus `'CANCELLED'`).

   * Dari CTE tersebut, gunakan Window Function `DENSE_RANK() OVER (PARTITION BY kategori ORDER BY total_omzet DESC)` untuk memberi peringkat produk di dalam masing-masing kategori.

   * Tampilkan hanya produk yang masuk **Peringkat 1** di tiap kategori.

2. **Tren Omzet Kumulatif (`Running Total`):**

   * Hitung total omzet bersih (`net_subtotal`) per tanggal pesanan (`tgl_pesan`) untuk pesanan selain `'CANCELLED'`.

   * Tambahkan kolom `omzet_kumulatif` menggunakan `SUM(omzet_harian) OVER (ORDER BY tgl_pesan)` sehingga terlihat akumulasi pendapatan NusaMart dari tanggal pertama hingga terakhir.

## Misi Hari 7: Correlated Subquery & Pembuatan `VIEW` untuk Tim BI

### Skenario

Manajemen ingin mengetahui siapa saja pelanggan "Sultan" yang total belanjanya melampaui rata-rata belanja pelanggan lain **di kota yang sama**. Selain itu, tim *Business Intelligence* (BI) meminta satu tabel virtual (`VIEW`) agar mereka bisa menarik laporan omzet per pelanggan tanpa harus menulis ulang query JOIN yang panjang setiap hari.

### Tugas Kamu

1. **Analisis Pelanggan Di Atas Rata-Rata Kotanya:**

   * Hitung total belanja bersih (`net_subtotal`) masing-masing pelanggan (abaikan status `'CANCELLED'`).

   * Tampilkan `nama`, `kota`, dan `total_belanja` khusus untuk pelanggan yang `total_belanja`-nya **lebih besar dari rata-rata `total_belanja` seluruh pelanggan di kotanya sendiri** (gunakan CTE atau *Correlated Subquery*).

2. **Membuat `VIEW` Eksekutif:**

   * Buat sebuah `VIEW` bernama `v_ringkasan_pelanggan` yang menampilkan: `id_pelanggan`, `nama`, `kota`, `tier`, `jumlah_pesanan_valid` (selain `'CANCELLED'`), dan `total_belanja_bersih` (tampilkan `0` jika belum pernah belanja, gunakan `COALESCE`).

   * Jalankan `SELECT * FROM v_ringkasan_pelanggan ORDER BY total_belanja_bersih DESC;` untuk memverifikasi hasilnya.

## Misi Hari 8: Otomatisasi Audit Log & Sinkronisasi Stok (`TRIGGER`)

### Skenario

Tim Audit Keuangan mengeluhkan adanya perubahan harga produk secara mendadak tanpa ada catatan siapa/kapan harga berubah. Sementara itu, tim Gudang ingin agar setiap kali ada baris baru masuk ke `detail_pesanan`, stok pada tabel `produk` otomatis berkurang tanpa menunggu kode aplikasi.

### Tugas Kamu

1. **Buat Tabel `log_harga_produk`** dengan kolom: `id_log` (PK, Auto Increment), `id_produk`, `harga_lama`, `harga_baru`, `waktu_ubah` (`TIMESTAMP DEFAULT CURRENT_TIMESTAMP`).

2. **Trigger Audit Harga (`AFTER UPDATE`):** Buat trigger `trg_audit_harga` pada tabel `produk`. Setiap kali kolom `harga` diperbarui dan nilainya berubah (`OLD.harga <> NEW.harga`), otomatis masukkan catatan ke tabel `log_harga_produk`.

3. **Trigger Potong Stok (`AFTER INSERT`):** Buat trigger `trg_kurangi_stok` pada tabel `detail_pesanan` agar setiap ada data baru masuk, `stok` pada `produk` otomatis berkurang sebesar `NEW.qty`.

4. **Pengujian:** Ubah harga `Kabel USB-C 2m` (`id_produk = 6`) menjadi `85000`, lalu cek isi tabel `log_harga_produk` untuk memastikan trigger berjalan.

## Misi Hari 9: Enkapsulasi Checkout Aman dengan `STORED PROCEDURE`

### Skenario

Developer aplikasi mobile sering melakukan kesalahan urutan query saat *checkout*, sehingga kadang data di tabel `pesanan` terbuat tetapi `detail_pesanan` gagal masuk. Lead Engineer memintamu membuat satu **Stored Procedure** di sisi database agar proses *checkout* berjalan atomik (berhasil semua atau batal semua).

### Tugas Kamu

1. Buat Stored Procedure bernama `sp_checkout_tunggal` yang menerima 4 parameter input:
   * `p_id_pelanggan` (INT)
   * `p_id_produk` (INT)
   * `p_qty` (INT)
   * `p_ongkir` (DECIMAL)

2. Di dalam procedure tersebut, terapkan alur berikut:
   * Cek ketersediaan `stok` dan ambil `harga` terbaru dari tabel `produk` untuk `p_id_produk`.
   * Jika `stok < p_qty`, batalkan proses dan munculkan pesan error (misal `SIGNAL SQLSTATE '45000'` di MySQL atau `RAISE EXCEPTION` di PostgreSQL).
   * Jika stok cukup, jalankan dalam blok transaksi: masukkan baris baru ke `pesanan` (status `'PAID'`, tanggal hari ini), ambil ID pesanan yang baru terbentuk (`LAST_INSERT_ID()` / `RETURNING id_pesanan`), lalu masukkan item ke `detail_pesanan` (dengan `diskon_persen = 0`).

3. **Pengujian:** Panggil procedure tersebut 2 kali:
   * **Kasus Gagal:** Beli `Keyboard Mekanikal` (`id_produk = 2`) sebanyak `99` unit (harus ditolak karena stok hanya 8).
   * **Kasus Berhasil:** Pelanggan `Eka Wijaya` (`id_pelanggan = 5`) membeli `Kabel USB-C 2m` (`id_produk = 6`) sebanyak `2` unit dengan ongkir `15000`. Verifikasi bahwa pesanan masuk dan stok `Kabel USB-C 2m` otomatis berkurang (berkat trigger Misi 8).

## Misi Hari 10: Presentasi Akhir — Analisis Retensi & Repeat Order (`LAG` & Cohort)

### Skenario

Ini adalah misi terakhirmu! Sebelum penutupan PKL, tim *Growth & Marketing* meminta analisis perilaku belanja ulang (*repeat order*). Mereka ingin tahu seberapa cepat pelanggan kembali berbelanja sejak transaksi sebelumnya, dan apakah nilai belanja mereka meningkat atau menurun.

### Tugas Kamu

1. **Analisis Jarak Hari & Tren Belanja (`LAG` Window Function):**
   * Buat CTE yang menghitung total nilai belanja bersih (`net_subtotal`) per `id_pesanan` untuk semua pesanan selain `'CANCELLED'`.
   * Gunakan `LAG(tgl_pesan) OVER (PARTITION BY id_pelanggan ORDER BY tgl_pesan)` untuk mengambil tanggal pesanan sebelumnya, lalu hitung selisih harinya (`jarak_hari_order`).
   * Gunakan `LAG(total_pesanan) OVER (PARTITION BY id_pelanggan ORDER BY tgl_pesan)` untuk menghitung `selisih_nilai_belanja` dibanding pesanan sebelumnya.
   * Tampilkan `nama`, `id_pesanan`, `tgl_pesan`, `total_pesanan`, `jarak_hari_order`, dan `selisih_nilai_belanja`.

2. **Segmentasi Loyalitas Pelanggan:**
   * Buat query yang mengelompokkan seluruh pelanggan ke dalam 3 segmen menggunakan `CASE WHEN` berdasarkan jumlah pesanan valid mereka:
     * `0` pesanan $\rightarrow$ `'Belum Belanja'`
     * `1` pesanan $\rightarrow$ `'One-Time Buyer'`
     * `> 1` pesanan $\rightarrow$ `'Repeat Buyer'`
   * Hitung jumlah pelanggan di masing-masing segmen tersebut.
