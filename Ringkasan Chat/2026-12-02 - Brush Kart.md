# Brush Kart

Ringkasan 2 Desember 2026 — di side chat "Plan Brush Kart project" (13:12 WIB): user mulai bikin PCB Brush Kart dan minta daftar pin lengkap. Belum ada balasan user setelah daftarnya dikasih.

## Daftar pin buat PCB (semua nomor GPIO pakai BCM, ditambah nomor pin fisik header 40-pin Raspi)

### Relay — 10 channel (output, active-high)

| Relay | Fungsi | GPIO (BCM) | Pin fisik |
|---|---|---|---|
| 1 | Brush | 5 | 29 |
| 2 | Drive forward | 6 | 31 |
| 3 | Drive retreat | 13 | 33 |
| 4 | Steering left | 19 | 35 |
| 5 | Steering right | 26 | 37 |
| 6 | Light | 16 | 36 |
| 7 | Thruster 1 | 12 | 32 |
| 8 | Thruster 2 | 23 | 16 |
| 9 | Thruster 3 | 24 | 18 |
| 10 | Thruster 4 | 25 | 22 |

### Sensor I2C (bus bareng)

| Sensor | SDA | SCL | Alamat |
|---|---|---|---|
| BNO055 (IMU) | GPIO 2 (pin 3) | GPIO 3 (pin 5) | 0x29 |
| MS5803 (tekanan) | GPIO 2 (pin 3) | GPIO 3 (pin 5) | 0x76 |

### Ultrasonik JSN-SR04T (depan & belakang)

| Sensor | Trig (output) | Echo (input) |
|---|---|---|
| Depan | GPIO 17 (pin 11) | GPIO 27 (pin 13) |
| Belakang | GPIO 20 (pin 38) | GPIO 21 (pin 40) |

### Power

| Rail | Pin fisik | Dipakai buat |
|---|---|---|
| 3.3V | 1, 17 | Sensor I2C, JSN-SR04T (V3.3), logika |
| 5V | 2, 4 | Coil relay board |
| GND | 6, 9, 14, 20, 25, 30, 34, 39 | Ground bareng semua |

### Pin yang masih bebas (buat jaga-jaga Fase 2)

GPIO 4 (pin 7), 18 (pin 12), 22 (pin 15), 7/8/9/10/11 (SPI, pin 26/24/21/19/23), 14/15 (UART, pin 8/10). Jangan pakai GPIO 0/1 (pin 27/28) — itu buat ID EEPROM.

## Tiga catatan buat layout PCB-nya

1. **Limit switch + encoder Fase 2 belum ada pinnya** — kalau PCB ini mau dipakai sampai Fase 2, sisain header buat 4 pin (2 limit switch, 2 channel encoder A/B). Saran Bre: limit switch di GPIO 4 & 18, encoder di GPIO 22 & 7. Biar tidak rework PCB nanti.
2. **Pisahin jalur 24V solenoid dari sisi logika** — kontak relay yang megang 24V jangan dijejerin sama trace I2C/echo, apalagi pas thruster DC nyala, noise-nya lumayan.
3. **Pull-up I2C 4,7k ke 3,3V** di SDA/SCL — modul GY biasanya sudah bawa sendiri, tapi kalau sensornya nempel langsung di PCB (tanpa modul), pull-up ini wajib ada.

## Belum terverifikasi / masih terbuka

- Saran pin limit switch + encoder Fase 2 itu usulan Bre, belum dikonfirmasi user.
- Bre sempat menawarkan daftar ini dibikin jadi file .md biar disimpan bareng dokumen project — user belum menjawab.
- PCB-nya sendiri belum jadi/dipesan; ini baru daftar pin buat layout.
