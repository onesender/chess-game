# Milestone
Kerjakan berurutan. Setiap milestone selesai jika kriterianya terbukti dan test lulus.

| # | Isi | Kriteria selesai |
|---|---|---|
| M0 | Fondasi: repo, Fiber, Vue, migrasi, config, i18n, CI | Satu binary menyajikan halaman dan `/healthz` |
| M1 | Papan dan HvH satu perangkat, timer dan stopwatch | Semua aturan akhir game benar di mobile dan tablet |
| M2 | vs Computer, 3 level | UI tetap responsif saat engine berpikir |
| M3 | Turnstile, session guest, simpan game | Token palsu ditolak; record guest tanpa data identitas |
| M4 | Google login, admin pertama, riwayat, replay | Hanya satu admin walau dua registrasi bersamaan |
| M5 | CLI CRUD user | Semua perintah punya test |
| M6 | Online room, WebSocket, reconnect | Dua perangkat sinkron; pulih setelah restart |
| M7 | AI kenari.id, tier, kuota, fallback | Simulasi timeout tetap menghasilkan langkah |
| M8 | Admin dashboard | Non-admin mendapat 403 di semua endpoint admin |
| M9 | Hardening, backup SQLite, deploy, dokumentasi | Checklist keamanan lulus; restore backup teruji |
