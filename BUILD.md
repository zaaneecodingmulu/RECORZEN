# Build dan rilis RECORZEN

Aplikasi perekam layar (Rust + egui/eframe 0.38.1) Di Windows rekaman memakai mesin GPU native (Windows Graphics Capture, Direct3D 11,
Media Foundation H.264 + AAC, audio WASAPI) tanpa FFmpeg. Linux dan macOS masih memakai FFmpeg.

## Struktur proyek

```
recorzen/
├── Cargo.toml
├── Cargo.lock
├── README.md          penjelasan untuk GitHub
├── BUILD.md
├── docs/              landing page
├── installer/         script NSIS dan ikon
├── update.json        nama repo GitHub untuk pembaruan
├── github-token.json  token GitHub (rahasia, jangan di-commit)
└── src/
    ├── main.rs        titik masuk dan jendela
    ├── app.rs         state aplikasi dan alur rekam/keluar
    ├── engine/
    │   ├── mod.rs     kendali rekam, jeda, lanjut
    │   ├── layout.rs  tata letak lapisan dan bitrate
    │   ├── native/    Windows: capture, gpu, camera, writer (MP4)
    │   └── process.rs Linux/macOS: menjalankan FFmpeg
    ├── ffmpeg.rs      argumen FFmpeg (Linux/macOS)
    ├── update.rs      cek, unduh, dan terbitkan pembaruan
    ├── audio.rs       perekaman audio dan mixer (volume 0-500%)
    ├── devices.rs     daftar monitor, jendela, kamera, perangkat audio
    ├── settings.rs    pengaturan yang disimpan
    ├── i18n.rs        7 bahasa
    ├── theme.rs       warna dan font
    └── ui/
        ├── mod.rs      menu, status bar, preview, kartu bawah
        ├── sources.rs
        ├── mixer.rs
        ├── controls.rs
        ├── dialogs.rs  Settings, Properties, konfirmasi keluar
        ├── icons.rs
        └── anim.rs     animasi transisi
```

## Pasang di Windows 10/11 (paling mudah)

Jalankan `RECORZEN-Setup.exe`. Tidak perlu hak administrator. Perlu Windows 10 1903 atau lebih baru.
Installer belum ditandatangani, jadi Windows SmartScreen bisa muncul:
klik **More info > Run anyway**. Hapus lewat Settings > Apps.

## Build sendiri di Windows (toolchain GNU, tanpa MSVC)

`C:\msys64\ucrt64\bin` harus ada di PATH.

```
rustup default stable-x86_64-pc-windows-gnu
cargo build --release
target\release\recorzen.exe
```

Pakai `target\release`, bukan `target\debug`: versi debug jauh lebih besar dan boros.

### Membuat installer

Di terminal MSYS2 UCRT64 pasang NSIS sekali saja (`pacman -S mingw-w64-ucrt-x86_64-nsis`), lalu:

```
cargo build --release
makensis installer\recorzen.nsi
```

Hasil: `RECORZEN-Setup.exe` di folder proyek.

## Pembaruan otomatis (GitHub Releases)

1. Buat repo GitHub (minimal satu commit), lalu isi `"repo": "nama-anda/nama-repo"` di `update.json`
   **sebelum** build.
2. Isi `github-token.json`: `{ "token": "..." }`. Pakai fine-grained token untuk repo itu saja
   dengan izin **Contents: Read and write** untuk menerbitkan.
3. Naikkan versi di `Cargo.toml` dan `installer/recorzen.nsi`, lalu:

```
cargo build --release
makensis installer\recorzen.nsi
cargo run --release -- publish
```

Token dibaca saat aplikasi berjalan dan tidak ditanam ke .exe atau installer. `github-token.json`
dicari di folder .exe, `%APPDATA%\recorzen\`, lalu folder kerja. Repo publik tidak perlu token
untuk cek pembaruan. Untuk repo privat, tiap PC perlu berkas sendiri (izin **Contents: Read** saja).
Jangan bagikan token yang punya izin tulis.

### Merilis versi baru

1. Naikkan `version` di `Cargo.toml` (mis. 1.0.0 -> 1.0.1).
2. `powershell -ExecutionPolicy Bypass -File .\\rilis.ps1`

Script ini build, membuat installer, dan mengunggahnya ke GitHub Releases (kode sumber tidak ikut diunggah).

## Linux (sesi X11)

Ubuntu/Debian:

```
sudo apt install build-essential ffmpeg pulseaudio-utils wmctrl x11-xserver-utils libxkbcommon-x11-0 libgl1
cargo build --release
./target/release/recorzen
```

Untuk tulisan Jepang/China/Korea: `sudo apt install fonts-noto-cjk`.

## macOS

```
xcode-select --install
brew install ffmpeg
cargo build --release
./target/release/recorzen
```

- Beri izin **Screen Recording**, **Microphone**, **Camera**, dan **Accessibility**
  (untuk daftar jendela) kepada Terminal di System Settings > Privacy & Security.
- Audio desktop butuh driver loopback seperti BlackHole, dan output suara Mac diarahkan ke sana.

## Dukungan tiap sistem

| Fitur | Windows | Linux (X11) | macOS |
|---|---|---|---|
| Display Capture | ya | ya | ya |
| Window Capture | ya | ya | potongan layar utama |
| Video Capture Device | ya | ya | ya |
| Application Audio | Windows 10 2004+ / 11 | ya (PulseAudio/PipeWire) | **belum didukung** |
| Desktop Audio | ya | ya | perlu BlackHole |

Wayland tidak didukung untuk tangkapan layar/jendela; login dengan sesi X11 (Xorg).

## Cara pakai

1. Klik **+** di kartu Sources, pilih jenis sumber, pilih perangkat, OK.
2. Urutan daftar = urutan lapisan. Sumber video paling **bawah** memenuhi layar,
   yang di atasnya menjadi overlay (atur posisi dan ukuran lewat tombol gerigi).
3. **Start Recording** (atau F9 saat jendela RECORZEN aktif). Saat merekam muncul
   tombol **Pause/Resume Recording**.
4. Pengaturan ada di **File > Settings** (terkunci selama merekam). Di Windows formatnya MP4.
   Tutup rekaman dengan Stop: kalau aplikasi mati paksa atau PC mati, MP4 yang belum ditutup
   tidak bisa diputar. Di Linux/macOS bawaannya MKV.

Audio Desktop sudah berisi suara semua aplikasi. Kalau hanya ingin suara satu aplikasi,
pilih **Disabled** untuk Desktop Audio di Settings > Audio.

## Mengatasi error

| Pesan / gejala | Penyebab dan solusi |
|---|---|
| `error: linker 'x86_64-w64-mingw32-gcc' not found` | Tambahkan `C:\msys64\ucrt64\bin` ke PATH, lalu buka ulang VS Code. |
| `error calling dlltool` / `dlltool.exe: program not found` | Sama seperti di atas; pastikan paket toolchain MSYS2 terpasang. |
| `requires rustc 1.xx or newer` | `rustup update` |
| `Access is denied (os error 5)` atau `os error 32` saat build | Tutup RECORZEN yang masih terbuka; bila perlu kecualikan folder `target` dari antivirus. |
| `FFmpeg not found` (Linux/macOS) | Pasang FFmpeg, atau isi `RECORZEN_FFMPEG` dengan path lengkapnya. |
| File terlalu besar / kurang tajam | Kualitas 1080p30: Low 1, Medium 2, High 4 Mbps (VBR). Cek `%APPDATA%\\recorzen\\encoder.log`. |
| `H.264 encoder: ...` | Perbarui driver AMD/NVIDIA/Intel. |
| Aplikasi tidak bisa dibuka, `mfplat.dll` hilang | Windows edisi N: pasang **Media Feature Pack**. |
| Bingkai kuning di layar/jendela yang direkam | Aturan Windows 10 untuk Graphics Capture; hanya Windows 11 yang bisa mematikannya. |
| `Window not found or minimized` | Buka jendelanya, lalu pilih ulang di Properties (judul tab browser bisa berubah). |
| `Audio (appN): ... is not running / not playing` | Jalankan aplikasinya (di Linux harus sedang memutar suara), lalu tekan Start Recording lagi. |
| Video tersendat pada 90/120 FPS atau 1440p | GPU/encoder tidak kuat. Turunkan FPS atau resolusi. Cek Task Manager > Performance > GPU > Video Encode. |
| Webcam gagal / device busy | Tutup aplikasi lain yang memakai kamera dan cek izin kamera Windows. |
| Aplikasi langsung tertutup, error OpenGL | Perbarui driver grafis (sering terjadi di VM atau Remote Desktop). |

Pengaturan tersimpan di `%APPDATA%\recorzen\settings.json` (Windows),
`~/.config/recorzen/` (Linux), atau `~/Library/Application Support/recorzen/` (macOS).
Hapus berkas itu untuk mengembalikan ke bawaan.
