<div align="center">

<img src="public/assets/logo.png" alt="Logo SoraNema" width="120" />

# SoraNema

### Anime Pribadi, Tanpa Ribet

Pelacak anime pribadi: katalog, detail, episode, dan progres menonton
yang tersimpan di perangkat sendiri, tanpa akun dan tanpa ribet.

[![Windows EXE](https://img.shields.io/badge/Windows%20EXE-007acc?style=for-the-badge&logo=windows)](https://github.com/NeoNishikawa/SoraNema/releases/tag/exe-Hane)
[![Android APK](https://img.shields.io/badge/Android%20APK-3ddc84?style=for-the-badge&logo=android)](https://github.com/NeoNishikawa/SoraNema/releases/tag/apk)
[![Web Railway](https://img.shields.io/badge/Web%20Railway-0db97e?style=for-the-badge)](https://soranema.up.railway.app)

</div>

---

## Tentang

SoraNema adalah pelacak anime pribadi sekaligus ruang katalog: cari judul atau genre, baca sinopsis, detail, dan daftar episode, simpan koleksi, lanjutkan tonton, dan pantau progres. Koleksi, progres, preferensi, dan riwayat pencarian tetap di perangkat; tidak ada akun SoraNema atau server perantara SoraNema yang menyimpan data pengguna.

Internet tetap diperlukan untuk meminta katalog, mencari update, dan memutar streaming dari sumber eksternal. Ketentuan hak cipta, iklan, script, tracker, malware, dan keamanan di situs/player pihak ketiga tetap mengikuti aturan pemilik sumber itu; SoraNema sendiri tidak menyisipkan iklan dan tidak memverifikasi izin pemilik hak cipta. Aplikasi gratis tidak sama dengan konten gratis, konten berlisensi, atau sumber bebas iklan.

### Kenapa SoraNema dibuat

Banyak website/aplikasi anime yang menyebut streaming gratis tidak selalu memperoleh izin dari pemegang hak cipta. Iklan dapat menjadi sumber pendapatan situs; itu sendiri belum membuktikan kontennya legal. Risiko memburuk ketika halaman diisi iklan judi online, banner, pop-up, redirect berulang, iklan palsu atau menyesatkan, phishing, penipuan, unduhan berbahaya, malware, script invasif, tracker, dan player eksternal yang memuat halaman tak dikenal. Kadang situs yang memuat konten tanpa izin kurang memeriksa iklan dan keamanan; kadang situs berlisensi tetap memakai iklan. Iklan judi, malware, dan iklan berlebihan bukan satu kategori yang sama.

SoraNema mengurangi gesekan itu dengan katalog, pencarian, koleksi, progres lokal, dan pemutar; bukan menjanjikan bahwa konten dari sumber eksternal pasti berizin, aman, resmi, atau bebas iklan. Untuk memastikan legalitas, cari channel resmi pemilik karya atau layanan anime berlisensi; ketentuan hukum bergantung yurisdiksi + persetujuan pemegang hak.

## SoraHane (Windows)

SoraHane adalah varian Windows yang lebih ringan dari SoraNema X0.V4.N6. Bagian antarmuka ditulis ulang tanpa framework; server Express lokal minimal dipertahankan supaya aplikasi terbuka cepat, komponen yang tidak dipakai tidak ikut.

- **Intro 5 detik** : logo, nama, dan "O tanoshimi kudasai". Intro menutupi waktu muat data: katalog sudah diminta di latar belakang, jadi halaman utama langsung terisi saat intro selesai.
- **Auto-update** : sejak H1 aplikasi memeriksa `latest.json` saat dibuka dan memasang versi baru sendiri (selepas 1.0.3: otomatis).
- **Update Hari Ini** : rail di atas katalog: anime dari Animasu yang mendekati rilis (`/jadwal/`), badge "Sudah Rilis!"/Baru, klik buka detail.
- **Pencarian** : hanya hasil yang benar-benar cocok; sementara mencari, status "Mencari...".
- **Lanjutkan Menonton** : rail di atas katalog yang berisi episode terakhir (dari `localStorage`, maks 24); klik melanjutkan episode itu.
- **Pemutar** : Tutup/`Esc`, daftar mirror, penanda mirror mati (diputar yang hidup).
- **Data lokal** : progres menonton tersimpan di perangkat; tanpa akun dan tanpa server perantara.
- **Installer 4.6 MiB** (membawa dependensi server).

Unduh: **[SoraHane H1](https://github.com/NeoNishikawa/SoraNema/releases/tag/exe-Hane)**

## Fitur (Windows, Android, Web)

- **Katalog & detail** : daftar anime, sinopsis, status, tipe, rating, studio, daftar episode.
- **Lanjutkan Menonton** : progres tersimpan per anime; ketuk kartu untuk langsung lanjut ke episode berikutnya.
- **Koleksi** : simpan anime favoritmu; hapus banyak sekaligus; ekspor dan impor koleksi sebagai file JSON.
- **Pencarian & genre** : ketik judul, atau tambahkan `/genre:romansa,isekai` untuk menyaring berdasarkan ratusan genre.
- **Episode berjendela** : daftar episode panjang dimuat bertahap agar aplikasi tetap ringan.
- **Layar utama** : koleksi, lanjutkan menonton, dan panduan muncul semuanya; progres tersimpan lokal.

### Android (.apk)

- **Streaming native**: player video bawaan; sumber video yang tidak bisa diputar langsung dibuka lewat browser.
- **Populer Hari Ini & Update Harian**: halaman depan memuat otomatis.
- **Intro 7 detik**: `720×1280`, `45 fps`, diputar setiap aplikasi dibuka + tidak bisa dilewati; katalog sudah diambil di latar selama intro, Beranda disiapkan, dan data termuat saat intro selesai.
- **Kartu `boing`**: kartu anime memantul ketika intro selesai atau hasil pencarian/filter muncul; scroll biasa tidak memicu ulang.
- **Skeleton loading**: kartu skeleton tampil ketika Beranda, pencarian, dan filter memuat, dengan indikator `Mencari`.
- **Logo Beranda + app**: menekan logo `SoraNema`, atau app/icon ketika aplikasi sudah berjalan, membawa kembali ke Beranda; pencarian, filter, scroll, dialog, dan back stack direset; intro yang masih berjalan tidak dipotong.
- **Aplikasi gratis**: tidak ada iklan SoraNema, pembelian, atau biaya tersembunyi; ini bukan jaminan bahwa sumber anime eksternal legal, gratis, atau bebas iklan.

## Keamanan & cara memasang

Aplikasi belum terdaftar di App Store atau Google Play, jadi instingkmu pertama perangkat kamu mungkin menolak. Itu normal; bukan tanda berbahaya.

### Android

1. Unduh `SoraNema-I0.V8-release.apk` dari [halaman rilis](https://github.com/NeoNishikawa/SoraNema/releases/tag/apk).
2. Buka berkas yang sudah diunduh.
3. Bila muncul jendela "Pemblokiran menginstal aplikasi dari sumber tidak dikenal", ketuk **Pengaturan** lalu aktifkan **Izinkan dari sumber ini**.
4. Kembali; ketuk **Install**.

Kamu hanya perlu menyalakan izin ini sekali khusus untuk SoraNema. Setelah pasang selesai, kamu boleh mematikan izinnya lagi di `Pengaturan → Aplikasi → SoraNema`.

### Windows

1. Unduh `SoraHane_1.0.0_x64-setup.exe` dari [halaman rilis](https://github.com/NeoNishikawa/SoraNema/releases/tag/exe-Hane).
2. Buka berkas yang diunduh.
3. Bila muncul jendela **Windows SmartScreen**, ketuk **More info**, lalu **Run anyway**.
4. Ikuti petunjuk installer seperti biasa.

### Verifikasi

Di halaman [rilis](https://github.com/NeoNishikawa/SoraNema/releases/tag/apk), SHA-256 berkas `SoraNema-I0.V8-release.apk` tercantum; kamu boleh membandingkannya dengan berkas yang kamu unduh untuk memastikan cocok.

### Kenapa "sumber tidak dikenal"?

Karena perangkat memperlakukan semua aplikasi non–Play Store sebagai "tidak dikenal". Itu bukan peringatan virus; itu perangkat bertanya apakah kamu percaya aplikasi ini. Kamu yang memutuskan : kami tidak bisa menyalakan izinnya untuk kamu, dan kamu bisa kapan pun mematikannya lagi.
