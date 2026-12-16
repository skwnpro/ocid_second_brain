# Brush Kart

Ringkasan 15 Desember 2026 — dari side chat "Plan Brush Kart project" (sekitar 09:39–16:10 WIB) dan side chat "Hard silicon wire vs fluorocarbon" (sekitar 13:28–13:37 WIB). Hari trial bring-up: sensor, kamera, joystick, relay, Foxglove, ultrasonic, dan kamera belakang dicoba satu per satu. Ini lanjutan dari [[2026-12-02 - Brush Kart]]; beberapa catatan lama di file itu sudah digantikan koreksi di bawah (sensor tekanan dan polaritas relay).

## Sensor tekanan: MS5837-30BA, bukan MS5803

- User mengoreksi: sensor tekanannya **MS5837-30BA**. Catatan lama yang menyebut MS5803-01BA dianggap sudah tidak berlaku. Alamat I2C tetap `76`.
- Driver diganti dari `ms5803_driver.py` menjadi `ms5837_driver.py` (kompensasi orde pertama + kedua khusus 30BA, validasi PROM pakai CRC-4, kedalaman pakai densitas air laut 1029 kg/m³) dan di-push ke repo robot branch `bre/ultrasonic`, head `f0b4b8e`. Hitungan contoh datasheet terverifikasi (sekitar 3999,8 mbar / 19,81 °C).
- Scan I2C di Raspi: BNO055 muncul di `29` dengan chip ID `0xa0`, MS5837-30BA di `76`. `sensor_node` melaporkan tekanan 1011,30 mbar, suhu 26,50 °C, depth -0,013 m, `pressure_ok=true` — masuk akal untuk permukaan.

## BNO055: korupsi bit I2C, membaik di 50 kHz

- Awalnya data IMU mustahil (pitch sekitar -2046°, accel Z sekitar -318) walau `imu_ok=true`; chip ID kadang terbaca `0xd0` bukan `0xa0` (6 dari 20 bacaan), jadi masalahnya korupsi bit di jalur I2C, bukan kalibrasi.
- Kecepatan I2C Raspi diturunkan ke **50 kHz**, setelah itu chip ID 50/50 kali `0xa0`, Euler/accel masuk akal, kalibrasi gyro/acc/mag semuanya 3, data stabil selama 110 sampel.
- Fisiknya: VIN BNO055 tetap 5V (di 3,3V tidak terbaca), pin S0/S1 ke GND (mode I2C), SDA/SCL idle terukur 3,5V.
- Sisa hardening, bukan blocker: status `sys=0` dan sesekali satu bacaan mode yang korup.

## Kamera depan IMX290: hidup setelah overlay dipindah

- Kamera awalnya tidak terdeteksi karena baris overlay IMX290 ada di section `[cm4]` di `config.txt`, padahal board-nya Pi 4B — section itu diabaikan. Overlay dipindah ke `[all]`, sekalian SPI dimatikan (`dtparam=spi=off` terverifikasi, membebaskan pin fisik 24 dan 26 untuk relay retreat/left), lalu reboot.
- Setelah itu IMX290 terdeteksi, stream `/camera/compressed` jalan sekitar 15 Hz, frame terbukti bukan hitam tapi awalnya blur.
- Fokus diatur manual sambil memantau skor ketajaman; user mengonfirmasi fokus sudah oke. Resolusi dinaikkan runtime-only bertahap 640×480 → 800×600 → **1024×768@15** (default launch masih 640×480).

## Joystick dan relay manual: beres, polaritas active-high

- Boxer terdeteksi sebagai joystick USB (7 axes, 24 buttons). Monitor awal kosong karena `joy_node` membuka indeks SDL yang salah; yang benar `device_id:=0`.
- Koreksi polaritas dari tes fisik: relay **menyala saat output Raspi HIGH dan mati saat LOW**, jadi pakai `active_high:=true` — ini menggantikan asumsi active-low sebelumnya. Di posisi netral semua relay mati, digerakkan baru menyala.
- User mengonfirmasi kontrol manual joystick → relay sudah bisa. Patch lgpio untuk relay node masih lokal/belum ter-commit di Raspi dan default di kode masih perlu diubah ke active-high.

## Foxglove, ultrasonic, kamera belakang

- Foxglove terhubung dan stream kamera depan tampil (bridge di mini PC, port 8765).
- Trial ultrasonic bench dimulai dengan kecepatan suara udara sementara 343 m/s (nanti di air kembali 1480 m/s): sensor depan stabil sekitar 0,78 m, belakang -1,0 (belum ada pantulan). User bilang trial-nya "aman", tapi jarak target fisik belum diukur pakai meteran, jadi linearitas dan kalibrasi dalam air **belum terverifikasi**.
- Kamera belakang/tambahan USB (Generic HD camera) terdeteksi di Raspi dan dijalankan 640×480 di `/camera_back/compressed` sekitar 14,3 Hz (runtime-only). Konfirmasi user bahwa gambarnya muncul di Foxglove **belum ada**.
- ESC/thruster belum bisa jalan: `pigpio` dan daemon-nya belum terpasang di Raspi; tipe ESC, rentang pulsa, dan penerimaan sinyal 3,3V juga belum divalidasi.

## Material brush dan kabel

- Target fouling-nya **barnacle keras** (bukan cuma slime/algae). Rekomendasi: brush utama abrasive nylon silicon carbide (PA612 + grit 46–80, filament 1,0–1,5 mm, panjang trial 40–60 mm, core HDPE/UHMWPE, hub/baut stainless 316L, tuft replaceable per segmen); flat-wire stainless hanya untuk spot barnacle tebal karena berisiko mengikis antifouling. Mulai trial di kisaran 300–600 RPM — angka awal, belum final. Material brush belum dipilih/dibeli dan tipe coating lambung belum diketahui.
- Kabel silicone dan fluorocarbon itu beda bahan isolasi: silicone lentur dan tahan panas tapi gampang teriris dan mengembang kena oli; fluoropolymer (PTFE/FEP/PFA/ETFE) lebih keras, isolasi bisa tipis, tahan kimia/oli/air, tapi lebih kaku dan mahal. Kata "hard" dari seller bisa soal inti tembaga solid, bukan isolasi.

## Belum terverifikasi / masih terbuka

- Gambar kamera belakang di Foxglove belum dikonfirmasi user.
- Jarak fisik target ultrasonic, sensor belakang, dan kalibrasi kecepatan suara dalam air belum dicek.
- `sys=0` BNO055 dan korupsi mode sesekali masih hardening.
- Default `active_high` di kode relay dan commit patch lgpio belum beres; resolusi kamera 1024×768 dan stream kamera belakang masih runtime-only.
- pigpio belum terpasang, ESC belum divalidasi; material brush dan coating lambung belum diputuskan.
