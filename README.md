# Jurnal Futures Pro

Web app jurnal trading Binance Futures (USDⓈ-M & COIN-M), versi web dari *Jurnal_Trading_Binance_Futures_Pro_v10.xlsx* dengan fitur tambahan. Satu file `index.html`, tanpa server dan tanpa build — langsung jalan di GitHub Pages.

## Fitur

- **Dashboard**: Net PnL, win rate, profit factor, expectancy, max drawdown, fee + funding, SQN, kurva ekuitas + drawdown, PnL per bulan, long vs short, kontrol daily-loss & batas trade harian, dan insight otomatis (strategi terbaik/terburuk, biaya trade tidak disiplin, setup Grade C yang tetap dieksekusi, performa saat FOMC/CPI, sesi terbaik, "hope mode", dll.).
- **Jurnal**: semua 39 kolom Excel, filter (tanggal, pair, status, arah, strategi, pencarian), urutkan kolom, edit/duplikat/hapus. Notional, qty, estimasi likuidasi, risiko SL, R:R, Gross PnL (otomatis dari harga exit), Net PnL, ROE, growth, R-multiple, dan durasi hold dihitung otomatis. Sesi WIB terdeteksi dari jam entry, fee bisa diestimasi, harga entry bisa diambil live dari Binance.
- **Pre-Trade Planner**: logika lengkap sheet PreTrade_Planner_Pro (mode gaya trading, risk %/margin otomatis atau custom, split entry, multi-TP, fee maker/taker + diskon BNB, funding, likuidasi, skor 100 poin, radar FOMC, keputusan GO / NO-GO) + tangga harga visual, kerugian hari ini dibaca dari jurnal, harga mark & funding live, dan tombol simpan rencana ke jurnal sebagai posisi OPEN (grade otomatis dari skor).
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
- Grafik (Chart.js) dan import Excel (SheetJS) dimuat dari CDN cdnjs, jadi perlu koneksi internet.
- Harga live memakai API publik Binance Futures (`fapi.binance.com`); bila jaringan Anda memblokirnya, isi harga manual.
- Rumus likuidasi memakai perkiraan yang sama dengan Excel (Isolated, MMR flat). Harga likuidasi asli di Binance bisa sedikit berbeda.
