# OpenCode Xingchi

Ringkasan 30 November 2026 — di chat WhatsApp (11:24 WIB): user minta Bre mengecek OpenCode-nya di VPS karena error.

## Penyebab error

- **Xingchi mematikan endpoint `/v1/chat/completions`.** OpenCode user masih memanggil endpoint itu, jadi tiap request mental dengan error berbahasa Mandarin yang intinya "pakai `/v1/responses`".
- Log menunjukkan sesi user jam 11:23 WIB juga gagal karena ini.
- Xingchi adalah provider proxy gratis pihak ketiga yang dipakai OpenCode di VPS (dua provider: xingchi dan xingchi2, base https://api.xingchiapi.com/v1). Ini bukan pertama kalinya Xingchi bermasalah — sebelumnya 9Router kena 403 `client_not_allowed` dari Xingchi, sementara OpenCode masih jalan.

## Perbaikan yang dilakukan

- Adapter provider di config OpenCode diganti dari `@ai-sdk/openai-compatible` jadi `@ai-sdk/openai` (yang memakai Responses API), untuk kedua provider xingchi dan xingchi2.
- Config lama di-backup dulu (`opencode.json.bak-20261130`).
- Verifikasi langsung: `opencode run` ditanya 2+2 — dijawab "4.", jalan normal.
- Bot Telegram user tidak perlu di-restart, karena dia memanggil opencode fresh tiap ada pesan — jadi ikut kebawa perbaikan tanpa restart.

## Belum terverifikasi / masih terbuka

- User diminta mencoba satu perintah beneran lewat Telegram buat memastikan botnya ikut pulih — belum ada konfirmasi.
