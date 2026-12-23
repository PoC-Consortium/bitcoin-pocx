[← Sebelumnya: Format Plot](2-plot-format.md) | [📘 Daftar Isi](index.md) | [Berikutnya: Penugasan Forging →](4-forging-assignments.md)

---

# Bab 3: Proses Konsensus dan Penambangan Bitcoin-PoCX

Spesifikasi teknis lengkap mekanisme konsensus dan proses penambangan PoCX (Proof of Capacity generasi berikutnya) yang terintegrasi ke dalam Bitcoin Core.

---

## Daftar Isi

1. [Gambaran Umum](#gambaran-umum)
2. [Arsitektur Konsensus](#arsitektur-konsensus)
3. [Proses Penambangan](#proses-penambangan)
4. [Validasi Blok](#validasi-blok)
5. [Sistem Penugasan](#sistem-penugasan)
6. [Propagasi Jaringan](#propagasi-jaringan)
7. [Detail Teknis](#detail-teknis)
8. [Lampiran: Spesifikasi Algoritma](#lampiran-spesifikasi-algoritma)

---

## Gambaran Umum

Bitcoin-PoCX mengimplementasikan mekanisme konsensus Proof of Capacity murni sebagai pengganti lengkap untuk Proof of Work Bitcoin. Ini adalah rantai baru tanpa persyaratan kompatibilitas mundur.

**Properti Utama:**
- **Hemat Energi:** Penambangan menggunakan file plot yang sudah dihasilkan sebelumnya daripada hashing komputasi
- **Deadline Time-Bended:** Transformasi distribusi (eksponensial→Weibull, bentuk k=3) mengurangi varians waktu blok sambil mempertahankan rata-rata 120 detik
- **Dukungan Penugasan:** Pemilik plot dapat mendelegasikan hak forging ke alamat lain
- **Integrasi C++ Native:** Algoritma kriptografis diimplementasikan dalam C++ untuk validasi konsensus

**Alur Penambangan:**
```
Penambang Eksternal → get_mining_info → Hitung Nonce → submit_nonce ->
Antrian Forger → Tunggu Deadline → Forging Blok → Propagasi Jaringan ->
Validasi Blok → Ekstensi Rantai
```

---

## Arsitektur Konsensus

### Struktur Blok

Blok PoCX memperluas struktur blok Bitcoin dengan field konsensus tambahan:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed plot (32 byte)
    std::array<uint8_t, 20> account_id;       // Alamat plot (hash160 20-byte)
    uint32_t compression;                     // Tingkat penskalaan; harus berada dalam [min, target] untuk tinggi blok (saat ini 1-2, paling tinggi 7)
    uint64_t nonce;                           // Nonce penambangan (64-bit)
    uint64_t quality;                         // Kualitas yang diklaim (output hash PoC)
};

class CBlockHeader {
    // Field Bitcoin standar
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Field konsensus PoCX (menggantikan nBits dan nNonce)
    int nHeight;                              // Tinggi blok (validasi bebas konteks)
    uint256 generationSignature;              // Tanda tangan generasi (entropi penambangan)
    uint64_t nBaseTarget;                     // Parameter kesulitan (kebalikan kesulitan)
    PoCXProof pocxProof;                      // Bukti penambangan

    // Field tanda tangan blok
    std::array<uint8_t, 33> vchPubKey;        // Kunci publik terkompresi (33 byte)
    std::array<uint8_t, 65> vchSignature;     // Tanda tangan kompak (65 byte)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transaksi
};
```

**Catatan:** Tanda tangan (`vchSignature`) dikecualikan dari komputasi hash blok untuk mencegah maleabilitas.

**Implementasi:** `src/primitives/block.h`

### Tanda Tangan Generasi

Tanda tangan generasi menciptakan entropi penambangan dan mencegah serangan prakomputasi.

**Kalkulasi:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Blok Genesis:** Menggunakan tanda tangan generasi awal yang di-hardcode

**Implementasi:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (dipanggil dari `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base Target (Kesulitan)

Base target adalah kebalikan dari kesulitan - nilai lebih tinggi berarti penambangan lebih mudah.

**Algoritma Penyesuaian:**
- Target waktu blok: 120 detik (semua jaringan)
- Interval penyesuaian: Setiap blok
- Menggunakan rata-rata bergerak dari base target terbaru
- Dibatasi untuk mencegah ayunan kesulitan ekstrem

**Implementasi:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (dihitung di `src/node/blockstorage.cpp` saat entri indeks blok dibuat dan di-cache sebagai `CBlockIndex::nNextBaseTarget`); ukuran jendela di `src/consensus/params.h`

### Tingkat Penskalaan

PoCX mendukung proof-of-work yang dapat diskalakan dalam file plot melalui tingkat penskalaan (Xn).

Dalam kode, field RPC, dan nama kesalahan, tingkat penskalaan disebut *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Kedua kata itu berarti hal yang sama.

**Batas Dinamis:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Tingkat minimum yang diterima
    uint32_t nPoCXTargetCompression;  // Tingkat yang direkomendasikan
};
```

**Jadwal Peningkatan Penskalaan:**
- Pada halving 1, 3, 7, 15, dan 31 (kira-kira tahun 4, 12, 28, 60, dan 124), tingkat minimum dan tingkat target masing-masing naik 1
- Mempertahankan margin keamanan antara pembuatan plot dan biaya pencarian
- Tingkat penskalaan maksimum: 7 (target = min + 1, dengan min dibatasi pada 6)

**Implementasi:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Proses Penambangan

### 1. Pengambilan Informasi Penambangan

**Perintah RPC:** `get_mining_info`

**Proses:**
1. Panggil `GetNewBlockContext(chainman)` untuk mengambil status blockchain saat ini
2. Hitung batas kompresi dinamis untuk tinggi saat ini
3. Kembalikan parameter penambangan

**Respons:**
```json
{
  "generation_signature": "abc123...",
  "base_target": 18325193796,
  "height": 12345,
  "block_hash": "def456...",
  "target_quality": 18446744073709551615,
  "minimum_compression_level": 1,
  "target_compression_level": 2
}
```

Hanya field khusus PoCX yang ditampilkan. Respons juga memuat field `getmininginfo` standar: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, dan secara opsional `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementasi:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Catatan:**
- `cs_main` ditahan selama panggilan berlangsung
- `target_quality` selalu bernilai maksimum uint64 (tidak digunakan)
- `block_hash` adalah hash tip; nilai ini harus dikirim kembali dalam `submit_nonce` dan merupakan indikator keusangan

### 2. Penambangan Eksternal

**Tanggung jawab penambang eksternal:**
1. Baca file plot dari disk
2. Hitung scoop berdasarkan tanda tangan generasi dan tinggi
3. Temukan nonce dengan deadline terbaik
4. Kirim ke node via `submit_nonce`

**Format File Plot:**
- Berbasis format POC2 (Burstcoin)
- Ditingkatkan dengan perbaikan keamanan dan peningkatan skalabilitas

**Implementasi Penambang:** Eksternal (contoh, berbasis Scavenger)

### 3. Pengiriman dan Validasi Nonce

**Perintah RPC:** `submit_nonce`

**Parameter:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (opsional)
```

- `raw_quality` bersifat informatif: node menghitung ulang kualitas dan tidak menggunakan nilai yang dikirimkan
- `coinbase_outputs` adalah pembagian pembayaran pool opsional, berupa array `{address, amount_sat}`

**Hasil:** `{ "raw_quality": ..., "poc_time": ... }` (kualitas yang dihitung dan waktu forge Time Bended dalam detik)

**Alur Validasi (Urutan yang Dioptimalkan):**

#### Langkah 1: Validasi Format Cepat
```cpp
// ID akun: 40 karakter hex = 20 byte
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 karakter hex = 32 byte
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Langkah 2: Akuisisi Konteks
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Mengembalikan: height, generation_signature, base_target, block_hash
```

**Penguncian:** `cs_main` diambil sebentar selama akuisisi konteks dan verifikasi dompet

#### Langkah 3: Validasi Konteks
```cpp
// Pemeriksaan tinggi
if (height != context.height) reject;

// Pemeriksaan hash blok
if (block_hash != context.block_hash) reject;

// Pemeriksaan tanda tangan generasi
if (submitted_gen_sig != context.generation_signature) reject;

// Pemeriksaan base target
if (base_target != context.base_target) reject;
```

#### Langkah 4: Verifikasi Dompet
```cpp
// Tentukan penanda tangan efektif (mempertimbangkan penugasan)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Periksa setiap dompet yang dimuat untuk kunci privat penanda tangan efektif
// haveAccountKey() mengembalikan Available, Locked, atau Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Dukungan Penugasan:** Pemilik plot dapat menugaskan hak forging ke alamat lain. Dompet harus memiliki kunci untuk penanda tangan efektif, tidak harus pemilik plot. Satu dompet dengan kunci yang tersedia sudah cukup; dompet yang terkunci dilaporkan secara terpisah agar operator dapat membukanya.

#### Langkah 5: Validasi Kompresi
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Langkah 6: Validasi Bukti
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 byte
    block_height,
    nonce,
    seed,                // 32 byte
    compression,
    &result             // Output: kualitas
);
```

**Algoritma:**
1. Dekode tanda tangan generasi dari hex
2. Hitung kualitas pada tingkat kompresi yang ditentukan
3. Hitung deadline mentah = quality / base_target (tanpa pemeriksaan ambang batas)
4. Kembalikan nilai kualitas mentah

**Implementasi:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Langkah 7: Kalkulasi Time Bending
```cpp
// Deadline mentah yang disesuaikan kesulitan (detik)
uint64_t raw_deadline = quality / base_target;

// Deadline time-bended (detik), dikembalikan ke penambang sebagai poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Formula Time Bending:**
```
Y = scale * (X^(1/3))
di mana:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Tujuan:** Mengubah distribusi eksponensial ke Weibull (bentuk k=3). Solusi yang sangat baik di-forge lebih lambat (jaringan punya waktu untuk memindai disknya) dan solusi buruk di-forge lebih cepat. Ini memperpendek blok panjang sambil mempertahankan rata-rata 120 detik.

**Implementasi:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Langkah 8: Pengiriman ke Forger
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // satu-satunya indikator keusangan
    coinbase_outputs  // pembagian pembayaran pool opsional (kosong = satu output)
);
```

**Desain Berbasis Antrian:**
- Pengiriman ditambahkan ke antrian (ditolak jika antrian penuh — `MAX_QUEUE_SIZE` = 1000, kesalahan `"Submission queue is full, please try again later"`)
- RPC segera kembali
- Thread pekerja memproses secara asinkron

**Implementasi:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Pemrosesan Antrian Forger

**Arsitektur:**
- Thread pekerja persisten tunggal
- Antrian pengiriman FIFO
- Status forging dilindungi oleh `m_forging_mutex` (ditulis oleh thread pekerja, dibaca oleh callback defensive-forge dari validasi)
- `cs_main` hanya diambil sebentar, tidak pernah ditahan saat menunggu

**Loop Utama Thread Pekerja:**
```cpp
while (!shutdown) {
    // 1. Permintaan defensive forge (prioritas tertinggi)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Periksa pengiriman yang diantri
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Tunggu deadline atau pengiriman baru
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // terbangun setidaknya setiap 30 detik
    }
}
```

**Defensive Forging:** Ketika blok pesaing untuk tip yang sama tiba, validasi memanggil `TryDefensiveForge()` melalui callback yang terdaftar. Jika solusi lokal memiliki kualitas yang lebih baik (lebih rendah), thread pekerja langsung mem-forge alih-alih menunggu deadline-nya, dan blok yang masuk ditolak dengan `"pocx-defensive-forge"`. Lihat [Bab 5: Sinkronisasi Waktu dan Keamanan](5-timing-security.md#mekanisme-defensive-forging).

**Logika ProcessSubmission:**
```
1. Dapatkan konteks segar: GetNewBlockContext(*chainman)

2. Pemeriksaan keusangan (buang diam-diam):
   - block_hash tidak cocok → buang (mencakup tinggi, gen_sig, dan reorg)

3. Hitung deadline Time Bended:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Perbandingan kualitas (lebih rendah = lebih baik):
   - Jika quality >= current_best untuk tip yang sama → buang

5. Perbarui status forging:
   - Batalkan forging yang ada (jika lebih baik ditemukan)
   - Simpan: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Hitung: forge_time = tip_block_time + deadline
   - Simpan hash tip untuk deteksi reorg
```

**Implementasi:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Tunggu Deadline dan Forging Blok

**WaitForDeadlineOrNewSubmission:**

**Kondisi Tunggu:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Ketika Deadline Tercapai - Validasi Konteks Segar:**
```
1. Dapatkan konteks saat ini: GetNewBlockContext(*chainman)

2. Validasi hash tip (mencakup tinggi, gen_sig, dan reorg):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Kasus tepi base target:
   if (forging_base_target != current_base_target) {
       // Hitung ulang deadline dengan base target baru
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Tunggu lagi
   }

4. Semua valid → ForgeBlock()
```

**Proses ForgeBlock:**

```
1. Tentukan penanda tangan efektif (dukungan penugasan):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Buat skrip coinbase:
   coinbase_script = P2WPKH(effective_signer);  // Bayar penanda tangan efektif

3. Buat template blok:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Pembagian pembayaran pool opsional:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // sisanya ke penanda tangan efektif

5. Tambahkan bukti PoCX:
   block.pocxProof.account_id = plot_address;    // Alamat plot asli
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Hitung ulang merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Hanya untuk defensive forging: majukan nTime ke deadline asli (sebelum penandatanganan)

8. Tandatangani blok (wallet->signPoCXBlock):
   // Gunakan kunci penanda tangan efektif (mungkin berbeda dari pemilik plot)
   block.vchPubKey = effective_signer_pubkey;    // diatur lebih dulu, hash blok mencakupnya
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Kirim ke rantai:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Penanganan hasil:
   if (accepted) {
       log_success();
       reset_forging_state();  // Siap untuk blok berikutnya
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementasi:**
- Orkestrasi: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Langkah 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Penandatanganan: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Keputusan Desain Utama:**
- Coinbase secara default membayar penanda tangan efektif (satu output, menghormati penugasan); pembagian `coinbase_outputs` opsional membayar output yang tercantum dan mengirim sisanya ke penanda tangan efektif. Tujuan coinbase tidak ditegakkan oleh konsensus
- Bukti berisi alamat plot asli (untuk validasi)
- Tanda tangan dari kunci penanda tangan efektif (bukti kepemilikan)
- Pembuatan template menyertakan transaksi mempool secara otomatis

---

## Validasi Blok

### Alur Validasi Blok Masuk

Ketika blok diterima dari jaringan atau dikirim secara lokal, ia menjalani validasi dalam beberapa tahap:

### Tahap 1: Validasi Header (CheckBlockHeader)

**Validasi Bebas Konteks:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Validasi PoCX (ketika ENABLE_POCX didefinisikan, fCheckPOW diatur, dan tinggi > 0):**

1. **Validasi Tanda Tangan**: Verifikasi tanda tangan blok via `VerifyPoCXBlockCompactSignature()` (kesalahan: `"bad-pocx-sig"`)
2. **Pemeriksaan Rentang Kompresi**: Verifikasi `compression` berada dalam batas dari `GetPoCXCompressionBounds()` (kesalahan: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Validasi bukti PoC penuh via `ValidateProofOfCapacity()` (kesalahan: `"bad-pocx-proof"`)
4. **Kecocokan Kualitas**: Kualitas yang dikirimkan harus cocok dengan kualitas yang dihitung (kesalahan: `"bad-pocx-quality-mismatch"`)

Langkah 3 dan 4 dilewati ketika `skip_pocx_proof` diatur, yaitu ketika bukti header sudah divalidasi (validasi batch selama sinkronisasi header, `src/pocx/consensus/batch_validation.cpp`). Di regtest, bukti sintetis deterministik diterima sebagai gantinya (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementasi:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Tahap 2: Validasi Blok (CheckBlock)

**Validasi:**
- Kebenaran merkle root
- Validitas transaksi
- Persyaratan coinbase
- Batas ukuran blok
- Aturan konsensus Bitcoin standar

**Implementasi:** `src/validation.cpp:CheckBlock()`

### Tahap 3: Validasi Header Kontekstual (ContextualCheckBlockHeader)

**Validasi Khusus PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Langkah 1: Validasi tinggi blok
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Langkah 2: Validasi tanda tangan generasi
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Langkah 3: Validasi base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Langkah 4: Stempel waktu tidak terlalu jauh di masa depan (MAX_FUTURE_BLOCK_TIME = 15 detik)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Langkah 5: Stempel waktu tidak mundur
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Langkah 6: Verifikasi waktu deadline (deadline time-bended <= waktu yang berlalu)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Langkah 7: Defensive forging (bukan aturan validitas, peer tidak dihukum)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Langkah Validasi:**
1. **Tinggi:** Harus sama dengan tinggi sebelumnya + 1
2. **Tanda Tangan Generasi:** Harus cocok dengan nilai yang dihitung dari blok sebelumnya
3. **Base Target:** Harus cocok dengan nilai yang telah dihitung sebelumnya dari blok sebelumnya
4. **Batas Masa Depan:** Stempel waktu paling banyak 15 detik di depan jam lokal
5. **Waktu Monoton:** Stempel waktu tidak lebih awal dari stempel waktu blok sebelumnya
6. **Waktu Deadline:** Deadline time-bended harus ≤ waktu yang berlalu
7. **Defensive Forging:** Blok ditolak jika forger lokal memegang solusi yang lebih baik untuk tip yang sama (lihat [Bab 5](5-timing-security.md#mekanisme-defensive-forging))

**Implementasi:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Tahap 4: Koneksi Blok (ConnectBlock)

**Validasi Kontekstual Penuh:**

```cpp
#ifdef ENABLE_POCX
    // Validasi tanda tangan yang diperluas dengan dukungan penugasan
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Validasi Tanda Tangan yang Diperluas:**
1. Lakukan validasi tanda tangan dasar
2. Ekstrak ID akun dari pubkey yang dipulihkan
3. Dapatkan penanda tangan efektif untuk alamat plot: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verifikasi akun pubkey cocok dengan penanda tangan efektif

**Logika Penugasan:**
```cpp
// Fungsi murni: pemanggil menyelesaikan penugasan melalui
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) dan meneruskannya
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Kembalikan penanda tangan yang ditugaskan
    }

    return plotAddress;  // Tidak ada penugasan - pemilik plot menandatangani
}
```

**Implementasi:**
- Koneksi: `src/validation.cpp:ConnectBlock()`
- Validasi yang diperluas: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Logika penugasan: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Tahap 5: Aktivasi Rantai

**Alur ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validasi dan simpan ke disk
    2. ActivateBestChain → Perbarui chain tip jika ini rantai terbaik
    3. Beritahu jaringan tentang blok baru
```

**Implementasi:** `src/validation.cpp:ProcessNewBlock()`

### Ringkasan Validasi

**Jalur Validasi Lengkap:**
```
Terima Blok
    ↓
CheckBlockHeader (tanda tangan, kompresi, bukti PoC, kecocokan kualitas)
    ↓
CheckBlock (transaksi, merkle)
    ↓
ContextualCheckBlockHeader (tinggi, gen sig, base target, deadline)
    ↓
ConnectBlock (tanda tangan diperluas dengan penugasan, transisi status)
    ↓
ActivateBestChain (penanganan reorg, ekstensi rantai)
    ↓
Propagasi Jaringan
```

---

## Sistem Penugasan

### Gambaran Umum

Penugasan memungkinkan pemilik plot untuk mendelegasikan hak forging ke alamat lain sambil mempertahankan kepemilikan plot.

**Kasus Penggunaan:**
- Penambangan pool (plot menugaskan ke alamat pool)
- Penyimpanan dingin (kunci penambangan terpisah dari kepemilikan plot)
- Penambangan multi-pihak (infrastruktur bersama)

### Arsitektur Penugasan

**Desain Hanya OP_RETURN:**
- Penugasan disimpan dalam output OP_RETURN (tanpa UTXO)
- Tidak ada persyaratan pengeluaran (tidak ada dust, tidak ada biaya untuk menyimpan)
- Dilacak di status diperluas CCoinsViewCache
- Diaktifkan setelah periode penundaan (default: 30 blok; 4 di regtest)

**Status Penugasan:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Tidak ada penugasan
    ASSIGNING = 1,   // Penugasan menunggu aktivasi (periode penundaan)
    ASSIGNED = 2,    // Penugasan aktif, forging diizinkan
    REVOKING = 3,    // Pencabutan menunggu (periode penundaan, masih aktif)
    REVOKED = 4      // Pencabutan selesai, penugasan tidak lagi aktif
};
```

### Membuat Penugasan

**Format Transaksi:**
```cpp
Transaction {
    inputs: [...]  // setidaknya satu input P2WPKH dari alamat plot (membuktikan kepemilikan)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // satu push 44 byte (ASSIGNMENT_MARKER)
    ]
}
```

**Aturan Validasi:**
1. Input harus ditandatangani oleh pemilik plot (membuktikan kepemilikan): input P2WPKH dari alamat plot yang ditandatangani dengan SIGHASH_ALL biasa
2. OP_RETURN berisi data penugasan yang valid
3. Plot harus UNASSIGNED atau REVOKED
4. Tidak ada penugasan duplikat yang tertunda di mempool, dan paling banyak satu penugasan per plot dalam satu blok
5. Biaya transaksi minimum dibayar

**Aktivasi:**
- Penugasan menjadi ASSIGNING pada tinggi konfirmasi
- Menjadi ASSIGNED setelah periode penundaan (4 blok regtest, 30 blok mainnet)
- Penundaan mencegah penugasan ulang cepat selama perlombaan blok

**Implementasi:** `src/pocx/assignments/opcodes.h`, validasi di ConnectBlock

### Mencabut Penugasan

**Format Transaksi:**
```cpp
Transaction {
    inputs: [...]  // setidaknya satu input P2WPKH dari alamat plot (membuktikan kepemilikan)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // satu push 24 byte (REVOCATION_MARKER)
    ]
}
```

**Aturan Validasi:**
1. Bukti kepemilikan yang sama seperti untuk penugasan
2. Plot harus ASSIGNED (kesalahan: `"cannot-revoke-inactive"`); penugasan yang masih dalam penundaan aktivasi tidak dapat dicabut
3. Paling banyak satu pencabutan per plot dalam satu blok, dan tidak dalam blok yang sama dengan penugasan untuk plot tersebut

**Efek:**
- Status bertransisi ke REVOKING
- Setelah `nForgingRevocationDelay` blok (720 mainnet, 8 regtest), bertransisi ke REVOKED
- Pemilik plot dapat melakukan forging lagi setelah pencabutan berlaku efektif
- Dapat membuat penugasan baru setelahnya

### Validasi Penugasan Selama Penambangan

**Penentuan Penanda Tangan Efektif:**
```cpp
// Dalam validasi submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Dalam forging blok
coinbase_script = P2WPKH(effective_signer);  // Secara default hadiah masuk ke sini

// Dalam tanda tangan blok
signature = effective_signer_key.SignCompact(hash);  // Harus menandatangani dengan penanda tangan efektif
```

**Validasi Blok:**
```cpp
// Dalam VerifyPoCXBlockCompactSignature (diperluas)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Properti Utama:**
- Bukti selalu berisi alamat plot asli
- Tanda tangan harus dari penanda tangan efektif
- Coinbase secara default membayar penanda tangan efektif (pembagian `coinbase_outputs` opsional, sisanya ke penanda tangan efektif; tidak ditegakkan oleh konsensus)
- Validasi menggunakan status penugasan pada tinggi blok

---

## Propagasi Jaringan

### Pengumuman Blok

**Protokol P2P Bitcoin Standar:**
1. Blok yang di-forge dikirim via `ProcessNewBlock()`
2. Blok divalidasi dan ditambahkan ke rantai
3. Notifikasi jaringan: `m_options.signals->BlockConnected()`
4. Lapisan P2P menyiarkan blok ke peer

**Implementasi:** net_processing Bitcoin Core standar

### Relay Blok

**Compact Blocks (BIP 152):**
- Digunakan untuk propagasi blok yang efisien
- Hanya ID transaksi yang dikirim awalnya
- Peer meminta transaksi yang hilang

**Relay Blok Penuh:**
- Fallback ketika compact block gagal
- Data blok lengkap ditransmisikan

### Reorganisasi Rantai

**Penanganan Reorg:**
```cpp
// Di thread pekerja forger
if (current_tip_hash != stored_tip_hash) {
    // Reorganisasi rantai terdeteksi
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Tingkat Blockchain:**
- Penanganan reorg Bitcoin Core standar
- Rantai terbaik ditentukan oleh chainwork
- Blok yang terputus dikembalikan ke mempool

---

## Detail Teknis

### Pencegahan Deadlock

**Pola Deadlock ABBA (Dicegah):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Solusi:**
1. **submit_nonce:** `cs_main` diambil sebentar dua kali, tidak pernah ditahan selama validasi bukti
   - `GetNewBlockContext()` menangani penguncian secara internal
   - Akuisisi singkat kedua untuk pencarian penugasan
   - Semua validasi sebelum pengiriman forger

2. **Forger:** Arsitektur berbasis antrian
   - Thread pekerja tunggal (di-join saat shutdown)
   - Konteks segar pada setiap akses
   - `cs_main` hanya diambil untuk pencarian tip yang singkat, tidak pernah saat menahan `cs_wallet`

3. **Pemeriksaan dompet:** Dilakukan sebelum operasi mahal
   - Penolakan awal jika tidak ada kunci tersedia
   - Terpisah dari akses status blockchain

### Optimasi Kinerja

**Validasi Gagal-Cepat:**
```
1. Pemeriksaan format (segera)
2. Validasi konteks (ringan)
3. Verifikasi dompet (lokal)
4. Validasi bukti (SIMD mahal)
```

**Pengambilan Konteks Tunggal:**
- Satu panggilan `GetNewBlockContext()` per pengiriman
- Cache hasil untuk beberapa pemeriksaan
- Satu akuisisi cs_main singkat tambahan (pencarian penugasan di RPC, waktu tip di forger)

**Efisiensi Antrian:**
- Struktur pengiriman ringan
- Tidak ada base_target/deadline dalam antrian (dihitung ulang segar)
- Footprint memori minimal

### Penanganan Keusangan

**Desain Forger "Bodoh":**
- Tidak ada langganan event validation-interface (satu-satunya hook adalah callback defensive-forge yang dipanggil dari validasi header)
- Validasi malas saat diperlukan
- Pembuangan diam untuk pengiriman usang

**Manfaat:**
- Arsitektur sederhana
- Tidak ada sinkronisasi kompleks
- Robust terhadap kasus tepi

**Kasus Tepi yang Ditangani:**
- Perubahan hash tip (blok baru, tinggi baru, tanda tangan generasi baru) → buang
- Perubahan base target → hitung ulang deadline
- Reorg → reset status forging

### Detail Kriptografis

**Tanda Tangan Generasi:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash Tanda Tangan Blok:**
```cpp
// Menggunakan HashWriter (double-SHA256) dengan serialisasi Bitcoin (string berawalan panjang)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Format Tanda Tangan Kompak:**
- 65 byte: [recovery_id][r][s]
- Memungkinkan pemulihan kunci publik
- Digunakan untuk efisiensi ruang

**ID Akun:**
- HASH160 20-byte dari kunci publik terkompresi
- Hash kunci 20-byte yang sama dengan witness program P2WPKH; PoCX hanya menerima alamat P2WPKH (bech32)

### Batasan yang Diketahui

1. Tidak ada metrik kinerja (tingkat pengiriman, distribusi deadline)
2. Tidak ada kategorisasi kesalahan detail untuk penambang
3. Kueri status forger terbatas (deadline saat ini, kedalaman antrian)

---

## Referensi Kode

**Implementasi Inti:**
- Antarmuka RPC: `src/pocx/rpc/mining.cpp`
- Antrian Forger: `src/pocx/mining/scheduler.cpp`
- Validasi Bukti: `src/pocx/consensus/proof.cpp`
- Validasi Tanda Tangan: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Validasi Blok: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Logika Penugasan: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Manajemen Konteks: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Struktur Data:**
- Format Blok: `src/primitives/block.h`
- Parameter Konsensus: `src/consensus/params.h`
- Pelacakan Penugasan: `src/coins.h` (ekstensi CCoinsViewCache)

---

## Lampiran: Spesifikasi Algoritma

### Formula Time Bending

**Definisi Matematis:**
```
raw_deadline = quality / base_target  (mentah)

time_bended_deadline = scale * (raw_deadline)^(1/3)

di mana:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementasi:**
- Aritmetika fixed-point (format Q42)
- Kalkulasi akar pangkat tiga hanya integer
- Dioptimalkan untuk aritmetika 256-bit

### Kalkulasi Kualitas

**Proses:**
1. Turunkan indeks scoop (0–4095) dari tanda tangan generasi dan tinggi
2. Dapatkan scoop tersebut dari nonce pada tingkat penskalaan yang diklaim: penambang membacanya dari plot, validator menghasilkannya kembali (XOR dari 2^level nonce dasar)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Hasilnya adalah kualitas (lebih rendah lebih baik)

**Penskalaan:**
- Level X0: Baseline POC2 (teoritis)
- Level X1: Baseline XOR-transpose
- Level Xn: 2^(n-1) × pekerjaan X1 tertanam
- Penskalaan lebih tinggi = lebih banyak pekerjaan pembuatan plot

### Penyesuaian Base Target

**Penyesuaian setiap blok:**
1. Hitung rata-rata bergerak dari base target terbaru
2. Hitung rentang waktu aktual vs rentang waktu target untuk jendela bergulir
3. Sesuaikan base target secara proporsional
4. Batasi untuk mencegah ayunan ekstrem

**Formula:**
```
avg_base_target = moving_average(base target terbaru)

// Koreksi hibrida: waktu jam dinding disesuaikan dengan deadline bended
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target dari setiap blok dalam jendela (deadline mentahnya, tanpa bending)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // tidak pernah lebih mudah dari genesis
new_base_target = max(new_base_target, 1)
```

Blok setelah genesis menggunakan base target genesis tanpa perubahan.

---

*Dokumentasi ini mencerminkan implementasi konsensus PoCX per v31.3.1-pocx (Desember 2026).*

---

[← Sebelumnya: Format Plot](2-plot-format.md) | [📘 Daftar Isi](index.md) | [Berikutnya: Penugasan Forging →](4-forging-assignments.md)
