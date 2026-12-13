# Spesifikasi

## Mode
| Mode | Guest | User login | Level |
|---|---|---|---|
| Human vs Human, satu perangkat (gantian) | Ya | Ya | - |
| Human vs Human, beda perangkat (link/kode room) | Ya | Ya | - |
| Human vs Computer (Stockfish di browser) | Ya | Ya | easy, medium, hard |
| Human vs AI (LLM) | Ya (setting gratis) | Ya (sesuai tier) | easy, medium, hard |

Level = batas kekuatan dan waktu pikir Stockfish; easy sesekali memilih langkah acak yang legal. Angkanya disimpan di config.

## User
- Guest: lolos Turnstile (diverifikasi di server) sebelum masuk game, lalu mendapat session guest.
- Login: Google. Tier `free` atau `paid`; diubah admin atau CLI. Belum ada payment gateway.
- Admin: user pertama di tabel `users` (ditetapkan secara atomik). Guest tidak dihitung.

## Data
- Semua game disimpan di server, termasuk guest, termasuk mode satu perangkat.
- Data guest anonim: tanpa nama, email, atau IP pada record. Token guest (hash) hanya dipakai untuk reconnect dan dihapus saat game selesai. IP untuk rate limit hanya di memori.
- Room aktif bisa dipulihkan dari database setelah server restart.
- Mode lokal tetap bisa jalan saat koneksi putus; langkah disinkronkan saat tersambung lagi.
- Tabel awal: `users`, `sessions`, `games`, `moves`, `ai_settings`, `ai_usage`, `audit_logs`.

## Waktu
- Preset: 3+2, 5+0, 10+0, 15+10.
- Tanpa batas: stopwatch total dan per pemain tetap berjalan.
- Online: clock dihitung server. Lokal: dihitung klien, boleh pause.
- Habis waktu = kalah; remis jika lawan tidak punya materi untuk mat.

## Alur game
- Status: `waiting`, `active`, `finished`, `aborted`, `abandoned`.
- Akhir: checkmate, stalemate, materi kurang, threefold dan 50 langkah (otomatis remis), resign, sepakat remis, timeout, klaim disconnect.
- Resign selalu ada, dengan konfirmasi. Tawar remis hanya HvH.
- Undo: mode lokal, serta vs Computer/AI tanpa batas waktu. Tidak ada di online.
- Rematch: warna ditukar; online perlu persetujuan lawan.
- Disconnect online: tenggang 60 detik, lalu lawan boleh klaim menang atau remis; clock tetap jalan.
- Belum ada langkah dari kedua pihak selama 5 menit: `aborted`. Tanpa aktivitas 24 jam: `abandoned`.

## AI
- Server menjalankan Stockfish (worker pool terbatas) untuk membuat kandidat langkah sesuai level; LLM memilih satu dan boleh memberi komentar singkat sesuai bahasa UI.
- Timeout, error, kuota habis, atau jawaban di luar kandidat: pakai langkah Stockfish dan tandai `fallback`.
- Setting terpisah untuk `free` dan `paid`: aktif/nonaktif, model, timeout, limit per menit, kuota harian, budget harian global.
- Guest memakai setting `free`.
- ID model diambil dari konfigurasi admin, jangan di-hardcode.

## Admin dashboard
- Daftar user: cari, ubah tier, blokir.
- Semua game (guest tampil sebagai "Guest"): filter mode, status, tanggal.
- Replay: autoplay dengan pengatur kecepatan, maju/mundur per langkah, lompat ke langkah, export PGN.
- Setting AI, pemakaian dan fallback AI, audit log.

## CLI
`user create|list|get|update|delete`. `create` memakai email; akun tertaut saat login Google pertama dengan email terverifikasi. Delete menganonimkan game milik user.

## UX
- Mobile dan tablet diutamakan, desktop tetap rapi. Target sentuh minimal 44px.
- Tap-tap dan drag; highlight langkah legal; pilihan promosi; putar papan.
- Bahasa English dan Indonesia; pilihan disimpan.
- Aksesibel: keyboard, kontras cukup.
- Halaman privasi: game disimpan dan dapat dilihat admin; user bisa hapus akun.
