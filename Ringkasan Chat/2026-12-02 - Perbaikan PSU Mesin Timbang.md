# Perbaikan PSU Mesin Timbang

Ringkasan 2 Desember 2026 — di side chat "Analyze burnt PCB components" (17:55–20:45 WIB): PSU board mesin auto weighing meledak, dianalisis dari foto + hasil ukur user, lalu dicarikan pengganti komponennya di Tokopedia. Belum ada yang dibeli.

## Board-nya

- PSU buat mesin auto weighing — fungsinya nimbang otomatis sekaligus ngontrol vibrator. Board **FZJTY_V1.4** ini gabungan PSU + kontrol vibrator dalam satu board: ada MCU IC5, heatsink + MOSFET/triac di kiri atas, DIP switch biru SW1 buat setting amplitudo/kekuatan vibrator.
- Alurnya kira-kira: PLN masuk lewat X-cap + choke LT1 → diubah jadi DC buat nyalain MCU sama load cell buat nimbang → MCU yang ngatur kapan vibrator nyala dan seberapa kencang, buat ngedorong produk jatuh ke timbangan sampai berat target.
- Karena itu kalau filter input jebol, mesin mati total — bukan cuma vibrator diam, display/timbangan ikut mati karena otaknya nggak dapat power.
- Gejala: meledak, user langsung cabut. Di balik Q1 ada lelehan timah.

## Identifikasi komponen dari foto

- **Komponen oren dekat soket power (CT1): X-cap / kapasitor X2** — MPX/MKP X2 104K 275V~, alias 0,1uF 275VAC kelas X2, pitch kaki biasanya 15mm. Bodinya masih utuh, kemungkinan korban bukan sumber ledakan. Gantinya harus X2 safety yang sama persis, jangan kapasitor film biasa.
- **Komponen kayak kumparan di sebelahnya: common mode choke LT1** — lilitan tembaga di core ferrite, sudah coklat gosong, isolasi kayak kebakar, antar lilitan kemungkinan short/bocor. Tidak bisa dipakai lagi.
- **Q1 = 4NK60Z** (marking D4NK6 0Z) — MOSFET switching primer, 600V 4A, yang nge-switch trafo kuning T1.
- **IC1 = UC3842B** (terbaca `3842B`) — IC PWM controller current-mode yang ngedrive gate Q1. Pasangan klasik UC3842 + MOSFET 600V.
- **R15/R16 di bawah Q1** menghitam, satu kayak retak — resistor current sense, jalurnya ke pin 3 IC1.
- Elco besar primer sama trafo T1 kelihatan masih aman, nggak kembung/retak.

## Rantai kerusakan (dugaan)

- Lelehan timah di balik Q1 mengunci diagnosa: timah solder baru leleh di atas 183°C, artinya kaki Q1 sempat panas ekstrem dalam waktu singkat — Q1 sumber panas utamanya.
- Dugaan alur: Q1 short Drain-Source → arus dari elco primer (~310V DC) ngalir los lewat Q1 + R15/R16 ke ground → Q1 panas ekstrem, solder kakinya leleh → R15/R16 ikut kebakar → IC1 ikut kena, driver gate-nya jebol → arus balik ke input gede → LT1 kepanasan sampai gosong, X-cap kena imbas.
- Bisa juga kebalikannya: short di sekunder (dioda sekunder/elco output short) yang bikin Q1 kerja overload terus sampai jebol. Makanya jangan cuma ganti LT1 + X-cap.

## Hasil ukur user (19:00 WIB)

- **R16 = 25M ohm** — tidak normal, sudah kayak putus/gosong di dalam.
- **R15 = 10k ohm** — belum bisa divonis; ukurannya tidak bisa dipercaya selama Q1 masih nempel dan short, karena semua jalur di sekitarnya nyambung lewat Q1 yang jebol. Lepas Q1 dulu, ukur ulang dengan satu kaki diangkat.
- **C9 kelihatan kebakar** — langsung ganti, jangan dites lagi; posisinya di area primer Q1 (kemungkinan snubber/kopling), kalau short bisa bikin Q1 baru langsung jebol lagi.
- **Q1 = short** — sudah pasti, biang kerok utama, ganti 4NK60Z.
- **RT1 = short/nyambung — ini NORMAL**, jangan diganti dulu. RT1 itu NTC penahan arus kejut pas pertama nyala, resistansinya memang kecil (~5–10 ohm pas dingin) jadi mode continuity pasti bunyi. Rusak itu kalau retak/pecah/putus.
- **Jalur C1 (X-cap) ke LT1 putus/tembaga ngangkat** — kerusakan paling ribet; jalur kebakar sampai copper-nya ngangkat, artinya arusnya gede banget sampai jalur kayak fuse putus. Tidak bisa cuma disolder ulang: bersihin karbon gosongnya, dikerok, terus dijumper pakai kabel tembaga yang tebalnya sepadan sama jalur aslinya, karena ini jalur AC 220V. Jumper kekecilan bakal kebakar lagi.
- **C41 + C39 bunyi sebentar terus mati — ini juga NORMAL.** Itu elco output; pas dites continuity, multimeter ngisi kapasitornya dulu, makanya bunyi sebentar terus berhenti pas sudah keisi. Kalau beneran short, bunyinya terus-terusan dan resistansi 0 ohm menetap. C39/C41 kemungkinan masih aman.

## Yang wajib ganti vs yang tidak

- **Wajib ganti:** Q1, C9, LT1, X-cap 0,1uF, R16 (dan R15 kalau pas dicek lepas Q1 ternyata melenceng). IC1 UC3842B kemungkinan besar ikut jebol karena gate Q1 short — siap-siap ganti juga.
- **Tidak usah diganti dulu:** RT1 sama C39/C41.
- **Urutan kerja:** lepas Q1 → bersihin jalur C1–LT1 yang putus + jumper → ukur ulang R15/R16 lepas dari board → baru pasang Q1 + IC1 baru.

## Shortlist Tokopedia (dicek 2 Des, 19:15–19:20 WIB)

Semua read-only, tidak ada yang dibeli atau dimasukkan keranjang.

- **MOSFET — STP4NK60ZFP TO-220F, Rp7.400** — Jogjarobotika, Kab. Sleman, stok 38: https://www.tokopedia.com/jogjarobotika/stp4nk60zfp-p4nk60zfp-p4nk60-4nk60-to-220f-n-channel-mosfet — keluarga 4NK60Z 600V 4A, tapi varian FP (fully isolated). **Tidak cocok: Q1 asli di board itu DPAK, kaki TO-220F tidak langsung pas di pad-nya.**
- **IC PWM — UC3842/UC3842B SMD SOP8 generic, Rp3.200** — Flasthronic, Kab. Jombang, stok 96: https://www.tokopedia.com/flashtronic/uc3842-uc3842b-smd-sop8-generic-a753a — judul/deskripsi sudah benar SOP-8 B, tapi **foto utamanya malah menunjukkan chip bermarking UC3842AN — chat seller dulu buat pastiin yang dikirim SOP-8 B**. Minimum order Rp15.000 (boleh campur barang).
- **X-cap — kapasitor MKP X2 104K 275VAC P=15, Rp5.000** — Marconi, Jakarta Barat, stok 1.456: https://www.tokopedia.com/marconi/kapasitor-mkp-x2-104k-275vac-p-15 — cocok persis, lokasi Jakarta memungkinkan Same Day.
- **X-cap alternatif — 0,1uF 275V MKP-X2 Mex/Tenta, Rp2.500** — Audio Parts, Kota Bandung, stok 245: https://www.tokopedia.com/audioparts/0-1uf-275v-mkp-x2-mex-tenta-100nf-104k-0-1uf-safety-capacitor-mex-tenta-p-15mm-1729798937787205104 — foto menunjukkan marking MEX/TENTA MKP X2 0,1uF 275VAC, pitch 15mm; minimum beli 2 pcs.
- **Choke — UU10.5/UF10.5 10mH common mode, Rp18.975** — MRI Electronics, Kota Surabaya, tinggal 8: https://www.tokopedia.com/mri-electronics/choke-inductor-filter-uu10-5-uf10-5-10mh10-13mm-common-mode — ukuran through-hole standar buat input AC flyback ~100W.
- **Choke alternatif — UU10.5/UF10.5 5–8mH, Rp15.150** — MSM Elektronik, Kota Bekasi, stok 188: https://www.tokopedia.com/mssm-elektronik/lilitan-uu10-5-uf10-5-common-mode-choke-inductor-uf10-5-8mh — minimum order Rp15.000 di luar ongkir.
- Catatan: tidak ada MOSFET kedua atau UC3842B kedua yang masuk shortlist (kandidat lain varian FP juga, atau tidak menyebut sufiks B dengan jelas, atau minimum beli 6 pcs dan foto tidak jelas). **Untuk kedua choke, halaman produk tidak menyebut rating arus — konfirmasi rating arusnya ke seller buat flyback ~100W (sekitar 0,5–1A input AC) sebelum order.**

## Cek link pendek + cari DPAK (20:07–20:45 WIB)

- Link pendek user ternyata **STB4NK60ZT4, Rp27.200** — RDD Tech, Kab. Bandung, stok 16: https://www.tokopedia.com/rdd-tech/stb4nk60zt4 — keluarga 4NK60Z yang benar, 600V 4A, tapi paketnya **D2PAK (TO-263), lebih gede dari DPAK asli**, jadi kakinya kemungkinan tidak langsung nempel di pad. Bukan UC3842B, bukan X-cap.
- Pencarian khusus STD4NK60Z DPAK ketemu:
  - **Yang ori persis — STD4NK60ZT4, Rp22.400** — Pacalaya Elektronika, Kab. Bandung, tinggal 5: https://www.tokopedia.com/pacalaya-elektronika/std4nk60zt4-mosfet-n-ch-600v-4a-dpak-original — halaman menyebut part number STD4NK60ZT4, VDS 600V, ID 4A, DPAK/TO-252, marking D4NK6 di foto. Sufiks T4 itu kemasan tape-and-reel dari part yang sama.
  - **Padanan — FQD4N60C, Rp4.850** — toko puwei, Jakarta Utara: https://www.tokopedia.com/tokopuwei/fqd4n60c-fqd-4n60c-4a-600v-n-channel-power-mosfet-to-252-be18 — spek sama 600V 4A TO-252, tapi **ada satu review bilang non-ori**.
  - **Padanan — FQD4N60C, Rp4.900** — ELEKTERONG2, Kab. Jember, minimum beli 2: https://www.tokopedia.com/elekterong/fqd4n60c-4n60c-4n60-sot-252-4a-600v-to-252-new-original-mantaff
  - **Padanan — FQD4N60C, Rp5.500** — Toko Mojave, Kab. Bandung, stok 77: https://www.tokopedia.com/mojave/fqd4n60c-4n60-4a-600v-to-252-fet-1730156024413652801
  - **Padanan arus lebih besar — FQD7N60C (600V 7A), Rp9.600** — LED Pekanbaru, minimum beli 2: https://www.tokopedia.com/ledpekanbaru/original-mosfet-fqd7n60c-fqd7n60-7n60c-7n60-to-252-smd-to252-ori-on — halaman tidak mencetak "600V 7A" di deskripsi, jadi konfirmasi datasheet dulu sebelum substitusi, dan cek Rds(on) + gate charge terhadap STD4NK60Z asli, seperti semua padanan lain.
- Yang disingkirkan dengan alasan: STB4NK60ZT4 (D2PAK/TO-263), STP/STD4NK60ZFP (TO-220FP, bukan DPAK), STD3NK60Z (di bawah 4A), JCS4N60F (tampilan TO-220F), satu listing generik "MOSFET 4N60" yang foto/deskripsinya tidak memverifikasi paket DPAK/TO-252.

## Belum terverifikasi / masih terbuka

- Vibratornya sendiri belum dicek: sebelum board diperbaiki/diganti, lepas soket vibrator, ukur coil-nya (harus ada resistansi, tidak 0 short, tidak short ke bodi mesin) dan cek kabelnya ada yang kejepit/terkelupas nempel bodi atau tidak. Vibrator itu beban induktif — tiap mati dia nendang balik tegangan ke board, dan kalau coil-nya short, arus baliknya yang kena duluan ya filter input itu lagi. Tes board sendirian tanpa vibrator, pakai lampu pijar seri sebagai pengaman.
- Apakah IC1 benar-benar jebol — baru dugaan dari Q1 short, belum diukur.
- Rating arus kedua choke belum terkonfirmasi ke seller.
- Keaslian FQD4N60C murah belum terverifikasi independen.
- User belum memutuskan beli yang ori Rp22.400 atau padanan Rp4.850 — tidak ada pembelian.
