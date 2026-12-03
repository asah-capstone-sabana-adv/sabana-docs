# Usulan: akses baca AI Assistant ke backend

Status: **disepakati dengan Full Stack 2026-12-04**; route penerus, token asisten, dan penjaga cakupan sudah ada di `sabana-web` `main` (`c87dddb`). Dibuat 2026-12-02, diubah 2026-12-04. Melengkapi `openapi.ai-service.yaml` 0.4.0 (`POST /v1/assistant/ask`).

**Perubahan 2026-12-03:** permintaan empat route baru (`GET /assistant/stock`, `/assistant/items`, `/assistant/daily-recap`, `/assistant/orders`) **dicabut**. Layanan AI memakai route baca yang sudah ada, lalu menyaring hasilnya sendiri. Nama dan nomor baris kode dicek ke `sabana-web` `main` (`27b60be`).

## Yang dibutuhkan dari backend

1. `POST /api/v1/assistant/ask`, yang meneruskan pertanyaan pegawai ke layanan AI.
2. Token asisten berumur 60 detik, dibuat untuk setiap pertanyaan.
3. Penjaga cakupan supaya token itu hanya bisa membaca tiga kelompok route.

Target siap sekitar **5-6 Desember**, uji sistem 7-8 Desember.

## 1. `POST /api/v1/assistant/ask`

Frontend sudah memanggil route ini (`frontend/src/api/assistant.ts` baris 113) dengan body `{ "question": "..." }` dan timeout 15 detik. Route memakai `authenticate` seperti route pegawai lain. Backend lalu memanggil `POST /v1/assistant/ask` di layanan AI:

| Bagian | Isi |
| --- | --- |
| Header `X-API-Key` | `AI_API_KEY` |
| Header `Authorization` | `Bearer <token asisten>` (bagian 2) |
| Header `X-Request-ID` | UUID per permintaan, sama seperti ekstraksi chat |
| Body | `question`, `today`, `catalog_version`, `catalog` |

`today`, `catalog_version`, dan `catalog` bisa diambil dengan fungsi yang sudah dipakai ekstraksi chat (`getJakartaTodayDate` dan `getActiveCatalogSnapshot` di `chat.service.js`). Respons layanan AI diteruskan ke frontend apa adanya. Timeout ke layanan AI 15 detik.

## 2. Token asisten

```
Pegawai (JWT login 8 jam) ──► Backend ──X-API-Key + token asisten (60 detik)──► Layanan AI
Layanan AI ──token asisten──► GET /items, /orders, /recaps
```

```js
const assistantToken = jwt.sign(
  { id: req.user.id, role: req.user.role, scope: 'assistant:read' },
  env.jwtSecret,
  { subject: String(req.user.id), audience: 'assistant', expiresIn: 60 }
);
```

- Token login pegawai **tidak** diteruskan ke layanan AI, karena umurnya 8 jam dan bisa dipakai untuk mengubah data.
- Layanan AI meneruskan token tanpa memverifikasi, tidak menyimpan, tidak mencatat ke log, dan tidak mengirimnya ke LLM. Layanan AI tidak memegang `JWT_SECRET` dan tidak membaca database.

## 3. Penjaga cakupan

Tanpa penjaga ini, token asisten diterima di semua route pegawai, termasuk yang mengubah data. Token diverifikasi di **dua** tempat, jadi pemeriksaannya perlu dipasang di keduanya:

- `authenticate` (`auth.middleware.js`)
- `apiKeyOrJwtAuth` (`apiKey.middleware.js`), yang melindungi `GET /exports/orders`

```js
const ASSISTANT_READ_PATHS = ['/api/v1/items', '/api/v1/orders', '/api/v1/recaps'];

const isAssistantScopeViolation = (req, payload) =>
  payload.scope === 'assistant:read' &&
  (req.method !== 'GET' || !ASSISTANT_READ_PATHS.includes(req.baseUrl));
```

Setelah `jwt.verify` berhasil, jika fungsi ini bernilai `true`, balas 403 (`FORBIDDEN`). Pemeriksaannya diletakkan di luar `try/catch` verifikasi supaya tidak berubah menjadi 401.

Potongan ini sudah dicoba di aplikasi Express kecil (Express 4 dan jsonwebtoken 9), belum di `sabana-web`:

| Permintaan | Token asisten | Token pegawai |
| --- | --- | --- |
| `GET /items/:id`, `GET /orders`, `GET /orders/:id`, `GET /recaps/daily` | 200 | 200 |
| `POST /orders`, `PATCH /orders/:id/status`, `DELETE /items/:id`, `PATCH /auth/me` | 403 | 200 |
| `GET /chat-extractions`, `GET /exports/orders`, `GET /stock-conditions` | 403 | 200 |

## Route yang dipakai layanan AI

Tidak ada perubahan yang diminta pada route ini.

| Fungsi asisten | Route | Yang diolah layanan AI |
| --- | --- | --- |
| `cari_stok` | `GET /items/{item_id}` per alat (maksimal 5), `GET /orders?status=DIAMBIL&include_details=true&limit=100`, dan `GET /orders?status=DISIAPKAN&include_details=true&limit=100` | Jumlah per kondisi, dan rumus ready di bawah |
| `info_alat` | Tidak ada | Harga, kapasitas, dan kategori sudah ada di `catalog` |
| `rekap_harian` | `GET /recaps/daily?date=YYYY-MM-DD` | Mengurutkan (terlambat dulu) dan memotong menjadi 5 baris |
| `cari_pesanan`, kode | `GET /orders/{order_id}` | Menyaring field |
| `cari_pesanan`, status | `GET /orders?status=...&include_details=true&limit=5` | Menyaring field; total dari `pagination.total_items` |
| `cari_pesanan`, nama | `GET /orders?q=...&include_details=true&limit=100` | Mencocokkan ulang ke nama pelanggan, karena `q` juga mencari kode dan nomor WhatsApp |

**Rumus ready (disepakati 2026-12-04).** `ready` = `max(0, stok_tersedia - jumlah DIAMBIL - jumlah DISIAPKAN)`, dengan jumlah dihitung dari `quantity` barang pesanan untuk alat itu. Kolom stok tidak dikurangi saat pesanan `DISIAPKAN` atau `DIAMBIL`, dan rumus ini sama dengan `syncDetailedStocksWithOrders` di frontend, jadi angka asisten sama dengan tampilan stok. Bila `pagination.total_items` lebih dari 100, halaman berikutnya diambil; bila daftar pesanan tidak terbaca lengkap, jawabannya `error`, bukan angka yang salah.

**Kode pesanan.** `generateOrderId` memakai empat digit (`ORD-202612-0007`). Jika pegawai mengetik lebih pendek, misalnya `ORD-202612-007`, layanan AI mencoba kode itu dulu, lalu versi empat digit.

## Penyaringan data pribadi di layanan AI

Respons `/orders` dan `/recaps` memuat nomor WhatsApp, nama lengkap, biaya, dan catatan. Layanan AI hanya mengambil field dalam daftar putih sesaat setelah respons diterima. Field lain dibuang, dan respons mentah tidak masuk log maupun LLM.

| Data | Field yang diambil |
| --- | --- |
| Alat | `item_id`, `name`, `total_stok`, `stok_tersedia`, `stok_kotor`, `stok_dicuci`, `stok_rusak`, `stok_diperbaiki` |
| Pesanan | `id`, `status`, `pickup_date`, `return_date`, `customer_name` |
| Barang pesanan | `item_id`, `item_name`, `quantity` |
| Jaminan | `collateral.type`, `collateral.status` |
| Rekap | `date`, `summary`, dan field pesanan di atas untuk tiap kelompok |

`customer_name` ditampilkan sebagian di jawaban (nama depan dan inisial, misalnya "Rani S."). Catatan jaminan dan catatan pesanan tidak diambil.

## Kode galat

| HTTP | Arti | Perilaku layanan AI |
| --- | --- | --- |
| 401 atau 403 | Token kedaluwarsa, tidak sah, atau di luar cakupan | Jawaban `error` ("Data belum bisa diambil") |
| 404 | Kode pesanan atau alat tidak ditemukan | Jawaban `answered` dengan hasil kosong |
| 422 | Parameter tidak valid | Jawaban `error`; dicatat sebagai bug integrasi |
| 429, 5xx, atau timeout (maksimal 3 detik per panggilan) | Backend sibuk atau bermasalah | Jawaban `error` |

Satu pertanyaan biasanya menghasilkan satu sampai empat panggilan; `cari_stok` dengan 5 alat menghasilkan tujuh. Semuanya datang dari satu alamat IP layanan AI, jadi ikut terhitung dalam `globalLimiter` (2.000 permintaan per 15 menit per IP).

## Perubahan route yang perlu dikabarkan

Layanan AI sekarang bergantung pada nama field di tabel daftar putih. Tolong kabari AI Engineering sebelum mengganti nama atau menghapus field tersebut. Parameter `include_details` di `GET /orders` sudah tercatat di `openapi.app.yaml` 0.2.0.

## Kesepakatan dengan Full Stack (2026-12-04)

1. Route `POST /assistant/ask`, token 60 detik, dan penjaga cakupan (bagian 1 sampai 3): selesai di `sabana-web` (`c87dddb`).
2. Kolom stok tidak dikurangi manual saat pesanan `DISIAPKAN` atau `DIAMBIL`; rumus ready mengurangi keduanya.
3. Frontend mengubah `VITE_USE_MOCK_ASSISTANT` menjadi `false` setelah layanan AI ter-deploy.
