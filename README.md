<p align="center"><img src="logo.png" width="160" alt="Logo Kompres Dokumen"></p>

<h1 align="center">Kompres Dokumen</h1>

<p align="center">Aplikasi Windows untuk mengecilkan PDF, Word, dan foto sampai di bawah ukuran target.</p>

## Fitur

- Mendukung PDF, DOCX, JPG, PNG, WEBP, BMP, dan TIFF
- Target ukuran bisa diatur (500 KB, 1 MB, 2 MB, atau angka sendiri)
- Bisa memproses banyak file sekaligus dengan cara seret dan lepas
- Hasil bisa digabung ke satu file ZIP
- Tampilan modern dengan tema gelap dan terang
- File diproses di komputer sendiri, tidak diunggah ke internet

## Cara Pakai

1. Pasang [Python 3.9+](https://www.python.org/downloads/) dan centang **Add to PATH**.
2. Unduh `Kompres.pyw`, lalu klik dua kali.
3. Seret file, pilih ukuran maksimal, lalu klik **Mulai Kompres**.

Library (`pypdfium2`, `pillow`, `pywebview`) dipasang otomatis saat pertama dijalankan, jadi perlu internet. Bila `pywebview` tidak tersedia, aplikasi dibuka di browser.

Hasil tersimpan di `Downloads/Kompres_Dokumen`.

## Membuat File EXE

Letakkan `Buat_EXE.bat`, `Kompres.pyw`, dan `icon.ico` dalam satu folder, lalu klik dua kali `Buat_EXE.bat`. Hasilnya ada di `dist/Kompres.exe`.

## Catatan

- PDF yang dikompres diubah menjadi gambar, sehingga teksnya tidak bisa lagi diseleksi atau dicari.
- File DOCX hanya bisa diperkecil jika berisi gambar JPG atau PNG.
- TIFF banyak halaman disimpan sebagai PDF.
- File lama di folder hasil tidak ditimpa, hasil baru diberi nomor.
- Foto yang dikompres disimpan sebagai JPG, dan latar transparan menjadi putih.
- File yang sudah di bawah target disalin apa adanya.

## Pembuat

Mekatik
