# Kas Al-Khawarizmi

Aplikasi kas kelas VIII B Al-Khawarizmi — pencatatan uang kas kelas berbasis Laravel (PHP).

## Peta folder (biar tidak pusing)

Struktur ini standar Laravel — folder-folder ini **jangan dipindah**, aplikasi bisa rusak:

| Folder/file | Isi |
|---|---|
| `app/` | Kode utama aplikasi (model, controller) |
| `routes/` | Daftar alamat halaman (URL) |
| `resources/` | Tampilan halaman dan aset |
| `public/` | File yang bisa dibuka publik (gambar, CSS, JS hasil build) |
| `database/` | Struktur tabel dan data awal |
| `config/` | Pengaturan aplikasi |
| `bootstrap/` | Mesin penyala aplikasi |
| `tests/` | Tes otomatis |
| `docs/` | Dokumen dan panduan proyek ini |
| `artisan` | Perintah baris perintah Laravel |
| `composer.json` / `package.json` | Daftar pustaka yang dipakai |
| `Dockerfile`, `railway.json` dkk | Pengaturan deploy/hosting |
| `.env.example` | Contoh pengaturan (tanpa rahasia) |
| `AGENTS.md` / `CLAUDE.md` | Aturan untuk AI yang membantu mengerjakan repo ini |

File rahasia (`.env` asli, kata sandi, token) tidak disimpan di repo ini.
