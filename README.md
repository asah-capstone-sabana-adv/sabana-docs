# sabana-docs

Dokumen resmi proyek **Sabana Adventure Jombor**: rencana proyek, diagram sistem, log keputusan arsitektur, kontrak API bersama, dan orkestrasi integrasi seluruh layanan.

---

## Struktur Berkas

* `project-plan/` : Rencana proyek, jadwal, dan milestone mingguan.
* `diagram/` : Diagram arsitektur sistem, alur alur data, dan ERD basis data.
* `keputusan.md` : Catatan keputusan teknis dan arsitektur (ADR).
* `contracts/` :
  * `openapi.app.yaml` : Kontrak REST API Backend Express (26 endpoint).
  * `openapi.ai-service.yaml` : Kerangka kontrak Layanan AI FastAPI.
* `integration/` : Lingkungan Docker Compose untuk menjalankan semua layanan bersama.

---

## Menjalankan Seluruh Sistem (Docker Compose)

Untuk menjalankan seluruh layanan (Frontend, Backend, dan AI) di laptop dari satu tempat:

```bash
cd integration
cp .env.example .env
docker login ghcr.io -u USERNAME-GITHUB
docker compose pull
docker compose up
```

> **Catatan:** Isi variabel `DATABASE_URL` di file `.env` dengan kredensial database TiDB Cloud pengembangan. Untuk mematikan sistem, gunakan `docker compose down`.

---

## Melihat & Mencoba Kontrak API (Swagger UI)

Buka antarmuka interaktif di browser untuk melihat detail endpoint dan mencoba request:

* **Melihat Kontrak Backend Express:**
  ```bash
  npx swagger-ui-watcher contracts/openapi.app.yaml
  ```

* **Melihat Kontrak Layanan AI:**
  ```bash
  npx swagger-ui-watcher contracts/openapi.ai-service.yaml
  ```

* **Menjalankan Mock Server Lokal (Prism) untuk Tim Frontend:**
  ```bash
  npx @stoplight/prism-cli mock contracts/openapi.app.yaml -p 4010
  ```

---

## Aturan Mengubah Kontrak API

1. Bentuk request dan response pada kode **tidak boleh diubah sepihak** tanpa memperbarui kontrak terlebih dahulu.
2. Setiap perubahan kontrak dilakukan lewat **Pull Request (PR)** pada folder `contracts/`.
3. Sesuai konfigurasi `.github/CODEOWNERS`, PR wajib mendapatkan persetujuan (*review & approve*) dari perwakilan tim terkait (Fullstack dan AI) sebelum digabung ke `main`.

---

## Log Smoke Test Mingguan

| Minggu | Tanggal | Alur yang Diuji | Status | Catatan / Masalah |
|---|---|---|---|---|
| **Minggu 2** | ... | Katalog Web -> Ekstraksi Chat AI -> Draf Booking | ... | ... |
| **Minggu 3** | ... | Pengambilan Alat (Jaminan) -> Pengembalian | ... | ... |
| **Minggu 4** | ... | Rekap Harian -> Laporan Operasional | ... | ... |