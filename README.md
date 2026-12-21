# MasferdBTC MarketCap — Rumah Bitcoin

Dashboard single-page (`index.html`) khusus Bitcoin tanpa server dan **nol data buatan**. Seluruh metrik diambil langsung dari API publik gratis (*read-only*, tanpa API key) dengan dukungan *cache* lokal, *fallback* multi-penyedia, dan antarmuka responsif di desktop, tablet, maupun ponsel.

## Fitur Utama

- **Harga Spot & Ringkasan Global:** BTC/USD, BTC/IDR, perubahan 24 jam, Market Cap, FDV (21M), Volume 24 jam, rentang 24 jam, All-Time High (ATH), Dominansi BTC, dan Fear & Greed Index (skor + tren 7 hari).
- **Moscow Time:** Perhitungan langsung *satoshis per $1 USD* dan *satoshis per Rp10.000* di ticker, hero, konverter, ringkasan teks, serta kartu snapshot X.
- **Grafik Interaktif (`Chart.js`):** Mode Harga / Market Cap, skala Linear / Log, rentang 24J–1TH, indikator SMA-7, EMA-12, RSI (14), serta ekspor CSV grafik.
- **Order Book Live (Ramah CORS):** Fallback berurutan (berhenti di sumber pertama yang berhasil) agar hemat kuota dan minim error konsol: `Coinbase → Hyperliquid → OKX → Bybit → Binance → Kraken → Bitstamp → Gemini`.
- **On-Chain & Jaringan:** Suplai beredar, progres Epoch Halving, umur jaringan (Genesis 03 Jan 2009), kurva emisi 2009–2140 (matematika protokol), Hashrate 30h, kapasitas Lightning, antrean Mempool, biaya transaksi (`sat/vB`), progres difficulty retarget, blok terbaru, dan pemeriksa saldo alamat wallet (`bc1...`, `1...`, `3...`).
- **Kartu Snapshot X (`↓ Kartu X (PNG)`):** Merender gambar **1200×675 (16:9)** sesuai tema aktif (*Obsidian Dark* / *Whitepaper Parchment Light*) berisi harga spot, 24J, Market Cap, Dominansi, Fear & Greed, Blok terakhir, dan Moscow Time ($1 USD & Rp10.000).
- **Alat Lokal (`localStorage`):** Konverter BTC ↔ Sats ↔ USD ↔ IDR (+ estimasi biaya 140 vByte), kalkulator paritas emas, alarm target harga, ekspor/impor backup JSON tervalidasi, serta **Jurnal DCA kronologis** (*oldest-first*) untuk Average Entry, Unrealized PnL, Realized PnL, dan ekspor CSV.
- **Stabilitas API & UX:** Indikator status koneksi & kesegaran/data basi, *auto-cooldown* saat HTTP `429`/`503`, banner pemulihan cache, tema gelap/terang, pratinjau format X, ekspor JSON snapshot, dan tombol mengambang **Kembali ke Atas**.

## Cara Menjalankan

1. Unduh atau simpan file `index.html`.
2. Buka langsung di browser modern (Chrome, Firefox, Edge, Safari) atau deploy sebagai situs statis di GitHub Pages, Vercel, maupun Netlify.
3. Tidak perlu `npm install`, build step, atau backend.

## Pintasan Keyboard

| Tombol | Fungsi |
| :--- | :--- |
| `R` | Segarkan semua data API |
| `T` | Ganti tema Gelap / Terang |
| `C` | Ganti mata uang USD / IDR |
| `Esc` | Tutup modal pratinjau |

## Sumber Data Publik (Tanpa API Key)

Seluruh data bersifat *read-only* dengan atribusi resmi di footer dashboard:

- **Spot & Global:** [CoinGecko](https://www.coingecko.com/en/api), [CoinPaprika](https://api.coinpaprika.com/), [Coinbase](https://docs.cdp.coinbase.com/), [CoinLore](https://www.coinlore.com/cryptocurrency-data-api), [CryptoCompare](https://min-api.cryptocompare.com/), [Kraken](https://docs.kraken.com/api/)
- **Order Book:** [Coinbase](https://docs.cdp.coinbase.com/), [Hyperliquid](https://hyperliquid.gitbook.io/hyperliquid-docs/for-developers/api), [OKX](https://www.okx.com/docs-v5/en/), [Bybit](https://bybit-exchange.github.io/docs/v5/intro), [Binance](https://developers.binance.com/), [Kraken](https://docs.kraken.com/api/), [Bitstamp](https://www.bitstamp.net/api/), [Gemini](https://docs.gemini.com/rest-api/)
- **On-Chain & Mempool:** [Mempool.space](https://mempool.space/docs/api), [Blockstream](https://github.com/Blockstream/esplora/blob/master/API.md)
- **Sentimen:** [Alternative.me](https://alternative.me/crypto/fear-and-greed-index/)

> **Catatan:** Endpoint Indodax tidak digunakan untuk pemanggilan order book langsung dari browser karena tidak menyertakan header CORS (`Access-Control-Allow-Origin`).

## Penyimpanan Data & Privasi

- Semua preferensi, jurnal DCA, alarm harga, dan *cache* sementara tersimpan **100% lokal** di `localStorage` browser pengguna.
- Tidak ada pengiriman data pribadi ke server pihak ketiga.
- Input backup JSON dan alamat Bitcoin divalidasi/disanitasi sebelum dirender atau disimpan.

## Disclaimer

Dashboard ini dibuat untuk tujuan edukasi dan referensi pribadi — **bukan nasihat keuangan atau investasi**. Data berasal dari endpoint publik gratis yang dapat mengalami jeda atau batas kuota sementara. Untuk penggunaan komersial atau trafik publik tinggi, patuhi *Terms of Service* masing-masing penyedia API atau gunakan *edge cache*/lisensi resmi.
