+++
title = "Penerapan TOGAF 10 ADM dalam Perancangan Arsitektur Korporasi pada PT. Putera Teknik Solusi"
description = "Skripsi & magang industri: menganalisis proses bisnis dan ketergantungan sistem menggunakan TOGAF 10 ADM serta mengimplementasikannya menjadi portal web terintegrasi berbasis Laravel, MySQL, dan RBAC."
weight = 1

[extra]
featured = true
category = "Enterprise Architecture"
filter_category = "enterprise-architecture"
short_code = "01 · SKRIPSI & MAGANG"
short_title = "Arsitektur Korporasi TOGAF (PTS)"
year = "2026"
framework = "TOGAF 10 ADM · Laravel"
role = "Magang & Peneliti Arsitektur Korporasi (Tugas Akhir)"
object = "PT. Putera Teknik Solusi (PTS)"
problem = "Ketergantungan sistem dan proses bisnis antar unit perusahaan memerlukan pemetaan terstruktur agar alur kerja serta hak akses portal operasional tidak terpecah."
phases = "TOGAF 10 ADM meliputi Arsitektur Bisnis, Data, Aplikasi, dan Teknologi."
artifacts = "Cetak biru arsitektur sistem perusahaan & aplikasi portal web terintegrasi berbasis Laravel, MySQL, dan Role-Based Access Control (RBAC)."
summary_approach = "Menganalisis proses bisnis dan ketergantungan sistem informasi perusahaan menggunakan TOGAF 10 ADM pada domain bisnis, data, aplikasi, dan teknologi."
summary_impact = "Luaran langsung berupa aplikasi portal web terintegrasi berbasis Laravel dan MySQL dengan fitur Role-Based Access Control (RBAC)."
tags = ["TOGAF 10 ADM", "Enterprise Architecture", "Archi", "Laravel", "MySQL", "RBAC"]
preview_image = "images/togaf-layers.png"
diagram = "images/togaf-adm-cycle.svg"
diagram_alt = "Alur tahapan TOGAF 10 ADM pada perancangan arsitektur korporasi PT. Putera Teknik Solusi"
diagram_caption = "Gambar 1: Tahapan analisis TOGAF 10 ADM yang mendasari perancangan portal web terintegrasi PT. Putera Teknik Solusi."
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
