# Dashboard VPS dan G480

Ringkasan 30 November 2026 — di chat utama (21:14 WIB): user meminta dashboard diubah — beri tombol "Update" beneran buat update metrik, dan hapus tugas update metrik dashboard tiap 5 menit.

## Yang diminta user

- Beri tombol "Update" untuk update metrik dashboard (bukan sekadar baca ulang data lama).
- Hapus tugas update metrik dashboard server tiap 5 menit.

## Yang dikerjakan

- **Tugas polling tiap 5 menit sudah dihapus.** Mulai sekarang tidak ada lagi update otomatis, dan tidak ada lagi laporan "VPS cooldown" / "G480 gelap" yang masuk chat. Status mesin cuma kelihatan di dashboard. Satu run terakhir yang sudah keburu jalan sebelum dihapus akan selesai sendiri, lalu berhenti total.
- **Tombol "Muat ulang" yang lama diganti tombol "Update" beneran.** Sekali tekan, dia menarik metrik fresh langsung dari VPS dan G480, lalu tampilannya ke-refresh. Kalau satu mesin lagi tidak bisa dijangkau, kartunya menunjukkan gagal + data terakhir, yang satunya tetap ke-update.
- Action `update_metrics` diuji langsung: VPS berhasil (snapshot segar 2026-11-30T14:18:47Z tersimpan, status online), G480 gagal dengan error SSH asli "Connection closed by UNKNOWN port 65535" — error tercatat di tabel `machine_update_status` (migrasi 0003), snapshot G480 terakhir (2026-11-16) tidak terhapus, dan dashboard mengembalikan `last_update_attempt_at` + `last_update_error` buat ditampilkan sebagai banner gagal di kartu G480.
- Platform artifact di-upgrade ke v31. Job cron `server-metrics-poll-5min` sudah tidak terdaftar di scheduler (satu-satunya file definisi ada di arsip `~/workspace/cron.d/_archive/`).

## Verifikasi langsung

- Bre mengetes sendiri: tombol Update sudah jadi, VPS ke-update (snapshot baru jam 21:19 WIB), G480 tetap gagal dijangkau seperti biasa, tapi data terakhirnya tidak terhapus dan kartunya menunjukkan banner gagal + jam percobaannya.
- Uji klik tombol di UI audit tidak dilakukan manual — alurnya terverifikasi lewat `invoke_action` pada action yang sama persis dengan yang dipanggil tombol.

## Belum terverifikasi / masih terbuka

- Klik tombol Update di UI oleh user sendiri belum dilakukan — Bre mengetesnya lewat action, bukan klik manual di tampilan.
- G480 tetap tidak bisa dijangkau via SSH (error yang sama seperti biasa) — penyebabnya belum dicari lebih jauh; dashboard sekarang hanya menampilkan banner gagal.
