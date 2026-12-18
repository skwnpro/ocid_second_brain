# Brush Kart

Ringkasan 17 Desember 2026 — dari side chat "Plan Brush Kart project" (sekitar 16:42–17:21 WIB). User minta semua sistem dinyalakan dan dicek; hasilnya belum ok semua. Ini lanjutan dari [[2026-12-15 - Brush Kart]], dan ada regresi dibanding hari itu: sensor tekanan yang waktu itu terbaca normal sekarang hilang dari I2C.

## Cek sistem penuh (16:42 WIB)

Yang jalan:

- Joystick Boxer, gateway, robot state, dan Foxglove.
- Kamera depan 1024×768@15 dan kamera belakang USB 640×480.
- Relay dengan `active_high:=true`, semuanya mati di posisi netral.
- Network monitor: koneksi Raspi–mini PC ok, latency sekitar 0,18 ms.
- Ultrasonic depan terbaca sekitar 1,34 m mode udara.

Yang bermasalah:

1. **Sensor tekanan MS5837-30BA hilang.** Scan I2C cuma melihat BNO055 di `29`; alamat `76` tidak ada, jadi `pressure_ok=false` dan robot state melaporkan PRESSURE FAULT. Ini membalikkan bacaan permukaan yang sane pada 15 Desember. Langkah berikutnya: cek kabel/power MS5837, terutama SDA pin fisik 3, SCL pin fisik 5, VCC, dan GND — belum dilakukan, penyebabnya **belum terverifikasi**.
2. **Data IMU sempat corrupt lagi.** Kalibrasi gyro/acc/mag masih 3/3, tapi sempat muncul yaw -2048°, lalu sample berikutnya Euler/accel nol semua walaupun `imu_ok=true`. Jadi BNO055 belum bisa dipercaya penuh, walau korupsi bitnya sempat banyak membaik setelah I2C diturunkan ke 50 kHz pada 15 Desember.
3. **Ultrasonic belakang masih -1,0** (belum ada pantulan). Belum jelas apakah karena menghadap ruang terbuka atau sensor/kabelnya belum beres — **belum terverifikasi**.
4. **ESC/thruster masih belum bisa on** karena `pigpio` dan daemon-nya belum terpasang di Raspi.
5. **Relay watchdog sempat aktif dua kali** dari jeda perintah lebih dari 1 detik; watchdog mematikan semua relay. Itu perilaku aman, tapi penyebab jedanya perlu diperhatikan kalau berulang.

Posisi Boxer saat cek: MANUAL, stick hampir netral, relay mati. Saran aman selama cek kabel pressure: pindahkan SB ke atas/OFF dulu.

## Monitor relay di terminal (16:50 WIB)

- Monitor relay dinyalakan di mini PC; user bisa melihatnya dari terminal mini PC dengan `tail -f /tmp/monitor_relay.log`. Tampilannya hanya berubah saat status relay berubah (format `BRUSH=OFF FORWARD=OFF RETREAT=OFF LEFT=OFF RIGHT=OFF LIGHT=OFF ESTOP=OFF`), dan Ctrl+C hanya menghentikan tampilan, bukan relay/node-nya.

## Kamera belakang putus, balik setelah restart power (17:18–17:21 WIB)

- Kamera belakang sempat putus dari USB Raspi: Generic HD camera hilang dari `lsusb`, `/dev/video1` dan `/dev/video2` hilang, node `camera_back` tetap hidup dan mencoba reconnect tiap 10 detik tapi tidak ada frame masuk. Raspi tidak undervoltage (`throttled=0x0`).
- User me-restart power; setelah itu kamera belakang terdeteksi lagi sebagai Generic HD camera dan stream `/camera_back/compressed` jalan lagi, tapi rate terukur cuma sekitar 4,1 Hz. Kamera depan juga jalan 1024×768 dengan rate terukur sekitar 4,7 Hz — dua-duanya jauh di bawah rate 15 Desember (depan ~15 Hz, belakang ~14,3 Hz), jadi gambar mungkin patah-patah.
- Node Raspi lain (joystick, gateway, relay, network, ultrasonic, Foxglove, relay monitor) dinyalakan lagi dan jalan.
- Yang tetap bermasalah setelah restart: MS5837 tetap tidak terdeteksi (`76` masih hilang), ultrasonic belakang tetap -1,0, ESC tetap belum bisa on karena `pigpio` belum terpasang.
- Konfirmasi user bahwa gambar kamera belakang muncul lagi di Foxglove **belum ada** — baru diminta cek.

## Belum terverifikasi / masih terbuka

- Penyebab MS5837 hilang dari I2C (kabel SDA pin fisik 3 / SCL pin fisik 5 / VCC / GND belum dicek).
- Kepercayaan data BNO055: korupsi Euler/accel masih muncul sesekali walau kalibrasi 3/3.
- Gambar kamera belakang di Foxglove setelah restart power, dan penyebab rate stream kedua kamera turun ke ~4–5 Hz.
- Ultrasonic belakang -1,0: ruang terbuka vs sensor/kabel belum dibedakan; jarak fisik target dan kalibrasi dalam air juga masih belum dicek.
- `pigpio`/daemon belum terpasang, ESC belum divalidasi; penyebab jeda perintah relay >1 detik belum diketahui.
