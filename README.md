# sabana-docs

Dokumen induk proyek **Sabana Adventure Jombor**: deskripsi proyek, kontrak API bersama, hasil Data Science yang dipakai backend, dan tautan ke ketiga repositori layanan (sebagai submodule).

---

## Tentang Proyek

Sabana Adventure Jombor adalah usaha penyewaan alat camping dan outdoor di Sleman yang menerima pesanan lewat WhatsApp Business dan pelanggan datang langsung. Sebelumnya, pegawai mencatat pesanan secara manual dua kali, dari chat ke buku booking lalu disalin ke nota kertas dua rangkap. Saat toko ramai, cara ini membuat balasan chat tertunda, jumlah barang rawan salah catat, dan rekap harian lambat ditelusuri. Pengguna utama solusi ini adalah pegawai toko.

Tim membangun aplikasi web ramah ponsel (PWA) untuk menyatukan pencatatan sewa, stok, dan ringkasan bisnis. Anggota Full-Stack mengembangkan tampilan web dan API terpisah mencakup login pegawai, pesanan walk-in, alur lima status sewa beserta jenis kartu jaminan tanpa NIK atau foto, rekap harian, enam kondisi stok, katalog publik, ekspor PDF/Excel, serta integrasi Bot Telegram dua arah untuk notifikasi pesanan, ringkasan pagi, tanya Asisten AI, dan ekstraksi chat langsung. Anggota Gen AI membangun layanan ekstraksi chat WhatsApp menjadi draf pesanan siap cek serta Asisten AI operasional yang hanya membaca data. Anggota Data Science menyiapkan master katalog, rancangan basis data, analisis pesanan, dasbor bisnis, dan prediksi permintaan.

Pengujian internal dan otomatis (150 unit test frontend dan 71 unit test backend) membuktikan alur utama berjalan baik, input salah ditolak jelas, dan form manual tetap berfungsi saat layanan AI terkendala. Pengujian masih memakai katalog UMKM dan data transaksi simulasi. Aplikasi diharapkan mempersingkat pencatatan menjadi satu kali input, tetapi penghematan waktu riil belum diukur di operasional toko.

---

## Repositori

Ketiga layanan disertakan di repositori ini sebagai submodule Git.

| Folder | Repositori | Isi | Tim |
| --- | --- | --- | --- |
| `sabana-web/` | [sabana-web](https://github.com/asah-capstone-sabana-adv/sabana-web) | Frontend PWA (React, TypeScript) dan backend REST API (Node.js, Express), termasuk Bot Telegram | Full-Stack |
| `sabana-ai/` | [sabana-ai](https://github.com/asah-capstone-sabana-adv/sabana-ai) | Layanan AI (FastAPI): ekstraksi chat WhatsApp menjadi draf pesanan dan Asisten AI operasional | Gen AI |
| `sabana-data/` | [sabana-data](https://github.com/asah-capstone-sabana-adv/sabana-data) | Master katalog, rancangan basis data, analisis pesanan, dasbor bisnis, dan prediksi permintaan | Data Science |

Cara menjalankan setiap layanan ada di README masing-masing repositori.

---

## Struktur Berkas

```text
sabana-docs/
├── contracts/
│   ├── openapi.app.yaml                  kontrak REST API backend (Express)
│   ├── openapi.ai-service.yaml           kontrak layanan AI (FastAPI), versi 0.6.1
│   └── proposal.assistant-read-routes.md usulan route baca backend untuk Asisten AI
├── integration/
│   └── ds-outputs/                       hasil Data Science yang dibaca backend (ramalan permintaan)
├── sabana-web/                           submodule
├── sabana-ai/                            submodule
└── sabana-data/                          submodule
```

---

## Mengunduh Beserta Submodule

```bash
git clone --recurse-submodules https://github.com/asah-capstone-sabana-adv/sabana-docs.git
```

Bila sudah terlanjur di-clone tanpa submodule:

```bash
git submodule update --init --recursive
```

---

## Mengemas Proyek (ZIP)

Repositori ini hanya menyimpan **penunjuk commit** setiap submodule, bukan salinan kodenya. Karena itu ada dua hal yang perlu diperhatikan sebelum membuat ZIP:

1. Penunjuk submodule harus diperbarui dulu ke versi terbaru setiap repositori layanan.
2. Tombol **Download ZIP** di GitHub dan perintah `git archive` **tidak** menyertakan isi submodule; folder `sabana-web/`, `sabana-ai/`, dan `sabana-data/` akan kosong. Gunakan langkah di bawah.

### Langkah 1: perbarui submodule ke versi terbaru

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

Bila `git submodule status` tidak menunjukkan perubahan, semua submodule sudah terbaru dan langkah `add`, `commit`, dan `push` bisa dilewati.

### Langkah 2: buat ZIP dari clone yang bersih

Clone baru dipakai supaya berkas lokal (`.venv`, `node_modules`, `.env`) tidak ikut terkemas. Langkah 1 harus sudah ter-push, karena clone ini mengambil penunjuk submodule dari GitHub.

```bash
cd /tmp
rm -rf sabana-docs-export
git clone --recurse-submodules https://github.com/asah-capstone-sabana-adv/sabana-docs.git sabana-docs-export
zip -r sabana-docs.zip sabana-docs-export \
  -x "sabana-docs-export/.git/*" "*/.git" "*/.git/*" "*/node_modules/*" "*/.venv/*" "*/__pycache__/*" "*/.env"
```

Pola `-x` membuang folder `.git` repositori induk, berkas `.git` di dalam setiap submodule, dependensi, cache, dan berkas `.env`; berkas `.env.example` tetap ikut.

Di Windows tanpa perintah `zip`, jalankan perintah `git clone` di atas, hapus folder `.git` dan berkas `.git` di setiap submodule, lalu kompres folder `sabana-docs-export` lewat menu **Send to > Compressed (zipped) folder**.

### Langkah 3: periksa isi ZIP

```bash
unzip -l /tmp/sabana-docs.zip | grep -c "sabana-ai/app/"    # lebih dari 0: isi submodule ikut terkemas
unzip -l /tmp/sabana-docs.zip | grep -c "sabana-web/"       # lebih dari 0
unzip -l /tmp/sabana-docs.zip | grep -E "/\.env$"           # harus kosong: tidak ada berkas .env
```

---

## Melihat dan Mencoba Kontrak API (Swagger UI)

Buka antarmuka interaktif di browser untuk melihat detail endpoint dan mencoba request:

* **Kontrak backend Express:**
  ```bash
  npx swagger-ui-watcher contracts/openapi.app.yaml
  ```

* **Kontrak layanan AI:**
  ```bash
  npx swagger-ui-watcher contracts/openapi.ai-service.yaml
  ```

* **Mock server lokal (Prism) untuk frontend:**
  ```bash
  npx @stoplight/prism-cli mock contracts/openapi.app.yaml -p 4010
  ```

Kedua berkas kontrak juga bisa dibuka langsung di [Swagger Editor](https://editor.swagger.io/).

---

## Hasil Data Science untuk Backend

Folder `integration/ds-outputs/` berisi salinan hasil repositori `sabana-data` (ramalan permintaan 4 pekan dan model ramalannya) yang dibaca backend. Rinciannya ada di [`integration/ds-outputs/README.md`](integration/ds-outputs/README.md).
