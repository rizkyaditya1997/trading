# Jurnal Futures Pro

Web app jurnal trading Binance Futures (USDⓈ-M & COIN-M), versi web dari *Jurnal_Trading_Binance_Futures_Pro_v10.xlsx* dengan fitur tambahan. Satu file `index.html`, tanpa server dan tanpa build — langsung jalan di GitHub Pages.

## Fitur

- **Dashboard**: Net PnL, win rate, profit factor, expectancy, max drawdown, fee + funding, SQN, kurva ekuitas + drawdown, PnL per bulan, long vs short, kontrol daily-loss & batas trade harian, dan insight otomatis (strategi terbaik/terburuk, biaya trade tidak disiplin, setup Grade C yang tetap dieksekusi, performa saat FOMC/CPI, sesi terbaik, "hope mode", dll.).
- **Saldo akun di Dashboard**: tombol **Atur saldo** — ketik Wallet Balance Futures dari Binance, modal awal disesuaikan otomatis (riwayat trade tidak berubah). Ditampilkan juga margin terpakai di posisi OPEN dan saldo tersedia. Saldo ini dipakai Planner, AI Advisor, dan batas rugi harian.
- **Jurnal**: semua 39 kolom Excel, filter (tanggal, pair, status, arah, strategi, pencarian), urutkan kolom, edit/duplikat/hapus. Notional, qty, estimasi likuidasi, risiko SL, R:R, Gross PnL (otomatis dari harga exit), Net PnL, ROE, growth, R-multiple, dan durasi hold dihitung otomatis. Sesi WIB terdeteksi dari jam entry, fee bisa diestimasi, harga entry bisa diambil live dari Binance.
- **Upload screenshot Binance → jurnal**: unggah/seret/tempel (Ctrl+V) screenshot Position History, kartu posisi terbuka, atau kartu share PnL — pair, arah, leverage, margin mode, entry, close price, margin/size, PnL, ROI, fee, funding, dan waktu buka/tutup dibaca otomatis (bisa beberapa posisi dalam satu gambar, UI Inggris/Indonesia, mode terang/gelap). **Detail order** juga didukung (format angka `3.116,40`): order pembuka (Realized PNL 0) dicatat sebagai posisi OPEN, order penutup (Realized PNL ≠ 0) bisa langsung menutup posisi OPEN yang cocok — exit, PnL, dan fee kedua sisi dijumlahkan otomatis. Leverage yang tidak tampil di screenshot diisi dari trade terakhir pair tersebut; margin ikut menyesuaikan saat leverage diubah. Hasil selalu bisa di-review di form sebelum disimpan, dan screenshot ikut tersimpan di trade (IndexedDB). Dua mesin: **OCR lokal** (Tesseract.js, gratis, gambar tidak keluar dari perangkat) atau **AI Claude** (lebih akurat, butuh API key Anthropic sendiri; key hanya disimpan di browser).
- **Pasar (harga live)**: semua kontrak Binance USDⓈ-M Futures secara real-time: harga per transaksi (aggTrade) untuk coin yang terlihat di layar, posisi OPEN, dan BTC/ETH/SOL; ticker semua coin + mark price & funding tiap 1 detik (endpoint baru `wss://fstream.binance.com/market`); cadangan REST tiap 3 detik bila WebSocket diblokir: harga, perubahan 24 jam, high/low, volume, funding rate + hitung mundur funding berikutnya. Ringkasan BTC/ETH/SOL, breadth pasar, rata-rata funding, top naik/turun, funding paling ekstrem, favorit (★), pencarian & urutan. Posisi OPEN di jurnal otomatis dihitung unrealized PnL, ROE, R, dan jarak ke SL/likuidasi. Tombol **Plan** memuat pair & harga ke planner, **+ Trade** langsung membuka form jurnal.
- **Pre-Trade Planner**: logika lengkap sheet PreTrade_Planner_Pro (mode gaya trading, risk %/margin otomatis atau custom, split entry, multi-TP, fee maker/taker + diskon BNB, funding, likuidasi, skor 100 poin, radar FOMC, keputusan GO / NO-GO) + tangga harga visual, kerugian hari ini dibaca dari jurnal, harga mark & funding live, dan tombol simpan rencana ke jurnal sebagai posisi OPEN (grade otomatis dari skor).
- **AI Advisor (robot)**: memindai ±40 coin USDT teramai (candle 1 jam & 4 jam dari Binance) — tren EMA20/50, RSI, ATR, volume, breakout, funding, arah BTC, dan riwayat Anda per pair — lalu memberi skor LONG/SHORT, grade, entry (market/limit pullback), SL berbasis swing & ATR, TP1–3, leverage aman (likuidasi ≥2× jarak SL), margin & qty sesuai risiko mode Anda (grade B = setengah risiko). Menghormati batas rugi harian & maks. trade. Kondisi pasar (RISK-ON/OFF/CHOPPY), cek rencana Planner (entry sekarang / tunggu pullback / hindari), dan **saran exit real-time** untuk setiap posisi OPEN: SL tersentuh, dekat likuidasi, TP tercapai, momentum berbalik, geser SL ke BE, trailing SL berbasis ATR, "hope mode", funding — dengan tombol tutup / ubah SL satu klik dan notifikasi browser. Opsional: analisis naratif Claude (API key sendiri). Saran robot bukan nasihat keuangan.
- **Analitik**: tabel per strategi, grade, event makro, tone, psikologi, sesi, pair, timeframe, HTF bias, tipe order, leverage, hari, bulan, tag; histogram R-multiple; heatmap hari × jam; leverage vs hasil; durasi hold profit vs loss.
- **Kalender PnL**: hari hijau/merah, total mingguan & bulanan, klik tanggal untuk membuka trade-nya.
- **Risk Lab**: simulasi Monte Carlo dari R-multiple Anda (median/P5/P95, peluang drawdown, risk of ruin, loss streak, Kelly & ¼ Kelly).
- **Data**: import langsung dari file Excel v10, export CSV, backup/restore JSON, daftar dropdown bisa diedit, data demo 80 trade.

## Publikasi ke GitHub Pages

1. Buat repository baru di GitHub (misalnya `jurnal-futures`).
2. Upload `index.html` dan `README.md` ke repository tersebut (**Add file → Upload files**), lalu commit.
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Setelah ±1 menit, web aktif di `https://<username>.github.io/jurnal-futures/`.

## Catatan penting

- **Data tersimpan di browser** (localStorage) perangkat yang Anda pakai, bukan di GitHub. Data tidak otomatis pindah ke HP/laptop lain — gunakan **Pengaturan → Backup JSON** lalu **Restore JSON** di perangkat lain, dan backup secara rutin.
- Bila repository public, siapa pun bisa membuka web-nya, tapi mereka **tidak bisa melihat data Anda** (data hanya ada di browser Anda).
- Grafik (Chart.js), import Excel (SheetJS), dan OCR (Tesseract.js, ±10 MB saat pertama dipakai) dimuat dari CDN, jadi perlu koneksi internet.
- Screenshot yang dilampirkan ke trade tersimpan di IndexedDB browser dan **tidak ikut** Backup JSON.
- Harga live dan tab Pasar memakai API publik Binance Futures (`fapi.binance.com` dan `fstream.binance.com/market`), tanpa API key. Bila jaringan/ISP Anda memblokirnya, tab Pasar akan tampil offline — coba jaringan lain atau VPN.
- Rumus likuidasi memakai perkiraan yang sama dengan Excel (Isolated, MMR flat). Harga likuidasi asli di Binance bisa sedikit berbeda.
