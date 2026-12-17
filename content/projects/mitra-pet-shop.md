+++
title = "Sistem Etalase & Analisis Pola Belanja ECLAT (Mitra Pet Shop)"
description = "Aplikasi analisis transaksi kasir dan etalase toko berbasis algoritma ECLAT pada Mitra Pet Shop: mengolah 920 nota transaksi dan 179 varian produk menjadi 16 aturan asosiasi 2-itemset untuk penataan stok dan bundling otomatis."
weight = 3

[extra]
featured = false
category = "Data Mining & Web"
filter_category = "system-analysis"
short_code = "03 · ANALISIS POLA ECLAT"
short_title = "Analisis Pola Belanja ECLAT (Mitra Pet Shop)"
year = "2026"
framework = "Algoritma ECLAT · MySQL · Web App"
role = "System Analyst & Web Developer"
object = "Mitra Pet Shop"
problem = "Laporan penjualan konvensional hanya mencatat barang terlaris tanpa menunjukkan pasangan produk yang sering dibeli bersamaan, sehingga stok barang pendamping kerap habis lebih dulu."
phases = "Ekstraksi 920 Nota Kasir, Implementasi Algoritma ECLAT 2-Itemset, Integrasi Rekomendasi Bundling ke Etalase"
artifacts = "Mesin Aturan Asosiasi ECLAT & Katalog Etalase Terpadu"
summary_approach = "Menerapkan algoritma ECLAT (support dan confidence) pada 920 transaksi kasir MySQL lalu menampilkan saran bundling langsung di katalog produk."
summary_impact = "Menghasilkan 16 aturan asosiasi dominan 2-itemset dari 179 varian produk untuk mendukung penataan rak display dan stok gudang."
tags = ["Algoritma ECLAT", "Data Mining", "MySQL", "E-Catalog"]
preview_image = "images/projects/mitra-pet-shop-etalase-hero.jpg"
diagram = "images/projects/mitra-pet-shop-etalase-hero.jpg"
diagram_alt = "Tampilan Katalog Pakan dan Perlengkapan Kucing Mitra Pet Shop lengkap dengan label rekomendasi bundling otomatis"
diagram_caption = "Gambar 1: Etalase produk Mitra Pet Shop yang menampilkan label pasangan pembelian (bundling) hasil aturan asosiasi ECLAT."
gallery = [
  { image = "images/projects/mitra-pet-shop-etalase-hero.jpg", label = "Etalase & Bundling (Hero)", alt = "Katalog etalase produk Mitra Pet Shop dengan filter kategori dan badge rekomendasi bundling ECLAT", caption = "Etalase toko dengan filter kategori, pencarian produk, stok real-time, serta saran bundling otomatis dari pola nota kasir.", full = false },
  { image = "images/projects/mitra-pet-shop-beranda-full.jpg", label = "Beranda Riset (Penuh)", alt = "Tangkapan layar penuh halaman beranda Mitra Pet Shop dan metrik analisis ECLAT", caption = "Halaman beranda berisi konteks tantangan pengelolaan stok, alur aturan pasangan barang, dan metrik 920 transaksi / 16 aturan 2-itemset.", full = true },
  { image = "images/projects/mitra-pet-shop-etalase-full.jpg", label = "Etalase Toko (Penuh)", alt = "Tangkapan layar penuh katalog produk Mitra Pet Shop", caption = "Tangkapan layar penuh katalog etalase Mitra Pet Shop beserta indikator stok dan rekomendasi pasangan barang.", full = true }
]
+++

## Ringkasan Proyek

Aplikasi **Mitra Pet Shop (Etalase & Pola Belanja Kasir)** dikembangkan berdasarkan studi penerapan algoritma **ECLAT** (*Equivalence Class Transformation*) pada pola penjualan pakan dan perlengkapan kucing. Sistem membaca riwayat nota belanja di basis data **MySQL** untuk menemukan produk apa saja yang sering dibeli dalam satu keranjang transaksi.

## Temuan & Implementasi Sistem

- **Analisis Transaksi Riil:** Mengolah **920** transaksi nota kasir yang mencakup **179** varian produk makanan dan perlengkapan kucing, hingga menghasilkan **16** aturan asosiasi dominan 2-itemset.
- **Label Bundling di Etalase Produk:** Aturan pasangan produk (*support* dan *confidence*) ditautkan langsung ke kartu katalog, misalnya saran pasangan pembelian antara *Bolt Cat Tuna* dan *Pasir Clumping*, lengkap dengan filter kategori (*Pakan Kering*, *Pakan Basah*, *Pasir & Kebersihan*, *Perawatan & Vitamin*) dan status stok.
- **Dukungan Tata Kelola Stok Toko:** Membantu staf toko menyusun penempatan rak *display* serta menjaga ketersediaan barang pendamping agar tidak kosong saat jam ramai.
