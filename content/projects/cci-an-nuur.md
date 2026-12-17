+++
title = "CCI An Nuur: Sistem Bel & Papan Skor Cerdas Cermat (PHP & MySQL)"
description = "Aplikasi cerdas cermat berbasis PHP native dan MySQL untuk kegiatan PHBI musholla: penguncian bel peserta hingga presisi 0,001 detik lewat transaksi database, papan skor live proyektor, konsol operator, dan ekspor CSV berita acara."
weight = 4

[extra]
featured = false
category = "Aplikasi Event"
filter_category = "business-process"
short_code = "04 · SISTEM CERDAS CERMAT"
short_title = "Sistem Bel & Papan Skor CCI An Nuur"
year = "2026"
framework = "PHP Native · MySQL · Live Scoring"
role = "Fullstack Web Developer"
object = "Musholla An Nuur (Prodi Sistem Informasi ITATS)"
problem = "Lomba cerdas cermat dengan angkat tangan manual dan papan tulis sering menimbulkan perdebatan urutan penekan bel serta kesalahan hitung saat koreksi poin."
phases = "Desain Skema Acara & Babak, Mekanisme Kunci Bel Transaksi Database, Implementasi 3 Mode Peran"
artifacts = "Tombol Bel Regu HP, Layar Skor Proyektor, & Konsol Operator"
summary_approach = "Membangun mekanisme kunci bel di server berbasis transaksi database (presisi 0,001 detik) dengan fitur undo skor dan mode gladi bersih satu laptop."
summary_impact = "Mempercepat jalannya lomba PHBI dengan rekap otomatis 6 acara, 7 babak, dan 20 regu beserta ekspor arsip CSV."
tags = ["PHP Native", "MySQL", "Live Scoring", "Web App"]
preview_image = "images/projects/cci-an-nuur-hero.jpg"
diagram = "images/projects/cci-an-nuur-hero.jpg"
diagram_alt = "Tampilan halaman utama Sistem Bel dan Papan Skor Cerdas Cermat CCI An Nuur"
diagram_caption = "Gambar 1: Tampilan atas CCI An Nuur dengan indikator pertandingan aktif dan presisi kunci bel 0,001 detik."
gallery = [
  { image = "images/projects/cci-an-nuur-hero.jpg", label = "Beranda Sistem (Hero)", alt = "Tampilan utama Sistem Cerdas Cermat CCI An Nuur", caption = "Bagian hero CCI An Nuur yang menampilkan pintasan ke Layar Skor Live, Tombol Bel Regu, serta ringkasan statistik lomba.", full = false },
  { image = "images/projects/cci-an-nuur-full.jpg", label = "Halaman Penuh & Arsip PHBI", alt = "Tangkapan layar penuh CCI An Nuur beserta riwayat podium juara PHBI dan alur operator", caption = "Tangkapan layar penuh: tiga pintu akses (Bel Regu, Layar Skor, Konsol Operator), arsip juara PHBI + unduh CSV, dan alur 3 langkah lomba.", full = true }
]
+++

## Ringkasan Proyek

**CCI An Nuur** adalah aplikasi bel dan papan skor lomba cerdas cermat berbasis **PHP native** dan **MySQL** (*Develop by Sistem Informasi ITATS*). Aplikasi ini memisahkan tampilan untuk tiga pihak yang terlibat langsung selama perlombaan berlangsung: peserta/regu, layar proyektor jamaah, dan operator/dewan juri.

## Fitur & Arsitektur Operasional

- **Kunci Bel Berbasis Server (Presisi `0,001s`):** Regu menekan bel langsung dari browser HP. Ketika dua regu menekan nyaris bersamaan, server mengunci selisih mikrodetik melalui transaksi database agar urutan tercepat tidak memicu perdebatan.
- **Layar Skor & Konsol Operator:** Operator dapat menyiapkan acara dan babak, menambahkan poin benar (`+100`), menerapkan penalti salah (`-50`), serta membatalkan nilai keliru (*undo*) yang langsung terpantau otomatis di layar proyektor musholla.
- **Mode Gladi Bersih & Arsip CSV:** Dilengkapi mode simulasi satu laptop sebelum acara dimulai dan fitur ekspor arsip papan skor lengkap berformat **CSV** untuk dokumentasi panitia PHBI.
