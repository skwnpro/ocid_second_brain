# OpenCode Xingchi

Ringkasan 1 Desember 2026 — di side chat "Choose OS for 4GB laptop server" (14:56–17:07 WIB): Xingchi dites di tiga jalur buat Hermes (semuanya mentok), Codex terbukti jalan dengan Xingchi, Claude Code terbukti diblokir grup key-nya, dan overhead token OpenCode/Codex dijelaskan.

## Xingchi di Hermes — dites, belum bisa

- User: "bre cek xingchi gw udah bisa dipake di hermes ga ya? atau via 9router a". Dites tiga-tiganya langsung di VPS, jawabannya: **belum bisa dipakai di Hermes, baik langsung maupun lewat 9Router.**
- **1. Via 9Router — tidak bisa.** Masih kena `403 client_not_allowed`, sama seperti 16 Nov. Xingchi cuma mengizinkan client programming tertentu (OpenCode, Codex, Claude Code, Hermes Agent, dll) — 9Router tidak ada di daftar itu, jadi request ditolak di gerbang.
- **2. Hermes langsung via chat/completions — tidak bisa.** Xingchi sudah mematikan `/v1/chat/completions` sejak 30 Nov. Sekarang harus pakai `/v1/responses`.
- **3. Langsung via /v1/responses — API-nya hidup.** Tes pakai User-Agent "Hermes Agent": HTTP 200, selesai dalam 8,3 detik. Jadi dari sisi Xingchi, Hermes Agent itu client yang diizinkan.
- Mentoknya di Hermes sendiri: Hermes v0.23.1 cuma ngomong pakai chat/completions (dicek kode sumbernya, tidak ada implementasi Responses API). Analoginya: diizinkan masuk ke warungnya, tapi cuma bisa bahasa Indonesia sementara pelayannya sekarang cuma mengerti bahasa Responses.
- **Kesimpulan:** Xingchi tetap jalurnya OpenCode (+ telegram-coding-bot, yang memakai OpenCode CLI). Hermes tetap pakai Gemini via 9Router, itu yang jalan.

## Codex + Xingchi — bisa, sudah jalan di VPS

- User: "Kalo xingchi dipake di codex, claude code, itu gimana caranya?" Hasilnya beda buat dua tool itu — satu jalan, satu mentok, dua-duanya dites langsung.
- Codex ngomongnya pakai Responses API, jadi nyambung dengan Xingchi yang sekarang cuma buka `/v1/responses`. Tes `codex exec` jawab 2+2 = **4**, 3+3 = **6**.
- Settingan di `~/.codex/config.toml`:
  ```toml
  model = "gpt-6.1-sol"
  model_provider = "xingchi"

  [model_providers.xingchi]
  name = "Xingchi"
  base_url = "https://api.xingchiapi.com/v1"
  wire_api = "responses"
  env_key = "XINGCHI_API_KEY"
  requires_openai_auth = false
  ```
- Key sudah auto-load tiap SSH ke VPS (dari `.profile`/`.bashrc` di config OpenCode), jadi di VPS tinggal SSH terus jalankan `codex` saja. One-shot: `codex exec --skip-git-repo-check "pertanyaan lo"`.
- Kalau mau di PC sendiri: install dulu (`npm install -g @openai/codex`), copy config yang sama, terus `export XINGCHI_API_KEY=<key dari dashboard Xingchi lo>`.
- **Codex tidak perlu login ChatGPT/OpenAI sama sekali** (user: "Codex perlu login ga?"). Normalnya Codex memang minta login (akun ChatGPT atau API key OpenAI), tapi config ini mengarahkan Codex ke Xingchi pakai API key biasa: `requires_openai_auth = false` (tidak mencari login OpenAI), `env_key = "XINGCHI_API_KEY"` (cuma baca key Xingchi dari environment variable). Satu-satunya yang bikin dia ngambek kalau key-nya tidak ke-load — errornya jelas: `Missing environment variable: XINGCHI_API_KEY`.
- Catatan: tiap request Codex makan token gede (~12–14 ribu token buat pertanyaan sepele) karena dia mengirim AGENTS.md + konteks penuh. Gratis, tapi jangan kaget kalau kuota grupnya kesedot cepat.

## Claude Code + Xingchi — tidak bisa dengan key sekarang

- Claude Code ngomongnya pakai protokol Anthropic (`/v1/messages`), bukan OpenAI. Xingchi sebenarnya support endpoint itu, tapi **grup key user berdua menolak**: dua-duanya menjawab `permission_error: "This group does not allow /v1/messages dispatch"`.
- Settingan yang *seharusnya* dipakai (biar tahu, tapi jangan diharap jalan):
  ```bash
  export ANTHROPIC_BASE_URL=https://api.xingchiapi.com
  export ANTHROPIC_AUTH_TOKEN=<key Xingchi lo>
  export ANTHROPIC_MODEL=gpt-6.1-sol
  ```
- Satu-satunya jalan buat Claude Code: key dari grup yang mengizinkan `/v1/messages`, atau pakai penerjemah seperti claude-code-router — yang itu belum diverifikasi.
- Ringkasnya: **Codex gas, Claude Code skip dulu.**

## OpenCode makan token besar — bukan setting "max"

- User: "Oiya opencode gw juga ambilnya yang max terus ya? Buset gw tanya sepele aja langsung 25k token angus wkwk".
- Jawabannya: bukan "max" dalam artian setting max_tokens, tapi **overhead tetap** yang dibawa tiap request sama CLI agent seperti OpenCode/Codex: system prompt-nya sendiri sudah gede; definisi semua tools (baca file, edit, bash, dll) ikut kekirim tiap pesan; AGENTS.md + file konteks proyek ikut kebaca; seluruh history chat dikirim ulang tiap tanya; modelnya (gpt-6.1-sol itu model reasoning) mikir dulu sebelum jawab, itu juga makan token.
- Jadi pertanyaan "2+2" yang isinya 10 token, totalnya bengkak jadi ~25 ribu. Chat biasa seperti Hermes tidak begitu — dia cuma kirim pertanyaan saja.
- Cara mengiritnya: tanya sepele jangan pakai OpenCode/Codex — pakai Hermes di Telegram, atau `curl` langsung ke Xingchi (itu cuma makan token pertanyaannya saja). Kalau tetap di OpenCode: mulai session baru tiap ganti topik, `/compact` kalau history sudah panjang, jalankan dari folder kosong biar AGENTS.md + file proyek tidak ke-load, dan pakai model mini (`xingchi2/gpt-4o-mini`) buat tanya ringan. Cek dashboard Xingchi juga — di sana kelihatan rinciannya, berapa yang lari ke prompt, berapa ke reasoning.

## Belum terverifikasi / masih terbuka

- Kecepatan Key 2 (`xingchi2`) belum dibandingkan dengan Key 1.
- claude-code-router sebagai jalan Claude Code belum diverifikasi.
- Hermes tetap di Gemini via 9Router selama belum ada update Hermes yang mendukung Responses API.
