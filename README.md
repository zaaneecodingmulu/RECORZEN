# RECORZEN

Perekam layar ringan untuk Windows, ditulis dengan Rust. Encoding H.264 dikerjakan GPU.

![Tampilan RECORZEN](docs/screenshot.png)

**[Unduh versi terbaru](https://github.com/zaaneecodingmulu/RECORZEN/releases/latest/download/RECORZEN-Setup.exe)**, lalu jalankan.
Windows 10 (1903+) atau 11, tanpa hak administrator.

## Fitur

- Display Capture, Window Capture, webcam, dan audio per aplikasi
- Mixer desktop dan mikrofon sampai 500%, dengan meter level
- Jeda dan lanjutkan rekaman, hasilnya satu berkas MP4
- 720p, 1080p, 1440p pada 30/60/90/120 FPS (sesuai kemampuan perangkat)
- Cek dan pasang pembaruan dari dalam aplikasi (diverifikasi SHA-256)
- Bahasa: English, Indonesia, Français, Italiano, 日本語, 中文, 한국어
- Tampilan glassmorphism dengan transisi halus, tombol pintas F9

## Performa

| | |
|---|---|
| Installer | sekitar 2,5 MB |
| RAM saat siaga | sekitar 70 MB (terukur di satu PC Windows, versi awal) |
| RAM saat merekam | tanpa proses FFmpeg; frame rekaman tidak disalin ke RAM satu per satu |
| CPU | kompresi video dikerjakan encoder GPU bila tersedia |

Mesin rekam Windows: Windows Graphics Capture, Direct3D 11, Media Foundation H.264 (AMD, NVIDIA, Intel;
encoder software bila tidak ada), audio AAC lewat WASAPI.

## Ukuran video (perkiraan, 1080p, per 30 detik)

| Kualitas | 30 FPS | 60 FPS |
|---|---|---|
| Low | ±4 MB | ±7 MB |
| **Medium** | ±8 MB | ±13 MB |
| High | ±16 MB | ±25 MB |

## Cara pakai

1. Klik **+** di Sources, pilih sumber, lalu OK.
2. Atur volume di Audio Mixer.
3. Klik **Start Recording** (atau F9). Gunakan **Pause/Resume** bila perlu.
4. Klik **Stop Recording**. Video tersimpan di folder Videos (bisa diubah di Settings).

## Perlu diketahui

- Installer belum ditandatangani: di SmartScreen pilih **More info > Run anyway**.
- Windows 10 menampilkan bingkai kuning pada layar atau jendela yang direkam.
- Tutup rekaman dengan Stop. MP4 yang terputus paksa tidak bisa diputar.
- Linux (X11) dan macOS dibangun dari kode sumber dan memakai FFmpeg.

## Untuk developer

Langkah build, installer, rilis, dan mengatasi error ada di [BUILD.md](BUILD.md).
