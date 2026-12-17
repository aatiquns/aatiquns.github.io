+++
title = "Penerapan TOGAF 10 ADM dalam Perancangan Arsitektur Korporasi pada PT. Putera Teknik Solusi"
description = "Skripsi & magang industri: menganalisis proses bisnis dan ketergantungan sistem menggunakan TOGAF 10 ADM serta mengimplementasikannya menjadi portal web terintegrasi berbasis Laravel, MySQL, dan RBAC."
weight = 1

[extra]
featured = true
category = "Tugas Akhir & Magang"
filter_category = "system-analysis"
short_code = "01 · TUGAS AKHIR & MAGANG"
short_title = "Arsitektur Korporasi PT. Putera Teknik Solusi"
year = "2026"
framework = "TOGAF 10 ADM · Laravel · MySQL"
role = "Enterprise Architect & Web Developer"
object = "PT. Putera Teknik Solusi"
problem = "Pemetaan ketergantungan proses bisnis dan sistem informasi lintas divisi di PT. Putera Teknik Solusi untuk mengidentifikasi celah integrasi data operasional."
phases = "Penyusunan arsitektur bisnis, data, aplikasi, dan teknologi sebagai dasar pengembangan portal terpadu."
artifacts = "Portal Web Laravel + RBAC"
summary_approach = "Pemetaan 4 domain TOGAF 10 ADM (Bisnis, Data, Aplikasi, Teknologi) beserta cetak biru integrasi."
summary_impact = "Portal web terintegrasi berbasis Laravel & MySQL lengkap dengan fitur Role-Based Access Control (RBAC)."
tags = ["TOGAF 10 ADM", "Laravel", "MySQL", "RBAC"]
preview_image = "images/projects/pts-admin.jpg"
diagram = "images/projects/pts-admin.jpg"
diagram_alt = "Tampilan Panel Admin Portal Digital PT. Putera Teknik Solusi (Overview Proyek, RFQ, Material Inventory, dan 12 Peran RBAC)"
diagram_caption = "Gambar 1: Tampilan Admin Panel Overview Portal Digital PTS hasil implementasi TOGAF 10 ADM."
gallery = [
  { image = "images/projects/pts-admin.jpg", label = "Admin Panel Overview", alt = "Tampilan Admin Panel Overview Portal Digital PTS dengan metrik proyek, RFQ, inventory, dan kontrol peran RBAC", caption = "Panel Admin Overview: ringkasan total proyek, RFQ pending, material inventory, 12 peran RBAC, dan log aktivitas.", full = false },
  { image = "images/projects/pts-portal-hero.jpg", label = "Landing Page Portal (Hero)", alt = "Halaman depan Portal Digital PTS Sistem Operasional Terintegrasi & Cerdas", caption = "Tampilan atas halaman publik Portal Digital PTS: ringkasan layanan tracking proyek, RFQ, dan verifikasi sertifikat.", full = false },
  { image = "images/projects/pts-portal-full.jpg", label = "Portal Publik (Halaman Penuh)", alt = "Tangkapan layar penuh halaman publik Portal Digital PTS", caption = "Tangkapan layar penuh Portal Digital PTS mencakup e-catalog, registrasi klien, e-certificate, dan kontrol RBAC.", full = true }
]
+++

## 1. Ringkasan Eksekutif

Penelitian tugas akhir sekaligus kegiatan magang industri ini dilaksanakan pada **PT. Putera Teknik Solusi (PTS)** dengan topik **Penerapan TOGAF dalam Perancangan Arsitektur Korporasi Perusahaan**. Fokus utama kegiatan ini adalah menyelaraskan kebutuhan proses bisnis operasional dengan struktur data, aplikasi, serta infrastruktur teknologi perusahaan melalui kerangka kerja **TOGAF 10 ADM (Architecture Development Method)**.

Berbeda dari rancangan konseptual semata, hasil perancangan arsitektur pada proyek ini diturunkan menjadi luaran sistem nyata berupa aplikasi portal web terintegrasi menggunakan **Laravel** dan **MySQL** lengkap dengan kontrol akses berbasis peran (**Role-Based Access Control / RBAC**).

## 2. Konteks Masalah & Kebutuhan Perusahaan

Dalam operasional perusahaan, proses bisnis dan ketergantungan antar sistem informasi perlu dipetakan secara menyeluruh sebelum membangun atau menggabungkan modul aplikasi baru. Tanpa pemetaan arsitektur korporasi yang jelas, pengelolaan hak akses pengguna, aliran data antar unit, dan standar teknologi cenderung berjalan terpisah.

## 3. Pendekatan Berbasis TOGAF 10 ADM

Proses analisis dan perancangan dilakukan secara terstruktur mencakup empat domain arsitektur utama TOGAF 10 ADM:

| Domain Arsitektur | Fokus Analisis pada PT. Putera Teknik Solusi | Luaran Utama |
| :--- | :--- | :--- |
| **Arsitektur Bisnis** | Pemetaan alur proses bisnis inti dan peran tiap unit kerja | Diagram proses bisnis (*Draw.io* / *Archi*) & pembagian peran |
| **Arsitektur Data** | Pemodelan struktur entitas data dan relasi antar tabel | Skema data relasional (*Oracle SQL Developer Data Modeler*) |
| **Arsitektur Aplikasi** | Penentuan modul portal terintegrasi dan batasan akses pengguna | Cetak biru aplikasi & skema *Role-Based Access Control (RBAC)* |
| **Arsitektur Teknologi** | Penyelarasan stack pengembangan, basis data, dan lingkungan deployment | Spesifikasi stack **Laravel + MySQL** siap implementasi |

![Ilustrasi empat lapisan arsitektur enterprise TOGAF: Bisnis, Data, Aplikasi, dan Teknologi](/images/togaf-layers.png)

## 4. Implementasi & Luaran Utama

Sebagai realisasi langsung dari cetak biru arsitektur sistem perusahaan, dibangun sebuah **aplikasi portal web terintegrasi** dengan spesifikasi teknis:

- **Backend & Autentikasi:** Dibangun menggunakan kerangka kerja **Laravel** dengan pengaturan otorisasi **Role-Based Access Control (RBAC)** agar setiap pengguna hanya dapat mengakses modul dan data sesuai perannya.
- **Basis Data Terpadu:** Menggunakan **MySQL** untuk menjaga konsistensi relasi data lintas proses bisnis di PT. Putera Teknik Solusi.
- **Keterlacakan Rancangan ke Kode:** Setiap modul pada portal web mengacu langsung pada kebutuhan bisnis dan alur data yang sudah dipetakan pada tahap TOGAF 10 ADM.
