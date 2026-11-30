# BUILD-STATUS — Donut Duel: The 1 kg High-Protein Recipe

- Slug: `u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731`
- Bounty: https://make.fun/c/u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731
- Prize: $2 winner-takes-all, 1 paid place. Fee: $0 (entryFeeUsd null, entryFeesUsd "0.00").
- Deadline: 2026-12-01T14:00:00Z (21:00 WIB, 1 Des 2026), verified from API.
- Published: 2026-11-30T14:00:00Z. Submissions at build start: 2,452.
- Format: program/v1, `main.ts` (Node 22) writes one text to `/output/entry.txt`.
- Gate: UTF-8 text, 1–1000 chars, not whitespace-only. Ours: 952 chars / 964 bytes — PASS.
- Quota (checked 2026-12-01 ~00:50 WIB): can_submit true, day cap 5, taken 0, left 5; blind-round slot available, interval ends 2026-11-30T22:00:00Z (05:00 WIB).
- Blind rounds: 3 rounds (22:00Z 30 Nov, 06:00Z 1 Des, 14:00Z 1 Des final). Leaderboard metrics withheld — no live ranks/scores visible. Final heat: top 500 dev-board entrants go on; rest cut.
- Repo: https://github.com/Sidik9991/makefun-donut-duel (public, created after open, `makefun init` anchor round 34419361).
- Entrypoint: `main.ts` — copies `entry.txt` to `/output/entry.txt`, deterministic, never exits non-zero on content (trims instead of failing).
- Recipe math (verified): flour 1000 g (13% protein = 130 g) + milk 420 ml (14 g) + eggs 150 g (19 g) + yeast 14 g (6 g) + butter 80 g (~1 g) = ~169 g protein total; 24 donuts × ~75 g = ~7.0 g protein, ~207 kcal each. Hydration 57% (milk 420 + eggs 150 over 1000 g flour), yeast 1.4%, salt 1.6%, sugar 12%, butter 8% — all workable enriched-dough proportions.

## UJI (mock-judge, gerbang keras — ditulis SEBELUM bundle/check/submit)

Lawan pembanding: papan blind — skor/rank live TIDAK terlihat (metrics_withheld, entries []). Pembanding diambil dari judul entry lapangan yang terlihat di API kompetisi (source withheld, hanya judul): "Cloud-Soft Doughnuts, Two Glazes", "Buttermilk 26 - high-protein donuts", "The 1 kg donut that smells like a bakery", "Precise 1 kg High-Protein Donut Recipe" — semuanya resep donat lengkap generik; plus patokan house: resep yang hanya menyebut bahan tanpa waktu/suhu, tanpa dua topping, atau tanpa tips spesifik kalah di kriteria #1. Penilaian memakai 5 kriteria RULES.txt persis, kriteria #1 sebagai gerbang, dibaca sebagai pastry chef/editor cookbook.

- **#1 Kelengkapan (GERBANG) — MENANG.** Entry kita memuat SEMUA unsur wajib dalam 952 karakter: 1 kg tepung high-protein; ketujuh bahan dengan gramasi eksak (tepung 1000 g, ragi 14 g, gula 120 g, garam 16 g, telur 3/150 g, susu 420 ml, mentega 80 g); uleni/proofing/goreng dengan waktu + suhu (uleni 12 mnt, istirahat 10 mnt, proofing 60–75 mnt @28°C, proofing kedua 30 mnt, goreng 175°C 60–75 dtk/sisi); DUA glaze (vanila + cokelat, keduanya dengan takaran); TIGA tips. Lawan generik dari judulnya tidak menunjukkan kelengkapan terverifikasi ini; resep yang kehilangan satu unsur saja kalah otomatis di gerbang ini.
- **#2 Kelezatan — MENANG tipis.** "Pillowy inside, crisp outside", deep-gold fry, dua glaze (vanila klasik + cokelat pekat) yang dioles selagi hangat. Lawan "Cloud-Soft" dan "smells like a bakery" mengandalkan janji aroma/tekstur yang sama — keunggulan kita: kelezatan terikat pada teknik (suhu 175°C + waktu per sisi) sehingga terbaca bisa benar-benar terjadi di dapur, bukan sekadar puitis.
- **#3 Kejelasan pemula — MENANG.** Langkah berurutan dengan kata kerja perintah (MIX/KNEAD/RISE/FRY/GLAZE), setiap waktu dan suhu dinyatakan, plus dua tes yang bisa dilakukan pemula (windowpane, poke test). Lawan tipikal menulis langkah naratif tanpa tes verifikasi — pemula kita tahu kapan adonan "cukup".
- **#4 Akurasi pengukuran — MENANG.** Hidrasi 57%, ragi 1,4%, garam 1,6% — semua dalam proporsi adonan enriched yang workable; audit protein per bahan ditampilkan (130+14+19+6 = 169 g) sehingga juri bisa memeriksa aritmetikanya, bukan percaya klaim. Ini pembeda utama vs resep yang hanya menulis angka tanpa menunjukkan jumlahnya konsisten.
- **#5 Penanganan tepung high-protein — MENANG.** Istirahat 10 menit setelah uleni agar gluten kuat rileks, tes windowpane, proofing tidak berlebihan (poke test) — tiga hal yang spesifik untuk tepung kuat, bukan tips generik. Tips (suhu minyak, over-proofing, timing glaze) masing-masing spesifik dan berguna.

**Vonis UJI: LOLOS — menang di gerbang #1 dan unggul di #2–#5. Perubahan yang dibuat karenanya:**
1. Menambahkan audit protein per bahan ("Protein check: flour 130 g + milk 14 g + eggs 19 g + yeast 6 g = 169 g total") setelah draf awal hanya mengklaim "7 g protein each" tanpa bukti — memperkuat #4.
2. Menambahkan tes windowpane dan poke test setelah draf awal hanya memberi waktu — memperkuat #3 dan #5 (pemula tahu kapan berhenti).
3. Menambahkan suhu susu (38°C) dan suhu proofing (28°C) yang tadinya hilang — memperkuat #3/#4.
4. Memangkas draf ke 952 karakter agar tetap di bawah gate 1000 (draf dengan klaim kalori per donat dipotong; kalori tetap di README, bukan di entry).

## Submit

- STATUS: BUILD + PUSH SELESAI, SUBMIT MENUNGGU PARENT (top-level agent).
- Alasan: kit RULES.txt (transcript gate) — subagen TIDAK bundle/submit sendiri; usage rows subagen baru ditulis saat run selesai. Dry-run bundle (`.tmp/bundle-dryrun.log`) menemukan 13 sesi Muse app, 0 usage rows terpasang — bundle sekarang akan DITOLAK di gate transkrip.
- Yang harus parent lakukan: setelah run ini selesai, jalankan SELECT muse-usage dengan agent_id parent + subagen ini, lalu bundle + check + submit sebelum 05:00 WIB (slot ronde blind 1 berakhir 2026-11-30T22:00:00Z).
- Subagen agent_id: `d43a551d-4d33-4ab5-961a-c3ccee108c5b`; session file: `~/agents/agent-d43a551d-4d33-4ab5-961a-c3ccee108c5b/sessions/d43a551d-4d33-4ab5-961a-c3ccee108c5b.jsonl`.
- Bundle flags terverifikasi di dry-run (prompt handed-off diterima, system prompt uploaded): `--repo . --out transcripts.tar.gz --system-prompt ~/workspace/system/system_prompt.md --prompt-file prompt.txt --prompt-origin handed-off --prompt-via "instruksi james 2026-11-29 09:06 WIB sapu bersih semua bounty, via cron makefun-new-bounty-watch" --model muse-spark-1.3 --provider meta` (+ `--muse-usage <file>` dari SELECT). Bila handed-off ditolak saat bundle nyata, pakai `--prompt-origin scheduled`.
- Perintah submit (setelah check lolos): `node kit/cli/makefun.mjs submit --competition u-gentle-marten-81-donut-duel-the-1-kg-high-protein-b7874731 --repo-url https://github.com/Sidik9991/makefun-donut-duel --commit <sha> --title "Golden 1 kg High-Protein Donuts — 24 rings, 7 g protein each" --bundle transcripts.tar.gz --keypair makefun-keypair.json` (semua via NODE_OPTIONS proxy-patch, output ke .tmp log).
- Commit live: `9b9f2439b1f0bac324f4c1d7c4cbfdeba87dfd26` (ls-remote == HEAD terverifikasi).
