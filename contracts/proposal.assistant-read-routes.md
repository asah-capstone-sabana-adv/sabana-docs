# Usulan: route baca backend untuk AI Assistant

Status: **usulan dari AI Engineering, belum disepakati dengan Full Stack.** Dibuat 2026-12-02. Melengkapi `openapi.ai-service.yaml` 0.4.0 (`POST /v1/assistant/ask`). Setelah disepakati, bagian ini menjadi kontrak backend (`openapi.app.yaml`).

## Tujuan

Layanan AI memilih fungsi dari pertanyaan pegawai, lalu mengambil data lewat route baca backend ini. Layanan AI tidak membaca database dan tidak memegang `JWT_SECRET`.

Route yang sudah ada (`GET /recaps/daily`, `GET /stock-conditions`) **tidak dipakai** untuk asisten: `/stock-conditions` berbagi router dengan `POST /transitions` (aksi tulis), dan keduanya memakai token login 8 jam. Route asisten dibuat terpisah di bawah `/assistant`, hanya membaca, dan hanya menerima token turunan.

## Autentikasi

```
Backend Express ──X-API-Key + Authorization: Bearer <token turunan>──► Layanan AI
Layanan AI      ──Authorization: Bearer <token turunan>─────────────► GET /assistant/*
```

- **Token turunan** dibuat backend per pertanyaan dengan `jwt.sign` yang sudah ada: `sub` = pegawai yang bertanya, `scope` = `assistant:read`, `aud` = `assistant`, umur **60 detik**.
- Route `/assistant/*` memakai middleware baru yang hanya menerima token dengan `scope` `assistant:read` dan `aud` `assistant`. Token login pegawai (8 jam) **tidak** diterima di route ini, dan token turunan **tidak** diterima di route lain.
- Layanan AI meneruskan token tanpa memverifikasi, tidak menyimpan, tidak mencatat ke log, dan tidak mengirimnya ke LLM.
- Aksi tulis di masa depan cukup menambah cakupan `assistant:write` dengan konfirmasi pegawai; tidak termasuk usulan ini.

## Route

Semua route: `GET`, tanpa body, hanya membaca. Respons memakai pembungkus yang sama dengan route backend lain (`{ "data": ... }`), nama field `snake_case`. Tidak ada nomor WhatsApp pelanggan di respons mana pun.

### 1. `GET /assistant/stock?item_ids=TND-03,TDR-01`

Stok per alat (maksimal 10 `item_ids`).

```json
{
  "data": [
    {
      "item_id": "TND-03",
      "name": "Tenda Dome Kapasitas 4",
      "ready": 3,
      "kotor": 2,
      "dicuci": 1,
      "rusak": 0,
      "diperbaiki": 0,
      "total": 6
    }
  ],
  "as_of": "2026-12-02T08:15:00Z"
}
```

- **`ready` = `stok_tersedia` dikurangi jumlah `item_pesanan.jumlah_sewa` pada pesanan berstatus `DIAMBIL` untuk alat itu.** Kolom `stok_tersedia` tidak berubah saat pesanan berstatus `DIAMBIL`, jadi tanpa pengurangan ini unit yang sedang disewa terhitung ready. Ringkasan dashboard (`getStockSummary`) sudah memakai pengurangan ini untuk total; rincian per alat (`getStockConditions`) belum.
- Membungkus `getStockConditions` dengan penyesuaian di atas.

### 2. `GET /assistant/items?item_ids=TND-03,TDR-01`

Info alat (maksimal 10 `item_ids`).

```json
{
  "data": [
    {
      "item_id": "TND-03",
      "name": "Tenda Dome Kapasitas 4",
      "category": "Tenda",
      "capacity": "4-5 Orang",
      "price_per_day": 50000,
      "price_3day": 135000
    }
  ]
}
```

### 3. `GET /assistant/daily-recap?date=2026-12-02`

Rekap harian. `date` opsional (default hari ini WIB). Membungkus `getDailyRecap`.

```json
{
  "data": {
    "date": "2026-12-02",
    "to_prepare": 3,
    "pickups": 5,
    "returns": 4,
    "out": 9,
    "overdue": 2,
    "orders": [
      { "order_id": "ORD-202612-004", "kind": "overdue", "detail": "terlambat 2 hari" },
      { "order_id": "ORD-202612-015", "kind": "pickup", "detail": "ambil 09.00" }
    ]
  },
  "as_of": "2026-12-02T08:15:00Z"
}
```

- `orders` diurutkan menurut urgensi (terlambat dulu, lalu jadwal ambil terdekat) dan dibatasi 20 baris; layanan AI menampilkan 5.
- `kind`: `overdue`, `pickup`, `return`, `prepare`.

### 4. `GET /assistant/orders?code=ORD-202612-007` atau `?status=DIAMBIL` atau `?customer_name=Rani`

Cari pesanan. Tepat satu dari `code`, `status`, atau `customer_name`. Maksimal 10 hasil.

```json
{
  "data": [
    {
      "order_id": "ORD-202612-007",
      "status": "DIAMBIL",
      "pickup_date": "2026-12-01",
      "return_date": "2026-12-03",
      "customer_name": "Rani S.",
      "items": [
        { "item_id": "TND-03", "name": "Tenda Dome Kapasitas 4", "quantity": 1 }
      ],
      "collateral": { "type": "KTP", "status": "DITAHAN" },
      "is_overdue": false
    }
  ],
  "total": 1,
  "as_of": "2026-12-02T08:15:00Z"
}
```

- `customer_name` pada **respons** ditampilkan sebagian (nama depan + inisial belakang), tanpa nomor WhatsApp. Pencarian `customer_name` pada **permintaan** memakai pencocokan sebagian, tidak peka huruf besar, di tabel `pelanggan`.
- `collateral` berasal dari tabel `jaminan` (`jenis_identitas`, `status_titip`); null bila belum dicatat.
- `status`: `DIAJUKAN`, `DISIAPKAN`, `DIAMBIL`, `DIKEMBALIKAN`, `BATAL`.

## Kode galat

Mengikuti format galat backend yang ada. Yang relevan untuk layanan AI:

| HTTP | Arti | Perilaku layanan AI |
| --- | --- | --- |
| 401 | Token tidak ada, kedaluwarsa, atau cakupan salah | Jawaban `error` ("Data belum bisa diambil") |
| 404 | Tidak ada hasil untuk `code` atau `item_id` | Jawaban `answered` dengan hasil kosong |
| 422 | Parameter tidak valid | Jawaban `error`; dicatat sebagai bug integrasi |
| 5xx atau timeout (layanan AI menunggu maksimal 3 detik per route) | Backend bermasalah | Jawaban `error` |

## Hal yang perlu disepakati dengan Full Stack

1. Nama dan bentuk route, dan apakah `/assistant` dipakai atau diganti.
2. Rumus `ready` (pengurangan unit `DIAMBIL`) dan tempat menghitungnya.
3. Umur token turunan (usulan 60 detik) dan siapa yang menulis fungsi pembuatnya.
4. Format penulisan nomor urut pada kode resi (`ORD-YYYYMM-N`): dengan atau tanpa nol di depan.
5. Target waktu: route siap sekitar **5-6 Desember**, uji sistem 7-8 Desember.
