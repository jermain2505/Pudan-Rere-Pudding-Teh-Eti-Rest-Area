# Seven Letters for Resti ♡

Website ulang tahun statis untuk GitHub Pages.

## Cara menjalankan di komputer
1. Ekstrak ZIP.
2. Buka folder `seven-letters-for-resti`.
3. Klik dua kali `index.html` atau buka dengan browser.

## Cara memasang di GitHub Pages
1. Login ke GitHub dan buat repository baru, misalnya `seven-letters-for-resti`.
2. Upload `index.html` ke bagian utama (root) repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu tekan **Save**.
6. Tunggu proses selesai. GitHub akan menampilkan alamat website yang bisa dibagikan.

## Catatan
- Status surat yang sudah dibuka disimpan di browser menggunakan `localStorage`.
- Status tersebut tersimpan pada browser dan perangkat yang sama, bukan tersinkron otomatis ke perangkat lain.
- Isi surat, judul, dan warna bisa diedit langsung di `index.html`.
- Font Google Fonts memerlukan koneksi internet; website tetap memakai font pengganti jika offline.
