# Changelog — Hardware-Connections

Perubahan penting pada repo ini dicatat di sini. Perubahan yang berdampak ke repo lain ditandai **[lintas repo]**.

Format mengikuti [Keep a Changelog](https://keepachangelog.com/id/1.1.0/).

## [Unreleased] — tahap Pra-TA

### Diubah

- Sesi 20: runbook Jetson bagian 16: posisi pemasangan IMX219-120, kalibrasi area aktif gestur, cek format YUYV C920, pemasangan suara Google bersama mediapipe, bench engine TensorRT.
- Sesi 19: `docs/runbook-jetson.md` bagian 15 (stash J1 sampai J8 lalu pull, mediapipe 0.10.18, YuNet 2026may dengan cek SHA-256, `scripts/jalan_jetson.sh`, alur standby sampai pengaturan, mode dokumentasi). Bagian 4, 8, dan 14 memakai YuNet 2026may dan fase ukur 120 detik; gestur `csi:0`. README: kamera C920 dan IMX219-120, IMX477 dilepas (ADR-15). **[lintas repo]** Software-Architecture sesi 19.
- `.gitattributes`: `* text=auto eol=lf`, skrip Windows `eol=crlf`, berkas CAD dan gambar biner. Istilah teknis di runbook dan dokumen kamera C920 ditulis dalam bahasa aslinya (window, error, mean).
- `docs/runbook-jetson.md`: keadaan Jetson dari `cek_jetson` 3 Desember (L4T R39.2.2, CUDA 13.3, TensorRT 11.4, layar DP-1 potret), mediapipe tanpa dependensi, TensorRT 11 tanpa `--fp16` (engine FP16 dari ONNX FP16), enam baris penanganan masalah baru, bagian 14 langkah perbaikan dan uji (venv, `Killed`, benchmark, FP16, gestur, sesi nyata). `README.md` status 7 Desember, kamera dan layar terbaru; `display/waveshare-10.1-setup.md` ditandai arsip; `troubleshooting.md` merujuk runbook. `assembly-guide.md`, `power/power-budget-calc.md`, `schematics/power-distribution.md` diberi catatan era GEMASTIK; `docs/panduan-ukur-komponen.md` memakai IMX219-77; status kontrak di README 2.1.0. **[lintas repo]** Software-Architecture perkakas Jetson dan perbaikan layanan.
- Catatan arsip `network/mqtt-topic-schema.md` dan tabel dokumen di `README.md` merujuk kontrak 2.0.0. **[lintas repo]** Kontrak 2.0.0 ada di MoodIn-master.
- `README.md` ditulis ulang: peran repo pada fase TA (termasuk integrasi dan _deployment_ di Jetson), status tiap komponen, dan status tiap dokumen. Rujukan ke `schematics/wiring-diagram.svg` yang tidak pernah ada dihapus.
- `network/mqtt-tls-config.md` dan `network/mqtt-topic-schema.md` ditandai arsip.
  - **[lintas repo]** Tahap Pra-TA memakai MQTT di jaringan lokal tanpa TLS (ADR-10 di MoodIn-master).
- `README.md` ditata ulang (Fase B2): banner terang/gelap, tabel komponen dengan ikon, dan narasi yang lebih deskriptif. Istilah diselaraskan dengan tahap Proposal Tugas Akhir (Pra-TA).
- Catatan arsip di `network/mqtt-tls-config.md` dan `network/mqtt-topic-schema.md` memakai istilah "tahap Pra-TA" dan "kontrak pesan v2".
- `README.md` (Fase C1): _frame_ dan rekaman uji kamera yang memuat wajah tidak di-commit.
- `.gitignore` (Fase C1): pola folder data partisipan dan rekaman uji. **[lintas repo]** Pola yang sama ditambahkan di semua repo aktif (ADR-14 di MoodIn-master).

### Ditambahkan

- `docs/runbook-jetson.md`: keadaan Jetson dari log 3 Desember 2026 (tiga kamera, layar potret, kode lama), pengambilan kode ke `~/MoodIn` tanpa menyentuh folder lama, venv `--system-site-packages` tanpa `opencv-python` dan torch, berkas model, pratinjau kamera, layanan mode simulasi dan nyata, Flutter, benchmark, `trtexec`, dan tabel penanganan masalah. `docs/panduan-ukur-komponen.md`: tabel ukur kosong untuk Jetson, adaptor, C920, IMX219, dan kabel. **[lintas repo]** Software-Architecture `scripts/bench_jetson.py`, `scripts/cek_jetson.sh`, `scripts/pratinjau_kamera.sh`, `requirements/jetson-layanan.txt`.
- `camera-module/kamera-uvc-c920.md` (usulan): setelan kamera UVC Logitech C920, cara mengunci kontrol kamera, dan uji banding CSI dan UVC yang hanya menyimpan angka. **[lintas repo]** Skrip dan pilihan `camera_backend` ada di Software-Architecture; ADR-15 di MoodIn-master.
- `CHANGELOG.md` dan `.gitignore`.
- `.github/readme/`: gambar README (banner, ikon) beserta `KREDIT.md`. **[lintas repo]** Bagian dari Fase B2 di semua repo.

## [gemastik-xix-2026] — 2026-10-27

Arsip akhir era GEMASTIK XIX 2026 (tim VisionaryX). Tag menunjuk commit `b02fb41` (3 Agustus 2026).

Isi utama: BOM, perhitungan FoV dan termal, konfigurasi IMX477, pemasangan layar Waveshare, CAD dan STL casing, serta dokumen jaringan MQTT dengan TLS.

[Unreleased]: https://github.com/MoodInBME/Hardware-Connections/compare/gemastik-xix-2026...HEAD
[gemastik-xix-2026]: https://github.com/MoodInBME/Hardware-Connections/tree/gemastik-xix-2026
