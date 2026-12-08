# Tugas: Aplikasi CRUD Kasir

## 1. Deskripsi

Buat aplikasi kasir sederhana untuk mengelola data produk yang dicatat dalam transaksi kasir. Aplikasi harus mendukung pengelolaan data secara manual, import data dari CSV, serta export data ke CSV dan JSON yang dilengkapi ringkasan.

## 2. Struktur Data

Setiap data kasir memiliki informasi berikut:

| Field | Tipe Data | Keterangan |
| --- | --- | --- |
| Nama Produk | String | Nama produk yang dicatat. |
| Jumlah | Integer | Jumlah produk. |
| Harga | Number | Harga satuan produk. |
| Total Harga | Number | Hasil perkalian jumlah dan harga satuan. |

Total harga dihitung secara otomatis oleh sistem:

```text
Total Harga = Jumlah × Harga
```

## 3. Kebutuhan Fitur

### 3.1. CRUD Data Kasir

- [ ] **Create:** Menambahkan data produk secara manual.
- [ ] **Read:** Menampilkan daftar data kasir dalam bentuk tabel atau daftar.
- [ ] **Update:** Mengubah nama produk, jumlah, dan harga.
- [ ] **Delete:** Menghapus data kasir.
- [ ] Menghitung ulang total harga secara otomatis ketika jumlah atau harga berubah.

### 3.2. Import CSV

- [ ] Pengguna dapat memilih dan mengunggah file CSV.
- [ ] Sistem membaca data nama produk, jumlah, dan harga dari file.
- [ ] Sistem melakukan validasi format file dan isi data.
- [ ] Data yang berhasil di-import ditambahkan ke daftar data kasir.
- [ ] Total harga dihitung oleh sistem, bukan diambil begitu saja dari file.
- [ ] Sistem menampilkan informasi apabila import berhasil atau gagal, termasuk alasan kegagalan jika ada.

Contoh format CSV untuk import:

```csv
nama_produk,jumlah,harga
Kopi,2,15000
Roti,3,10000
Air Mineral,1,5000
```

### 3.3. Export CSV dan JSON

- [ ] Pengguna dapat melakukan export dalam format CSV.
- [ ] Pengguna dapat melakukan export dalam format JSON.
- [ ] Pengguna dapat memilih satu, beberapa, atau seluruh data kasir untuk di-export.
- [ ] File hasil export memuat detail data yang dipilih beserta ringkasannya.
- [ ] Ringkasan dihitung berdasarkan data yang di-export, bukan seluruh data yang ada di aplikasi.

Informasi ringkasan:

| Informasi | Keterangan |
| --- | --- |
| Total Data | Jumlah baris data yang di-export. |
| Total Jumlah Produk | Penjumlahan jumlah produk dari seluruh baris yang di-export. |
| Grand Total | Penjumlahan total harga dari seluruh baris yang di-export. |

## 4. Contoh Hasil Export

### 4.1. CSV

Contoh berikut menggunakan kolom `tipe` untuk membedakan detail produk dan ringkasan dalam satu file CSV dengan struktur kolom yang konsisten.

```csv
tipe,nama_produk,jumlah,harga,total_harga,keterangan
DATA,Kopi,2,15000,30000,
DATA,Roti,3,10000,30000,
SUMMARY,,2,,,Total Data
SUMMARY,,5,,,Total Jumlah Produk
SUMMARY,,,,60000,Grand Total
```

### 4.2. JSON

```json
{
  "data": [
    {
      "nama_produk": "Kopi",
      "jumlah": 2,
      "harga": 15000,
      "total_harga": 30000
    },
    {
      "nama_produk": "Roti",
      "jumlah": 3,
      "harga": 10000,
      "total_harga": 30000
    }
  ],
  "summary": {
    "total_data": 2,
    "total_jumlah_produk": 5,
    "grand_total": 60000
  }
}
```

## 5. Validasi Data

- Nama produk wajib diisi.
- Jumlah wajib berupa bilangan bulat lebih dari 0.
- Harga wajib berupa angka yang tidak negatif.
- Total harga tidak dapat diubah secara manual.
- Data CSV yang tidak valid tidak boleh disimpan sebagai data kasir.
- Export tidak dapat dilakukan jika tidak ada data yang dipilih atau tersedia untuk di-export.

## 6. Acceptance Criteria

Tugas dinyatakan selesai apabila:

- [ ] Pengguna dapat menambah, melihat, mengubah, dan menghapus data kasir.
- [ ] Total harga selalu sesuai dengan jumlah dikalikan harga satuan.
- [ ] Pengguna dapat melakukan import data dari CSV yang valid.
- [ ] Sistem dapat menangani input manual dan file CSV yang tidak valid.
- [ ] Pengguna dapat melakukan export satu, beberapa, atau seluruh data dalam format CSV dan JSON.
- [ ] Setiap file hasil export memiliki detail data dan ringkasan yang sesuai dengan data yang dipilih.
- [ ] Total data, total jumlah produk, dan grand total pada ringkasan dihitung dengan benar.

## 7. Catatan Implementasi

- Teknologi, framework, database, dan desain antarmuka tidak ditentukan dalam tugas ini.
- Format nama kolom dan struktur export di atas merupakan contoh acuan.
- Fitur seperti login, pembayaran, manajemen stok, dan cetak struk berada di luar cakupan tugas ini.
