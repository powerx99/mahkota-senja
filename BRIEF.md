# Brief Game: "Mahkota Senja" — Strategi Pixel Kerajaan

Brief untuk SEELE AI. Game strategi pixel 2D side-scrolling yang terinspirasi
genre-nya (bangun kerajaan kecil, rekrut rakyat, bertahan dari gelombang malam),
tetapi seluruh karakter, dunia, nama, dan mekanik spesifiknya orisinal.
Jangan menyalin aset, nama, peta, atau sistem persis dari game mana pun.

## Konsep inti
Pemain adalah penguasa kecil yang berkuda menyusuri hutan senja. Siang hari
mengumpulkan koin, merekrut pengembara, dan membangun pertahanan. Malam hari
makhluk bayangan datang dari tepi hutan menyerang perkemahan. Bertahan selama
mungkin, perbaiki kapal/gerbang bintang untuk pindah pulau.

## Karakter orisinal
- **Ratu Senja / Raja Fajar** (pemain): berkuda, tidak bertarung langsung,
  menjatuhkan koin untuk memerintah.
- **Pengembara**: rakyat netral di hutan; diberi koin jadi warga.
- **Pemburu**: warga berbusur, berburu kelinci/rusa siang hari, menjaga tembok malam.
- **Pekerja**: membangun dan memperbaiki struktur.
- **Penjaga Gerbang**: unit perisai lambat di garis depan.
- **Bayangan Kaki Panjang** (musuh): makhluk kurus bermata cahaya, mencuri
  koin dan alat; versi besarnya memukul tembok.

## Lingkungan (dunia reimajinasi)
- Hutan senja ungu-oranye, kabut rendah, kunang-kunang.
- Perkemahan pusat: api unggun yang membesar jadi balai batu.
- Ladang gandum di satu sisi, tambang kristal di sisi lain.
- Portal batu hitam di ujung peta sebagai sumber gelombang malam.
- Sungai kecil dengan jembatan kayu; dermaga kapal di tepi lain.

## Loop bermain pertama (5–10 menit)
1. Mulai di api unggun dengan kantong berisi 10 koin.
2. Jatuhkan koin ke pengembara terdekat → jadi warga.
3. Beli busur di gubuk pemburu → warga jadi pemburu, berburu kelinci,
   koin bertambah.
4. Bangun tembok kayu kecil di dua sisi perkemahan.
5. Malam pertama: 3 bayangan datang, pemburu menembak dari belakang tembok.
6. Pagi: perbaiki tembok, rekrut lagi, buka ladang.
7. Hari ke-5: gelombang lebih besar; pemain belajar mundur ke dalam tembok.
8. Tujuan jangka menengah: kumpulkan kristal, perbaiki kapal, berlayar.

## Progresi
- Api unggun → perkemahan → desa → kota batu (membuka bangunan baru).
- Alat tingkat lanjut: busur besi, palu batu, perisai baja.
- Patung berkah: kecepatan kuda, akurasi panah, koin ekstra dari berburu.
- Pulau berikutnya: musim dingin (ladang mati), pulau rawa (musuh terbang).
- Koin hilang semua + mahkota jatuh = kalah; mahkota bisa diambil lagi
  sebelum bayangan membawanya ke portal.

## Efek umpan balik (feedback)
- Koin jatuh: bunyi "cling", kilau kecil, warga berlari mengambil.
- Panah kena: musuh berkedip putih, angka koin melompat keluar.
- Tembok dipukul: layar bergetar tipis, serpihan kayu beterbangan.
- Malam tiba: musik mereda, warna langit bergeser, mata bayangan menyala
  di kegelapan sebelum mereka terlihat.
- Mahkota jatuh: waktu melambat sesaat, musik berhenti, denyut merah di tepi layar.
- Pagi selamat: lonceng kecil, burung berkicau, warga bersorak.

## Mekanik (terinspirasi genre, bukan salinan)
- Satu tombol perintah: menjatuhkan koin adalah satu-satunya interaksi;
  konteks menentukan hasilnya (rekrut, beli alat, bangun, perbaiki).
- Ekonomi koin fisik: koin bisa jatuh ke sungai dan hilang; kantong punya
  kapasitas, kelebihan tumpah.
- Warga otomatis memilih pekerjaan dari alat yang tersedia terdekat.
- Gelombang malam naik tiap hari; malam bulan merah = gelombang besar.
- Kuda punya stamina: gallop lama membuatnya lelah dan lambat.
- Tidak ada UI menu saat bermain; semua informasi lewat dunia (api, langit,
  bunyi).

## Gaya visual & audio
- Pixel art 2D, siluet gelap di latar senja bergradasi, pantulan air.
- Palet: ungu tua, oranye senja, teal malam, emas koin.
- Musik piano/strings minimalis, berubah mengikuti waktu hari.

## Batasan aman
- Semua nama, karakter, sprite, peta, dan teks orisinal.
- Mekanik genre umum (rekrut, bangun, bertahan malam) boleh; jangan meniru
  tata letak pulau, urutan upgrade, atau aset dari game sumber.
- Target: playable di browser HP, 60 FPS, kontrol sentuh kiri-kanan + tap koin.
