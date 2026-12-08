# Keputusan Teknis dan Konflik PRD

Status: parameter dan keputusan di bawah **disetujui tim 2026-11-22**, kecuali ditandai lain. Nilai trigger tetap dikalibrasi saat uji lapangan (PB14). Implementasi memakai nilai di sini agar konsisten, dan semua parameter harus mudah diubah. Setelah disetujui, perbarui PRD dan catat di Change Log.

## Parameter trigger

Letakkan seluruhnya di satu file konstanta.

| Parameter | Nilai | Alasan |
|---|---|---|
| Radius masuk | 15 m | Awalnya 25 m (default F02); diubah ke 15 m pada 2026-12-01 karena beberapa POI berdekatan dan titik POI sudah dipindah ke trotoar (CL-07). Akurasi GPS luar ruang di koridor umumnya 5-20 m, jadi dikalibrasi saat uji lapangan |
| Radius re-arm | >40 m | Acceptance F02; lebih besar dari radius masuk sehingga tidak bolak-balik terpicu |
| Konfirmasi masuk | 2 pembacaan valid berturut-turut di dalam radius | Mengurangi pemicu palsu akibat GPS meleset |
| Interval GPS saat trigger aktif | 3 detik | Waktu terburuk konfirmasi sekitar 6 detik, menyisakan ruang untuk syarat ≤10 detik |
| Akurasi maksimum | 30 m | Pembacaan lebih buruk dianggap tidak valid (usulan awal, sesuaikan saat uji lapangan) |
| Umur data maksimum | 15 detik | Pembacaan lebih lama dianggap tidak valid (usulan awal) |
| Ambang menyimpang navigasi (F06) | >30 m | Acceptance F06 no. 4. Rute dihitung ulang setelah 2 bacaan berturut-turut di luar rute, dan hanya kalau pengguna sudah berpindah >30 m dari titik hitung ulang terakhir (mencegah permintaan berulang saat pengguna jauh dari jalan). Ditambahkan 2026-11-21, PB09 |
| Jarak "mendekati" POI (PB10) | ≤100 m (dan di luar radius masuk 15 m) | State prototype PRD "mendekati POI": peta menampilkan pita "Mendekati …" sebelum POI terpicu. Hanya tampilan, tidak memicu kartu atau notifikasi. Disetujui tim 2026-11-22; kalibrasi saat uji lapangan |
| Gaya peta (PB10) | JSON lokal lewat `MapStyleOptions` (`res/raw/map_style*.json`) | Tanpa Map ID dan tanpa biaya tambahan. Kalau gaya tidak diterapkan, pindah ke cloud-based styling dengan Map ID. Ditambahkan 2026-11-21, disetujui tim 2026-11-22 |

## Logika pemicu

```
untuk setiap pembacaan lokasi:
  jika tidak valid atau kedaluwarsa: abaikan, tunggu pembaruan
  hitung jarak ke semua POI
  POI yang sudah terpicu dan kini berjarak >40 m: aktifkan kembali
  ambil POI terdekat dalam radius masuk (15 m) yang belum terpicu
  jika sudah terkonfirmasi 2 pembacaan berturut-turut:
    tandai terpicu dan catat riwayat
    aplikasi aktif: tampilkan kartu POI
    aplikasi di latar + izin notifikasi ada: kirim notifikasi dan catat di "POI yang dilewati"
    aplikasi di latar + tanpa izin notifikasi: simpan, tampilkan saat aplikasi dibuka
```

Hanya POI terdekat yang dipicu; saat navigasi aktif, POI tujuan diprioritaskan (Bab 4.2). Disetujui tim 2026-11-22.

## Konflik PRD yang diselesaikan

| Topik | Konflik | Usulan |
|---|---|---|
| Radius | F02: 25 m. Bab 4.1, 4.2, deck: 50 m | 15 m (CL-07), final setelah uji lapangan |
| Trigger ulang | F02: aktif lagi setelah keluar >40 m. Bab 4.2: 1× per sesi | Ikuti F02 karena F01-F08 adalah baseline penilaian |
| Waktu pemicu | F02: ≤10 detik. Bab 4.2: minimal 10 detik di radius | Ganti dwell 10 detik dengan konfirmasi 2 pembacaan |
| Autoplay | F04: autoplay opsional. Bab 4.2: konten dibuka atas pilihan pengguna | Autoplay default mati, pengguna yang mengaktifkan |

## Contoh template yang tidak boleh dianggap fakta

Jangan menjadikan ini sebagai progres atau requirement:
- Change Log v1.1: radius 5 m ke 10 m karena GPS indoor (NG03 menyatakan outdoor saja)
- Final Compliance: F01 dan F02 sudah Pass, TC-01 sampai TC-03
- Major Progress Review: PB04 dan PB05 Completed
- UI02 dan UI03 yang masih menyebut "koleksi"
- Nama "Guide to Jalan Asia Afrika" pada flowchart; nama produk adalah HistoryGo

## Keputusan teknis

### Tidak memakai Geofencing API bawaan Android
Panduan Android menyarankan radius minimal 100-150 m, dan alert-nya biasanya tertunda sampai sekitar 2 menit. Keduanya tidak cocok dengan radius 25 m dan syarat ≤10 detik.

Gunakan **Fused Location Provider di foreground service, lalu hitung jarak sendiri**.

### Foreground service lokasi
- Deklarasikan `foregroundServiceType="location"`, `FOREGROUND_SERVICE`, dan `FOREGROUND_SERVICE_LOCATION`
- Mulai service saat aplikasi terlihat di layar, dan setelah izin lokasi diberikan
- Dengan cara ini `ACCESS_BACKGROUND_LOCATION` tidak diperlukan; jangan ditambahkan tanpa alasan
- Minta `POST_NOTIFICATIONS` saat runtime untuk Android 13 ke atas
- Tangani izin notifikasi yang ditolak sesuai logika di atas

### Kotlin, bukan Expo
Status: dipilih dalam diskusi. Sesuai PRD, target hanya Android, dan bagian paling berisiko bersifat native.

### iOS: belum masuk scope, tetapi arsitektur disiapkan
Status: Opsi A, disetujui tim 2026-11-22. Target tetap Android saja sesuai baseline, jadi tidak perlu Change Log. iOS butuh Mac dan Xcode, dan mekanisme lokasi latar di iOS berbeda total, sehingga terlalu berisiko untuk tenggat W15.

Agar iOS bisa ditambahkan nanti (misalnya lewat Kotlin Multiplatform), kode di `trigger/` dan model di `data/` ditulis sebagai Kotlin murni: tanpa import `android.*`, tanpa `Context`, dan tanpa class `Location` milik Android. Kode khusus Android ditempatkan di `location/`, `audio/`, dan `ui/`.

### Jetpack Compose untuk UI
PRD tidak menentukan. Compose diusulkan agar perubahan state (di luar radius, mendekat, terpicu, akses konten) sederhana dibuat.

### Izin diminta lewat onboarding (CL-04)
Status: diimplementasikan di PB10. Izin lokasi presisi dan notifikasi (Android 13+) diminta bersamaan di layar onboarding setelah dijelaskan, satu kali. `LocationScreen` tidak lagi meminta izin otomatis; kalau ditolak, sheet di peta menawarkan "Izinkan lokasi" atau "Jelajah tanpa lokasi". Izin notifikasi tidak diminta dua kali (`SettingsStore.notificationAsked`).

### Deteksi bisa dimatikan dari Pengaturan (CL-05)
Status: diimplementasikan di PB10. `SettingsStore.detection` (default nyala). Saat mati, `TriggerService.start()` tidak menjalankan service dan toggle memanggil `TriggerService.stop()`; chip peta menampilkan "Deteksi mati". Tetap tanpa `ACCESS_BACKGROUND_LOCATION`.

### Desain UI: "Jurnal Penjelajah Deco" (PB10)
Status: diimplementasikan di PB10. Token, tipografi, komponen, dan katalog state ada di `DESIGN.md`. Material 3 sebagai kerangka, Dynamic Color tidak dipakai, font dibundel (OFL). Navigasi utama 4 tab (Jelajah, Rute, Jejak Sejarah, Riwayat); Pengaturan dibuka dari bar atas peta.

### Akun pengguna: lokal di HP (CL-03)
Status: diimplementasikan, disetujui tim 2026-11-22. Akun dan progres disimpan di perangkat (SharedPreferences/berkas per akun), password di-hash PBKDF2 + salt. Logika validasi akun ditulis Kotlin murni dengan unit test. Firebase dipertimbangkan ulang hanya kalau sinkronisasi antar-HP benar-benar dibutuhkan.

## Pertanyaan terbuka

- Siapa yang merekam audio narasi asli untuk 10 POI, dan siapa yang memeriksa konten sebelum ditandai `validated=true` (N01)?
- Apakah HP uji tim menjalankan Android 13/14 ke atas?
