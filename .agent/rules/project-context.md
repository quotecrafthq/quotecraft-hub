# Project Context & Handoff Rule (`quotecraft-hub`)

Saat memulai sesi baru pada repository `quotecraft-hub`, ikuti urutan berikut sebelum membuat perubahan:

1. **Baca konteks utama:**
   - Baca `HANDOFF.md` di root repo untuk memahami tujuan, status terakhir, keputusan arsitektur, dan langkah berikutnya.
   - Baca `docs/CONTEXT_INDEX.md` untuk melihat tautan folder Google Drive (`Antigravity-Context/quotecraft-hub/`) dan daftar dokumen referensi PDF/Office.
   - Periksa ringkasan spesifikasi di `docs/context/` dan rencana aktif di `docs/plans/`.

2. **Patuhi Guardrail Public Repo & Cloudflare Pages:**
   - `quotecrafthq/quotecraft-hub` adalah repository **PUBLIC** yang auto-deploy ke Cloudflare Pages dari branch `main`.
   - **Dilarang keras** meng-commit file `.env*` (kecuali template contoh), private key, credential JSON, data pribadi klien, dokumen internal ops/sales, atau file PDF/binary besar.
   - Simpan file PDF/Office mentah di `context-local/` (gitignored) dan unggah ke folder Google Drive `Antigravity-Context/quotecraft-hub/` via plugin `gdrive`, lalu catat ringkasannya di `docs/context/` dan indeksnya di `docs/CONTEXT_INDEX.md`.

3. **Backup & Handoff Sebelum Mengakhiri Sesi:**
   - Perbarui `HANDOFF.md` dan `docs/CONTEXT_INDEX.md`, verifikasi kebersihan secret/hygiene, lalu commit & push secara bersih ke GitHub menggunakan skill `project-backup-handoff`.
