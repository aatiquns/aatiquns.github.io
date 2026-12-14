# Portofolio Sistem Informasi (Zola + GitHub Pages)

Website portofolio statis untuk menampilkan profil Sistem Informasi dengan fokus Tata Kelola TI (IT Governance), arsitektur enterprise (TOGAF ADM), analisis proses bisnis, dan manajemen risiko TI. Dibangun dengan [Zola](https://www.getzola.org/) dan CSS murni bergaya pixel-tech.

## Struktur Proyek

```text
.
├── .github/workflows/deploy.yml   # Build & deploy otomatis ke GitHub Pages
├── config.toml                    # Pengaturan domain, profil, dan tautan kontak
├── content/
│   ├── _index.md                  # Halaman utama
│   └── projects/
│       ├── _index.md              # Daftar proyek (urut berdasarkan weight)
│       ├── togaf-thesis.md        # Studi kasus utama: Skripsi TOGAF
│       ├── sample-project-2.md    # Proyek pendukung: Evaluasi COBIT 2019
│       └── sample-project-3.md    # Proyek pendukung: Pemodelan BPMN & Analisis Sistem
├── static/
│   ├── css/style.css              # Stylesheet utama (CSS variables, tanpa framework)
│   └── images/                    # Diagram SVG pixel-tech
└── templates/
    ├── base.html                  # Kerangka HTML, navbar, dan footer
    ├── index.html                 # Halaman beranda
    ├── project-page.html          # Halaman detail studi kasus
    └── projects-list.html         # Halaman arsip seluruh proyek
```

## Menjalankan Secara Lokal

1. Pasang Zola (versi 0.19.x atau lebih baru):
   - macOS (Homebrew): `brew install zola`
   - Windows (Winget): `winget install getzola.zola`
   - Linux: ikuti panduan di situs resmi Zola.
2. Jalankan server pengembangan dari folder proyek:
   ```bash
   zola serve
   ```
3. Buka `http://127.0.0.1:1111` di browser.

## Mengubah Konten & Diagram Skripsi

1. **Profil & Tautan Pribadi:** Edit `config.toml` pada bagian `[extra]` (`author_name`, `email`, `linkedin_url`, `github_url`, `cv_url`).
2. **File CV PDF:** Simpan file PDF ke `static/files/CV-Kamu.pdf`, lalu ubah `cv_url` di `config.toml` menjadi `"/files/CV-Kamu.pdf"`.
3. **Isi Skripsi TOGAF:** Edit `content/projects/togaf-thesis.md`. Bagian frontmatter (`title`, `description`, `extra.problem`, `extra.phases`, `extra.artifacts`) otomatis ditampilkan pada kartu unggulan di halaman utama.
4. **Diagram / Gambar:** Simpan gambar PNG, WebP, atau SVG ke `static/images/`, lalu panggil di Markdown dengan format `![Deskripsi gambar](/images/nama-file.svg)`.
5. **Menambah Proyek Baru:** Buat file `.md` baru di `content/projects/` dengan menyalin struktur frontmatter dari `sample-project-2.md` dan atur `weight` sesuai urutan tampil.

## Mengaktifkan Deploy GitHub Pages

1. Push seluruh perubahan ke branch `main`.
2. Buka repositori di GitHub, masuk ke **Settings > Pages**.
3. Pada bagian **Build and deployment > Source**, pilih **GitHub Actions**.
4. Setiap push ke `main` akan otomatis menjalankan `zola build` dan menayangkan isi folder `public/`.
5. Catatan: File lama (`index.html`, `style.css`, `script.js`) yang ada sebelumnya bisa dihapus setelah GitHub Actions berhasil deploy agar struktur repositori tetap bersih.
