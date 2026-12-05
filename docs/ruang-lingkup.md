# Ruang Lingkup Proyek KantinKita

## Fitur Dalam Lingkup (In-Scope — Rilis Pertama)
1. **Pencatatan Transaksi Kasir:** Autentikasi kasir, input item pesanan, perhitungan total otomatis, pencatatan metode pembayaran, pembatalan pesanan sesuai aturan, dan cetak bukti transaksi.
2. **Layanan Preorder Mahasiswa:** Pencarian menu, tampilan harga, pemesanan awal (preorder), pemilihan waktu pengambilan, pemantauan status pesanan, dan riwayat pesanan.
3. **Manajemen Stok & Laporan Penjualan:** Pembaruan menu dan stok oleh pemilik stan, pemblokiran pemesanan menu habis, serta laporan penjualan harian dengan filter tanggal bagi pengelola.

## Fitur Di Luar Lingkup (Out-of-Scope)
1. **Layanan Pesan-Antar (Delivery) ke Luar Area Kampus:** Sistem belum menyediakan fitur kurir pengantaran pesanan ke alamat di luar lingkungan kampus.
   - *Alasan Pengecualian:* Pada rilis pertama, KantinKita difokuskan untuk mengurangi antrean fisik di area kantin melalui mekanisme pengambilan mandiri (*self-pickup*) di stan, sedangkan layanan pengantaran keluar kampus membutuhkan pengelolaan armada kurir dan perhitungan ongkos kirim berbasis jarak yang berada di luar kapasitas tim pengembang saat ini.
2. **Integrasi Pembayaran Kartu Kredit & PayLater:** Metode pembayaran pada rilis awal dibatasi pada pembayaran tunai di kasir dan pemindaian QRIS standar.