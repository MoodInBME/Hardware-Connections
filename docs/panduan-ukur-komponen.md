# Panduan ukur komponen

Tabel ini diisi dari pengukuran langsung untuk desain dudukan, rangka cermin, dan jalur kabel. Semua kolom angka sengaja kosong: jangan mengisi dari lembar data atau ingatan tanpa mengukur, karena modul, papan pembawa, dan kabel yang dibeli bisa berbeda dari gambar teknik pabrik. Bila angka diambil dari lembar data, tulis "lembar data" dan sumbernya di kolom catatan, lalu tetap ukur ulang.

## Cara mengukur

- Alat: jangka sorong digital (resolusi 0,01 mm) untuk bagian kecil, penggaris baja atau meteran untuk panjang kabel. Tulis alat yang dipakai di kolom catatan.
- Satuan: mm, satu angka di belakang koma. Ukur tiap dimensi dua kali; bila beda lebih dari 0,2 mm, ukur ketiga kalinya dan tulis rentangnya.
- Panjang (P) searah sisi terpanjang, lebar (L) tegak lurus di bidang yang sama, tinggi (T) termasuk komponen yang paling menonjol (kipas, heatsink, konektor).
- Lubang baut: diameter lubang dan jarak antarpusat lubang, diukur dari pusat ke pusat.
- Foto: ambil dari atas dan samping dengan penggaris di samping komponen, simpan sebagai `foto/<kode>_<sisi>.jpg` di folder kerja lokal. Foto komponen boleh masuk repo hanya bila ukurannya di bawah 10 MB per berkas dan tidak memuat wajah atau data pribadi (hook pre-push v3 memblokir media; minta pengecualian ekstensi per repo bila perlu).

## Tabel ukur

| Kode | Komponen                                    | Bagian yang diukur                                           | P (mm) | L (mm) | T (mm) | Lubang (diameter, jarak antarpusat, mm) | Berat (g) | Foto | Catatan                                        |
| ---- | ------------------------------------------- | ------------------------------------------------------------ | ------ | ------ | ------ | --------------------------------------- | --------- | ---- | ---------------------------------------------- |
| J1   | Jetson Orin Nano Super 8 GB (papan pembawa) | Papan tanpa kipas                                            |        |        |        |                                         |           |      |                                                |
| J2   | Jetson Orin Nano Super 8 GB                 | Dengan heatsink dan kipas terpasang                          |        |        |        |                                         |           |      |                                                |
| J3   | Jetson Orin Nano Super 8 GB                 | Ruang bebas di atas kipas untuk aliran udara                 |        |        |        |                                         |           |      | jarak minimum ke dinding rangka                |
| J4   | Jetson Orin Nano Super 8 GB                 | Posisi konektor CAM0 dan CAM1 dari tepi papan                |        |        |        |                                         |           |      |                                                |
| J5   | Jetson Orin Nano Super 8 GB                 | Posisi port USB, DisplayPort, Ethernet, daya dari tepi papan |        |        |        |                                         |           |      |                                                |
| A1   | Adaptor daya Jetson                         | Badan adaptor                                                |        |        |        |                                         |           |      | tulis rating V dan A dari label                |
| A2   | Adaptor daya Jetson                         | Kabel DC: panjang dan diameter steker                        |        |        |        |                                         |           |      |                                                |
| A3   | Adaptor daya layar                          | Badan adaptor                                                |        |        |        |                                         |           |      | tulis rating V dan A dari label                |
| C1   | Logitech C920                               | Badan kamera tanpa klip                                      |        |        |        |                                         |           |      |                                                |
| C2   | Logitech C920                               | Klip penjepit terbuka dan tertutup                           |        |        |        |                                         |           |      |                                                |
| C3   | Logitech C920                               | Posisi pusat lensa dari tepi bawah dan samping badan         |        |        |        |                                         |           |      | untuk menghitung titik pandang di balik cermin |
| C4   | Logitech C920                               | Ulir tripod (bila ada) dan posisinya                         |        |        |        |                                         |           |      |                                                |
| C5   | Logitech C920                               | Panjang kabel USB dan ukuran konektor                        |        |        |        |                                         |           |      |                                                |
| I1   | IMX219-120                                  | Papan modul                                                  |        |        |        |                                         |           |      |                                                |
| I2   | IMX219-120                                  | Tinggi lensa dari permukaan papan                            |        |        |        |                                         |           |      |                                                |
| I3   | IMX219-120                                  | Lubang baut papan                                            |        |        |        |                                         |           |      |                                                |
| I4   | IMX219-120                                  | Posisi pusat lensa dari tepi papan                           |        |        |        |                                         |           |      |                                                |
| K1   | Kabel FFC/FPC CSI                           | Panjang, lebar, jumlah pin, sisi kontak                      |        |        |        |                                         |           |      | catat jenis 15 pin atau 22 pin di tiap ujung   |
| K2   | Kabel layar (HDMI atau DisplayPort)         | Panjang dan ukuran konektor                                  |        |        |        |                                         |           |      |                                                |
| K3   | Kabel USB lain (hub, mikrofon)              | Panjang dan ukuran konektor                                  |        |        |        |                                         |           |      |                                                |
| K4   | Jalur kabel di rangka                       | Panjang lintasan dari Jetson ke tiap kamera dan layar        |        |        |        |                                         |           |      | ukur pada rangka yang sudah terpasang          |

## Sesudah mengukur

1. Salin tabel yang sudah terisi ke berkas ini lewat commit tersendiri, dengan tanggal pengukuran dan alat yang dipakai.
2. Bandingkan dengan `enclosure/` dan `camera-module/fov-calculation.md`; catat selisih yang memengaruhi desain sebagai ISU di log lintas repo.
3. Ukuran lubang dan jarak antarpusat dipakai untuk menggambar ulang dudukan CAD (ISU-036 menunggu komponen final).
