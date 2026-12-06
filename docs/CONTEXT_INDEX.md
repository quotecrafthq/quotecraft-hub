# Context Index — `quotecraft-hub`

Indeks referensi dokumen eksternal (PDF, dokumen Office, aset desain/brief besar) yang disimpan di Google Drive agar repository Git tetap ringan, bersih, dan aman untuk publik.

## Google Drive Context Folder

- **Folder Path:** `Antigravity-Context/quotecraft-hub/`
- **Folder ID:** `1pcWrHKnT3PgupuXmP7diiIJcmufpnK1Y`
- **Google Drive URL:** https://drive.google.com/drive/folders/1pcWrHKnT3PgupuXmP7diiIJcmufpnK1Y
- **Root Folder:** `Antigravity-Context` (`1DZJIj2obqrY1d_6f4_5wd5SFMcEmbEAs`)
- **Last Synced (UTC):** `2026-12-06T09:04:00Z`

> [!NOTE]
> Akses folder Drive bersifat private (hanya pemilik akun Drive; tidak dibuka publik). Saat berpindah akun Antigravity, bagikan folder `Antigravity-Context` hanya ke email akun Antigravity tujuan (role `writer`) apabila diminta secara eksplisit.

## Indexed Reference Files (PDF / Office / Private Backend Assets)

| File / Folder Name | Type | Google Drive ID / URL | Local Path (Gitignored) | Role / Notes |
| --- | --- | --- | --- | --- |
| `backend/` (`ClientLeadPipeline.gs`, `StudioHubCRM.gs`, `appsscript.json`, `test_backend.mjs`, `DEPLOY_GUIDE.md`) | Google Apps Script Backend Package (5 files) | https://drive.google.com/drive/folders/1Bw0mquAOp8NN940QEF0QRXYSiOdTKZxt (`1Bw0mquAOp8NN940QEF0QRXYSiOdTKZxt`) | `backend/` | `$0/mo` serverless Google Sheets + Drive + Gmail lead pipeline & Studio Hub CRM (diblokir di `.gitignore` agar tetap privat) |

## Aturan Pengelolaan File Referensi

1. **Jangan commit PDF/binary besar ke Git.** Letakkan salinan kerja sementara di `context-local/` (sudah di-ignore oleh `.gitignore`).
2. **Unggah ke Google Drive** di folder `Antigravity-Context/quotecraft-hub/` menggunakan `gdrive mutate upload`.
3. **Catat di tabel di atas** (nama file, tipe, ID/URL Drive, dan perannya).
4. **Ekstrak ringkasan teks aman-publik** (aturan, skema, spesifikasi teknis) ke `docs/context/<nama-ringkas>.md` agar sesi AI berikutnya dapat langsung membacanya dari Git tanpa mengunduh ulang PDF besar.
