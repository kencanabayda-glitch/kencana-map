# Portofolio Map Biru

Website portofolio pribadi dengan konsep map folder interaktif yang menampilkan karya, konten digital, dan proyek kreatif dalam satu halaman.

Website ini dibuat sebagai portofolio untuk bidang kreator konten dan pengelolaan media sosial.

**Demo langsung:** https://kencanabayda-glitch.github.io/kencana-map/ 

## Teknologi
- HTML5
- CSS3 (transisi, keyframes, transformasi 3D, desain responsif)
- JavaScript (tanpa framework)
- Bootstrap 5.3 (grid, tombol, badge, modal, toast) melalui CDN

## Fitur
- Animasi buka-tutup map berbasis CSS 3D dan JavaScript
- Penyaring karya berdasarkan kategori
- Galeri karya dengan tampilan besar (modal Bootstrap)
- Tombol salin email dengan pemberitahuan (toast Bootstrap)
- Responsif untuk laptop, tablet, dan telepon genggam

## Struktur Proyek
```
index.html          struktur halaman dan seluruh isi
css/gaya.css        tampilan dan animasi
js/skrip.js         interaksi
assets/img/         foto profil dan gambar karya
```

## Cara Mengedit

- Teks: edit bagian yang tersedia di index.html.
- Foto dan karya: simpan gambar di folder assets/img/, kemudian sesuaikan atribut src dan data-gambar.
- Warna dan animasi: ubah variabel pada bagian :root di css/gaya.css.
- Durasi animasi: sesuaikan nilai --durasi di CSS dengan DURASI di js/skrip.js.

## Publikasi Website

- Website dipublikasikan menggunakan GitHub Pages.
- Unggah seluruh file proyek ke repositori GitHub.
- Buka Settings → Pages.
- Pilih Deploy from a branch.
- Pilih branch main dan folder / (root).
- Klik Save.
- Tunggu proses publikasi selesai, kemudian buka alamat GitHub Pages yang tersedia.
