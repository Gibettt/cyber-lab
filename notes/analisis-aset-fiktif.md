# Analisis 3 Aset Aplikasi Fiktif

## Aset 1: Data Akun & Kredensial Pengguna Fiktif (`users_fiktif.json`)
- **Jika terbaca:** Daftar nama pengguna, peran, atau token/password tiruan terlihat pihak luar; pada aplikasi nyata bisa memicu penyalahgunaan akun atau pencurian identitas.
- **Jika berubah:** Peran pengguna atau status akses bisa diubah (misalnya akun biasa menjadi admin), sehingga alur izin aplikasi tidak sesuai aturan.
- **Jika hilang:** Pengguna tidak bisa login atau sesi kerja gagal divalidasi sehingga fitur aplikasi terhenti.

## Aset 2: Data Transaksi / Catatan Aktivitas Fiktif (`transaksi_fiktif.csv`)
- **Jika terbaca:** Riwayat aktivitas dan nilai transaksi fiktif terekspos ke pihak yang tidak semestinya.
- **Jika berubah:** Angka nominal, waktu, atau status catatan bisa meleset sehingga rekap dan laporan menjadi keliru.
- **Jika hilang:** Riwayat aktivitas tidak dapat ditelusuri kembali dan proses rekap/audit gagal dijalankan.

## Aset 3: Konfigurasi Aplikasi (`app_config.yaml`)
- **Jika terbaca:** Detail port, path penyimpanan, atau parameter internal aplikasi terlihat, memudahkan pemetaan cara kerja sistem.
- **Jika berubah:** Pengaturan bisa mengarah ke jalur atau mode yang salah sehingga perilaku aplikasi menyimpang.
- **Jika hilang:** Aplikasi gagal memuat pengaturan awal dan tidak bisa dijalankan dengan normal.


