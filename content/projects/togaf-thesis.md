+++
title = "Perancangan Enterprise Architecture untuk Penyelarasan Tata Kelola TI Menggunakan TOGAF ADM"
description = "Studi kasus skripsi S1 Sistem Informasi: memetakan kondisi arsitektur berjalan, menutup celah integrasi antar unit, dan menyusun cetak biru serta roadmap implementasi berbasis TOGAF ADM."
weight = 1

[extra]
featured = true
category = "Enterprise Architecture"
filter_category = "enterprise-architecture"
short_code = "01 · UTAMA (SKRIPSI)"
short_title = "Cetak Biru EA Berbasis TOGAF ADM"
year = "2026"
framework = "TOGAF ADM"
role = "Peneliti & Enterprise Architect (Skripsi)"
object = "[Nama Instansi / Organisasi Objek Penelitian]"
problem = "Sistem di tiap unit berjalan sendiri-sendiri tanpa standar integrasi data, memicu input berulang, laporan lambat, dan investasi TI yang belum mengacu pada prioritas bisnis."
phases = "Preliminary Phase, Phase A (Architecture Vision), Phase B (Business), Phase C (Information Systems), Phase D (Technology), dan Phase E (Opportunities & Solutions)."
artifacts = "Architecture Principles, Value Chain & BPMN, Application Portfolio Catalog, Data Entity Matrix, Technology Blueprint, serta Implementation Roadmap."
summary_approach = "Pemetaan kondisi berjalan (As-Is) ke target (To-Be) dari Preliminary hingga Phase E dengan ArchiMate, BPMN, dan Gap Analysis."
summary_impact = "Menghasilkan katalog portofolio aplikasi, standar integrasi data, dan roadmap implementasi 3 gelombang berbasis risiko."
tags = ["TOGAF ADM", "Enterprise Architecture", "IT Governance", "ArchiMate", "BPMN 2.0", "Gap Analysis"]
preview_image = "images/togaf-layers.png"
diagram = "images/togaf-adm-cycle.svg"
diagram_alt = "Alur tahapan TOGAF ADM dari Preliminary hingga Phase E pada studi kasus skripsi"
diagram_caption = "Gambar 1: Cakupan fase TOGAF ADM yang diterapkan untuk menyusun cetak biru arsitektur enterprise."
+++

> **Catatan Template:** Ganti teks di dalam tanda kurung siku `[...]` dengan data aktual dari naskah skripsimu (nama instansi, jumlah responden wawancara, nama aplikasi yang ada, dan temuan spesifik).

## 1. Ringkasan Eksekutif

Skripsi ini merancang cetak biru Enterprise Architecture (EA) pada **[Nama Instansi / Perusahaan]** menggunakan kerangka kerja **TOGAF ADM** dari Preliminary Phase sampai Phase E (Opportunities and Solutions). Tujuan utamanya sederhana: memastikan pengembangan aplikasi dan belanja infrastruktur TI mengarah langsung pada kebutuhan layanan inti organisasi, bukan sekadar menambal masalah teknis sesaat.

Dari hasil pemetaan kondisi berjalan (*As-Is*) dan target (*To-Be*), penelitian ini menghasilkan katalog portofolio aplikasi, matriks keselarasan data antar unit, standar arsitektur teknologi, serta peta jalan implementasi bertahap yang dibagi berdasarkan urgensi risiko dan kesiapan sumber daya.

## 2. Latar Belakang & Masalah Tata Kelola

Pada kondisi awal di **[Nama Instansi / Perusahaan]**, pengembangan sistem informasi terjadi secara parsial mengikuti permintaan mendadak tiap divisi. Pola kerja seperti ini memunculkan empat masalah utama di lapangan:

1. **Silo aplikasi dan duplikasi data.** Data yang sama dicatat ulang di lebih dari satu sistem atau spreadsheet terpisah karena belum ada skema integrasi baku.
2. **Proses bisnis belum terstandar.** Alur kerja di lapangan sering bergantung pada koordinasi manual, sehingga waktu layanan sulit diukur dan rawan kesalahan pencatatan.
3. **Risiko ketergantungan infrastruktur.** Spesifikasi server, pencadangan data (*backup*), dan hak akses pengguna belum mengikuti kebijakan tata kelola yang seragam.
4. **Prioritas investasi TI kurang terarah.** Tanpa cetak biru bersama, pengajuan fitur atau aplikasi baru sulit dievaluasi kontribusinya terhadap sasaran bisnis organisasi.

## 3. Pendekatan & Fase TOGAF ADM

Untuk menjawab persoalan tersebut, perancangan disusun bertahap mengikuti siklus TOGAF ADM agar setiap keputusan teknis tetap bertumpu pada proses bisnis:

| Fase TOGAF | Fokus Analisis | Keluaran Utama |
| :--- | :--- | :--- |
| **Preliminary** | Menetapkan prinsip arsitektur dan aturan tata kelola TI organisasi | Dokumen *Architecture Principles* & ruang lingkup tim |
| **Phase A: Vision** | Memetakan pemangku kepentingan dan rantai nilai utama (*Value Chain*) | *Stakeholder Map Matrix* & *Architecture Vision* |
| **Phase B: Business** | Membandingkan proses bisnis berjalan (*As-Is*) dengan target (*To-Be*) | Diagram BPMN 2.0 & *Business Gap Analysis* |
| **Phase C: Info Systems** | Menata ulang entitas data serta hubungan antar aplikasi | *Data Entity Matrix* & *Application Portfolio Catalog* |
| **Phase D: Technology** | Menentukan standar platform, jaringan, keamanan, dan keandalan server | *Technology Architecture Blueprint* |
| **Phase E: Opportunities** | Menyusun prioritas paket kerja dan tahapan transisi sistem | *Implementation & Migration Roadmap* |

## 4. Artefak & Arsitektur Utama

Selama proses analisis dan perancangan, artefak utama yang disusun untuk menjadi acuan tim manajemen dan pengembang meliputi:

- **Value Chain & Pemetaan Proses Bisnis (BPMN):** Memisahkan aktivitas utama organisasi dengan aktivitas pendukung, lalu merapikan alur persetujuan yang sebelumnya berulang.
- **Katalog Portofolio Aplikasi & Matriks CRUD:** Mengelompokkan aplikasi yang perlu dipertahankan, diintegrasikan lewat API, atau dipensiunkan agar tidak ada lagi fungsi yang tumpang tindih.
- **Cetak Biru Infrastruktur & Kontrol Akses:** Menetapkan pemisahan lingkungan pengembangan dan produksi, jadwal pencadangan berkala, serta kontrol akses berbasis peran (*role-based access control*).

![Ilustrasi empat lapisan arsitektur enterprise TOGAF: Bisnis, Data, Aplikasi, dan Teknologi](/images/togaf-layers.png)

*Ilustrasi lapisan arsitektur enterprise (Bisnis, Data, Aplikasi, Teknologi). Kamu dapat menambahkan atau menggantinya dengan diagram ArchiMate/BPMN aktual skripsimu di `static/images/`.*

## 5. Hasil & Rekomendasi Tata Kelola

Agar cetak biru tidak berhenti sebagai dokumen teori, studi kasus ini merumuskan tiga rekomendasi tata kelola praktis untuk manajemen:

1. **Pembentukan Mekanisme Review Arsitektur:** Setiap pengadaan atau pembuatan modul sistem baru wajib melewati peninjauan kesesuaian data dan proses bisnis sebelum masuk tahap pengembangan.
2. **Penetapan Pemilik Data (*Data Ownership*):** Menunjuk penanggung jawab resmi untuk setiap entitas data master (seperti data pelanggan, pengguna, atau transaksi) guna mencegah inkonsistensi.
3. **Eksekusi Roadmap dalam 3 Gelombang:** Memprioritaskan integrasi data inti dan penguatan kontrol akses di gelombang pertama (jangka pendek), sebelum masuk ke otomasi pelaporan manajemen dan analitik di tahap berikutnya.
