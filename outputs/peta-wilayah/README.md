# Peta Wilayah Indonesia sampai Kelurahan/Desa

Peta web interaktif (Leaflet + OpenStreetMap): 83.246 poligon kelurahan/desa (dari 83.762), dengan kode wilayah Kemendagri dan kode pos Pos Indonesia.

## Menjalankan di komputer sendiri
Halaman ini harus dibuka lewat server web (tidak bisa dengan klik dua kali file HTML).

    cd peta-wilayah
    python3 -m http.server 8000
    # buka http://localhost:8000

Untuk server perusahaan: unggah seluruh folder ini ke web server statis (Nginx, Apache, S3, dsb). Aktifkan kompresi gzip untuk file .json supaya jauh lebih cepat.

## Isi
- index.html : peta
- data/index.json : daftar provinsi dan kab/kota beserta kotak batas
- data/kec/<kode kab/kota>.json : batas kecamatan per kab/kota (hasil gabungan poligon desa, disederhanakan)
- data/kel/<kode kab/kota>.json : poligon desa per kab/kota (GeoJSON, 514 file)
- data/search.json : indeks pencarian
- data/tanpa_poligon.json : 516 kode desa yang batasnya belum tersedia di sumber

## Cara pakai
- Alur bertingkat: klik titik biru (kab/kota) lalu tampil kecamatan; klik kecamatan lalu tampil desa/kelurahan. Gunakan tautan di bawah peta (Indonesia > Provinsi > Kab/Kota) atau dropdown untuk kembali naik.
- Cari nama desa/kelurahan, kecamatan, atau kode pos (min. 3 huruf).
- Klik poligon untuk melihat kecamatan, kode pos, kode wilayah, dan status validasi kode pos.
- Warna bisa per kecamatan atau per status validasi kode pos.

## Batasan
- Batas wilayah: repositori terbuka cahyadsn/wilayah_boundaries (Kepmendagri 300.2.2-2430/2025), poligon disederhanakan, dikerjakan pihak ketiga. Bukan data resmi BIG/Kemendagri; hanya untuk visualisasi internal, bukan batas hukum.
- 516 desa tidak punya poligon (di sumber hanya berupa kotak placeholder, sengaja tidak ditampilkan).
- Kode pos: lihat kolom status validasi di Wilayah-Indonesia_Dataset_v2.xlsx. Verifikasi manual sebelum dipakai untuk alamat resmi.
- Peta dasar OpenStreetMap memerlukan internet.
