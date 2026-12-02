# Hidup Berdampingan dengan Penyakit

Buku saku edukasi kesehatan untuk lansia dan keluarga. Versi web ini dibuat sebagai **satu file HTML mandiri**: seluruh gambar, video, dan font sudah ditanam di dalam file, sehingga buku tetap bisa dibaca tanpa internet setelah halaman terbuka.

## Isi folder

| File | Keterangan |
| --- | --- |
| `index.html` | Buku interaktif lengkap (13,5 MB, semua media sudah di dalam file) |
| `buku-lansia.pdf` | Versi cetak, 59 halaman, dengan bookmark |
| `icon-192.png` | Ikon aplikasi 192 px |
| `icon-512.png` | Ikon aplikasi 512 px |
| `icon-maskable-512.png` | Ikon maskable untuk Android |
| `apple-touch-icon.png` | Ikon untuk iOS (180 px) |
| `manifest.webmanifest` | Metadata nama, ikon, dan warna saat ditambahkan ke layar utama |
| `.nojekyll` | Mencegah GitHub Pages memproses file dengan Jekyll |

## Cara publish ke GitHub Pages

1. Masuk ke [github.com](https://github.com), lalu buat repository baru.
   - Nama contoh: `buku-lansia`
   - Pilih **Public**
   - Jangan centang "Add a README file" (kita sudah punya)
2. Buka repository, klik **Add file → Upload files**.
3. Seret **semua isi folder ini** ke halaman upload (bukan foldernya, tetapi file-file di dalamnya), lalu klik **Commit changes**.
4. Buka **Settings → Pages**.
5. Di bagian **Build and deployment**:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main`
   - **Folder**: `/ (root)`
   - Klik **Save**
6. Tunggu 1–2 menit. Alamat buku akan muncul di halaman Pages, biasanya:

   ```text
   https://USERNAME.github.io/buku-lansia/
   ```

   Ganti `USERNAME` dengan nama akun GitHub Anda.

7. Buka alamat tersebut di HP. Seluruh isi buku sudah ditanam di dalam `index.html`, jadi setelah halaman terbuka Anda bisa membacanya tanpa koneksi.

## Catatan

- **Jangan mengubah nama `index.html`.** GitHub Pages otomatis membukanya sebagai halaman utama.
- Jika situs belum muncul setelah 2–3 menit, buka **Settings → Pages** dan muat ulang halaman; proses deploy pertama kadang lebih lama.
- Jika upload lewat browser terasa lambat karena ukuran file, gunakan [GitHub Desktop](https://desktop.github.com/) atau Git di komputer.
- Ukuran `index.html` sekitar 13,5 MB karena video dan gambar ditanam sebagai base64. Loading pertama bisa memakan beberapa detik pada koneksi lambat; setelah halaman terbuka, seluruh isi buku sudah ada di perangkat.
- Untuk memperbarui buku, upload ulang `index.html` (dan file lain yang berubah), lalu commit. GitHub Pages akan memperbarui situs secara otomatis.
- File `buku-lansia.pdf` bisa diunduh langsung dari repository, misalnya:

  ```text
  https://USERNAME.github.io/buku-lansia/buku-lansia.pdf
  ```

- Domain sendiri (custom domain) bisa diatur di **Settings → Pages → Custom domain** bila diinginkan.

## Hak cipta

© Prof. apt. Henny Lucida, Ph.D. & apt. Wira Wahyudi Nandayasa, M.Farm.

Buku ini dipublikasikan untuk dibaca dan digunakan sebagai edukasi kesehatan. Silakan hubungi penulis untuk penggunaan ulang dalam skala besar atau penerbitan komersial.
