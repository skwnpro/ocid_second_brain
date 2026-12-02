# Fighting Simulator Controller

Ringkasan 1 Desember 2026 — di side chat "ESP32 motion controller for Street Fighter" (12:43–19:00 WIB): rencana prototipe mengerucut ke 2 ESP, dua penilaian AI lain dianalisis, project brief 9 halaman selesai, dan shortlist belanja ESP32-S3 + MPU6500 difinalkan sampai level varian N16R8.

## Rencana user — prototipe 1 device, 2 ESP

- Beli ESP32-S3 + MPU6500 total di bawah Rp150rb; prototipe satu device dulu; trial ambil data gerakan badan (maju, mundur, loncat, nunduk), data pukulan, dan data tendangan; dokumentasikan semua proses.
- Pre-proto: bikin dulu dokumen planning — data flow, dokumen project, flowchart, dan sejenisnya — tapi tetap beli 2 komponen itu dan tetap dokumentasikan tiap progress.
- Arsitektur yang disepakati: **ESP32-C3 yang sudah dimiliki jadi node sensor, ESP32-S3 baru jadi receiver** (bukan 5 gelang dulu).

## Analisis dua penilaian AI lain

- User mengunggah 2 file (blueprint teknis + strategi komersial, dan ringkasan kedua) dan meminta analisis.
- **4 koreksi teknis dari AI kedua, semuanya valid:** GPIO 8/9 ESP32-C3 bukan pin I2C paling aman (strapping pin, kepakai LED/BOOT di SuperMini) — pindah ke GPIO 4/5 atau 6/7; range default MPU ±2g / ±250°/s saturasi saat mukul — set ±16g / ±2000°/s; latency 15–23ms cuma pipeline, delay efektif klasifikasi bisa 80–150ms, ukur pakai kamera 240fps; deteksi posisi lewat IMU tidak andal (double-integration drift) — block/crouch harus dari orientasi pitch/roll, bukan posisi; condong badan buat maju bentrok dengan pukulan/tendangan.
- Rekomendasi sensor jalan tengah: ICM-42688-P / LSM6DSV (lebih stabil dari MPU6050, lebih murah dari BNO085).
- **Penilaian komersial:** blueprint pertama terlalu optimis tanpa validasi demand (target 28–30 unit/bulan tanpa survei/waitlist; HPP tidak memasukkan desain PCBA, MOQ, gagal cetak, retur; tidak bahas SDPPI, merek dagang Street Fighter, safety LiPo); ringkasan kedua lebih realistis — demand belum terbukti, kill gate: Fase 1 lulus 20/20 jab + latency terukur, lalu 100 waitlist / 20 deposit dalam 60 hari, kalau tidak tembus pindah ke kit maker / sewa event.
- Jalur yang disepakati sementara: konten + dokumentasi dulu, produksi massal hanya setelah pre-order.

## Project brief 9 halaman selesai

- PDF: `workspace/your_files/fighting-simulator-project-brief/fighting-simulator-project-brief.pdf` — khusus prototipe 2 ESP (C3 node sensor, S3 receiver, MPU6500).
- **Cara kerja:** node C3 itu indra perasa (baca + kirim mentah via ESP-NOW), S3 itu kurir (terima + teruskan via USB serial), PC itu otaknya (simpan CSV + deteksi + jadiin tombol). Otak sengaja di PC biar tuning threshold tidak perlu flash ulang firmware.
- **Kalibrasi 3 lapis:** diam 2 detik tiap node nyala (hitung offset gyro + arah gravitasi), re-zero orientasi tiap ganti posisi node, verifikasi sumbu tiap mulai sesi. Aturan keras: geser fisik = kalibrasi ulang.
- **Alur program:** TX C3 (nyala → kalibrasi → loop baca 100 Hz → kirim, gagal kirim dibuang tanpa retransmit); RX S3 (terima → cek seq → teruskan, murni jembatan); state machine deteksi di PC: IDLE → DETECT → PEAK → COOLDOWN 200–350ms, dengan mode REKAM buat trial dan mode MAIN buat main beneran.
- **Alur data:** gerakan → sampel 100 Hz → paket ESP-NOW 20 byte (node_id, seq, timestamp, accel/gyro mentah) → serial → CSV berlabel → deteksi → tombol virtual.
- Yang sudah dibetulkan dari PDF lama: wiring I2C di **GPIO 4/5** (bukan 8/9); range dikunci **±16g / ±2000°/s**; nunduk/block dari pitch/roll, bukan posisi; latency dibedakan pipeline vs efektif 80–150ms, wajib ukur pakai kamera 240fps.
- Protokol trial: badan (maju/mundur/loncat/nunduk), pukulan, tendangan — masing-masing 20x plus set gerakan pengganggu; kriteria lulus Fase 1: 20/20 terbaca, pengganggu tidak memicu.
- Yang belum ada (sengaja, user bilang brief dulu saja): flowchart versi dokumen terpisah, template log trial, kerangka kode.

## Shortlist Tokopedia ~18:43 WIB

- Dicek langsung di halaman produk Tokopedia; Shopee tidak bisa dicek (kena halaman verifikasi bot). Belum ada yang dibeli atau dimasukkan keranjang — checkout tetap di tangan user.
- **Rekomendasi — Rp90.856:** ESP32-S3 DevKitC-1 N8R2 Rp83.000 — Fortuna Jogja, 8MB flash / 2MB PSRAM, USB-C, seller 4.9 dari 54.500+ rating, stok 991: https://www.tokopedia.com/fortunajogja/esp32-s3-devkitc-1-n8r2-n16r8-wifi-bluetooth-development-board-wroom-psram-1736769295429108832-1736769963719427168 — plus MPU6500 GY-6500 Rp7.856 — Rajacell Bekasi, seller 4.9 dari 256.600+ rating, produk 5.0 dari 46 rating, 250+ terjual, stok 172: https://www.tokopedia.com/rajacell/mpu6500-gy-6500-6dof-six-axis-accelerometer-attitude-gyro-sensor
- **Paling murah — Rp72.856:** ESP32-S3 SuperMini board-only Rp65.000 — rein id store, seller 4.9 dari 6.500+ rating, stok 70: https://www.tokopedia.com/reinid/development-board-esp32-s3-supermini-expansion-board-super-mini-esp32-s3-module-1738222403418162600-1738222405561124264 — plus MPU6500 Rajacell yang sama Rp7.856.
- **Cadangan MPU6500 — Rp22.200:** AIF Robotic Surabaya, tertulis jelas GY-6500/MPU-6500, seller 4.9 dari 21.300+ rating, 100+ terjual, tinggal 9 stok: https://www.tokopedia.com/aifrobotic/gy-6500-mpu-6500-6dof-6-axis-accelerometer-attitude-gyro-sensor — dengan DevKitC-1 total Rp105.200, dengan SuperMini Rp87.200.
- Total di atas di luar ongkir; dua seller beda = dua ongkir ke Karawang, cek total akhir di keranjang sebelum bayar.
- **Peringatan varian:** DevKitC-1 di pencarian kelihatan Rp108.000, tapi halaman produk memastikan Rp83.000 untuk varian N8R2 — harus pilih N8R2 pas checkout (N16R8 lebih mahal); SuperMini di pencarian Rp90.000, tapi halaman memastikan Rp65.000 untuk varian board-only (varian expansion-board lebih mahal); Rajacell tampil harga coret Rp32.856 tapi halamannya cuma Rp7.856 — anggap Rp7.856 harga halaman dan cek ulang pas checkout, kalau kelihatan terlalu murah pakai AIF Rp22.200; voucher Tokopedia Rp100rb dari 25 Nov belum terverifikasi syaratnya — jangan diandalkan.

## DevKitC-1 vs SuperMini

- Chip sama-sama ESP32-S3; bedanya di board — DevKitC-1 itu meja kerja lengkap, SuperMini versi mini yang muat di saku.
- **DevKitC-1:** ukuran ~5 x 3 cm, ~30 GPIO, USB-C, tombol BOOT dan RESET jelas, power lebih stabil; kegedean buat ditempel di gelang, lebih mahal.
- **SuperMini:** ukuran ~2,2 x 1,8 cm, pin keluar cuma belasan (cukup buat receiver: USB + I2C 2 pin), USB-C, bisa USB HID juga; susah dipegang/disolder, tombol kecil, regulator power lebih mini, varian PSRAM beda-beda tergantung toko.
- Penentu: **S3 itu receiver, bukan gelang** — duduk di meja colok ke PC via USB, tidak ditempel di badan. Jadi ukuran kecil SuperMini tidak kepakai; yang kepakai justru gampangnya DevKitC-1 pas prototipe.

## Ganti pilihan ke N16R8 (19:00 WIB)

- User mengoreksi: bukan gelang S3-nya, carikan yang N16R8.
- Fortuna Jogja N16R8 Rp99.000 **stok habis** (varian N8R2 di listing yang sama Rp93.000, stok 9 — harganya naik dari Rp83.000 seperti cek 18:43).
- Tiga alternatif in-stock, semua terverifikasi speknya N16R8 (16MB flash / 8MB PSRAM):
  - **Akhishop Electronics, Surabaya — Rp91.000:** stok 198, 500+ terjual, produk 5.0 dari 74 rating, seller 4.9 dari 53,4rb review; https://www.tokopedia.com/akhishop/esp32-s3-devkitc-1-n8r2-n16r8-wifi-bluetooth-development-board-with-expansion-board-1731749591138010470
  - **Atomation, Sleman — Rp99.900:** stok 18 (varian Sudah di Solder), 250+ terjual, produk 4.9 dari 45 rating, seller 5.0; https://www.tokopedia.com/atomation/esp32-s3-devkit-c-n16r8-dual-type-c-usb-development-board-internal-antenna-atomation-1730199615246140464-1735208530033280048
  - **CNC Store Bandung — Rp108.900:** stok 194, 500+ terjual, produk 4.9 dari 48 rating, seller 4.9 dari 458,5rb review; https://www.tokopedia.com/cncstorebandung/esp32-s3-devkitc-1-n16r8-type-c-dengan-psram-16mb-board-pengembangan-untuk-iot-1731403759442036286
- Total Akhishop + MPU6500 Rajacell = **Rp98.856**, masih di bawah Rp150rb — paling worth it.
- Tokopedia: user sudah login di HP; Bre membuka Tokopedia di browser HP user; tidak ada pembelian atau keranjang.

## Belum terverifikasi / masih terbuka

- Harga dan stok bisa berubah — cek ulang varian + harga pas checkout.
- Voucher Tokopedia Rp100rb belum terverifikasi syaratnya.
- User belum memilih seller N16R8 yang mana (rekomendasi: Akhishop).
- Flowchart terpisah, template log trial, dan kerangka kode belum dibuat — langkah berikutnya kalau user minta.
- Belum ada pembelian komponen; rencana beli 2 Des 2026.
