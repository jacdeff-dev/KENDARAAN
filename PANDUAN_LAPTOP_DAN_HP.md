# Panduan Aplikasi Monitoring Service & Pajak Kendaraan (Laptop, Android & iPhone)

Aplikasi ini dibuat dalam **1 file mandiri (`index.html`)** dengan desain responsif otomatis:
- **Di Laptop / PC**: Menampilkan navigasi tab di bagian atas dan kartu berkolom lebar.
- **Di Android & iPhone (Safari / Chrome)**: Otomatis menyesuaikan layar sentuh dengan **Bottom Navigation Bar** di bagian bawah layar dan form anti-zoom otomatis di iOS Safari.

---

## Cara Membuka Aplikasi

### 1. Di Laptop / Komputer
- Klik dua kali (*double-click*) file **`index.html`** di dalam folder `service-kendaraan` untuk membukanya langsung di Google Chrome, Microsoft Edge, atau Safari.

### 2. Di HP Android atau iPhone
Ada **2 cara mudah**:
- **Cara A — Online via Link Web (Paling Praktis untuk Semua Perangkat)**:
  Upload file `index.html` ini ke **GitHub Pages** atau **Netlify Drop** (`app.netlify.com/drop`), lalu buka alamat link-nya di browser **Chrome (Android)** atau **Safari (iPhone)**.
  - *Tips Aplikasi Layar Utama*: Di Safari iPhone klik tombol **Share → Add to Home Screen** (atau di Chrome Android klik **Menu ⋮ → Tambahkan ke Layar Utama**) agar muncul ikon aplikasi di layar HP Anda!
- **Cara B — Tanpa Internet (Kirim File Langsung)**:
  Kirim file `index.html` lewat WhatsApp / Email / AirDrop / Google Drive ke HP, unduh ke penyimpanan perangkat (*Files* di iPhone / *Downloads* di Android), lalu buka dengan **Chrome** atau **Safari**.

---

## Fitur Lengkap Sesuai Kebutuhan
1. **Input Data Kendaraan Lengkap**:
   - **Nomor Polisi**
   - **Merk & Tipe Kendaraan**
   - **Jenis Kendaraan** (MPV, SUV, Sedan, Hatchback, Pickup/Box, Truk, Sepeda Motor, maupun Kendaraan Listrik / EV)
   - **Warna Kendaraan** (lengkap dengan indikator warna visual)
   - **Kapasitas Mesin atau Daya** (mendukung satuan `cc`, `kWh`, `kW`, maupun `HP/PK`)
   - **Bulan & Tahun Pembelian Kendaraan**
   - **Odometer Saat Ini (KM)** + tombol **Update KM** satu klik.
2. **Jadwal Service Berkala: Setiap 10.000 KM ATAU 6 Bulan (Mana yang Lebih Cepat)**:
   - Menghitung dan menampilkan **2 progress bar sekaligus** (Jarak Tempuh 10.000 KM & Batas Waktu 6 Bulan) dan otomatis memberi peringatan merah/kuning dari mana pun yang tercapai lebih cepat!
3. **Pembayaran Pajak Tahunan**:
   - Monitoring jatuh tempo pajak STNK tahunan (peringatan otomatis **H-30**) + tombol **Bayar (+1 Thn)** beserta tabel riwayat pembayaran.
4. **Riwayat Perbaikan / Service & Daftar Item yang Diganti**:
   - Tersedia tombol pilihan cepat (*Quick Chips*: Oli Mesin, Filter Oli, Filter Udara, Filter AC, Busi, Kampas Rem, Minyak Rem, Coolant, Aki, Ban, Wiper, V-Belt) **plus** kolom ketik bebas untuk item/part lainnya.
   - Mendukung 2 mode: **Service Berkala** (otomatis me-reset siklus 10.000 KM & 6 bulan) atau **Perbaikan / Ganti Part Saja** (mencatat riwayat pergantian komponen tanpa mengubah siklus oli berkala).
5. **Export Excel (CSV) & Backup/Restore JSON**:
   - Mudah mengunduh laporan ke Excel maupun memindahkan data antar Laptop, Android, dan iPhone.
