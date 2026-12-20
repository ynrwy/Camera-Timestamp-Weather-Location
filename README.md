# CameraStamp
 
CameraStamp adalah aplikasi kamera berbasis React Native (Expo) yang menempelkan informasi waktu, lokasi, koordinat, suhu, dan kondisi cuaca langsung ke hasil foto. Foto dan informasinya digabung menjadi satu gambar utuh, sehingga cocok untuk dokumentasi kegiatan lapangan, laporan kerja, atau bukti kehadiran.
 
Proyek ini dibuat sebagai tugas mata kuliah Pemrograman Mobile.
 
## Daftar Isi
 
- [Fitur](#fitur)
- [Tampilan Aplikasi](#tampilan-aplikasi)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Download Aplikasi](#download-aplikasi)
- [Cara Menggunakan Aplikasi](#cara-menggunakan-aplikasi)
- [Izin yang Dibutuhkan](#izin-yang-dibutuhkan)
- [Menjalankan dari Source Code](#menjalankan-dari-source-code)
- [Membuat File APK](#membuat-file-apk)
- [Struktur Proyek](#struktur-proyek)
- [Cara Kerja](#cara-kerja)
- [Batasan](#batasan)
- [Pemecahan Masalah](#pemecahan-masalah)
 
## Fitur
 
- Pratinjau kamera secara langsung dengan dukungan kamera belakang dan depan.
- Stempel waktu (hari, tanggal, jam, menit, detik) yang berjalan secara real time pada pratinjau.
- Nama lokasi (jalan, kecamatan, kota) yang diperoleh dari GPS melalui reverse geocoding.
- Koordinat latitude dan longitude.
- Suhu dan kondisi cuaca saat ini dari Open-Meteo, tanpa API key.
- Informasi ditempelkan ke dalam foto, bukan hanya ditampilkan di layar.
- Tombol Refresh Info untuk memperbarui lokasi dan cuaca secara manual.
- Hasil foto dapat disimpan ke galeri perangkat.
 
## Tampilan Aplikasi
 
Tampilan sebelum pengambilan foto:
 
<img src="https://github.com/user-attachments/assets/f1b1ca8f-8655-47b4-b9ec-74c9a71dcb88" alt="Tampilan kamera sebelum mengambil foto" width="300" />
 
Tampilan setelah pengambilan foto:
 
<img src="https://github.com/user-attachments/assets/147c9bb5-28ae-4a7d-8d16-d8fa0c9d337f" alt="Tampilan pratinjau foto setelah diambil" width="300" />
 
## Teknologi yang Digunakan
 
| Komponen | Kegunaan |
|---|---|
| Expo (React Native) dan TypeScript | Kerangka kerja aplikasi |
| expo-camera | Pratinjau kamera dan pengambilan foto |
| expo-location | Koordinat GPS dan reverse geocoding |
| expo-media-library | Menyimpan foto ke galeri |
| expo-sharing | Alternatif penyimpanan melalui share sheet (Expo Go) |
| react-native-view-shot | Menggabungkan foto dan stempel menjadi satu gambar |
| react-native-safe-area-context | Penanganan area aman layar |
| Open-Meteo API | Data suhu dan cuaca (gratis, tanpa API key) |
 
## Download Aplikasi
 
File APK untuk Android dapat diunduh melalui tautan berikut:
 
[Unduh CameraStamp (APK)](https://expo.dev/artifacts/eas/7O1r6O7Il86mKzVHUjo_p9HR95ofeGZdqVhGtgoGqHw.apk)
 
Persyaratan:
 
- Perangkat Android.
- Koneksi internet (untuk nama lokasi dan data cuaca).
- GPS dalam keadaan aktif.
 
### Cara Memasang APK
 
1. Buka tautan unduhan di atas melalui peramban pada perangkat Android.
2. Setelah file terunduh, buka file tersebut.
3. Jika muncul peringatan keamanan, aktifkan opsi untuk mengizinkan pemasangan dari sumber ini (Install unknown apps).
4. Tekan Install, lalu buka aplikasi CameraStamp.
 
## Cara Menggunakan Aplikasi
 
1. **Buka aplikasi.** Saat pertama kali dibuka, aplikasi meminta izin kamera. Pilih Izinkan.
2. **Izinkan akses lokasi.** Aplikasi akan meminta izin lokasi. Pilih Izinkan saat aplikasi digunakan.
3. **Tunggu informasi dimuat.** Kartu informasi di bagian bawah layar akan menampilkan waktu, alamat, koordinat, suhu, dan kondisi cuaca. Jika masih tertulis "Memuat cuaca...", tunggu beberapa detik.
4. **Atur kamera.** Tekan Ganti Kamera untuk berpindah antara kamera belakang dan depan. Tekan Refresh Info untuk memperbarui lokasi dan cuaca.
5. **Ambil foto.** Arahkan kamera ke objek, lalu tekan tombol bulat putih di bagian bawah layar. Waktu pada stempel akan terkunci sesuai saat tombol ditekan.
6. **Periksa hasil.** Layar berpindah ke mode pratinjau yang menampilkan foto beserta stempel informasi.
7. **Pilih tindakan.**
   - Ulangi: membuang foto dan kembali ke kamera.
   - Simpan ke Galeri: menyimpan foto beserta stempel ke galeri perangkat.
8. **Lihat hasil.** Buka aplikasi Galeri atau Google Foto. Foto yang tersimpan sudah memuat stempel waktu, lokasi, dan cuaca.
 
## Izin yang Dibutuhkan
 
| Izin | Alasan |
|---|---|
| Kamera | Menampilkan pratinjau dan mengambil foto |
| Lokasi (saat aplikasi digunakan) | Mengambil koordinat dan nama lokasi |
| Foto dan media | Menyimpan hasil foto ke galeri |
 
Aplikasi tidak mengirimkan foto ke server mana pun. Koordinat hanya dikirim ke Open-Meteo untuk memperoleh data cuaca.
 
## Menjalankan dari Source Code
 
### Prasyarat
 
- Node.js versi LTS
- npm
- Perangkat Android dengan aplikasi Expo Go, atau emulator Android
 
### Langkah-langkah
 
1. Kloning repositori dan masuk ke folder proyek:
 
   ```bash
   git clone <url-repositori>
   cd CameraStamp
   ```
 
2. Pasang dependensi:
 
   ```bash
   npm install
   ```
 
   Jika ada package yang belum terpasang, jalankan:
 
   ```bash
   npx expo install expo-camera expo-location expo-media-library expo-sharing react-native-view-shot react-native-safe-area-context
   ```
 
3. Jalankan server pengembangan:
 
   ```bash
   npx expo start -c
   ```
 
4. Pindai kode QR yang muncul menggunakan Expo Go di perangkat Android. Perangkat dan komputer harus berada pada jaringan Wi-Fi yang sama.
 
### Catatan untuk Expo Go
 
Pada Android versi terbaru, Expo Go tidak dapat mengakses media library secara penuh. Pada kondisi ini, tombol Simpan ke Galeri akan membuka share sheet Android sebagai alternatif, dan foto dapat disimpan dari sana. Untuk penyimpanan langsung ke galeri, gunakan APK hasil build atau development build.
 
## Membuat File APK
 
Build dilakukan menggunakan EAS Build.
 
1. Pasang EAS CLI dan login:
 
   ```bash
   npm install -g eas-cli
   eas login
   ```
 
2. Hubungkan proyek ke akun Expo:
 
   ```bash
   eas init
   ```
 
3. Pastikan `eas.json` memuat profil `preview` dengan `buildType` bernilai `apk`:
 
   ```json
   {
     "cli": { "version": ">= 12.0.0" },
     "build": {
       "preview": {
         "distribution": "internal",
         "android": { "buildType": "apk" }
       }
     }
   }
   ```
 
4. Jalankan build:
 
   ```bash
   eas build --platform android --profile preview
   ```
 
5. Setelah selesai, tautan unduhan APK dapat dilihat dengan:
 
   ```bash
   eas build:view
   ```
 
   Tautan juga tersedia di dashboard expo.dev pada menu Builds.
 
## Struktur Proyek
 
```
CameraStamp/
├── App.tsx        # Seluruh logika dan antarmuka aplikasi
├── app.json       # Konfigurasi Expo, nama paket, dan izin
├── eas.json       # Konfigurasi EAS Build
├── package.json   # Daftar dependensi
└── README.md      # Dokumentasi proyek
```
 
## Cara Kerja
 
1. **Pengambilan data.** Saat aplikasi dibuka, `expo-location` mengambil koordinat GPS, lalu `reverseGeocodeAsync` mengubahnya menjadi nama jalan, kecamatan, dan kota. Koordinat yang sama dikirim ke Open-Meteo untuk memperoleh suhu dan kode cuaca (standar WMO), yang kemudian dipetakan ke teks bahasa Indonesia.
2. **Pengambilan foto.** `expo-camera` mengambil foto, dan waktu dikunci pada saat tombol ditekan.
3. **Penggabungan.** Foto dan kartu informasi ditempatkan dalam satu komponen `View`. `react-native-view-shot` mengubah komponen tersebut menjadi satu file JPG, sehingga stempel menjadi bagian dari gambar.
4. **Penyimpanan.** `expo-media-library` menyimpan file JPG ke galeri. Jika modul ini tidak tersedia (Expo Go), aplikasi memakai `expo-sharing`.
 
## Batasan
 
- Data cuaca dan nama lokasi membutuhkan koneksi internet. Tanpa internet, koordinat tetap ditampilkan, tetapi cuaca tidak.
- Akurasi lokasi bergantung pada sinyal GPS. Di dalam ruangan, hasilnya bisa kurang presisi.
- Nama jalan dari reverse geocoding tidak selalu tersedia di semua perangkat atau wilayah.
- Foto hasil simpan mengikuti ukuran area pratinjau di layar, sehingga bagian tepi foto asli dapat terpotong.
- Cuaca yang ditampilkan adalah kondisi saat data diambil, bukan saat foto diambil. Gunakan Refresh Info sebelum memotret jika diperlukan.
 
## Pemecahan Masalah
 
| Masalah | Penyebab dan solusi |
|---|---|
| Teks "Izin lokasi ditolak" | Izin lokasi belum diberikan. Aktifkan melalui Pengaturan, Aplikasi, CameraStamp, Izin. |
| "Cuaca tidak tersedia" | Tidak ada koneksi internet atau layanan Open-Meteo tidak dapat dijangkau. Periksa koneksi, lalu tekan Refresh Info. |
| Alamat tidak muncul | Reverse geocoding tidak mengembalikan hasil pada perangkat tersebut. Koordinat tetap ditampilkan. |
| Foto tidak tersimpan di galeri | Periksa izin Foto dan media pada pengaturan aplikasi. Pada Expo Go, gunakan share sheet atau pasang APK. |
| APK tidak dapat dipasang | Aktifkan pemasangan dari sumber tidak dikenal, dan pastikan file berekstensi `.apk`. |
| Error `Unable to resolve module` | Package belum terpasang. Jalankan `npx expo install <nama-package>`, lalu `npx expo start -c`. |
 
