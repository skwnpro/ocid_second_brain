# Perbaikan PSU Mesin Timbang

Ringkasan 5 Desember 2026 — di side chat "Analyze burnt PCB components" (09:05 WIB): lanjutan pencarian R15 22k ukuran 2512 — ternyata tidak ada yang jual eceran, tapi ketemu part number aslinya plus cara dapetinnya. Lanjutan dari [[2026-12-04 - Perbaikan PSU Mesin Timbang]].

## R15 22k 2512 tidak ada eceran — ketemu part number-nya

- Dicek lewat web search sore 4 Desember (tanpa login, tanpa keranjang, tanpa beli): resistor 22k ukuran 2512 **tidak ada yang jual eceran di Tokopedia/Shopee**. Distributor cuma jual rol (minimum 4.000 pcs), tidak kepakai buat satu board.
- Part number yang benar-benar ada buat 22k, 2512, 1W, 5%:
  - **TE Connectivity 352022KJT** — datasheet RS: https://gr.rsdelivers.com/product/te-connectivity/352022kjt/te-connectivity-3520-22-k%CF%89-2512-thick-film-surface/2240452
  - **Panasonic ERJ-1TYJ223U**
- Catatan: 352222KJT itu versi 3W — muat di pad yang sama, headroom lebih besar, tapi cek dulu tinggi 1,1mm-nya tidak menabrak part di sebelahnya.
- Cara dapetinnya: paste salah satu part number itu ke pencarian **di dalam aplikasi** Tokopedia/Shopee (mesin pencari luar tidak mengindeks Tokopedia dengan bagus), atau tanya Rajacell/Flasthronic bisa orderin atau tidak — Rajacell sudah jadi toko R16/C9-nya, jadi kalau mereka bisa, sekalian satu kiriman.

## Fallback eceran yang ada (darurat saja)

- EasyWare resistor 1206 22k (kode 223), 25 pcs Rp2.800: https://store.easyware.id/produk/resistor-smd-1206-5-persen-1k2-27k/
- Tapi 1206 cuma 1/4W, padahal pad R15 yang besar menunjukkan sekitar 1W — rawan panas dan jebol lagi. Buat darurat saja, bukan pengganti sepadan.

## Jangan order dulu — dua hal belum pasti

1. **Ukuran masih 2512 atau 2010** — ukur panjang pad R15 dulu: sekitar 6,4mm itu 2512, sekitar 5,0mm itu 2010.
2. **Nilai 22k itu cuma dari marking 223 di board donor FZJZB, dan layout donor itu beda** — jadi nilainya harus dicocokkan lewat jalur yang ditelusuri, bukan nomor referensinya. Apalagi pengukuran in-circuit R15 di board sendiri tanggal 2 Desember itu 10k — ukur in-circuit memang bisa baca rendah karena jalur paralel, jadi 10k tidak membantah 22k, tapi tetap perlu ukur lepas kaki / konfirmasi jalur sebelum beli 22k.
- Nilai C9 juga masih belum ketahuan (kapasitansi C8 donor belum diukur) — tidak berubah.

## Urutan yang perlu dilakukan

1. Ukur panjang pad R15.
2. Kalau 2512 terkonfirmasi, tanya Rajacell/Flasthronic pakai part number 352022KJT atau ERJ-1TYJ223U.
3. Cuma kalau 2512 tidak ada, baru putuskan soal fallback 1206 dengan risiko watt-nya.

## Yang tidak berubah dari 4 Desember

- Rencana DB1/IC1/R16/C9 dari jawaban jam 15:50 tanggal 4 Desember tidak berubah — IC1 tetap dari donor dan Flasthronic cuma cadangan.
- Daftar keranjang 4 Desember (~Rp23.830, belum ongkir) tetap sama; R15 tidak masuk daftar itu.

## Belum terverifikasi / masih terbuka

- Panjang pad R15: 2512 (~6,4mm) atau 2010 (~5,0mm) — belum diukur user.
- Nilai R15 22k — baru dari marking donor FZJZB yang layout-nya beda; perlu konfirmasi jalur / ukur lepas kaki.
- Nilai kapasitansi C9 — menunggu ukur C8 donor (10nF atau 100nF).
- Apakah Rajacell/Flasthronic bisa orderin part number 352022KJT / ERJ-1TYJ223U — belum ditanya.
- Apakah barang di daftar keranjang 4 Desember sudah benar-benar dimasukkan / dibeli — belum ada konfirmasi dari user.
- Dari 2–4 Des, masih terbuka: vibratornya sendiri belum dicek (lepas soket, ukur coil, cek kabel kejepit/terkelupas); rating arus kedua choke (UU10.5 10mH dan 5–8mH) belum terkonfirmasi ke seller; keaslian FQD4N60C murah belum terverifikasi independen; marking IC1 donor (UC3842B/BL SOP-8 atau bukan) belum dikonfirmasi; D1/D2 DB1 masih hidup atau tidak belum diukur; ESR elco C2 belum diukur.
- Harga/stok di atas per 4–5 Des — bisa berubah.
