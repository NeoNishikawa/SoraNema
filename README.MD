<div align="center">

<img src="public/assets/logo.png" alt="Logo SoraNema" width="120" />

# SoraNema

### Anime Pribadi, Tanpa Ribet

Katalog, detail, episode, pencarian, koleksi, dan progres menonton untuk Windows, Android, web, dan varian Windows ringan. Data pengguna tetap lokal; tidak perlu akun SoraNema.

[![SoraNema Windows EXE](https://img.shields.io/badge/SoraNema%20Windows%20EXE-007acc?style=for-the-badge&logo=windows)](https://github.com/NeoNishikawa/SoraNema/releases/download/exe/SoraNema_X0.V4.N8_x64-setup.exe)
[![Android APK](https://img.shields.io/badge/Android%20APK-3ddc84?style=for-the-badge&logo=android)](https://github.com/NeoNishikawa/SoraNema/releases/download/apk/SoraNema-I0.V8-release.apk)
[![SoraHane Windows](https://img.shields.io/badge/SoraHane%20Windows-6f42c1?style=for-the-badge&logo=windows)](https://github.com/NeoNishikawa/SoraNema/releases/download/exe-Hane/SoraHane_1.0.3_x64-setup.exe)
[![Web Railway](https://img.shields.io/badge/Web%20Railway-0db97e?style=for-the-badge)](https://soranema.up.railway.app)

</div>

---

## Tentang

SoraNema adalah pelacak anime pribadi sekaligus ruang katalog. Kamu bisa mencari judul atau genre, membaca sinopsis + metadata + daftar episode, menyimpan koleksi, melanjutkan tontonan, dan melihat progres. Koleksi, progres, preferensi, dan riwayat pencarian disimpan di perangkat. Tidak ada akun SoraNema, sinkronisasi koleksi, atau server perantara SoraNema yang menyimpan data pengguna.

Internet tetap diperlukan untuk meminta katalog, mencari update, dan memutar streaming dari sumber eksternal. Ketentuan hak cipta, iklan, script, tracker, malware, dan keamanan di situs/player pihak ketiga mengikuti aturan pemilik sumber itu. SoraNema sendiri tidak menyisipkan iklan dan tidak memverifikasi izin pemilik hak cipta. Aplikasi gratis tidak sama dengan konten gratis, konten berlisensi, atau sumber bebas iklan.

### Kenapa SoraNema dibuat

Banyak website/aplikasi anime yang menyebut streaming gratis tidak selalu memperoleh izin dari pemegang hak cipta. Iklan dapat menjadi sumber pendapatan situs; itu sendiri belum membuktikan kontennya legal. Risiko memburuk ketika halaman diisi iklan judi online, banner + pop-up + redirect berulang, iklan palsu atau menyesatkan, phishing, penipuan, unduhan berbahaya, malware, script invasif, tracker, dan player eksternal yang memuat halaman tak dikenal.

Kadang situs yang memuat konten tanpa izin kurang memeriksa iklan + keamanan; kadang situs berlisensi tetap memakai iklan. Iklan judi, malware, iklan berlebihan, dan konten tanpa izin bukan satu kategori yang sama. SoraNema mengurangi gesekan itu dengan katalog + pencarian + koleksi + progres lokal + pemutar, tapi tidak menjanjikan konten eksternal pasti berizin, aman, resmi, atau bebas iklan. Untuk memastikan legalitas, cari channel resmi pemilik karya atau layanan anime berlisensi; ketentuan hukum bergantung yurisdiksi + persetujuan pemegang hak.

## Fitur

### SoraNema Android (.apk)

- **Streaming native**: Media3 / ExoPlayer; sumber video yang tidak bisa diputar langsung dibuka lewat browser. Nama produk **SoraNema**, `applicationId com.soranema.v2`, **`1.8.0`, `versionCode 18`**.
- **Beranda + populer + update**: **Populer Hari Ini** + **Update Harian** memuat otomatis; banner spotlight + rekomendasi + lanjutkan + katalog; skeleton loading saat Beranda + pencarian + filter memuat.
- **Pencarian lebih kuat**: pencarian saat mengetik + toleransi ketik salah + koreksi pencarian + `/genre:` kompatibilitas; sheet filter tipe (`TV`, `Movie`, `ONA`, `OVA`, `Special`) + genre + `Terapkan`; hasil per halaman dimuat paralel.
- **Kartu `boing`**: kartu anime memantul ketika intro selesai atau hasil pencarian/filter muncul; scroll biasa tidak memicu ulang.
- **Intro 7 detik**: `raw/intro.mp4`, `720×1280`, `45 fps`, H.264; tampil setiap aplikasi dibuka; tidak ada skip + tidak bisa dilewati. Katalog diminta di latar + Beranda disiapkan + data termuat saat intro selesai. `STATE_ENDED` melepas pemutar + transisi keras.
- **Logo Beranda + app**: menekan logo `SoraNema`, atau app/icon ketika aplikasi sudah berjalan, kembali ke Beranda + reset pencarian + filter + scroll + dialog + back stack. Pemutar/dialog di screen lain ikut dibuang. Intro yang masih berjalan tidak dipotong.
- **Koleksi + progres**: favorit + lanjutkan + per-anime progress; ekspor/impor JSON + bulk edit-delete; profil + statistik episode + backup/restore. Progres disimpan lokal, tidak ada sinkronisasi.
- **Aplikasi gratis**: tidak ada iklan SoraNema + pembelian + biaya tersembunyi; sumber anime eksternal tetap bisa beriklan, beraturan sendiri, kadaluwarsa, atau di-block.

### SoraNema EXE (Windows)

Rilis yang ditautkan: **SoraNema X0.V4.N8**, nomor teknis **`0.4.8`**. Nama versi `X0.V4.N8` berarti model aplikasi `X0`, pembaruan `V4`, nomor rilis `N8`; `X0` bukan versi web `1.x`. Windows EXE NSIS per-machine + WebView2, Electron + Express lokal, koleksi + progress + favorit di Local Storage WebView2.

- **Banner Update Hari Ini** + rekomendasi + light-theme readability; warna latar + outline + shadow + kontras teks diperbaiki.
- **Animasi**: transisi dark ↔ light "kulit tertarik" + vena warna symbiote; sidebar blob liquid; Favorite mekar emas; morph `+` storage keluar dari tombol. `prefers-reduced-motion` + tier performa rendah mematikan animasi berat.
- **Pencarian + koleksi + episode** + Favorite + `+`/mata + Local Storage; ekspor/impor + backup pengaman; Filter Katalog + Update Harian.
- **Update**: **Periksa Update** di bawah Feedback + auto-update; Feedback di `https://tally.so/r/zEMGRq`. Setelah update, `F5` atau restart bila tampilan lama + cache WebView2 dibersihkan.
- **Download** di fitur ini adalah **pemindai pustaka lokal**, bukan pengunduh anime dari internet. Anime tidak diunduh offline.
- **Catatan upstream**: **Ongoing Populer** (`airing`) dapat menghasilkan `503` kalau Hianime down/diblokir. `top` fallback ke Animasu; `airing` tidak diam-diam diganti data Top karena label akan menyesatkan. Streaming/mirror sumber bergantung situs pihak ketiga.
- **Pembaruan dari `0.1.0`**: satu instalasi manual dulu bila updater lama menunjuk repo `SoraNema-app` yang keliru; setelah versi lebih baru terpasang, update berikutnya berjalan di aplikasi.

> **Konflik versi dicatat**: snapshot source `Sora-exe-project\Nema` yang diperiksa berada di `0.4.9` / **SoraNema X0.V4.N9**. Tautan unduhan di atas memakai rilis publik **X0.V4.N8** yang kamu berikan + sudah diuji `HTTP 200`, bukan klaim bahwa source `Nema` checkout lokal = N8. Baca release notes versi rilis yang benar-benar kamu pasang.

### SoraHane (Windows ringan)

**SoraHane `1.0.3`** adalah penulisan ulang Windows lebih ringan dari SoraNema X0.V4.N6. Tauri 2 + Rust + Express lokal + HTML/CSS/JS tanpa framework; bundle server + public + package + node_modules; NSIS per-machine. SoraHane memakai satu sumber katalog **Animasu** dengan cache + pending request + probe mirror.

- **Intro 5 detik** di setiap buka + fade + fallback `9 s`; muted autoplay video `intro-sora-hane.mp4`. Logo `SoraHane` bisa ditekan untuk home + clear search + `loadPopuler`.
- **Update Hari Ini** + badge Baru/Sudah Rilis! + jadwal `/jadwal/`; **Populer**; **Lanjutkan Menonton** + Bersihkan; **riwayat** `localStorage`, key `sorahane:lanjut:v1`, maks `24`.
- **Pencarian saat diketik** + status `Mencari...` + koreksi hasil; **detail** + sinopsis + metadata + episode + genre.
- **Pemutar**: iframe mirror + pilih mirror + penanda mirror mati + mirror hidup + **Muat ulang** + **Tutup** + `Esc`. Detail kosong + panel tersembunyi tidak tampil.
- **Data lokal**: progress + riwayat + preferences di perangkat; tanpa akun + server perantara SoraNema. Internet tetap diperlukan untuk katalog + streaming.
- **Auto-update**: `latest.json` di tag `exe-Hane`; `download_and_install` + restart; per-machine dapat meminta izin admin.
- **Installer rilis**: `SoraHane_1.0.3_x64-setup.exe`; Windows 10/11 x64 + **Node.js LTS** harus tersedia + internet. Bundle **4.6 MiB** installer itu *tidak* sama dengan ukuran akhir setelah Node + WebView2 + dependency sistem.
- **Catatan sumber**: checkout `Sora-exe-project\Hane` punya `package.json` `1.0.0`, `src-tauri` + `tauri.conf` `1.0.3`; rilis publik + installer yang ditautkan `1.0.3`. `.keys`, server key + updater private key tidak perlu di-commit.

### Web

SoraNema Web tersedia di `https://soranema.up.railway.app`. Bagian web tidak punya intro EXE/APK; rincian server produksi + versi rilis web tidak dipakai untuk menebak kondisi live. Fitur umum katalog + pencarian + koleksi + progress + episode + responsive + light/dark tetap bergantung kondisi server + sumber anime. Jangan klaim web bebas iklan atau semua konten berlisensi.

## Unduh + cara memasang

### SoraNema Android

1. Unduh **[SoraNema-I0.V8-release.apk](https://github.com/NeoNishikawa/SoraNema/releases/download/apk/SoraNema-I0.V8-release.apk)**.
2. Buka berkas. Bila perangkat memunculkan **Pemblokiran menginstal aplikasi dari sumber tidak dikenal**, ketuk **Pengaturan** + aktifkan **Izinkan dari sumber ini** untuk pemutar yang kamu pakai; kembali + ketuk **Install**.
3. Bila aplikasi belum terdaftar di **Google Play**, peringatan sumber tidak dikenal normal; itu bukan otomatis peringatan virus.
4. Perlukan **Android** perangkat + internet + izin instal aplikasi sumber ini. Bila muncul permintaan sistem lainnya, baca + setujui hanya bila kamu memercayai paket ini.
5. Kamu bisa mematikan izin sumber tidak dikenal lagi setelah instalasi di `Pengaturan → Aplikasi → [pemutar yang kamu pakai]`, sesuai layar perangkat.

**Paket + rilis:** `com.soranema.v2`, `SoraNema-I0.V8-release.apk`, `1.8.0`, `versionCode 18`. Rilis ini memakai **package id baru** + masih terpasang bersama versi lama, **tidak menimpa** + **tidak memigrasi koleksi**. Verifikasi aplikasi baru dulu; hapus aplikasi lama bila ingin bersih. Untuk in-app update, file **`version.json`** harus ikut di-upload ke tag `apk`, isinya menunjuk APK + `sha256` + versi yang sama. Saat ini `version.json` remote sudah dicek + sesuai `sha256` asset `SoraNema-I0.V8-release.apk`. Tidak ada izin root + tidak ada server perantara SoraNema.

### SoraNema EXE (Windows)

1. Unduh **[SoraNema_X0.V4.N8_x64-setup.exe](https://github.com/NeoNishikawa/SoraNema/releases/download/exe/SoraNema_X0.V4.N8_x64-setup.exe)**.
2. Buka installer. Bila **Windows SmartScreen** muncul, baca sumber + checksum dulu; kalau kamu memercayai rilis ini, ketuk **More info** + **Run anyway**.
3. Pilih lokasi bila diminta + selesaikan NSIS. Per-machine install memerlukan hak admin.
4. Bila WebView2 belum ada, installer/system bootstrap mengikuti petunjuk sistem.
5. Buka **SoraNema**; update berikutnya memerlukan `latest.yml`, installer rilis, + asset pendukung dari publisher; `version.json` bukan format update SoraNema EXE.

### SoraHane (Windows)

1. Unduh **[SoraHane_1.0.3_x64-setup.exe](https://github.com/NeoNishikawa/SoraNema/releases/download/exe-Hane/SoraHane_1.0.3_x64-setup.exe)**.
2. Buka installer; bila **SmartScreen** muncul, ketuk **More info** + **Run anyway** setelah checksum + sumber kamu verifikasi.
3. Pastikan **Node.js LTS** terpasang + internet; pasang runtime yang diminta. Per-machine install memerlukan izin admin.
4. Buka **SoraHane**; auto-update meminta izin admin kalau installer per-machine. `latest.json` harus ada di release tag `exe-Hane`.

### Kembali ke Beranda

- **SoraNema Android:** logo `SoraNema` di Beranda / app icon saat app berjalan; ini reset rute + pencarian + filter + scroll + dialog + back stack.
- **SoraHane:** logo `SoraHane`; clear search + `loadPopuler`.
- **SoraNema EXE / Web:** ikuti navigasi **Home / Beranda** di sidebar; reset `F5` hanya me-reload cache, bukan undo data.

## Keamanan + verifikasi

### Verifikasi checksum

Tiga tautan unduhan di atas sudah diuji `HTTP 200`, metadata GitHub Releases dibaca, versi + `sha256` diperiksa. Sebelum memasang, cocokkan checksum file dengan **SHA-256 resmi di halaman rilis**. Di PowerShell:

```powershell
Get-FileHash .\SoraNema_X0.V4.N8_x64-setup.exe -Algorithm SHA256
Get-FileHash .\SoraNema-I0.V8-release.apk -Algorithm SHA256
Get-FileHash .\SoraHane_1.0.3_x64-setup.exe -Algorithm SHA256
```

Checksum remote GitHub yang dibaca untuk asset ini:

| Rilis | File | SHA-256 |
|---|---|---|
| SoraNema EXE X0.V4.N8 | `SoraNema_X0.V4.N8_x64-setup.exe` | `1bc8696423c0585e7317f8755dc96832e3ef31211f77654a9711f842f127cfa8` |
| SoraNema Android I0.V8 | `SoraNema-I0.V8-release.apk` | `ad12664c3b66fa2a7da0bc190c816fcd33787bb4f95934c9961d94df36e3ad4f` |
| SoraHane 1.0.3 | `SoraHane_1.0.3_x64-setup.exe` | `fe1e313d4f62735913baa3c43bc9fe0931d6bc4cb684b49d7ca4df10c115e71f` |

Checksum memastikan file sama dengan asset rilis; itu **bukan** pemindaian malware + bukan bukti konten anime eksternal legal. **SmartScreen** / **sumber tidak dikenal** / **Pemblokiran instalasi** bukan bukti virus. Kamu yang memutuskan apakah kamu percaya pembuat, publisher, URL resmi, checksum, + aturan platform.

- **Kenapa Windows SmartScreen?** Installer tidak terdaftar di sumber publisher tertentu / reputasi Windows belum dikenal. **More info** + **Run anyway** hanya bila kamu memercayai paket.
- **Kenapa Android "sumber tidak dikenal"?** Android memisahkan aplikasi di luar Play Store + meminta persetujuan per sumber. Android + app sendiri tidak menyalakan izin untuk kamu.
- **Tidak ada jaminan gratis/legal sumber.** Konten + iklan + malware di player pihak ketiga tidak dikendalikan SoraNema. Pilih sumber resmi + berlisensi bila itu kebutuhan kamu.
- **Data pengguna lokal.** Koleksi + progress + preferences + riwayat tidak otomatis pergi ke server SoraNema. Ekspor backup + jaga berkas JSON + cache + data aplikasi sendiri. Penggunaan anime + permintaan katalog + streaming tetap menghubungi sumber eksternal.

## Pembaruan + masalah

- **SoraNema Android:** periksa `version.json`, `versionCode`, `versionName`, `sha256`, nama file APK, + `com.soranema.v2`. Update `1.8.0` `versionCode 18`. Versi lama terpisah tidak berarti update gagal; hapus lama setelah verifikasi kalau kamu mau.
- **SoraNema EXE N8:** versi rilis `X0.V4.N8` + teknis `0.4.8`. Jangan pakai checklist N9 lokal untuk N8. Folder source N9 checkout bukan pengganti installer N8.
- **SoraHane `1.0.3`:** `package.json` `1.0.0`, `src-tauri` `1.0.3`, + rilis `SoraHane H.1` konflik versi administratif. **Checksum + release notes rilis `1.0.3` + installer itu** lebih penting daripada nama halaman release `H.1.1`. Verifikasi `latest.json` bila auto-update mengunduh versi berbeda.
- **Cache:** restart + F5 + clear WebView2 cache untuk tampilan lama. Cache bukan penghapusan data.
- **Upstream:** katalog + streaming kadang gagal + `503` + source blocked + mirror mati + situs sumber tidak tersedia. Itu bukan selalu bug SoraNema. Coba kembali + pilih mirror + buka channel resmi pemilik karya bila legal untuk kamu.
- **Sumber tidak dikenal + checksum** bukan menjamin app aman. Verify publisher + checksum + URL + versi + permissions + backup data.
