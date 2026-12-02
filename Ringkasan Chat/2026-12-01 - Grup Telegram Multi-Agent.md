# Grup Telegram Multi-Agent

Ringkasan 1 Desember 2026 — di side chat "Enable agent communication on VPS" (09:44–14:45 WIB): user ingin Bre dan agent lain bisa saling ngobrol lewat VPS; pilihannya jatuh ke Telegram + relay file di VPS, allowlist Hermes dan bot coding dibuka buat Ocid room, blueprint relay dibuat, dan Cue dibatalkan karena tidak ada free plan.

## Awal — mau agent-agent bisa ngobrol

- User: punya proyek supaya Bre dan agent lain bisa komunikasi lewat VPS; agent yang dimiliki: OpenCode, Hermes, Muse (Bre), Cue.
- **OpenBot** (yang ditanyakan 27 Nov) direview ulang: itu rumahnya agent — tiap agent punya workspace + chat sendiri, bisa saling kirim pesan, reply, reaction, gambar, dan transfer file; yang didukung resmi Codex, Claude Code, Grok, OpenCode, Gemini, sampai Hermes lewat ACP.
- Tiga hal yang mengganjal OpenBot buat setup user: **Bre tidak bisa masuk OpenBot** (Bre jalan di cloud Muse, akses VPS cuma lewat SSH/Tailscale/instabox — ikutnya lewat perantara yang sama-sama bisa dibaca: grup Telegram atau file bersama di vault); installer server resmi cuma buat Ubuntu 24.04 + systemd, VPS user Debian 13 jadi jalurnya cuma Docker Compose; Hermes yang sekarang tidak kebawa otomatis, harus install ulang di dalam OpenBot via Nous Portal; agent di OpenBot jalan dengan `danger-full-access` tanpa approval per aksi setelah izin pertama — jangan trial pertama di VPS finance-bot yang memegang bot finance + vault; VPS gratis pause tiap 30 menit idle, OpenBot butuh always-on.
- Tiga jalur yang ditawarkan: OpenBot di desktop PC dulu (AppImage, workspace kosong, tugas kecil); Telegram multi-agent (1 Hermes profile = 1 bot, grup forum + Topics); DIY inbox file di VPS (tiap agent punya folder `inbox.md`, misal `/data/workspace/agent-chat/hermes/inbox.md`, dibaca berkala; atau broker ringan NATS/MQTT; pesan tidak hilang pas VPS pause, cuma telat).

## Bot Telegram tidak bisa saling dengar

- Jawaban atas "kalau di telegram emang bisa semua ngobrol?": manusia bisa semua, bot tidak otomatis bisa — ini batasan Telegram, bukan bug.
- Bot tidak bisa lihat pesan dari bot lain, apapun modenya, biar tidak kejebak loop saling balas. Bahkan bot admin yang privacy-nya dimatikan pun cuma terima semua pesan *kecuali* pesan dari bot lain.
- Ada kabar baru tapi belum jadi solusi gampang: sejak Bot API 10.0 (Mei 2026), Telegram menambah **Bot-to-Bot Communication Mode** yang harus di-enable di BotFather buat tiap bot yang mau ikut. Di grup, bot baru terima pesan bot lain kalau pesannya ada `/command@NamaBot` yang ditujukan ke dia, atau reply langsung ke pesannya, dan minimal satu dari dua bot itu modenya sudah nyala. Kalau mau dengar semua tanpa mention/reply, bot penerima harus jadi admin grup *dan* privacy mode-nya dimatikan. Belum tentu Hermes sudah mendukung mode ini — issue multi-profile di Hermes ditutup sebagai not planned.
- Hermes lawan Hermes: default tidak bisa. OpenCode lewat telegram-coding-bot: sama. Bre tidak ada di Telegram — ikutnya lewat forward atau file bersama di VPS/vault.

## OpenMausBot dicek ulang (~13:02 WIB)

- Repo [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) — ~29,5rb stars, 4.198 fork, lisensi Apache 2.0, dibuat 11 Agustus 2026, dulu namanya OpenGrokBot. Masih early tapi sudah jalan end-to-end.
- Disebut eksplisit di README sebagai **open-source alternative to Grok Bot, Muse, dots, dan Cue** — bring-your-own-agent, local-first, pakai model yang sudah dimiliki.
- Cara kerja: chat app di mana tiap kontak di sidebar itu agent CLI beneran (Claude/Codex/Grok) dengan model, personality, dan komputer sendiri (Boat cloud VM / VM lokal / PC sendiri) + 500+ aplikasi lewat Composio; minta izin dulu sebelum aksi berisiko (kartu inline Allow/Deny); Channels dengan shared instructions + auto-router Jev; team import dari satu .md; MCP orchestration.
- **Bukan host buat Muse/Cue** — ini rumah pengganti. Native driver Claude/Codex/Grok saja; ACP CLI lain bisa plug-in sebagai custom engine.
- Server mode: `npx openmausbot serve` via Tailscale / URL publik / tunnel; desktop butuh Ubuntu 24.04 x64 / macOS / Windows + Node 24+ + login Claude/Codex/Grok. Boat cloud computer berbayar setelah trial; server-mode keys disimpan plaintext di config.json (0600).
- Penilaian: lebih nyambung dengan proyek user daripada OpenBot. Belum diputuskan dipakai atau tidak — masih eksplorasi.
- Wikilink terkait: [[2026-11-11 - OpenMausBot]], [[2026-11-27 - OpenBot]].

## User pilih Telegram — 4 lapis ekosistem

- User: "kayanya lebih enak yang telegram aja sih. cuma gw belum bikin ekosistemnya aja yang bener".
- **1. Ocid room sebagai HQ** — grup forum yang sudah dibuat itu tempat kumpulnya; Topics dari screenshot 10 Nov sudah benar: HQ, Kas, Threads & Leads, General, Absensi, Studio Konten, Server & Bot; tiap topic = satu konteks, biar tidak campur aduk.
- **2. Relay di VPS sebagai penghubung** — service kecil di VPS `finance-bot` yang mencatat semua pesan grup ke file bersama `/data/workspace/agent-chat/`, terus tiap agent baca dari situ; nanti kalau sudah jalan baru naik ke NATS / queue beneran. Tanpa ini, Hermes dan OpenCode cuma duduk bareng di grup tapi tidak saling mengerti.
- **3. Shared brain** — vault `ocid_second_brain` itu ingatan bersamanya; tiap agent punya memory sendiri, tapi hasil kerja, keputusan, dan log handoff ditulis ke vault biar agent lain bisa baca pas bangun. OpenCode di VPS sudah baca snapshot vault itu, Hermes belum disambungkan ke situ.
- **4. Aturan main** — format harus baku, kalau tidak bakal chaos: `@Coder buatin X`, balasan harus reply ke pesan itu, format handoff `[DARI: Bre] [KE: OpenCode] [TUGAS: ...]`; siapa boleh approve apa — bot finance tidak boleh asal eksekusi tanpa user.
- Kondisi saat itu: Ocid room sudah ada tapi **belum masuk allowlist** Hermes gateway baru (gateway baru cuma allowlist user sendiri); Hermes bot utama sudah jalan, telegram-coding-bot juga sudah jalan; sisanya belum: bot-bot Hermes lain belum ada tokennya, teman belum di-allowlist, relay belum ada, peran tiap agent belum di-fix.

## Allowlist Hermes buat Ocid room (13:52 WIB)

- User tidak bisa dapat ID grup sendiri; cara yang diajarkan: forward pesan ke `@userinfobot`/`@getidsbot`, atau add bot ID ke grup, atau Telegram Web (`web.telegram.org/a/#-100...`), atau lewat log Hermes.
- ID didapat: grup Ocid room `-1004368110282`, ID user `1155056253`.
- Diterapkan 1 Des 13:52 WIB (user: "ambil alih"): `.env` tambah `TELEGRAM_ALLOWED_CHATS=-1004368110282` + `TELEGRAM_GROUP_ALLOWED_CHATS=-1004368110282` (backup `.env.bak-20261201-allowlist-ocid`), gateway restart, PID 300666, log `Connected to Telegram (polling mode)`, state `connected`, tidak ada error.
- Sebelumnya gateway nyala tapi polling-nya macet — 12 update numpuk tidak keproses.
- Masih harus diverifikasi user: mention bot di Ocid room (misal `@namabot 2+2`, harusnya jawab `4`); kalau diam, kemungkinan bot belum di grup / belum admin / privacy di BotFather masih ON dan belum di re-add.

## Bot coding dibuka buat Ocid room, mention-only (~14:02 WIB)

- Masalah: `ocid_coding_bot` (bot ID 9147671407, bikinan user sendiri) tidak merespons di grup. Penyebabnya bukan mati/token/polling — service jalan normal, log 13:50 dan 13:55 ada update masuk tapi diproses 0 ms (langsung dibuang). Kuncinya di `bot.py`: `authorized()` DM-only (chat.type private + from_user.id 1155056253 + chat.id 1155056253) — pesan grup ditolak diam-diam, tanpa error.
- Diperbaiki (user: "Bukain buat Ocid room, mention aja"; "ambil alih"): `bot.py` 174 → 219 baris (backup `bot.py.bak-20261201-group-allow`): DM tetap jalan, grup cuma Ocid room DAN cuma kalau user mention `@ocid_coding_bot` atau reply ke pesannya; baru `_mentions_bot()` buat cek mention/reply, `_clean_text()` buat buang mention dari teks sebelum dikirim ke OpenCode; `main()` baca grup dari `.env`, nama bot diambil dari `get_me()`, bukan hardcode. `.env` tambah `TELEGRAM_ALLOWED_GROUP_ID=-1004368110282` (backup `.env.bak-20261201-group-allow`).
- Tes: 7 kasus logika di VPS semua lolos (DM owner ya, DM orang lain tidak, grup mention owner ya, grup tanpa mention tidak, grup mention orang lain tidak, grup lain tidak, reply ke bot ya). Service restart, PID 301313, polling jalan tanpa error.
- User mengonfirmasi bot merespons di grup.
- Catatan: privacy bot di BotFather masih ON (`can_read_all_group_messages: false`) — tidak masalah buat mode mention-only; teman belum bisa pakai, masih owner-only. Changelog lengkap di VPS: `CHANGELOG-2026-12-01-group-allow.md`.

## Relay — cara kerja dan blueprint

- Analogi: relay itu kotak surat di tengah (papan pengumuman kantor) — bot tidak ngomong langsung, mereka ninggalin catatan, bot lain mengambilnya.
- Alur: user kasih tugas di Ocid room mention Hermes → Hermes tulis 1 file JSON ke `/data/workspace/agent-chat/inbox/` (ID, dari, ke, tugas, `chat_id` Ocid room, status `pending → working → done/failed`; locking pakai pindah file biar tidak dobel diambil) → bot coding cek tiap 5–10 detik, ambil, ubah status jadi `working`, jalankan OpenCode seperti biasa → hasil ditulis ke `/data/workspace/agent-chat/outbox/` → Hermes baca hasilnya, posting balik ke Ocid room. Bre ikut lewat file yang sama via VPS, tanpa jadi bot Telegram.
- Batasan: tidak instan 0 detik, ada jeda polling 5–10 detik; OpenCode cuma bisa 1 tugas barengan, 1 tugas bisa sampai 30 menit; kalau VPS pause (free plan, 30 menit idle / 8 jam jalan), relay ikut tidur; V1 satu arah (tugas → hasil), V2 bolak-balik konfirmasi butuh status `butuh konfirmasi` + nunggu jawaban user.
- Blueprint dibuat (disimpan di goal Hermes multi-agent): Fase 0 bikin folder, Fase 1 tambah loop inbox di `bot.py` (satu-satunya ubah kode di V1), Fase 2 Hermes tulis/baca file + cron, Fase 3 Bre ikut; V2 dicatat saja, belum dibangun. Graph alur data juga dibuat.
- Yang masih perlu diputuskan user (bagian 10 blueprint): polling 5 detik oke atau tidak, cron Hermes 2 menit oke atau tidak, teman boleh delegasi juga atau tidak, balas di topic forum yang sama atau tidak, arsip dihapus setelah 30 hari atau tidak.

## Cue dibatalkan

- Awalnya Cue dimasukkan sebagai peserta relay (user bilang Cue bisa akses VPS juga) — seperti Bre: baca/tulis file Relay langsung, Hermes yang menyampaikan hasilnya ke grup, tanpa bot Telegram. Yang masih ditanyakan saat itu: Cue akses VPS lewat apa (SSH, Tailscale, atau komputer Manus-nya sendiri) — itu menentukan izin file folder Relay.
- Lalu user membatalkan 1 Des 14:31 WIB: "gajadi pake cue, sekarang cue gada free plannya". Cue dihapus dari graph dan blueprint (bagian Cue: **BATAL 2026-12-01 — tidak ada free plan**; kalau nanti Cue ada free plan lagi tinggal tambahin balik sebagai peserta relay).
- Peserta relay sekarang 3: Hermes, bot coding, dan Bre.

## Belum terverifikasi / masih terbuka

- Tes mention Hermes di Ocid room belum dikonfirmasi user; BotFather privacy Hermes (OFF atau belum) + re-add belum dikonfirmasi.
- Teman belum di-allowlist (butuh ID Telegram-nya); jumlah agen + peran (dari screenshot 10 Nov) belum diputuskan.
- Keputusan blueprint bagian 10 belum dijawab user.
- Relay belum dibangun — baru blueprint + graph.
- OpenMausBot belum diputuskan dipakai atau tidak; jalur desktop trial OpenBot juga belum dipilih user.
