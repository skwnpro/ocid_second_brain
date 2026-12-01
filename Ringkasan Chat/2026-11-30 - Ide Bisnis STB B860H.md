# Ide Bisnis STB B860H

Ringkasan 30 November 2026 — di chat utama (15:31 WIB): user mengirim tiga dokumen riset bisnis dan meminta Bre mempelajari ketiganya lalu mencari celahnya tiap ide, mode devil's advocate.

## Tiga ide yang dikirim

- **SmartSign** — digital signage berbasis STB B860H buat warung/coffee shop, jual putus Rp399rb (`SmartSign_Product_Discovery_Summary.md`).
- **Kasir QR coffee shop** — order + bayar QRIS lewat QR di meja, STB jadi print server + dashboard (`kasir-qr-coffee-shop-ringkasan.md`).
- **Retro Gamebox + controller ESP32** — STB B860H jadi konsol retro (Batocera/EmuELEC) dengan diferensiasi pistol Light Gun IR dan pedang motion berbasis ESP32, target harga Rp850rb–1,15jt (`riset_blueprint_bisnis_retro_gamebox_custom_zte_b860h.md`).

## SmartSign — kompetitor terbesarnya flashdisk

- **Celah paling gede: kompetitor terbesar bukan Layarva atau SuperApps — tapi flashdisk.** Warung dan coffee shop sudah bisa colok flashdisk ke TV, foto menu muter sendiri, biaya Rp0. Atau Chromecast/Fire Stick Rp200 ribuan + aplikasi gratis. Produk ini harus mengalahkan "gratis dan sudah jalan", bukan mengalahkan SaaS signage lain — dokumennya tidak pernah menghitung ini.
- **Jual putus Rp399rb itu jebakan.** Kalau CMS-nya pakai pihak ketiga (Xibo cloud, Screenly, dll.), ada biaya langganan yang jalan terus. Kalau biaya bulanannya nempel ke pelanggan, total biayanya jadi lebih mahal dari Layarva free tier di Smart TV dia sendiri. Kalau nempel ke user, margin hardware Rp130–220rb/unit habis dalam 2–3 bulan. Model bisnisnya belum ketemu — dokumennya sendiri mengaku di poin 15.
- **Lotre hardware.** B860H itu ada V1/V2/V5, S905X vs S905X2, RAM 1 vs 2GB, WiFi chipset beda-beda. Satu unit lolos uji bukan bukti batch berikutnya lolos — tiap batch = QC ulang. Yang paling kritis: Armbian di S905X itu decoding videonya sering tidak pakai akselerasi hardware — video 1080p bisa patah-patah. Ini risiko struktural, bukan "item test".
- **Support bakal makan margin.** Pelanggan UMKM non-teknis + WiFi provisioning yang AP mode-nya saja belum tentu didukung chipset RTL8189FS. Satu kali kunjungan support atau satu jam troubleshooting di WhatsApp, profit 3–5 unit langsung hilang.
- **"Hemat biaya cetak" itu matematikanya lemah.** Menu warung gantinya tidak tiap minggu; cetak menu Rp20–50rb tahan berbulan-bulan. Payback period perangkat Rp399rb + langganan vs cetak itu tahunan, bukan bulanan — alasan belinya tipis.

## Kasir QR — paling solid logikanya, tapi QRIS-nya yang bermasalah

- **Celah paling gede: verifikasi merchant QRIS.** QRIS dinamis level 2 butuh akun gateway atas nama kafe, dan itu butuh NIB, NPWP, rekening bisnis. Kebanyakan coffee shop kecil itu informal — tidak punya NIB. Kalau kafe tidak lolos KYC gateway, level 2 mati dan jatuhnya ke level 3 (hybrid, konfirmasi manual) — nilai otomasinya hilang separuh. Ini bukan masalah teknis, ini masalah dokumen kafe. Dan belum ada satu kafe pun yang ditanya bersedia apa tidak.
- **Tidak bersaing lawan kertas — bersaing lawan Moka, Majoo, Pawoon.** Mereka sudah punya QR order + QRIS + printer + stok + laporan + tim support. Menang di "tanpa langganan", tapi artinya user menanggung server + support selamanya dari biaya sekali bayar — itu jebakan kerja bakti, bukan model bisnis.
- **STB-nya sendiri tidak penting di ide ini.** Peran B860H cuma print server + dashboard bar — itu bisa dikerjakan ESP32 Rp150rb atau Raspberry Pi, malah lebih cocok ESP32 (tidak ada eMMC yang aus, tidak ada OS yang perlu diurus). Jadi "berbasis STB"-nya dipaksakan; nilai idenya ada di software, bukan di hardware.
- **Skala kecil tidak butuh ini, skala besar sudah diambil orang.** Coffee shop 5–10 meja: pelayan adalah sistemnya, dan dia gratis (sudah digaji). Friction scan QR → buka browser → checkout → buka e-wallet → bayar itu lebih ribet dari "mas, kopi susu satu". Pain-nya baru kerasa di resto gede atau food court — dan di sana incumbent sudah kuat.
- **User jadi on-call.** Kafe buka sampai malam; printer macet jam 19:00 hari Sabtu, yang ditelepon ya user. Langganan Rp50–75rb/bulan per klien tidak menutup jadi teknisi siaga.

## Retro Gamebox — paling seru, paling banyak lubang

- **Celah paling gede: ROM bajakan itu BUKAN footnote — itu produknya.** Di tabel HPP tertulis MicroSD "sudah terisi OS & kurasi ROM pilihan". Tanpa ROM, kotaknya cuma emulator kosong — tidak ada yang bayar Rp850rb buat itu. Jadi yang dijual itu pada dasarnya game bajakan dalam kemasan. Marketplace (Tokopedia/Shopee) rutin takedown listing seperti ini, dan klaim "legal" di dokumen tidak menahan apa-apa. Risiko ini ditaruh di catatan kaki padahal dia fondasi bisnisnya.
- **HPP-nya kemungkinan ngaco.** Kamera IR DFRobot yang asli itu $15–25 (Rp250–400rb) per unit. Opsi "kanibal kamera Wiimote" artinya mencari Wiimote bekas satu-satu, membongkar, menyolder — supply tidak konsisten dan ada ongkos kerja. Casing 3D print pistol itu berjam-jam print + filament + gagal print — Rp65rb buat casing + finishing itu fantasi buat batch kecil. Belum dihitung: fee marketplace 5–10%, packing, retur, garansi, MicroSD rusak. HPP riil kemungkinan Rp500–650rb buat paket 1 kontroler, bukan Rp380rb — margin 55% itu di atas kertas saja.
- **Light gun-nya belum terbukti — dan itu satu-satunya diferensiasi.** Game PS1 seperti Time Crisis/House of the Dead aslinya pakai GunCon CRT, bukan mouse. Emulator bisa mapping mouse jadi gun, tapi rantai latensinya panjang: kamera IR → BLE → emulator → TV yang input lag-nya 50–100ms kalau game mode mati. Kalau tembakan kerasa tidak nempel, produknya gagal di demo pertama. "Kompatibilitas native yang tinggi" di dokumen itu klaim optimis, bukan hasil uji. Dan kalau pistolnya tidak akurat, user tidak punya produk — cuma punya Game Stick Rp699rb yang kalah spek dari X2 Ultra (RAM 2GB, chipset lebih baru) di harga Rp850rb.
- **"Blue ocean Rp850rb–1,15jt" itu bisa jadi bukan peluang, tapi kuburan.** Celah harga sering ada karena demand-nya tipis, bukan karena tidak ada yang kepikiran. Di bawah Rp450rb pasarnya ramai; di atas Rp4jt ada enthusiast. Di tengah: siapa pembeli Rp1jt-nya? Orang nostalgia 30–45 tahun yang bisa beli PS2 bekas + GunCon ori lebih murah, atau main di PC. Data Frog Y2 Fit Rp499rb juga sudah memberi motion controller + game — diferensiasi "motion" sudah dicover separuh harga.
- **Pistol mainan bentuk asli.** Bentuk pistol hitam realistis + baterai 18650 + solenoid di dalam casing print 3D, dijual ke orang asing. Risiko baterai, risiko anak kecil, risiko masalah sama aparat karena bentuknya — tidak disinggung sama sekali di dokumen.
- Positioning dokumen: hindari red ocean Rp200–450rb (Game Stick M8 Rp180–499rb, STB retro Rp300–450rb), kuasai blue ocean Rp850rb–1,15jt dengan pengalaman Light Gun/Motion Sword ala konsol arcade premium (benchmark Retro Shooter RS3/RS4 Rp4,3–5,5jt impor). Rencana aksi dokumen: flashing Batocera/EmuELEC, R&D purwarupa pistol IR, desain casing, lalu video demo Time Crisis di TikTok/Reels/Marketplace sebagai validasi pre-order.

## Celah yang sama di ketiganya

- **Satu platform, tiga taruhan.** Semuanya bergantung ke B860H bekas — stok tidak pasti, revisi lotre, RAM 1GB, eMMC aus, tanpa garansi. User sendiri di hari yang sama mengalami: 3 unit B860H incarannya sudah laku duluan — supply-nya saja rebutan.
- **Marginnya ada di barang yang paling gampang ditiru.** Siapa saja bisa beli B860H Rp100–150rb dan flash software open-source yang sama. Moat-nya cuma packaging + support — itu bisnis jasa, bukan produk, dan jasa tidak scale tanpa orang.
- **Nol validasi di ketiganya.** Nol pelanggan bayar, nol pre-order, nol wawancara dengan angka. Semua dokumen ini kertas — bedanya cuma seberapa tebal kertasnya.
- **Nol recurring revenue yang sehat.** SmartSign: langganan belum jelas siapa bayar. Kasir: langganan kecil vs support besar. Gamebox: sekali jual, lalu cari pembeli baru terus — biaya marketing tidak dihitung di mana-mana.

## Verdict Bre

- Ranking dari yang paling layak divalidasi dulu: **kasir QR > SmartSign > gamebox**. Kasir paling dekat sama uang berulang dan masalahnya nyata, asal ada kafe pilot + merchant QRIS-nya beres. Gamebox paling seru tapi paling banyak asumsi yang belum terbukti — dan satu-satunya pembedanya (pistol IR) adalah hal yang paling berisiko.
- Tapi sebelum memilih: user tidak bisa menjalankan tiga-tiganya — dia sendiri yang minta satu proyek sampai jadi. Validasi termurah buat masing-masing yang disarankan Bre: kasir — datangi 1 coffee shop, tanya punya NIB tidak, mau tidak QRIS-nya atas nama kafe, mau tidak bayar Rp50rb/bulan (kalau jawabannya tidak, ide ini mati sebelum ngoding); SmartSign — tawarkan ke 3 warung/coffee shop "menu di TV, Rp399rb sekali bayar", lihat ada yang mengeluarkan dompet atau cuma bilang "menarik"; gamebox — rakit dulu SATU pistol purwarupa, main Time Crisis di TV, rekam (kalau aim-nya tidak nempel, berhenti di situ, tidak usah menghitung HPP dulu).

## Belum terverifikasi / masih terbuka

- User belum memilih ide mana yang divalidasi dulu; tawaran Bre buat menyusun pertanyaan validasi buat salah satu ide belum dijawab.
- Semua angka HPP/margin di dokumen adalah estimasi penulis dokumen, bukan harga yang sudah diuji — terutama HPP gamebox yang menurut Bre kemungkinan meleset.
- Nyambung: [[2026-11-30 - Belanja Hardware Marketplace]] (B860H incaran sudah laku di hari yang sama).
