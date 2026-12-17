PERANCANG KURIKULUM PROGRAM STUDI METEOROLOGI ITB (versi mandiri)
==================================================================

ISI FOLDER
  index.html          aplikasi (buka file ini)
  data.js             data kurikulum yang dimuat saat aplikasi dibuka
  lib/exceljs.min.js  pustaka untuk tombol Unduh Excel (sudah di dalam folder, tidak perlu internet)

CARA MEMBUKA DI KOMPUTER (tanpa hosting)
  1. Ekstrak zip ini ke satu folder.
  2. Klik dua kali index.html (terbuka di Chrome atau Edge). Selesai.
  Di VS Code: klik kanan index.html > Open with Live Server (ekstensi Live Server).
  Jangan memakai "Run Code" atau F5.

CARA MENYIMPAN PERUBAHAN SAAT RAPAT
  - Setiap perubahan otomatis tersimpan sebagai draf di browser itu. Jika halaman
    tertutup, draf kembali saat dibuka di browser dan laptop yang sama.
  - Agar hasilnya bisa dipakai di laptop atau browser lain:
      1. Klik "Simpan data": browser mengunduh data.js.
      2. Timpa file data.js di folder aplikasi dengan file itu.
      3. Buka ulang index.html (di laptop lain: salin folder atau cukup file data.js-nya).
  - "Muat data": membuka file data.js dari lokasi lain tanpa menimpa file di folder.
  - "Reset": kembali ke isi data.js di folder. "Urungkan": membatalkan perubahan terakhir.
  - "Unduh Excel": file .xlsx dengan 3 sheet (struktur kurikulum, spesialisasi, katalog).
  Catatan: draf di browser yang lebih baru dari data.js akan dipakai lebih dulu.
  Jika data.js diganti dan tampilan belum berubah, tekan Reset.

HOSTING DI GITHUB PAGES (gratis)
  1. Buat akun di github.com, lalu New repository (misalnya: kurikulum-me), pilih Public.
  2. Add file > Upload files: unggah index.html, data.js, dan folder lib. Klik Commit.
  3. Settings > Pages > Source: "Deploy from a branch", Branch: main, folder: / (root) > Save.
  4. Tunggu 1-2 menit. Alamatnya: https://NAMAAKUN.github.io/kurikulum-me/
  Memperbarui data: unggah data.js yang baru (Add file > Upload files, nama sama, Commit).
  Perhatian: repositori Public berarti isi kurikulum bisa dilihat siapa saja yang tahu alamatnya.
  Halaman dari repositori Private umumnya butuh paket GitHub berbayar.

MENGUBAH TAMPILAN (buka index.html di VS Code)
  Font dan warna : variabel --font dan warna di bagian <style> paling atas.
  Aturan SKS     : const CFG di awal <script> (target 18, total 144, batas 20 / 24, slot pilihan).
  Data awal      : const RAW dan SPECS0 (dipakai jika data.js kosong atau setelah dihapus).
  Logo           : tag <img class="logo"> di header.
