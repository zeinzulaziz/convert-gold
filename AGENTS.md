# AGENTS.md - Convert Gold

## Anti-Slop Rules (minimal)
- Jangan tambahin buzzword: "AI Powered", "Next Gen", "Seamless", dll
- Jangan bikin fake stats/testimonial/avatar/logo tanpa minta
- CTA harus spesifik (bukan "Get Started"/"Learn More")
- Hindari template berulang: "How it works 3 steps", pricing 3 kolom, dll
- Prioritas fungsional: tombol/link harus ada tujuan nyata
- Mobile-first: no horizontal scroll, tap target >=44px
- Kontras teks cukup (hindari grey text on grey)
- Jangan patch file via script (edit source langsung)

## Impeccable Rules (minimal)
- Setiap perubahan UI harus ada alasan singkat ("why")
- Pake spacing/typography konsisten
- Jangan clone UI populer tanpa diminta
- Pertahankan identitas project ini (Premium Fintech / Editorial Finance 2026-11-04: light warm white + muted gold + Inter; dark theme tetap tersedia via toggle)
- Cek console/build + klik elemen penting sebelum bilang "done"

## Project Notes
- Static site (GitHub Pages). Hanya HTML/CSS/JS vanilla.
- Data live: gold price (xaus/mintedmetal), kurs USD/IDR (Frankfurter)
- Data Indonesia (Antam/UBS/Pegadaian) diambil via proxy CORS dari hargaemas.com

## Status & TODO (2026-12-27)
- Aktif, live `https://zeinzulaziz.github.io/convert-gold/`, repo `github.com/zeinzulaziz/convert-gold`.
- Rebrand 2026-11-04 selesai: purity selector 24K/22K/18K/14K, grafik historis (xaus.com, 1M/1Y/5Y/Semua), tombol salin hasil, theme toggle, skeleton/error/empty state. Commit rebrand `25a7ca2` saat itu belum di-push — cek `git status` sebelum lanjut.
- Kejujuran data: UBS = estimasi Antam × 1,018 berlabel; kurs hardcode dihapus; data merek >3 hari dilabeli tanggal + merah. Auto-update bergantung Cloudflare Worker cron + GitHub Action `workflow_dispatch` (bukan `schedule` bawaan Action).
- TODO: T-015 putuskan nasib preset pribadi "Ryker Gold Plan" di produk publik; T-016 positioning/klaim pembeda (pemilik); T-017 pastikan rantai auto-update hidup (data pernah basi 3 minggu).
