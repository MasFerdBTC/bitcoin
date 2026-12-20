# MasferdBTC MarketCap — Rumah Bitcoin Live (`v1.0 ETERNAL`)

Dashboard satu halaman (*single-file HTML*) khusus **Bitcoin** yang dirancang ringan, cepat, tanpa *build step*, tanpa API key, dan **tanpa data buatan**. Semua metrik dimuat langsung dari sumber publik gratis dan disimpan sementara hanya dari respons asli (`localStorage`).

## Prinsip Utama

- **100% Bitcoin Only** — Tanpa *watchlist* altcoin, Audio Deck, terminal CLI, miner/SHA-256d, kalkulator mining, atau planner R:R/TP.
- **Zero Fake Data** — Tidak ada `Math.random()`, nilai kurs statis, atau riwayat simulasi. Jika data belum tiba atau gagal dimuat, antarmuka hanya menampilkan `Memuat...`, `Tidak tersedia`, atau `Cache` (dari respons asli sebelumnya).
- **Salin Cepat untuk Posting X** — Tombol 1-klik **Salin Judul** dan **Salin Ringkasan** langsung dengan notifikasi *toast*, tanpa kotak tweet *inline*.
- **Tema Asli & Dua Mode** — Mode gelap `#070707` beraksen `#f7931a` (CRT/grid halus, *corner brackets*, **Satoshi Orbital Core**) dan mode terang *2009 Bitcoin Whitepaper Parchment* (`#f6f3ed`).

## Fitur (14 Panel • 4 Tab Navigasi)

- **Semua** — Ringkasan penuh seluruh modul dalam satu halaman.
- **Pasar & Grafik** — Harga spot USD/IDR, Market Cap, FDV, Volume 24J, Dominansi BTC global, grafik historis interaktif (`Chart.js`, skala Linear/Log, SMA/EMA), sentimen *Fear & Greed*, serta **Order Book / Depth**.
- **On-Chain** — Usia jaringan sejak Blok Genesis (`03 Jan 2009`), progres & *epoch* Halving berbasis matematika protokol (`blockHeight % 210000`), daftar blok terbaru, estimasi biaya transaksi (`sat/vB`), mempool, *hashrate*, dan Lightning Network.
- **Portofolio & Alat** — Jurnal DCA lokal (mulai kosong, disimpan di browser), alarm harga lokal, konverter BTC/Sats/USD/IDR, serta cek saldo alamat BTC *on-chain*.

## Sumber Data Multi-API (Gratis & Tanpa API Key)

Setiap *feed* berjalan secara independen (*streaming fetch*) sehingga panel yang lebih cepat langsung tampil tanpa menunggu panel lain.

| Data | Jalur Utama & Cadangan Otomatis |
| :--- | :--- |
| **Spot & Market Cap** | CoinGecko → CoinPaprika → Coinbase → CoinLore |
| **Dominansi BTC** | CoinGecko → CoinPaprika → CoinLore (cache 5 menit) |
| **Grafik Historis** | CoinGecko → CryptoCompare (`histohour` / `histoday`, cache 5 menit) |
| **On-Chain & Mempool** | Mempool.space (`Promise.allSettled`) → Blockstream Esplora |
| **Sentimen Pasar** | Alternative.me Fear & Greed Index |
| **Order Book** | Balapan paralel `Promise.any`: Hyperliquid DEX (REST & WS), Bitstamp (WS v2 & REST), Gemini, Indodax (`BTC/IDR` dengan kurs *live*), Coinbase Exchange, Kraken, OKX, dan Binance |

## Peningkatan `v1.0 ETERNAL`

- **Hemat Kuota & Tahan 24/7** — `visibilitychange` otomatis menjeda *auto-refresh* saat tab tidak aktif dan menyegarkan data saat kembali.
- **Deteksi Offline / Online** — Indikator langsung berubah menjadi `Offline` saat koneksi terputus dan menyambung ulang otomatis ketika jaringan pulih.
- **Sanitasi & Guard** — Helper `esc()` mengamankan output HTML dinamis (log, error, jurnal DCA), ditambah *global handler* `unhandledrejection`.
- **Aksesibilitas & Metadata** — `aria-live="polite"` pada *toast*, `meta description`, `color-scheme`, sinkronisasi dinamis `theme-color`, serta favicon SVG `₿` internal tanpa aset eksternal.
- **Pemulihan Cepat Order Book** — Tombol **↻ Coba Muat Ulang Order Book** muncul langsung di panel jika semua jalur WS/REST terblokir jaringan atau CORS.

## Pintasan Keyboard

| Tombol | Fungsi |
| :--- | :--- |
| `R` | Segarkan semua data *live* |
| `T` | Ganti tema Gelap / *2009 Whitepaper Parchment* |
| `Esc` | Tutup modal yang sedang terbuka |

*(Pintasan nonaktif otomatis saat kursor berada di kolom input, textarea, atau select.)*

## Cara Menjalankan & Deploy

1. **Lokal:** Simpan file sebagai `index.html` lalu buka langsung di browser modern (Chrome, Firefox, Edge, Safari).
2. **GitHub Pages / Cloudflare Pages:** Unggah `index.html` dan `README.md` ke repositori atau proyek statis—tidak memerlukan Node.js, *bundler*, atau variabel lingkungan (*environment variables*).

## Catatan Jaringan & Order Book

- Sebagian bursa tersentralisasi (*centralized exchange*) dapat diblokir oleh ISP atau kebijakan CORS browser. Aplikasi ini sudah menggabungkan **Hyperliquid DEX** serta **WebSocket (`wss://`)** untuk meminimalkan blokir.
- Jika dibuka di dalam *iframe* pratinjau yang membatasi koneksi keluar, jalankan `index.html` langsung di tab browser biasa atau dari domain statis Anda sendiri.

## Privasi & Penyimpanan

Semua catatan jurnal DCA, alarm harga, preferensi tampilan, dan *cache* sementara tersimpan **100% di browser pengguna (`localStorage`)**. Tidak ada server *backend*, pelacakan, atau pengiriman data pribadi ke pihak ketiga.
