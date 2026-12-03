# Tugas Praktik PHP OOP: Mini POS & Order Fulfillment Engine

**Target:** Peserta PKL (Menengah – Lanjutan)  
**Topik:** Object-Oriented Programming (OOP), Prinsip SOLID, Array, & File Handling (JSON, TXT, CSV)  
**Lingkungan:** PHP 8.1+ (Native PHP, tanpa Framework dan tanpa Database SQL)

---

## 1. Tujuan Pembelajaran
Setelah menyelesaikan tugas ini, peserta diharapkan mampu:
1. Menerapkan 4 pilar OOP (*Encapsulation, Inheritance, Abstraction, Polymorphism*) secara tepat guna.
2. Memisahkan tanggung jawab antar kelas (*Single Responsibility Principle*) dan menerapkan *Dependency Injection*.
3. Menggunakan *Interface* dan *Abstract Class* untuk membangun kode yang mudah dikembangkan (*Open/Closed Principle*).
4. Mengelola persistensi data menggunakan file **JSON**, **TXT**, dan **CSV** tanpa merusak struktur objek.
5. Menangani kesalahan bisnis secara bersih menggunakan *Custom Exception*.

---

## 2. Deskripsi Studi Kasus
Anda diminta membangun sebuah sistem pemrosesan pesanan (*Order Fulfillment Engine*) untuk sebuah toko *hybrid* yang menjual dua jenis produk berbeda:
1. **Produk Fisik (`PhysicalProduct`):** Memiliki berat (gram), stok terbatas, dan dikenakan ongkos kirim berdasarkan berat. Saat pesanan diproses, stok wajib berkurang.
2. **Produk Digital (`DigitalProduct`):** Tidak memiliki ongkos kirim, stok tidak terbatas, dan saat pesanan diproses akan menghasilkan **kode lisensi unik** (contoh: `LIC-A8F2-901C`).

Seluruh katalog produk disimpan di file `storage/products.json`, sedangkan hasil transaksi dapat diekspor ke dalam bentuk struk teks (`.txt`) atau laporan penjualan (`.csv`).

---

## 3. Aturan Main & Persyaratan Teknis Wajib
1. **Strict Typing:** Setiap file PHP wajib diawali dengan `declare(strict_types=1);` serta menggunakan *type hinting* lengkap pada properti, parameter, dan *return type*.
2. **PSR-4 Autoloading:** Dilarang menumpuk `require_once` secara manual di setiap file. Gunakan *namespace* (`App\Entity`, `App\Contract`, `App\Service`, dll.) dan buat file `autoload.php` menggunakan `spl_autoload_register()` (atau gunakan Composer).
3. **Pemisahan Output:** Dilarang keras menggunakan `echo`, `print_r`, `var_dump`, atau `die()` di dalam kelas bisnis (`Entity`, `Service`, `Repository`, `Discount`, `Exporter`). Seluruh proses menampilkan output ke layar hanya boleh dilakukan di file `index.php`.
4. **Tanpa Cek Tipe Manual di Service:** Di dalam `CheckoutService`, dilarang menggunakan pengecekan `instanceof` atau `if ($type === 'physical')` untuk membedakan produk fisik dan digital. Manfaatkan *polymorphism*.

---

## 4. Spesifikasi Arsitektur OOP

### A. Entity & Enum (`src/Entity/`)
* **`OrderStatus` (Enum PHP 8.1+):** Memiliki 3 status: `DRAFT`, `PAID`, dan `CANCELLED`.
* **`OrderItem`:**
  * Menyimpan objek `AbstractProduct` dan `int $quantity`.
  * Constructor wajib memvalidasi bahwa `$quantity >= 1` (lempar `\InvalidArgumentException` jika kurang dari 1).
  * Memiliki method `getSubtotal(): int` (`harga * quantity`).
* **`Order`:**
  * Semua properti (`id`, `items`, `status`, `createdAt`) wajib `private`.
  * `addItem(AbstractProduct $product, int $qty): void` — wajib melempar `InvalidOrderStateException` jika status order bukan `OrderStatus::DRAFT`.
  * `markAsPaid(): void` — mengubah status menjadi `PAID` (hanya boleh dari `DRAFT`).
  * `getSubtotal(): int` dan `getTotalShippingCost(): int`.

### B. Abstract Class & Pewarisan (`src/Entity/`)
Buat `abstract class AbstractProduct` dengan properti `protected` (`sku`, `name`, `price`) serta dua method abstrak:
```php
abstract public function calculateShippingCost(int $qty): int;
abstract public function fulfill(int $qty): string;
```
Turunkan menjadi 2 kelas konkret:
1. **`PhysicalProduct`:**
   * Properti tambahan: `int $weightGram`, `int $stock`.
   * `calculateShippingCost(int $qty)`: Hitung total berat (`$weightGram * $qty`), lalu kenakan biaya **Rp10.000 per kelipatan 1.000 gram** (dibulatkan ke atas menggunakan `ceil`).
   * `fulfill(int $qty)`: Jika `$qty > $this->stock`, lempar `OutOfStockException`. Jika cukup, kurangi stok dan kembalikan catatan pemenuhan (misal: `"Kirim {$qty}x {$this->name} (Sisa stok: {$this->stock})"`).
2. **`DigitalProduct`:**
   * Properti tambahan: `string $downloadUrl`.
   * `calculateShippingCost(int $qty)`: Selalu mengembalikan `0`.
   * `fulfill(int $qty)`: Menghasilkan kode lisensi unik sebanyak `$qty` (misal format `LIC-XXXX-XXXX`) beserta link downloadnya.

### C. Interface & Implementasi (`src/Contract/`, `src/Discount/`, `src/Repository/`, `src/Exporter/`)
1. **`DiscountStrategyInterface`**
   * Method: `calculate(int $subtotal): int` dan `getLabel(): string`.
   * Implementasi di `src/Discount/`:
     * `PercentageDiscount`: Diskon persentase dengan batas maksimal potongan (*cap*).
     * `MinimumSpendDiscount`: Potongan nominal tetap jika subtotal mencapai batas minimum tertentu.
     * `NoDiscount`: Selalu mengembalikan `0` (*Null Object Pattern*).
2. **`ProductRepositoryInterface`**
   * Method: `findBySku(string $sku): AbstractProduct`, `save(AbstractProduct $product): void`, `findAll(): array`.
   * Implementasi di `src/Repository/JsonProductRepository.php`: Membaca dan menulis ke `storage/products.json`. Wajib merekonstruksi data array JSON menjadi objek `PhysicalProduct` atau `DigitalProduct` berdasarkan key `"type"`. Lempar `ProductNotFoundException` jika SKU tidak ditemukan.
3. **`ReceiptExporterInterface`**
   * Method: `export(Order $order, array $fulfillmentNotes, int $discountAmount, string $discountLabel): string` (mengembalikan path file yang dihasilkan).
   * Implementasi di `src/Exporter/`:
     * `TxtReceiptExporter`: Menulis struk belanja rapi ke `storage/receipts/TRX-{orderId}.txt`.
     * `CsvSalesReporter`: Menambahkan 1 baris ringkasan transaksi ke `storage/sales.csv` menggunakan `fputcsv()`.

### D. Service & Dependency Injection (`src/Service/CheckoutService.php`)
* `CheckoutService` **tidak boleh** melakukan `new JsonProductRepository()` atau `new TxtReceiptExporter()` di dalamnya.
* Dependensi wajib disuntikkan melalui constructor menggunakan *Interface*:
  ```php
  final class CheckoutService
  {
      public function __construct(
          private ProductRepositoryInterface $productRepo,
          private ReceiptExporterInterface $exporter
      ) {}

      public function checkout(Order $order, DiscountStrategyInterface $discount): array
      {
          // 1. Pastikan status order masih DRAFT
          // 2. Jalankan fulfill() untuk tiap item (jika gagal/stok habis, transaksi batal)
          // 3. Hitung subtotal, total ongkir, potongan diskon, dan grand total
          // 4. Simpan pembaruan produk via $this->productRepo->save()
          // 5. Ubah status order menjadi PAID
          // 6. Ekspor bukti transaksi via $this->exporter->export()
          // 7. Return ringkasan transaksi dalam bentuk array asosiatif
      }
  }
  ```

### E. Custom Exceptions (`src/Exception/`)
Buat minimal 3 kelas *exception* turunan `\DomainException`:
* `ProductNotFoundException`
* `OutOfStockException`
* `InvalidOrderStateException`

---

## 5. Struktur Folder yang Diharapkan
```text
mini-pos-oop/
├── src/
│   ├── Contract/
│   │   ├── DiscountStrategyInterface.php
│   │   ├── ProductRepositoryInterface.php
│   │   └── ReceiptExporterInterface.php
│   ├── Discount/
│   │   ├── MinimumSpendDiscount.php
│   │   ├── NoDiscount.php
│   │   └── PercentageDiscount.php
│   ├── Entity/
│   │   ├── AbstractProduct.php
│   │   ├── DigitalProduct.php
│   │   ├── Order.php
│   │   ├── OrderItem.php
│   │   ├── OrderStatus.php
│   │   └── PhysicalProduct.php
│   ├── Exception/
│   │   ├── InvalidOrderStateException.php
│   │   ├── OutOfStockException.php
│   │   └── ProductNotFoundException.php
│   ├── Exporter/
│   │   ├── CsvSalesReporter.php
│   │   └── TxtReceiptExporter.php
│   ├── Repository/
│   │   └── JsonProductRepository.php
│   └── Service/
│       └── CheckoutService.php
├── storage/
│   ├── products.json
│   ├── sales.csv
│   └── receipts/
├── autoload.php
└── index.php
```

---

## 6. Data Awal (`storage/products.json`)
Salin data JSON berikut ke dalam file `storage/products.json` sebagai katalog awal:

```json
[
    {
        "type": "physical",
        "sku": "KB-001",
        "name": "Keyboard Mechanical 75%",
        "price": 450000,
        "weightGram": 850,
        "stock": 5
    },
    {
        "type": "physical",
        "sku": "MS-002",
        "name": "Mouse Wireless Ergonomic",
        "price": 175000,
        "weightGram": 250,
        "stock": 2
    },
    {
        "type": "digital",
        "sku": "EB-003",
        "name": "E-Book Mastering PHP 8 OOP",
        "price": 120000,
        "downloadUrl": "https://cdn.toko.test/ebooks/php8-oop.pdf"
    },
    {
        "type": "digital",
        "sku": "CS-004",
        "name": "Video Course Clean Architecture",
        "price": 250000,
        "downloadUrl": "https://cdn.toko.test/courses/clean-arch"
    }
]
```

---

## 7. Skenario Pengujian Wajib (`index.php`)
Di dalam file `index.php`, jalankan 4 skenario uji berikut secara berurutan dengan penanganan `try-catch`:

1. **Skenario 1 — Transaksi Hybrid Normal (TXT Exporter):**
   * Buat Order berisi 1x `KB-001` (Fisik) dan 1x `EB-003` (Digital).
   * Gunakan `PercentageDiscount` (10%, maks potongan Rp50.000) dan `TxtReceiptExporter`.
   * Pastikan stok `KB-001` di `products.json` berkurang menjadi `4`, lisensi E-Book tercetak, dan file struk `.txt` terbentuk.
2. **Skenario 2 — Ganti Strategi Diskon & Exporter (CSV Reporter):**
   * Buat Order berisi 1x `MS-002` (Fisik) dan 1x `CS-004` (Digital).
   * Gunakan `MinimumSpendDiscount` (potongan Rp30.000 untuk minimal belanja Rp300.000) dan `CsvSalesReporter`.
   * Pastikan 1 baris laporan baru tercatat di `storage/sales.csv`.
3. **Skenario 3 — Uji Stok Habis (`OutOfStockException`):**
   * Coba beli 10x `MS-002` (stok tidak cukup).
   * Pastikan `OutOfStockException` tertangkap di `index.php`, pesan error tampil rapi, dan data di `products.json` tidak berubah.
4. **Skenario 4 — Uji Integritas State (`InvalidOrderStateException`):**
   * Coba panggil `$order->addItem(...)` pada objek Order dari Skenario 1 yang statusnya sudah `PAID`.
   * Pastikan `InvalidOrderStateException` tertangkap di `index.php`.

---

## 8. Rubrik Penilaian

| Aspek Penilaian | Bobot | Kriteria Keberhasilan |
| :--- | :---: | :--- |
| **Enkapsulasi & Validasi Domain** | 20% | Properti domain `private`, *strict types* aktif, validasi kuantitas dan transisi status `Order` berjalan ketat. |
| **Abstraksi & Polimorfisme** | 25% | `CheckoutService` bebas dari `instanceof` / pengecekan tipe manual; perilaku produk fisik & digital berjalan lewat method kontrak. |
| **Dependency Injection & SOLID** | 25% | Dependensi disuntikkan via *Interface* di constructor; mudah mengganti diskon atau exporter hanya dari `index.php`. |
| **Exception Handling** | 15% | Seluruh kegagalan bisnis melempar *Custom Exception* yang tepat dan ditangani rapi dengan `try-catch` di `index.php`. |
| **Autoloading & Persistensi File** | 15% | PSR-4 autoloading rapi; pembacaan/penulisan JSON, TXT, dan CSV berjalan akurat tanpa merusak struktur file. |

---

## 9. Instruksi Pengumpulan
1. Pastikan seluruh folder dan file mengikuti struktur di Bagian 5.
2. Bersihkan file sementara hasil uji coba di `storage/receipts/` dan reset `storage/products.json` ke kondisi awal sebelum dikumpulkan (atau sertakan `storage/products.example.json`).
3. Kumpulkan proyek melalui repositori Git (GitHub/GitLab) atau arsip `.zip` sesuai instruksi pembimbing PKL, serta bersiaplah untuk sesi *code review* dan uji penambahan fitur (*live coding* singkat).