# MasFerdBTC market cap — v18.0 IMMORTAL

**MasFerdBTC market cap v18.0 IMMORTAL** adalah aplikasi web analitik dan intelijen Bitcoin satu-file (*single-file HTML*) bertema **Satoshi Nakamoto Cypherpunk Terminal** (Carbon `#070707`, Bitcoin Orange `#f7931a`, monokrom bersih, serta mode terang *Whitepaper Parchment* `#f6f3ed`). Aplikasi ini dirancang berjalan langsung di browser desktop maupun HP tanpa instalasi server, lengkap dengan cadangan data lokal (*Vault*) agar dapat digunakan dalam jangka panjang.

## Fitur Utama (36 Panel Zero-Gap 12-Kolom)

Seluruh panel diurutkan berdasarkan prioritas penggunaan harian (`1–36`) dalam tata letak **Zero-Gap 12-Column Desktop Grid** (`22 baris`, `0` ruang kosong) dan dapat diringkas per kartu maupun sekaligus melalui tombol **▾ Ringkas / ▸ Buka Semua**.

### Pasar & Analisis Teknikal

* **Analisis Harga Bitcoin & Rata-Rata Bergerak** — grafik harga spot (`24J`, `7H`, `30H`, `90H`) dengan indikator `SMA-7`, `EMA-12`, dan `BB-20`.
* **Dominansi Pasar Kripto** — distribusi kapitalisasi BTC terhadap aset kripto utama.
* **Watchlist Pasar Kripto Live** — pantauan langsung BTC, ETH, SOL, dan BNB.
* **Tekanan Order Book (BTC/USDT)** — rasio tekanan beli/jual dari kedalaman pasar Binance.
* **Ringkasan Sinyal Teknikal** & **Radar Sinyal Multi-Indikator & Konsensus Pasar**.
* **Histogram Momentum MACD (12, 26, 9)** — visualisasi momentum dan persilangan sinyal.
* **Skor Sentimen Fear & Greed** & **Tren Sentimen 7 Hari Terakhir**.

### On-Chain, Mining & Halving

* **Jam Epoch Halving & Umur Jaringan Bitcoin** *(baru di v18.0)* — hitung mundur berbasis tinggi blok *live* menuju Halving berikutnya (210.000 blok/epoch), *progress bar* epoch aktif, linimasa 6 era subsidi (2009–2028), dan penghitung umur jaringan sejak **03 Jan 2009**.
* **Distribusi Suplai 21 Juta BTC** & **Progres Mining & Siklus Halving**.
* **Biaya Transaksi Mempool** — estimasi biaya transaksi (`sat/vB`) dan kondisi antrean mempool.
* **Kekuatan Jaringan & Lightning Network** — *hashrate* jaringan dan statistik kapasitas Lightning.
* **Skor Kesehatan Jaringan & Risiko** — ringkasan indeks kondisi jaringan.
* **Blok Bitcoin Terbaru**, **Pemeriksa Saldo Alamat Wallet**, dan **Kalkulator Profitabilitas Mining BTC**.

### Portofolio, DCA & Brankas Data

* **Pelacak Portofolio BTC Pribadi** — perhitungan nilai aset dan *unrealized PnL* (USD/IDR).
* **Jurnal Transaksi & Buku Besar DCA (Lokal)** — pencatatan riwayat BUY/SELL, harga rata-rata berbobot, dan sinkronisasi satu klik ke panel Portofolio.
* **Konverter Instan & Estimasi Ongkos Kirim**.
* **Perencana Risiko & Imbalan (Risk / Reward Calculator)** & **Perencana Take-Profit Bertahap**.
* **Simulator Nabung Rutin (DCA)** & **Alarm Target Harga**.
* **Kalkulator Satoshi Stack & Target Kekayaan** — konversi BTC ↔ sats, `%` dari 21 juta suplai, dan proyeksi `$100K` / `$250K` / `$500K` / `$1M`.
* **Brankas Cadangan & Pemulihan Data (Vault)** *(baru di v18.0)* — ekspor seluruh data `localStorage` ke file `.json`, impor/pulihkan di perangkat mana pun, pemantauan kapasitas penyimpanan serta status API browser (`Crypto` & `Audio`), dan tombol reset dua klik yang aman.

### Manifesto, Genesis Lab, Audio & Utilitas

* **Manifesto Satoshi Nakamoto (31 Okt 2008)**, **Kurva Emisi Suplai Bitcoin (2009–2140)**, & **Paritas Emas & Simulasi Makro Bitcoin**.
* **Live SHA-256 Proof-of-Work Miner**, **Arsip Genesis Block #0 (03 Jan 2009)**, & **Verifikasi Kriptografi SHA-256 & SHA-256d** (menggunakan *Web Crypto API*).
* **Satoshi Audio Deck — 10 Trek Web Audio API** — musik prosedural lokal tanpa file MP3/streaming eksternal.
* **Hologram Terminal CLI** & **Log Sinkronisasi API** (dilengkapi pemantauan *error* otomatis `[GUARD]`).

## Satoshi Audio Deck (10 Trek Prosedural)

| No | Judul Trek | Karakter / Tempo |
| ----- | ----- | ----- |
| 01 | Satoshi Midnight | 62 BPM • Dark Ambient Drone |
| 02 | Genesis Rain | Soft Rain • Warm Pad Chords |
| 03 | Mempool Pulse | 116 BPM • Synthwave Bass |
| 04 | Hashrate Phonk | 130 BPM • 808 Cowbell Groove |
| 05 | Cypherpunk Lo-Fi | 78 BPM • Jazzy Keys & Crackle |
| 06 | Orbital Drift | 54 BPM • Space Lydian Pad |
| 07 | Halving Chiptune | 138 BPM • 8-Bit Arcade Lead |
| 08 | Lightning Funk | 108 BPM • Syncopated Saw Funk |
| 09 | Whitepaper Zen | 70 BPM • Hirajoshi Plucked Koto |
| 10 | Sovereign Anthem | 84 BPM • Cinematic Brass Swell |

## Perintah Terminal CLI

Buka tab **⌨ Terminal CLI** lalu ketik perintah berikut:

| Kategori | Perintah |
| ----- | ----- |
| Sistem & Info | `help`, `ver`, `uptime`, `whoami`, `palette`, `clear` |
| Pasar & Harga | `price`, `dom`, `fng`, `radar`, `gold`, `usd`, `idr`, `refresh` |
| On-Chain & Halving | `fees`, `hash`, `ln`, `health`, `blocks`, `epoch`, `age`, `emission` |
| Genesis & Manifesto | `genesis`, `whitepaper`, `manifesto`, `quote`, `mine` |
| Data & Tampilan | `journal`, `vault`, `sats`, `layout`, `stage`, `theme` |

## Pintasan Keyboard

* **Ctrl+K** / **⌘K** — Buka *Command Palette* (akses cepat ke Vault, Jam Epoch Halving, panel, dan ekspor data).
* **L** — Ganti tata letak adaptif (`Bento` / `Focus` / `Compact`).
* **R** — Segarkan data API secara manual.
* **T** — Ganti tema (*Carbon Dark* / *Whitepaper Light*).

## Sumber Data API Publik & Failover

Aplikasi menarik data langsung di sisi klien tanpa *backend*:

* **Harga & Pasar (Failover 4 Lapis)**: CoinGecko → Binance + Coinbase IDR → Coinbase → Kraken
  * `https://api.coingecko.com/api/v3/coins/bitcoin`
  * `https://api.coingecko.com/api/v3/coins/bitcoin/market_chart`
  * `https://api.coingecko.com/api/v3/coins/markets`
  * `https://api.coingecko.com/api/v3/global`
  * `https://api.binance.com/api/v3/ticker/24hr` & `https://api.binance.com/api/v3/depth`
  * `https://api.coinbase.com/v2/prices/BTC-USD/spot` & `https://api.coinbase.com/v2/prices/BTC-IDR/spot`
  * `https://api.kraken.com/0/public/Ticker`
* **On-Chain, Mempool, Mining & Lightning**: Mempool.space
  * `https://mempool.space/api/v1/fees/recommended`
  * `https://mempool.space/api/mempool`
  * `https://mempool.space/api/v1/difficulty-adjustment`
  * `https://mempool.space/api/v1/blocks`
  * `https://mempool.space/api/v1/mining/hashrate/1m`
  * `https://mempool.space/api/v1/lightning/statistics/latest`
  * `https://mempool.space/api/address/{alamat}`
* **Sentimen**: Alternative.me (`https://api.alternative.me/fng/`)

Interval *Auto-Refresh* dapat diatur langsung di *header* (`15s`, `30s`, `60s`, atau `Pause`).

## Penyimpanan Lokal & Privasi

Tidak ada data pribadi yang dikirim ke server mana pun. Seluruh konfigurasi dan catatan disimpan di `localStorage` browser perangkat Anda:

* `masferdbitcoin_maps_v3` — preferensi tema, mata uang, indikator, portofolio, dan alarm harga.
* `masferdbtc_journal_v17` — buku besar transaksi DCA (BUY/SELL).
* `masferdbtc_layout_v12` — mode tata letak terakhir (`bento` / `focus` / `compact`).
* `masferdbtc_last_live` — *cache* harga live terverifikasi terakhir untuk mencegah *flash* harga usang saat dimuat.

Gunakan panel **Brankas Cadangan & Pemulihan Data (Vault)** secara berkala untuk menyimpan salinan `.json` di tempat aman.

## Cara Penggunaan

1. Buka file `index.html` (atau `masferdbitcoin_maps.html`) langsung di browser modern (Chrome, Edge, Safari, atau Firefox).
2. Tunggu sinkronisasi API awal selesai (status **Data Live** muncul di bawah harga utama).
3. Gunakan tab navigasi, tombol **◉ Stage**, **▾ Ringkas**, atau **Ctrl+K** untuk berpindah antar modul dengan cepat.
4. Untuk mencadangkan data lintas perangkat, buka **Brankas Cadangan & Pemulihan Data (Vault)** dan klik **↓ Ekspor Cadangan Lengkap (JSON)**.

## Catatan

* Seluruh grafik menggunakan Chart.js `4.4.1` melalui CDN.
* Fitur kriptografi (`SHA-256` / `PoW Miner`) membutuhkan dukungan *Web Crypto API*, dan *Satoshi Audio Deck* membutuhkan *Web Audio API* (keduanya tersedia standar di browser modern).
* Informasi harga, sinyal teknikal, kalkulasi mining, dan simulasi makro bersifat edukatif/informatif dan bukan nasihat keuangan.
