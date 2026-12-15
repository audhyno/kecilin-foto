# Kecilin Foto

Kecilkan ukuran foto langsung di browser. Cocok untuk formulir online yang membatasi ukuran file (misalnya maksimal 200 KB), kirim lewat WhatsApp atau email, dan mempercepat website. Foto tidak pernah diupload ke server.

## Fitur

- **Target ukuran**: isi batas maksimal (misalnya 200 KB), Kecilin Foto mencari kualitas terbaik yang masih di bawah batas itu. Kalau perlu, resolusi ikut diturunkan supaya foto tidak pecah.
- **Atur kualitas** secara manual kalau lebih suka cara biasa.
- **Resolusi maksimal**: 4K, Full HD, 1280 px, dan seterusnya, atau angka sendiri. Foto kecil tidak diperbesar.
- **Format hasil**: JPG, WebP, PNG, atau sama seperti aslinya. Warna latar bisa dipilih untuk bagian transparan saat diubah ke JPG (putih, merah, biru untuk pas foto).
- **Banyak foto sekaligus**: pilih file, tarik ke halaman, atau tempel dengan Ctrl+V. Unduh satu per satu atau semuanya dalam satu ZIP.
- **Bandingkan** foto asli dan hasil dengan penggeser, termasuk tampilan 100% untuk melihat detail.
- **Metadata dihapus**: lokasi GPS, tanggal, dan info kamera tidak ikut di hasil.
- Rotasi foto dari HP tetap benar (orientasi EXIF dibaca sebelum metadata dihapus).
- Kalau file asli ternyata sudah lebih kecil dari hasil kompres, file asli yang dipakai.
- Tombol **Bagikan** di HP untuk langsung mengirim hasil ke WhatsApp atau menyimpannya ke galeri.
- Pengaturan tersimpan otomatis di browser.

## Cara kerja target ukuran

1. Foto digambar ulang di canvas sesuai resolusi maksimal.
2. Selama sisi terpanjang masih di atas 1600 px, kualitas dijaga minimal 70. Kalau masih terlalu besar, resolusi diturunkan.
3. Di bawah 1600 px, kualitas boleh turun sampai 42, lalu dicari kualitas tertinggi yang masih di bawah target dengan pencarian biner.
4. Target dihitung dalam byte desimal (200 KB = 200.000 byte), jadi hasilnya lolos baik di sistem yang memakai 1000 maupun 1024 byte per KB.

## Menjalankan

Cukup buka `index.html` di browser. Tidak perlu build atau server. ZIP dibuat sendiri tanpa library.

## Catatan

- HEIC (foto iPhone) hanya bisa dibaca di Safari.
- GIF bergerak hanya diambil gambar pertamanya.
- Safari lama belum bisa membuat WebP; tombolnya otomatis dinonaktifkan.
