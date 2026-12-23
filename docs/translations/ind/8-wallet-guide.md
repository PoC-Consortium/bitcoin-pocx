[← Sebelumnya: Referensi RPC](7-rpc-reference.md) | [📘 Daftar Isi](index.md)

---

# Bab 8: Panduan Dompet dan GUI Pengguna

Panduan lengkap untuk dompet Qt Bitcoin-PoCX dan manajemen penugasan forging.

---

## Daftar Isi

1. [Gambaran Umum](#gambaran-umum)
2. [Unit Mata Uang](#unit-mata-uang)
3. [Dialog Penugasan Forging](#dialog-penugasan-forging)
4. [Riwayat Transaksi](#riwayat-transaksi)
5. [Persyaratan Alamat](#persyaratan-alamat)
6. [Integrasi Penambangan](#integrasi-penambangan)
7. [Pemecahan Masalah](#pemecahan-masalah)
8. [Praktik Terbaik Keamanan](#praktik-terbaik-keamanan)

---

## Gambaran Umum

### Fitur Dompet Bitcoin-PoCX

Dompet Qt Bitcoin-PoCX (`bitcoin-qt`) menyediakan:
- Fungsionalitas dompet Bitcoin Core standar (kirim, terima, manajemen transaksi)
- **Manajer Penugasan Forging**: GUI untuk membuat/mencabut penugasan plot
- **Fitur Penambangan**: RPC penambangan dan penugasan forging selalu tersedia ketika dikompilasi dengan `ENABLE_POCX=ON`
- **Riwayat Transaksi**: Tampilan transaksi penugasan dan pencabutan

### Memulai Dompet

**Hanya Node** (tanpa penambangan):
```bash
./build/bin/bitcoin-qt
```

**Dengan RPC** (untuk penambang eksternal):
```bash
./build/bin/bitcoin-qt -server
```

**Alternatif Baris Perintah**:
```bash
./build/bin/bitcoind
```

### Persyaratan Penambangan

**Untuk Operasi Penambangan**:
- Dompet dengan alamat P2WPKH dan kunci privat
- Plotter eksternal (`pocx_plotter`) untuk pembuatan plot
- Penambang eksternal (`pocx_miner`) untuk penambangan

**Untuk Penambangan Pool**:
- Buat penugasan forging ke alamat pool
- Tidak perlu dompet di mesin penambangan; node pool menyimpan kunci forging di dompetnya

---

## Unit Mata Uang

### Tampilan Unit

Bitcoin-PoCX menggunakan unit mata uang **BTCX** (bukan BTC):

| Unit | Satoshi | 1 BTCX ditampilkan sebagai |
|------|---------|----------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**Pengaturan GUI**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Dialog Penugasan Forging

### Mengakses Dialog

- **Tab Toolbar**: "Forging Assignment" di toolbar utama (terlihat ketika dikompilasi dengan `ENABLE_POCX=ON`). Sebuah dompet harus dimuat terlebih dahulu: saat pertama kali dijalankan klik "Create a new wallet", lalu buat alamat plot di bawah Receive dengan tipe alamat "Bech32 (SegWit)".
- **Ukuran Jendela**: 600×450 piksel

### Mode Dialog

#### Mode 1: Buat Penugasan

**Tujuan**: Mendelegasikan hak forging ke pool atau alamat lain sambil mempertahankan kepemilikan plot.

**Kasus Penggunaan**:
- Penambangan pool (tugaskan ke alamat pool)
- Penyimpanan dingin (kunci penambangan terpisah dari kepemilikan plot)
- Infrastruktur bersama (delegasikan ke hot wallet)

**Persyaratan**:
- Alamat plot (P2WPKH bech32, harus memiliki kunci privat)
- Alamat forging (P2WPKH bech32, berbeda dari alamat plot)
- Dompet tidak terkunci (jika terenkripsi). Dialog tidak meminta frasa sandi: buka kunci terlebih dahulu di Window → Console dengan `walletpassphrase "your_passphrase" 300`
- Alamat plot memiliki UTXO yang dikonfirmasi

**Langkah-langkah**:
1. Pilih mode "Create Assignment" (Buat Penugasan)
2. Pilih alamat plot dari dropdown atau masukkan secara manual
3. Masukkan alamat forging (pool atau delegasi)
4. Klik "Send Assignment" (berlabel "Send Transaction" sampai sebuah mode dipilih; aktif ketika input valid)
5. Transaksi disiarkan segera
6. Penugasan aktif setelah `nForgingAssignmentDelay` blok:
   - Mainnet/Testnet: 30 blok (~1 jam)
   - Regtest: 4 blok (~8 menit pada jarak 120s)

**Biaya Transaksi**: Tetap pada 10× `minRelayFee` di GUI; RPC `create_assignment` / `revoke_assignment` menerima `fee_rate` opsional

**Struktur Transaksi**:
- Input: UTXO dari alamat plot (membuktikan kepemilikan)
- Output OP_RETURN (skrip 46 byte, payload data 44 byte): marker `POCX` + plot_address + forging_address
- Output kembalian: Dikembalikan ke dompet

#### Mode 2: Cabut Penugasan

**Tujuan**: Membatalkan penugasan forging dan mengembalikan hak ke pemilik plot.

**Persyaratan**:
- Alamat plot (harus memiliki kunci privat)
- Plot berstatus ASSIGNED (plot ASSIGNING tidak dapat dicabut sampai penugasannya aktif; jika tidak: "Cannot revoke assignment: plot is in ... state")
- Dompet tidak terkunci (jika terenkripsi); buka kunci seperti dijelaskan pada Mode 1
- Alamat plot memiliki UTXO yang dikonfirmasi

**Langkah-langkah**:
1. Pilih mode "Revoke Assignment" (Cabut Penugasan)
2. Pilih alamat plot
3. Klik "Send Revocation" (Kirim Pencabutan)
4. Transaksi disiarkan segera
5. Pencabutan efektif setelah `nForgingRevocationDelay` blok:
   - Mainnet/Testnet: 720 blok (~24 jam)
   - Regtest: 8 blok (~16 menit pada jarak 120s)

**Efek**:
- Alamat forging masih dapat melakukan forging selama periode penundaan
- Pemilik plot mendapatkan kembali hak setelah pencabutan selesai
- Dapat membuat penugasan baru setelahnya

**Struktur Transaksi**:
- Input: UTXO dari alamat plot (membuktikan kepemilikan)
- Output OP_RETURN (skrip 26 byte, payload data 24 byte): marker `XCOP` + plot_address
- Output kembalian: Dikembalikan ke dompet

#### Mode 3: Periksa Status Penugasan

**Tujuan**: Mengkueri status penugasan saat ini untuk alamat plot apa pun.

**Persyaratan**: Dompet yang dimuat (hanya-baca, tidak memerlukan kunci privat atau pembukaan kunci). Tanpa dompet gunakan `bitcoin-cli get_assignment`.

**Langkah-langkah**:
1. Pilih mode "Check Assignment Status" (Periksa Status Penugasan)
2. Masukkan alamat plot
3. Klik "Check Status" (Periksa Status)
4. Kotak status menampilkan status saat ini dengan detail

**Indikator Status** (berkode warna):

**Abu-abu - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Oranye - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Hijau - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Merah-Oranye - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Merah - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Riwayat Transaksi

### Tampilan Transaksi Penugasan

- **Tipe**: "Assignment" (Penugasan)
- **Ikon**: Ikon penambangan (sama dengan blok yang ditambang)
- **Kolom Alamat**: Alamat plot (alamat yang hak forging-nya ditugaskan)
- **Kolom Jumlah**: Biaya transaksi (negatif, transaksi keluar)
- **Kolom Status**: Jumlah konfirmasi (0-6+)

**Detail** (ketika diklik):
- ID Transaksi
- Alamat plot penugasan
- Alamat forging penugasan (diurai dari OP_RETURN)
- Tinggi aktivasi penugasan ("Pending confirmation" sampai terkonfirmasi)
- Biaya transaksi
- Timestamp

### Tampilan Transaksi Pencabutan

- **Tipe**: "Revocation" (Pencabutan)
- **Ikon**: Ikon penambangan
- **Kolom Alamat**: Alamat plot
- **Kolom Jumlah**: Biaya transaksi (negatif)
- **Kolom Status**: Jumlah konfirmasi

**Detail** (ketika diklik):
- ID Transaksi
- Alamat plot pencabutan
- Tinggi efektif pencabutan
- Biaya transaksi
- Timestamp

### Penyaringan Transaksi

**Filter yang Tersedia**:
- "All" (Semua; default, termasuk penugasan/pencabutan)
- Rentang tanggal
- Jumlah minimum
- Cari berdasarkan alamat
- Cari berdasarkan ID transaksi
- Cari berdasarkan label (jika alamat diberi label)

**Catatan**: Transaksi Penugasan/Pencabutan saat ini muncul di bawah filter "All". Filter tipe khusus belum diimplementasikan.

### Pengurutan Transaksi

**Urutan Pengurutan** (berdasarkan kunci pengurutan UI):
- Terkirim (SendToAddress, SendToOther)
- Diterima (RecvWithAddress, RecvFromOther)
- Penugasan (PoCXAssignment)
- Pencabutan (PoCXRevocation)
- Lainnya / Dihasilkan

---

## Persyaratan Alamat

### P2WPKH (SegWit v0) Saja

**Operasi forging memerlukan**:
- Alamat yang dikodekan Bech32 (dimulai dengan "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- Format P2WPKH (Pay-to-Witness-Public-Key-Hash)
- Hash kunci 20-byte

**TIDAK Didukung**:
- P2PKH (legacy, dimulai dengan "b" di mainnet)
- P2SH (wrapped SegWit, dimulai dengan "d" di mainnet)
- P2TR (Taproot, dimulai dengan "pocx1p")

**Alasan**: Tanda tangan blok PoCX memerlukan format witness v0 spesifik untuk validasi bukti.

### Penyaringan Dropdown Alamat

**ComboBox Alamat Plot**:
- Secara otomatis diisi dengan alamat penerimaan dompet
- Menyaring alamat non-P2WPKH
- Menampilkan format: "Label (address)" jika diberi label, jika tidak hanya alamat
- Item pertama: "-- Enter custom address --" untuk entri manual

**Entri Manual**:
- Memvalidasi format ketika dimasukkan
- Harus P2WPKH bech32 yang valid
- Tombol dinonaktifkan jika format tidak valid

### Pesan Kesalahan Validasi

**Kesalahan Dialog**:
- "Plot address must be segwit v0 (bech32)"
- Alamat forging yang tidak valid menonaktifkan tombol Send secara diam-diam
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (dompet terkunci; RPC melaporkan "Error: Please enter the wallet passphrase with walletpassphrase first." sebagai gantinya)

---

## Integrasi Penambangan

### Persyaratan Setup

**Konfigurasi Node**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Persyaratan Dompet**:
- Alamat P2WPKH untuk kepemilikan plot
- Kunci privat alamat plot (atau alamat forging selama sebuah penugasan aktif)
- UTXO yang dikonfirmasi untuk pembuatan transaksi

**Alat Eksternal**:
- `pocx_plotter`: Menghasilkan file plot
- `pocx_miner`: Memindai plot dan mengirim nonce

### Alur Kerja

#### Penambangan Solo

1. **Hasilkan File Plot**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Opsi `-x <scaling_level>` mengatur tingkat penskalaan plot (default: 1).

2. **Mulai Node** dengan RPC diaktifkan:
   ```bash
   bitcoin-qt -server
   ```

3. **Konfigurasi Penambang** di `miner_config.yaml`:
   - Di bawah `chains:` atur endpoint RPC node (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), autentikasi cookie (`rpc_auth` dengan `type: cookie` dan `cookie_path` yang menunjuk ke file `.cookie` di direktori data node), dan `submission_mode: wallet`
   - Cantumkan direktori file plot di bawah `plot_dirs:`

4. **Mulai Menambang**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Pantau**:
   - Penambang memanggil `get_mining_info` setiap blok
   - Memindai plot untuk deadline terbaik
   - Memanggil `submit_nonce` ketika solusi ditemukan
   - Node memvalidasi dan mem-forge blok secara otomatis

#### Penambangan Pool

1. **Hasilkan File Plot** (sama dengan penambangan solo)

2. **Buat Penugasan Forging**:
   - Buka Dialog Penugasan Forging
   - Pilih alamat plot
   - Masukkan alamat forging pool
   - Klik "Send Assignment"
   - Tunggu penundaan aktivasi (30 blok mainnet/testnet)

3. **Konfigurasi Penambang**:
   - Arahkan ke endpoint **pool** (bukan node lokal)
   - Pool menangani `submit_nonce` ke rantai

4. **Operasi Pool**:
   - Dompet pool memiliki kunci privat alamat forging
   - Pool memvalidasi pengiriman dari penambang
   - Pool memanggil `submit_nonce` ke blockchain
   - Pool mendistribusikan hadiah sesuai kebijakan pool

### Hadiah Coinbase

**Tanpa Penugasan**:
- Coinbase membayar alamat pemilik plot langsung
- Periksa saldo di alamat plot

**Dengan Penugasan**:
- Coinbase membayar alamat forging
- Pool menerima hadiah
- Penambang menerima bagian dari pool

Ini adalah perilaku default node. Pool dapat membayar peserta secara langsung melalui parameter `coinbase_outputs` dari `submit_nonce`, dan tujuan coinbase tidak ditegakkan oleh konsensus.

**Jadwal Hadiah**:
- Awal: 10 BTCX per blok
- Halving: Setiap 1050000 blok (~4 tahun)
- Jadwal: 10 → 5 → 2.5 → 1.25 → ...

---

## Pemecahan Masalah

### Masalah Umum

#### "Cannot create transactions with watch-only wallet"

- **Penyebab**: Dompet yang dimuat dibuat dengan kunci privat dinonaktifkan
- **Solusi**: Buka atau buat dompet dengan kunci privat diaktifkan (File → Create Wallet…, biarkan "Disable Private Keys" tidak dicentang), impor kunci plot ke sana dengan RPC `importdescriptors` (misalnya deskriptor `wpkh(<WIF>)`), lalu pilih dompet tersebut

#### "Cannot create assignment: plot is in ... state"

- **Penyebab**: Plot tidak dalam status UNASSIGNED atau REVOKED
- **Solusi**:

1. Cabut penugasan yang ada
2. Tunggu penundaan pencabutan (720 blok mainnet/testnet, 8 blok regtest)
3. Buat penugasan baru

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Penyebab**: Alamat bukan P2WPKH bech32
- **Solusi**:
  - Gunakan alamat yang dimulai dengan "pocx1q" (mainnet) atau "tpocx1q" (testnet)
  - Hasilkan alamat baru jika diperlukan: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Penyebab**: Kemacetan mempool jaringan atau biaya terlalu rendah untuk relay
- **Solusi**:
  - Gunakan RPC `create_assignment` / `revoke_assignment` dengan `fee_rate` yang lebih tinggi (biaya dialog bersifat tetap)
  - Tunggu mempool bersih

#### "ASSIGNING - Assignment pending activation"

- **Penyebab**: Penundaan aktivasi belum berlalu
- **Solusi**:
  - Periksa status: blok tersisa hingga aktivasi
  - Tunggu periode penundaan selesai

#### "No coins available at the plot address"

- **Penyebab**: Alamat plot tidak memiliki UTXO yang dikonfirmasi
- **Solusi**:

1. Kirim dana ke alamat plot
2. Tunggu 1 konfirmasi
3. Coba lagi pembuatan penugasan

### Langkah Debug

1. **Periksa Status Dompet**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verifikasi Kepemilikan Alamat**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Periksa: "ismine": true, "solvable": true
   ```

3. **Periksa Status Penugasan**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Lihat Transaksi Terbaru**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Periksa Sinkronisasi Node**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verifikasi: blocks == headers (sepenuhnya tersinkronisasi)
   ```

---

## Praktik Terbaik Keamanan

### Keamanan Alamat Plot

**Manajemen Kunci**:
- Simpan kunci privat alamat plot dengan aman
- Transaksi penugasan membuktikan kepemilikan via tanda tangan
- Hanya pemilik plot yang dapat membuat/mencabut penugasan

**Cadangan**:
- Cadangkan dompet secara teratur (`backupwallet`)
- Simpan wallet.dat di lokasi yang aman

### Delegasi Alamat Forging

**Model Keamanan**:
- Alamat forging menerima hadiah blok
- Alamat forging dapat menandatangani blok (penambangan)
- Alamat forging **tidak dapat** memodifikasi atau mencabut penugasan
- Pemilik plot mempertahankan kontrol penuh

**Kasus Penggunaan**:
- **Delegasi Hot Wallet**: Kunci plot di penyimpanan dingin, kunci forging di hot wallet untuk penambangan
- **Penambangan Pool**: Delegasikan ke pool, pertahankan kepemilikan plot
- **Infrastruktur Bersama**: Beberapa penambang, satu alamat forging

### Sinkronisasi Waktu Jaringan

**Pentingnya**:
- Konsensus PoCX memerlukan waktu yang akurat
- Penyimpangan jam >10s memicu peringatan
- Penyimpangan jam >15s mencegah penambangan

**Solusi**:
- Jaga jam sistem tersinkronisasi dengan NTP
- Pantau: `bitcoin-cli getnetworkinfo` untuk peringatan offset waktu
- Gunakan server NTP yang andal

### Penundaan Penugasan

**Penundaan Aktivasi** (30 blok mainnet/testnet):
- Mencegah penugasan ulang cepat selama fork rantai
- Memungkinkan jaringan mencapai konsensus
- Tidak dapat dilewati

**Penundaan Pencabutan** (720 blok mainnet/testnet):
- Memberikan stabilitas untuk pool penambangan
- Mencegah serangan "griefing" penugasan
- Alamat forging tetap aktif selama penundaan

### Enkripsi Dompet

**Aktifkan Enkripsi**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Buka Kunci untuk Transaksi**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Praktik Terbaik**:
- Gunakan frasa sandi kuat (20+ karakter)
- Jangan simpan frasa sandi dalam teks biasa
- Kunci dompet setelah membuat penugasan, kecuali node ini melakukan penambangan solo: penandatanganan blok memerlukan dompet yang tidak terkunci. Node penambangan solo harus tetap tidak terkunci (`walletpassphrase "your_passphrase" <seconds>` dengan batas waktu yang mencakup sesi penambangan); jika tidak, `submit_nonce` gagal dengan "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Referensi Kode

- **Dialog Penugasan Forging**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Tampilan Transaksi**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Parsing Transaksi**: `src/qt/transactionrecord.cpp`
- **Integrasi Dompet**: `src/pocx/assignments/transactions.cpp`
- **RPC Penugasan**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI Utama**: `src/qt/bitcoingui.cpp`

---

## Referensi Silang

Bab terkait:
- [Bab 3: Konsensus dan Penambangan](3-consensus-and-mining.md) - Proses penambangan
- [Bab 4: Penugasan Forging](4-forging-assignments.md) - Arsitektur penugasan
- [Bab 6: Parameter Jaringan](6-network-parameters.md) - Nilai penundaan penugasan
- [Bab 7: Referensi RPC](7-rpc-reference.md) - Detail perintah RPC

---

[← Sebelumnya: Referensi RPC](7-rpc-reference.md) | [📘 Daftar Isi](index.md)
