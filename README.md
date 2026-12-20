# BayarKita — UAS Frontend
Aplikasi simulasi pembayaran tagihan dan top-up berbasis HTML, CSS, dan Vanilla JavaScript.

## Menjalankan
Ekstrak ZIP lalu buka `index.html` dengan Chrome/Edge. Tidak memerlukan backend, database, Node.js, atau instalasi paket.

## Fitur
- Dashboard dan saldo simulasi.
- Tagihan PLN (5 data), PDAM (3), Internet (3), Seminar/Event (3).
- Validasi nomor dan detail tagihan.
- Tiga metode pembayaran simulasi: Virtual Account, QRIS, Teller/Kasir.
- SPP berbasis NIM dengan 8 item cicilan dan pemilihan beberapa item.
- Pulsa dan paket data untuk Telkomsel, XL, Indosat, Tri, Smartfren, Axis.
- Validasi nomor HP dengan deteksi prefix.
- Riwayat transaksi, filter, dan hapus riwayat.
- LocalStorage untuk menyimpan riwayat transaksi.
- Desain responsif, prioritas mobile.

## Data uji tagihan
PLN: `123456789012`, `123456789013`, `123456789014`, `123456789015`, `123456789016`
PDAM: `234567890123`, `234567890124`, `234567890125`
Internet: `345678901234`, `345678901235`, `345678901236`
Seminar: `SEM2026001`, `EVT2026002`, `SEM2026003`

## Data uji SPP
NIM: `202310001001`, `202310001002`, `202310001003`

## Contoh nomor HP
Telkomsel `081234567890`; XL `087812345678`; Indosat `085712345678`; Tri `089612345678`; Smartfren `088112345678`; Axis `083812345678`.

## Catatan
Seluruh transaksi dan kode pembayaran adalah simulasi. Tidak ada uang sungguhan yang diproses. Data transaksi disimpan di LocalStorage browser.
