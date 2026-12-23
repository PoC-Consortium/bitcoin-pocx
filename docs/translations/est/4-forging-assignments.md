[← Eelmine: Konsensus ja kaevandamine](3-consensus-and-mining.md) | [📘 Sisukord](index.md) | [Järgmine: Ajasünkroniseerimine →](5-timing-security.md)

---

# Peatükk 4: PoCX sepistamismäärangute süsteem

## Kokkuvõte

See dokument kirjeldab PoCX sepistamismäärangute süsteemi, mis kasutab OP_RETURN-ainult arhitektuuri. Süsteem võimaldab plotiomanikel delegeerida sepistamisõigused eraldi aadressidele läbi ahelas olevate tehingute, täieliku ümberkorralduste ohutuse ja aatomiliste andmebaasi operatsioonidega.

## Põhidisaini filosoofia

**Põhiprintsiip:** Määrangud on õigused, mitte varad

- Pole erilisi UTXO-sid jälgida ega kulutada
- Määrangute olekut hoitakse eraldi UTXO kogumist
- Omand tõestatakse tehingu allkirjaga, mitte UTXO kulutamisega
- Täielik ajaloo jälgimine täieliku auditijälje jaoks
- Aatomilised andmebaasi uuendused läbi LevelDB pakkkirjutuste

## Tehingu struktuur

### Määrangu tehingu vorming

```
Sisendid:
  Vähemalt üks sisend peab kulutama plotiaadressi P2WPKH väljundit,
  allkirjastatud lihtsa SIGHASH_ALL-iga (tõestab omandi + maksab tasud).
  Rahakott paneb selle sisendi esimeseks; lisasisendid võivad katta tasusid.

Väljundid:
  [0]: OP_RETURN (POCX marker + plotiaadress + sepistamisaadress)
       Vorming: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Suurus: 46 baiti kokku (1 bait OP_RETURN + 1 bait pikkus + 44 baiti andmed)
       Väärtus: 0 BTCX (kulutamatu, ei lisata UTXO kogumisse)

  [1]: Vahetus tagasi kasutajale (valikuline, standardne P2WPKH)
```

**Implementatsioon:** `src/pocx/assignments/opcodes.cpp`

### Tühistamise tehingu vorming

```
Sisendid:
  Vähemalt üks sisend peab kulutama plotiaadressi P2WPKH väljundit,
  allkirjastatud lihtsa SIGHASH_ALL-iga (tõestab omandi + maksab tasud).
  Rahakott paneb selle sisendi esimeseks; lisasisendid võivad katta tasusid.

Väljundid:
  [0]: OP_RETURN (XCOP marker + plotiaadress)
       Vorming: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Suurus: 26 baiti kokku (1 bait OP_RETURN + 1 bait pikkus + 24 baiti andmed)
       Väärtus: 0 BTCX (kulutamatu, ei lisata UTXO kogumisse)

  [1]: Vahetus tagasi kasutajale (valikuline, standardne P2WPKH)
```

**Implementatsioon:** `src/pocx/assignments/opcodes.cpp`

### Markerid

- **Määrangu marker:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Tühistamise marker:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementatsioon:** `src/pocx/assignments/opcodes.cpp`

### Tehingu põhiomadused

- Standardsed Bitcoin tehingud (protokollimuudatusi pole)
- OP_RETURN väljundid on tõestatavalt kulutamatud (ei lisata kunagi UTXO kogumisse)
- Ploti omand tõestatakse SIGHASH_ALL allkirjaga mis tahes sisendil, mis kulutab plotiaadressilt
- Madal kulu (~200 baiti, tavaliselt <0.0001 BTCX tasu)
- Rahakott valib automaatselt suurima UTXO plotiaadressilt omandi tõestamiseks

## Andmebaasi arhitektuur

### Hoiustusstruktuur

Kõik määrangute andmed hoitakse samas LevelDB andmebaasis kui UTXO kogum (`chainstate/`), kuid eraldi võtme prefiksitega:

```
chainstate/ LevelDB:
├─ UTXO kogum (Bitcoin Core standard)
│  └─ 'C' prefiks: COutPoint → Coin
│
└─ Määrangute olek (PoCX lisandused)
   └─ 'A' prefiks: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Täielik ajalugu: kõik määrangud ploti kohta aja jooksul
```

**Implementatsioon:** `src/txdb.cpp`

### ForgingAssignment struktuur

```cpp
struct ForgingAssignment {
    // Identiteet
    std::array<uint8_t, 20> plotAddress;      // Plotiomanik (20-baidine P2WPKH räsi)
    std::array<uint8_t, 20> forgingAddress;   // Sepistamisõiguste omanik (20-baidine P2WPKH räsi)

    // Määrangu elutsükkel
    uint256 assignment_txid;                   // Tehing, mis lõi määrangu
    int assignment_height;                     // Ploki kõrgus loomise ajal
    int assignment_effective_height;           // Millal see aktiveerub (kõrgus + viivitus)

    // Tühistamise elutsükkel
    bool revoked;                              // Kas see on tühistatud?
    uint256 revocation_txid;                   // Tehing, mis tühistas selle
    int revocation_height;                     // Ploki kõrgus tühistamise ajal
    int revocation_effective_height;           // Millal tühistamine jõustub (kõrgus + viivitus)

    // Oleku päringumeetodid
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementatsioon:** `src/coins.h`

### Määrangute olekud

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Määrangut pole
    ASSIGNING = 1,   // Määrang loodud, ootab aktiveerimise viivitust
    ASSIGNED = 2,    // Määrang aktiivne, sepistamine lubatud
    REVOKING = 3,    // Tühistatud, kuid endiselt aktiivne viivitusperioodi jooksul
    REVOKED = 4      // Täielikult tühistatud, enam mitte aktiivne
};
```

**Implementatsioon:** `src/coins.h`

### Andmebaasi võtmed

```cpp
// Ajaloo võti: hoiab täielikku määrangu kirjet
// Võtme vorming: (prefiks, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plotiaadress (20 baiti)
    int assignment_height;                // Kõrgus sortimise optimeerimiseks
    uint256 assignment_txid;              // Tehingu ID
};
```

**Implementatsioon:** `src/txdb.cpp`

### Ajaloo jälgimine

- Iga määrang hoitakse püsivalt (ei kustutata kunagi, v.a ümberkorralduse korral)
- Mitu määrangut ploti kohta jälgitakse aja jooksul
- Võimaldab täielikku auditijälge ja ajaloolisi olekupäringuid
- Tühistatud määrangud jäävad andmebaasi `revoked=true` märgisega

## Ploki töötlemine

### ConnectBlock integratsioon

Määrangu ja tühistamise OP_RETURN-e töödeldakse ploki ühendamise ajal failis `validation.cpp`:

```cpp
// Asukoht: Pärast skripti valideerimist, enne UpdateCoins'i
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parsi OP_RETURN andmed
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verifitseeri omand (tx peab olema allkirjastatud plotiomaniku poolt)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Kontrolli ploti olekut (peab olema UNASSIGNED või REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Kõige rohkem üks määrang ploti kohta plokis
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Loo uus määrang
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Salvesta tagasivõtmise andmed
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parsi OP_RETURN andmed
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verifitseeri omand
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Hangi praegune määrang - tühistamiseks peab olema ASSIGNED olekus
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Kõige rohkem üks tühistamine ploti kohta plokis ja mitte ühtegi
            // samas plokis määratud plotile
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Salvesta vana olek tagasivõtmiseks
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Märgi tühistatuks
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

// UpdateCoins jätkab normaalselt (jätab automaatselt OP_RETURN väljundid vahele)
```

**Implementatsioon:** `src/validation.cpp:ConnectBlock()`

### Omandi verifitseerimine

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Kontrolli, et vähemalt üks sisend on allkirjastatud plotiomaniku poolt lihtsa SIGHASH_ALL-iga
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Kontrolli, kas P2WPKH tunnistajaprogramm vastab plotiaadressile
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // P2WPKH tunnistaja on <signature> <pubkey>; allkirja viimane
            // bait on räsitüüp. Allkirja ennast kontrollib skripti valideerimine.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Markerit volitab ainult lihtne `SIGHASH_ALL`: `NONE` ja `SINGLE` ei seo allkirja OP_RETURN väljundiga ning `ALL|ANYONECANPAY` on välistatud teadlikult rangema reeglina.

**Implementatsioon:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Aktiveerimise viivitused

Määrangutel ja tühistamistel on fikseeritud, võrgupõhised aktiveerimise viivitused, et takistada kiiret ümbermääramist plokkide võidujooksude ja hargnemiste ajal:

```cpp
// Konsensuse parameetrid (fikseeritud võrgu kohta)
// Mainnet'i/testnet'i väärtused (2-minutiline plokiaeg); regtest kasutab 4 ja 8
consensus.nForgingAssignmentDelay = 30;    // Määrangu aktiveerimise viivitus (~1 tund)
consensus.nForgingRevocationDelay = 720;   // Tühistamise aktiveerimise viivitus (~1 päev)
```

**Oleku üleminekud:**
- Määrang: `UNASSIGNED → ASSIGNING (viivitus) → ASSIGNED`
- Tühistamine: `ASSIGNED → REVOKING (viivitus) → REVOKED`

**Implementatsioon:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempool'i valideerimine

Määrangu ja tühistamise tehinguid valideeritakse mempool'i vastuvõtul, et lükata tagasi kehtetud tehingud enne võrgu levikut.

### Tehingu taseme kontrollid (CheckTransaction)

Tehakse failis `src/consensus/tx_check.cpp` ilma ahela oleku juurdepääsuta:

1. **Maksimaalselt üks POCX OP_RETURN:** Tehing ei saa sisaldada mitut POCX/XCOP markerit

**Implementatsioon:** `src/consensus/tx_check.cpp`

### Mempool'i vastuvõtu kontrollid (PreChecks)

Tehakse failis `src/validation.cpp` täieliku ahela oleku ja mempool'i juurdepääsuga:

#### Määrangu valideerimine

1. **Ploti omand:** Tehing peab olema allkirjastatud plotiomaniku poolt (lihtne SIGHASH_ALL)
2. **Ploti olek:** Plott peab olema UNASSIGNED (0) või REVOKED (4)
3. **Mempool'i konfliktid:** Pole teist määrangut sellele plotile mempool'is (`assignment-conflict`), välja arvatud juhul, kui see tehing asendab selle RBF-i kaudu

#### Tühistamise valideerimine

1. **Ploti omand:** Tehing peab olema allkirjastatud plotiomaniku poolt (lihtne SIGHASH_ALL)
2. **Aktiivne määrang:** Plott peab olema ainult ASSIGNED (2) olekus
3. **Mempool'i konfliktid:** Pole teist tühistamist sellele plotile mempool'is (`revocation-conflict`), välja arvatud juhul, kui see tehing asendab selle RBF-i kaudu

Rahakoti loodud määrangu- ja tühistamistehingud signaliseerivad RBF-i, nii et kinnijäänud tehingu tasu saab tõsta. Pakette kontrollitakse samamoodi: kaks tehingut ühes paketis ei tohi sihtida sama plotti (`package-assignment-conflict`).

**Implementatsioon:** `src/validation.cpp:PreChecks()`

### Mempool'ist väljatõrjumine

Pärast ploki ühendamist või ümberkorralduse lõppemist tõrjub `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` mempool'ist välja määrangu- ja tühistamistehingud, mida ploti olek järgmisel kõrgusel enam ei luba (näiteks teine määrang plotile, mis just selles plokis määrati).

**Implementatsioon:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Valideerimise voog

```
Tehingu edastamine
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Maks üks POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Verifitseeri ploti omand
  ✓ Kontrolli määrangu olekut
  ✓ Kontrolli mempool'i konflikte
       ↓
   Kehtiv → Aktsepteeri mempool'i
   Kehtetu → Lükka tagasi (ära levita)
       ↓
Ploki kaevandamine
       ↓
ConnectBlock() [validation.cpp]
  ✓ Valideeri kõik kontrollid uuesti (kaitse sügavuti)
  ✓ Rakenda oleku muudatused
  ✓ Salvesta tagasivõtmise info
```

### Kaitse sügavuti

Kõik mempool'i valideerimise kontrollid tehakse uuesti `ConnectBlock()` ajal, et kaitsta:
- Mempool'i möödaviimise rünnakute eest
- Pahatahtlike kaevandajate kehtetute plokkide eest
- Äärjuhtude eest ümberkorralduse stsenaariumites

Ploki valideerimine jääb konsensuse jaoks autoriteediks.

## Aatomilised andmebaasi uuendused

### Kolmekihiline arhitektuur

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (mälu vahemälu)       │  ← Määrangute muudatused jälgitakse mälus
│   - Mündid: cacheCoins                  │
│   - Määrangud: pendingAssignments       │
│   - Muudetud jälgimine: dirtyPlots      │
│   - Kustutamised: deletedAssignments    │
│   - Mälu jälgimine: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (andmebaasi kiht)        │  ← Üks aatomiline kirjutamine
│   - BatchWrite(): UTXO-d + määrangud    │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (ketta hoiustus)              │  ← ACID garantiid
│   - Aatomiline tehing                   │
└─────────────────────────────────────────┘
```

### Flush protsess

Kui `view.Flush()` kutsutakse ploki ühendamise ajal:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Kogu kõigi muudetud plottide määranguread
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Üks kutse annab mündid, määrangute kirjutused ja kustutusmärked baasvaatele
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite viskab ebaõnnestumisel erindi, seega siia jõudmine tähendab, et kirjutus on kinnitatud
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementatsioon:** `src/coins.cpp:Flush()`

### Andmebaasi pakkkirjutamine

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Märgi üleminekuolek
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Kirjuta kõik mündimuudatused (suured flush'id jagatakse mitmeks pakiks)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Lisa määrangu muudatused viimasesse pakki
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Märgi järjepidev olek
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (ebaõnnestumisel viskab erindi)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // (plot, height, txid) reavõtmete hulk
{
    // Kirjuta ajaloo read, jättes vahele read, mis kohe kustutatakse
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Kustuta kustutusmärkega read; iga kustutusmärge nimetab oma füüsilise rea
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementatsioon:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Aatomilisuse garantiid

- Määrangute kirjutused ja kustutamised lähevad viimasesse müntide pakki ja kinnitatakse aatomiliselt koos `DB_BEST_BLOCK` markeriga
- Münte ja määranguid ei kirjutata kunagi eraldi operatsioonides
- Kui flush katkeb, taasesitab Bitcoin Core'i `DB_HEAD_BLOCKS` kokkujooksmise taaste mõjutatud plokid, ehitades nii mündid kui ka määrangud plokiandmetest uuesti üles (`ApplyAssignmentEffectsForReplay` failis `src/pocx/assignments/replay.cpp`)

## Ümberkorralduste käsitlemine

### Tagasivõtmise andmestruktuur

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Määrang lisati (kustuta tagasivõtmisel)
        MODIFIED = 1,   // Määrangut muudeti (taasta tagasivõtmisel)
        REVOKED = 2     // Määrang tühistati (tühista tühistamine tagasivõtmisel)
    };

    UndoType type;
    ForgingAssignment assignment;  // Täielik olek enne muudatust
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO tagasivõtmise andmed
    std::vector<ForgingUndo> vforgingundo;  // Määrangu tagasivõtmise andmed
};
```

**Implementatsioon:** `src/undo.h`

### DisconnectBlock protsess

Kui plokk lahtiühendatakse ümberkorralduse ajal:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standardne UTXO lahtiühendamine ...

    // Loe tagasivõtmise andmed kettalt
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Võta tagasi määrangu muudatused (töötle vastupidises järjekorras)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Määrang lisati - eemalda see
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Määrang tühistati - taasta tühistamata olek
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Määrangut muudeti - taasta eelmine olek
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementatsioon:** `src/validation.cpp:DisconnectBlock()`

### Vahemälu haldamine ümberkorralduse ajal

```cpp
class CCoinsViewCache {
private:
    // Määrangute vahemälud
    mutable PendingAssignmentsMap pendingAssignments;      // plott → ootel määranguread
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Jälgi muudetud plotte
    mutable DeletedAssignmentsSet deletedAssignments;      // Kustutusmärked: read (plot, height, txid), mis flush'il kustutatakse
    mutable size_t cachedAssignmentsUsage{0};              // Mälu jälgimine

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Tühista sama füüsilise rea kustutusmärge (tx kaevandati uuesti samal kõrgusel)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Eemalda rida pendingAssignments'ist, kui see seal on
        // 2. Märgi iga selle txid-ga flush'itud rida kustutatuks selle füüsilise võtme järgi
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Logi hoiatus, kui määrangut ei leitud kummastki kohast
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Asenda selle txid olemasolev ootel rida kohapeal (säilitab ühe
        // rea ploti ja txid kohta); lisa lõppu ainult siis, kui seda pole
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementatsioon:** `src/coins.cpp`

## RPC liides

### Sõlme käsud (rahakotti pole vaja)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Tagastab plotiaadressi kinnitatud määrangu oleku praegusel tipul või valikulisel kõrgusel `height`:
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

- Tühistatud määrang tagastab lisaks väljad `revocation_txid`, `revocation_height` ja `revocation_effective_height`
- Määranguta plott tagastab `has_assignment: false`, `state: "UNASSIGNED"` ja tühja `forging_address` välja
- Kui `height` on ära jäetud ja mempool'is on ploti jaoks kinnitamata määrang või tühistamine, lisatakse objekt `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` ainult määrangute puhul). Kõik muud väljad kajastavad endiselt kinnitatud vaadet.

**Implementatsioon:** `src/pocx/rpc/assignments.cpp`

### Rahakoti käsud (rahakott vajalik)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Loob määrangu tehingu:
- Valib automaatselt suurima UTXO plotiaadressilt omandi tõestamiseks
- Ehitab tehingu OP_RETURN + vahetusväljundiga (vahetus jäetakse ära, kui see oleks tolm)
- Allkirjastab plotiomaniku võtmega
- Edastab võrku

Tagastab `txid`, `hex`, `plot_address` ja `forging_address`. Valikuline `fee_rate` on ühikus BTCX/kvB.

**Implementatsioon:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Loob tühistamise tehingu:
- Valib automaatselt suurima UTXO plotiaadressilt omandi tõestamiseks
- Ehitab tehingu OP_RETURN + vahetusväljundiga (vahetus jäetakse ära, kui see oleks tolm)
- Allkirjastab plotiomaniku võtmega
- Edastab võrku

Tagastab `txid`, `hex` ja `plot_address`.

**Implementatsioon:** `src/pocx/rpc/assignments_wallet.cpp`

#### Tagasilükatud tehingud

Kui lokaalne mempool tehingut vastu ei võta (näiteks `plot-not-available-for-assignment`, `cannot-revoke-inactive` või mempool'i konflikt), ebaõnnestuvad mõlemad käsud veaga `RPC_TRANSACTION_REJECTED` ja rahakott hülgab tehingu, nii et selle sisendid on taas kulutatavad ja seda ei esitata hiljem uuesti. Valikuga `-walletbroadcast=0` salvestatakse tehing ainult rahakotti ja kontrolli ei tehta.

### Rahakoti tehingu loomine

Rahakoti tehingu loomise protsess:

```
1. Parsi ja valideeri aadressid (peavad olema P2WPKH bech32)
2. Ehita OP_RETURN väljund
3. Määra tasumäär; kasutatakse ainult kinnitatud münte
4. Alusta suurima UTXO-ga plotiaadressilt (tõestab omandi)
5. Lisa täiendavaid ploti sisendeid, seejärel muid rahakoti sisendeid, kuni tasu on kaetud
6. Lisa vahetusväljund või jäta vahetus ära, kui see oleks tolm
7. Allkirjasta üks kord SIGHASH_ALL-iga
8. RPC teeb tehingule commit'i ja edastab selle võrku
```

**Põhiline taipamine:** Rahakott peab kulutama plotiaadressilt omandi tõestamiseks, seega sunnib see automaatselt mündi valiku sellelt aadressilt.

**Implementatsioon:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Failistruktuur

### Põhiimplementatsiooni failid

```
src/
├── coins.h                        # ForgingAssignment struktuur, CCoinsViewCache meetodid
├── coins.cpp                      # Vahemälu haldamine, pakkkirjutused
│
├── txdb.h                         # CCoinsViewDB määrangu meetodid
├── txdb.cpp                       # Andmebaasi lugemine/kirjutamine
│
├── undo.h                         # ForgingUndo struktuur ümberkorralduste jaoks
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock integratsioon
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN vorming, parsimine, verifitseerimine
    │   ├── opcodes.cpp            # Markeri definitsioonid, OP_RETURN op-d, omandi kontroll
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState abistajad
    │   ├── assignment_state.cpp   # Määrangu oleku päringufunktsioonid
    │   ├── replay.h               # Määrangu mõjude ümberkorraldus/taasesitus
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (ümberkorralduse tee)
    │   ├── transactions.h         # Rahakoti tehingu loomise API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Sõlme RPC käsud (ilma rahakotita)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # Rahakoti RPC käsud
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC-d
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, geneesise baassihtmärk, kompressiooni ajakava
```

> **Märkus:** Määrangu viivituse konstandid `nForgingAssignmentDelay` / `nForgingRevocationDelay` asuvad Bitcoin Core'i `Consensus::Params` struktuuris (`src/consensus/params.h`) ja määratakse võrgupõhiselt failis `src/kernel/chainparams.cpp` — mitte failis `pocx/consensus/params.h`.

## Jõudluse omadused

### Andmebaasi operatsioonid

- **Hangi praegune määrang:** O(n) - skaneeri kõik määrangud plotiaadressi jaoks, et leida uusim
- **Hangi määrangute ajalugu:** O(n) - itereeri kõik määrangud ploti jaoks
- **Loo määrang:** O(1) - üks sisestamine
- **Tühista määrang:** O(1) - üks uuendus
- **Ümberkorraldus (määrangu kohta):** O(1) - otsene tagasivõtmise andmete rakendamine

Kus n = määrangute arv ploti kohta (tavaliselt väike, < 10)

### Mälu kasutus

- **Määrangu kohta:** ~160 baiti (ForgingAssignment struktuur)
- **Vahemälu üldkulu:** Räsikaardi üldkulu muudetud jälgimiseks
- **Tüüpiline plokk:** <10 määrangut = <2 KB mälu

### Ketta kasutus

- **Määrangu kohta:** ~200 baiti kettal (koos LevelDB üldkuluga)
- **10000 määrangut:** ~2 MB kettaruumi
- **Tühine võrreldes UTXO kogumiga:** <0.001% tüüpilisest chainstate'ist

## Praegused piirangud ja tulevane töö

### Määrangute ajaloo pügamine

**Praegune:** Kõik määrangud hoitakse määramata ajaks

**Mõju:** ~200 baiti määrangu kohta igavesti

**Märkus:** Tõenäoliselt pole vajalik - isegi 1 miljon määrangut = 200 MB

## Testimise staatus

### Implementeeritud testid

- ✅ OP_RETURN parsimine ja valideerimine
- ✅ Omandi verifitseerimine
- ✅ ConnectBlock määrangu loomine
- ✅ ConnectBlock tühistamine
- ✅ DisconnectBlock ümberkorralduste käsitlemine
- ✅ Andmebaasi lugemis/kirjutamisoperatsioonid
- ✅ Oleku üleminekud (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
- ✅ RPC käsud (get_assignment, create_assignment, revoke_assignment)
- ✅ Rahakoti tehingu loomine

### Testi katvuse valdkonnad

- Ühikutestid: `src/pocx/test/pocx_*_tests.cpp`
- Integratsioonitestid: `test/pocx/functional/feature_pocx_*.py`

## Konsensusreeglid

### Määrangu loomise reeglid

1. **Omand:** Tehing peab olema allkirjastatud plotiomaniku poolt (P2WPKH sisend plotiaadressilt, lihtne SIGHASH_ALL)
2. **Olek:** Plott peab olema UNASSIGNED või REVOKED olekus
3. **Vorming:** Kehtiv OP_RETURN POCX markeriga + 2× 20-baidised aadressid
4. **Unikaalsus:** Üks aktiivne määrang ploti kohta korraga ja kõige rohkem üks määrang ploti kohta plokis

### Tühistamise reeglid

1. **Omand:** Tehing peab olema allkirjastatud plotiomaniku poolt (P2WPKH sisend plotiaadressilt, lihtne SIGHASH_ALL)
2. **Olek:** Plott peab olema ASSIGNED olekus (mitte ASSIGNING, REVOKING ega REVOKED)
3. **Vorming:** Kehtiv OP_RETURN XCOP markeriga + 20-baidine aadress
4. **Unikaalsus:** Kõige rohkem üks tühistamine ploti kohta plokis ja mitte ühtegi samas plokis määratud plotile

### Aktiveerimise reeglid

- **Määrangu aktiveerimine:** `assignment_height + nForgingAssignmentDelay`
- **Tühistamise aktiveerimine:** `revocation_height + nForgingRevocationDelay`
- **Viivitused:** Fikseeritud võrgu kohta (mainnet/testnet: 30 plokki ≈ 1 tund määrangute jaoks, 720 plokki ≈ 1 päev tühistamiste jaoks; regtest: 4 ja 8)

### Ploki valideerimine

- Kehtetu määrang/tühistamine → plokk lükatakse tagasi (konsensuse ebaõnnestumine)
- OP_RETURN väljundid välistatakse automaatselt UTXO kogumist (standardne Bitcoin käitumine)
- Määrangute töötlemine toimub enne UTXO uuendusi ConnectBlock'is

## Kokkuvõte

Implementeeritud PoCX sepistamismäärangute süsteem pakub:

- ✅ **Lihtsus:** Standardsed Bitcoin tehingud, pole erilisi UTXO-sid
- ✅ **Kulutõhusus:** Pole tolmunõuet, ainult tehingutasud
- ✅ **Ümberkorralduste ohutus:** Põhjalikud tagasivõtmise andmed taastavad korrektse oleku
- ✅ **Aatomilised uuendused:** Andmebaasi järjepidevus läbi LevelDB pakkide
- ✅ **Täielik ajalugu:** Täielik auditijälg kõigist määrangutest aja jooksul
- ✅ **Puhas arhitektuur:** Minimaalsed Bitcoin Core'i modifikatsioonid, isoleeritud PoCX kood

---

[← Eelmine: Konsensus ja kaevandamine](3-consensus-and-mining.md) | [📘 Sisukord](index.md) | [Järgmine: Ajasünkroniseerimine →](5-timing-security.md)
