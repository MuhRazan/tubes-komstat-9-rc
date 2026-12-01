# Gempa Bengkulu: dari Data Mentah ke Zona Sumber Gempa

Tugas Besar Komputasi Statistik — Kelompok 9, Kelas RC
Semester Ganjil 2026/2027

## Anggota

| Nama | NIM |
|---|---|
| Muhammad Razan Maulana Pratama | 124450031 |
| Ayu Andriani Parlina Wati | 124450058 |
| Dwi Rahma Fitriani | 124450084 |
| Faizatun Najmi | 124450126 |

**Dosen Pengampu:** Mika Alvionita S., Yoga Aji Sukma, Yustida Bellini, Linda Rassiyanti

## Ringkasan

Katalog gempa USGS 2016–2025 di sekitar Sumatera bagian selatan berisi 389 kejadian. Data tersebut disaring dengan batas Provinsi Bengkulu ditambah perairan 150 km, lalu dianalisis secara deskriptif dan dikelompokkan dengan K-means.

Hasil penyaringan: **332 gempa** (85,3%) masuk wilayah studi, 57 kejadian (14,7%) berada di luar wilayah dan dikeluarkan.

## Temuan utama

- Magnitudo berkisar 4,0–6,9 dengan rata-rata 4,62 dan median 4,5.
- **82,5% gempa berada di bawah M5**; hanya 3 kejadian mencapai M6 atau lebih.
- Kedalaman rata-rata 54,2 km.
- Tahun tersibuk adalah **2020 dengan 50 gempa**; Agustus 2020 mencatat 10 kejadian.
- K-means membagi lokasi menjadi **3 zona**:
  - Zona A — lepas pantai barat laut: 113 gempa, kedalaman rata-rata 59,6 km, magnitudo maksimum 6,4.
  - Zona B — lepas pantai barat daya: 123 gempa, kedalaman rata-rata 42,6 km, magnitudo maksimum 6,9.
  - Zona C — dekat Manna: 96 gempa, kedalaman rata-rata 62,7 km, magnitudo maksimum 5,5.
- K-means pada kedalaman dan magnitudo menghasilkan **3 jenis gempa**:
  - Paling dangkal dan lemah: 136 gempa, kedalaman rata-rata 39,3 km.
  - Menengah dan kuat: 107 gempa, kedalaman rata-rata 52,7 km, magnitudo rata-rata 5,1.
  - Paling dalam dan lemah: 89 gempa, kedalaman rata-rata 78,7 km.

## Isi repositori

| Lokasi | Isi |
|---|---|
| `Kode/codeR_9_RC.Rmd` | Kode R dan narasi analisis lengkap |
| `Data/Data Tubes Komstat 2026.csv` | Data mentah USGS, 389 baris, 22 kolom |
| `Data/gempa_bengkulu_bersih.csv` | Data bersih 332 baris dengan kolom turunan |
| `Laporan/gempa_bengkulu.html` | Laporan analisis hasil knit R Markdown |
| `PPT/PPT_9_RC.pptx` | Presentasi 10 slide |
| `Video/Video_9_RC.mp4` | Video dokumentasi proses pengerjaan, 75 detik |
| `plots/` | Gambar hasil analisis: peta, magnitudo, per tahun, heatmap |

## Metode

1. **Pemeriksaan data.** Membaca katalog USGS, memeriksa tipe kolom, nilai kosong, dan konsistensi satuan.
2. **Penyaringan spasial.** Batas Provinsi Bengkulu diambil dari Natural Earth skala 1:10 juta. Buffer 150 km dihitung dalam proyeksi UTM zona 47S agar jarak benar-benar 150 km, lalu titik gempa diuji dengan `st_intersects`.
3. **Statistik deskriptif.** Sebaran magnitudo, kedalaman, jumlah gempa per tahun, dan pola bulanan.
4. **K-means zona.** Koordinat gempa dikelompokkan untuk jumlah klaster 2–8. Zona dipilih dengan syarat minimal 3 zona, tiap zona memuat sedikitnya 10% data, dan nilai silhouette tertinggi.
5. **K-means jenis gempa.** Kedalaman dan magnitudo distandardisasi, lalu dikelompokkan menjadi tiga jenis dan diurutkan dari yang paling dangkal.
6. **Visualisasi.** Peta sebaran dan zona dibuat dengan `sf` dan `ggplot2`; grafik magnitudo, jumlah per tahun, dan heatmap bulan–tahun dibuat dengan `ggplot2`.

## Menjalankan ulang

Prasyarat: R 4.x dan RStudio.

```r
install.packages(c("ggplot2", "sf"))
```

Buka `Kode/codeR_9_RC.Rmd`, lalu klik **Knit**. Dokumen akan membaca data langsung dari Google Drive yang tertaut di bagian awal kode. Salinan data mentah juga tersedia di `Data/` untuk penggunaan luring.

Kolom turunan pada data bersih:

| Kolom | Arti |
|---|---|
| `waktu` | Waktu kejadian dalam format tanggal-jam |
| `tahun`, `bulan` | Tahun dan bulan kejadian |
| `klaster_zona` | Nomor klaster hasil K-means koordinat |
| `zona` | Label zona A, B, atau C |
| `kelompok_jenis` | Nomor klaster hasil K-means kedalaman–magnitudo |
| `jenis_gempa` | Label jenis gempa |

## Sumber data dan alat

- Katalog gempa: USGS Earthquake Catalog, 2016–2025.
- Batas wilayah: Natural Earth, skala 1:10 juta.
- Perangkat lunak: R, `ggplot2`, `sf`.
- Metode: statistik deskriptif, K-means, silhouette.
