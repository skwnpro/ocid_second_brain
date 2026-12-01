# Belanja Hardware Marketplace

Ringkasan 30 November 2026 — di chat WhatsApp (10:56–13:06 WIB): user berburu hardware bekas di Marketplace — SSD NVMe, router borongan, STB B860H, dan modem 4G DW5821e. Bre memantau thread Messenger-nya dan memberi draft pertanyaan ke seller.

## SSD NVMe Samsung 256GB — listing berubah jadi MINUS

- User tanya ke seller Muhammad Arib Arkan Sidiq jam 10:56 WIB apakah SSD-nya masih ada. Sekitar 4 menit kemudian (11:00 WIB) seller tidak membalas dengan teks — listing-nya malah di-update dua kali: judul sekarang membawa flag MINUS dan deskripsinya berubah.
- **Yang belum diketahui: minus-nya apa** (bad sector, health rendah, kapasitas salah, kerusakan fisik, adaptor hilang, dsb.), harga yang diminta, dan isi deskripsi barunya.
- Bre menawarkan draft buat ditanyakan ke seller: "Bang, minusnya apa ya? Boleh info health SSD-nya berapa persen sama udah dipake berapa lama?"
- Peringatan: kalau SSD ini buat G480, **NVMe tidak masuk** — G480 jalurnya SSD SATA 2,5 inch. Kalau buat PC desktop, NVMe bisa jadi cocok.

## Router bekas — mau dioprek jadi apa

- User bertanya router bekas bisa dioprek jadi apa dan minta dicarikan project open-source atau ide, dengan referensi dari Marketplace-nya sendiri.
- Jawaban Bre: yang paling worth adalah **OpenWrt** — Linux beneran pengganti firmware bawaan. Versi stabil sekarang 25.12 (24.10 sudah tidak dapat update keamanan sejak September 2026), support 2.200+ model. Syarat praktis: flash 16MB + RAM 128MB minimum; yang 4MB/32MB sudah tidak didukung.
- Ide pemakaian: router utama beneran (SQM anti-lag, WireGuard VPN server buat akses G480 dari luar, blokir iklan se-jaringan, jaringan tamu, VLAN); failover otomatis wifi + tethering HP pakai paket mwan3 (nyambung sama setup user — kalau wifi rumah mati, otomatis pindah ke tethering IM3); access point / mesh (802.11s + BATMAN); hotspot voucher (captive portal, jualan wifi per jam ala RT/RW net — ini yang paling ada duitnya); broker MQTT buat hidroponik (ESP32 nanti ngobrol lewat router ini); print server / NAS mini kalau ada port USB; travel router / Tailscale exit node.
- Peringatan penting: router bekas di Marketplace Indonesia kebanyakan ex-IndiHome (ZTE/Huawei ONT) — itu biasanya **tidak support OpenWrt**. Sebelum bayar, tanya merek + model persisnya dan foto label bawahnya, lalu cek di openwrt.org/toh.

## Nego borongan Rp200rb — seller nge-push

- Thread Messenger "Router scd v2", seller Anjank UwiZz Pallawa Rukka: user bertanya "Ini semua berapa bang?" jam 12:04, seller menawarkan "Borongin 200 ajj bang" jam 12:16 (Rp200rb borong semua).
- Notifikasi WhatsApp dari seller (hanya teks notif, foto tidak dibuka): jam 12:28 kirim 2 foto, 12:30 "W borongin ajj bang smua 200" + "Butuh dana segitu soalnya", 12:32 "Tarumajaya Bekasi bang", 12:33 "Tapi bisa KLO mau cod Jakut bang". Seller aktif nge-push buat closing Rp200rb hari itu juga.
- User bertanya di Messenger jam 12:18: "Stb nya masih nyala semua itu bang?" — **belum dijawab** seller sampai pengecekan terakhir.
- Bre memberi draft WA buat dikirim sebelum deal: "Bang, sebelum deal boleh info dulu: 1) routernya merek + model apa? 2) STB-nya merek + model apa, masih nyala semua? 3) borong 200rb itu dapet berapa unit total, adaptornya ikut semua? 4) ada minusnya apa aja?" Plus: tes nyala di tempat saat COD, jangan bayar dulu; minta foto label bawahnya supaya Bre bisa cek support OpenWrt/Armbian.
- Bacaan nilai: kalau STB-nya ZTE B860H/B680H (ex-IndiHome, kemungkinan terbesar) — Armbian Linux, cocok buat rencana node kedua user (Pi-hole/AdGuard + WireGuard + MQTT broker buat monitoring hidroponik ESP32); itu saja bisa membenarkan Rp200rb. Kalau routernya TP-Link/MikroTik/Tenda dengan flash 16MB + RAM 128MB — OpenWrt, proyek pertama yang paling masuk akal failover wifi + tethering HP. Kalau dua-duanya ex-IndiHome yang kekunci — router cuma jadi AP/switch, nilainya tinggal di STB, nawar di bawah 200rb kalau ada unit yang mati.

## STB B860H yang diincar sudah laku

- User mengirim foto label: **ZTE ZXV10 B860H, RAM 2GB** — STB yang paling dicari buat Armbian. Sayangnya sudah laku, padahal ada 3 unit.
- B860H/B680H itu pasaran banget di Marketplace, bakal muncul lagi. Thread user sama Arka yang "STB Android + router wifi" juga masih belum dijawab sellernya.

## Modem DW5821e — cara kerjanya

- User mengirim foto dan bertanya cara kerja modem di foto itu.
- DW5821e itu sebetulnya **kartu 4G copotan dari laptop Dell Latitude**, chipset Qualcomm Snapdragon X20, LTE Cat 16. Seller mencopotnya, lalu memasangnya ke papan adapter M.2-to-USB yang ada slot SIM + 4 antena.
- Alurnya: kartu SIM masuk ke slot di papan adapter → modul ngobrol sama tower 4G (5CA = gabung 5 jalur frekuensi sekaligus, 4x4 MIMO = 4 antena kerja bareng, speed teoritis sampai 1 Gbps down / 150 Mbps up) → lewat USB, modul nyambung ke "otak" (di foto itu STB B860H di bawahnya, kemungkinan sudah di-flash OpenWrt — STB inilah yang jadi routernya) → internet dibagi lewat kabel LAN atau WiFi STB ke seluruh rumah.
- Jadi modem ini = WAN-nya, STB = routernya. **Tanpa host kayak STB/mini PC/router ber-USB, modem ini tidak bisa jalan sendiri.**
- Realistisnya di Indonesia: ada yang mengetes DW5821e di OpenWrt pakai XL, dapat 111 Mbps down / 49 Mbps up — jauh dari 1 Gbps teori, tapi sudah kencang buat 4G, tergantung sinyal, operator, dan dukungan carrier aggregation tower-nya.
- Yang perlu diperhatikan sebelum beli: **kuota adalah biaya benerannya** (modem sekencang ini menghabiskan kuota cepat; paket "unlimited" biasanya ada FUP — kuota IM3 user sendiri baru habis); ada varian e-SIM yang tidak bisa pakai kartu SIM fisik — pastikan yang dijual ini versi SIM biasa; Cat16 cuma ngefek kalau tower-nya mendukung CA; **harga Rp1,19jt itu modemnya saja**, host-nya (STB dsb.) belum tentu termasuk — buat perbandingan, Orbit Star 2 bekas (Cat6) cuma Rp300–500rb.
- Buat user: modem ini menarik kalau wifi rumah ternyata belum jadi dan butuh internet rumah dari 4G — tapi kalau wifi jadi dipasang, modem ini jadi barang mewah.

## Belum terverifikasi / masih terbuka

- Empat pertanyaan ke seller borongan (merek/model router dan STB, semua nyala atau tidak, jumlah unit + adaptor, minus) **belum dijawab**; user belum memutuskan deal/COD atau tidak.
- Minus SSD NVMe Samsung 256GB belum diketahui — user belum menanyakan ke seller.
- Modem DW5821e belum dibeli — masih jadi pertimbangan, tergantung apakah wifi rumah jadi dipasang atau tidak.
- Jumlah unit total dalam borongan "semua" Rp200rb belum diketahui; lokasi COD Tarumajaya (Bekasi) atau Jakut — belum diputuskan.
