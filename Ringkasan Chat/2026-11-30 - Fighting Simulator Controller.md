# Fighting Simulator Controller

Ringkasan 30 November 2026 — di side chat "ESP32 motion controller for Street Fighter" (16:36–16:47 WIB): user mengajukan ide fighting simulator — gerakan tangan, kaki, dan badan direkam jadi action di game Street Fighter — lalu meminta dibuatkan breakdown lengkapnya.

## Ide user

- Gelang di kedua tangan, kedua kaki, dan badan; tiap gelang berisi ESP32-C3, gyro, dan baterai. Semua gerakan direkam untuk jadi kontroller.
- 5 ESP32 di gelang sebagai transmitter, 1 ESP32 lagi sebagai receiver, receiver connect ke PC via TTL.
- Komunikasi antar ESP pakai ESP-NOW.
- Pertanyaan user: masuk akal atau tidak.

## Penilaian Bre — masuk akal, 8/10

- **ESP-NOW itu pilihan tepat.** 5 transmitter + 1 receiver via ESP-NOW justru paling masuk akal: lebih cepat dari Bluetooth/WiFi biasa, latency sekitar 2–5ms, tidak butuh router, payload 250 byte cukup buat kirim data sensor. Syaratnya: semua ESP satu channel yang sama, receiver mendaftarkan 5 peer, tiap paket diberi ID + sequence number. Kalau ada paket telat, buang saja, jangan menunggu retransmit — buat fighting game, data basi lebih jelek daripada data hilang.
- **Gyro doang tidak cukup — ini lubang paling gede.** Analoginya: gyro itu seperti merem terus menghitung belokan setir — tahu sudah muter, tapi tidak tahu sudah menghadap mana dan sudah maju berapa jauh; lama-lama makin ngaco (drift). Pukulan itu gerakan lurus ke depan, bukan putaran — jadi butuh accelerometer buat deteksi dorongan, gyro buat deteksi putaran. Minimal IMU 6-axis (MPU6050 atau ICM-42688); kalau mau gampang, yang sudah ada sensor fusion di dalamnya seperti BNO055/BNO085 — langsung mengeluarkan orientasi, tidak perlu menulis filter Madgwick sendiri. MPU6050 murah (Rp20 ribuan) tapi drift-nya harus dibereskan sendiri. Isi gelang ideal: ESP32-C3 + IMU 6-axis atau 9-axis + baterai LiPo.
- **Receiver via TTL bisa, tapi ada jalan lebih gampang.** Rencana user (receiver terima ESP-NOW, kirim ke PC via TTL/UART ke USB) bisa jalan — di PC butuh program Python yang membaca serial, lalu diubah jadi input game (buat Street Fighter di Steam, paling gampang di-inject sebagai virtual gamepad pakai ViGEm / vJoy, atau sebagai keyboard). Tapi kalau receiver-nya diganti ke ESP32-S3, dia bisa langsung jadi USB HID Gamepad — PC mengira itu joystick beneran, tidak perlu program Python di tengah, lebih simpel dan latency lebih kecil. ESP32-C3 tetap oke buat gelang karena kecil dan irit; receiver-nya saja yang S3. Jadi rencana TTL user valid buat tuning (Opsi A), S3 HID buat versi main final.
- **Masalah paling susah bukan hardware, tapi menerjemahkan gerakan jadi tombol.** Street Fighter butuh input diskrit dan timing presisi — jab, Hadouken, Shoryuken bedanya tipis. Butuh threshold, jendela waktu, dan cooldown — kalau tidak, sekali gerak sedikit, game bakal spam pukulan sendiri. Gelang harus kencang menempel (kalau longgar dan muter sedikit, orientasi sensor berubah dan semua mapping rusak); tiap nyala juga harus kalibrasi diam 2 detik.
- Estimasi latency total sekitar 15–23ms (sampling IMU 100Hz = 10ms, ESP-NOW = 3ms, proses di PC = 5ms) — sekitar 1–2 frame di 60fps, masih playable buat casual.

## Mapping gerakan ke Street Fighter

- Tangan kanan dorong cepat ke depan = Light Punch, dorong lebih keras = Heavy Punch; tangan kanan ayun quarter-circle + dorong = Hadouken.
- Kaki kanan tendang ke depan = Light Kick; badan nunduk = Crouch / Block bawah; badan lompat (accel Z naik) = Jump; badan miring ke depan / belakang = Walk forward / back.
- Special move sebagai sekuens: Hadouken, Shoryuken, Tatsumaki.
- Logika deteksi: threshold, jendela waktu 80–300ms, arah dominan, cooldown 200–350ms, state machine per node.

## Breakdown 9 halaman yang dibuat

- User bilang "gas bikinin bre" — Bre membuat dokumen breakdown lengkap 9 halaman (PDF: `workspace/your_files/fighting-simulator-controller/fighting-simulator-controller.pdf`).
- Isinya: verdict + arsitektur (5 gelang → ESP-NOW → receiver → PC → game), part list per gelang dikali 5 (ESP32-C3 SuperMini, IMU, LiPo 400–500 mAh, charger TP4056, strap, casing) + receiver + alat pendukung; 2 opsi IMU: MPU6050 hemat (Rp20–35rb) vs BNO085 anti-ribet (Rp120–250rb); total per gelang sekitar Rp107–190rb versi hemat.
- Wiring + protokol ESP-NOW: semua I2C (SDA GPIO 8, SCL GPIO 9) biar 5 gelang identik, struct paket 20 byte + aturan seq number, 1 channel, tanpa retransmit.
- Alur data + latency, receiver TTL vs ESP32-S3 HID, kalibrasi, roadmap Fase 0–4, risiko, checklist mulai.

## Urutan yang disarankan

- **Jangan langsung belanja 5 set.** Gerbangnya di Fase 1: 1 gelang tangan kanan harus bisa membedakan 20 jab vs gerakan biasa dengan stabil dulu sebelum membeli 4 gelang sisanya.

## Belum terverifikasi / masih terbuka

- Harga di dokumen itu **estimasi kasar toko online per November 2026, bukan harga live** — cek ulang di Tokopedia/Shopee pas mau checkout.
- Angka threshold juga titik awal — angka finalnya nanti dari rekaman gerakan user sendiri di Fase 1.
- User belum mulai Fase 1; belum ada pembelian komponen.
