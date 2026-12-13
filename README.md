<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/banner-dark.png">
  <img alt="Hardware-Connections: perangkat keras dan integrasi MoodIn di NVIDIA Jetson, Proposal Tugas Akhir (Pra-TA)." src=".github/readme/banner-light.png" width="100%">
</picture>

<p align="center">
  <a href="#1-komponen-prototipe">Komponen</a> ·
  <a href="#2-menyalakan-kamera-csi-imx477-di-jetson">Kamera CSI</a> ·
  <a href="#3-struktur-repo">Struktur</a> ·
  <a href="#4-status-dokumen">Status dokumen</a> ·
  <a href="#5-pekerjaan-berikutnya-m2">Berikutnya</a>
</p>

Repositori ini berisi "tubuh" MoodIn: kamera yang tersembunyi di balik cermin dua arah, komputer _edge_ NVIDIA Jetson Orin Nano Super, layar, pencahayaan, casing, dan daya. Sejak tahap Pra-TA, repositori ini juga menampung **integrasi dan _deployment_ sistem di Jetson**, yaitu skrip pemasangan, layanan, dan diagnosis yang menghubungkan perangkat keras dengan model.

Repositori ini bagian dari proyek [MoodIn](https://github.com/MoodInBME/MoodIn-master), yang saat ini dikembangkan sebagai Proposal Tugas Akhir (Pra-TA). Model ada di [Software-Architecture](https://github.com/MoodInBME/Software-Architecture), dan antarmuka di [Interface-App](https://github.com/MoodInBME/Interface-App).

<p>
  <img alt="NVIDIA Jetson Orin Nano Super" src="https://img.shields.io/badge/NVIDIA%20Jetson-Orin%20Nano%20Super-76B900?style=flat-square&logo=nvidia&logoColor=white">
  <img alt="Ubuntu 24.04" src="https://img.shields.io/badge/Ubuntu-24.04-E95420?style=flat-square&logo=ubuntu&logoColor=white">
  <img alt="Tahap Pra-TA" src="https://img.shields.io/badge/tahap-Pra--TA%20%28proposal%29-FF9898?style=flat-square">
  <img alt="Milestone M2" src="https://img.shields.io/badge/milestone-M2-48C2FF?style=flat-square">
</p>

> [!NOTE]
> **Status (7 Des 2026):** Jetson sudah dirakit dengan tiga kamera dan layar potret; aplikasi cermin berjalan dengan data simulasi, dan inferensi wajah nyata masih diuji. Panduan kerja di Jetson ada di [docs/runbook-jetson.md](docs/runbook-jetson.md). Dokumen era GEMASTIK (tag [`gemastik-xix-2026`](https://github.com/MoodInBME/Hardware-Connections/tree/gemastik-xix-2026)) ditandai di tabel status dokumen.

## 1. Komponen prototipe

Prototipe era GEMASTIK sudah memiliki seluruh rantai perangkat keras, dari kamera sampai layar. Pada tahap Pra-TA, sebagian komponen ditinjau ulang supaya kualitas sinyal wajah dan kenyamanan pengguna lebih baik.

<table>
  <tr>
    <th width="56"></th>
    <th align="left">Komponen</th>
    <th align="left">Prototipe saat ini</th>
    <th align="left">Status tahap Pra-TA</th>
  </tr>
  <tr>
    <td align="center"><img src=".github/readme/ikon/hw-jetson.png" width="34" alt=""></td>
    <td><b>Komputer edge</b></td>
    <td>NVIDIA Jetson Orin Nano Super 8 GB, L4T R39.2.2 (Ubuntu 24.04), CUDA 13.3, TensorRT 11.4</td>
    <td>Tetap</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/readme/ikon/hw-kamera.png" width="34" alt=""></td>
    <td><b>Kamera</b></td>
    <td>Logitech C920 (USB) untuk wajah; IMX219-120 (CSI, <code>csi:0</code>) untuk gestur</td>
    <td>Diputuskan bimbingan 8 Des 2026 (ADR-15); IMX477 dilepas</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/readme/ikon/hw-layar.png" width="34" alt=""></td>
    <td><b>Layar</b></td>
    <td>ViewSonic 31,5 inci, potret 1080×1920 lewat DisplayPort</td>
    <td>Dipakai; Waveshare 10,1 inci era GEMASTIK tidak dipakai lagi</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/readme/ikon/hw-cermin.png" width="34" alt=""></td>
    <td><b>Cermin dan pencahayaan</b></td>
    <td>Cermin dua arah di depan kamera dan layar</td>
    <td>Susunan dan sumber cahaya menunggu bimbingan</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/readme/ikon/hw-casing.png" width="34" alt=""></td>
    <td><b>Casing</b></td>
    <td>Cetak 3D, desain era GEMASTIK</td>
    <td>Disesuaikan setelah layar dan kamera final</td>
  </tr>
  <tr>
    <td align="center"><img src=".github/readme/ikon/hw-jaringan.png" width="34" alt=""></td>
    <td><b>Jaringan</b></td>
    <td>MQTT di jaringan lokal</td>
    <td>Tanpa TLS; <i>username/password</i> broker dan enkripsi isi pesan</td>
  </tr>
</table>

Angka daya, termal, dan FoV di dokumen era GEMASTIK perlu diukur atau dihitung ulang setelah komponen final.

## 2. Menyalakan kamera CSI (IMX219-120 di Jetson)

Keputusan bimbingan 8 Des 2026: kamera hanya C920 (wajah, USB) dan IMX219-120 (gestur, CSI). IMX477 tidak dipakai lagi; pada uji 7 Des IMX477 gagal probe dan IMX219 terbaca sebagai `sensor-id=0` (`csi:0`). Kamera CSI di Jetson Orin Nano Super memakai kabel dengan adapter **15-pin ke 22-pin**. Pada uji 3 Desember 2026 (sebelum IMX477 dilepas), `sensor-id=0` adalah IMX477 dan `sensor-id=1` adalah IMX219; C920 terbaca sebagai `/dev/video0`. Pratinjau ketiganya: `scripts/pratinjau_kamera.sh` di Software-Architecture. Error **`-121`** biasanya menandakan masalah kabel: terbalik, tidak terkunci, atau terlalu panjang.

Urutan diagnosis:

1. `ls /dev/video*`
2. `dmesg | grep -i imx477`
3. `v4l2-ctl --list-devices`, lalu `v4l2-ctl --list-formats-ext`
4. Ambil satu _frame_ dengan `nvarguscamerasrc` (GStreamer) atau libargus. Jangan lanjut ke pemrosesan wajah sebelum tahap ini lulus.

_Frame_ dan rekaman uji kamera yang memuat wajah tidak di-commit. Simpan di luar folder repo, atau di folder berawalan `_rekaman` (misalnya `_rekaman/`) yang diabaikan `.gitignore`.

## 3. Struktur repo

```text
Hardware-Connections/
├── bom/                  daftar komponen dan harga (era GEMASTIK)
├── camera-module/        lensa, FoV, konfigurasi IMX477, uji atenuasi cermin
├── display/              pemasangan layar Waveshare (arsip era GEMASTIK)
├── docs/                 runbook Jetson dan panduan ukur komponen
├── enclosure/            CAD (STP), STL, berkas cetak, pengaturan cetak
├── network/              jaringan dan MQTT
├── power/                anggaran dan log pengukuran daya
├── schematics/           distribusi daya
├── assembly-guide.md     urutan perakitan
└── troubleshooting.md    diagnosis masalah umum
```

Folder `jetson/` untuk skrip integrasi dan _deployment_ ditambahkan setelah skrip diagnosis dipindah dari Software-Architecture.

## 4. Status dokumen

| Dokumen                                                          | Status                                                                        |
| ---------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| `camera-module/fov-calculation.md`, `lens-m12-selection.md`      | Berlaku untuk lensa M12 55°; hitung ulang bila lensa atau jarak kerja berubah |
| `camera-module/imx477-jetson-config.md`, `troubleshooting.md`    | Berlaku sebagian; dirapikan di M2                                             |
| `camera-module/mirror-attenuation-tests.md`                      | Log uji era GEMASTIK; diulang setelah susunan cermin final                    |
| `display/waveshare-10.1-setup.md`                                | **Arsip.** Layar sudah diganti; rotasi potret ada di runbook Jetson bagian 5 |
| `docs/runbook-jetson.md`                                         | Berlaku; langkah uji dan penanganan masalah Jetson, diperbarui 7 Des 2026     |
| `docs/panduan-ukur-komponen.md`                                  | Berlaku; kolom ukuran diisi dari jangka sorong                               |
| `bom/full-bom.csv`, `power/`, `schematics/`, `assembly-guide.md` | Era GEMASTIK, diberi catatan di awal berkas; diperbarui setelah komponen final (M2) |
| `enclosure/`                                                     | Desain era GEMASTIK; direvisi mengikuti layar dan kamera baru                 |
| `network/mqtt-tls-config.md`                                     | **Arsip.** Tahap Pra-TA tidak memakai TLS                                     |
| `network/mqtt-topic-schema.md`                                   | **Arsip.** Mengacu kontrak v1.0.0; kontrak yang berlaku 2.1.0 di MoodIn-master |
| `network/wifi-provisioning.md`                                   | Ditinjau di M2                                                                |

## 5. Pekerjaan berikutnya (M2)

- [x] Layar pengganti (31,5 inci potret) dan tiga kamera terbaca di Jetson.
- [x] Keputusan bimbingan kamera (8 Des): C920 untuk wajah, IMX219-120 untuk gestur, IMX477 dilepas.
- [ ] Keputusan susunan cermin dan pencahayaan.
- [ ] Uji UI mode nyata dengan gestur, cuaca, dan suara (runbook bagian 15).
- [ ] Uji inferensi wajah nyata dan gestur di Jetson (runbook bagian 14).
- [ ] Dudukan akrilik untuk Jetson, C920, dan IMX219 (Fusion).
- [ ] Skrip diagnosis Jetson dipindah dari Software-Architecture ke folder `jetson/` di repo ini.
- [ ] BOM, daya, dan termal diperbarui setelah komponen final.

## Lisensi

Belum ditetapkan; menunggu keputusan bersama calon dosen pembimbing. Tanpa berkas `LICENSE`, isi repo ini tidak dilisensikan untuk dipakai ulang.

---

<div align="center">
<sub>
Departemen Teknik Biomedik · Fakultas Teknologi Elektro dan Informatika Cerdas (FTEIC)<br>
Institut Teknologi Sepuluh Nopember · Surabaya, Indonesia
</sub>
<br><br>
<sub>Ikon antarmuka: <a href="https://tabler.io/icons">Tabler Icons</a> (MIT), lihat <a href=".github/readme/KREDIT.md">kredit aset</a>.</sub>
</div>
