# sabana-docs

Dokumen induk proyek **Sabana Adventure Jombor**: deskripsi proyek, kontrak API bersama, hasil Data Science yang dipakai backend, dan tautan ke ketiga repositori layanan (sebagai submodule Git).

## Daftar Isi

- [Tentang Proyek](#tentang-proyek)
- [Diagram Sistem](#diagram-sistem)
- [Repositori Layanan](#repositori-layanan)
- [Struktur Berkas](#struktur-berkas)
- [Mengunduh Beserta Submodule](#mengunduh-beserta-submodule)
- [Mengemas Proyek (ZIP)](#mengemas-proyek-zip)
- [Melihat dan Mencoba Kontrak API (Swagger UI)](#melihat-dan-mencoba-kontrak-api-swagger-ui)
- [Hasil Data Science untuk Backend](#hasil-data-science-untuk-backend)

---

## Tentang Proyek

### Latar Belakang

**Sabana Adventure Jombor** adalah usaha penyewaan alat camping dan outdoor di Sleman yang menerima pesanan lewat WhatsApp Business dan pelanggan datang langsung (*walk-in*). Sebelumnya, pegawai mencatat pesanan secara manual dua kali: dari chat ke buku booking lalu disalin ke nota kertas dua rangkap. Saat toko ramai, cara ini membuat balasan chat tertunda, jumlah barang rawan salah catat, dan rekap harian lambat ditelusuri. Pengguna utama solusi ini adalah pegawai toko.

### Solusi & Pembagian Peran

Tim membangun aplikasi web ramah ponsel (**PWA**) untuk menyatukan pencatatan sewa, pengelolaan stok, dan ringkasan bisnis:

- **Full-Stack ([`sabana-web`](https://github.com/asah-capstone-sabana-adv/sabana-web)):** Mengembangkan tampilan web dan REST API terpisah mencakup login pegawai, pesanan walk-in, alur lima status sewa beserta jenis kartu jaminan tanpa NIK atau foto, rekap harian, enam kondisi stok, katalog publik, ekspor PDF/Excel, serta integrasi Bot Telegram dua arah untuk notifikasi pesanan, ringkasan pagi, tanya Asisten AI, dan ekstraksi chat langsung.
- **Gen AI ([`sabana-ai`](https://github.com/asah-capstone-sabana-adv/sabana-ai)):** Membangun layanan ekstraksi chat WhatsApp menjadi draf pesanan siap cek serta Asisten AI operasional yang hanya membaca data (*read-only*).
- **Data Science ([`sabana-data`](https://github.com/asah-capstone-sabana-adv/sabana-data)):** Menyiapkan master katalog, rancangan basis data, analisis pesanan, dasbor bisnis, dan prediksi permintaan.

### Pengujian & Batasan

Pengujian internal dan otomatis (**150 unit test frontend** dan **71 unit test backend**) membuktikan alur utama berjalan baik, input salah ditolak dengan jelas, dan form manual tetap berfungsi saat layanan AI terkendala. Pengujian masih memakai katalog UMKM dan data transaksi simulasi. Aplikasi diharapkan mempersingkat pencatatan menjadi satu kali input, tetapi penghematan waktu riil belum diukur di operasional toko.

---

## Diagram Sistem

### Gambaran umum

Frontend hanya berbicara ke backend, dan hanya backend yang memanggil layanan AI. Layanan AI tidak menulis ke database; data toko dibaca lewat API backend dengan token asisten berumur pendek.

```mermaid
flowchart LR
    PEL(["Pelanggan"])
    PEG(["Pegawai toko"])

    subgraph WEB["sabana-web (Full-Stack)"]
        KAT["Katalog publik<br/>pilih alat, checkout, cek resi"]
        PAN["Panel pegawai (PWA)<br/>pesanan, stok, overview,<br/>ekstraksi chat, Asisten AI"]
        BOT["Bot Telegram<br/>notifikasi, ringkasan pagi,<br/>/tanya, /ekstrak"]
        BE["Backend REST API<br/>(Express, JWT)"]
    end

    DB[("Database<br/>(TiDB Cloud)")]

    subgraph AI["sabana-ai (Gen AI)"]
        EKS["Ekstraksi chat WhatsApp<br/>menjadi draf pesanan"]
        AST["Asisten AI operasional<br/>hanya membaca data"]
    end

    LLM[("Penyedia LLM<br/>Cloudflare Workers AI, Groq")]

    subgraph DS["sabana-data (Data Science)"]
        DSO["Master katalog, rancangan database,<br/>analisis pesanan, prediksi permintaan"]
    end

    PEL --> KAT
    PEG --> PAN
    PEG --> BOT
    KAT --> BE
    PAN --> BE
    BOT --> BE
    BE <--> DB
    BE -- "chat + katalog" --> EKS
    BE -- "pertanyaan + katalog + token asisten" --> AST
    AST -- "baca stok, pesanan, rekap" --> BE
    EKS --> LLM
    AST --> LLM
    DSO -- "master katalog, hasil ramalan" --> BE
    DB -. "data pesanan untuk analisis" .-> DSO
```

### Panel pegawai

Status pesanan mengubah stok, dan overview serta Asisten AI membaca keduanya.

```mermaid
flowchart TD
    subgraph MASUK["Pesanan masuk"]
        K["Form di katalog<br/>pelanggan sendiri"]
        E["Ekstraksi chat WA<br/>tempel chat, AI menyusun draf,<br/>pegawai cek dan koreksi"]
        W["Walk-in<br/>pegawai memilih alat"]
    end

    subgraph PESANAN["Manajemen pesanan (lima status)"]
        S1["DIAJUKAN<br/>stok tidak berubah"]
        S2["DISIAPKAN<br/>Ready ke Disiapkan"]
        S3["DIAMBIL<br/>pembayaran dicatat"]
        S4["DIKEMBALIKAN<br/>kondisi per barang diisi"]
        S5["BATAL"]
    end

    K --> S1
    E --> S1
    W --> S1
    S1 --> S2
    S2 --> S3
    S1 -- "walk-in langsung diambil" --> S3
    S3 --> S4
    S1 --> S5
    S2 --> S5

    subgraph STOK["Manajemen stok alat"]
        R["Ready<br/>siap disewa"]
        KT["Kotor"] --> CC["Dicuci"]
        RS["Rusak"] --> PB["Diperbaiki"]
        AF["Afkir<br/>total aset berkurang"]
    end

    S4 -- "baik" --> R
    S4 -- "kotor" --> KT
    S4 -- "rusak" --> RS
    CC -- "selesai" --> R
    PB -- "selesai" --> R
    RS -- "afkir" --> AF
    PB -- "afkir" --> AF

    subgraph BACA["Membaca data"]
        OV["Overview<br/>master data, rekap harian,<br/>business insight"]
        AS["Asisten AI operasional<br/>stok, tarif, rekap, pesanan, kondisi alat,<br/>anomali, briefing, alat alternatif"]
    end

    PESANAN -.-> OV
    STOK -.-> OV
    PESANAN -.-> AS
    STOK -.-> AS
```

Perpindahan antarkondisi stok (Kotor ke Dicuci ke Ready, Rusak ke Diperbaiki ke Ready atau Afkir) dilakukan pegawai lewat menu Update barang. Asisten AI hanya membaca data dan menolak perintah mengubah data; asisten juga bisa ditanya lewat Bot Telegram.

### Katalog pelanggan

Pelanggan memesan lewat katalog dan bisa memeriksa statusnya dengan kode resi.

```mermaid
flowchart TD
    A(["Pelanggan membuka katalog"])
    A -- "memesan alat" --> B["Pilih item di katalog alat"]
    B --> C["Pilih ukuran atau warna (jika ada)"]
    C --> D["Cek ketersediaan alat<br/>dari stok saat ini"]
    D --> T{"Tersedia?"}
    T -- "tidak" --> B
    T -- "ya" --> E["Keranjang checkout"]
    E --> F["Isi data pesanan<br/>nama, WhatsApp, asal, tanggal sewa, jaminan"]
    F --> G["Ajukan booking"]
    G --> H["Pesanan berstatus DIAJUKAN<br/>kode resi dibuat"]
    H -.-> P["Pegawai menerima pesanan<br/>di panel pegawai"]
    A -- "cek booking" --> I["Input kode resi"]
    H -. "kode resi" .-> I
    I --> J["Resi tampil<br/>nama pemesan, tanggal sewa,<br/>daftar alat, status terbaru"]
```

### Rancangan sistem (deployment)

Tempat setiap komponen berjalan dan jalur komunikasinya.

```mermaid
flowchart LR
    subgraph KLIEN["Perangkat pengguna"]
        BR["Browser / PWA<br/>pelanggan dan pegawai"]
        TGU["Aplikasi Telegram<br/>grup pegawai"]
    end

    subgraph VERCEL["Vercel"]
        FE["Frontend<br/>React, TypeScript, Vite, Tailwind"]
    end

    subgraph RENDER["Render"]
        BE["Backend REST API /api/v1<br/>Express, validasi Joi, JWT,<br/>rate limiting, cache TTL"]
        AISVC["Layanan AI<br/>FastAPI: ekstraksi chat,<br/>Asisten AI operasional"]
    end

    DB[("TiDB Cloud<br/>pesanan, stok, kondisi,<br/>riwayat status")]
    TGAPI["Telegram Bot API"]
    CRON["Penjadwal eksternal<br/>ringkasan pagi"]
    LLM[("Cloudflare Workers AI, Groq<br/>LLM lewat API")]
    LF[("Langfuse<br/>tracing layanan AI")]

    subgraph GH["GitHub"]
        REPO["Repositori sabana-web, sabana-ai,<br/>sabana-data, sabana-docs"]
        CI["GitHub Actions<br/>lint, unit test, smoke test"]
    end

    BR -- "HTTPS" --> FE
    FE -- "REST + JWT" --> BE
    TGU <--> TGAPI
    TGAPI -- "webhook" --> BE
    BE -- "kirim pesan" --> TGAPI
    CRON -- "POST daily-briefing + secret" --> BE
    BE <--> DB
    BE -- "REST + X-API-Key<br/>+ token asisten" --> AISVC
    AISVC -- "baca data (token asisten)" --> BE
    AISVC --> LLM
    AISVC -.-> LF
    REPO --> CI
    REPO -. "deploy otomatis dari main" .-> VERCEL
    REPO -. "deploy otomatis dari main" .-> RENDER
```

Frontend hanya memanggil backend; kunci API layanan AI dan kredensial database hanya ada di server. Hasil Data Science (master katalog dan ramalan permintaan) masuk ke backend sebagai berkas di `integration/ds-outputs/` dan data di database.

### Rancangan basis data (ERD)

Diturunkan dari skema database live ([`schema_database_sabana.sql`](https://github.com/asah-capstone-sabana-adv/sabana-data/blob/main/schema/schema_database_sabana.sql) di sabana-data): 13 tabel dan 9 foreign key. Garis putus-putus adalah relasi logis yang hanya dijaga index, tanpa foreign key constraint. `forecast_mingguan` berdiri sendiri dan diisi dari hasil ramalan Data Science. Atribut yang ditampilkan dibatasi pada kunci dan kolom utama; daftar kolom lengkap ada di [kamus data](https://github.com/asah-capstone-sabana-adv/sabana-data/blob/main/docs/kamus_data.md) repositori sabana-data.

```mermaid
erDiagram
    kategori ||--o{ alat : "mengelompokkan"
    pelanggan ||--o{ pesanan : "memesan"
    pesanan ||--o{ item_pesanan : "berisi"
    alat ||--o{ item_pesanan : "disewa sebagai"
    pesanan ||--o{ jaminan : "dijamin dengan"
    alat ||--o{ pengeluaran : "dikenai biaya"
    alat ||--o{ rekap_harian_stok : "direkap harian"
    pegawai ||--o{ riwayat_ekstraksi_ai : "menjalankan"
    pesanan ||--o{ riwayat_ekstraksi_ai : "berasal dari"
    pesanan ||..o{ riwayat_status : "riwayat status (index, tanpa FK)"
    alat ||..o{ riwayat_kondisi_stok : "riwayat kondisi (index, tanpa FK)"

    kategori {
        int id_kategori PK
        varchar nama_kategori
    }
    alat {
        varchar id_alat PK
        int id_kategori FK
        varchar nama_alat
        varchar kapasitas_unit
        decimal harga_per_hari
        decimal harga_3hari
        int total_stok
        int stok_tersedia
        int stok_kotor
        int stok_dicuci
        int stok_rusak
        int stok_diperbaiki
        tinyint is_active
    }
    pelanggan {
        varchar id_pelanggan PK
        varchar nama_pelanggan
        varchar no_whatsapp
        enum asal_wilayah
    }
    pesanan {
        varchar id_pesanan PK
        varchar id_pelanggan FK
        enum sumber_pesanan
        datetime tanggal_booking
        date tanggal_ambil
        date tanggal_kembali
        decimal total_biaya
        enum metode_bayar
        enum status_sewa
    }
    item_pesanan {
        int id_item PK
        varchar id_pesanan FK
        varchar id_alat FK
        int jumlah_sewa
        varchar ukuran
        decimal subtotal
        int jumlah_kotor
        int jumlah_rusak
    }
    jaminan {
        int id_jaminan PK
        varchar id_pesanan FK
        enum jenis_identitas
        enum status_titip
    }
    pengeluaran {
        int id_pengeluaran PK
        date tanggal
        enum jenis
        varchar id_alat FK
        decimal nominal
    }
    rekap_harian_stok {
        date tanggal PK
        varchar id_alat PK, FK
        int total_disewa
        int sisa_stok
    }
    pegawai {
        int id_pegawai PK
        varchar email
        varchar nama
    }
    riwayat_status {
        int id_riwayat PK
        varchar id_pesanan
        varchar status
        datetime changed_at
        varchar changed_by
    }
    riwayat_kondisi_stok {
        int id_riwayat PK
        varchar id_alat
        varchar from_condition
        varchar to_condition
        int quantity
    }
    riwayat_ekstraksi_ai {
        int id_ekstraksi PK
        varchar request_id
        int id_pegawai FK
        varchar id_pesanan FK
        enum status
        json extracted_draft
        datetime created_at
    }
    forecast_mingguan {
        int id_forecast PK
        varchar model
        date pekan_mulai
        date pekan_selesai
        decimal unit_ramalan
        decimal pendapatan_ramalan
        datetime dihitung_pada
    }
```

---

## Repositori Layanan

Ketiga layanan disertakan di repositori ini sebagai submodule Git.

| Folder | Repositori | Isi | Tim | Dokumentasi Lokal |
| --- | --- | --- | --- | --- |
| `sabana-web/` | [sabana-web](https://github.com/asah-capstone-sabana-adv/sabana-web) | Frontend PWA (React, TypeScript) dan backend REST API (Node.js, Express), termasuk Bot Telegram | Full-Stack | [`sabana-web/README.md`](sabana-web/README.md) |
| `sabana-ai/` | [sabana-ai](https://github.com/asah-capstone-sabana-adv/sabana-ai) | Layanan AI (FastAPI): ekstraksi chat WhatsApp menjadi draf pesanan dan Asisten AI operasional | Gen AI | [`sabana-ai/README_ID.md`](sabana-ai/README_ID.md) |
| `sabana-data/` | [sabana-data](https://github.com/asah-capstone-sabana-adv/sabana-data) | Master katalog, rancangan basis data, analisis pesanan, dasbor bisnis, dan prediksi permintaan | Data Science | [`sabana-data/README.md`](sabana-data/README.md) |

Cara instalasi dan menjalankan setiap layanan tersedia di README masing-masing repositori.

---

## Struktur Berkas

```text
sabana-docs/
├── contracts/
│   ├── openapi.app.yaml                  # Kontrak REST API backend (Express)
│   ├── openapi.ai-service.yaml           # Kontrak layanan AI (FastAPI), versi 0.6.1
│   └── proposal.assistant-read-routes.md # Usulan route baca backend untuk Asisten AI
├── integration/
│   └── ds-outputs/                       # Hasil Data Science yang dibaca backend (ramalan permintaan)
├── sabana-web/                           # Submodule Full-Stack
├── sabana-ai/                            # Submodule Gen AI
└── sabana-data/                          # Submodule Data Science
```

---

## Mengunduh Beserta Submodule

Gunakan opsi `--recurse-submodules` agar ketiga repositori layanan ikut terunduh:

```bash
git clone --recurse-submodules https://github.com/asah-capstone-sabana-adv/sabana-docs.git
```

Bila sudah terlanjur di-clone tanpa submodule, jalankan perintah berikut di dalam folder `sabana-docs`:

```bash
git submodule update --init --recursive
```

---

## Mengemas Proyek (ZIP)

Repositori ini hanya menyimpan **penunjuk commit** setiap submodule, bukan salinan kodenya. Karena itu ada dua hal yang perlu diperhatikan sebelum membuat arsip ZIP:

1. Penunjuk submodule harus diperbarui dulu ke versi terbaru setiap repositori layanan.
2. Tombol **Download ZIP** di GitHub dan perintah `git archive` **tidak** menyertakan isi submodule; folder `sabana-web/`, `sabana-ai/`, dan `sabana-data/` akan kosong. Ikuti langkah di bawah agar seluruh kode ikut terkemas.

### Langkah 1: Perbarui submodule ke versi terbaru

Jalankan dari folder `sabana-docs` yang sudah di-clone:

```bash
git pull
git submodule update --init --recursive    # pastikan semua submodule terisi
git submodule update --remote --merge      # tarik versi terbaru branch main tiap repositori layanan
git submodule status                       # periksa commit tiap submodule
git add sabana-web sabana-ai sabana-data
git commit -m "chore: update submodules to latest main"
git push
```

> **Catatan:** Bila `git submodule status` tidak menunjukkan perubahan (atau `git commit` menampilkan `nothing to commit, working tree clean`), semua submodule sudah terbaru dan langkah `add`, `commit`, serta `push` bisa dilewati.

### Langkah 2: Buat ZIP dari clone yang bersih

Clone baru dipakai supaya berkas lokal (`.venv`, `node_modules`, `.env`) tidak ikut terkemas. Pastikan Langkah 1 sudah di-push karena clone ini mengambil penunjuk submodule dari GitHub.

#### Linux / macOS (Bash)

```bash
cd /tmp
rm -rf sabana-docs-export
git clone --recurse-submodules https://github.com/asah-capstone-sabana-adv/sabana-docs.git sabana-docs-export
zip -r sabana-docs.zip sabana-docs-export \
  -x "sabana-docs-export/.git/*" "*/.git" "*/.git/*" "*/node_modules/*" "*/.venv/*" "*/__pycache__/*" "*/.env"
```

Pola `-x` membuang folder `.git` repositori induk, berkas `.git` di dalam setiap submodule, dependensi, cache, dan berkas `.env`; berkas `.env.example` tetap ikut.

#### Windows (PowerShell)

```powershell
New-Item -ItemType Directory -Force -Path C:\tmp | Out-Null
Set-Location C:\tmp
if (Test-Path C:\tmp\sabana-docs-export) { Remove-Item -Recurse -Force C:\tmp\sabana-docs-export }

git clone --recurse-submodules https://github.com/asah-capstone-sabana-adv/sabana-docs.git sabana-docs-export

# Hapus folder .git induk dan berkas .git pada setiap submodule
Remove-Item -Recurse -Force `
  C:\tmp\sabana-docs-export\.git, `
  C:\tmp\sabana-docs-export\sabana-ai\.git, `
  C:\tmp\sabana-docs-export\sabana-data\.git, `
  C:\tmp\sabana-docs-export\sabana-web\.git

# Kompres menjadi file ZIP
Compress-Archive -Path C:\tmp\sabana-docs-export -DestinationPath C:\tmp\sabana-docs.zip -Force
```

*(Alternatif di Windows: setelah langkah hapus `.git`, buka `C:\tmp` di File Explorer, klik kanan `sabana-docs-export`, lalu pilih **Compress to ZIP file** atau **Send to > Compressed (zipped) folder**.)*

### Langkah 3: Periksa isi ZIP

Pastikan ketiga submodule ikut terkemas dan tidak ada berkas `.env` maupun `.git` yang terbawa.

#### Linux / macOS (Bash)

```bash
unzip -l /tmp/sabana-docs.zip | grep -c "sabana-ai/app/"    # > 0: isi submodule ikut terkemas
unzip -l /tmp/sabana-docs.zip | grep -c "sabana-web/"       # > 0
unzip -l /tmp/sabana-docs.zip | grep -c "sabana-data/"      # > 0
unzip -l /tmp/sabana-docs.zip | grep -E "/\.env$"           # harus kosong: tidak ada berkas .env
```

#### Windows (PowerShell)

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zip = [System.IO.Compression.ZipFile]::OpenRead("C:\tmp\sabana-docs.zip")
$entries = $zip.Entries.FullName -replace '\\', '/'
"sabana-ai/app/: "   + ($entries | Where-Object { $_ -like "*sabana-ai/app/*" }).Count
"sabana-web/: "      + ($entries | Where-Object { $_ -like "*sabana-web/*" }).Count
"sabana-data/: "     + ($entries | Where-Object { $_ -like "*sabana-data/*" }).Count
"File .env: "        + ($entries | Where-Object { $_ -match "/\.env$" }).Count
"File/folder .git: " + ($entries | Where-Object { $_ -match "/\.git(/|$)" }).Count
$zip.Dispose()
```

Hasil yang diharapkan: jumlah untuk `sabana-ai/app/`, `sabana-web/`, dan `sabana-data/` semuanya **lebih dari 0**, sedangkan `File .env` dan `File/folder .git` bernilai **0**.

---

## Melihat dan Mencoba Kontrak API (Swagger UI)

Buka antarmuka interaktif di browser untuk melihat detail endpoint dan mencoba request:

- **Kontrak backend Express:**
  ```bash
  npx swagger-ui-watcher contracts/openapi.app.yaml
  ```
- **Kontrak layanan AI:**
  ```bash
  npx swagger-ui-watcher contracts/openapi.ai-service.yaml
  ```
- **Mock server lokal (Prism) untuk frontend:**
  ```bash
  npx @stoplight/prism-cli mock contracts/openapi.app.yaml -p 4010
  ```

Kedua berkas kontrak juga bisa dibuka langsung di [Swagger Editor](https://editor.swagger.io/).

---

## Hasil Data Science untuk Backend

Folder `integration/ds-outputs/` berisi salinan hasil repositori `sabana-data` (ramalan permintaan 4 pekan dan model ramalannya) yang dibaca backend. Rinciannya tersedia di [`integration/ds-outputs/README.md`](integration/ds-outputs/README.md).
