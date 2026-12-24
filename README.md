# RECORZEN

Perekam layar ringan untuk Windows 10 dan 11, ditulis dengan Rust. RECORZEN merekam layar, jendela, webcam,
dan suara menjadi satu video MP4, dengan encoding H.264 yang dikerjakan kartu grafis.

![Tampilan RECORZEN](docs/screenshot.png)

**[⬇ Unduh versi terbaru](https://github.com/zaaneecodingmulu/RECORZEN/releases/latest/download/RECORZEN-Setup.exe)**

## Daftar isi

- [Kenapa RECORZEN](#kenapa-recorzen)
- [Fitur](#fitur)
- [Performa](#performa)
- [Kebutuhan sistem](#kebutuhan-sistem)
- [Cara pasang](#cara-pasang)
- [Cara pakai](#cara-pakai)
- [Pengaturan](#pengaturan)
- [Ukuran video](#ukuran-video)
- [Tanya jawab](#tanya-jawab)

## Kenapa RECORZEN

- **Sederhana.** Tiga panel saja: sumber di kiri, mixer audio di tengah, tombol rekam di kanan.
- **Ringan.** Frame rekaman diolah di GPU, tanpa proses encoder terpisah di Windows.
- **Kecil.** Installer sekitar 2,5 MB dan tidak butuh hak administrator.
- **Praktis.** Pembaruan bisa dicek dan dipasang langsung dari aplikasi.

## Fitur

### Sumber rekaman

| Sumber | Kegunaan |
|---|---|
| Display Capture | Merekam satu monitor penuh |
| Window Capture | Merekam satu jendela, termasuk saat tertutup jendela lain. Bisa hanya bagian isinya |
| Video Capture Device | Webcam atau capture card |
| Application Audio | Suara dari satu aplikasi saja (Windows 10 2004 ke atas) |

Beberapa sumber bisa digabung. Sumber video paling bawah memenuhi layar, yang di atasnya menjadi overlay
dengan ukuran dan posisi sudut yang bisa diatur. Tiap sumber bisa disembunyikan atau diubah urutannya.

### Audio

- Suara desktop dan mikrofon diatur terpisah, masing-masing sampai 500%
- Meter level dan tombol mute
- Pilih perangkat input dan output sendiri

Volume di atas 200% bisa membuat suara pecah, jadi naikkan secukupnya.

### Rekaman

- Start, Stop, **Pause**, dan **Resume**. Hasilnya tetap satu berkas
- Tombol pintas **F9** (saat jendela RECORZEN aktif)
- Pratinjau langsung sebelum dan saat merekam
- Hitung mundur sebelum merekam dan opsi minimalkan jendela saat merekam

### Tampilan dan bahasa

- Tema terang bergaya glassmorphism dengan transisi halus
- English, Indonesia, Français, Italiano, 日本語, 中文, 한국어

### Pembaruan

Klik **Check for update** di bar atas. Versi baru diambil dari GitHub Releases, diperiksa dengan SHA-256,
lalu dipasang.

## Performa

| | |
|---|---|
| Ukuran installer | sekitar 2,5 MB |
| RAM saat siaga | sekitar 70 MB (terukur di satu PC Windows, versi awal) |
| RAM saat merekam | tanpa proses FFmpeg tambahan |
| CPU | kompresi video dikerjakan encoder GPU bila tersedia |
| Format hasil | MP4 (H.264 + AAC) |

Teknologi yang dipakai di Windows:

- **Windows Graphics Capture** untuk mengambil gambar layar dan jendela
- **Direct3D 11** untuk menyusun lapisan di GPU
- **Media Foundation** untuk encoding H.264 di AMD Radeon, NVIDIA, atau Intel
  (encoder software bila tidak tersedia)
- **WASAPI** untuk merekam suara

## Kebutuhan sistem

- Windows 10 versi 1903 atau lebih baru, atau Windows 11
- Kartu grafis dengan dukungan Direct3D 11
- Windows edisi N perlu **Media Feature Pack**

## Cara pasang

1. Unduh `RECORZEN-Setup.exe` dari tombol di atas.
2. Jalankan. Kalau Windows SmartScreen muncul, klik **More info** lalu **Run anyway**
   (installer belum ditandatangani secara digital).
3. Ikuti langkahnya sampai selesai.

Untuk menghapus: **Settings > Apps > RECORZEN > Uninstall**.

## Cara pakai

1. Klik **+** di kartu Sources, pilih jenis sumber, pilih perangkat, lalu OK.
2. Atur volume di Audio Mixer.
3. Klik **Start Recording**.
4. Gunakan **Pause Recording** dan **Resume Recording** bila perlu.
5. Klik **Stop Recording**. Video tersimpan di folder Videos.

## Pengaturan

Buka **File > Settings** (terkunci selama merekam).

| Tab | Isi |
|---|---|
| General | Bahasa, selalu di atas, minimalkan saat merekam, hitung mundur, cek pembaruan |
| Audio | Perangkat suara desktop dan mikrofon |
| Video | Resolusi 720p/1080p/1440p, FPS 30/60/90/120, FPS pratinjau |
| Output | Folder penyimpanan dan kualitas Low/Medium/High |

## Ukuran video

Perkiraan per 30 detik pada 1080p. Hasil sebenarnya bergantung pada isi layar dan kartu grafis.

| Kualitas | 30 FPS | 60 FPS | Cocok untuk |
|---|---|---|---|
| Low | ±4 MB | ±7 MB | Dibagikan lewat chat |
| **Medium** | ±8 MB | ±13 MB | Tutorial dan presentasi |
| High | ±16 MB | ±25 MB | Game dan gerakan cepat |

## Tanya jawab

**Kenapa ada bingkai kuning di layar yang direkam?**
Itu penanda bawaan Windows 10 untuk perekaman layar. Di Windows 11 RECORZEN meminta bingkai itu dimatikan.

**Kenapa jendela tidak muncul di daftar?**
Jendela yang sedang diminimalkan tidak bisa dipilih. Buka dulu jendelanya.

**Video tersendat di 90/120 FPS atau 1440p?**
Turunkan FPS atau resolusi sesuai kemampuan kartu grafis.

**Bagaimana kalau PC mati saat merekam?**
MP4 harus ditutup dengan tombol Stop. Rekaman yang terputus paksa tidak bisa diputar.

**Bisa di Linux atau macOS?**
Fokus utama RECORZEN saat ini adalah Windows. Rilis yang tersedia hanya untuk Windows.
