# Perbaikan PSU Mesin Timbang

Ringkasan 3 Desember 2026 — di side chat "Analyze burnt PCB components" (08:16–19:46 WIB): lanjutan perbaikan PSU board FZJTY_V1.4. Q1 sudah dibeli dan tiba, IC1 diambil dari board donor, DB1 dipastikan jebol (D3 + D4 short), dan nilai R15/R16/C9 mulai ketahuan dari board donor. Yang masih kurang tinggal DB1. Lanjutan dari [[2026-12-02 - Perbaikan PSU Mesin Timbang]].

## Sourcing Q1 + IC1 pagi hari

- Shopee sempat dicoba lagi: user memperbaiki captcha dan login sendiri sekitar 08:16, tapi pencariannya looping di bot check terus, jadi sekitar 08:29 user minta berhenti ("Stop bre, kayanya looping karena eror mulu ya").
- Cek ulang Tokopedia jam 08:36–08:43 (read-only, tidak ada yang dibeli): **tidak ada satu toko yang jual Q1 + IC1 sekaligus stok ready.** Pacalaya ada Q1 tapi tidak jual UC3842B sama sekali; Flasthronic ada IC tapi tidak ada STD4NK60Z; JW Store Sawangan ada FQD4N60C padanan tapi tidak ada UC3842B.
- **Harga Q1 ori naik:** STD4NK60ZT4 DPAK di Pacalaya sekarang **Rp47.400** (stok 5), dari Rp22.400 semalam — lebih dari 2x lipat: https://www.tokopedia.com/pacalaya-elektronika/std4nk60zt4-mosfet-n-ch-600v-4a-dpak-original
- Pasangan terpisah yang terverifikasi (2 ongkir ke Karawang, ongkir belum dicek): Q1 ori Rp47.400 + UC3842B SMD SOP-8 di Flasthronic Rp3.200 = **Rp50.600** sebelum ongkir: https://www.tokopedia.com/flashtronic/uc3842-uc3842b-smd-sop8-generic-a753a
- Jalur lebih murah: FQD4N60C 600V 4A TO-252 di JW Store Sawangan **Rp8.000** (stok 11) + IC Rp3.200 = **Rp11.200** sebelum ongkir, hemat sekitar Rp39.400 dari yang ori: https://www.tokopedia.com/jwelectro/fqd4n60c-4n60c-4n60 — catatan: FQD Rp4.850 kemarin itu seller lain (Tokopuwei) yang ada review non-ori; review itu tidak otomatis berlaku buat listing JW ini.
- Peringatan sebelum order: judul Flasthronic UC3842B SOP-8 tapi foto chipnya bertuliskan UC3842AN — chat seller dulu buat pastiin yang dikirim beneran SOP-8 B; Flasthronic ada minimum belanja Rp15.000, jadi satu IC saja tidak sampai. Harga/stok di atas per jam 08:43, bisa berubah — cek lagi di halaman produk sebelum bayar.
- Tiga pilihan yang ditawarkan, belum diputuskan user di chat: (a) Q1 ori Rp47.400 + IC Rp3.200, (b) FQD Rp8.000 + IC Rp3.200, atau (c) tahan dulu / cek Shopee manual nanti.

## Link Shopee + Q1 dibeli dan tiba

- Sekitar 12:46 user mengirim link pendek Shopee (s.shopee.co.id/9fMwGCkTiP), "Ini bisa ya?" — dicek lewat browser, Shopee nge-block lagi pakai captcha, jadi harga, stok, dan spek lengkapnya tidak kebaca. Yang ketahuan dari judulnya: **FQD4N60C 4A 600V**, dikirim dari Kab. Karawang. Jadi: bukan UC3842B (itu MOSFET, bukan IC PWM), bukan STD4NK60Z ori — tapi padanan dengan rating sama. Paketnya belum terverifikasi dari halaman itu; user disarankan cek foto di aplikasi Shopee sendiri (TO-252 = bisa, TO-220 = jangan).
- **Q1 dibeli:** user memesan 3x FQD4N60C dari radioshop1 di Shopee jam 12:46, @Rp5.000, total bayar **Rp16.900**, order **#261203VCXBEHC9**. Email Shopee jam 17:19 bilang order sudah tiba — tapi subjek emailnya bilang "Telah Dikirim", jadi user diminta konfirmasi dulu paket fisiknya benar sudah di tangan.
- Foto FQD yang datang dikonfirmasi sekitar 13:07: padanan STD4NK60Z yang sah, sama-sama 600V 4A N-Channel paket TO-252 / DPAK SMD, kaki dan dudukannya sama di board. Kode 1B09 di bodi cuma lot code, bukan nomor part. Satu beda kecil: Rds(on)-nya FQD sedikit lebih tinggi dari STD, jadi sedikit lebih panas, tapi buat flyback segede ini masih aman — pastiin tab Drain nempel solderannya bagus biar panas kebuang ke board. Sebelum solder, cek pakai multimeter: Gate-Source jangan short, Drain-Source jangan short. Nyala pertama tetap pakai bulb limiter, jangan langsung colok 220V.

## Cara nentuin nilai R15/R16/C9 + board donor

- Sekitar 09:27 user tanya cara nentuin ukuran C9, R15, R16 yang sudah kebakar. Jawabannya: tidak bisa ditebak dari warna gosongnya — caranya cuma dua: bersihin lalu baca sisa kodenya, atau lacak kakinya nyambung ke mana, karena nilai ditentukan fungsinya. Ukur harus **satu kaki diangkat** dari board; bacaan R15 10k dan R16 25M kemarin itu lewat jalur lain (Q1 masih short), bukan nilai aslinya.
- Patokan nilai menurut fungsi: resistor current sense (Source Q1 / pin 3 IC1 ke GND) total biasanya 0,33–1 ohm; snubber RCD (Drain Q1 / primer trafo) 10k–100k; startup (elco primer +310V ke pin 7 IC1) 47k–150k; gate (pin 6 IC1 ke Gate Q1) 10–33 ohm; feedback (pin 2 IC1 / optocoupler) sekitar 10k. Buat C9: filter sense (pin 3 IC1 ke GND) 470pF–1nF; snubber (Drain Q1) 1nF rating 1kV — jangan ganti pakai keramik 50V; decoupling VCC (pin 7 ke GND) 100nF.
- User punya board donor dari mesin lain, layout beda: yang hitam **FZJZB 2021/05/05, desainer sama XXDZ** kayak board FZJTY — jadi patokan utama; yang hijau JINPENGJIDIAN keluarga lain, cadangan saja. Rangkaian primernya mirip (UC3842, trafo kuning, X-cap, choke sama).
- Donor FZJZB pakai 4NK60Z versi DIP (STP, TO-220, dibaut ke heatsink) — silikonnya sama 600V 4A dan urutan kaki Gate-Drain-Source sama, jadi valid sebagai patokan nilai R15/R16/C9 karena PWM-nya sama UC3842. Tapi Q1 donornya tidak bisa langsung dipasang ke board rusak: kakinya beda, harus diakalin pakai kabel + dibaut ke heatsink, dan tab-nya itu Drain yang nyetrum, harus diisolasi. Buat ngetes sementara boleh, buat permanen tetap pakai STD DPAK.
- Dari foto donor hitam: **R15 donor kebaca jelas 223 = 22kΩ**; di sebelahnya C8 kapasitor keramik coklat tanpa marking; di sebelah C8 ada satu resistor lagi **222 = 2,2kΩ**. Peringatan penting: R15 22k di donor **belum tentu** sama fungsinya dengan R15 di board rusak — di board rusak posisinya dekat Q1, di donor posisinya di kanan IC1. Samain lewat jalur, bukan lewat nomor; paling aman malah copot langsung dari donor dan pindahin ke board rusak kalau donornya memang sudah tidak kepakai.

## Pembersihan board + komponen yang lepas

- Sekitar 13:05 user tanya soal board yang jadi putih-putih habis dibersihin pakai IPA — itu aman, putihnya residu flux/rosin yang keangkat IPA tapi tidak kebilas bersih (apalagi kalau IPA 70%, ada airnya 30%). Bukan solder mask ngelupas. Tapi jangan langsung dicolok: sikat ulang pakai IPA 90–99%, keringin total 10–15 menit (angin dingin, jangan panas), dan cek pakai loupe pastiin tidak ada putih tebal yang nyambungin antar kaki IC1 atau antar pad Q1.
- Sekitar 13:14: lapisan yang nempel di Q1 kemungkinan besar **timah soldernya, bukan tembaga board-nya**. Timah warnanya silver mengkilap dan gampang ikut keangkat; tembaga pad warnanya agak kemerahan dan nempel kuat. Buktinya pad masih ada: user bilang pas di board dipasangin timah lagi bisa nempel — kalau pad sudah hilang, yang kelihatan serat fiberglass coklat/putih kasar dan timah tidak mau nempel, cuma menggumpal jadi bola. Kalau ada bagian yang begitu, pad itu keangkat dan nanti harus di-jumper pakai kabel ke jalur sebelahnya.
- Sekitar 13:24: kapasitor keramik biru yang lepas pas ngelepas trafo itu **non-polar, bolak-balik sama** — beda dengan elco hitam yang ada strip minusnya. Pasang kembali ke lubang asalnya dekat trafo T1; jangan ketuker sama kapasitor biru lain di board, walau bentuknya sama nilainya bisa beda. Lepasnya kemungkinan karena solderannya ikut kepanasan / sudah retak dari awal.

## LT1 + DB1: dari "short" sampai vonis

- Sekitar 14:14 user lapor "Lt1 masih short" — itu **normal**, LT1 itu choke alias lilitan kawat, jadi continuity memang harus bunyi. Cara cek yang benar, pas LT1 sudah dilepas dari board: kaki 1–2 satu lilitan (bunyi, sekitar 0,5–2 ohm), kaki 3–4 lilitan satunya, sedangkan 1–3, 1–4, 2–3, 2–4 harus tidak bunyi (open). Kalau semua kaki bunyi nyambung semua, baru itu short beneran. Jangan ukur LT1 pas masih nempel di board, soalnya paralel sama bridge diode, NTC, X-cap, jadi pasti bunyi terus walau LT1 sehat.
- Sekitar 14:24 LT1 sudah dilepas, tapi pad outputnya (bukan yang nyambung X-cap) masih bunyi — itu juga belum tentu short: output LT1 langsung masuk ke **DB1 (bridge DB207S)** dan di belakangnya ada elco primer C2, jadi multimeter itu lagi ngukur lewat dioda + elco. Cek DB1 pakai **mode dioda**, bukan mode bunyi: AC ke + dan AC ke − harus 0,4–0,6V satu arah dan OL sebaliknya; + ke − harus OL dua arah. Kalau ada yang 0,00V / bunyi dua arah, baru itu dioda di dalam DB1 yang short.
- Sekitar 14:31 dibuatkan tabel ukur lengkap 12 baris mode dioda buat DB1 (pin: A = kiri atas, B = kiri bawah, C = kanan atas, D = kanan bawah; elco primer C2 discharge dulu, LT1 dan Q1 sudah lepas). Normal: 4 baris 0,4–0,6V, 8 baris OL. Short: ada yang 0,00V dua arah. Putus: semua 12 baris OL. Plus 2 baris tambahan buat C2 dan pad output LT1.
- Sekitar 15:00 hasil ukur keluar: **A–B, A–D, dan B–D semuanya 0,0V dua arah.** Dipetakan ke pin DB207S (A = AC1, C = +, D = AC2, B = −): **D3 dan D4 short — dua dioda bawah yang nyambung ke kaki −.** A–D bunyi bukan karena ada dioda langsung A–D, tapi karena AC1 dan AC2 dua-duanya sudah short ke B (−), jadi nyambung lewat B. **DB1 harus ganti satu blok, DB207S 2A 1000V** — diodanya tidak bisa diganti satu-satu. Buat mastiin D1/D2 masih hidup atau ikut mati, ukur juga A–C, B–C, C–D: harusnya 0,4–0,6V satu arah, OL sebaliknya.

## Elco: cara cek + hasil ukur C2

- Sekitar 15:10 dijelaskan cara cek elco pakai multimeter: cek visual dulu (atas cembung/mekar, cairan kering, kaki berkarat = rusak); discharge dulu (resistor 10k / lampu pijar beberapa detik, apalagi elco primer C2 yang nyimpen 300V+); mode ohm — angka harus naik pelan sampai OL (ngecas, normal), 0 ohm terus = short, langsung OL dari awal = putus/kering, mentok di angka kecil = bocor; mode capacitance — bandingin sama tulisan di bodi, toleransi normal ±20%; ESR kalau ada alatnya, itu yang paling akurat buat elco kering yang kapasitansinya masih kelihatan normal.
- Sekitar 15:23: **mode capacitance tidak bisa akurat kalau elco masih nempel di board** — dia paralel sama kapasitor, resistor, dioda, dan IC lain, jadi yang kebaca gabungan semuanya (biasanya lebih gede, atau malah error/OL). Wajib angkat satu kaki; buat elco kaki tembus kayak C2, lepas solder satu kaki saja dan tekuk ke atas sudah cukup. Satu-satunya yang bisa dicek tanpa bongkar itu ESR meter, soalnya tegangan tesnya kecil banget jadi dioda tidak nyala.
- Sekitar 16:20 user ukur **elco utama C2 22uF 400V, hasilnya 19uF — masih bagus**, tidak perlu diganti dulu. Toleransi ±20% berarti batas bawah 17,6uF; 19uF cuma turun sekitar 13% dari aslinya, belum kering parah. Jadi C2 **bukan penyebabnya**. Kalau nanti setelah DB1, Q1, IC1 diganti PSU masih tidak mau start atau tegangan goyang, baru curiga ESR-nya — kapasitansi saja tidak menangkap ESR yang sudah naik.

## Substitusi yang dibatasi

- **DB1 diganti DB107S?** (16:06) — dari segi tegangan dan kaki aman, pinout sama, 1000V juga. Yang beda cuma arus: DB207S ori **2A**, DB107S **1A**. Buat ngetes nyala sebentar boleh; buat permanen mepet — pas vibrator nyala / start, arus masuknya gede, bridge 1A bakal lebih panas dan gampang jebol lagi. Tetap pakai **DB207S**, atau naik ke **DB307S / DB407S** (3A / 4A, paket dan pin sama) kalau ada.
- **4N60 diganti 2N60?** (16:09) — tidak aman buat permanen. Sama-sama 600V dan paketnya bisa sama, tapi 2N60 cuma **2A, Rds(on) sekitar 3,5–4 ohm**, lawan 4N60 **4A, Rds(on) sekitar 1,7–2 ohm**. Peak current di flyback ini bisa nyentuh 2A ke atas pas vibrator nyala, jadi 2N60 sudah di ujung banget, gampang jebol lagi. Buat ngetes nyala sebentar tanpa beban boleh; buat dipakai jalan terus jangan. Tetap pakai **4N60**, atau naik ke **7N60** (FQD7N60C, 7A, paket sama) kalau mau lebih adem.

## R15/R16/C9 dari donor + IC1 dari donor

- Sekitar 19:46 user minta dicarikan ukuran C9, R15, R16. Dari zoom foto donor hitam dan board rusak: **R15 donor = 223 = 22kΩ, ukuran SMD 1206**; resistor di sebelah C8 donor = **222 = 2,2kΩ**, juga 1206; **C9 / C8 donor itu kapasitor keramik tan, tidak ada marking** — nilainya tidak bisa dibaca dari bodi, harus diukur. Ukuran fisiknya semua **1206 (3,2 x 1,6mm)** dari pad-nya. R15/R16/C9 di board rusak itu satu kolom dengan R7/R8, di sebelah kanan Q1, antara Drain Q1 dan trafo T1; di donor, kolom yang posisinya sama itu di kanan IC1.
- Buat dapetin nilai pastinya, ukur 3 ini di **board donor**, lepas satu kaki dulu: R15 donor (sudah ketemu 22kΩ), resistor 222 di sebelah C8 (sudah ketemu 2,2kΩ), dan C8 donor — padanan C9 — mode capacitance, lepas total. Kalau C8 kebaca misal 10nF, berarti C9 10nF; jangan tebak, kapasitor keramik 1206 bentuknya sama semua, 1nF dan 100nF tidak bisa dibedain dari luar.
- **R7/R8 di board rusak masih nempel**, di atas C9. Foto macro dari dekat atau ukur lepas satu kaki, kabarin marking / angkanya — mereka sejalur dengan R15/R16, jadi dari situ ketahuan total divider-nya.
- Sekitar 19:45 user bilang **IC1 UC3842 diambil dari PCB lain yang ada** — paling hemat, tidak usah order IC lagi. Tapi pastiin dulu donornya benar sama: marking **UC3842B / UC3842BL**, bukan UC3842 polos, bukan UC3843 / UC3843B (start voltage beda, bisa tidak mau start); paket **SOP-8**, bukan DIP-8; pas ngelepas jangan kepanasan, pin-nya gampang bengkok/putus; pas masang di board rusak perhatiin tanda titik pin 1, jangan kebalik. Kalau donornya dari board FZJZB yang kemarin, IC1-nya juga UC3842, harusnya cocok.

## Status akhir 3 Desember

- **Yang sudah ada:** Q1 3 pcs FQD4N60C (2 cadangan kalau satu gagal pas ngetes), IC1 UC3842B dari donor, C2 elco utama 19uF masih bagus.
- **Yang masih kurang: DB1 saja — gantinya DB207S 2A 1000V satu blok** (DB107S 1A cuma buat ngetes, bukan permanen).
- **Jangan dinyalain dulu.** DB1 masih short (D3/D4 mati), Q1 baru bisa jebol lagi kalau langsung dipasang dan dicolok. Solder Q1 cuma setelah DB1 dan IC1 diganti, dan nyala pertama tetap lewat bulb limiter.
- Keputusan yang masih terbuka (ditawarkan 17:38, belum dijawab user): buat DB1 + IC1 ini, (i) cari di Tokopedia satu toko yang jual DB207S dan UC3842B SOP-8 barengan biar satu ongkir, atau (ii) order pisah (IC di Flasthronic, DB207S di tempat lain)? Catatan: IC1 sekarang sudah diambil dari donor, jadi yang dicari barengan sebenarnya tinggal DB1 — tapi pertanyaan (i)/(ii) itu belum dijawab di chat.
- Yang masih harus diukur user: kapasitansi C8 donor (padanan C9), R7/R8 di board rusak (marking / hasil ukur lepas satu kaki), dan A–C / B–C / C–D buat mastiin D1/D2 DB1 masih hidup atau ikut mati.

## Belum terverifikasi / masih terbuka

- Paket fisik Q1 sudah benar di tangan user atau belum — email Shopee bilang sudah tiba, tapi subjeknya bilang "Telah Dikirim".
- Apakah resistor 222 di donor benar pasangan R16 di board rusak — tergantung lacak jalur, belum dicocokkan (peringatan dari 09:22).
- Apakah D1/D2 DB1 masih hidup — belum diukur.
- Nilai kapasitansi C9 — menunggu ukur C8 donor.
- ESR elco C2 — belum diukur.
- Harga/stok Tokopedia di atas per jam 08:43 tanggal 3 Des — bisa berubah.
- Dari 2 Des, masih terbuka: vibratornya sendiri belum dicek (lepas soket, ukur coil, cek kabel kejepit/terkelupas); rating arus kedua choke (UU10.5 10mH dan 5–8mH) belum terkonfirmasi ke seller; keaslian FQD4N60C murah belum terverifikasi independen.
