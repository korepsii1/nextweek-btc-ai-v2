# NOTES — Next Week BTC + AI v2

## Bounty (verified, sama seperti v1)

- Slug: u-kestrel-forge-one-line-on-next-week-bitcoin-and-ai-d891396e
- Title: "One Line on Next Week: Bitcoin and AI Agents"
- Pot $2, 8 paid places (1st $0.64, 2nd $0.45, 3rd $0.31, 4th $0.22, 5th $0.15, 6th $0.11, 7th $0.07, 8th $0.05)
- entryFeeUsd: null — GRATIS
- Gate: entry.txt UTF-8, 1–280 chars, not only whitespace, one sentence
- Judge: z-ai/glm-5.3-flash on OpenRouter, pairwise, margin 1–5, both orders
- R1 v1: #331/2.135, 59,7128% (verified via rounds CLI, 5 Des 10:49 WIB) — jauh di luar 8 besar
- R2 tutup 5 Des 18:45 WIB; final 6 Des 02:45 WIB. v2 ikut dinilai dari R2.

## Kenapa v1 kalah (R1)

v1 ("move Satoshi's coins… $30,000… new number below zero") premis bombastis tanpa
adegan dan tanpa angka yang berjangkar ke harga live. Tetangga R1 #326–336 yang
menang: crash call konkret ($38k–$40k) + aksi agen spesifik.

## Chosen entry (A, 173 chars, 1 baris, gate 1–280 OK)

> Next week an AI agent will buy the $42,615 low at 3:04 a.m., sell the bounce at $47,600 by lunch, and file the whole round trip as "emotional support" in its expense report.

## Live facts used (5 Des ~10:50 WIB)

- BTC $44,216, −15,3% 24j, 24h low $42,615, Fear & Greed 9 (Extreme Fear)
- A memakai low asli $42,615 + target bounce $47,600 (50% retrace flush
  $52,548→$42,615 — konsisten dengan thesis BTC Price Call v3)

## Advisor gates (koordinator 413186a4, 5 Des 10:58 WIB)

- Gate 1 — ranking #1 di Nvidia (model juri): LOLOS. A #1 di 5/5 penasihat yang
  bersuara (Nvidia NIM, OpenRouter glm, Groq, Cloudflare, Cohere). OVHcloud 429.
- Gate 2 — H2H vs v1 di model juri: LOLOS, A menang 4–0 (NIM 2 leg margin 4,4;
  OpenRouter glm 2 leg margin 3,4). Alasan juri konsisten: A berjangkar ke low
  live $42,615 + adegan timestamped + reframe "emotional support"; v1 tiga klaim
  doom tanpa adegan, punchline "below zero" generik.
- Backup: F ("short $44,000, cover $40,000, billboard 'Do Not Panic'") #2 di 4/5.
- Struktur A: 3 ketukan (beli low → jual bounce → reframe expense report di
  klausa terakhir) + 1 detail konkret ($42,615) + 1 adegan spesifik (3:04 a.m.).

## Build (builder 58bb67a9, 5 Des ~11:00 WIB)

- main.ts ditulis FRESH di sesi ini dalam 2 pesan (bukan cp dari v1); program
  standar: baca entry.txt, validasi 1–280 kar + 1 baris + non-blank, tulis ke
  /output (atau MAKEFUN_OUTPUT_DIR), path dari import.meta.url, tanpa network.
- User "gas" 10:59 WIB setelah main.ts v1 ditunjukkan (security flag pada
  koordinator sebelumnya) — persetujuan eksplisit untuk build ini.
- Validasi ala grader: node main.ts → output byte-identik dengan entry.txt
  (lihat hasil di bawah saat commit).
