[← Iliyotangulia: Makubaliano na Uchimbaji](3-consensus-and-mining.md) | [Yaliyomo](index.md) | [Inayofuata: Usawazishaji wa Muda →](5-timing-security.md)

---

# Sura ya 4: Mfumo wa Ugawaji wa Kuunda wa PoCX

## Muhtasari wa Mtendaji

Hati hii inaelezea mfumo wa ugawaji wa kuunda wa PoCX **uliotekelezwa** kwa kutumia muundo wa OP_RETURN pekee. Mfumo unawezesha wamiliki wa plot kukabidhi haki za kuunda kwa anwani tofauti kupitia miamala ya on-chain, na usalama kamili wa reorg na operesheni za atomiki za hifadhidata.

**Hali:** Imetekelezwa na Inafanya Kazi Kikamilifu

## Falsafa ya Msingi ya Usanifu

**Kanuni Muhimu:** Ugawaji ni ruhusa, sio mali

- Hakuna UTXO maalum za kufuatilia au kutumia
- Hali ya ugawaji imehifadhiwa tofauti na seti ya UTXO
- Umiliki unathibitishwa na sahihi ya muamala, sio matumizi ya UTXO
- Ufuatiliaji kamili wa historia kwa rekodi kamili ya ukaguzi
- Sasisho za atomiki za hifadhidata kupitia uandishi wa kundi la LevelDB

## Muundo wa Muamala

### Muundo wa Muamala wa Ugawaji

```
Ingizo:
  Angalau ingizo moja lazima litumie tokeo la P2WPKH la anwani ya plot,
  lililosainiwa kwa SIGHASH_ALL ya kawaida (linathibitisha umiliki + linalipa ada).
  Pochi inaweka ingizo hili kwanza; ingizo zaidi zinaweza kulipia ada.

Matokeo:
  [0]: OP_RETURN (alama ya POCX + anwani ya plot + anwani ya kuunda)
       Muundo: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Ukubwa: byte 46 jumla (1 byte OP_RETURN + 1 byte urefu + 44 byte data)
       Thamani: 0 BTC (haiwezi kutumika, haiongezwi kwenye seti ya UTXO)

  [1]: Chenji inarudi kwa mtumiaji (hiari, P2WPKH ya kawaida)
```

**Utekelezaji:** `src/pocx/assignments/opcodes.cpp`

### Muundo wa Muamala wa Kubatilisha

```
Ingizo:
  Angalau ingizo moja lazima litumie tokeo la P2WPKH la anwani ya plot,
  lililosainiwa kwa SIGHASH_ALL ya kawaida (linathibitisha umiliki + linalipa ada).
  Pochi inaweka ingizo hili kwanza; ingizo zaidi zinaweza kulipia ada.

Matokeo:
  [0]: OP_RETURN (alama ya XCOP + anwani ya plot)
       Muundo: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Ukubwa: byte 26 jumla (1 byte OP_RETURN + 1 byte urefu + 24 byte data)
       Thamani: 0 BTC (haiwezi kutumika, haiongezwi kwenye seti ya UTXO)

  [1]: Chenji inarudi kwa mtumiaji (hiari, P2WPKH ya kawaida)
```

**Utekelezaji:** `src/pocx/assignments/opcodes.cpp`

### Alama

- **Alama ya Ugawaji:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Alama ya Kubatilisha:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Utekelezaji:** `src/pocx/assignments/opcodes.cpp`

### Sifa Muhimu za Muamala

- Miamala ya kawaida ya Bitcoin (hakuna mabadiliko ya itifaki)
- Matokeo ya OP_RETURN yanaweza kuthibitishwa kuwa hayawezi kutumika (hayaongezwi kamwe kwenye seti ya UTXO)
- Umiliki wa plot unathibitishwa na sahihi ya SIGHASH_ALL kwenye ingizo lolote linalotumia kutoka anwani ya plot
- Gharama ya chini (~byte 200, kawaida <0.0001 BTC ada)
- Pochi inachagua moja kwa moja UTXO kubwa zaidi kutoka anwani ya plot kuthibitisha umiliki

## Muundo wa Hifadhidata

### Muundo wa Hifadhi

Data yote ya ugawaji imehifadhiwa katika hifadhidata sawa ya LevelDB na seti ya UTXO (`chainstate/`), lakini na viambishi tofauti vya ufunguo:

```
chainstate/ LevelDB:
├─ Seti ya UTXO (kawaida ya Bitcoin Core)
│  └─ kiambishi cha 'C': COutPoint → Coin
│
└─ Hali ya Ugawaji (nyongeza za PoCX)
   └─ kiambishi cha 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Historia kamili: ugawaji wote kwa plot kwa wakati
```

**Utekelezaji:** `src/txdb.cpp`

### Muundo wa ForgingAssignment

```cpp
struct ForgingAssignment {
    // Utambulisho
    std::array<uint8_t, 20> plotAddress;      // Mmiliki wa plot (hash ya P2WPKH ya byte 20)
    std::array<uint8_t, 20> forgingAddress;   // Mshika haki za kuunda (hash ya P2WPKH ya byte 20)

    // Mzunguko wa maisha wa ugawaji
    uint256 assignment_txid;                   // Muamala uliounda ugawaji
    int assignment_height;                     // Urefu wa bloku ulioundwa
    int assignment_effective_height;           // Wakati unakuwa hai (height + delay)

    // Mzunguko wa maisha wa kubatilisha
    bool revoked;                              // Hii imebatilishwa?
    uint256 revocation_txid;                   // Muamala ulioibatilisha
    int revocation_height;                     // Urefu wa bloku ulibatilishwa
    int revocation_effective_height;           // Wakati kubatilisha kunakuwa hai (height + delay)

    // Mbinu za hoja ya hali
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Utekelezaji:** `src/coins.h`

### Hali za Ugawaji

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Hakuna ugawaji uliopo
    ASSIGNING = 1,   // Ugawaji umeundwa, unasubiri ucheleweshaji wa uanzishaji
    ASSIGNED = 2,    // Ugawaji unafanya kazi, kuunda kunaruhusiwa
    REVOKING = 3,    // Umebatilishwa, lakini bado unafanya kazi wakati wa kipindi cha ucheleweshaji
    REVOKED = 4      // Umebatilishwa kikamilifu, haufanyi kazi tena
};
```

**Utekelezaji:** `src/coins.h`

### Funguo za Hifadhidata

```cpp
// Ufunguo wa historia: huhifadhi rekodi kamili ya ugawaji
// Muundo wa ufunguo: (kiambishi, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Anwani ya plot (byte 20)
    int assignment_height;                // Urefu kwa uboreshaji wa kupanga
    uint256 assignment_txid;              // Kitambulisho cha muamala
};
```

**Utekelezaji:** `src/txdb.cpp`

### Ufuatiliaji wa Historia

- Kila ugawaji umehifadhiwa kudumu (haufutwa kamwe isipokuwa reorg)
- Ugawaji mwingi kwa plot unafuatiliwa kwa wakati
- Inawezesha rekodi kamili ya ukaguzi na hoja za hali ya kihistoria
- Ugawaji uliobatilishwa unabaki katika hifadhidata na `revoked=true`

## Uchakataji wa Bloku

### Muungano wa ConnectBlock

OP_RETURN za ugawaji na kubatilisha zinachakatwa wakati wa muunganisho wa bloku katika `validation.cpp`:

```cpp
// Mahali: Baada ya uthibitishaji wa script, kabla ya UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Changanua data ya OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Thibitisha umiliki (tx lazima isainiwe na mmiliki wa plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Angalia hali ya plot (lazima iwe UNASSIGNED au REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Ugawaji usiozidi mmoja kwa kila plot kwa kila bloku
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Unda ugawaji mpya
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Hifadhi data ya kutengua
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Changanua data ya OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Thibitisha umiliki
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Pata ugawaji wa sasa - lazima uwe katika hali ya ASSIGNED ili kufuta
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Kubatilisha kusikozidi kumoja kwa kila plot kwa kila bloku, na hakuna
            // kwa plot iliyogawiwa katika bloku ileile
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Hifadhi hali ya zamani kwa kutengua
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Alama kama imebatilishwa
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

// UpdateCoins inaendelea kawaida (inaacha moja kwa moja matokeo ya OP_RETURN)
```

**Utekelezaji:** `src/validation.cpp:ConnectBlock()`

### Uthibitishaji wa Umiliki

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Angalia kwamba angalau ingizo moja imesainiwa na mmiliki wa plot kwa SIGHASH_ALL ya kawaida
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Angalia kama programu ya shahidi ya P2WPKH inalingana na anwani ya plot
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // Shahidi wa P2WPKH ni <signature> <pubkey>; byte ya mwisho ya sahihi
            // ni aina ya hash. Uthibitishaji wa script unakagua sahihi yenyewe.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Ni `SIGHASH_ALL` ya kawaida pekee inayoidhinisha alama: `NONE` na `SINGLE` hazifungamani na tokeo la OP_RETURN, na `ALL|ANYONECANPAY` imetengwa kama sheria iliyo kali zaidi kwa makusudi.

**Utekelezaji:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Ucheleweshaji wa Uanzishaji

Ugawaji na kubatilisha una ucheleweshaji wa uanzishaji unaoweza kusanidiwa kuzuia mashambulizi ya reorg:

```cpp
// Vigezo vya makubaliano (vinaweza kusanidiwa kwa mtandao)
// Thamani za mainnet/testnet (muda wa bloku wa dakika 2); regtest inatumia 4 na 8
consensus.nForgingAssignmentDelay = 30;    // Ucheleweshaji wa uanzishaji wa ugawaji (~saa 1)
consensus.nForgingRevocationDelay = 720;   // Ucheleweshaji wa uanzishaji wa kubatilisha (~siku 1)
```

**Mabadiliko ya Hali:**
- Ugawaji: `UNASSIGNED → ASSIGNING (ucheleweshaji) → ASSIGNED`
- Kubatilisha: `ASSIGNED → REVOKING (ucheleweshaji) → REVOKED`

**Utekelezaji:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Uthibitishaji wa Mempool

Miamala ya ugawaji na kubatilisha inathibitishwa wakati wa kukubalika kwa mempool kukataa miamala isiyo halali kabla ya usambazaji wa mtandao.

### Ukaguzi wa Kiwango cha Muamala (CheckTransaction)

Unafanywa katika `src/consensus/tx_check.cpp` bila ufikiaji wa hali ya mtandao:

1. **OP_RETURN Moja ya POCX Zaidi:** Muamala hauwezi kuwa na alama nyingi za POCX/XCOP

**Utekelezaji:** `src/consensus/tx_check.cpp`

### Ukaguzi wa Kukubalika kwa Mempool (PreChecks)

Unafanywa katika `src/validation.cpp` na ufikiaji kamili wa hali ya mtandao na mempool:

#### Uthibitishaji wa Ugawaji

1. **Umiliki wa Plot:** Muamala lazima usainiwe na mmiliki wa plot (SIGHASH_ALL ya kawaida)
2. **Hali ya Plot:** Plot lazima iwe UNASSIGNED (0) au REVOKED (4)
3. **Migongano ya Mempool:** Hakuna ugawaji mwingine kwa plot hii katika mempool (`assignment-conflict`), isipokuwa muamala huu unachukua nafasi yake kupitia RBF

#### Uthibitishaji wa Kubatilisha

1. **Umiliki wa Plot:** Muamala lazima usainiwe na mmiliki wa plot (SIGHASH_ALL ya kawaida)
2. **Ugawaji Unaofanya Kazi:** Plot lazima iwe katika hali ya ASSIGNED (2) pekee
3. **Migongano ya Mempool:** Hakuna kubatilisha nyingine kwa plot hii katika mempool (`revocation-conflict`), isipokuwa muamala huu unachukua nafasi yake kupitia RBF

Miamala ya ugawaji na kubatilisha inayojengwa na pochi inaashiria RBF, kwa hivyo muamala uliokwama unaweza kuongezewa ada. Vifurushi (packages) vinakaguliwa kwa njia ileile: miamala miwili katika kifurushi kimoja haiwezi kulenga plot ileile (`package-assignment-conflict`).

**Utekelezaji:** `src/validation.cpp:PreChecks()`

### Kuondolewa kutoka Mempool

Baada ya bloku kuunganishwa au reorg kukamilika, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` inaondoa miamala ya ugawaji na kubatilisha ambayo hali ya plot yake haiiruhusu tena katika urefu unaofuata (kwa mfano, ugawaji wa pili kwa plot ambayo imegawiwa punde katika bloku).

**Utekelezaji:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Mtiririko wa Uthibitishaji

```
Kutangaza Muamala
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ OP_RETURN moja ya POCX zaidi
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Thibitisha umiliki wa plot
  ✓ Angalia hali ya ugawaji
  ✓ Angalia migongano ya mempool
       ↓
   Halali → Kubali kwenye Mempool
   Si Halali → Kataa (usisambaze)
       ↓
Uchimbaji wa Bloku
       ↓
ConnectBlock() [validation.cpp]
  ✓ Thibitisha tena ukaguzi wote (ulinzi wa kina)
  ✓ Tekeleza mabadiliko ya hali
  ✓ Rekodi habari ya kutengua
```

### Ulinzi wa Kina

Ukaguzi wote wa uthibitishaji wa mempool unafanywa tena wakati wa `ConnectBlock()` kulinda dhidi ya:
- Mashambulizi ya kupita mempool
- Bloku zisizo halali kutoka kwa wachimbaji waovu
- Hali za ukingo wakati wa hali za reorg

Uthibitishaji wa bloku unabaki kuwa wa mamlaka kwa makubaliano.

## Sasisho za Atomiki za Hifadhidata

### Muundo wa Tabaka Tatu

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Cache ya Kumbukumbu) │  ← Mabadiliko ya ugawaji yanafuatiliwa kumbukumbuni
│   - Sarafu: cacheCoins                  │
│   - Ugawaji: pendingAssignments         │
│   - Ufuatiliaji wa uchafu: dirtyPlots   │
│   - Kufutwa: deletedAssignments         │
│   - Ufuatiliaji wa kumbukumbu: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Tabaka la Hifadhidata)  │  ← Uandishi mmoja wa atomiki
│   - BatchWrite(): UTXO + Ugawaji        │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Hifadhi ya Diski)            │  ← Dhamana za ACID
│   - Muamala wa atomiki                  │
└─────────────────────────────────────────┘
```

### Mchakato wa Flush

Wakati `view.Flush()` inaitwa wakati wa muunganisho wa bloku:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Kusanya safu za ugawaji za plot zote chafu
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Wito mmoja unakabidhi sarafu, uandishi wa ugawaji na tombstone kwa mwonekano wa msingi
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite inatupa exception inaposhindwa, kwa hivyo kufika hapa kunamaanisha uandishi umethibitishwa
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Utekelezaji:** `src/coins.cpp:Flush()`

### Uandishi wa Kundi la Hifadhidata

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Alama hali ya mpito
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Andika mabadiliko yote ya sarafu (flush kubwa zinagawanywa katika makundi kadhaa)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Ongeza mabadiliko ya ugawaji kwenye kundi la mwisho
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Alama hali thabiti
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. AHIDI (inatupa exception inaposhindwa)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // seti ya funguo za safu (plot, height, txid)
{
    // Andika safu za historia, ukiruka safu zinazokaribia kufutwa
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Futa safu zenye tombstone; kila tombstone inataja safu yake halisi
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Utekelezaji:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Dhamana za Atomiki

- Uandishi na ufutaji wa ugawaji unaingia katika kundi la mwisho la sarafu na kuthibitishwa kwa atomiki pamoja na alama ya `DB_BEST_BLOCK`
- Sarafu na ugawaji haviandikwi kamwe katika operesheni tofauti
- Flush ikikatizwa, uokoaji wa kuanguka wa `DB_HEAD_BLOCKS` wa Bitcoin Core unacheza tena bloku zilizoathirika, ukijenga upya sarafu na ugawaji kutoka data ya bloku (`ApplyAssignmentEffectsForReplay` katika `src/pocx/assignments/replay.cpp`)

## Kushughulikia Reorg

### Muundo wa Data ya Kutengua

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Ugawaji uliongezwa (futa wakati wa kutengua)
        MODIFIED = 1,   // Ugawaji ulirekebishwa (rejesha wakati wa kutengua)
        REVOKED = 2     // Ugawaji ulibatilishwa (tengua kubatilisha wakati wa kutengua)
    };

    UndoType type;
    ForgingAssignment assignment;  // Hali kamili kabla ya mabadiliko
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Data ya kutengua ya UTXO
    std::vector<ForgingUndo> vforgingundo;  // Data ya kutengua ya ugawaji
};
```

**Utekelezaji:** `src/undo.h`

### Mchakato wa DisconnectBlock

Bloku inapokatishwa wakati wa reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... kukatisha kawaida ya UTXO ...

    // Soma data ya kutengua kutoka diski
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Tengua mabadiliko ya ugawaji (chakata kwa mpangilio wa nyuma)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Ugawaji uliongezwa - ondoa
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Ugawaji ulibatilishwa - rejesha hali isiyobatilishwa
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Ugawaji ulirekebishwa - rejesha hali ya awali
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Utekelezaji:** `src/validation.cpp:DisconnectBlock()`

### Usimamizi wa Cache Wakati wa Reorg

```cpp
class CCoinsViewCache {
private:
    // Cache za ugawaji
    mutable PendingAssignmentsMap pendingAssignments;      // plot → safu za ugawaji zinazosubiri
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Fuatilia plot zilizorekebishwa
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstone: safu (plot, height, txid) za kufutwa wakati wa flush
    mutable size_t cachedAssignmentsUsage{0};              // Ufuatiliaji wa kumbukumbu

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Ghairi tombstone ya safu ileile halisi (tx imechimbwa tena katika urefu uleule)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Ondoa safu kutoka pendingAssignments ikiwa ipo
        // 2. Wekea tombstone kila safu iliyokwisha andikwa (flushed) yenye txid hii kwa ufunguo wake halisi
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Andika onyo kwenye kumbukumbu ikiwa ugawaji haukupatikana katika sehemu yoyote kati ya hizo mbili
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Badilisha safu iliyopo inayosubiri ya txid hii papo hapo (inabakiza safu
        // moja kwa kila plot na txid); ongeza tu ikiwa hakuna
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Utekelezaji:** `src/coins.cpp`

## Kiolesura cha RPC

### Amri za Nodi (Hakuna Pochi Inayohitajika)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Inarudisha hali iliyothibitishwa ya ugawaji kwa anwani ya plot, katika ncha ya sasa au katika `height` ya hiari:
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

- Ugawaji uliobatilishwa unaripoti pia `revocation_txid`, `revocation_height` na `revocation_effective_height`
- Plot isiyo na ugawaji inarudisha `has_assignment: false`, `state: "UNASSIGNED"` na `forging_address` tupu
- `height` inapoachwa na mempool ina ugawaji au kubatilisha ambako hakujathibitishwa kwa plot hiyo, kitu cha `pending` kinaongezwa: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` kwa ugawaji pekee). Sehemu nyingine zote zinabaki kuwa mwonekano uliothibitishwa.

**Utekelezaji:** `src/pocx/rpc/assignments.cpp`

### Amri za Pochi (Pochi Inahitajika)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Inaunda muamala wa ugawaji:
- Inachagua moja kwa moja UTXO kubwa zaidi kutoka anwani ya plot kuthibitisha umiliki
- Inajenga muamala na OP_RETURN + tokeo la chenji (chenji inaachwa ikiwa ingekuwa vumbi)
- Inasaini na ufunguo wa mmiliki wa plot
- Inatangaza kwenye mtandao

Inarudisha `txid`, `hex`, `plot_address` na `forging_address`. `fee_rate` ya hiari iko katika BTCX/kvB.

**Utekelezaji:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Inaunda muamala wa kubatilisha:
- Inachagua moja kwa moja UTXO kubwa zaidi kutoka anwani ya plot kuthibitisha umiliki
- Inajenga muamala na OP_RETURN + tokeo la chenji (chenji inaachwa ikiwa ingekuwa vumbi)
- Inasaini na ufunguo wa mmiliki wa plot
- Inatangaza kwenye mtandao

Inarudisha `txid`, `hex` na `plot_address`.

**Utekelezaji:** `src/pocx/rpc/assignments_wallet.cpp`

#### Miamala Iliyokataliwa

Ikiwa mempool ya ndani haikubali muamala (kwa mfano `plot-not-available-for-assignment`, `cannot-revoke-inactive` au mgongano wa mempool), amri zote mbili zinashindwa kwa `RPC_TRANSACTION_REJECTED` na pochi inautelekeza muamala, kwa hivyo ingizo zake zinaweza kutumika tena na hauwasilishwi tena baadaye. Kwa `-walletbroadcast=0` muamala unarekodiwa tu katika pochi na hakuna ukaguzi unaofanywa.

### Uundaji wa Muamala wa Pochi

Mchakato wa uundaji wa muamala wa pochi:

```cpp
1. Changanua na thibitisha anwani (lazima iwe P2WPKH bech32)
2. Jenga tokeo la OP_RETURN
3. Amua kiwango cha ada; sarafu zilizothibitishwa pekee ndizo zinazotumika
4. Anza na UTXO kubwa zaidi kutoka anwani ya plot (inathibitisha umiliki)
5. Ongeza ingizo zaidi za plot, kisha ingizo nyingine za pochi, hadi ada ilipiwe
6. Ongeza tokeo la chenji, au endelea bila chenji ikiwa chenji ingekuwa vumbi
7. Saini mara moja kwa SIGHASH_ALL
8. RPC inathibitisha (commit) na kutangaza muamala
```

**Ufahamu muhimu:** Pochi lazima itumie kutoka anwani ya plot kuthibitisha umiliki, kwa hivyo inashurutisha moja kwa moja uchaguzi wa sarafu kutoka anwani hiyo.

**Utekelezaji:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Muundo wa Faili

### Faili za Utekelezaji wa Msingi

```
src/
├── coins.h                        # Muundo wa ForgingAssignment, mbinu za CCoinsViewCache [mistari 710]
├── coins.cpp                      # Usimamizi wa cache, uandishi wa kundi [mistari 603]
│
├── txdb.h                         # Mbinu za ugawaji za CCoinsViewDB [mistari 90]
├── txdb.cpp                       # Kusoma/kuandika hifadhidata [mistari 349]
│
├── undo.h                         # Muundo wa ForgingUndo kwa reorg
│
├── validation.cpp                 # Muungano wa ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Muundo wa OP_RETURN, uchanganuzi, uthibitishaji
    │   ├── opcodes.cpp            # [mistari 259] Ufafanuzi wa alama, operesheni za OP_RETURN, ukaguzi wa umiliki
    │   ├── assignment_state.h     # Wasaidizi wa GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Kazi za hoja ya hali ya ugawaji
    │   ├── replay.h               # Reorg/urudiaji wa athari za ugawaji
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (njia ya reorg)
    │   ├── transactions.h         # API ya uundaji wa muamala wa pochi
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Amri za RPC za nodi (hakuna pochi)
    │   ├── assignments.cpp        # RPC za get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Amri za RPC za pochi
    │   └── assignments_wallet.cpp # RPC za create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, lengo la msingi la genesis, ratiba ya compression
```

> **Kumbuka:** Vigezo vya ucheleweshaji wa ugawaji `nForgingAssignmentDelay` / `nForgingRevocationDelay` viko katika `Consensus::Params` ya Bitcoin Core (`src/consensus/params.h`) na huwekwa kwa kila mtandao katika `src/kernel/chainparams.cpp` — si katika `pocx/consensus/params.h`.

## Sifa za Utendaji

### Operesheni za Hifadhidata

- **Pata ugawaji wa sasa:** O(n) - changanua ugawaji wote kwa anwani ya plot kupata wa hivi karibuni
- **Pata historia ya ugawaji:** O(n) - rudia ugawaji wote kwa plot
- **Unda ugawaji:** O(1) - kuingiza moja
- **Batilisha ugawaji:** O(1) - kusasisha moja
- **Reorg (kwa ugawaji):** O(1) - matumizi ya moja kwa moja ya data ya kutengua

Ambapo n = idadi ya ugawaji kwa plot (kawaida ndogo, < 10)

### Matumizi ya Kumbukumbu

- **Kwa ugawaji:** ~byte 160 (muundo wa ForgingAssignment)
- **Gharama ya cache:** Gharama ya ramani ya hash kwa ufuatiliaji wa uchafu
- **Bloku ya kawaida:** <ugawaji 10 = kumbukumbu <2 KB

### Matumizi ya Diski

- **Kwa ugawaji:** ~byte 200 kwenye diski (na gharama ya LevelDB)
- **Ugawaji 10000:** ~2 MB nafasi ya diski
- **Haihusiani kulinganishwa na seti ya UTXO:** <0.001% ya chainstate ya kawaida

## Vikwazo vya Sasa na Kazi ya Baadaye

### Kupogoa Historia ya Ugawaji

**Sasa:** Ugawaji wote umehifadhiwa bila kikomo

**Athari:** ~byte 200 kwa ugawaji milele

**Baadaye:** Kupogoa kwa hiari kwa ugawaji uliobatilishwa kikamilifu mkubwa zaidi ya bloku N

**Kumbuka:** Haiwezekani kuhitajika - hata ugawaji milioni 1 = 200 MB

## Hali ya Majaribio

### Majaribio Yaliyotekelezwa

- Uchanganuzi na uthibitishaji wa OP_RETURN
- Uthibitishaji wa umiliki
- Uundaji wa ugawaji wa ConnectBlock
- Kubatilisha kwa ConnectBlock
- Kushughulikia reorg kwa DisconnectBlock
- Operesheni za kusoma/kuandika za hifadhidata
- Mabadiliko ya hali (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
- Amri za RPC (get_assignment, create_assignment, revoke_assignment)
- Uundaji wa muamala wa pochi

### Maeneo ya Majaribio

- Majaribio ya kitengo: `src/pocx/test/pocx_*_tests.cpp`
- Majaribio ya muungano: `test/pocx/functional/feature_pocx_*.py`

## Sheria za Makubaliano

### Sheria za Uundaji wa Ugawaji

1. **Umiliki:** Muamala lazima usainiwe na mmiliki wa plot (ingizo la P2WPKH kutoka anwani ya plot, SIGHASH_ALL ya kawaida)
2. **Hali:** Plot lazima iwe katika hali ya UNASSIGNED au REVOKED
3. **Muundo:** OP_RETURN halali na alama ya POCX + anwani 2x za byte 20
4. **Upekee:** Ugawaji mmoja unaofanya kazi kwa plot kwa wakati, na ugawaji usiozidi mmoja kwa kila plot kwa kila bloku

### Sheria za Kubatilisha

1. **Umiliki:** Muamala lazima usainiwe na mmiliki wa plot (ingizo la P2WPKH kutoka anwani ya plot, SIGHASH_ALL ya kawaida)
2. **Hali:** Plot lazima iwe katika hali ya ASSIGNED (si ASSIGNING, REVOKING wala REVOKED)
3. **Muundo:** OP_RETURN halali na alama ya XCOP + anwani ya byte 20
4. **Upekee:** Kubatilisha kusikozidi kumoja kwa kila plot kwa kila bloku, na hakuna kwa plot iliyogawiwa katika bloku ileile

### Sheria za Uanzishaji

- **Uanzishaji wa ugawaji:** `assignment_height + nForgingAssignmentDelay`
- **Uanzishaji wa kubatilisha:** `revocation_height + nForgingRevocationDelay`
- **Ucheleweshaji:** Unaweza kusanidiwa kwa mtandao (mainnet/testnet: bloku 30 ≈ saa 1 kwa ugawaji, bloku 720 ≈ siku 1 kwa kubatilisha; regtest: 4 na 8)

### Uthibitishaji wa Bloku

- Ugawaji/kubatilisha isiyo halali → bloku imekataliwa (kushindwa kwa makubaliano)
- Matokeo ya OP_RETURN yanatengwa moja kwa moja kutoka seti ya UTXO (tabia ya kawaida ya Bitcoin)
- Uchakataji wa ugawaji unafanyika kabla ya sasisho za UTXO katika ConnectBlock

## Hitimisho

Mfumo wa ugawaji wa kuunda wa PoCX kama ulivyotekelezwa unatoa:

- **Urahisi:** Miamala ya kawaida ya Bitcoin, hakuna UTXO maalum
- **Ufanisi wa Gharama:** Hakuna hitaji la vumbi, ada za muamala pekee
- **Usalama wa Reorg:** Data ya kina ya kutengua inarejesha hali sahihi
- **Sasisho za Atomiki:** Uthabiti wa hifadhidata kupitia makundi ya LevelDB
- **Historia Kamili:** Rekodi kamili ya ukaguzi ya ugawaji wote kwa wakati
- **Muundo Safi:** Marekebisho madogo ya Bitcoin Core, msimbo uliotengwa wa PoCX
- **Tayari kwa Uzalishaji:** Imetekelezwa kikamilifu, imejaribiwa, na inafanya kazi

### Ubora wa Utekelezaji

- **Mpangilio wa msimbo:** Bora - utenganisho wazi kati ya Bitcoin Core na PoCX
- **Kushughulikia makosa:** Uthibitishaji wa kina wa makubaliano
- **Nyaraka:** Maoni ya msimbo na muundo umeandikwa vizuri
- **Majaribio:** Utendaji wa msingi umejaribiwa, muungano umethibitishwa

### Maamuzi Muhimu ya Usanifu Yaliyothibitishwa

1. Mbinu ya OP_RETURN pekee (dhidi ya msingi wa UTXO)
2. Hifadhi tofauti ya hifadhidata (dhidi ya Coin extraData)
3. Ufuatiliaji kamili wa historia (dhidi ya sasa pekee)
4. Umiliki kwa sahihi (dhidi ya matumizi ya UTXO)
5. Ucheleweshaji wa uanzishaji (unazuia mashambulizi ya reorg)

Mfumo unafanikiwa kufikia malengo yote ya muundo na utekelezaji safi, unaoweza kudumishwa.

---

[← Iliyotangulia: Makubaliano na Uchimbaji](3-consensus-and-mining.md) | [Yaliyomo](index.md) | [Inayofuata: Usawazishaji wa Muda →](5-timing-security.md)
