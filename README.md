# sabana-docs

Dokumen proyek Sabana Adventure: project plan, diagram sistem, log
keputusan, kontrak API, dan cara menjalankan seluruh sistem.

## Isi
- project-plan/ : rencana proyek
- diagram/ : diagram sistem
- keputusan.md : daftar keputusan dan alasannya
- contracts/openapi.yaml : kontrak API antara backend dan layanan AI
- integration/ : compose untuk menjalankan semua layanan

## Menjalankan seluruh sistem

    cd integration
    cp .env.example .env
    docker login ghcr.io -u USERNAME-GITHUB
    docker compose pull
    docker compose up

## Mengubah kontrak API
Lewat pull request, disetujui pemilik di kedua sisi (lihat CODEOWNERS).

## Smoke test mingguan
(Isi: tanggal, alur yang dites, hasil, dan masalah yang ditemukan.)
