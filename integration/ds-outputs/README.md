# Hasil Data Science untuk Backend

Folder ini berisi salinan berkas hasil repositori `sabana-data` sebagai titik serah terima (*handoff*) ke tim Backend (`sabana-web`). Backend hanya membaca berkas keluaran DS; tidak ada penulisan balik dari sisi DS maupun AI.

## Isi

| Berkas | Isi | Dipakai untuk |
|---|---|---|
| `forecast.json` | Ramalan 4 pekan: unit, batas bawah dan atas 90%, pendapatan, batas pendapatan | Sumber angka ramalan yang dibaca backend (`backend/ds-outputs/forecast.json`) |
| `model_forecast.json` | Koefisien model, scaler, interval, tabel kalender | Menghitung ramalan tanpa scikit-learn |
| `model_forecast.joblib` | Pipeline scikit-learn untuk unit dan pendapatan | Python dengan scikit-learn 1.9.1 |
| `integrasi_forecast.md` | Struktur tabel `forecast_mingguan`, query, dan aturan pemakaian | Kontrak data |

Sumber: `sabana-data` commit `feb6bb9`. Seluruh transaksi berlabel `sintetis`.

## Isi `forecast.json`

```json
{
  "skema_versi": 1,
  "model_unit": "Huber (kalender + level)",
  "minggu": [
    {"minggu": "2026-11-02", "unit": 41, "unit_bawah": 20, "unit_atas": 57,
     "pendapatan": 624240, "pendapatan_bawah": 283699, "pendapatan_atas": 1165225}
  ]
}
```

Empat pekan, berurutan. `unit` dan `pendapatan` sudah dibulatkan ke bilangan bulat. Nilai desimal sebelum pembulatan ada di `sabana-data` pada `outputs/ramalan_4minggu.csv`.

## Cara Pemakaian & Integrasi Aktif di Backend

Tersedia dua jalur konsumsi data ramalan:

1. **Tabel `forecast_mingguan` di TiDB Cloud** — diperbarui otomatis setiap hari pukul 00:00 WIB oleh workflow `pipeline_harian.yml` di `sabana-data`.
2. **Berkas `forecast.json` di `ds-outputs/`** — disalin ke `backend/ds-outputs/` di repositori `sabana-web` (atau diarahkan melalui variabel lingkungan `DS_OUTPUTS_DIR`).

### Endpoint Terintegrasi (`sabana-web`)

Ramalan 4 pekan sudah terintegrasi dan terdokumentasi di `contracts/openapi.app.yaml` (v0.3.0) melalui endpoint:

- **`GET /api/v1/insights/business-insight`** (autentikasi Bearer JWT)
  - Membaca `forecast.json` dan `ringkasan_rekap_pendapatan.json` dari `backend/ds-outputs/` (`DS_OUTPUTS_DIR`) serta menggabungkannya dengan statistik operasional dari TiDB.
  - Mengembalikan objek `data.forecast`, `data.revenue_recap`, `data.insights`, dan `data.data_source`.
  - Apabila berkas keluaran DS dan koneksi database tidak dapat diakses, backend mengembalikan `503 DATA_SCIENCE_UNAVAILABLE` sehingga frontend menampilkan pesan gagal muat yang jelas.
  - Ditampilkan pada aplikasi web (`sabana-adventure.vercel.app`) di menu **Beranda → tab Insight Bisnis → Panel Prediksi 4 Minggu** dengan label **Data Sintetis · Prediksi**.

*(Catatan: Untuk dasbor pemantauan real-time dari TiDB Cloud dan ekspor Laporan Keuangan PDF, backend juga menyediakan `GET /api/v1/dashboard/summary` dan `GET /api/v1/dashboard/financial-report.pdf`.)*

## Keterbatasan

- Model dilatih sampai pekan `2026-10-26`. Ramalan yang tersedia saat ini mencakup `2` sampai `23 November 2026` dan tidak bergeser otomatis mengikuti tanggal. Memajukannya menuntut pembangunan ulang dataset dan notebook 03 di `sabana-data`, dan itu mengubah seluruh metrik.
- Interval 90% dihitung dari kuantil residual pekan development. Cakupan aktualnya pada holdout `83,3%`, jadi ditampilkan sebagai rentang estimasi, bukan jaminan.
- Semua angka berasal dari transaksi sintetis, bukan nota riil mitra.

## Memperbarui Folder Ini

Setelah notebook 03 dijalankan ulang atau model diganti, salin berkas hasil di atas lewat pull request ke folder ini (dan sinkronkan salinannya ke `backend/ds-outputs/` di `sabana-web`) serta sebutkan commit `sabana-data` yang menjadi sumbernya.
