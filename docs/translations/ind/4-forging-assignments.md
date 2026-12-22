[Sebelumnya: Konsensus dan Penambangan](3-consensus-and-mining.md) | [Daftar Isi](index.md) | [Berikutnya: Sinkronisasi Waktu](5-timing-security.md)

---

# Bab 4: Sistem Penugasan Forging PoCX

## Ringkasan Eksekutif

Dokumen ini menjelaskan sistem penugasan forging PoCX yang **telah diimplementasikan** menggunakan arsitektur hanya-OP_RETURN. Sistem ini memungkinkan pemilik plot untuk mendelegasikan hak forging ke alamat terpisah melalui transaksi on-chain, dengan keamanan reorganisasi penuh dan operasi database atomik.

**Status:** Sepenuhnya Diimplementasikan dan Beroperasi

## Filosofi Desain Inti

**Prinsip Utama:** Penugasan adalah izin, bukan aset

- Tidak ada UTXO khusus untuk dilacak atau dibelanjakan
- Status penugasan disimpan terpisah dari set UTXO
- Kepemilikan dibuktikan oleh tanda tangan transaksi, bukan pengeluaran UTXO
- Pelacakan riwayat penuh untuk jejak audit lengkap
- Pembaruan database atomik melalui penulisan batch LevelDB

## Struktur Transaksi

### Format Transaksi Penugasan

```
Input:
  Setidaknya satu input harus membelanjakan output P2WPKH dari alamat plot,
  ditandatangani dengan SIGHASH_ALL biasa (membuktikan kepemilikan + membayar biaya).
  Dompet menempatkan input ini di urutan pertama; input lainnya dapat menutupi biaya.

Output:
  [0]: OP_RETURN (marker POCX + alamat plot + alamat forge)
       Format: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Ukuran: 46 byte total (1 byte OP_RETURN + 1 byte panjang + 44 byte data)
       Nilai: 0 BTC (tidak dapat dibelanjakan, tidak ditambahkan ke set UTXO)

  [1]: Kembalian ke pengguna (opsional, P2WPKH standar)
```

**Implementasi:** `src/pocx/assignments/opcodes.cpp`

### Format Transaksi Pencabutan

```
Input:
  Setidaknya satu input harus membelanjakan output P2WPKH dari alamat plot,
  ditandatangani dengan SIGHASH_ALL biasa (membuktikan kepemilikan + membayar biaya).
  Dompet menempatkan input ini di urutan pertama; input lainnya dapat menutupi biaya.

Output:
  [0]: OP_RETURN (marker XCOP + alamat plot)
       Format: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Ukuran: 26 byte total (1 byte OP_RETURN + 1 byte panjang + 24 byte data)
       Nilai: 0 BTC (tidak dapat dibelanjakan, tidak ditambahkan ke set UTXO)

  [1]: Kembalian ke pengguna (opsional, P2WPKH standar)
```

**Implementasi:** `src/pocx/assignments/opcodes.cpp`

### Marker

- **Marker Penugasan:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Marker Pencabutan:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementasi:** `src/pocx/assignments/opcodes.cpp`

### Karakteristik Transaksi Utama

- Transaksi Bitcoin standar (tidak ada perubahan protokol)
- Output OP_RETURN terbukti tidak dapat dibelanjakan (tidak pernah ditambahkan ke set UTXO)
- Kepemilikan plot dibuktikan oleh tanda tangan SIGHASH_ALL pada input mana pun yang membelanjakan dari alamat plot
- Biaya rendah (~200 byte, biasanya <0.0001 BTC)
- Dompet secara otomatis memilih UTXO terbesar dari alamat plot untuk membuktikan kepemilikan

## Arsitektur Database

### Struktur Penyimpanan

Semua data penugasan disimpan dalam database LevelDB yang sama dengan set UTXO (`chainstate/`), tetapi dengan prefiks kunci terpisah:

```
chainstate/ LevelDB:
├─ Set UTXO (standar Bitcoin Core)
│  └─ Prefiks 'C': COutPoint -> Coin
│
└─ Status Penugasan (tambahan PoCX)
   └─ Prefiks 'A': (plot_address, assignment_height, assignment_txid) -> ForgingAssignment
       └─ Riwayat penuh: semua penugasan per plot dari waktu ke waktu
```

**Implementasi:** `src/txdb.cpp`

### Struktur ForgingAssignment

```cpp
struct ForgingAssignment {
    // Identitas
    std::array<uint8_t, 20> plotAddress;      // Pemilik plot (hash P2WPKH 20-byte)
    std::array<uint8_t, 20> forgingAddress;   // Pemegang hak forging (hash P2WPKH 20-byte)

    // Siklus hidup penugasan
    uint256 assignment_txid;                   // Transaksi yang membuat penugasan
    int assignment_height;                     // Tinggi blok saat dibuat
    int assignment_effective_height;           // Kapan menjadi aktif (tinggi + penundaan)

    // Siklus hidup pencabutan
    bool revoked;                              // Apakah ini sudah dicabut?
    uint256 revocation_txid;                   // Transaksi yang mencabut
    int revocation_height;                     // Tinggi blok saat dicabut
    int revocation_effective_height;           // Kapan pencabutan efektif (tinggi + penundaan)

    // Metode kueri status
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementasi:** `src/coins.h`

### Status Penugasan

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Tidak ada penugasan
    ASSIGNING = 1,   // Penugasan dibuat, menunggu penundaan aktivasi
    ASSIGNED = 2,    // Penugasan aktif, forging diizinkan
    REVOKING = 3,    // Dicabut, tetapi masih aktif selama periode penundaan
    REVOKED = 4      // Sepenuhnya dicabut, tidak lagi aktif
};
```

**Implementasi:** `src/coins.h`

### Kunci Database

```cpp
// Kunci riwayat: menyimpan rekaman penugasan lengkap
// Format kunci: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Alamat plot (20 byte)
    int assignment_height;                // Tinggi untuk optimasi pengurutan
    uint256 assignment_txid;              // ID transaksi
};
```

**Implementasi:** `src/txdb.cpp`

### Pelacakan Riwayat

- Setiap penugasan disimpan secara permanen (tidak pernah dihapus kecuali reorg)
- Beberapa penugasan per plot dilacak dari waktu ke waktu
- Memungkinkan jejak audit penuh dan kueri status historis
- Penugasan yang dicabut tetap di database dengan `revoked=true`

## Pemrosesan Blok

### Integrasi ConnectBlock

OP_RETURN penugasan dan pencabutan diproses selama koneksi blok di `validation.cpp`:

```cpp
// Lokasi: Setelah validasi skrip, sebelum UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parse data OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verifikasi kepemilikan (tx harus ditandatangani oleh pemilik plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Periksa status plot (harus UNASSIGNED atau REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Paling banyak satu penugasan per plot per blok
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Buat penugasan baru
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Simpan data undo
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parse data OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verifikasi kepemilikan
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Dapatkan penugasan saat ini - harus dalam status ASSIGNED untuk dicabut
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Paling banyak satu pencabutan per plot per blok, dan tidak ada
            // untuk plot yang ditugaskan dalam blok yang sama
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Simpan status lama untuk undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Tandai sebagai dicabut
            ForgingAssignment revoked = *existing;
            revoked.revoked = true;
            revoked.revocation_txid = tx.GetHash();
            revoked.revocation_height = height;
            revoked.revocation_effective_height = height + consensus.nForgingRevocationDelay;

            view.UpdateForgingAssignment(revoked);
        }
    }
}
#endif

// UpdateCoins berjalan normal (secara otomatis melewati output OP_RETURN)
```

**Implementasi:** `src/validation.cpp:ConnectBlock()`

### Verifikasi Kepemilikan

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Periksa bahwa setidaknya satu input ditandatangani oleh pemilik plot dengan SIGHASH_ALL biasa
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Check if P2WPKH witness program matches plot address
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // Witness P2WPKH adalah <signature> <pubkey>; byte terakhir tanda tangan
            // adalah tipe hash. Validasi skrip memeriksa tanda tangan itu sendiri.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Hanya `SIGHASH_ALL` biasa yang mengotorisasi marker: `NONE` dan `SINGLE` tidak berkomitmen pada output OP_RETURN, dan `ALL|ANYONECANPAY` dikecualikan sebagai aturan yang sengaja dibuat lebih ketat.

**Implementasi:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Penundaan Aktivasi

Penugasan dan pencabutan memiliki penundaan aktivasi yang dapat dikonfigurasi untuk mencegah serangan reorg:

```cpp
// Parameter konsensus (dapat dikonfigurasi per jaringan)
// Nilai mainnet/testnet (waktu blok 2 menit); regtest menggunakan 4 dan 8
consensus.nForgingAssignmentDelay = 30;    // Penundaan aktivasi penugasan (~1 jam)
consensus.nForgingRevocationDelay = 720;   // Penundaan aktivasi pencabutan (~1 hari)
```

**Transisi Status:**
- Penugasan: `UNASSIGNED -> ASSIGNING (penundaan) -> ASSIGNED`
- Pencabutan: `ASSIGNED -> REVOKING (penundaan) -> REVOKED`

**Implementasi:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Validasi Mempool

Transaksi penugasan dan pencabutan divalidasi pada penerimaan mempool untuk menolak transaksi tidak valid sebelum propagasi jaringan.

### Pemeriksaan Tingkat Transaksi (CheckTransaction)

Dilakukan di `src/consensus/tx_check.cpp` tanpa akses status rantai:

1. **Maksimal Satu OP_RETURN POCX:** Transaksi tidak dapat berisi beberapa marker POCX/XCOP

**Implementasi:** `src/consensus/tx_check.cpp`

### Pemeriksaan Penerimaan Mempool (PreChecks)

Dilakukan di `src/validation.cpp` dengan akses status rantai penuh dan mempool:

#### Validasi Penugasan

1. **Kepemilikan Plot:** Transaksi harus ditandatangani oleh pemilik plot (SIGHASH_ALL biasa)
2. **Status Plot:** Plot harus UNASSIGNED (0) atau REVOKED (4)
3. **Konflik Mempool:** Tidak ada penugasan lain untuk plot ini di mempool (`assignment-conflict`), kecuali transaksi ini menggantikannya melalui RBF

#### Validasi Pencabutan

1. **Kepemilikan Plot:** Transaksi harus ditandatangani oleh pemilik plot (SIGHASH_ALL biasa)
2. **Penugasan Aktif:** Plot harus dalam status ASSIGNED (2) saja
3. **Konflik Mempool:** Tidak ada pencabutan lain untuk plot ini di mempool (`revocation-conflict`), kecuali transaksi ini menggantikannya melalui RBF

Transaksi penugasan dan pencabutan yang dibuat dompet memberi sinyal RBF, sehingga transaksi yang tersangkut dapat dinaikkan biayanya. Paket diperiksa dengan cara yang sama: dua transaksi dalam satu paket tidak boleh menargetkan plot yang sama (`package-assignment-conflict`).

**Implementasi:** `src/validation.cpp:PreChecks()`

### Pengusiran dari Mempool

Setelah sebuah blok terhubung atau reorg selesai, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` mengusir transaksi penugasan dan pencabutan yang status plotnya tidak lagi mengizinkannya pada tinggi berikutnya (misalnya, penugasan kedua untuk plot yang baru saja ditugaskan dalam blok tersebut).

**Implementasi:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Alur Validasi

```
Siaran Transaksi
       |
CheckTransaction() [tx_check.cpp]
  - Maks satu OP_RETURN POCX
       |
MemPoolAccept::PreChecks() [validation.cpp]
  - Verifikasi kepemilikan plot
  - Periksa status penugasan
  - Periksa konflik mempool
       |
   Valid -> Terima ke Mempool
   Tidak Valid -> Tolak (jangan propagasi)
       |
Penambangan Blok
       |
ConnectBlock() [validation.cpp]
  - Validasi ulang semua pemeriksaan (pertahanan berlapis)
  - Terapkan perubahan status
  - Catat info undo
```

### Pertahanan Berlapis

Semua pemeriksaan validasi mempool dijalankan ulang selama `ConnectBlock()` untuk melindungi terhadap:
- Serangan bypass mempool
- Blok tidak valid dari penambang jahat
- Kasus tepi selama skenario reorg

Validasi blok tetap otoritatif untuk konsensus.

## Pembaruan Database Atomik

### Arsitektur Tiga Lapis

```
+------------------------------------------+
|   CCoinsViewCache (Cache Memori)         |  <- Perubahan penugasan dilacak di memori
|   - Coins: cacheCoins                    |
|   - Assignments: pendingAssignments      |
|   - Pelacakan dirty: dirtyPlots          |
|   - Penghapusan: deletedAssignments      |
|   - Pelacakan memori: cachedAssignmentsUsage |
+------------------------------------------+
                    | Flush()
+------------------------------------------+
|   CCoinsViewDB (Lapisan Database)        |  <- Penulisan atomik tunggal
|   - BatchWrite(): UTXO + Assignments     |
+------------------------------------------+
                    | WriteBatch()
+------------------------------------------+
|   LevelDB (Penyimpanan Disk)             |  <- Jaminan ACID
|   - Transaksi atomik                     |
+------------------------------------------+
```

### Proses Flush

Ketika `view.Flush()` dipanggil selama koneksi blok:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Kumpulkan baris penugasan dari semua plot dirty
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Satu panggilan menyerahkan coin, penulisan penugasan, dan tombstone ke view dasar
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite melempar exception saat gagal, jadi sampai di sini berarti penulisan telah di-commit
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementasi:** `src/coins.cpp:Flush()`

### Penulisan Batch Database

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Tandai status transisi
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Tulis semua perubahan coin (flush besar dipecah menjadi beberapa batch)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Tambahkan perubahan penugasan ke batch terakhir
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Tandai status konsisten
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (melempar exception saat gagal)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // set kunci baris (plot, height, txid)
{
    // Tulis baris riwayat, lewati baris yang akan dihapus
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Hapus baris yang diberi tombstone; setiap tombstone menyebut baris fisiknya
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementasi:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Jaminan Atomisitas

- Penulisan dan penghapusan penugasan masuk ke batch coin terakhir dan di-commit secara atomik bersama marker `DB_BEST_BLOCK`
- Coin dan penugasan tidak pernah ditulis dalam operasi terpisah
- Jika flush terputus, pemulihan crash `DB_HEAD_BLOCKS` Bitcoin Core me-replay blok yang terdampak, membangun ulang coin maupun penugasan dari data blok (`ApplyAssignmentEffectsForReplay` di `src/pocx/assignments/replay.cpp`)

## Penanganan Reorganisasi

### Struktur Data Undo

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Penugasan ditambahkan (hapus saat undo)
        MODIFIED = 1,   // Penugasan dimodifikasi (pulihkan saat undo)
        REVOKED = 2     // Penugasan dicabut (batalkan pencabutan saat undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Status penuh sebelum perubahan
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Data undo UTXO
    std::vector<ForgingUndo> vforgingundo;  // Data undo penugasan
};
```

**Implementasi:** `src/undo.h`

### Proses DisconnectBlock

Ketika blok terputus selama reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... pemutusan UTXO standar ...

    // Baca data undo dari disk
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Batalkan perubahan penugasan (proses dalam urutan terbalik)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Penugasan ditambahkan - hapus
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Penugasan dicabut - pulihkan status tidak dicabut
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Penugasan dimodifikasi - pulihkan status sebelumnya
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementasi:** `src/validation.cpp:DisconnectBlock()`

### Manajemen Cache Selama Reorg

```cpp
class CCoinsViewCache {
private:
    // Cache penugasan
    mutable PendingAssignmentsMap pendingAssignments;      // plot -> baris penugasan yang tertunda
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Lacak plot yang dimodifikasi
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstone: baris (plot, height, txid) yang dihapus saat flush
    mutable size_t cachedAssignmentsUsage{0};              // Pelacakan memori

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Batalkan tombstone untuk baris fisik yang sama (tx ditambang ulang pada tinggi yang sama)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Buang baris dari pendingAssignments jika ada
        // 2. Beri tombstone pada setiap baris yang sudah di-flush dengan txid ini berdasarkan kunci fisiknya
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Catat peringatan ke log jika penugasan tidak ditemukan di kedua tempat
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Ganti di tempat baris tertunda yang sudah ada untuk txid ini (menjaga satu
        // baris per plot dan txid); tambahkan hanya jika belum ada
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementasi:** `src/coins.cpp`

## Antarmuka RPC

### Perintah Node (Tidak Memerlukan Dompet)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Mengembalikan status penugasan terkonfirmasi untuk alamat plot, pada tip saat ini atau pada `height` opsional:
```json
{
  "plot_address": "pocx1qplot...",
  "height": 130,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 100,
  "activation_height": 130,
  "revoked": false
}
```

- Penugasan yang dicabut juga melaporkan `revocation_txid`, `revocation_height`, dan `revocation_effective_height`
- Plot tanpa penugasan mengembalikan `has_assignment: false`, `state: "UNASSIGNED"`, dan `forging_address` kosong
- Ketika `height` tidak diberikan dan mempool memuat penugasan atau pencabutan yang belum terkonfirmasi untuk plot tersebut, objek `pending` ditambahkan: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` hanya untuk penugasan). Semua field lainnya tetap merupakan tampilan terkonfirmasi.

**Implementasi:** `src/pocx/rpc/assignments.cpp`

### Perintah Dompet (Memerlukan Dompet)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Membuat transaksi penugasan:
- Secara otomatis memilih UTXO terbesar dari alamat plot untuk membuktikan kepemilikan
- Membangun transaksi dengan output OP_RETURN + kembalian (kembalian dihilangkan jika nilainya akan menjadi dust)
- Menandatangani dengan kunci pemilik plot
- Menyiarkan ke jaringan

Mengembalikan `txid`, `hex`, `plot_address`, dan `forging_address`. `fee_rate` opsional dinyatakan dalam BTCX/kvB.

**Implementasi:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Membuat transaksi pencabutan:
- Secara otomatis memilih UTXO terbesar dari alamat plot untuk membuktikan kepemilikan
- Membangun transaksi dengan output OP_RETURN + kembalian (kembalian dihilangkan jika nilainya akan menjadi dust)
- Menandatangani dengan kunci pemilik plot
- Menyiarkan ke jaringan

Mengembalikan `txid`, `hex`, dan `plot_address`.

**Implementasi:** `src/pocx/rpc/assignments_wallet.cpp`

#### Transaksi yang Ditolak

Jika mempool lokal tidak menerima transaksi (misalnya `plot-not-available-for-assignment`, `cannot-revoke-inactive`, atau konflik mempool), kedua perintah gagal dengan `RPC_TRANSACTION_REJECTED` dan dompet mengabaikan (abandon) transaksi tersebut, sehingga input-nya dapat dibelanjakan kembali dan transaksi itu tidak dikirim ulang di kemudian hari. Dengan `-walletbroadcast=0` transaksi hanya dicatat di dompet dan tidak ada pemeriksaan yang dilakukan.

### Pembuatan Transaksi Dompet

Proses pembuatan transaksi dompet:

```cpp
1. Parse dan validasi alamat (harus P2WPKH bech32)
2. Bangun output OP_RETURN
3. Tentukan tarif biaya; hanya coin terkonfirmasi yang digunakan
4. Mulai dengan UTXO terbesar dari alamat plot (membuktikan kepemilikan)
5. Tambahkan input plot lainnya, lalu input dompet lainnya, sampai biaya tertutupi
6. Tambahkan output kembalian, atau tanpa kembalian jika kembalian akan menjadi dust
7. Tandatangani sekali dengan SIGHASH_ALL
8. RPC meng-commit dan menyiarkan transaksi
```

**Wawasan utama:** Dompet harus membelanjakan dari alamat plot untuk membuktikan kepemilikan, jadi secara otomatis memaksa pemilihan coin dari alamat itu.

**Implementasi:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Struktur File

### File Implementasi Inti

```
src/
├── coins.h                        # Struct ForgingAssignment, metode CCoinsViewCache
├── coins.cpp                      # Manajemen cache, penulisan batch
│
├── txdb.h                         # Metode penugasan CCoinsViewDB
├── txdb.cpp                       # Baca/tulis database
│
├── undo.h                         # Struktur ForgingUndo untuk reorg
│
├── validation.cpp                 # Integrasi ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Format OP_RETURN, parsing, verifikasi
    │   ├── opcodes.cpp            # Definisi marker, ops OP_RETURN, pemeriksaan kepemilikan
    │   ├── assignment_state.h     # Helper GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Fungsi kueri status penugasan
    │   ├── replay.h               # Reorg/replay efek penugasan
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (jalur reorg)
    │   ├── transactions.h         # API pembuatan transaksi dompet
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Perintah RPC node (tanpa dompet)
    │   ├── assignments.cpp        # RPC get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Perintah RPC dompet
    │   └── assignments_wallet.cpp # RPC create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, target dasar genesis, jadwal kompresi
```

> **Catatan:** Konstanta penundaan penugasan `nForgingAssignmentDelay` / `nForgingRevocationDelay` berada di `Consensus::Params` Bitcoin Core (`src/consensus/params.h`) dan diatur per-jaringan di `src/kernel/chainparams.cpp` — bukan di `pocx/consensus/params.h`.

## Karakteristik Kinerja

### Operasi Database

- **Dapatkan penugasan saat ini:** O(n) - pindai semua penugasan untuk alamat plot untuk menemukan yang terbaru
- **Dapatkan riwayat penugasan:** O(n) - iterasi semua penugasan untuk plot
- **Buat penugasan:** O(1) - sisipan tunggal
- **Cabut penugasan:** O(1) - pembaruan tunggal
- **Reorg (per penugasan):** O(1) - aplikasi data undo langsung

Di mana n = jumlah penugasan untuk plot (biasanya kecil, < 10)

### Penggunaan Memori

- **Per penugasan:** ~160 byte (struct ForgingAssignment)
- **Overhead cache:** Overhead hash map untuk pelacakan dirty
- **Blok tipikal:** <10 penugasan = <2 KB memori

### Penggunaan Disk

- **Per penugasan:** ~200 byte di disk (dengan overhead LevelDB)
- **10000 penugasan:** ~2 MB ruang disk
- **Dapat diabaikan dibandingkan set UTXO:** <0.001% dari chainstate tipikal

## Batasan Saat Ini dan Pekerjaan Masa Depan

### Pemangkasan Riwayat Penugasan

**Saat ini:** Semua penugasan disimpan tanpa batas

**Dampak:** ~200 byte per penugasan selamanya

**Masa depan:** Pemangkasan opsional penugasan yang sepenuhnya dicabut lebih lama dari N blok

**Catatan:** Tidak mungkin dibutuhkan - bahkan 1 juta penugasan = 200 MB

## Status Pengujian

### Pengujian yang Diimplementasikan

- Parsing dan validasi OP_RETURN
- Verifikasi kepemilikan
- Pembuatan penugasan ConnectBlock
- Pencabutan ConnectBlock
- Penanganan reorg DisconnectBlock
- Operasi baca/tulis database
- Transisi status (UNASSIGNED -> ASSIGNING -> ASSIGNED -> REVOKING -> REVOKED)
- Perintah RPC (get_assignment, create_assignment, revoke_assignment)
- Pembuatan transaksi dompet

### Area Cakupan Pengujian

- Unit test: `src/pocx/test/pocx_*_tests.cpp`
- Integration test: `test/pocx/functional/feature_pocx_*.py`

## Aturan Konsensus

### Aturan Pembuatan Penugasan

1. **Kepemilikan:** Transaksi harus ditandatangani oleh pemilik plot (input P2WPKH dari alamat plot, SIGHASH_ALL biasa)
2. **Status:** Plot harus dalam status UNASSIGNED atau REVOKED
3. **Format:** OP_RETURN valid dengan marker POCX + 2x alamat 20-byte
4. **Keunikan:** Satu penugasan aktif per plot pada satu waktu, dan paling banyak satu penugasan per plot per blok

### Aturan Pencabutan

1. **Kepemilikan:** Transaksi harus ditandatangani oleh pemilik plot (input P2WPKH dari alamat plot, SIGHASH_ALL biasa)
2. **Status:** Plot harus dalam status ASSIGNED (bukan ASSIGNING, REVOKING, atau REVOKED)
3. **Format:** OP_RETURN valid dengan marker XCOP + alamat 20-byte
4. **Keunikan:** Paling banyak satu pencabutan per plot per blok, dan tidak ada untuk plot yang ditugaskan dalam blok yang sama

### Aturan Aktivasi

- **Aktivasi penugasan:** `assignment_height + nForgingAssignmentDelay`
- **Aktivasi pencabutan:** `revocation_height + nForgingRevocationDelay`
- **Penundaan:** Dapat dikonfigurasi per jaringan (mainnet/testnet: 30 blok ≈ 1 jam untuk penugasan, 720 blok ≈ 1 hari untuk pencabutan; regtest: 4 dan 8)

### Validasi Blok

- Penugasan/pencabutan tidak valid -> blok ditolak (kegagalan konsensus)
- Output OP_RETURN secara otomatis dikecualikan dari set UTXO (perilaku Bitcoin standar)
- Pemrosesan penugasan terjadi sebelum pembaruan UTXO di ConnectBlock

## Kesimpulan

Sistem penugasan forging PoCX sebagaimana diimplementasikan menyediakan:

- **Kesederhanaan:** Transaksi Bitcoin standar, tanpa UTXO khusus
- **Hemat Biaya:** Tidak ada persyaratan dust, hanya biaya transaksi
- **Keamanan Reorg:** Data undo komprehensif memulihkan status yang benar
- **Pembaruan Atomik:** Konsistensi database melalui batch LevelDB
- **Riwayat Lengkap:** Jejak audit lengkap dari semua penugasan dari waktu ke waktu
- **Arsitektur Bersih:** Modifikasi Bitcoin Core minimal, kode PoCX terisolasi
- **Siap Produksi:** Sepenuhnya diimplementasikan, diuji, dan beroperasi

### Kualitas Implementasi

- **Organisasi kode:** Sangat baik - pemisahan jelas antara Bitcoin Core dan PoCX
- **Penanganan kesalahan:** Validasi konsensus komprehensif
- **Dokumentasi:** Komentar kode dan struktur terdokumentasi dengan baik
- **Pengujian:** Fungsionalitas inti diuji, integrasi diverifikasi

### Keputusan Desain Utama yang Divalidasi

1. Pendekatan hanya OP_RETURN (vs berbasis UTXO)
2. Penyimpanan database terpisah (vs Coin extraData)
3. Pelacakan riwayat penuh (vs hanya saat ini)
4. Kepemilikan oleh tanda tangan (vs pengeluaran UTXO)
5. Penundaan aktivasi (mencegah serangan reorg)

Sistem berhasil mencapai semua tujuan arsitektur dengan implementasi yang bersih dan dapat dipelihara.

---

[Sebelumnya: Konsensus dan Penambangan](3-consensus-and-mining.md) | [Daftar Isi](index.md) | [Berikutnya: Sinkronisasi Waktu](5-timing-security.md)
