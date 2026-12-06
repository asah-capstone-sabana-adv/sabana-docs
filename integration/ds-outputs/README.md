# Hasil Data Science untuk Backend

Folder ini berisi salinan berkas hasil repositori `sabana-data`, sesuai Panduan Workflow bagian serah terima. Backend hanya membaca berkas di sini; tidak ada penulisan balik dari sisi DS maupun AI.

## Isi

| Berkas | Isi | Dipakai untuk |
|---|---|---|
| `forecast.json` | Ramalan 4 pekan: unit, batas bawah dan atas 90%, pendapatan, batas pendapatan | Sumber angka ramalan |
| `model_forecast.json` | Koefisien model, scaler, interval, tabel kalender | Menghitung ramalan tanpa scikit-learn |
| `model_forecast.joblib` | Pipeline scikit-learn untuk unit dan pendapatan | Python dengan scikit-learn 1.9.1 |
| `integrasi_forecast.md` | Struktur tabel `forecast_mingguan`, query, dan aturan pemakaian | Kontrak data |
| `ringkasan_rekap_pengeluaran.json` | Total dan porsi pengeluaran per jenis, laba operasional kotor, bulan defisit, temuan kualitas data | Ringkasan historis rekap pengeluaran (sub-fitur 6.2) |
| `integrasi_dasbor.md` | Letak, alur data, definisi angka, dan kontrak `GET /api/v1/dashboard/summary` | Kontrak dasbor pemantauan (Fitur DS 4) |

Sumber: `sabana-data` commit `a413382`. Seluruh transaksi berlabel `sintetis`.

## Isi `forecast.json`

```json
{
  "skema_versi": 1,
  "model_unit": "Huber (kalender + level)",
  "minggu": [
    {"minggu": "2026-11-02", "unit": 41, "unit_bawah": 20, "unit_atas": 56,
     "pendapatan": 624240, "pendapatan_bawah": 283699, "pendapatan_atas": 1165225}
  ]
}
```

Empat pekan, berurutan. `unit` dan `pendapatan` sudah dibulatkan ke bilangan bulat. Nilai desimal sebelum pembulatan ada di `sabana-data` pada `outputs/ramalan_4minggu.csv`.

## Dua cara memakai

1. Baca tabel `forecast_mingguan` di TiDB. Tabel ini diisi otomatis oleh workflow harian `pipeline_harian.yml` pukul 00:00 WIB. Backend cukup menjalankan `SELECT` dan tidak perlu menghitung apa pun.
2. Baca `forecast.json` di folder ini bila ingin menampilkan ramalan tanpa menyentuh basis data.

Cara pertama lebih disarankan karena angkanya selalu mengikuti publikasi terakhir.

## Endpoint yang belum ada

Kontrak `contracts/openapi.app.yaml` (22 endpoint) belum memuat endpoint ramalan. Usulan bentuk, mengikuti pola endpoint lain:

```
GET /api/forecast/weekly
200 {
  "model": "Huber (kalender + level)",
  "dihitung_pada": "2026-12-02T09:56:08+07:00",
  "minggu": [
    {"minggu": "2026-11-02", "unit": 41, "unit_bawah": 20, "unit_atas": 56,
     "pendapatan": 624240, "pendapatan_bawah": 283699, "pendapatan_atas": 1165225}
  ]
}
```

Bila tabel kosong, kembalikan `minggu: []` dengan status 200, bukan 404, supaya frontend bisa menampilkan keadaan kosong tanpa menangani error.

## Keterbatasan

- Model dilatih sampai pekan 2026-10-26. Ramalan yang tersedia saat ini mencakup 2 sampai 23 November 2026 dan tidak bergeser otomatis mengikuti tanggal. Memajukannya menuntut pembangunan ulang dataset dan notebook 03 di `sabana-data`, dan itu mengubah seluruh metrik.
- Interval 90% dihitung dari kuantil residual holdout. Cakupan aktualnya 86,7%, jadi jangan ditampilkan sebagai jaminan.
- Semua angka berasal dari transaksi sintetis, bukan nota riil mitra.

## Memperbarui folder ini

Setelah notebook 03 dijalankan ulang atau model diganti, salin empat berkas di atas lewat pull request ke folder ini dan sebutkan commit `sabana-data` yang menjadi sumbernya.
