# Project Handoff — `quotecraft-hub`

> [!IMPORTANT]
> **Public Repository & Auto-Deploy Notice:** `quotecrafthq/quotecraft-hub` adalah repository **PUBLIC** yang ter-deploy otomatis ke **Cloudflare Pages** dari branch `main`. Jangan pernah menaruh kredensial, API key, email pribadi di luar kontak resmi studio, dokumen internal ops/sales, atau file PDF mentah di repository ini.

## Metadata

| Field | Value |
| --- | --- |
| **Project Name** | `quotecraft-hub` (QuoteCraft Studio — Contact Hub & Live Interactive Demos) |
| **Last Updated (UTC)** | `2026-12-06T09:04:00Z` |
| **Active Branch** | `main` |
| **Latest Verified Base Commit** | `3252858` (`feat(demo): launch Live Demo #4 (Kitchen & Bathroom Remodel Instant Quote Calculator) and wire into Hub`) |
| **GitHub Remote** | `https://github.com/quotecrafthq/quotecraft-hub` (Public) |
| **Google Drive Context Folder** | `Antigravity-Context/quotecraft-hub/` (`https://drive.google.com/drive/folders/1pcWrHKnT3PgupuXmP7diiIJcmufpnK1Y`) |

---

## 1. Ringkasan Project & Tujuan Saat Ini

**QuoteCraft Studio** membangun sistem web serverless (`$0/month`) untuk kontraktor *US Roofing & Remodeling*: landing page mobile-first berkonversi tinggi, kalkulator estimasi instan multi-langkah, dan pipeline lead berbasis Google Workspace (Sheets + Drive + Gmail) dengan 100% kepemilikan di pihak klien.

Repository `quotecraft-hub` berfungsi sebagai:
1. **QuoteCraft Studio Hub (`index.html`)** — Halaman profil studio, paket layanan USD, tarif agency, serta form Quick Project Brief & tautan kontak/booking resmi.
2. **Etalase Live Interactive Demos (`demos/*`)** — Empat demo statis self-contained (zero build step) yang dapat langsung dibuka prospek di Cloudflare Pages.
3. **Hybrid Backup & Handoff Anchor** — Menyimpan konteks teknis yang aman untuk publik (`HANDOFF.md`, `docs/CONTEXT_INDEX.md`, `docs/context/`, `docs/plans/`, `.agent/rules/project-context.md`) sementara dokumen PDF/Office berat dan kode `backend/` privat disimpan di Google Drive `Antigravity-Context/quotecraft-hub/`.

---

## 2. Status Terakhir & Fitur yang Sudah Selesai

- **Contact Hub Utama (`index.html`, ~225 KB):**
  - Blok konfigurasi tunggal `STUDIO_CONFIG` (brand, founder, tautan 4 live demo, Cal.com `https://cal.com/quotecrafthq/15min`, email `quotecrafthq@gmail.com`, Fiverr, Instagram, GitHub, serta slot opsional `inquiryEndpointUrl` untuk Google Apps Script Web App `/exec`).
  - Foto arsitektur WebP di-inline langsung (tanpa dependensi gambar eksternal) dengan hint LCP `decoding="async"` & `fetchpriority="high"`.
  - Form Quick Project Brief mendukung mode zero-backend (`mailto:` + 1-click copy to clipboard) dan siap dihubungkan ke Google Apps Script endpoint (`backend/StudioHubCRM.gs`).
- **Live Demo #1 — Flagship (`demos/summit-ridge/index.html`, ~256 KB):**
  - Halaman 4-Step Roofing & Remodeling ("Summit Ridge Roofing & Remodeling") dengan single-block rebranding `CLIENT_CONFIG`, kompresi foto `<canvas>` client-side, Demo Mode ribbon (`Live Demo #1 · Interactive Preview`), static SSR/SEO fallback `<h1>` (tanpa empty H1 flash), dan JSON Inspector.
- **Live Demo #2 — Technical Estimator (`demos/roof-calculator/index.html`, ~86 KB):**
  - Kalkulator estimasi penggantian atap AS mandiri (pitch, squares, waste factor), ribbon & footer tersinkron sebagai `Live Demo #2`, turnaround diselaraskan ke `3–7 days`.
- **Live Demo #3 — Conversion Page (`demos/roofing-landing/index.html`, ~69 KB):**
  - Halaman konversi Kitchen & Storm-Damage ("Apex Shield Roofing & Remodeling") dengan `CLIENT_CONFIG`, ribbon & footer tersinkron sebagai `Live Demo #3`, turnaround diselaraskan ke `3–7 days`.
- **Live Demo #4 — Kitchen & Bath Remodel Estimator (`demos/kitchen-remodel/index.html`, ~135 KB):**
  - Kalkulator estimasi remodel dapur & kamar mandi AS ("Oakline Design & Build") dengan 4 ruang (Full Kitchen, Primary Bath, Guest Bath, dan Kitchen + Primary Bath Bundle dengan kredit efisiensi 5% otomatis), slider `sq ft` + preset, 3 kompleksitas layout/struktural, Good/Better/Best finish tier, add-on trade dinamis per ruang, kompresi foto `<canvas>` client-side, dan JSON Payload Inspector.
- **Backend `$0/mo` Google Apps Script (`backend/` — Gitignored & Dicadangkan di Google Drive Privat):**
  - `ClientLeadPipeline.gs` (universal untuk 4 template klien: auto-normalisasi payload, Google Sheets CRM + proteksi formula injection, folder foto Google Drive per lead, Gmail Tap-to-Call alert, honeypot/dwell/Turnstile).
  - `StudioHubCRM.gs` (CRM Quick Project Brief untuk `index.html`).
  - `appsscript.json`, `test_backend.mjs` (terverifikasi lulus semua 5 skema payload + uji keamanan), dan `DEPLOY_GUIDE.md` — seluruhnya dicadangkan di `Antigravity-Context/quotecraft-hub/backend/`.
- **Audit & Polish Lintas 5 Halaman (Terverifikasi Playwright Desktop `1440×900` & Mobile `390×844`):**
  - SEO & Social lengkap di seluruh halaman: `robots`, `og:site_name`, `twitter:card/title/description`, dan `JSON-LD` (`ProfessionalService` di Hub, `WebApplication` di 4 demo).
  - Aksesibilitas & Mobile UX: skip-to-content link, focus-visible ring, seluruh tombol/tab/kontrol memenuhi tinggi sentuh `>= 36–40px`, `0` horizontal overflow, `0` broken images, `0` runtime JS errors.
- **Deployment & Security Hygiene:**
  - `_headers` (Cloudflare Pages security headers: `nosniff`, `SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`, `Cache-Control`).
  - `robots.txt` (indexing publik aktif).
  - `.gitignore` diperbarui dengan proteksi secret, `context-local/`, serta guardrail untuk direktori privat (`backend/`, `previews/`, `docs/private/`, `HANDOFF_*.md`).
- **Hybrid Backup & Account Handoff Setup:**
  - Folder Google Drive `Antigravity-Context/quotecraft-hub/` telah dibuat dan terindeks di `docs/CONTEXT_INDEX.md`.
  - Struktur `HANDOFF.md`, `docs/CONTEXT_INDEX.md`, `docs/context/`, `docs/plans/`, dan `.agent/rules/project-context.md` telah disiapkan.

---

## 3. Keputusan Arsitektur & Konteks Penting

1. **Zero Build Step & Self-Contained HTML:** Semua halaman berupa HTML5/CSS3/Vanilla JS mandiri dengan aset WebP ter-inline agar load sub-detik di mobile dan deploy instan di Cloudflare Pages tanpa pipeline bundler.
2. **Single-Block Configuration:**
   - Hub studio: ubah hanya `STUDIO_CONFIG` di `index.html`.
   - Demo klien: ubah hanya `CLIENT_CONFIG` di `demos/summit-ridge/index.html` dan `demos/roofing-landing/index.html`.
3. **Public Repo Guardrails:**
   - Repo ini **PUBLIC** dan langsung disajikan Cloudflare Pages.
   - Seluruh aset sensitif (`.env*`, kunci privat, credential JSON, backend internal, draft privat) tetap diblokir di `.gitignore`.
   - File PDF/Office referensi **tidak** di-commit ke Git; simpan di folder lokal `context-local/` (di-ignore Git) lalu unggah ke Google Drive `Antigravity-Context/quotecraft-hub/` dan catat ringkasannya di `docs/context/` serta link-nya di `docs/CONTEXT_INDEX.md`.

---

## 4. Pekerjaan Sedang Berjalan (WIP) & Masalah Terbuka

- **WIP saat ini:** Tidak ada kode fitur setengah jadi; working tree bersih pasca-setup hybrid backup.
- **Catatan / Peluang Peningkatan Terbuka:**
  - `STUDIO_CONFIG.founder.avatarUrl` di `index.html` masih kosong `""` (menampilkan emblem inisial `WP`) — opsional diisi jika foto profil resmi sudah siap.
  - `STUDIO_CONFIG.links.linkedinUrl` masih kosong `""` (otomatis disembunyikan).
  - `STUDIO_CONFIG.inquiryEndpointUrl` masih kosong `""` (menggunakan mode `mailto:` + copy clipboard); dapat dihubungkan ke Google Apps Script `/exec` jika CRM otomatis dibutuhkan.
  - Belum ada file PDF/Office referensi yang diunggah ke Google Drive `Antigravity-Context/quotecraft-hub/`.

---

## 5. Langkah Berikutnya (Next Steps)

1. **Tambahkan referensi PDF/Office (bila ada):** Unggah brief, spesifikasi klien, atau dokumen referensi ke Google Drive `Antigravity-Context/quotecraft-hub/`, catat di `docs/CONTEXT_INDEX.md`, dan simpan ringkasan teksnya di `docs/context/`.
2. **Integrasi Opsional Hub CRM / Profile:** Jika diperlukan, lengkapi `STUDIO_CONFIG.founder.avatarUrl`, `linkedinUrl`, atau `inquiryEndpointUrl` di `index.html`.
3. **Tambah Live Demo Baru:** Ikuti pola `demos/<demo-slug>/index.html` dengan tautan kembali `../../` ke Hub, lalu daftarkan link-nya di `STUDIO_CONFIG.links` dan `README.md`.
4. **Update Handoff Berkala:** Setiap kali ada milestone baru atau sebelum pindah akun Antigravity, jalankan ulang skill `project-backup-handoff` untuk menyegarkan `HANDOFF.md`, `docs/CONTEXT_INDEX.md`, dan push ke GitHub.

---

## 6. Cara Menjalankan & Menguji

Karena project ini bersifat statis (zero build step), pratinjau lokal cukup menggunakan server HTTP statis bawaan Python atau Node:

```bash
# Jalankan server lokal di root repo
python3 -m http.server 8080
```

Halaman yang diverifikasi:
- Hub utama: `http://localhost:8080/`
- Live Demo #1 (Flagship): `http://localhost:8080/demos/summit-ridge/`
- Live Demo #2 (Roof Calculator): `http://localhost:8080/demos/roof-calculator/`
- Live Demo #3 (Conversion Landing): `http://localhost:8080/demos/roofing-landing/`
- Live Demo #4 (Kitchen & Bath Remodel): `http://localhost:8080/demos/kitchen-remodel/`

Pemeriksaan hygiene & status Git sebelum commit:

```bash
git status --short --branch
git diff --stat
```

---

## 7. Referensi File Kunci

- `README.md` — Ringkasan arsitektur site & panduan menambah demo baru.
- `index.html` — QuoteCraft Studio Hub (`STUDIO_CONFIG`).
- `demos/summit-ridge/index.html` — Live Demo #1 Flagship (`CLIENT_CONFIG`).
- `demos/roof-calculator/index.html` — Live Demo #2 Roof Estimator.
- `demos/roofing-landing/index.html` — Live Demo #3 Conversion Landing (`CLIENT_CONFIG`).
- `demos/kitchen-remodel/index.html` — Live Demo #4 Kitchen & Bath Remodel Estimator (`CLIENT_CONFIG`).
- `_headers` & `robots.txt` — Konfigurasi header keamanan & indexing Cloudflare Pages.
- `docs/CONTEXT_INDEX.md` — Indeks folder Google Drive & dokumen PDF/Office referensi.
- `docs/context/` — Ringkasan teks/Markdown ringan dari dokumen referensi.
- `docs/plans/` — Rencana implementasi (public-safe).
- `.agent/rules/project-context.md` — Aturan onboarding otomatis untuk sesi Antigravity berikutnya.
