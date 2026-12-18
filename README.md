# Aset Digital Ku

Gudang aset pribadi untuk dipakai ulang di proyek video, ebook, proposal, dan katalog produk.
Simpan sekali di sini, pakai berkali-kali. Jangan edit file asli di repo ini dari proyek lain, copy dulu ke proyek tujuan.

## Struktur Folder

- gambar/host/ : karakter host, ekspresi dan pose. Contoh: 04_antusias.png
- gambar/background/ : latar belakang scene video dan cover ebook
- gambar/logo/ : logo dan ikon
- template/video/ : template scene dan storyboard video
- template/ebook/ : template cover dan isi ebook
- template/katalog/ : template katalog produk
- template/proposal/ : template proposal
- tools/ : prompt, script, dan catatan workflow

Catatan: folder template/video belum dibuat, buat saat template video pertama ditambahkan.

## Aturan Nama File

- Huruf kecil semua, tanpa spasi. Pakai tanda hubung atau underscore.
- Pakai nomor urut di depan untuk seri yang sama. Contoh: 01_sapa.png, 02_jelas.png, 03_tunjuk.png, 04_antusias.png
- Nama harus menjelaskan isi, bukan nama bawaan kamera atau WhatsApp.
- Ukuran gambar usahakan di bawah 2 MB per file.

## Cara Menambah Aset Baru

1. Copy file ke folder yang sesuai.
2. Rename sesuai aturan nama file.
3. Jalankan: git add .
4. Jalankan: git commit -m "tambah [nama aset]"
5. Jalankan: git push

## Cara Memakai di Proyek Lain

1. Clone repo ini sekali saja di komputer: git clone https://github.com/herioranje86-creator/aset-digital-ku.git
2. Di proyek baru, copy file yang dibutuhkan dari gudang ini ke folder aset proyek tersebut.
3. Kalau gudang ini diupdate dari komputer lain, jalankan git pull di folder gudang sebelum copy.

## Daftar Aset

- gambar/host/04_antusias.png : host ekspresi antusias
