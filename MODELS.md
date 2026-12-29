# Desain Skema Database - Sistem Billing ISP

## Ringkasan Arsitektur & Aturan Bisnis

- **Siklus Tagihan:** Terbit setiap hari terakhir di bulan berjalan (tgl 28/29/30/31) dan jatuh tempo pada **tanggal 10 bulan berikutnya**. Isolir otomatis berjalan pada tanggal **11 pukul 00:01**.
- **Sinkronisasi MikroTik:** Dua arah (_Two-Way Sync_). Perubahan di aplikasi langsung dikirim ke MikroTik (_push_), sedangkan perubahan/penambahan dari Winbox ditarik secara berkala (_pull_).
- **Penanganan Tunggakan:** Menggunakan tabel terpisah (`customer_arrears`) untuk mencatat sisa hutang lama/manual di lapangan agar pembukuan bulanan sistem baru tetap bersih.

---

## 1. Entity Relationship (Relasi Antar Tabel)

- `routers` **1 : N** `subscriptions` (Satu router MikroTik melayani banyak langganan PPPoE)
- `customers` **1 : N** `subscriptions` (Satu pelanggan bisa berlangganan lebih dari satu titik/akun)
- `packages` **1 : N** `subscriptions` (Satu paket internet digunakan oleh banyak pelanggan)
- `subscriptions` **1 : N** `invoices` (Satu langganan menghasilkan satu tagihan rutin tiap bulan)
- `invoices` **1 : N** `invoice_items` (Satu tagihan bisa memiliki rincian biaya bulanan, denda, atau cicilan tunggakan)
- `invoices` **1 : N** `payments` (Satu tagihan mendukung pembayaran lunas maupun cicilan)
- `subscriptions` **1 : N** `customer_arrears` (Mencatat riwayat tunggakan lama sebelum migrasi sistem)

---

## 2. Detail Struktur Tabel

### A. `routers` (Perangkat MikroTik)

Menyimpan kredensial koneksi API router agar mendukung multi-router di masa depan.

| Nama Kolom           | Tipe Data   | Keterangan / Aturan                                  |
| :------------------- | :---------- | :--------------------------------------------------- |
| `id`                 | BigInt (PK) | Primary Key, Auto Increment                          |
| `name`               | String      | Nama router (contoh: `Router-Pusat-Batu`)            |
| `ip_address`         | String      | IP Address / Domain VPN router                       |
| `api_port`           | Integer     | Port API MikroTik (default: `8728` / `8729`)         |
| `username`           | String      | Username API MikroTik                                |
| `password_encrypted` | Text        | Password API yang sudah dienkripsi                   |
| `isolated_profile`   | String      | Nama _profile_ PPPoE untuk isolir (contoh: `ISOLIR`) |
| `is_active`          | Boolean     | Status aktif router (`true` / `false`)               |
| `last_sync_at`       | Timestamp   | Waktu terakhir sukses melakukan _pull sync_          |
| `created_at`         | Timestamp   | Waktu data dibuat                                    |
| `updated_at`         | Timestamp   | Waktu data diubah                                    |

---

### B. `customers` (Data Pelanggan)

Menyimpan profil identitas pelanggan.

| Nama Kolom      | Tipe Data         | Keterangan / Aturan                                                                   |
| :-------------- | :---------------- | :------------------------------------------------------------------------------------ |
| `id`            | BigInt (PK)       | Primary Key, Auto Increment                                                           |
| `customer_code` | String (Unique)   | Kode unik pelanggan (contoh: `ISP-2026001`)                                           |
| `full_name`     | String            | Nama lengkap pelanggan                                                                |
| `phone`         | String            | Nomor WhatsApp aktif (format `628xxx`) untuk notifikasi                               |
| `email`         | String (Nullable) | Email pelanggan (opsional)                                                            |
| `address`       | Text              | Alamat lengkap pemasangan                                                             |
| `nik`           | String (Nullable) | Nomor KTP (opsional)                                                                  |
| `is_draft`      | Boolean           | `true` jika akun otomatis terbuat dari tarik data MikroTik dan butuh dilengkapi admin |
| `status`        | Enum              | `active`, `inactive`, `blacklisted`                                                   |
| `created_at`    | Timestamp         | Waktu data dibuat                                                                     |
| `updated_at`    | Timestamp         | Waktu data diubah                                                                     |

---

### C. `packages` (Katalog Paket Internet)

Menyimpan daftar harga dan nama profil bandwidth yang terhubung ke MikroTik.

| Nama Kolom         | Tipe Data     | Keterangan / Aturan                                |
| :----------------- | :------------ | :------------------------------------------------- |
| `id`               | BigInt (PK)   | Primary Key, Auto Increment                        |
| `name`             | String        | Nama paket (contoh: `Home 20 Mbps`)                |
| `speed_label`      | String        | Label kecepatan (contoh: `20M/20M`)                |
| `price`            | Decimal(12,2) | Harga bulanan paket                                |
| `mikrotik_profile` | String        | Nama _PPP Profile_ di MikroTik (wajib sama persis) |
| `is_active`        | Boolean       | Status paket masih dijual atau tidak               |
| `created_at`       | Timestamp     | Waktu data dibuat                                  |
| `updated_at`       | Timestamp     | Waktu data diubah                                  |

---

### D. `subscriptions` (Langganan & Sinkronisasi PPPoE)

Tabel inti yang menghubungkan pelanggan, paket, dan akun PPPoE di MikroTik.

| Nama Kolom           | Tipe Data         | Keterangan / Aturan                                                               |
| :------------------- | :---------------- | :-------------------------------------------------------------------------------- |
| `id`                 | BigInt (PK)       | Primary Key, Auto Increment                                                       |
| `customer_id`        | BigInt (FK)       | Relasi ke tabel `customers`                                                       |
| `router_id`          | BigInt (FK)       | Relasi ke tabel `routers`                                                         |
| `package_id`         | BigInt (FK)       | Relasi ke tabel `packages`                                                        |
| `pppoe_username`     | String (Unique)   | Username PPPoE di MikroTik                                                        |
| `pppoe_password`     | String            | Password PPPoE di MikroTik                                                        |
| `mikrotik_secret_id` | String (Nullable) | Internal `.id` dari MikroTik (contoh: `*1F`) sebagai kunci pencocokan saat _sync_ |
| `remote_address`     | String (Nullable) | IP Static PPPoE jika diatur manual                                                |
| `installation_date`  | Date              | Tanggal aktif pemasangan                                                          |
| `status`             | Enum              | `active` (normal), `isolated` (terisolir), `terminated` (putus)                   |
| `sync_status`        | Enum              | `synced`, `pending_push` (menunggu dikirim ke MikroTik), `error`                  |
| `sync_error_message` | Text (Nullable)   | Pesan error jika gagal sinkron ke router                                          |
| `created_at`         | Timestamp         | Waktu data dibuat                                                                 |
| `updated_at`         | Timestamp         | Waktu data diubah                                                                 |

---

### E. `invoices` (Tagihan Bulanan)

Mencatat tagihan yang terbit setiap akhir bulan (tgl 30) dan jatuh tempo tgl 10 bulan berikutnya.

| Nama Kolom        | Tipe Data            | Keterangan / Aturan                                                                   |
| :---------------- | :------------------- | :------------------------------------------------------------------------------------ |
| `id`              | BigInt (PK)          | Primary Key, Auto Increment                                                           |
| `invoice_number`  | String (Unique)      | Nomor invoice (contoh: `INV/202601/0001`)                                             |
| `subscription_id` | BigInt (FK)          | Relasi ke tabel `subscriptions`                                                       |
| `billing_period`  | String               | Periode bulan tagihan (format: `YYYY-MM`, contoh: `2026-01`)                          |
| `issued_date`     | Date                 | Tanggal terbit tagihan (hari terakhir di bulan tersebut)                              |
| `due_date`        | Date                 | Tanggal jatuh tempo (tanggal `10` bulan berikutnya)                                   |
| `subtotal`        | Decimal(12,2)        | Total sebelum diskon/pajak                                                            |
| `discount`        | Decimal(12,2)        | Potongan harga (default `0`)                                                          |
| `total_amount`    | Decimal(12,2)        | Total akhir yang harus dibayar                                                        |
| `paid_amount`     | Decimal(12,2)        | Total yang sudah dibayarkan (default `0`)                                             |
| `status`          | Enum                 | `unpaid`, `partial` (cicil), `paid` (lunas), `overdue` (lewat tgl 10), `void` (batal) |
| `paid_at`         | Timestamp (Nullable) | Waktu pelunasan penuh                                                                 |
| `created_at`      | Timestamp            | Waktu data dibuat                                                                     |
| `updated_at`      | Timestamp            | Waktu data diubah                                                                     |

---

### F. `invoice_items` (Rincian Item Tagihan)

Memecah komponen biaya dalam satu invoice agar transparan.

| Nama Kolom    | Tipe Data     | Keterangan / Aturan                                                                  |
| :------------ | :------------ | :----------------------------------------------------------------------------------- |
| `id`          | BigInt (PK)   | Primary Key, Auto Increment                                                          |
| `invoice_id`  | BigInt (FK)   | Relasi ke tabel `invoices`                                                           |
| `item_type`   | Enum          | `monthly_fee`, `installation_fee`, `arrear_installment` (cicilan tunggakan), `other` |
| `description` | String        | Keterangan item (contoh: `Paket Home 20 Mbps - Jan 2026`)                            |
| `amount`      | Decimal(12,2) | Nominal item                                                                         |
| `created_at`  | Timestamp     | Waktu data dibuat                                                                    |

---

### G. `payments` (Riwayat Pembayaran)

Mencatat setiap transaksi uang masuk dari pelanggan.

| Nama Kolom         | Tipe Data             | Keterangan / Aturan                                                              |
| :----------------- | :-------------------- | :------------------------------------------------------------------------------- |
| `id`               | BigInt (PK)           | Primary Key, Auto Increment                                                      |
| `payment_code`     | String (Unique)       | Kode bukti bayar (contoh: `PAY-20260205-001`)                                    |
| `invoice_id`       | BigInt (FK)           | Relasi ke tabel `invoices`                                                       |
| `arrear_id`        | BigInt (FK, Nullable) | Diisi jika pembayaran ditujukan langsung untuk melunasi tabel `customer_arrears` |
| `amount_paid`      | Decimal(12,2)         | Nominal uang yang diterima                                                       |
| `payment_method`   | Enum                  | `cash` (kolektor/lapangan), `transfer`, `payment_gateway`                        |
| `payment_date`     | Timestamp             | Waktu pembayaran dilakukan                                                       |
| `reference_number` | String (Nullable)     | Nomor referensi bank / ID transaksi Payment Gateway                              |
| `collected_by`     | String (Nullable)     | Nama admin atau petugas lapangan yang menerima uang                              |
| `notes`            | Text (Nullable)       | Catatan tambahan                                                                 |
| `created_at`       | Timestamp             | Waktu data dibuat                                                                |

---

### H. `customer_arrears` (Data Tunggakan Lapangan / Sistem Lama)

Tabel khusus untuk menampung piutang pelanggan yang sudah menumpuk sebelum sistem ini berjalan.

| Nama Kolom           | Tipe Data       | Keterangan / Aturan                                             |
| :------------------- | :-------------- | :-------------------------------------------------------------- |
| `id`                 | BigInt (PK)     | Primary Key, Auto Increment                                     |
| `subscription_id`    | BigInt (FK)     | Relasi ke tabel `subscriptions`                                 |
| `period_description` | String          | Keterangan bulan menunggak (contoh: `Tunggakan Okt - Des 2025`) |
| `total_arrear`       | Decimal(12,2)   | Total awal tunggakan                                            |
| `remaining_arrear`   | Decimal(12,2)   | Sisa tunggakan yang belum dibayar                               |
| `status`             | Enum            | `unpaid`, `partial`, `settled` (lunas)                          |
| `notes`              | Text (Nullable) | Catatan kesepakatan cicilan di lapangan                         |
| `created_at`         | Timestamp       | Waktu data dibuat                                               |
| `updated_at`         | Timestamp       | Waktu data diubah                                               |

---

### I. `mikrotik_sync_logs` (Log Audit Sinkronisasi - Opsional namun Disarankan)

Mencatat riwayat sinkronisasi untuk memudahkan _debugging_ jika ada data PPPoE yang tidak cocok.

| Nama Kolom       | Tipe Data       | Keterangan / Aturan                                  |
| :--------------- | :-------------- | :--------------------------------------------------- |
| `id`             | BigInt (PK)     | Primary Key, Auto Increment                          |
| `router_id`      | BigInt (FK)     | Relasi ke tabel `routers`                            |
| `direction`      | Enum            | `app_to_mikrotik` (Push) / `mikrotik_to_app` (Pull)  |
| `action`         | Enum            | `create`, `update`, `isolate`, `unisolate`, `delete` |
| `pppoe_username` | String          | Username yang diproses                               |
| `status`         | Enum            | `success`, `failed`                                  |
| `payload`        | Text (Nullable) | Data JSON yang dikirim/diterima                      |
| `error_message`  | Text (Nullable) | Detail pesan error jika gagal                        |
| `created_at`     | Timestamp       | Waktu eksekusi                                       |
