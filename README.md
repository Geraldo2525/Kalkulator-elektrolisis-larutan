# Lab Faraday

Web interaktif untuk belajar elektrolisis dan hukum Faraday. Ada simulasi animasi, kalkulator, perbandingan dua sel seri, kuis, dan ringkasan teori. Tanpa instalasi, cukup buka di browser.

**Demo:** https://USERNAMEKAMU.github.io/kalkulator-elektrolisis/

## Fitur

### Simulasi
- Sel elektrolisis animasi: ion logam bergerak ke katode dan endapan menebal
- Elektron mengalir di kabel, lajunya mengikuti besar arus
- Pilih zat (Cu, Ag, Au, Zn, Ni, Al, Cr, Sn, Pb)
- Atur arus 0,5 sampai 10 A dengan slider
- Percepat waktu hingga 3600 kali
- Grafik massa terhadap waktu secara langsung, lengkap dengan garis proyeksi

### Hitung (Faraday I)
- Tiga mode: cari massa, waktu, atau arus
- 12 zat bawaan, termasuk gas H₂, O₂, dan Cl₂ (volume STP dan RTP)
- Pilihan satuan: A/mA, detik/menit/jam, mg/gram/kg
- Langkah pengerjaan dan tombol salin hasil

### Faraday II
- Dua sel disusun seri dengan muatan listrik yang sama
- Diagram batang perbandingan massa zat A dan B
- Menampilkan massa ekuivalen, mol elektron, dan muatan listrik

### Kuis
- 6 soal pilihan ganda dengan pembahasan
- Skor di akhir dan bisa diulang

### Teori
- Ringkasan elektrolisis, Faraday I dan II, tetapan Faraday, penerapan, dan tokoh Michael Faraday

## Rumus

- Q = I × t
- mol elektron = Q ÷ F
- mol zat = mol elektron ÷ n
- m = mol zat × Mr
- m₁ : m₂ = (Ar₁ ÷ n₁) : (Ar₂ ÷ n₂)
- F (tetapan Faraday) = 96.500 C/mol

## Contoh

Tembaga (Cu), arus 2 A, waktu 30 menit:

- Q = 2 × 1.800 = 3.600 C
- mol elektron = 3.600 ÷ 96.500 ≈ 0,0373 mol
- mol Cu = 0,0373 ÷ 2 ≈ 0,0187 mol
- massa Cu = 0,0187 × 63,5 ≈ **1,19 gram**

## Cara menjalankan

1. Unduh file `index.html`.
2. Buka dengan browser (Chrome, Firefox, Safari, dll.).

Atau pakai lewat GitHub Pages: **Settings → Pages → Branch: main, folder / (root) → Save**.

## Struktur

    index.html   seluruh aplikasi (HTML, CSS, JavaScript) dalam satu file
    README.md    dokumentasi

## Teknologi

HTML, CSS, dan JavaScript biasa. Tanpa framework dan tanpa library luar. Tampilan menyesuaikan mode terang atau gelap dan nyaman di HP.

## Catatan

Hasil dihitung dengan asumsi efisiensi arus 100% dan massa atom relatif yang dibulatkan. Simulasi bersifat ilustrasi untuk belajar, bukan model fisika yang detail. Gunakan sebagai alat bantu belajar.

## Lisensi

Bebas dipakai dan dimodifikasi untuk belajar dan mengajar.
