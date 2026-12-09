# Warung Kopi Simulator ☕

Game manajemen warung kopi — standalone, main dari browser HP atau desktop.
Bukan entry OpenGame Game Jam (kedua slot jam sudah dipakai LUMEN ABYSS + THE LAST DUSK).

**Main:** https://syahruali24.github.io/warung-kopi-playtest/

## Cara main

1. Pelanggan datang dan memesan — **ketuk pelanggan** untuk ambil pesanannya.
2. Di tab **Pesanan**, ketuk **Seduh** (butuh stok + kompor kosong).
3. Kalau sudah jadi, ketuk **Sajikan** sebelum kesabaran pelanggan habis.
   Sajikan cepat = tip besar!
4. Beli stok di tab **Belanja**, beli kursi / kompor / dekorasi di tab **Upgrade**.
5. Capai target omzet setiap hari untuk naik level dan buka menu baru (Es Kopi di level 2).
6. Game over kalau modal habis atau reputasi anjlok ke 0.

## Menu

| Menu | Harga | Stok |
|---|---|---|
| Kopi Tubruk ☕ | Rp 150 | kopi, gula, gelas, gas |
| Kopi Susu 🥛 | Rp 220 | kopi, gula, susu, gelas, gas |
| Teh Manis 🍵 | Rp 100 | gula, gelas, gas |
| Pisang Goreng 🍌 | Rp 130 | gas (buka di Upgrade) |
| Es Kopi 🧋 | Rp 250 | kopi, gula, susu, gelas (terbuka level 2) |

## Teknis

- Satu file `index.html` statis (CSS + JS inline), tanpa dependensi eksternal, tanpa login/iklan.
- Suara prosedural WebAudio (bisa di-mute). Rekor terbaik tersimpan di localStorage.
- Playtest: `tests/desktop-test.cjs` + `tests/touch-test.cjs` (Playwright + Chrome headless).
  Hasil terakhir: desktop 3 hari, level 3, 21 pelanggan dilayani, 0 console error, 0 failed request;
  touch (390×844) hari 1 selesai, 8 pelanggan, 0 console error, 0 failed request.
- Mirror: GitHub Pages via GitHub Contents API (`tests/push-mirror-wks.cjs`), tanpa rsync ke clone.
