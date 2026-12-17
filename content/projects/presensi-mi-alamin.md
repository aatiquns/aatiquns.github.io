+++
title = "Sistem Presensi Digital Madrasah Berbasis Geolokasi (MI Al-Amin)"
description = "Aplikasi presensi karyawan dan guru MI Al-Amin dengan validasi koordinat GPS radius sekolah, jadwal harian real-time WIB, rekap keterlambatan otomatis, dan alur pengajuan izin serta cuti digital."
weight = 2

[extra]
featured = false
category = "Sistem Informasi"
filter_category = "system-analysis"
short_code = "02 · SISTEM PRESENSI GPS"
short_title = "Presensi Digital Madrasah (MI Al-Amin)"
year = "2026"
framework = "Geolocation GPS · RBAC · Web App"
role = "System Analyst & Fullstack Developer"
object = "MI Al-Amin"
problem = "Pencatatan kehadiran guru dan karyawan madrasah secara manual menyulitkan verifikasi keberadaan di area sekolah serta rekapitulasi izin atau cuti bulanan."
phases = "Analisis Alur Presensi & Pengajuan Cuti, Perancangan Validasi Radius GPS, Implementasi Dashboard Real-Time"
artifacts = "Aplikasi Presensi Digital MI Al-Amin & Panel Cuti/Izin"
summary_approach = "Menerapkan validasi koordinat GPS ke titik lokasi sekolah disertai pemisahan hak akses Guru/Karyawan dan Administrator Tata Usaha."
summary_impact = "Pencatatan presensi masuk dan pulang tercatat real-time lengkap dengan jarak GPS serta alur persetujuan izin/cuti dalam satu portal."
tags = ["Geolocation GPS", "RBAC", "Presensi Digital", "Web App"]
preview_image = "images/projects/alamin-dashboard.jpg"
diagram = "images/projects/alamin-dashboard.jpg"
diagram_alt = "Tampilan Dashboard Presensi Hari Ini pada Sistem Presensi Digital Madrasah MI Al-Amin"
diagram_caption = "Gambar 1: Dashboard Presensi Hari Ini MI Al-Amin dengan jam real-time WIB, tombol catat presensi GPS, dan status jadwal harian."
gallery = [
  { image = "images/projects/alamin-dashboard.jpg", label = "Dashboard Presensi", alt = "Dashboard Presensi Hari Ini MI Al-Amin menampilkan jam WIB real-time dan tombol catat presensi GPS", caption = "Dashboard karyawan/guru: pencatatan presensi masuk dan pulang berbasis verifikasi koordinat GPS dan jadwal harian.", full = false },
  { image = "images/projects/alamin-login.jpg", label = "Halaman Autentikasi", alt = "Halaman masuk Sistem Kehadiran Digital MI Al-Amin", caption = "Halaman masuk sistem kehadiran digital dengan ringkasan tiga modul utama: akurasi GPS, rekap real-time, dan pengajuan izin/cuti.", full = false }
]
+++

## Ringkasan Proyek

**Sistem Presensi Digital MI Al-Amin** dirancang untuk menertibkan pencatatan kehadiran guru serta karyawan madrasah secara daring. Setiap catatan presensi masuk dan pulang memverifikasi jarak koordinat GPS pengguna terhadap titik lokasi Madrasah Ibtidaiyah Al-Amin sehingga keabsahan kehadiran dapat dipertanggungjawabkan.

## Fitur Utama Sistem

- **Validasi Radius Lokasi GPS:** Saat tombol *Catat Presensi Masuk* ditekan, sistem meminta izin lokasi perangkat lalu mencatat koordinat dan jarak pengguna ke titik sekolah.
- **Dashboard Jadwal & Jam Real-Time:** Menampilkan waktu Indonesia Barat (WIB) secara langsung, status presensi masuk dan pulang, serta panel *Jadwal Hari Ini*.
- **Pengajuan Cuti & Izin Terintegrasi:** Menyediakan modul pengajuan izin maupun cuti digital dalam portal yang sama, terpisah menurut peran *Karyawan / Guru* dan *Administrator Tata Usaha*.
