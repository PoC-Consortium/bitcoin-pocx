[← Előző: Konszenzus és Bányászat](3-consensus-and-mining.md) | [📘 Tartalomjegyzék](index.md) | [Következő: Időszinkronizáció →](5-timing-security.md)

---

# 4. Fejezet: PoCX Kovácsolási Megbízási Rendszer

## Vezetői Összefoglaló

Ez a dokumentum az **implementált** PoCX kovácsolási megbízási rendszert írja le, OP_RETURN-alapú architektúrával. A rendszer lehetővé teszi a plot tulajdonosoknak, hogy kovácsolási jogokat delegáljanak külön címekre on-chain tranzakciókon keresztül, teljes reorganizációs biztonsággal és atomi adatbázis műveletekkel.

**Állapot:** ✅ Teljesen Implementálva és Működőképes

## Központi Tervezési Filozófia

**Fő Elv:** A megbízások engedélyek, nem eszközök

- Nincsenek speciális UTXO-k nyilvántartandók vagy költendők
- Megbízás állapot az UTXO halmaztól elkülönítve tárolva
- Tulajdonjog tranzakció aláírással bizonyítva, nem UTXO költéssel
- Teljes előzmény nyilvántartás a teljes audit nyomvonalhoz
- Atomi adatbázis frissítések LevelDB batch írásokkal

## Tranzakció Szerkezet

### Megbízás Tranzakció Formátum

```
Bemenetek:
  Legalább egy bemenetnek a plot cím egy P2WPKH kimenetét kell elköltenie,
  sima SIGHASH_ALL-lal aláírva (bizonyítja a tulajdonjogot + díjakat fizet).
  A tárca ezt a bemenetet helyezi előre; további bemenetek fedezhetik a díjakat.

Kimenetek:
  [0]: OP_RETURN (POCX jelölő + plot cím + kovácsolási cím)
       Formátum: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Méret: 46 bájt összesen (1 bájt OP_RETURN + 1 bájt hossz + 44 bájt adat)
       Érték: 0 BTC (elkölthetetlen, nem adódik az UTXO halmazhoz)

  [1]: Visszajáró a felhasználónak (opcionális, szabványos P2WPKH)
```

**Implementáció:** `src/pocx/assignments/opcodes.cpp`

### Visszavonás Tranzakció Formátum

```
Bemenetek:
  Legalább egy bemenetnek a plot cím egy P2WPKH kimenetét kell elköltenie,
  sima SIGHASH_ALL-lal aláírva (bizonyítja a tulajdonjogot + díjakat fizet).
  A tárca ezt a bemenetet helyezi előre; további bemenetek fedezhetik a díjakat.

Kimenetek:
  [0]: OP_RETURN (XCOP jelölő + plot cím)
       Formátum: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Méret: 26 bájt összesen (1 bájt OP_RETURN + 1 bájt hossz + 24 bájt adat)
       Érték: 0 BTC (elkölthetetlen, nem adódik az UTXO halmazhoz)

  [1]: Visszajáró a felhasználónak (opcionális, szabványos P2WPKH)
```

**Implementáció:** `src/pocx/assignments/opcodes.cpp`

### Jelölők

- **Megbízás Jelölő:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Visszavonás Jelölő:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementáció:** `src/pocx/assignments/opcodes.cpp`

### Fő Tranzakció Jellemzők

- Szabványos Bitcoin tranzakciók (nincs protokoll változás)
- OP_RETURN kimenetek bizonyíthatóan elkölthetetlenek (soha nem kerülnek az UTXO halmazba)
- Plot tulajdonjog bármely, a plot címről költő bemeneten lévő SIGHASH_ALL aláírással bizonyítva
- Alacsony költség (~200 bájt, jellemzően <0.0001 BTC díj)
- A tárca automatikusan a legnagyobb UTXO-t választja a plot címről a tulajdonjog bizonyításához

## Adatbázis Architektúra

### Tárolási Struktúra

Minden megbízás adat ugyanabban a LevelDB adatbázisban van tárolva, mint az UTXO halmaz (`chainstate/`), de külön kulcs előtagokkal:

```
chainstate/ LevelDB:
├─ UTXO Halmaz (Bitcoin Core szabványos)
│  └─ 'C' előtag: COutPoint → Coin
│
└─ Megbízás Állapot (PoCX kiegészítések)
   └─ 'A' előtag: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Teljes előzmény: minden megbízás plotonként időben
```

**Implementáció:** `src/txdb.cpp`

### ForgingAssignment Struktúra

```cpp
struct ForgingAssignment {
    // Azonosítás
    std::array<uint8_t, 20> plotAddress;      // Plot tulajdonos (20 bájtos P2WPKH hash)
    std::array<uint8_t, 20> forgingAddress;   // Kovácsolási jogok birtokosa (20 bájtos P2WPKH hash)

    // Megbízás életciklus
    uint256 assignment_txid;                   // Megbízást létrehozó tranzakció
    int assignment_height;                     // Blokk magasság létrehozáskor
    int assignment_effective_height;           // Mikor válik aktívvá (magasság + késleltetés)

    // Visszavonás életciklus
    bool revoked;                              // Visszavonták-e?
    uint256 revocation_txid;                   // Visszavonó tranzakció
    int revocation_height;                     // Blokk magasság visszavonáskor
    int revocation_effective_height;           // Mikor válik hatályossá a visszavonás (magasság + késleltetés)

    // Állapot lekérdező metódusok
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementáció:** `src/coins.h`

### Megbízás Állapotok

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nincs megbízás
    ASSIGNING = 1,   // Megbízás létrehozva, aktiválási késleltetésre vár
    ASSIGNED = 2,    // Megbízás aktív, kovácsolás engedélyezett
    REVOKING = 3,    // Visszavonva, de még aktív a késleltetési időszakban
    REVOKED = 4      // Teljesen visszavonva, már nem aktív
};
```

**Implementáció:** `src/coins.h`

### Adatbázis Kulcsok

```cpp
// Előzmény kulcs: teljes megbízás rekordot tárol
// Kulcs formátum: (előtag, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plot cím (20 bájt)
    int assignment_height;                // Magasság rendezés optimalizációhoz
    uint256 assignment_txid;              // Tranzakció ID
};
```

**Implementáció:** `src/txdb.cpp`

### Előzmény Nyilvántartás

- Minden megbízás permanensen tárolva (soha nem törölve, csak reorg esetén)
- Több megbízás plotonként időben nyilvántartva
- Teljes audit nyomvonal és előzmény állapot lekérdezések lehetővé tétele
- Visszavont megbízások az adatbázisban maradnak `revoked=true` értékkel

## Blokk Feldolgozás

### ConnectBlock Integráció

A megbízás és visszavonás OP_RETURN-ok a blokk csatlakoztatás során feldolgozva a `validation.cpp`-ben:

```cpp
// Hely: Script validáció után, UpdateCoins előtt
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // OP_RETURN adat elemzése
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Tulajdonjog ellenőrzése (tx-et plot tulajdonosnak kell aláírnia)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Plot állapot ellenőrzése (UNASSIGNED vagy REVOKED kell legyen)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Plotonként blokkonként legfeljebb egy megbízás
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Új megbízás létrehozása
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Visszavonási adat tárolása
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // OP_RETURN adat elemzése
            auto plot_addr = ParseRevocationOpReturn(output);

            // Tulajdonjog ellenőrzése
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Aktuális megbízás lekérése - a visszavonáshoz ASSIGNED állapotban kell lennie
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Plotonként blokkonként legfeljebb egy visszavonás, és egy sem
            // az ugyanabban a blokkban megbízott plothoz
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Régi állapot tárolása visszavonáshoz
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Visszavontként jelölés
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

// UpdateCoins normálisan folytatódik (automatikusan kihagyja az OP_RETURN kimeneteket)
```

**Implementáció:** `src/validation.cpp:ConnectBlock()`

### Tulajdonjog Ellenőrzés

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Ellenőrzés, hogy legalább egy bemenet a plot tulajdonos által sima SIGHASH_ALL-lal aláírt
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
            // A P2WPKH tanú <aláírás> <pubkey>; az aláírás utolsó
            // bájtja a hash típus. Magát az aláírást a script validáció ellenőrzi.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Csak a sima `SIGHASH_ALL` hitelesíti a jelölőt: a `NONE` és a `SINGLE` nem fedi le az OP_RETURN kimenetet, az `ALL|ANYONECANPAY` pedig szándékosan szigorúbb szabályként van kizárva.

**Implementáció:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Aktiválási Késleltetések

A megbízások és visszavonások konfigurálható aktiválási késleltetésekkel rendelkeznek a reorg támadások megakadályozására:

```cpp
// Konszenzus paraméterek (hálózatonként konfigurálható)
// Mainnet/testnet értékek (2 perces blokkidő); regtest 4-et és 8-at használ
consensus.nForgingAssignmentDelay = 30;    // Megbízás aktiválási késleltetés (~1 óra)
consensus.nForgingRevocationDelay = 720;   // Visszavonás aktiválási késleltetés (~1 nap)
```

**Állapot Átmenetek:**
- Megbízás: `UNASSIGNED → ASSIGNING (késleltetés) → ASSIGNED`
- Visszavonás: `ASSIGNED → REVOKING (késleltetés) → REVOKED`

**Implementáció:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempool Validáció

A megbízás és visszavonás tranzakciók mempool elfogadáskor validálva az érvénytelen tranzakciók hálózati terjesztés előtti elutasítására.

### Tranzakció-Szintű Ellenőrzések (CheckTransaction)

A `src/consensus/tx_check.cpp`-ben végrehajtva, lánc állapot hozzáférés nélkül:

1. **Maximum Egy POCX OP_RETURN:** A tranzakció nem tartalmazhat több POCX/XCOP jelölőt

**Implementáció:** `src/consensus/tx_check.cpp`

### Mempool Elfogadási Ellenőrzések (PreChecks)

A `src/validation.cpp`-ben végrehajtva teljes lánc állapot és mempool hozzáféréssel:

#### Megbízás Validáció

1. **Plot Tulajdonjog:** A tranzakciót a plot tulajdonosnak kell aláírnia (sima SIGHASH_ALL)
2. **Plot Állapot:** A plot UNASSIGNED (0) vagy REVOKED (4) állapotban kell legyen
3. **Mempool Konfliktusok:** Nincs másik megbízás ehhez a plothoz a mempool-ban (`assignment-conflict`), kivéve, ha ez a tranzakció RBF-fel lecseréli azt

#### Visszavonás Validáció

1. **Plot Tulajdonjog:** A tranzakciót a plot tulajdonosnak kell aláírnia (sima SIGHASH_ALL)
2. **Aktív Megbízás:** A plot csak ASSIGNED (2) állapotban lehet
3. **Mempool Konfliktusok:** Nincs másik visszavonás ehhez a plothoz a mempool-ban (`revocation-conflict`), kivéve, ha ez a tranzakció RBF-fel lecseréli azt

A tárca által épített megbízás és visszavonás tranzakciók RBF-et jeleznek, így egy beragadt tranzakció díja megemelhető. A csomagok ellenőrzése ugyanígy történik: egy csomagban két tranzakció nem célozhatja ugyanazt a plotot (`package-assignment-conflict`).

**Implementáció:** `src/validation.cpp:PreChecks()`

### Eltávolítás a Mempool-ból

Egy blokk csatlakoztatása vagy egy reorg befejeződése után a `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` eltávolítja azokat a megbízás és visszavonás tranzakciókat, amelyeket a plot állapota a következő magasságon már nem enged meg (például egy második megbízást olyan plothoz, amelyet a blokkban éppen megbíztak).

**Implementáció:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Validációs Folyamat

```
Tranzakció Közvetítés
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Maximum egy POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Plot tulajdonjog ellenőrzése
  ✓ Megbízás állapot ellenőrzése
  ✓ Mempool konfliktusok ellenőrzése
       ↓
   Érvényes → Elfogadás Mempool-ba
   Érvénytelen → Elutasítás (nem terjesztve)
       ↓
Blokk Bányászat
       ↓
ConnectBlock() [validation.cpp]
  ✓ Minden ellenőrzés újravalidálása (mélységi védelem)
  ✓ Állapotváltozások alkalmazása
  ✓ Visszavonási info rögzítése
```

### Mélységi Védelem

Minden mempool validációs ellenőrzés újra végrehajtva a `ConnectBlock()` során a védelem érdekében:
- Mempool megkerülési támadások
- Rosszindulatú bányászoktól származó érvénytelen blokkok
- Szélső esetek reorg forgatókönyvek során

A blokk validáció marad mérvadó a konszenzushoz.

## Atomi Adatbázis Frissítések

### Háromrétegű Architektúra

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Memória Gyorsítótár) │  ← Megbízás változások memóriában nyomon követve
│   - Érmék: cacheCoins                   │
│   - Megbízások: pendingAssignments      │
│   - Piszkos nyilvántartás: dirtyPlots   │
│   - Törlések: deletedAssignments        │
│   - Memória nyilvántartás: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Adatbázis Réteg)        │  ← Egyetlen atomi írás
│   - BatchWrite(): UTXO-k + Megbízások   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Lemez Tárolás)               │  ← ACID garanciák
│   - Atomi tranzakció                    │
└─────────────────────────────────────────┘
```

### Flush Folyamat

Amikor `view.Flush()` hívásra kerül blokk csatlakoztatás során:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Az összes piszkos plot megbízás sorainak összegyűjtése
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Egyetlen hívás adja át az érméket, a megbízás írásokat és a tombstone-okat az alap nézetnek
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // A BatchWrite hiba esetén kivételt dob, így ide eljutva az írás véglegesítve lett
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementáció:** `src/coins.cpp:Flush()`

### Adatbázis Batch Írás

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Átmeneti állapot jelölése
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Minden érme változás írása (a nagy flush-ök több batch-re oszlanak)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Megbízás változások hozzáadása az utolsó batch-hez
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Konzisztens állapot jelölése
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (hiba esetén kivételt dob)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // (plot, magasság, txid) sorkulcsok halmaza
{
    // Előzmény sorok írása, a törlésre váró sorok kihagyásával
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Tombstone-nal jelölt sorok törlése; minden tombstone megnevezi a fizikai sorát
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementáció:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Atomitás Garanciák

- A megbízás írások és törlések az utolsó érme batch-be kerülnek, és a `DB_BEST_BLOCK` jelölővel együtt atomikusan véglegesítődnek
- Az érmék és megbízások soha nem íródnak külön műveletekben
- Ha egy flush megszakad, a Bitcoin Core `DB_HEAD_BLOCKS` összeomlás helyreállítása újrajátssza az érintett blokkokat, és a blokk adatokból újraépíti mind az érméket, mind a megbízásokat (`ApplyAssignmentEffectsForReplay` a `src/pocx/assignments/replay.cpp`-ben)

## Reorg Kezelés

### Visszavonási Adat Struktúra

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Megbízás hozzáadva (törlés visszavonáskor)
        MODIFIED = 1,   // Megbízás módosítva (visszaállítás visszavonáskor)
        REVOKED = 2     // Megbízás visszavonva (visszavonás visszaállítása)
    };

    UndoType type;
    ForgingAssignment assignment;  // Teljes állapot változás előtt
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO visszavonási adat
    std::vector<ForgingUndo> vforgingundo;  // Megbízás visszavonási adat
};
```

**Implementáció:** `src/undo.h`

### DisconnectBlock Folyamat

Amikor egy blokk leválasztásra kerül reorg során:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... szabványos UTXO leválasztás ...

    // Visszavonási adat olvasása lemezről
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Megbízás változások visszavonása (fordított sorrendben feldolgozva)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Megbízás hozzáadva - eltávolítás
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Megbízás visszavonva - vissza nem vont állapot visszaállítása
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Megbízás módosítva - előző állapot visszaállítása
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementáció:** `src/validation.cpp:DisconnectBlock()`

### Gyorsítótár Kezelés Reorg Során

```cpp
class CCoinsViewCache {
private:
    // Megbízás gyorsítótárak
    mutable PendingAssignmentsMap pendingAssignments;      // plot → függő megbízás sorok
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Módosított plotok nyomon követése
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstone-ok: flush-kor törlendő sorok (plot, magasság, txid)
    mutable size_t cachedAssignmentsUsage{0};              // Memória nyomon követés

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Ugyanarra a fizikai sorra vonatkozó tombstone törlése (a tx ugyanazon a magasságon újra bányászva)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. A sor eldobása a pendingAssignments-ből, ha jelen van
        // 2. Minden ezzel a txid-vel már kiírt (flush-olt) sor tombstone-nal jelölése a fizikai kulcsa alapján
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Figyelmeztetés naplózása, ha a megbízás egyik helyen sem található
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // A txid-hez tartozó meglévő függő sor helyben cserélve (plotonként és
        // txid-nként egy sor marad); hozzáfűzés csak akkor, ha nincs ilyen
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementáció:** `src/coins.cpp`

## RPC Interfész

### Csomópont Parancsok (Nincs Tárca Szükséges)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Visszaadja a megerősített megbízás állapotot egy plot címhez, az aktuális csúcson vagy az opcionális `height` magasságon:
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

- Visszavont megbízásnál a válasz a `revocation_txid`, `revocation_height` és `revocation_effective_height` mezőket is tartalmazza
- Megbízás nélküli plot esetén a válasz `has_assignment: false`, `state: "UNASSIGNED"` és üres `forging_address`
- Ha a `height` nincs megadva, és a mempool-ban megerősítetlen megbízás vagy visszavonás van a plothoz, egy `pending` objektum is megjelenik: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` csak megbízásoknál). Minden más mező továbbra is a megerősített állapotot mutatja.

**Implementáció:** `src/pocx/rpc/assignments.cpp`

### Tárca Parancsok (Tárca Szükséges)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Megbízás tranzakciót hoz létre:
- Automatikusan kiválasztja a legnagyobb UTXO-t a plot címről a tulajdonjog bizonyításához
- Tranzakciót épít OP_RETURN + visszajáró kimenettel (a visszajáró elmarad, ha dust lenne)
- Aláírja a plot tulajdonos kulcsával
- Közvetíti a hálózatra

Visszaadja: `txid`, `hex`, `plot_address` és `forging_address`. Az opcionális `fee_rate` BTCX/kvB-ben értendő.

**Implementáció:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Visszavonás tranzakciót hoz létre:
- Automatikusan kiválasztja a legnagyobb UTXO-t a plot címről a tulajdonjog bizonyításához
- Tranzakciót épít OP_RETURN + visszajáró kimenettel (a visszajáró elmarad, ha dust lenne)
- Aláírja a plot tulajdonos kulcsával
- Közvetíti a hálózatra

Visszaadja: `txid`, `hex` és `plot_address`.

**Implementáció:** `src/pocx/rpc/assignments_wallet.cpp`

#### Elutasított Tranzakciók

Ha a helyi mempool nem fogadja el a tranzakciót (például `plot-not-available-for-assignment`, `cannot-revoke-inactive` vagy mempool konfliktus miatt), mindkét parancs `RPC_TRANSACTION_REJECTED` hibával meghiúsul, a tárca pedig elveti (abandon) a tranzakciót, így a bemenetei újra elkölthetők, és később nem kerül újra beküldésre. `-walletbroadcast=0` esetén a tranzakció csak a tárcában kerül rögzítésre, és nem történik ellenőrzés.

### Tárca Tranzakció Létrehozás

A tárca tranzakció létrehozási folyamat:

```cpp
1. Címek elemzése és validálása (P2WPKH bech32 kell legyen)
2. OP_RETURN kimenet felépítése
3. Díjráta meghatározása; csak megerősített érmék használhatók
4. Kezdés a plot cím legnagyobb UTXO-jával (tulajdonjog bizonyítása)
5. További plot bemenetek, majd más tárca bemenetek hozzáadása, amíg a díj fedezve nincs
6. Visszajáró kimenet hozzáadása, vagy visszajáró nélkül, ha a visszajáró dust lenne
7. Egyszeri aláírás SIGHASH_ALL-lal
8. Az RPC véglegesíti (commit) és közvetíti a tranzakciót
```

**Fő felismerés:** A tárcának a plot címről kell költenie a tulajdonjog bizonyításához, így automatikusan kényszeríti az érme kiválasztást arról a címről.

**Implementáció:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Fájl Struktúra

### Központi Implementációs Fájlok

```
src/
├── coins.h                        # ForgingAssignment struct, CCoinsViewCache metódusok
├── coins.cpp                      # Gyorsítótár kezelés, batch írások
│
├── txdb.h                         # CCoinsViewDB megbízás metódusok
├── txdb.cpp                       # Adatbázis olvasás/írás
│
├── undo.h                         # ForgingUndo struktúra reorg-okhoz
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock integráció
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN formátum, elemzés, ellenőrzés
    │   ├── opcodes.cpp            # Jelölő definíciók, OP_RETURN műveletek, tulajdonjog ellenőrzés
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState segédfüggvények
    │   ├── assignment_state.cpp   # Megbízás állapot lekérdező függvények
    │   ├── replay.h               # Megbízás-hatások reorg/visszajátszása
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorg útvonal)
    │   ├── transactions.h         # Tárca tranzakció létrehozás API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Csomópont RPC parancsok (nincs tárca)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # Tárca RPC parancsok
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC-k
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genezis alap célérték, kompressziós ütemterv
```

> **Megjegyzés:** A megbízás-késleltetési konstansok `nForgingAssignmentDelay` / `nForgingRevocationDelay` a Bitcoin Core `Consensus::Params` struktúrájában (`src/consensus/params.h`) találhatók, és hálózatonként a `src/kernel/chainparams.cpp`-ben vannak beállítva — nem a `pocx/consensus/params.h`-ban.

## Teljesítmény Jellemzők

### Adatbázis Műveletek

- **Aktuális megbízás lekérése:** O(n) - minden megbízás átnézése a plot címhez a legfrissebb megtalálásához
- **Megbízás előzmény lekérése:** O(n) - minden megbízás iterálása a plothoz
- **Megbízás létrehozása:** O(1) - egyetlen beszúrás
- **Megbízás visszavonása:** O(1) - egyetlen frissítés
- **Reorg (megbízásonként):** O(1) - közvetlen visszavonási adat alkalmazás

Ahol n = megbízások száma plotonként (jellemzően kicsi, < 10)

### Memóriahasználat

- **Megbízásonként:** ~160 bájt (ForgingAssignment struct)
- **Gyorsítótár többlet:** Hash map többlet a piszkos nyilvántartáshoz
- **Tipikus blokk:** <10 megbízás = <2 KB memória

### Lemezhasználat

- **Megbízásonként:** ~200 bájt lemezen (LevelDB többlettel)
- **10000 megbízás:** ~2 MB lemezterület
- **Elhanyagolható az UTXO halmazhoz képest:** <0.001% a tipikus chainstate-nek

## Jelenlegi Korlátozások és Jövőbeli Munka

### Megbízás Előzmény Pruning

**Jelenlegi:** Minden megbízás korlátlan ideig tárolva

**Hatás:** ~200 bájt megbízásonként örökké

**Jövő:** Opcionális pruning a teljesen visszavont, N blokknál régebbi megbízásokhoz

**Megjegyzés:** Valószínűleg nem lesz szükség — még 1 millió megbízás is = 200 MB

## Tesztelési Állapot

### Implementált Tesztek

✅ OP_RETURN elemzés és validáció
✅ Tulajdonjog ellenőrzés
✅ ConnectBlock megbízás létrehozás
✅ ConnectBlock visszavonás
✅ DisconnectBlock reorg kezelés
✅ Adatbázis olvasás/írás műveletek
✅ Állapot átmenetek (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC parancsok (get_assignment, create_assignment, revoke_assignment)
✅ Tárca tranzakció létrehozás

### Teszt Lefedettségi Területek

- Egységtesztek: `src/pocx/test/pocx_*_tests.cpp`
- Integrációs tesztek: `test/pocx/functional/feature_pocx_*.py`

## Konszenzus Szabályok

### Megbízás Létrehozási Szabályok

1. **Tulajdonjog:** A tranzakciót a plot tulajdonosnak kell aláírnia (P2WPKH bemenet a plot címről, sima SIGHASH_ALL)
2. **Állapot:** A plot UNASSIGNED vagy REVOKED állapotban kell legyen
3. **Formátum:** Érvényes OP_RETURN POCX jelölővel + 2x 20 bájtos cím
4. **Egyediség:** Egyszerre egy aktív megbízás plotonként, és blokkonként plotonként legfeljebb egy megbízás

### Visszavonási Szabályok

1. **Tulajdonjog:** A tranzakciót a plot tulajdonosnak kell aláírnia (P2WPKH bemenet a plot címről, sima SIGHASH_ALL)
2. **Állapot:** A plot ASSIGNED állapotban kell legyen (nem ASSIGNING, REVOKING vagy REVOKED)
3. **Formátum:** Érvényes OP_RETURN XCOP jelölővel + 20 bájtos cím
4. **Egyediség:** Blokkonként plotonként legfeljebb egy visszavonás, és egy sem az ugyanabban a blokkban megbízott plothoz

### Aktiválási Szabályok

- **Megbízás aktiválás:** `assignment_height + nForgingAssignmentDelay`
- **Visszavonás aktiválás:** `revocation_height + nForgingRevocationDelay`
- **Késleltetések:** Hálózatonként konfigurálható (mainnet/testnet: 30 blokk ≈ 1 óra megbízásokhoz, 720 blokk ≈ 1 nap visszavonásokhoz; regtest: 4 és 8)

### Blokk Validáció

- Érvénytelen megbízás/visszavonás → blokk elutasítva (konszenzus hiba)
- OP_RETURN kimenetek automatikusan kizárva az UTXO halmazból (szabványos Bitcoin viselkedés)
- Megbízás feldolgozás az UTXO frissítések előtt történik a ConnectBlock-ban

## Összefoglalás

Az implementált PoCX kovácsolási megbízási rendszer biztosítja:

✅ **Egyszerűség:** Szabványos Bitcoin tranzakciók, nincs speciális UTXO
✅ **Költséghatékonyság:** Nincs dust követelmény, csak tranzakciós díjak
✅ **Reorg Biztonság:** Átfogó visszavonási adatok helyreállítják a helyes állapotot
✅ **Atomi Frissítések:** Adatbázis konzisztencia LevelDB batch-eken keresztül
✅ **Teljes Előzmény:** Teljes audit nyomvonal minden megbízásról időben
✅ **Tiszta Architektúra:** Minimális Bitcoin Core módosítások, izolált PoCX kód
✅ **Termelési Kész:** Teljesen implementálva, tesztelve és működőképes

### Implementációs Minőség

- **Kód szervezés:** Kiváló - tiszta elválasztás a Bitcoin Core és PoCX között
- **Hibakezelés:** Átfogó konszenzus validáció
- **Dokumentáció:** Kód megjegyzések és struktúra jól dokumentált
- **Tesztelés:** Központi funkcionalitás tesztelve, integráció ellenőrizve

### Fő Tervezési Döntések Validálva

1. ✅ Csak OP_RETURN megközelítés (vs UTXO-alapú)
2. ✅ Különálló adatbázis tárolás (vs Coin extraData)
3. ✅ Teljes előzmény nyilvántartás (vs csak aktuális)
4. ✅ Aláírás általi tulajdonjog (vs UTXO költés)
5. ✅ Aktiválási késleltetések (megakadályozza a reorg támadásokat)

A rendszer sikeresen eléri az összes architekturális célt egy tiszta, karbantartható implementációval.

---

[← Előző: Konszenzus és Bányászat](3-consensus-and-mining.md) | [📘 Tartalomjegyzék](index.md) | [Következő: Időszinkronizáció →](5-timing-security.md)
