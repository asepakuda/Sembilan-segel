# Sembilan Segel

RPG aksi 3D untuk HP. Agares memulai petualangan dari level 1. Dia lemah, sendirian, dan memegang Angkara, pedang iblis berskala absolut yang masih dikurung sembilan segel. Segelnya pecah satu per satu saat dia mengalahkan musuh yang levelnya lebih tinggi, dan takdir tidak pernah mengizinkannya mati.

Seluruh game ada di `index.html`. File lainnya dipakai supaya game bisa dipasang sebagai aplikasi.

## Memasang di GitHub lewat HP

1. Buka repository `Legenda-arunika` di Chrome, lalu tekan **Add file > Upload files**.
2. Pilih semua file ini sekaligus, lalu tekan **Commit changes**:
   `index.html`, `manifest.json`, `sw.js`, `ikon-192.png`, `ikon-512.png`, `ikon-maskable-192.png`, `ikon-maskable-512.png`, `layar-1.jpg`, `layar-2.jpg`, `layar-3.jpg`, `README.md`
3. Tunggu 2 sampai 5 menit, lalu buka alamat gamenya: `https://asepakuda.github.io/Legenda-arunika/`

Nama file jangan diubah, dan semuanya harus sejajar, tidak di dalam folder. File lama dengan nama yang sama akan tertimpa sendiri. Kalau HP menambahkan angka pada nama file, misalnya `index (1).html`, hapus dulu angkanya.

Untuk repository baru: buat repository **Public**, unggah file yang sama, lalu buka **Settings > Pages**, pilih **Deploy from a branch**, branch **main**, folder **/ (root)**, dan **Save**.

## Membuat APK di pwabuilder.com

APK yang sudah terpasang tidak perlu dibuat ulang. APK itu membuka alamat game di atas, jadi isinya ikut berubah setelah file baru diunggah. Buat APK baru hanya kalau ingin ikon yang baru.

1. Buka [pwabuilder.com](https://www.pwabuilder.com), tempel alamat game, lalu tekan **Start**.
2. Tekan **Package For Stores**, lalu pilih **Android**.
3. Pilih paket Android yang menghasilkan APK bertanda tangan (**Signing key: Create new**), lalu unduh filenya.
4. Buka file zip hasil unduhan, lalu pasang file `.apk` di dalamnya.

Simpan file kunci (`signing.keystore`) dan kata sandinya dari zip itu di tempat pribadi. Jangan diunggah ke GitHub. Kunci itu dibutuhkan kalau suatu saat APK yang sama ingin diperbarui.

### Menghilangkan bar alamat di atas APK

Bar alamat hilang setelah Android bisa memastikan bahwa APK dan alamat game dimiliki orang yang sama.

1. Buat repository baru bernama persis `asepakuda.github.io`, pilih **Public**.
2. Tekan **Add file > Create new file**, isi namanya `.nojekyll`, biarkan isinya kosong, lalu **Commit changes**.
3. Buat file lagi dengan nama `.well-known/assetlinks.json`. Isinya salin dari file `assetlinks.json` di dalam zip pwabuilder.
4. Aktifkan **Settings > Pages** di repository itu, tunggu beberapa menit, lalu pasang ulang APK.

## Cara bermain

| Tombol | Kegunaan |
| --- | --- |
| Sisi kiri layar | Berjalan dan berlari |
| Sisi kanan layar | Memutar kamera |
| Tombol merah besar | Menyerang. Tahan untuk menyerang terus, Agares mendekat sendiri |
| Panah ganda | Melesat untuk menghindar. Tepat waktu berarti serangan balasan menguat |
| Lima tombol jurus | Terbuka satu per satu saat segel pecah |
| Lingkaran bidik | Mengganti sasaran |
| Botol | Meminum ramuan |
| Auto | Agares bertarung sendiri |

Empat belas peti tua tersembunyi di lembah. Kotak emas di peta menunjukkan letaknya, dan peti terbuka sendiri saat Agares mendekat. Isinya ramuan, jiwa kuno, dan kekuatan yang menetap.

Tombol tiga garis berisi daftar 26 raja, pedang Angkara, peta, cara bermain, dan pengaturan. Kesulitan, kualitas gambar, cuaca, waktu, suara, serta letak tombol bisa diatur di sana. Kemajuan tersimpan otomatis di HP.

Di komputer: WASD berjalan, tetikus memutar kamera, J menyerang, K melesat, spasi melompat, 1 sampai 5 jurus.

## Kalau game terasa berat

Gambar menyesuaikan diri dengan kekuatan HP. Kalau masih patah-patah, buka **Pengaturan > Kualitas gambar** lalu pilih **Rendah** atau **Ringan**.
