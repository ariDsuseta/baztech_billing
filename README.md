# Sistem Billing ISP & Manajemen PPPoE MikroTik

Backend API berbasis **FastAPI** untuk mengelola operasional penagihan pelanggan internet (ISP), pencatatan tunggakan, manajemen hak akses staf internal, serta sinkronisasi akun PPPoE dua arah (_two-way sync_) dengan router **MikroTik**.

---

## Fitur Utama & Aturan Bisnis

1. **Manajemen Staf & Hak Akses (_Role-Based Access Control_)**
    - Pemisahan akun pengelola internal (`users`) dari data pelanggan (`customers`).
    - Pembagian peran meliputi **`superadmin`**, **`admin`**, **`technician`**, dan **`collector`** untuk audit pemasangan serta setoran pembayaran tunai.

2. **Siklus Penagihan Seragam (_Monthly Billing Cycle_)**
    - **Penerbitan Tagihan:** Otomatis terbit setiap **hari terakhir di bulan berjalan** (tgl 28/29/30/31).
    - **Jatuh Tempo:** Maksimal pembayaran pada **tanggal 10 bulan berikutnya**.
    - **Auto-Isolir:** Sistem otomatis memindahkan _PPP Profile_ pelanggan ke profil isolir pada **tanggal 11 pukul 00:01** jika tagihan belum lunas (`unpaid` / `overdue`).
    - **Auto-Buka Isolir:** Ketika pembayaran lunas diverifikasi, sistem langsung mengembalikan _PPP Profile_ pelanggan ke paket normal di MikroTik.

3. **Sinkronisasi Dua Arah (_Two-Way Sync_) MikroTik**
    - **App -> MikroTik (_Push_):** Penambahan, perubahan paket, atau isolir akun langganan di aplikasi langsung dieksekusi ke router melalui RouterOS API.
    - **MikroTik -> App (_Pull_):** _Background job_ menarik data `/ppp/secret` secara berkala. Akun baru yang dibuat langsung di Winbox otomatis tercatat sebagai _draft_ pelanggan di database.

4. **Manajemen Tunggakan Lapangan (_Legacy Arrears_)**
    - Pemisahan pencatatan piutang/tunggakan lama sebelum migrasi sistem (`customer_arrears`) agar pembukuan tagihan bulanan tetap rapi dan mendukung skema cicilan.

---

## Tech Stack

- **Framework & Package Manager:** FastAPI (Python 3.11+) & `uv`
- **Database:** MySQL / MariaDB
- **ORM & Migrasi:** SQLAlchemy & Alembic
- **Validasi Data:** Pydantic v2
- **Autentikasi & Keamanan:** JWT (`pwdlib`), Argon2.
- **Integrasi Jaringan:** RouterOS API (`librouteros` / `routeros-api`)
- **Background Scheduler:** APScheduler

---

## Struktur Proyek

Proyek ini menggunakan pola **Domain-Driven Layered Architecture** untuk memisahkan logika bisnis, akses database, dan integrasi eksternal:

    isp-billing-api/
    ├── alembic/                      # File migrasi database (Alembic)
    │   └── versions/
    ├── app/
    │   ├── main.py                   # Entry point FastAPI & registrasi router
    │   ├── core/                     # Konfigurasi inti (env, database, security, exceptions)
    │   ├── modules/                  # Modul fitur bisnis (models, schemas, repository, service, router)
    │   │   ├── auth/                 # Login, JWT token, & proteksi RBAC
    │   │   ├── users/                # Manajemen pengelola (Superadmin, Admin, Teknisi, Kolektor)
    │   │   ├── customers/
    │   │   │   ├── models.py         # SQLAlchemy ORM model (Customer)
    │   │   │   ├── schemas.py        # Pydantic schema (Create, Update, Response)
    │   │   │   ├── repository.py     # Query database murni (CRUD)
    │   │   │   ├── service.py        # Logika bisnis (validasi, generate customer_code)
    │   │   │   └── router.py         # Endpoint API (/api/v1/customers)
    │   │   │
    │   │   ├── packages/             # Katalog paket internet & profil bandwidth
    │   │   ├── routers/              # Manajemen perangkat MikroTik
    │   │   ├── subscriptions/        # Layanan aktif & kredensial PPPoE
    │   │   ├── billing/              # Tagihan bulanan (invoices) & tunggakan (arrears)
    │   │   └── payments/             # Pencatatan transaksi pembayaran
    │   ├── integrations/             # Koneksi ke sistem eksternal
    │   │   ├── mikrotik/             # Client RouterOS API & logika two-way sync
    │   │   └── whatsapp/             # Notifikasi tagihan & isolir via WA Gateway
    │   └── jobs/                     # Scheduled tasks (terbit invoice, auto-isolir, pull sync)
    ├── tests/                        # Unit & integration testing
    ├── .env.example                  # Template konfigurasi environment
    ├── alembic.ini                   # Konfigurasi Alembic
    ├── pyproject.toml                # Konfigurasi proyek & daftar dependency (uv)
    └── uv.lock                       # Lockfile versi dependency (uv)

---

## Pembagian Hak Akses (_Role Matrix_)

| Fitur / Aksi                         | `superadmin` | `admin` | `technician`  | `collector` |
| :----------------------------------- | :----------: | :-----: | :-----------: | :---------: |
| Kelola Router MikroTik & Paket       |      ✅      |   ❌    |      ❌       |     ❌      |
| Kelola Akun Staf (`users`)           |      ✅      |   ❌    |      ❌       |     ❌      |
| Tambah/Edit Pelanggan & Langganan    |      ✅      |   ✅    | ✅ (Aktivasi) |     ❌      |
| Trigger Sync / Cek Status PPPoE      |      ✅      |   ✅    |      ✅       |     ❌      |
| Kelola Tagihan & Input Tunggakan     |      ✅      |   ✅    |      ❌       |     ❌      |
| Terima Pembayaran Tunai (`payments`) |      ✅      |   ✅    |      ❌       |     ✅      |

---

## Panduan Instalasi & Menjalankan Proyek

### 1. Clone & Install Dependencies via `uv`

Perintah `uv sync` akan otomatis membuat `.venv` dan menginstal seluruh paket sesuai `pyproject.toml`:

    git clone <repository-url>
    cd isp-billing-api
    uv sync

### 2. Konfigurasi Environment

Salin file `.env.example` menjadi `.env` dan sesuaikan kredensial database serta kunci enkripsi:

    cp .env.example .env

Contoh isi `.env`:

    APP_NAME="ISP Billing API"
    APP_ENV=development
    DATABASE_URL=mysql+pymysql://root:password@localhost:3306/isp_billing
    SECRET_KEY=ganti_dengan_random_secret_key
    FERNET_KEY=ganti_dengan_key_enkripsi_password_mikrotik

### 3. Jalankan Migrasi Database

    uv run alembic upgrade head

### 4. Jalankan Server Development

    uv run uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

Dokumentasi interaktif API dapat diakses di:

- **Swagger UI:** `http://localhost:8000/docs`
- **ReDoc:** `http://localhost:8000/redoc`

---

## Jadwal Cronjob Otomatis

| Waktu Eksekusi                  | Nama Job            | Deskripsi Tugas                                                                                |
| :------------------------------ | :------------------ | :--------------------------------------------------------------------------------------------- |
| **Setiap 5 Menit**              | `mikrotik_puller`   | Menarik akun PPPoE baru/perubahan dari MikroTik ke database.                                   |
| **Hari Terakhir Bulan (00:05)** | `invoice_generator` | Membuat _invoice_ bulanan untuk seluruh _subscription_ berstatus `active`.                     |
| **Tanggal 11 (00:01)**          | `auto_isolir`       | Mengubah status _invoice_ lewat jatuh tempo menjadi `overdue` dan mengisolir akun di MikroTik. |

---

# Desain Skema Database - Sistem Billing ISP

## 1. Entity Relationship (Relasi Antar Tabel)

- `users` **1 : N** `subscriptions` (Teknisi yang melakukan instalasi baru)
- `users` **1 : N** `payments` (Admin/Kolektor yang menerima setoran pembayaran)
- `routers` **1 : N** `subscriptions` (Satu router MikroTik melayani banyak langganan PPPoE)
- `customers` **1 : N** `subscriptions` (Satu pelanggan bisa berlangganan lebih dari satu titik/akun)
- `packages` **1 : N** `subscriptions` (Satu paket internet digunakan oleh banyak pelanggan)
- `subscriptions` **1 : N** `invoices` (Satu langganan menghasilkan satu tagihan rutin tiap bulan)
- `invoices` **1 : N** `invoice_items` (Satu tagihan bisa memiliki rincian biaya bulanan, denda, atau cicilan tunggakan)
- `invoices` **1 : N** `payments` (Satu tagihan mendukung pembayaran lunas maupun cicilan)
- `subscriptions` **1 : N** `customer_arrears` (Mencatat riwayat tunggakan lama sebelum migrasi sistem)

---

## 2. Detail Struktur Tabel

### A. `users` (Pengelola Internal & Hak Akses)

Menyimpan akun login staf pengelola ISP dengan pembagian peran (_Role-Based Access Control_).

| Nama Kolom      | Tipe Data            | Keterangan / Aturan                                       |
| :-------------- | :------------------- | :-------------------------------------------------------- |
| `id`            | BigInt (PK)          | Primary Key, Auto Increment                               |
| `full_name`     | String               | Nama lengkap staf/pengelola                               |
| `username`      | String (Unique)      | Username untuk login                                      |
| `email`         | String (Unique)      | Email staf (opsional jika login pakai username)           |
| `phone`         | String (Nullable)    | Nomor WhatsApp staf                                       |
| `password_hash` | String               | Password yang sudah di-hash (Argon2 / Bcrypt)             |
| `role`          | Enum                 | `superadmin`, `admin`, `technician`, `collector`          |
| `is_active`     | Boolean              | Status akun aktif (`false` jika staf sudah tidak bekerja) |
| `last_login_at` | Timestamp (Nullable) | Waktu terakhir login ke sistem                            |
| `created_at`    | Timestamp            | Waktu data dibuat                                         |
| `updated_at`    | Timestamp            | Waktu data diubah                                         |

---

### B. `routers` (Perangkat MikroTik)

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

### C. `customers` (Data Pelanggan)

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

### D. `packages` (Katalog Paket Internet)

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

### E. `subscriptions` (Langganan & Sinkronisasi PPPoE)

Tabel inti yang menghubungkan pelanggan, paket, dan akun PPPoE di MikroTik.

| Nama Kolom             | Tipe Data             | Keterangan / Aturan                                                               |
| :--------------------- | :-------------------- | :-------------------------------------------------------------------------------- |
| `id`                   | BigInt (PK)           | Primary Key, Auto Increment                                                       |
| `customer_id`          | BigInt (FK)           | Relasi ke tabel `customers`                                                       |
| `router_id`            | BigInt (FK)           | Relasi ke tabel `routers`                                                         |
| `package_id`           | BigInt (FK)           | Relasi ke tabel `packages`                                                        |
| `installed_by_user_id` | BigInt (FK, Nullable) | Relasi ke `users.id` (teknisi yang memasang di lapangan)                          |
| `pppoe_username`       | String (Unique)       | Username PPPoE di MikroTik                                                        |
| `pppoe_password`       | String                | Password PPPoE di MikroTik                                                        |
| `mikrotik_secret_id`   | String (Nullable)     | Internal `.id` dari MikroTik (contoh: `*1F`) sebagai kunci pencocokan saat _sync_ |
| `remote_address`       | String (Nullable)     | IP Static PPPoE jika diatur manual                                                |
| `installation_date`    | Date                  | Tanggal aktif pemasangan                                                          |
| `status`               | Enum                  | `active` (normal), `isolated` (terisolir), `terminated` (putus)                   |
| `sync_status`          | Enum                  | `synced`, `pending_push` (menunggu dikirim ke MikroTik), `error`                  |
| `sync_error_message`   | Text (Nullable)       | Pesan error jika gagal sinkron ke router                                          |
| `created_at`           | Timestamp             | Waktu data dibuat                                                                 |
| `updated_at`           | Timestamp             | Waktu data diubah                                                                 |

---

### F. `invoices` (Tagihan Bulanan)

Mencatat tagihan yang terbit setiap akhir bulan dan jatuh tempo tgl 10 bulan berikutnya.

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

### G. `invoice_items` (Rincian Item Tagihan)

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

### H. `payments` (Riwayat Pembayaran)

Mencatat setiap transaksi uang masuk dari pelanggan.

| Nama Kolom             | Tipe Data             | Keterangan / Aturan                                                                |
| :--------------------- | :-------------------- | :--------------------------------------------------------------------------------- |
| `id`                   | BigInt (PK)           | Primary Key, Auto Increment                                                        |
| `payment_code`         | String (Unique)       | Kode bukti bayar (contoh: `PAY-20260205-001`)                                      |
| `invoice_id`           | BigInt (FK)           | Relasi ke tabel `invoices`                                                         |
| `arrear_id`            | BigInt (FK, Nullable) | Diisi jika pembayaran ditujukan langsung untuk melunasi tabel `customer_arrears`   |
| `collected_by_user_id` | BigInt (FK, Nullable) | Relasi ke `users.id` (admin/kolektor penerima uang, null jika via payment gateway) |
| `amount_paid`          | Decimal(12,2)         | Nominal uang yang diterima                                                         |
| `payment_method`       | Enum                  | `cash` (kolektor/lapangan), `transfer`, `payment_gateway`                          |
| `payment_date`         | Timestamp             | Waktu pembayaran dilakukan                                                         |
| `reference_number`     | String (Nullable)     | Nomor referensi bank / ID transaksi Payment Gateway                                |
| `notes`                | Text (Nullable)       | Catatan tambahan                                                                   |
| `created_at`           | Timestamp             | Waktu data dibuat                                                                  |

---

### I. `customer_arrears` (Data Tunggakan Lapangan / Sistem Lama)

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

### J. `mikrotik_sync_logs` (Log Audit Sinkronisasi)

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
