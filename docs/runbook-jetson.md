# Runbook Jetson: migrasi kode, uji pendahuluan, benchmark, dan penanganan masalah

Status: diperbarui 7 Desember 2026 (sesi Cowork 17) dari log Jetson 3 Desember (`cek_jetson`, uji layanan, trtexec, Flutter). Bagian 1 sampai 8 adalah urutan uji, bagian 9 sampai 12 antarmuka, benchmark, dan TensorRT, bagian 13 penanganan masalah, bagian 14 langkah perbaikan dan uji sesi 17. Tanda **[verifikasi]** berarti belum dicek di perangkat ini.

## Keadaan Jetson yang tercatat (3 Desember 2026)

| Butir                                   | Nilai dari log                                                                                                                             | Catatan                                                                                                                |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| Sistem | L4T R39.2.2, Ubuntu 24.04.5, kernel 6.8.12-tegra, CUDA 13.3, TensorRT 11.4 (`/usr/bin/trtexec` v110401), Python 3.12.3, mode daya `MAXN_SUPER` (ID 2; ada juga `15W` dan `25W`) | Paket `nvidia-jetpack` tidak terpasang; versi dari `cek_jetson` 3 Des 18.31 |
| IMX477 (Raspberry Pi HQ, lensa M12 55°) | `nvarguscamerasrc sensor-id=0`, `/dev/video2`, mode 3840x2160@30 dan 1920x1080@60                                                          | Peran di cermin belum ditetapkan (KK-KAMERA)                                                                           |
| IMX219-77                               | `sensor-id=1`, `/dev/video3`, mode 3280x2464@21, 3280x1848@28, 1920x1080@30, 1640x1232@30, 1280x720@60                                     | Kamera gestur (ISU-139)                                                                                                |
| Logitech C920                           | USB, `/dev/video0` dan `/dev/video1`                                                                                                       | Kamera wajah (ISU-139); 1280x720 hanya 30 fps dalam MJPG, YUYV 1280x720 maksimal 10 fps                                |
| Layar | DP-1 1080 x 1920 potret (`xrandr` rotasi `right`), sesi X11 | Aplikasi Flutter `moodin_cermin` arm64 release berjalan potret dengan data simulasi |
| Kode                                    | `~/MoodIn_Software` (versi lama, `inference.py` era GEMASTIK) dan `~/MoodIn_Interface` (cabang `web/kiosk-ui`, repo yang sudah diarsipkan) | Belum ada `layanan/` dan `scripts/bench_jetson.py`                                                                     |
| venv lama                               | `~/MoodIn_Software/.venv` berisi torch yang tidak membawa kernel sm_87 (Orin)                                                              | Peringatan PyTorch "compute capability (CC) 8.7"; layanan baru tidak memerlukan torch                                  |

Nomor `/dev/videoN` dan urutan `sensor-id` bisa berubah bila kabel atau port dipindah. Skrip di bawah mencari C920 dari namanya; untuk CSI, cek ulang dengan `v4l2-ctl --list-devices`.

## 0. Aturan selama uji

- Jetson hanya mengambil dan menjalankan kode. Tidak ada `git commit` atau `git push` dari Jetson; perubahan kode dibuat di laptop.
- Tidak ada frame atau video wajah yang disimpan (ADR-14). Pratinjau dan layanan hanya menampilkan atau menghitung di memori.
- Perintah GStreamer yang panjang dijalankan lewat skrip, bukan ditempel baris demi baris. Log 3 Desember menunjukkan perintah `compositor` yang ditempel menjadi teracak dan gagal `not-negotiated`.
- Jangan menjalankan pemasang CUDA `.run` (misalnya `cuda_13.3.1_..._linux_sbsa.run` di home). CUDA, cuDNN, dan TensorRT di Jetson berasal dari JetPack [1].
- Jangan `sudo pip install`. Semua paket pip masuk ke venv, sehingga venv yang rusak cukup dihapus dan dibuat ulang (bagian 13).
- Kunci API dan kata sandi broker hanya lewat variabel lingkungan, tidak ditulis ke berkas repo.

## 1. Ambil kode baru tanpa menyentuh folder lama

Jalankan sesudah commit sesi 16 di-push dari laptop, agar Jetson mendapat versi yang sama.

```bash
mkdir -p ~/MoodIn ~/moodin_runs/jetson ~/moodin_runs/onnx ~/models
cd ~/MoodIn
git clone https://github.com/MoodInBME/Software-Architecture.git
git clone https://github.com/MoodInBME/Interface-App.git
git clone https://github.com/MoodInBME/Hardware-Connections.git
git -C Software-Architecture log --oneline -3
```

Folder `~/MoodIn_Software` dan `~/MoodIn_Interface` dibiarkan apa adanya sebagai cadangan; jangan `git pull` di sana. Bila repo privat, masuk dulu dengan `gh auth login`; jangan menyimpan token di `~/.git-credentials`.

Untuk pembaruan berikutnya cukup `git -C ~/MoodIn/<repo> pull --ff-only`. Bila perintah itu menolak karena ada perubahan lokal, lihat `git -C ~/MoodIn/<repo> status`; perubahan lokal di Jetson tidak seharusnya ada.

## 2. Laporan keadaan

```bash
cd ~/MoodIn/Software-Architecture
bash scripts/cek_jetson.sh python3
```

Skrip hanya membaca sistem dan menulis `~/moodin_runs/jetson/cek_jetson_<waktu>.txt`: versi L4T, CUDA, TensorRT, mode daya, suhu, memori, kamera, layar, broker, paket Python, dan folder repo. Baris `MASALAH:` dicocokkan dengan tabel di bagian 13. Salin berkas laporan ke laptop (`D:\moodin_runs\jetson\`) untuk dicatat di log lintas repo.

## 3. venv baru untuk layanan

```bash
sudo apt install -y python3-venv python3-opencv python3-numpy python3-scipy v4l-utils mosquitto mosquitto-clients
python3 -m venv ~/venv-moodin --system-site-packages
source ~/venv-moodin/bin/activate
python -m pip install --upgrade pip
python -m pip install -r ~/MoodIn/Software-Architecture/requirements/jetson-layanan.txt
bash ~/MoodIn/Software-Architecture/scripts/cek_jetson.sh python
```

`--system-site-packages` diperlukan agar OpenCV dari apt (yang punya GStreamer untuk kamera CSI) terpakai. Karena itu `opencv-python` tidak boleh dipasang lewat pip di venv ini, dan NumPy tetap 1.x. File `requirements-jetson.txt` dan `JETSON_SETUP.md` di repo Software-Architecture adalah panduan `inference.py` era GEMASTIK; keduanya memasang `opencv-python` dan torch, jadi jangan dipakai untuk layanan baru.

dlib, pilih yang pertama berhasil:

```bash
apt-cache policy python3-dlib          # bila ada kandidat versi:
sudo apt install -y python3-dlib
# bila tidak ada di apt: kompilasi (sekitar 20 sampai 40 menit), batasi job agar RAM 8 GB cukup
sudo apt install -y cmake build-essential libopenblas-dev liblapack-dev
MAKEFLAGS="-j2" python -m pip install dlib
python -c "import dlib; print(dlib.__version__)"
```

mediapipe hanya untuk `layanan.gestur` dengan kamera, dan wajib dipasang tanpa dependensi:

```bash
python -m pip install --no-deps -r ~/MoodIn/Software-Architecture/requirements/jetson-nodeps.txt
python -c "import mediapipe as mp; mp.solutions.hands.Hands(); print('mediapipe', mp.__version__)"
```

Uji 3 Desember: `pip install mediapipe==0.10.14` tanpa `--no-deps` menarik opencv-contrib-python 5.1, NumPy 2.5, SciPy 1.18, jax, dan jaxlib ke venv. Sesudah itu kamera CSI tidak bisa dibuka (`Kamera csi:1 tidak bisa dibuka`) dan `bench_jetson.py` gagal di `cv2.resize`. Perbaikannya ada di bagian 14a.

## 4. Berkas model

Salin dari laptop lewat flashdisk atau `scp` (berkas ini tidak pernah masuk repo dan tidak diunggah ke awan):

| Dari laptop                                                                                | Ke Jetson             |
| ------------------------------------------------------------------------------------------ | --------------------- |
| `D:\models\face_detection_yunet_2026may.onnx` (sejak sesi 19, lihat bagian 15)            | `~/models/`           |
| `D:\models\shape_predictor_68_face_landmarks.dat`                                          | `~/models/`           |
| `D:\moodin_runs\v6_kuantisasi\stgcn_b3_T90_lipatan0_fp32.onnx`, `_fp16.onnx`, `_int8.onnx` | `~/moodin_runs/onnx/` |
| `D:\moodin_runs\v6_kuantisasi\stcrppg_acak_fp32.onnx`, `stcrppg_acak_fp16.onnx`            | `~/moodin_runs/onnx/` |

Cek SHA-256 model terhadap `Software-Architecture/docs/sumber-model.md` (bagian 15 untuk YuNet):

```bash
python ~/MoodIn/Software-Architecture/scripts/cek_model.py ~/models/face_detection_yunet_2026may.onnx ~/models/shape_predictor_68_face_landmarks.dat
```

Sampai sesi 18, bagian ini memakai `cv2.FaceDetectorYN` dengan berkas 2023mar. OpenCV apt 4.6 tidak bisa memuatnya, dan berkas 2022mar yang lalu dipasang di Jetson (dari Hugging Face, SHA-256 tidak dicek) melaporkan wajah pada gambar hitam. Sejak sesi 19 YuNet berjalan lewat ONNX Runtime dengan berkas 2026may, tidak bergantung versi OpenCV.

## 5. Layar potret

```bash
xrandr --query | grep -E " connected|\*"
```

Bila layar belum potret, putar dari Settings, Displays, Orientation (tersimpan permanen), atau sementara dengan `xrandr --output <NAMA> --rotate left` (ganti `left` dengan `right` bila terbalik). Matikan layar kosong saat diam: `gsettings set org.gnome.desktop.session idle-delay 0`.

Rotasi layar tidak memutar kamera. Model wajah (YuNet, dlib, ST-GCN) dilatih pada wajah tegak, jadi kamera dipasang dengan sisi atas sensor menghadap ke atas. Bila kamera terpaksa dipasang miring 90°, kode belum punya opsi rotasi (ISU-147).

## 6. Pratinjau kamera

```bash
cd ~/MoodIn/Software-Architecture
bash scripts/pratinjau_kamera.sh                       # ketiga kamera, ubin 960 px disusun vertikal
bash scripts/pratinjau_kamera.sh --kamera c920 --lebar 1080 --detik 30
bash scripts/pratinjau_kamera.sh --kamera imx219,c920 --imx219-id 1
```

Skrip memakai `queue` di tiap cabang dan format `I420` yang sama sebelum `compositor`, sehingga error "Impossible to configure latency" dan `not-negotiated` dari log 3 Desember tidak muncul. IMX219 diminta 1640x1232@30 (mode biner penuh, rasio 4:3); permintaan 1280x720@30 di log membuat Argus memilih mode 1920x1080, yang pada IMX219 umumnya hasil potong tengah sehingga sudut pandang lebih sempit **[verifikasi]**.

Yang dicek di pratinjau:

1. Wajah pengguna yang berdiri di posisi ukur tampak utuh dan tegak di ubin C920. Pada uji 3 Desember, `inference.py` mencatat 0 dari 402 frame berisi wajah; tangkapan layar menunjukkan IMX477 dan IMX219 mengarah ke langit-langit, jadi angka itu bukan ukuran kinerja model.
2. Tangan terlihat di ubin IMX219 pada jarak gestur.
3. Fokus lensa M12 IMX477 tajam. Gambar IMX477 di tangkapan layar tampak kabur dan pucat; putar cincin fokus lensa sebelum menilai warna **[verifikasi]**.

## 7. Layanan dalam mode simulasi (tanpa kamera)

```bash
source ~/venv-moodin/bin/activate
cd ~/MoodIn/Software-Architecture
python scripts/e2e_putar_ulang.py                      # mosquitto sementara di port bebas
python scripts/e2e_putar_ulang.py --broker localhost:1883
```

Harapan: ringkasan dengan 0 gagal, sama dengan hasil di laptop (15 pesan). Ini membuktikan Python, paho-mqtt, kontrak 2.1.0 dan 2.2.0, serta broker berjalan sebelum kamera dilibatkan.

## 8. Layanan inferensi dengan kamera C920

Terminal 1 (pantau pesan):

```bash
mosquitto_sub -h localhost -t 'moodin/#' -v
```

Terminal 2 (layanan; ganti `webcam:0` dengan nomor `/dev/videoN` milik C920):

```bash
source ~/venv-moodin/bin/activate
cd ~/MoodIn/Software-Architecture
python -m layanan.inferensi --mode nyata --kamera webcam:0 \
  --stgcn-onnx ~/moodin_runs/onnx/stgcn_b3_T90_lipatan0_fp32.onnx \
  --dlib-model ~/models/shape_predictor_68_face_landmarks.dat \
  --yunet-model ~/models/face_detection_yunet_2026may.onnx
```

Terminal 3 (mulai satu sesi 120 detik tanpa UI):

```bash
mosquitto_pub -h localhost -t moodin/ui/command -q 1 \
  -m "{\"session_id\":\"uji-$(date +%H%M%S)\",\"command\":\"start_session\",\"params\":{},\"schema_version\":\"2.1.0\",\"ts\":$(date +%s%3N)}"
```

Berdiri di depan cermin selama 120 detik. Harapan di terminal 1: `moodin/signal/quality` tiap detik, lalu satu `moodin/inference/result` dengan `simulated: false`. Bila `quality_passed` bernilai `false`, lihat `face_tracked_ratio` (ambang 0,8) dan `pulse_snr_db` (ambang -3 dB); kedua ambang masih sementara (ISU-140). Kamera hanya dibuka oleh layanan ini; tutup pratinjau dan layanan gestur yang memakai C920 sebelumnya (ISU-139).

Layanan gestur memakai IMX219 secara terpisah:

```bash
python -m layanan.gestur --kamera csi:0
```

## 9. Antarmuka Flutter

```bash
sudo apt install -y clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev
git clone https://github.com/flutter/flutter.git -b stable ~/flutter     # samakan versi dengan laptop: flutter --version
export PATH="$HOME/flutter/bin:$PATH"
flutter doctor
cd ~/MoodIn/Interface-App && flutter pub get && flutter build linux --release 2>&1 | tail -3
./build/linux/arm64/release/bundle/moodin_cermin
```

Jendela memakai kanvas 1080 x 1920 dan menyesuaikan dengan area kerja layar (ISU-135: kode jendela Linux belum pernah dikompilasi di Jetson). Catat versi Flutter, lama build, dan apakah jendela tampil potret penuh. Dukungan Flutter untuk host Linux arm64 **[verifikasi]**; bila build gagal, uji layanan tetap bisa diteruskan dengan `mosquitto_sub` seperti bagian 8.

## 10. Benchmark jalur cermin 5 menit

```bash
sudo nvpmodel -q
python scripts/bench_jetson.py --detik 300 --kamera /dev/video0 \
  --dlib-model ~/models/shape_predictor_68_face_landmarks.dat \
  --yunet-model ~/models/face_detection_yunet_2026may.onnx \
  --stgcn-onnx ~/moodin_runs/onnx/stgcn_b3_T90_lipatan0_fp32.onnx \
  --stcrppg-onnx ~/moodin_runs/onnx/stcrppg_acak_fp32.onnx \
  --keluaran ~/moodin_runs/jetson
```

Skrip mencatat ms per tahap, penyedia ONNX Runtime yang dipakai, dan ringkasan `tegrastats`. Dengan ONNX Runtime dari PyPI penyedianya hanya `CPUExecutionProvider`; itu angka dasar yang sah. Ulangi dengan `--sumber sintetis` untuk mengukur tahap model saja. Bandingkan mode `MAXN_SUPER` dengan `25W`; pilih mode berdasarkan nama di `/etc/nvpmodel.conf`, karena nomor ID bisa berbeda antarversi.

## 11. ONNX Runtime dengan GPU dan TensorRT

ONNX Runtime dari PyPI di Jetson ini (1.32.0) hanya punya penyedia CPU (dan Azure, yang tidak dipakai). Wheel GPU harus cocok dengan CUDA 13.3 dan TensorRT 11.4 yang terpasang **[verifikasi: sumber wheel]**; wheel untuk JetPack 6 (CUDA 12.6) dari forum NVIDIA [3] tidak cocok. Untuk sekarang, ukur GPU dengan `trtexec` (`/usr/bin/trtexec`, bukan `/usr/src/tensorrt/bin`).

TensorRT 11 menghapus semua opsi presisi trtexec (`--fp16`, `--int8`, `--best`): jaringan selalu _strongly typed_, jadi presisi mengikuti tipe di berkas ONNX [5]. Akibatnya:

- `trtexec --fp16` di TensorRT 11 hanya mencetak bantuan. Engine yang dibangun dari ONNX FP32 tanpa opsi itu adalah engine **FP32**, walau namanya `_fp16.engine` (log 3 Desember: "Precision: Strongly Typed").
- Engine FP16 dibangun dari ONNX FP16 (`stgcn_b3_T90_lipatan0_fp16.onnx`, `stcrppg_acak_fp16.onnx` dari `v6_kuantisasi.py`). Masukan dan keluaran berkas itu tetap float32.
- INT8 butuh ONNX dengan simpul kuantisasi eksplisit (Q/DQ); ONNX INT8 dinamis dari `v6_kuantisasi.py` bukan format itu. INT8 di TensorRT belum diuji.

Perintahnya ada di bagian 14d. Berkas `.engine` tetap di `~/moodin_runs/onnx` dan tidak masuk repo.

## 12. Salin hasil ke laptop

```bash
tar czf ~/jetson_$(date +%Y%m%d).tgz -C ~/moodin_runs jetson
```

Pindahkan arsip ke `D:\moodin_runs\jetson\`. Arsip hanya berisi laporan teks, JSON, dan log; tidak ada frame kamera.

## 13. Penanganan masalah

| Gejala                                                                                 | Sebab yang paling mungkin                                                                                   | Tindakan                                                                                                                                                                                                           |
| -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `ModuleNotFoundError: No module named 'torch'` saat `python inference.py`              | venv lama belum diaktifkan                                                                                  | Untuk kode lama: `source ~/MoodIn_Software/.venv/bin/activate`. Layanan baru tidak memakai torch                                                                                                                   |
| Peringatan PyTorch "compute capability (CC) 8.7"                                       | wheel torch umum (bukan untuk Jetson) tidak membawa kernel sm_87; PyTorch mengompilasi ulang saat pemanasan | Tidak perlu diperbaiki untuk layanan baru. Bila torch diperlukan, pakai wheel yang dibangun untuk versi JetPack yang terpasang                                                                                     |
| `UserWarning: Unable to import Axes3D`                                                 | matplotlib apt dan matplotlib pip tercampur di venv dengan `--system-site-packages`                         | Tidak memengaruhi layanan; bila mengganggu, `pip uninstall matplotlib` di venv                                                                                                                                     |
| `Wajah terdeteksi : 0 (0.0 %)`                                                         | kamera tidak mengarah ke wajah, kamera yang dipakai salah, atau cahaya kurang                               | Jalankan pratinjau (bagian 6) dulu; pastikan layanan memakai C920                                                                                                                                                  |
| `Impossible to configure latency ... Add queues`                                       | `compositor` tanpa `queue` di cabang                                                                        | Pakai `scripts/pratinjau_kamera.sh`                                                                                                                                                                                |
| `streaming stopped, reason not-negotiated (-4)`                                        | caps antarcabang tidak cocok (format atau framerate berbeda), sering karena perintah tertempel acak         | Pakai skrip; jangan menempel perintah multi-baris                                                                                                                                                                  |
| `gst_video_center_rect: assertion 'src->h != 0' failed` saat Ctrl+C                    | jendela `xvimagesink` ditutup saat pipa berhenti                                                            | Aman diabaikan                                                                                                                                                                                                     |
| `Failed to create CaptureSession` atau kamera CSI tidak keluar gambar                  | sesi Argus lama masih menahan sensor                                                                        | `pkill -INT gst-launch-1.0`; bila masih gagal, `sudo systemctl restart nvargus-daemon`                                                                                                                             |
| C920 hanya 10 fps pada 1280x720                                                        | format YUYV                                                                                                 | Minta MJPG (skrip pratinjau dan `bench_jetson.py` sudah melakukannya). Layanan inferensi memakai 640x480, yang 30 fps juga dalam YUYV                                                                              |
| FPS C920 turun di ruangan redup                                                        | eksposur otomatis memperpanjang waktu eksposur                                                              | `bash scripts/kunci_kontrol_uvc.sh /dev/videoN` sesudah cahaya stabil                                                                                                                                              |
| `cek_jetson.sh`: `OpenCV tanpa GStreamer` atau `opencv-python ... terpasang lewat pip` | pip memasang OpenCV yang menutupi OpenCV apt                                                                | `python -m pip uninstall -y opencv-python opencv-contrib-python opencv-python-headless opencv-contrib-python-headless`                                                                                             |
| `cek_jetson.sh`: `numpy 2.x` atau error "compiled using NumPy 1.x"                     | sebuah paket menaikkan NumPy                                                                                | `python -m pip install "numpy<2"`; bila tetap kacau, buat ulang venv                                                                                                                                               |
| venv rusak atau paket saling bertabrakan                                               | pemasangan bertumpuk                                                                                        | `deactivate; rm -rf ~/venv-moodin`, lalu ulangi bagian 3. Paket apt dan folder repo tidak tersentuh                                                                                                                |
| `onnxruntime` hanya `CPUExecutionProvider`                                             | wheel PyPI aarch64 memang CPU saja                                                                          | Normal untuk tahap ini; lihat bagian 11                                                                                                                                                                            |
| YuNet gagal dimuat                                                                     | versi OpenCV apt dan berkas model tidak cocok                                                               | Catat `cv2.__version__`, bawa ke sesi berikut                                                                                                                                                                      |
| `Connection refused` ke `localhost:1883`                                               | mosquitto tidak berjalan                                                                                    | `sudo systemctl enable --now mosquitto`; `systemctl status mosquitto`                                                                                                                                              |
| Notifikasi desktop "over-current"                                                      | papan meminta arus di atas batas mode daya                                                                  | `bash ~/MoodIn/Software-Architecture/check_power.sh`; bagian 2 kosong berarti tidak ada kejadian nyata. `in1` sekitar 5000 mV adalah rel masuk modul, bukan tanda catu USB-C **[verifikasi: skema papan pembawa]** |
| Layar padam saat uji                                                                   | penghemat layar GNOME                                                                                       | `gsettings set org.gnome.desktop.session idle-delay 0`, atau `bash ~/MoodIn/Software-Architecture/prep_recording.sh` (kembalikan dengan `--restore`)                                                                                                         |
| `trtexec --fp16` mencetak daftar opsi lalu berhenti | TensorRT 11 menghapus opsi presisi | Bangun dari ONNX FP16 (bagian 11 dan 14d) |
| `Kamera csi:1 tidak bisa dibuka` padahal pratinjau GStreamer jalan | OpenCV pip (5.x, tanpa GStreamer) menutupi OpenCV apt, biasanya ikut mediapipe | Bagian 14a; `cek_jetson.sh` memberi baris `MASALAH` |
| `cv2.error ... !ssize.empty() in function 'resize'` di bench | Potongan wajah kosong saat landmark di luar frame | Diperbaiki sesi 17: frame dilewati dan dihitung (`persen_frame_berwajah`) |
| `Killed` setelah satu atau dua sesi inferensi | OOM killer: batch semua window sekaligus menumbuhkan arena memori ONNX Runtime | Diperbaiki sesi 17: inferensi per 8 window tanpa arena CPU; cek dengan bagian 14b |
| `RuntimeWarning: Mean of empty slice` di `affect_windows.py` | Normalisasi frame tanpa landmark | Diperbaiki sesi 17; frame tanpa wajah tetap NaN dan dihitung di gerbang mutu |
| Penyedia ONNX Runtime memuat `AzureExecutionProvider` | Wheel PyPI menyertakan penyedia Azure | Layanan kini memilih TensorRT, CUDA, lalu CPU secara eksplisit |
| `apt` terkunci (`Could not get lock /var/lib/dpkg/lock-frontend`)                      | pembaruan otomatis sedang berjalan                                                                          | Tunggu selesai; jangan menghapus berkas kunci                                                                                                                                                                      |
| Disk penuh                                                                             | pemasang CUDA `.run`, wheel, dan cache                                                                      | `df -h ~`; hapus berkas `.run` dan wheel yang tidak dipakai di home, `python -m pip cache purge`                                                                                                                   |
| RAM habis, sistem tersendat                                                            | peramban dan kompilasi berjalan bersamaan                                                                   | Tutup peramban saat benchmark; `free -h`; kompilasi dlib dengan `MAKEFLAGS="-j2"`                                                                                                                                  |

Bila sebuah masalah tidak ada di tabel: jalankan `bash scripts/cek_jetson.sh python`, simpan keluaran perintah yang gagal ke `~/moodin_runs/jetson/galat_<tanggal>.txt`, lalu bawa keduanya ke laptop. Jangan memperbaiki dengan mengubah kode di Jetson.

## 14. Langkah perbaikan dan uji sesi 17

Jalankan berurutan sesudah `git -C ~/MoodIn/Software-Architecture pull --ff-only` (commit sesi 17 harus sudah di-push dari laptop). Semua keluaran masuk `~/moodin_runs/jetson`; salin ke laptop setelah selesai (bagian 12). Jalankan hanya Flutter, mosquitto, dan layanan yang diuji; tutup pratinjau kamera dan peramban.

### 14a. OpenCV sistem, NumPy 1.x, dlib, mediapipe tanpa dependensi

```bash
source ~/venv-moodin/bin/activate
cd ~/MoodIn/Software-Architecture
python -m pip uninstall -y opencv-python opencv-contrib-python opencv-python-headless opencv-contrib-python-headless \
  numpy scipy jax jaxlib ml_dtypes opt_einsum mediapipe
python -m pip install -r requirements/jetson-layanan.txt
python -m pip install --no-deps -r requirements/jetson-nodeps.txt
python -c "import cv2, numpy, scipy, dlib; print(cv2.__version__, cv2.__file__); print(numpy.__version__, scipy.__version__, dlib.__version__)"
python -c "import mediapipe as mp; mp.solutions.hands.Hands(); print('mediapipe', mp.__version__)"
bash scripts/cek_jetson.sh python
python -m pip freeze --local > ~/moodin_runs/jetson/beku_venv-moodin.txt
```

Harap: OpenCV 4.6.0 dari `/usr/lib/python3/dist-packages`, NumPy 1.26.4, SciPy 1.11.4, `GStreamer: YES`, dan `Jumlah MASALAH: 0`. Bila dlib hilang setelah langkah ini, pasang lagi dengan `MAKEFLAGS="-j2" python -m pip install dlib`. Berkas `beku_venv-moodin.txt` dibawa ke laptop untuk mengganti `requirements/beku/jetson-venv-moodin.txt`.

### 14b. Penyebab `Killed`

```bash
sudo dmesg -T | grep -iE "out of memory|killed process|oom-kill" | tail -n 5
free -h; swapon --show
sudo apt install -y time
tegrastats --interval 1000 > ~/moodin_runs/jetson/tegrastats_inferensi.log &
PID_TEG=$!
/usr/bin/time -v python -m layanan.inferensi --mode nyata --kamera webcam:0 --detik 420 \
  --stgcn-onnx ~/moodin_runs/onnx/stgcn_b3_T90_lipatan0_fp32.onnx \
  --dlib-model ~/models/shape_predictor_68_face_landmarks.dat \
  --yunet-model ~/models/face_detection_yunet_2026may.onnx 2> ~/moodin_runs/jetson/time_inferensi.txt &
PID_INF=$!
```

Selama 7 menit itu, mulai tiga sesi dari terminal lain dengan perintah `mosquitto_pub` di bagian 8 (satu tiap 2 menit), sambil duduk di depan C920. Lalu:

```bash
wait $PID_INF; kill $PID_TEG
grep -E "Maximum resident|Percent of CPU|Exit status" ~/moodin_runs/jetson/time_inferensi.txt
grep -o "RAM [0-9]*/[0-9]*MB" ~/moodin_runs/jetson/tegrastats_inferensi.log | sort -t' ' -k2 -n | tail -n 1
sudo dmesg -T | grep -iE "out of memory|killed process" | tail -n 3
```

Baris `Killed process ... (python)` di dmesg sebelum perbaikan membuktikan OOM. Sesudah perbaikan, tiga sesi harus selesai tanpa `Killed`; catat RSS maksimum.

### 14c. Benchmark 5 menit dengan wajah di depan C920

```bash
python scripts/bench_jetson.py --detik 300 --kamera /dev/video0 \
  --dlib-model ~/models/shape_predictor_68_face_landmarks.dat \
  --yunet-model ~/models/face_detection_yunet_2026may.onnx \
  --stgcn-onnx ~/moodin_runs/onnx/stgcn_b3_T90_lipatan0_fp32.onnx \
  --stcrppg-onnx ~/moodin_runs/onnx/stcrppg_acak_fp32.onnx \
  --keluaran ~/moodin_runs/jetson
python - <<'EOF'
import glob, json
d = json.load(open(sorted(glob.glob("/home/nvidia/moodin_runs/jetson/bench_jetson_*.json"))[-1]))
print("fps", d["fps"], "berwajah %", d["persen_frame_berwajah"], "dilewati", d["frame_dilewati_tanpa_wajah"])
print({k: v.get("median") for k, v in d["ms"].items()})
EOF
```

### 14d. Engine FP16 yang benar dan selisihnya terhadap FP32

Salin `stgcn_b3_T90_lipatan0_fp16.onnx` dan `stcrppg_acak_fp16.onnx` terbaru dari `D:\moodin_runs\v6_kuantisasi` ke `~/moodin_runs/onnx`.

```bash
cd ~/moodin_runs/onnx
BENTUK="--minShapes=masukan:1x2x90x68 --optShapes=masukan:1x2x90x68 --maxShapes=masukan:100x2x90x68"
trtexec --onnx=stgcn_b3_T90_lipatan0_fp32.onnx --saveEngine=stgcn_fp32.engine $BENTUK 2>&1 | tee ~/moodin_runs/jetson/trtexec_stgcn_fp32.log
trtexec --onnx=stgcn_b3_T90_lipatan0_fp16.onnx --saveEngine=stgcn_fp16.engine $BENTUK 2>&1 | tee ~/moodin_runs/jetson/trtexec_stgcn_fp16.log
trtexec --onnx=stcrppg_acak_fp16.onnx --saveEngine=stcrppg_fp16.engine 2>&1 | tee ~/moodin_runs/jetson/trtexec_stcrppg_fp16.log
grep -E "TensorRT version|Latency: min|GPU Compute Time: min" ~/moodin_runs/jetson/trtexec_*fp*.log

cd ~/MoodIn/Software-Architecture
python -m scripts.banding_trtexec buat --keluaran ~/moodin_runs/jetson/masukan100.bin
for PRESISI in fp32 fp16; do
  trtexec --loadEngine=$HOME/moodin_runs/onnx/stgcn_$PRESISI.engine --shapes=masukan:100x2x90x68 \
    --loadInputs=masukan:$HOME/moodin_runs/jetson/masukan100.bin \
    --exportOutput=$HOME/moodin_runs/jetson/keluaran_$PRESISI.json --iterations=1 --warmUp=0 --duration=0
done
python -m scripts.banding_trtexec banding --fp32 ~/moodin_runs/jetson/keluaran_fp32.json \
  --fp16 ~/moodin_runs/jetson/keluaran_fp16.json --onnx ~/moodin_runs/onnx/stgcn_b3_T90_lipatan0_fp32.onnx \
  --masukan ~/moodin_runs/jetson/masukan100.bin --keluaran ~/moodin_runs/jetson/banding_fp16.json
```

Latensi diambil dari baris `Latency` (batch 1). Selisih keluaran FP16 terhadap FP32 pada 100 window ada di `banding_fp16.json`. Format JSON `--exportOutput` **[verifikasi]**: bila skrip gagal membaca, kirim 20 baris pertama berkas itu.

### 14e. Gestur IMX219 dengan MQTT

```bash
mosquitto_sub -h localhost -t moodin/gesture/event -v > ~/moodin_runs/jetson/gestur_60s.txt &
PID_SUB=$!
/usr/bin/time -v python -m layanan.gestur --kamera csi:0 --detik 60 2> ~/moodin_runs/jetson/time_gestur.txt
kill $PID_SUB
wc -l < ~/moodin_runs/jetson/gestur_60s.txt
grep -c pointer ~/moodin_runs/jetson/gestur_60s.txt
grep -E "Percent of CPU|Maximum resident" ~/moodin_runs/jetson/time_gestur.txt
```

Gerakkan telunjuk di depan IMX219 selama 60 detik. Jumlah pesan `pointer` dibagi 60 adalah laju peristiwa per detik (batas atas fps pelacakan tangan). Bila kamera gagal dibuka, coba `--lebar 1280 --tinggi 720` dan cek 14a.

### 14f. Satu sesi lengkap mode nyata

1. Terminal 1: `./build/linux/arm64/release/bundle/moodin_cermin` dari `~/MoodIn/Interface-App`.
2. Terminal 2: `python -m layanan.inferensi --mode nyata --kamera webcam:0` dengan tiga argumen model seperti 14b, tanpa `--detik`.
3. Di layar cermin, tekan Mulai, berdiri di depan C920 selama 120 detik.
4. Tunggu kartu hasil. Lencana harus **Model nyata**, atau layar "Data belum cukup, ulangi" beserta alasannya.
5. Tangkap layar tanpa jendela lain yang memuat wajah: `gnome-screenshot -f ~/moodin_runs/jetson/hasil_mode_nyata.png` (layar ukur MoodIn tidak menampilkan kamera).

Catat di laporan: lencana, label, `face_tracked_ratio`, `pulse_snr_db` (dari `mosquitto_sub -t moodin/inference/result`), dan apakah proses tetap hidup sesudah sesi.

## 15. Sesi 19: YuNet resmi, versi baru, dan jalan UI lengkap

Urutan ini mengikuti runbook B20 langkah 5 dan 6. Semua perintah di terminal Jetson.

### 15a. Simpan perubahan lokal J1 sampai J8, lalu tarik versi resmi

Perubahan sesi 7 Des di Jetson sudah dibakukan di laptop (sesi 19). Salinan lokalnya disimpan ke stash, tidak dihapus:

```bash
for repo in Software-Architecture Hardware-Connections Interface-App; do
  echo "=== ${repo} ==="
  git -C "$HOME/MoodIn/${repo}" status --short
  git -C "$HOME/MoodIn/${repo}" stash push --include-untracked -m "J1-J8 sesi 7 Des sudah jadi patch"
  git -C "$HOME/MoodIn/${repo}" pull --ff-only
  git -C "$HOME/MoodIn/${repo}" --no-pager log -1 --format="%h %an %s"
done
```

Hash tiap repo harus sama dengan yang dilaporkan sesi 19. Bila `Not possible to fast-forward`, berhenti dan laporkan; jangan `reset` atau `checkout`.

### 15b. mediapipe 0.10.18 dan model resmi

```bash
source ~/venv-moodin/bin/activate
python -c "import mediapipe as mp; print(mp.__version__)"      # harus 0.10.18, sama dengan laptop
rm -f ~/models/face_detection_yunet_2022mar.onnx               # berkas Hugging Face 7 Des
```

Salin `D:\models\face_detection_yunet_2026may.onnx` dari laptop ke `~/models/` (lewat `scp` dari PowerShell laptop, atau flashdisk), lalu:

```bash
cd ~/MoodIn/Software-Architecture
python scripts/cek_model.py ~/models/face_detection_yunet_2026may.onnx ~/models/shape_predictor_68_face_landmarks.dat
MOODIN_YUNET_MODEL=~/models/face_detection_yunet_2026may.onnx python -m pytest -q -p no:cacheprovider tests/test_yunet_ort.py tests/test_sumber_model.py
```

Harus `OK` untuk kedua berkas dan tes gambar hitam, putih, dan noise lulus (0 wajah). Bila SHA-256 berbeda, berhenti dan salin ulang dari laptop.

### 15c. Build aplikasi dan jalankan semua layanan

```bash
cd ~/MoodIn/Interface-App && flutter pub get && flutter build linux --release 2>&1 | tail -3
mkdir -p ~/moodin_data
sudo systemctl start mosquitto
source ~/venv-moodin/bin/activate
cd ~/MoodIn/Software-Architecture
bash scripts/jalan_jetson.sh
```

`scripts/jalan_jetson.sh` menjalankan layanan cuaca, suara, gestur (`csi:0`, IMX219-120), dan inferensi (`webcam:0`, C920), lalu aplikasi. Bila C920 bukan `/dev/video0`, cek `v4l2-ctl --list-devices` dan isi `MOODIN_KAMERA_WAJAH=webcam:N` sebelum skrip. ST-GCN dibaca dari `MOODIN_STGCN_ONNX` (bawaan `~/models/stgcn_fp32.onnx`). Kunci cuaca dan berkas akun Google diisi lewat `export` di terminal yang sama sebelum skrip (runbook B20 langkah 6); tanpa keduanya, cuaca dan suara berjalan simulasi dan kartu cuaca diberi tanda "cuaca simulasi". Log tiap layanan di `~/moodin_runs/layanan/`. Ctrl+C menghentikan semua proses.

Riwayat check-in disimpan ke berkas hanya bila aplikasi dibangun dengan `--dart-define=MOODIN_RIWAYAT=$HOME/moodin_data/riwayat.json`; isinya angka agregat dan rating SAM, tanpa citra.

### 15d. Alur yang diuji

1. **Standby**: jam besar dan cuaca. Angkat tangan di depan IMX219: layar pindah ke beranda dan layanan suara menyapa.
2. **Beranda**: pilih Mulai pemeriksaan dengan menunjuk lalu mencubit.
3. **Pengukuran 120 detik**: hitung mundur, progress, dan lencana kualitas sinyal (baik, buruk, terputus).
4. **SAM** (bila data cukup): valence lalu arousal, 1 sampai 9, lewat gestur.
5. **Hasil**: lencana **Model nyata**, **Data belum cukup**, atau **Data simulasi**; mood, keyakinan mood (tinggi, sedang, rendah), tingkat stres bila ada, SAM. Layanan suara membacakan ringkasannya.
6. **Tren 30 hari** dan **Pengaturan** dari beranda.

Lencana global "Data simulasi" hanya muncul untuk hasil simulasi. Bila muncul saat hasil berlencana Model nyata, laporkan; itu bug sesi 7 Des yang seharusnya sudah tertutup.

### 15e. Mode dokumentasi (tangkapan layar peneliti sendiri)

Mati secara default. Untuk tangkapan layar overlay 68 landmark dan titik tangan, wajah peneliti sendiri:

```bash
MOODIN_MODE_DOKUMENTASI=1 bash scripts/jalan_jetson.sh --dokumentasi
```

Jendela pratinjau berjudul "MoodIn mode dokumentasi (tidak menyimpan frame)". Tidak ada frame yang disimpan oleh layanan; tangkapan diambil dengan `gnome-screenshot -f ~/moodin_runs/jetson2/dokumentasi/<nama>.png`. Folder itu tidak masuk repo. Jalankan ulang tanpa `--dokumentasi` setelah selesai. Jangan pakai mode ini saat ada partisipan (adendum ADR-14).

## 16. Sesi 20: kamera gestur, format C920, suara Google, TensorRT di bench

Semua perintah di terminal Jetson, venv `~/venv-moodin` aktif, folder `~/MoodIn/Software-Architecture` kecuali disebut lain.

### 16a. Simpan perubahan lokal sesi 13 Des, lalu tarik versi resmi

Patch jetson2 (`patch_k4_bench_trt.diff`, `patch_praada_SA.diff`, `patch_praada_IA.diff`) sudah dibakukan di laptop (sesi 20) dengan perubahan: MJPG tidak lagi dipaksa pada kamera wajah, dan perubahan `pubspec.lock` dari Jetson tidak diambil (ISU-186).

```bash
for repo in Software-Architecture Hardware-Connections Interface-App; do
  echo "=== ${repo} ==="
  git -C "$HOME/MoodIn/${repo}" status --short
  git -C "$HOME/MoodIn/${repo}" stash push --include-untracked -m "jetson2 13 Des sudah jadi patch"
  git -C "$HOME/MoodIn/${repo}" pull --ff-only
  git -C "$HOME/MoodIn/${repo}" --no-pager log -1 --format="%h %an %s"
done
```

Bila `Not possible to fast-forward`, berhenti dan laporkan. Stash tidak dihapus; buang hanya setelah alur 16f lulus.

### 16b. Posisi pemasangan IMX219-120 (kamera gestur)

Pada uji 13 Des (ledger jetson2 butir 6) IMX219 menghadap langit-langit. Tangan hanya masuk di tepi frame, dan 44 dari 62 pesan `pointer` menempel di x = 1,0. Aturan pasang:

1. **Sumbu optik ke depan, tegak lurus bidang cermin**, ke arah dada pengguna yang berdiri di posisi ukur. Jangan menghadap ke atas atau ke bawah lebih dari sekitar 15 derajat.
2. **Tinggi**: di bingkai bawah cermin atau di bawah layar, kira-kira setinggi siku sampai dada pengguna, sehingga tangan yang diangkat di depan dada berada di tengah frame. Kamera di bingkai atas melihat kepala dan bahu lebih dulu daripada tangan.
3. **Gambar tegak**: tepi kabel pita mengikuti orientasi yang membuat pratinjau tidak terbalik. Pipa memakai `flip-method=0`; bila kamera terpasang terbalik, perbaiki pemasangannya, jangan mengubah kode.
4. **Tidak tertutup cermin dua arah**: lensa melihat langsung ke depan lewat lubang bingkai, bukan dari balik kaca.
5. **Terpisah dari C920**: C920 untuk wajah tetap di atas sumbu tengah layar (ADR-15). Kedua kamera boleh berdekatan, tetapi IMX219 tidak boleh menutupi pandang C920.

Angka jarak dan tinggi yang dipakai dicatat di `docs/panduan-ukur-komponen.md` setelah diukur; runbook ini tidak memberi angka yang belum diukur.

Cek dengan pratinjau tiga kamera (bagian 6) atau mode dokumentasi (15e): angkat tangan di depan dada pada jarak berdiri biasa. Pangkal telunjuk harus bisa mencapai keempat sudut area tengah frame tanpa keluar frame.

### 16c. Kalibrasi area aktif (ROI) gestur

ROI kamera dipetakan ke seluruh layar. Tangan di luar ROI lebih dari `tepi_abai` (0,1 lebar frame) diabaikan, jadi kursor tidak lagi menempel di tepi.

```bash
mkdir -p ~/moodin_data
python3 -m layanan.gestur --kamera csi:0 --kalibrasi-area 15 --berkas-area ~/moodin_data/area_gestur.json
cat ~/moodin_data/area_gestur.json
```

Selama 15 detik gerakkan telunjuk ke empat sudut jangkauan nyaman di depan dada. Berkas hanya berisi `area_x`, `area_y`, jumlah titik, dan waktu; frame tidak disimpan. `scripts/jalan_jetson.sh` membaca berkas ini lewat `MOODIN_GESTUR_AREA`. Bila gagal "Butuh minimal 30 titik", tangan tidak terdeteksi: cek 16b.

### 16d. Format C920 untuk wajah

Layanan inferensi kini meminta YUYV 640x480 30 FPS lewat V4L2 dan berhenti bila driver memberi format lain (ISU-180). MJPG menambah artefak kompresi pada warna kulit yang dipakai rPPG.

```bash
v4l2-ctl --list-devices
v4l2-ctl -d /dev/video0 --list-formats-ext | sed -n '1,40p'   # cari 'YUYV' dan '640x480' dengan 30.000 fps
```

Log `~/moodin_runs/layanan/inferensi.log` harus memuat `format kamera wajah {'fourcc': 'YUYV', 'lebar': 640, 'tinggi': 480, 'fps': 30.0}`. Kamera gestur IMX219 lewat GStreamer tidak terpengaruh.

### 16e. Suara Google

```bash
sudo apt install libportaudio2
python -m pip install -r requirements/layanan-opsional.txt -c requirements/constraints.txt
python -c "import google.protobuf, mediapipe; print(google.protobuf.__version__, mediapipe.__version__)"   # harus 4.25.8 0.10.18
```

Constraints wajib ikut agar protobuf tetap 4.25.8 (ISU-185). Lalu `export GOOGLE_APPLICATION_CREDENTIALS=...` di terminal yang sama sebelum `jalan_jetson.sh` (berkas kunci tidak disalin ke repo).

### 16f. Uji ulang alur dan bench TensorRT

```bash
cd ~/MoodIn/Interface-App && flutter pub get && git status --short pubspec.lock && flutter build linux --release 2>&1 | tail -3
cd ~/MoodIn/Software-Architecture
python -m pytest -q -p no:cacheprovider tests/test_kamera_fourcc.py tests/test_sesi20.py tests/test_layanan.py
bash scripts/jalan_jetson.sh
```

Bila `git status` menampilkan `M pubspec.lock` setelah `flutter pub get`, versi Flutter Jetson berbeda dengan laptop; jangan commit berkas itu dari Jetson (ISU-186), cukup catat `flutter --version`.

Alur yang dicek: standby, beranda lewat gestur (bukan sentuh), pengukuran 120 detik dengan label "Mengumpulkan sinyal" lalu "Sinyal baik" atau "Sinyal lemah", SAM lewat gestur, hasil. Pesan `moodin/signal/quality` kini membawa `snr_db` sejak detik ke-10, dan semua topik bertanda `schema_version` 2.2.0.

Bench dengan engine TensorRT (patch K4):

```bash
python3 scripts/bench_jetson.py --detik 300 --stgcn-engine ~/moodin_runs/jetson2/k3/stgcn_fp16.engine --yunet-model ~/models/face_detection_yunet_2026may.onnx --dlib-model ~/models/shape_predictor_68_face_landmarks.dat --keluaran ~/moodin_runs/jetson3
```

Sesuaikan opsi dengan `python3 scripts/bench_jetson.py --help`. JSON berisi `tugas_model_dilewati_pekerja_sibuk` dan `proporsi_jendela_dipakai`.

## Rujukan

[1] NVIDIA, "JetPack 7.2 Archive," NVIDIA Developer. https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2

[2] NVIDIA, "JetPack 7.2.1 Archive," NVIDIA Developer. https://developer.nvidia.com/embedded/jetpack/downloads/archive-7.2.1

[3] NVIDIA Developer Forums, "Onnxruntime for jetpack 6.2." https://forums.developer.nvidia.com/t/onnxruntime-for-jetpack-6-2/325234

[4] OpenCV, "face_detection_yunet README," Hugging Face. https://huggingface.co/opencv/face_detection_yunet/blob/main/README.md

[5] NVIDIA, "Migrating trtexec Usage from TensorRT 10.x to 11.x," TensorRT Documentation. https://docs.nvidia.com/deeplearning/tensorrt/latest/api/migration/tensorrt-10x-to-11x-trtexec.html
