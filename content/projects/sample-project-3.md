+++
title = "Pemodelan Proses Bisnis (BPMN 2.0) & Spesifikasi Kebutuhan Sistem"
description = "Analisis alur proses operasional berjalan, identifikasi bottleneck persetujuan, dan penyusunan dokumen Business Requirements Specification (BRS) serta UML."
weight = 3

[extra]
featured = false
category = "System Analysis"
filter_category = "system-analysis"
short_code = "03 · ANALISIS SISTEM"
short_title = "Pemodelan BPMN 2.0 & SRS"
year = "2025"
framework = "BPMN 2.0 & UML"
role = "Business & System Analyst"
object = "Sistem Pengajuan & Pelacakan Layanan Internal"
problem = "Alur pengajuan layanan internal mengalami antrean persetujuan ganda dan belum memiliki spesifikasi kebutuhan teknis yang baku."
phases = "Process Discovery, As-Is vs To-Be Modeling, Requirements Specification"
artifacts = "Diagram BPMN 2.0, Use Case, ERD, Dokumen BRS/SRS"
summary_approach = "Observasi proses berjalan (As-Is), pemangkasan langkah verifikasi berulang (To-Be BPMN 2.0), dan perancangan UML serta ERD."
summary_impact = "Aturan bisnis terdokumentasi jelas sejak awal sehingga menekan revisi fitur di tengah tahap pengembangan."
tags = ["BPMN 2.0", "UML", "System Analysis", "ERD", "BRS / SRS"]
preview_image = "images/process-system.png"
diagram = "images/process-system.png"
diagram_alt = "Diagram alur kerja proses bisnis dan kontainer data dari kiri ke kanan"
diagram_caption = "Gambar 1: Ilustrasi alur proses bisnis dan aliran data antar komponen sistem."
repo_url = "https://github.com/aatiquns"
+++

## Ringkasan Proyek

Sebelum membangun aplikasi baru, sering kali masalah utamanya terletak pada alur kerja yang belum ringkas. Proyek ini memetakan proses pengajuan layanan internal dari awal sampai selesai guna memangkas langkah persetujuan ganda dan memperjelas kebutuhan fungsional sistem.

## Langkah Pengerjaan

1. **Observasi & Pemetaan Alur *As-Is*:** Mendokumentasikan tahapan proses eksisting menggunakan notasi **BPMN 2.0** untuk melihat di mana berkas paling sering tertahan.
2. **Rancangan Proses *To-Be*:** Menggabungkan tahap verifikasi yang berulang dan menambahkan notifikasi status otomatis bagi pemohon.
3. **Spesifikasi Kebutuhan & Model Data:** Menyusun daftar kebutuhan fungsional dan non-fungsional ke dalam dokumen **SRS**, dilengkapi diagram *Use Case*, *Activity Diagram*, serta rancangan basis data relasional (*ERD*).

## Dampak Rancangan

- Memperjelas aturan bisnis (*business rules*) untuk setiap peran pengguna sebelum tim pengembang mulai menulis kode.
- Meminimalkan revisi fitur di tengah jalan karena alur data, validasi input, dan skenario pengecualian sudah disepakati sejak awal.
