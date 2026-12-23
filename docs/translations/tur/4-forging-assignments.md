[← Önceki: Konsensüs ve Madencilik](3-consensus-and-mining.md) | [📘 İçindekiler](index.md) | [Sonraki: Zaman Senkronizasyonu →](5-timing-security.md)

---

# Bölüm 4: PoCX Dövme Atama Sistemi

## Yönetici Özeti

Bu belge, OP_RETURN tabanlı mimari kullanan **uygulanmış** PoCX dövme atama sistemini tanımlar. Sistem, plot sahiplerinin dövme haklarını zincir üstü işlemler aracılığıyla ayrı adreslere devretmelerine olanak tanır; tam yeniden düzenleme güvenliği ve atomik veritabanı işlemleri ile.

**Durum:** ✅ Tam Olarak Uygulanmış ve İşlevsel

## Temel Tasarım Felsefesi

**Anahtar İlke:** Atamalar izinlerdir, varlık değil

- İzlenmesi veya harcanması gereken özel UTXO yok
- Atama durumu UTXO kümesinden ayrı olarak depolanır
- Sahiplik, UTXO harcaması değil, işlem imzasıyla kanıtlanır
- Tam denetim izi için tam geçmiş takibi
- LevelDB toplu yazımları aracılığıyla atomik veritabanı güncellemeleri

## İşlem Yapısı

### Atama İşlem Formatı

```
Girişler:
  En az bir giriş, plot adresine ait bir P2WPKH çıktısını harcamalı ve
  düz SIGHASH_ALL ile imzalanmış olmalıdır (sahipliği kanıtlar + ücretleri öder).
  Cüzdan bu girişi ilk sıraya koyar; ek girişler ücretleri karşılayabilir.

Çıktılar:
  [0]: OP_RETURN (POCX işareti + plot adresi + dövme adresi)
       Format: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Boyut: toplam 46 bayt (1 bayt OP_RETURN + 1 bayt uzunluk + 44 bayt veri)
       Değer: 0 BTC (harcanamaz, UTXO kümesine eklenmez)

  [1]: Kullanıcıya para üstü (isteğe bağlı, standart P2WPKH)
```

**Uygulama:** `src/pocx/assignments/opcodes.cpp`

### İptal İşlem Formatı

```
Girişler:
  En az bir giriş, plot adresine ait bir P2WPKH çıktısını harcamalı ve
  düz SIGHASH_ALL ile imzalanmış olmalıdır (sahipliği kanıtlar + ücretleri öder).
  Cüzdan bu girişi ilk sıraya koyar; ek girişler ücretleri karşılayabilir.

Çıktılar:
  [0]: OP_RETURN (XCOP işareti + plot adresi)
       Format: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Boyut: toplam 26 bayt (1 bayt OP_RETURN + 1 bayt uzunluk + 24 bayt veri)
       Değer: 0 BTC (harcanamaz, UTXO kümesine eklenmez)

  [1]: Kullanıcıya para üstü (isteğe bağlı, standart P2WPKH)
```

**Uygulama:** `src/pocx/assignments/opcodes.cpp`

### İşaretler

- **Atama İşareti:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **İptal İşareti:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Uygulama:** `src/pocx/assignments/opcodes.cpp`

### Temel İşlem Özellikleri

- Standart Bitcoin işlemleri (protokol değişikliği yok)
- OP_RETURN çıktıları kanıtlanabilir şekilde harcanamaz (asla UTXO kümesine eklenmez)
- Plot sahipliği, plot adresinden harcama yapan herhangi bir giriş üzerindeki SIGHASH_ALL imzası ile kanıtlanır
- Düşük maliyet (~200 bayt, tipik olarak <0.0001 BTC ücret)
- Cüzdan, sahipliği kanıtlamak için plot adresinden en büyük UTXO'yu otomatik olarak seçer

## Veritabanı Mimarisi

### Depolama Yapısı

Tüm atama verileri, UTXO kümesiyle aynı LevelDB veritabanında (`chainstate/`) depolanır, ancak ayrı anahtar önekleriyle:

```
chainstate/ LevelDB:
├─ UTXO Kümesi (Bitcoin Core standardı)
│  └─ 'C' öneki: COutPoint → Coin
│
└─ Atama Durumu (PoCX eklemeleri)
   └─ 'A' öneki: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Tam geçmiş: plot başına zaman içindeki tüm atamalar
```

**Uygulama:** `src/txdb.cpp`

### ForgingAssignment Yapısı

```cpp
struct ForgingAssignment {
    // Kimlik
    std::array<uint8_t, 20> plotAddress;      // Plot sahibi (20 baytlık P2WPKH hash)
    std::array<uint8_t, 20> forgingAddress;   // Dövme hakları sahibi (20 baytlık P2WPKH hash)

    // Atama yaşam döngüsü
    uint256 assignment_txid;                   // Atamayı oluşturan işlem
    int assignment_height;                     // Oluşturulduğu blok yüksekliği
    int assignment_effective_height;           // Aktif olduğu zaman (yükseklik + gecikme)

    // İptal yaşam döngüsü
    bool revoked;                              // İptal edildi mi?
    uint256 revocation_txid;                   // İptal eden işlem
    int revocation_height;                     // İptal edildiği blok yüksekliği
    int revocation_effective_height;           // İptalin geçerli olduğu zaman (yükseklik + gecikme)

    // Durum sorgulama yöntemleri
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Uygulama:** `src/coins.h`

### Atama Durumları

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Atama yok
    ASSIGNING = 1,   // Atama oluşturuldu, aktivasyon gecikmesi bekleniyor
    ASSIGNED = 2,    // Atama aktif, dövme izinli
    REVOKING = 3,    // İptal edildi, ancak gecikme süresi boyunca hala aktif
    REVOKED = 4      // Tamamen iptal edildi, artık aktif değil
};
```

**Uygulama:** `src/coins.h`

### Veritabanı Anahtarları

```cpp
// Geçmiş anahtarı: tam atama kaydını depolar
// Anahtar formatı: (önek, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plot adresi (20 bayt)
    int assignment_height;                // Sıralama optimizasyonu için yükseklik
    uint256 assignment_txid;              // İşlem kimliği
};
```

**Uygulama:** `src/txdb.cpp`

### Geçmiş Takibi

- Her atama kalıcı olarak depolanır (yeniden düzenleme olmadıkça asla silinmez)
- Plot başına zaman içindeki birden fazla atama izlenir
- Tam denetim izi ve geçmiş durum sorguları sağlar
- İptal edilen atamalar `revoked=true` ile veritabanında kalır

## Blok İşleme

### ConnectBlock Entegrasyonu

Atama ve iptal OP_RETURN'ları, `validation.cpp`'de blok bağlantısı sırasında işlenir:

```cpp
// Konum: Betik doğrulamasından sonra, UpdateCoins'ten önce
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // OP_RETURN verisini ayrıştır
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Sahipliği doğrula (tx plot sahibi tarafından imzalanmış olmalı)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Plot durumunu kontrol et (UNASSIGNED veya REVOKED olmalı)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Blok başına plot başına en fazla bir atama
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Yeni atama oluştur
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Geri alma verisini depola
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // OP_RETURN verisini ayrıştır
            auto plot_addr = ParseRevocationOpReturn(output);

            // Sahipliği doğrula
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Mevcut atamayı al - iptal için ASSIGNED durumunda olmalıdır
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Blok başına plot başına en fazla bir iptal; aynı blokta
            // atanan bir plot için iptal olamaz
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Geri alma için eski durumu depola
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // İptal edildi olarak işaretle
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

// UpdateCoins normal şekilde devam eder (OP_RETURN çıktılarını otomatik atlar)
```

**Uygulama:** `src/validation.cpp:ConnectBlock()`

### Sahiplik Doğrulaması

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // En az bir girişin plot sahibi tarafından düz SIGHASH_ALL ile imzalandığını kontrol et
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // P2WPKH tanık programının plot adresiyle eşleşip eşleşmediğini kontrol et
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // P2WPKH tanığı <signature> <pubkey> biçimindedir; imzanın son
            // baytı hash türüdür. İmzanın kendisini betik doğrulaması kontrol eder.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

İşareti yalnızca düz `SIGHASH_ALL` yetkilendirir: `NONE` ve `SINGLE`, OP_RETURN çıktısını taahhüt altına almaz; `ALL|ANYONECANPAY` ise bilinçli olarak daha katı bir kural gereği hariç tutulmuştur.

**Uygulama:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Aktivasyon Gecikmeleri

Atamalar ve iptaller, yeniden düzenleme saldırılarını önlemek için yapılandırılabilir aktivasyon gecikmelerine sahiptir:

```cpp
// Konsensüs parametreleri (ağ başına yapılandırılabilir)
// Mainnet/testnet değerleri (2 dakikalık blok süresi); regtest 4 ve 8 kullanır
consensus.nForgingAssignmentDelay = 30;    // Atama aktivasyon gecikmesi (~1 saat)
consensus.nForgingRevocationDelay = 720;   // İptal aktivasyon gecikmesi (~1 gün)
```

**Durum Geçişleri:**
- Atama: `UNASSIGNED → ASSIGNING (gecikme) → ASSIGNED`
- İptal: `ASSIGNED → REVOKING (gecikme) → REVOKED`

**Uygulama:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempool Doğrulaması

Atama ve iptal işlemleri, ağ yayılımından önce geçersiz işlemleri reddetmek için mempool kabulünde doğrulanır.

### İşlem Seviyesi Kontrolleri (CheckTransaction)

Zincir durumu erişimi olmadan `src/consensus/tx_check.cpp`'de gerçekleştirilir:

1. **Maksimum Bir POCX OP_RETURN:** İşlem birden fazla POCX/XCOP işareti içeremez

**Uygulama:** `src/consensus/tx_check.cpp`

### Mempool Kabul Kontrolleri (PreChecks)

Tam zincir durumu ve mempool erişimiyle `src/validation.cpp`'de gerçekleştirilir:

#### Atama Doğrulaması

1. **Plot Sahipliği:** İşlem plot sahibi tarafından imzalanmış olmalı (düz SIGHASH_ALL)
2. **Plot Durumu:** Plot UNASSIGNED (0) veya REVOKED (4) olmalı
3. **Mempool Çakışmaları:** Bu plot için mempool'da başka atama yok (`assignment-conflict`); bu işlemin onu RBF ile değiştirmesi durumu hariç

#### İptal Doğrulaması

1. **Plot Sahipliği:** İşlem plot sahibi tarafından imzalanmış olmalı (düz SIGHASH_ALL)
2. **Aktif Atama:** Plot yalnızca ASSIGNED (2) durumunda olmalı
3. **Mempool Çakışmaları:** Bu plot için mempool'da başka iptal yok (`revocation-conflict`); bu işlemin onu RBF ile değiştirmesi durumu hariç

Cüzdanın oluşturduğu atama ve iptal işlemleri RBF sinyali verir; böylece takılı kalan bir işlemin ücreti artırılabilir. Paketler de aynı şekilde kontrol edilir: tek bir paketteki iki işlem aynı plot'u hedefleyemez (`package-assignment-conflict`).

**Uygulama:** `src/validation.cpp:PreChecks()`

### Mempool'dan Çıkarma

Bir blok bağlandıktan veya bir yeniden düzenleme tamamlandıktan sonra `Chainstate::RemoveInvalidAssignmentTxsFromMempool()`, plot durumunun sonraki yükseklikte artık izin vermediği atama ve iptal işlemlerini mempool'dan çıkarır (örneğin, blokta az önce atanmış bir plot için ikinci bir atama).

**Uygulama:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Doğrulama Akışı

```
İşlem Yayını
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Maksimum bir POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Plot sahipliğini doğrula
  ✓ Atama durumunu kontrol et
  ✓ Mempool çakışmalarını kontrol et
       ↓
   Geçerli → Mempool'a Kabul Et
   Geçersiz → Reddet (yayılma yok)
       ↓
Blok Madenciliği
       ↓
ConnectBlock() [validation.cpp]
  ✓ Tüm kontrolleri yeniden doğrula (derinlemesine savunma)
  ✓ Durum değişikliklerini uygula
  ✓ Geri alma bilgisini kaydet
```

### Derinlemesine Savunma

Tüm mempool doğrulama kontrolleri, `ConnectBlock()` sırasında aşağıdakilere karşı koruma için yeniden yürütülür:
- Mempool atlama saldırıları
- Kötü niyetli madencilerden geçersiz bloklar
- Yeniden düzenleme senaryolarındaki uç durumlar

Blok doğrulaması konsensüs için yetkili olmaya devam eder.

## Atomik Veritabanı Güncellemeleri

### Üç Katmanlı Mimari

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Bellek Önbelleği)    │  ← Atama değişiklikleri bellekte izlenir
│   - Coinler: cacheCoins                 │
│   - Atamalar: pendingAssignments        │
│   - Kirli izleme: dirtyPlots            │
│   - Silmeler: deletedAssignments        │
│   - Bellek izleme: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Veritabanı Katmanı)     │  ← Tek atomik yazım
│   - BatchWrite(): UTXO'lar + Atamalar   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Disk Depolama)               │  ← ACID garantileri
│   - Atomik işlem                        │
└─────────────────────────────────────────┘
```

### Temizleme Süreci

Blok bağlantısı sırasında `view.Flush()` çağrıldığında:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Tüm kirli plot'ların atama satırlarını topla
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Tek bir çağrı coinleri, atama yazımlarını ve silme işaretlerini taban görünüme aktarır
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite hata durumunda istisna fırlatır; buraya ulaşılması yazımın işlendiği anlamına gelir
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Uygulama:** `src/coins.cpp:Flush()`

### Veritabanı Toplu Yazımı

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Geçiş durumunu işaretle
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Tüm coin değişikliklerini yaz (büyük temizlemeler birkaç toplu işleme bölünür)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Atama değişikliklerini son toplu işleme ekle
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Tutarlı durumu işaretle
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (hata durumunda istisna fırlatır)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // (plot, height, txid) satır anahtarları kümesi
{
    // Geçmiş satırlarını yaz; silinmek üzere olan satırları atla
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Silme işaretli satırları sil; her silme işareti kendi fiziksel satırını adlandırır
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Uygulama:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Atomiklik Garantileri

- Atama yazımları ve silmeleri son coin toplu işlemine girer ve `DB_BEST_BLOCK` işaretiyle birlikte atomik olarak işlenir
- Coinler ve atamalar asla ayrı işlemlerde yazılmaz
- Bir temizleme yarıda kesilirse, Bitcoin Core'un `DB_HEAD_BLOCKS` çökme kurtarması etkilenen blokları yeniden oynatır ve hem coinleri hem de atamaları blok verisinden yeniden oluşturur (`src/pocx/assignments/replay.cpp` içindeki `ApplyAssignmentEffectsForReplay`)

## Yeniden Düzenleme Yönetimi

### Geri Alma Veri Yapısı

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Atama eklendi (geri almada sil)
        MODIFIED = 1,   // Atama değiştirildi (geri almada geri yükle)
        REVOKED = 2     // Atama iptal edildi (geri almada iptal etme)
    };

    UndoType type;
    ForgingAssignment assignment;  // Değişiklik öncesi tam durum
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO geri alma verisi
    std::vector<ForgingUndo> vforgingundo;  // Atama geri alma verisi
};
```

**Uygulama:** `src/undo.h`

### DisconnectBlock Süreci

Yeniden düzenleme sırasında bir blok bağlantısı kesildiğinde:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standart UTXO bağlantı kesme ...

    // Geri alma verisini diskten oku
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Atama değişikliklerini geri al (ters sırada işle)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Atama eklenmişti - kaldır
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Atama iptal edilmişti - iptal edilmemiş durumu geri yükle
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Atama değiştirilmişti - önceki durumu geri yükle
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Uygulama:** `src/validation.cpp:DisconnectBlock()`

### Yeniden Düzenleme Sırasında Önbellek Yönetimi

```cpp
class CCoinsViewCache {
private:
    // Atama önbellekleri
    mutable PendingAssignmentsMap pendingAssignments;      // plot → bekleyen atama satırları
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Değiştirilen plot'ları izle
    mutable DeletedAssignmentsSet deletedAssignments;      // Silme işaretleri: temizlemede silinecek (plot, height, txid) satırları
    mutable size_t cachedAssignmentsUsage{0};              // Bellek izleme

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Aynı fiziksel satır için silme işaretini iptal et (tx aynı yükseklikte yeniden bloğa alındı)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Satır pendingAssignments içinde varsa çıkar
        // 2. Bu txid'ye sahip, diske yazılmış her satırı fiziksel anahtarıyla silme için işaretle
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Atama iki yerde de bulunamadıysa uyarı günlüğü yaz
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Bu txid için mevcut bekleyen satırı yerinde değiştir (plot ve txid
        // başına tek satır kalır); yalnızca hiç yoksa sona ekle
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Uygulama:** `src/coins.cpp`

## RPC Arayüzü

### Düğüm Komutları (Cüzdan Gerekmez)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Bir plot adresi için, mevcut uçtaki veya isteğe bağlı `height` yüksekliğindeki onaylanmış atama durumunu döndürür:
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

- İptal edilmiş bir atama ayrıca `revocation_txid`, `revocation_height` ve `revocation_effective_height` alanlarını bildirir
- Ataması olmayan bir plot `has_assignment: false`, `state: "UNASSIGNED"` ve boş bir `forging_address` döndürür
- `height` verilmediğinde ve mempool'da plot için onaylanmamış bir atama veya iptal bulunduğunda bir `pending` nesnesi eklenir: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` yalnızca atamalar için). Diğer tüm alanlar onaylanmış görünümü yansıtmaya devam eder.

**Uygulama:** `src/pocx/rpc/assignments.cpp`

### Cüzdan Komutları (Cüzdan Gerekli)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Bir atama işlemi oluşturur:
- Sahipliği kanıtlamak için plot adresinden en büyük UTXO'yu otomatik seçer
- OP_RETURN + para üstü çıktısı ile işlem oluşturur (para üstü toz olacaksa çıktı eklenmez)
- Plot sahibinin anahtarıyla imzalar
- Ağa yayınlar

`txid`, `hex`, `plot_address` ve `forging_address` döndürür. İsteğe bağlı `fee_rate` BTCX/kvB cinsindendir.

**Uygulama:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Bir iptal işlemi oluşturur:
- Sahipliği kanıtlamak için plot adresinden en büyük UTXO'yu otomatik seçer
- OP_RETURN + para üstü çıktısı ile işlem oluşturur (para üstü toz olacaksa çıktı eklenmez)
- Plot sahibinin anahtarıyla imzalar
- Ağa yayınlar

`txid`, `hex` ve `plot_address` döndürür.

**Uygulama:** `src/pocx/rpc/assignments_wallet.cpp`

#### Reddedilen İşlemler

Yerel mempool işlemi kabul etmezse (örneğin `plot-not-available-for-assignment`, `cannot-revoke-inactive` veya bir mempool çakışması), her iki komut da `RPC_TRANSACTION_REJECTED` ile başarısız olur ve cüzdan işlemi terk eder; böylece girişleri yeniden harcanabilir hale gelir ve işlem daha sonra yeniden gönderilmez. `-walletbroadcast=0` ile işlem yalnızca cüzdana kaydedilir ve hiçbir kontrol yapılmaz.

### Cüzdan İşlem Oluşturma

Cüzdan işlem oluşturma süreci:

```cpp
1. Adresleri ayrıştır ve doğrula (P2WPKH bech32 olmalı)
2. OP_RETURN çıktısını oluştur
3. Ücret oranını belirle; yalnızca onaylanmış coinler kullanılır
4. Plot adresindeki en büyük UTXO ile başla (sahipliği kanıtlar)
5. Ücret karşılanana kadar önce diğer plot girişlerini, sonra diğer cüzdan girişlerini ekle
6. Para üstü çıktısı ekle; para üstü toz olacaksa para üstü çıktısı olmadan devam et
7. SIGHASH_ALL ile bir kez imzala
8. RPC işlemi işler ve yayınlar
```

**Temel içgörü:** Cüzdan, sahipliği kanıtlamak için plot adresinden harcama yapmalıdır, bu nedenle otomatik olarak o adresten coin seçimini zorlar.

**Uygulama:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Dosya Yapısı

### Çekirdek Uygulama Dosyaları

```
src/
├── coins.h                        # ForgingAssignment yapısı, CCoinsViewCache yöntemleri
├── coins.cpp                      # Önbellek yönetimi, toplu yazımlar
│
├── txdb.h                         # CCoinsViewDB atama yöntemleri
├── txdb.cpp                       # Veritabanı okuma/yazma
│
├── undo.h                         # Yeniden düzenlemeler için ForgingUndo yapısı
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock entegrasyonu
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN formatı, ayrıştırma, doğrulama
    │   ├── opcodes.cpp            # İşaret tanımları, OP_RETURN işlemleri, sahiplik kontrolü
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState yardımcıları
    │   ├── assignment_state.cpp   # Atama durumu sorgulama işlevleri
    │   ├── replay.h               # Atama etkilerinin reorg/yeniden oynatımı
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorg yolu)
    │   ├── transactions.h         # Cüzdan işlem oluşturma API'si
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Düğüm RPC komutları (cüzdan yok)
    │   ├── assignments.cpp        # get_assignment RPC'si
    │   ├── assignments_wallet.h   # Cüzdan RPC komutları
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC'leri
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis temel hedefi, sıkıştırma takvimi
```

> **Not:** Atama gecikme sabitleri `nForgingAssignmentDelay` / `nForgingRevocationDelay` Bitcoin Core'un `Consensus::Params` yapısında (`src/consensus/params.h`) bulunur ve her ağ için `src/kernel/chainparams.cpp` içinde ayarlanır — `pocx/consensus/params.h` içinde değil.

## Performans Özellikleri

### Veritabanı İşlemleri

- **Mevcut atamayı al:** O(n) - en sonuncusunu bulmak için plot adresi için tüm atamaları tara
- **Atama geçmişini al:** O(n) - plot için tüm atamaları yinele
- **Atama oluştur:** O(1) - tek ekleme
- **Atamayı iptal et:** O(1) - tek güncelleme
- **Yeniden düzenleme (atama başına):** O(1) - doğrudan geri alma verisi uygulaması

Burada n = plot başına atama sayısı (tipik olarak küçük, < 10)

### Bellek Kullanımı

- **Atama başına:** ~160 bayt (ForgingAssignment yapısı)
- **Önbellek yükü:** Kirli izleme için hash haritası yükü
- **Tipik blok:** <10 atama = <2 KB bellek

### Disk Kullanımı

- **Atama başına:** ~200 bayt diskte (LevelDB yükü ile)
- **10000 atama:** ~2 MB disk alanı
- **UTXO kümesine kıyasla ihmal edilebilir:** tipik chainstate'in <%0.001'i

## Mevcut Sınırlamalar ve Gelecek Çalışmalar

### Atama Geçmişi Budaması

**Mevcut:** Tüm atamalar süresiz olarak depolanır

**Etki:** Atama başına sonsuza kadar ~200 bayt

**Gelecek:** N bloktan eski tamamen iptal edilmiş atamaların isteğe bağlı budanması

**Not:** Gerekli olması pek olası değil - 1 milyon atama bile = 200 MB

## Test Durumu

### Uygulanan Testler

✅ OP_RETURN ayrıştırma ve doğrulama
✅ Sahiplik doğrulaması
✅ ConnectBlock atama oluşturma
✅ ConnectBlock iptal
✅ DisconnectBlock yeniden düzenleme yönetimi
✅ Veritabanı okuma/yazma işlemleri
✅ Durum geçişleri (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC komutları (get_assignment, create_assignment, revoke_assignment)
✅ Cüzdan işlem oluşturma

### Test Kapsama Alanları

- Birim testleri: `src/pocx/test/pocx_*_tests.cpp`
- Entegrasyon testleri: `test/pocx/functional/feature_pocx_*.py`

## Konsensüs Kuralları

### Atama Oluşturma Kuralları

1. **Sahiplik:** İşlem plot sahibi tarafından imzalanmış olmalı (plot adresinden gelen P2WPKH girişi, düz SIGHASH_ALL)
2. **Durum:** Plot UNASSIGNED veya REVOKED durumunda olmalı
3. **Format:** POCX işareti + 2x 20 baytlık adres içeren geçerli OP_RETURN
4. **Benzersizlik:** Aynı anda plot başına bir aktif atama ve blok başına plot başına en fazla bir atama

### İptal Kuralları

1. **Sahiplik:** İşlem plot sahibi tarafından imzalanmış olmalı (plot adresinden gelen P2WPKH girişi, düz SIGHASH_ALL)
2. **Durum:** Plot ASSIGNED durumunda olmalı (ASSIGNING, REVOKING veya REVOKED değil)
3. **Format:** XCOP işareti + 20 baytlık adres içeren geçerli OP_RETURN
4. **Benzersizlik:** Blok başına plot başına en fazla bir iptal; aynı blokta atanan bir plot için iptal olamaz

### Aktivasyon Kuralları

- **Atama aktivasyonu:** `assignment_height + nForgingAssignmentDelay`
- **İptal aktivasyonu:** `revocation_height + nForgingRevocationDelay`
- **Gecikmeler:** Ağ başına yapılandırılabilir (mainnet/testnet: atamalar için 30 blok ≈ 1 saat, iptaller için 720 blok ≈ 1 gün; regtest: 4 ve 8)

### Blok Doğrulaması

- Geçersiz atama/iptal → blok reddedilir (konsensüs hatası)
- OP_RETURN çıktıları otomatik olarak UTXO kümesinden hariç tutulur (standart Bitcoin davranışı)
- Atama işleme, ConnectBlock'ta UTXO güncellemelerinden önce gerçekleşir

## Sonuç

Uygulandığı şekliyle PoCX dövme atama sistemi şunları sağlar:

✅ **Basitlik:** Standart Bitcoin işlemleri, özel UTXO yok
✅ **Maliyet Etkinliği:** Toz gereksinimi yok, yalnızca işlem ücretleri
✅ **Yeniden Düzenleme Güvenliği:** Kapsamlı geri alma verisi doğru durumu geri yükler
✅ **Atomik Güncellemeler:** LevelDB toplu işlemleri aracılığıyla veritabanı tutarlılığı
✅ **Tam Geçmiş:** Zaman içindeki tüm atamaların tam denetim izi
✅ **Temiz Mimari:** Minimum Bitcoin Core değişiklikleri, izole PoCX kodu
✅ **Üretime Hazır:** Tam olarak uygulanmış, test edilmiş ve işlevsel

### Uygulama Kalitesi

- **Kod organizasyonu:** Mükemmel - Bitcoin Core ve PoCX arasında net ayrım
- **Hata yönetimi:** Kapsamlı konsensüs doğrulaması
- **Dokümantasyon:** Kod yorumları ve yapı iyi belgelenmiş
- **Test:** Çekirdek işlevsellik test edildi, entegrasyon doğrulandı

### Doğrulanan Temel Tasarım Kararları

1. ✅ OP_RETURN tabanlı yaklaşım (UTXO tabanlı yerine)
2. ✅ Ayrı veritabanı depolama (Coin extraData yerine)
3. ✅ Tam geçmiş takibi (yalnızca mevcut yerine)
4. ✅ İmza ile sahiplik (UTXO harcaması yerine)
5. ✅ Aktivasyon gecikmeleri (yeniden düzenleme saldırılarını önler)

Sistem, temiz, bakımı kolay bir uygulamayla tüm mimari hedefleri başarıyla gerçekleştirir.

---

[← Önceki: Konsensüs ve Madencilik](3-consensus-and-mining.md) | [📘 İçindekiler](index.md) | [Sonraki: Zaman Senkronizasyonu →](5-timing-security.md)
