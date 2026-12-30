## System Endpoints

Endpoint untuk memeriksa informasi dasar aplikasi, status koneksi database, serta riwayat pembaruan sistem.

---

### 1. Root Info

Menampilkan metadata dasar dan status layanan API.

- **Endpoint:** `GET /api/system`
- **Full URL:** `http://127.0.0.1:8000/api/system`

**Response (`200 OK`):**

```json
{
    "app": "Baztech Billing API",
    "status": "running",
    "version": "0.1.0",
    "docs": "/docs"
}
```

---

### 2. Health Check

Memeriksa kesiapan layanan dan status koneksi ke database.

- **Endpoint:** `GET /api/system/health`
- **Full URL:** `http://127.0.0`

**Success Response (`200 OK`):**

```json
{
    "success": true,
    "code": "HEALTHY",
    "message": "Database Connected",
    "database": "connected",
    "path": "/api/system/health"
}
```

**Error Response (`503 Service Unavailable` / `500 Internal Server Error`):**

```json
{
    "success": false,
    "code": "HEALTH_ERROR_DB",
    "message": "Database disconnected",
    "database": "disconnected",
    "path": "/api/system/health",
    "detail": "Database connection timeout or query execution failed"
}
```

---

### 3. System Changelog

Menampilkan riwayat rilis dan daftar perubahan fitur pada sistem.

- **Endpoint:** `GET /api/system/changelog`
- **Full URL:** `http://127.0.0.1:8000/api/system/changelog`

**Response (`200 OK`):**

```json
[
    {
        "version": "0.1.0",
        "release_date": "2026-12-20",
        "title": "Rilis Awal Sistem Billing",
        "changes": ["Manajemen data pelanggan dan paket internet."]
    }
]
```
