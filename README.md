# Fotoplot

Aplikasi web untuk menyusun foto di atas kertas siap cetak. Unggah satu foto, pilih ukuran foto (misalnya 3×4) dan ukuran kertas (misalnya A4), lalu unduh PDF yang sudah tersusun rapi lengkap dengan garis potong..

Semua proses berjalan di browser. Foto Anda tidak pernah diunggah ke server.

**Demo:** https://massdoel.github.io/fotoplot

## Fitur

- Unggah foto dengan klik atau drag & drop
- Crop otomatis mengikuti rasio ukuran foto, bisa digeser dan di-zoom
- Ukuran foto: preset 2×3, 3×4, 4×6, 3×3, 2×2 inci, atau ukuran bebas dalam mm, cm, dan inci
- Ukuran kertas: A3, A4, A5, F4/Folio, Letter, 4R, 5R, atau custom (mm)
- Orientasi kertas otomatis, potret, atau lanskap
- Foto diputar 90° secara otomatis bila susunan itu lebih banyak muat
- Pengaturan margin kertas, jarak antar foto, dan jumlah salinan (atau isi penuh)
- Garis potong: garis penuh, tanda sudut, atau tanpa garis, dengan tebal dan warna yang bisa diatur
- Pratinjau langsung dan informasi jumlah foto per lembar
- Ekspor PDF berukuran fisik asli dengan resolusi 300 DPI, atau cetak langsung

## Cara pakai

1. Unggah foto.
2. Pilih ukuran foto dan atur posisi crop.
3. Pilih ukuran kertas dan orientasi.
4. Atur margin, jarak antar foto, jumlah salinan, dan garis potong.
5. Klik **Unduh PDF** atau **Cetak**.

### Tips mencetak

- Pilih skala **100%** atau **Actual size**. Jangan pilih "Fit to page", karena ukuran foto akan melenceng.
- Beri margin kertas minimal 5 mm agar tanda sudut tidak terpotong oleh area cetak printer.
- Gunakan kertas foto dan pengaturan kualitas tinggi di printer untuk hasil terbaik.

## Menjalankan di komputer sendiri

Tidak perlu instalasi atau build. Cukup unduh repositori ini lalu buka `index.html` di browser.

```bash
git clone https://github.com/massdoel/fotoplot.git
cd fotoplot
# buka index.html di browser, atau jalankan server lokal:
python3 -m http.server 8000
```

Lalu buka http://localhost:8000.

Pembuatan PDF memakai pustaka jsPDF yang dimuat dari CDN, jadi dibutuhkan koneksi internet. Untuk memakainya sepenuhnya offline, unduh `jspdf.umd.min.js` dan ganti alamat pada tag `<script>` di `index.html`.

## Deploy

Aplikasi ini hanya satu berkas statis, jadi bisa di-hosting di mana saja.

**GitHub Pages**
1. Unggah `index.html` ke repositori.
2. Buka *Settings → Pages*.
3. Pada *Source*, pilih branch `main` dan folder `/ (root)`, lalu simpan.

**Netlify**
Buka app.netlify.com/drop lalu seret berkas `index.html`.

**Vercel atau Cloudflare Pages**
Hubungkan repositori, kosongkan build command, dan isi folder output dengan `/`.

Untuk domain sendiri, tambahkan di pengaturan *Domains* pada layanan yang dipakai lalu arahkan DNS sesuai petunjuknya.

## Cara kerja susunan

Jumlah foto yang muat dihitung dengan rumus berikut (semua dalam mm):

```
kolom = floor((lebar_kertas − 2 × margin + jarak) / (lebar_foto + jarak))
baris = floor((tinggi_kertas − 2 × margin + jarak) / (tinggi_foto + jarak))
```

Aplikasi mencoba kombinasi orientasi kertas dan rotasi foto, lalu memilih yang paling banyak muat. Grid diletakkan di tengah kertas supaya pemotongan lebih mudah.

## Teknologi

- HTML, CSS, dan JavaScript tanpa framework
- Canvas API untuk crop dan pratinjau
- [jsPDF](https://github.com/parallax/jsPDF) untuk ekspor PDF

## Struktur repositori

```
fotoplot/
├── index.html   # seluruh aplikasi (HTML, CSS, JS)
└── README.md
```

## Rencana pengembangan

- [ ] Beberapa foto berbeda dalam satu lembar
- [ ] Penggantian warna latar (merah atau biru) untuk pasfoto
- [ ] Simpan preset ukuran favorit
- [ ] Border tipis di sekeliling foto
- [ ] Ekspor ke JPG atau PNG

## Kontribusi

Saran dan perbaikan sangat diterima. Silakan buka *issue* atau kirim *pull request*.

## Lisensi

[MIT](LICENSE)
