# Acceptance Criteria KantinKita

## 1. Issue #5 — Kasir dapat mencatat transaksi
- **Given:** Kasir telah login dan berada pada halaman transaksi penjualan.
- **When:** Kasir memilih item menu beserta jumlah porsinya lalu menekan tombol tambah ke keranjang.
- **Then:** Item menu, harga satuan, kuantitas, dan subtotal tampil di keranjang transaksi aktif.

## 2. Issue #9 — Mahasiswa dapat membuat preorder
- **Given:** Mahasiswa memilih menu yang berstatus tersedia dan menentukan slot waktu pengambilan.
- **When:** Mahasiswa menekan tombol konfirmasi pesanan preorder.
- **Then:** Pesanan tersimpan dengan nomor antrean dan langsung muncul di daftar pesanan masuk pada halaman kasir.

## 3. Issue #15 — Menu habis tidak dapat dipesan
- **Given:** Pemilik stan atau sistem mencatat stok suatu menu bernilai 0 (habis).
- **When:** Mahasiswa atau kasir membuka halaman katalog menu.
- **Then:** Menu tersebut menampilkan penanda "Habis" dan tombol pemesanannya dinonaktifkan sehingga tidak dapat dimasukkan ke keranjang.