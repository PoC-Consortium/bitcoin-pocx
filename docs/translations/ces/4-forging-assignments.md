[← Předchozí: Konsenzus a těžba](3-consensus-and-mining.md) | [Obsah](index.md) | [Další: Časová synchronizace →](5-timing-security.md)

---

# Kapitola 4: Systém forging přiřazení PoCX

## Shrnutí

Tento dokument popisuje **implementovaný** systém forging přiřazení PoCX používající architekturu pouze s OP_RETURN. Systém umožňuje vlastníkům plotů delegovat práva na forging na oddělené adresy prostřednictvím on-chain transakcí, s plnou bezpečností vůči reorgům a atomickými databázovými operacemi.

**Stav:** Plně implementováno a funkční

## Základní filozofie návrhu

**Klíčový princip:** Přiřazení jsou oprávnění, nikoliv aktiva

- Žádná speciální UTXO ke sledování nebo utracení
- Stav přiřazení uložen odděleně od UTXO setu
- Vlastnictví prokázáno podpisem transakce, nikoliv utracením UTXO
- Kompletní sledování historie pro úplný audit trail
- Atomické aktualizace databáze prostřednictvím dávkových zápisů LevelDB

## Struktura transakcí

### Formát transakce přiřazení

```
Vstupy:
  Alespoň jeden vstup musí utrácet P2WPKH výstup adresy plotu
  a být podepsán prostým SIGHASH_ALL (prokazuje vlastnictví + platí poplatky).
  Peněženka umisťuje tento vstup jako první; další vstupy mohou pokrýt poplatky.

Výstupy:
  [0]: OP_RETURN (POCX marker + adresa plotu + forging adresa)
       Formát: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Velikost: 46 bajtů celkem (1 bajt OP_RETURN + 1 bajt délka + 44 bajtů data)
       Hodnota: 0 BTC (neutratitelné, nepřidáno do UTXO setu)

  [1]: Vrácení zbytku uživateli (volitelné, standardní P2WPKH)
```

**Implementace:** `src/pocx/assignments/opcodes.cpp`

### Formát transakce revokace

```
Vstupy:
  Alespoň jeden vstup musí utrácet P2WPKH výstup adresy plotu
  a být podepsán prostým SIGHASH_ALL (prokazuje vlastnictví + platí poplatky).
  Peněženka umisťuje tento vstup jako první; další vstupy mohou pokrýt poplatky.

Výstupy:
  [0]: OP_RETURN (XCOP marker + adresa plotu)
       Formát: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Velikost: 26 bajtů celkem (1 bajt OP_RETURN + 1 bajt délka + 24 bajtů data)
       Hodnota: 0 BTC (neutratitelné, nepřidáno do UTXO setu)

  [1]: Vrácení zbytku uživateli (volitelné, standardní P2WPKH)
```

**Implementace:** `src/pocx/assignments/opcodes.cpp`

### Markery

- **Marker přiřazení:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Marker revokace:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementace:** `src/pocx/assignments/opcodes.cpp`

### Klíčové charakteristiky transakcí

- Standardní Bitcoin transakce (žádné změny protokolu)
- Výstupy OP_RETURN jsou prokazatelně neutratitelné (nikdy nepřidány do UTXO setu)
- Vlastnictví plotu prokázáno podpisem SIGHASH_ALL na kterémkoliv vstupu utrácejícím z adresy plotu
- Nízké náklady (~200 bajtů, typicky <0,0001 BTC poplatek)
- Peněženka automaticky vybírá největší UTXO z adresy plotu pro prokázání vlastnictví

## Architektura databáze

### Struktura úložiště

Všechna data přiřazení jsou uložena ve stejné LevelDB databázi jako UTXO set (`chainstate/`), ale s oddělenými prefixy klíčů:

```
chainstate/ LevelDB:
├─ UTXO Set (standardní Bitcoin Core)
│  └─ Prefix 'C': COutPoint → Coin
│
└─ Stav přiřazení (doplňky PoCX)
   └─ Prefix 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Kompletní historie: všechna přiřazení na plot v čase
```

**Implementace:** `src/txdb.cpp`

### Struktura ForgingAssignment

```cpp
struct ForgingAssignment {
    // Identita
    std::array<uint8_t, 20> plotAddress;      // Vlastník plotu (20bajtový P2WPKH hash)
    std::array<uint8_t, 20> forgingAddress;   // Držitel práv na forging (20bajtový P2WPKH hash)

    // Životní cyklus přiřazení
    uint256 assignment_txid;                   // Transakce, která vytvořila přiřazení
    int assignment_height;                     // Výška bloku při vytvoření
    int assignment_effective_height;           // Kdy se stane aktivní (výška + zpoždění)

    // Životní cyklus revokace
    bool revoked;                              // Bylo toto revokováno?
    uint256 revocation_txid;                   // Transakce, která to revokovala
    int revocation_height;                     // Výška bloku při revokaci
    int revocation_effective_height;           // Kdy revokace nabude účinnosti (výška + zpoždění)

    // Metody pro dotazování stavu
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementace:** `src/coins.h`

### Stavy přiřazení

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Přiřazení neexistuje
    ASSIGNING = 1,   // Přiřazení vytvořeno, čeká na aktivační zpoždění
    ASSIGNED = 2,    // Přiřazení aktivní, forging povolen
    REVOKING = 3,    // Revokováno, ale stále aktivní během období zpoždění
    REVOKED = 4      // Plně revokováno, již není aktivní
};
```

**Implementace:** `src/coins.h`

### Klíče databáze

```cpp
// Klíč historie: ukládá kompletní záznam přiřazení
// Formát klíče: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Adresa plotu (20 bajtů)
    int assignment_height;                // Výška pro optimalizaci řazení
    uint256 assignment_txid;              // ID transakce
};
```

**Implementace:** `src/txdb.cpp`

### Sledování historie

- Každé přiřazení uloženo permanentně (nikdy nesmazáno, pokud není reorg)
- Více přiřazení na plot sledováno v čase
- Umožňuje kompletní audit trail a dotazy na historický stav
- Revokovaná přiřazení zůstávají v databázi s `revoked=true`

## Zpracování bloků

### Integrace ConnectBlock

OP_RETURNy přiřazení a revokace jsou zpracovány během připojení bloku v `validation.cpp`:

```cpp
// Umístění: Po validaci skriptu, před UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parsovat data OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Ověřit vlastnictví (tx musí být podepsána vlastníkem plotu)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Zkontrolovat stav plotu (musí být UNASSIGNED nebo REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Nejvýše jedno přiřazení na plot v jednom bloku
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Vytvořit nové přiřazení
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Uložit undo data
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parsovat data OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Ověřit vlastnictví
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Získat aktuální přiřazení - musí být ve stavu ASSIGNED pro zrušení
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Nejvýše jedna revokace na plot v jednom bloku a žádná pro
            // plot přiřazený ve stejném bloku
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Uložit starý stav pro undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Označit jako revokované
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

// UpdateCoins pokračuje normálně (automaticky přeskakuje výstupy OP_RETURN)
```

**Implementace:** `src/validation.cpp:ConnectBlock()`

### Ověření vlastnictví

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Zkontrolovat, že alespoň jeden vstup je podepsán vlastníkem plotu prostým SIGHASH_ALL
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
            // P2WPKH witness je <signature> <pubkey>; poslední bajt podpisu
            // je typ hashe. Samotný podpis kontroluje validace skriptu.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Marker autorizuje pouze prostý `SIGHASH_ALL`: `NONE` a `SINGLE` se nezavazují k výstupu OP_RETURN a `ALL|ANYONECANPAY` je vyloučen jako záměrně přísnější pravidlo.

**Implementace:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Aktivační zpoždění

Přiřazení a revokace mají konfigurovatelná aktivační zpoždění pro prevenci útoků pomocí reorgů:

```cpp
// Konsensuální parametry (konfigurovatelné pro každou síť)
// Hodnoty pro mainnet/testnet (2minutový čas bloku); regtest používá 4 a 8
consensus.nForgingAssignmentDelay = 30;    // Zpoždění aktivace přiřazení (~1 hodina)
consensus.nForgingRevocationDelay = 720;   // Zpoždění aktivace revokace (~1 den)
```

**Přechody stavů:**
- Přiřazení: `UNASSIGNED → ASSIGNING (zpoždění) → ASSIGNED`
- Revokace: `ASSIGNED → REVOKING (zpoždění) → REVOKED`

**Implementace:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Validace mempoolu

Transakce přiřazení a revokace jsou validovány při přijetí do mempoolu pro odmítnutí neplatných transakcí před šířením po síti.

### Kontroly na úrovni transakce (CheckTransaction)

Prováděno v `src/consensus/tx_check.cpp` bez přístupu ke stavu řetězce:

1. **Maximálně jeden POCX OP_RETURN:** Transakce nesmí obsahovat více markerů POCX/XCOP

**Implementace:** `src/consensus/tx_check.cpp`

### Kontroly přijetí do mempoolu (PreChecks)

Prováděno v `src/validation.cpp` s plným přístupem ke stavu řetězce a mempoolu:

#### Validace přiřazení

1. **Vlastnictví plotu:** Transakce musí být podepsána vlastníkem plotu (prostý SIGHASH_ALL)
2. **Stav plotu:** Plot musí být UNASSIGNED (0) nebo REVOKED (4)
3. **Konflikty v mempoolu:** Žádné jiné přiřazení pro tento plot v mempoolu (`assignment-conflict`), ledaže jej tato transakce nahrazuje prostřednictvím RBF

#### Validace revokace

1. **Vlastnictví plotu:** Transakce musí být podepsána vlastníkem plotu (prostý SIGHASH_ALL)
2. **Aktivní přiřazení:** Plot musí být pouze ve stavu ASSIGNED (2)
3. **Konflikty v mempoolu:** Žádná jiná revokace pro tento plot v mempoolu (`revocation-conflict`), ledaže ji tato transakce nahrazuje prostřednictvím RBF

Transakce přiřazení a revokace sestavené peněženkou signalizují RBF, takže u uvízlé transakce lze navýšit poplatek. Balíčky se kontrolují stejným způsobem: dvě transakce v jednom balíčku nesmí cílit na stejný plot (`package-assignment-conflict`).

**Implementace:** `src/validation.cpp:PreChecks()`

### Vyřazování z mempoolu

Po připojení bloku nebo dokončení reorgu vyřadí `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` z mempoolu transakce přiřazení a revokace, které stav plotu v následující výšce již nepřipouští (například druhé přiřazení pro plot, který byl právě v bloku přiřazen).

**Implementace:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Tok validace

```
Vysílání transakce
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Max jeden POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Ověřit vlastnictví plotu
  ✓ Zkontrolovat stav přiřazení
  ✓ Zkontrolovat konflikty v mempoolu
       ↓
   Platné → Přijmout do mempoolu
   Neplatné → Odmítnout (nešířit)
       ↓
Těžba bloku
       ↓
ConnectBlock() [validation.cpp]
  ✓ Znovu validovat všechny kontroly (obrana do hloubky)
  ✓ Aplikovat změny stavu
  ✓ Zaznamenat undo informace
```

### Obrana do hloubky

Všechny kontroly validace mempoolu jsou znovu provedeny během `ConnectBlock()` jako ochrana proti:
- Útokům obejití mempoolu
- Neplatným blokům od škodlivých těžařů
- Hraničním případům během scénářů reorgů

Validace bloku zůstává autoritativní pro konsenzus.

## Atomické aktualizace databáze

### Třívrstvá architektura

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (paměťová cache)      │  ← Změny přiřazení sledovány v paměti
│   - Coiny: cacheCoins                   │
│   - Přiřazení: pendingAssignments       │
│   - Sledování dirty: dirtyPlots         │
│   - Mazání: deletedAssignments          │
│   - Sledování paměti: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (databázová vrstva)      │  ← Jeden atomický zápis
│   - BatchWrite(): UTXO + přiřazení      │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (diskové úložiště)            │  ← ACID garance
│   - Atomická transakce                  │
└─────────────────────────────────────────┘
```

### Proces flush

Když je zavoláno `view.Flush()` během připojení bloku:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Shromáždit řádky přiřazení všech dirty plotů
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Jediné volání předá coiny, zápisy přiřazení i tombstony základnímu view
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite při selhání vyhodí výjimku, takže pokud jsme zde, zápis byl potvrzen
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementace:** `src/coins.cpp:Flush()`

### Dávkový zápis do databáze

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Označit přechodový stav
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Zapsat všechny změny coinů (velké flushe se dělí do několika dávek)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Přidat změny přiřazení do poslední dávky
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Označit konzistentní stav
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (při selhání vyhodí výjimku)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // množina klíčů řádků (plot, height, txid)
{
    // Zapsat řádky historie, přeskočit řádky, které budou vzápětí smazány
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Smazat řádky označené tombstonem; každý tombstone určuje svůj fyzický řádek
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementace:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Garance atomicity

- Zápisy a mazání přiřazení jdou do poslední dávky coinů a jsou potvrzeny atomicky spolu s markerem `DB_BEST_BLOCK`
- Coiny a přiřazení nejsou nikdy zapisovány v oddělených operacích
- Je-li flush přerušen, obnova po pádu Bitcoin Core pomocí `DB_HEAD_BLOCKS` přehraje dotčené bloky a znovu sestaví coiny i přiřazení z dat bloků (`ApplyAssignmentEffectsForReplay` v `src/pocx/assignments/replay.cpp`)

## Zpracování reorgů

### Datová struktura undo

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Přiřazení bylo přidáno (smazat při undo)
        MODIFIED = 1,   // Přiřazení bylo modifikováno (obnovit při undo)
        REVOKED = 2     // Přiřazení bylo revokováno (zrušit revokaci při undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Kompletní stav před změnou
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO undo data
    std::vector<ForgingUndo> vforgingundo;  // Undo data přiřazení
};
```

**Implementace:** `src/undo.h`

### Proces DisconnectBlock

Když je blok odpojen během reorgu:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standardní odpojení UTXO ...

    // Přečíst undo data z disku
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Vrátit změny přiřazení (zpracovat v opačném pořadí)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Přiřazení bylo přidáno - odstranit ho
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Přiřazení bylo revokováno - obnovit nerevokovaný stav
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Přiřazení bylo modifikováno - obnovit předchozí stav
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementace:** `src/validation.cpp:DisconnectBlock()`

### Správa cache během reorgu

```cpp
class CCoinsViewCache {
private:
    // Cache přiřazení
    mutable PendingAssignmentsMap pendingAssignments;      // plot → čekající řádky přiřazení
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Sledovat modifikované ploty
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstony: řádky (plot, height, txid) ke smazání při flush
    mutable size_t cachedAssignmentsUsage{0};              // Sledování paměti

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Zrušit tombstone pro stejný fyzický řádek (tx znovu vytěžena ve stejné výšce)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Odstranit řádek z pendingAssignments, pokud tam je
        // 2. Označit tombstonem každý již zapsaný řádek s tímto txid podle jeho fyzického klíče
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Zalogovat varování, pokud přiřazení nebylo nalezeno ani na jednom místě
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Nahradit existující čekající řádek pro toto txid na místě (zachovává jeden
        // řádek na plot a txid); přidat na konec jen tehdy, když žádný neexistuje
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementace:** `src/coins.cpp`

## RPC rozhraní

### Příkazy uzlu (nevyžadují peněženku)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Vrací potvrzený stav přiřazení pro adresu plotu, a to na aktuálním tipu nebo ve volitelné výšce `height`:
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

- Revokované přiřazení navíc uvádí `revocation_txid`, `revocation_height` a `revocation_effective_height`
- Plot bez přiřazení vrací `has_assignment: false`, `state: "UNASSIGNED"` a prázdnou `forging_address`
- Pokud je `height` vynecháno a mempool obsahuje nepotvrzené přiřazení nebo revokaci pro daný plot, je přidán objekt `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` pouze u přiřazení). Všechna ostatní pole nadále odpovídají potvrzenému stavu.

**Implementace:** `src/pocx/rpc/assignments.cpp`

### Příkazy peněženky (vyžadují peněženku)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Vytvoří transakci přiřazení:
- Automaticky vybírá největší UTXO z adresy plotu pro prokázání vlastnictví
- Sestaví transakci s výstupem OP_RETURN + vrácení zbytku (vrácení zbytku se vynechá, pokud by šlo o dust)
- Podepíše klíčem vlastníka plotu
- Vyšle do sítě

Vrací `txid`, `hex`, `plot_address` a `forging_address`. Volitelný parametr `fee_rate` se udává v BTCX/kvB.

**Implementace:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Vytvoří transakci revokace:
- Automaticky vybírá největší UTXO z adresy plotu pro prokázání vlastnictví
- Sestaví transakci s výstupem OP_RETURN + vrácení zbytku (vrácení zbytku se vynechá, pokud by šlo o dust)
- Podepíše klíčem vlastníka plotu
- Vyšle do sítě

Vrací `txid`, `hex` a `plot_address`.

**Implementace:** `src/pocx/rpc/assignments_wallet.cpp`

#### Odmítnuté transakce

Pokud lokální mempool transakci nepřijme (například `plot-not-available-for-assignment`, `cannot-revoke-inactive` nebo konflikt v mempoolu), oba příkazy selžou s `RPC_TRANSACTION_REJECTED` a peněženka transakci opustí (abandon), takže její vstupy jsou opět utratitelné a později není znovu odesílána. S `-walletbroadcast=0` je transakce pouze zaznamenána v peněžence a žádná kontrola se neprovádí.

### Vytváření transakcí v peněžence

Proces vytváření transakcí v peněžence:

```cpp
1. Parsovat a validovat adresy (musí být P2WPKH bech32)
2. Sestavit výstup OP_RETURN
3. Určit sazbu poplatku; používají se pouze potvrzené coiny
4. Začít největším UTXO z adresy plotu (prokazuje vlastnictví)
5. Přidávat další vstupy z plotu, poté ostatní vstupy peněženky, dokud není pokryt poplatek
6. Přidat výstup pro vrácení zbytku, nebo jej vynechat, pokud by zbytek byl dust
7. Podepsat jednou s SIGHASH_ALL
8. RPC transakci potvrdí (commit) a vyšle do sítě
```

**Klíčový poznatek:** Peněženka musí utratit z adresy plotu pro prokázání vlastnictví, takže automaticky vynucuje výběr coinů z této adresy.

**Implementace:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Struktura souborů

### Hlavní implementační soubory

```
src/
├── coins.h                        # Struktura ForgingAssignment, metody CCoinsViewCache [710 řádků]
├── coins.cpp                      # Správa cache, dávkové zápisy [603 řádků]
│
├── txdb.h                         # Metody CCoinsViewDB pro přiřazení [90 řádků]
├── txdb.cpp                       # Čtení/zápis do databáze [349 řádků]
│
├── undo.h                         # Struktura ForgingUndo pro reorgy
│
├── validation.cpp                 # Integrace ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Formát OP_RETURN, parsování, ověření
    │   ├── opcodes.cpp            # [259 řádků] Definice markerů, operace OP_RETURN, kontrola vlastnictví
    │   ├── assignment_state.h     # Helpery GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Funkce pro dotazování stavu přiřazení
    │   ├── replay.h               # Reorg/přehrání efektů přiřazení
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (cesta reorg)
    │   ├── transactions.h         # API pro vytváření transakcí v peněžence
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # RPC příkazy uzlu (bez peněženky)
    │   ├── assignments.cpp        # RPC get_assignment, list_assignments
    │   ├── assignments_wallet.h   # RPC příkazy peněženky
    │   └── assignments_wallet.cpp # RPC create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, základní cíl genesis, plán komprese
```

> **Poznámka:** Konstanty zpoždění přiřazení `nForgingAssignmentDelay` / `nForgingRevocationDelay` se nacházejí v `Consensus::Params` Bitcoin Core (`src/consensus/params.h`) a nastavují se pro každou síť v `src/kernel/chainparams.cpp` — nikoli v `pocx/consensus/params.h`.

## Charakteristiky výkonu

### Databázové operace

- **Získat aktuální přiřazení:** O(n) - skenovat všechna přiřazení pro adresu plotu k nalezení nejnovějšího
- **Získat historii přiřazení:** O(n) - iterovat všechna přiřazení pro plot
- **Vytvořit přiřazení:** O(1) - jeden insert
- **Revokovat přiřazení:** O(1) - jedna aktualizace
- **Reorg (na přiřazení):** O(1) - přímá aplikace undo dat

Kde n = počet přiřazení pro plot (typicky malý, < 10)

### Využití paměti

- **Na přiřazení:** ~160 bajtů (struktura ForgingAssignment)
- **Overhead cache:** Overhead hash mapy pro dirty sledování
- **Typický blok:** <10 přiřazení = <2 KB paměti

### Využití disku

- **Na přiřazení:** ~200 bajtů na disku (s overhead LevelDB)
- **10000 přiřazení:** ~2 MB diskového prostoru
- **Zanedbatelné ve srovnání s UTXO setem:** <0,001% typického chainstate

## Aktuální omezení a budoucí práce

### Prořezávání historie přiřazení

**Aktuálně:** Všechna přiřazení uložena neomezeně

**Dopad:** ~200 bajtů na přiřazení navždy

**Budoucnost:** Volitelné prořezávání plně revokovaných přiřazení starších než N bloků

**Poznámka:** Pravděpodobně nebude potřeba - i 1 milion přiřazení = 200 MB

## Stav testování

### Implementované testy

- Parsování a validace OP_RETURN
- Ověření vlastnictví
- Vytvoření přiřazení v ConnectBlock
- Revokace v ConnectBlock
- Zpracování reorgu v DisconnectBlock
- Operace čtení/zápisu databáze
- Přechody stavů (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
- RPC příkazy (get_assignment, create_assignment, revoke_assignment)
- Vytváření transakcí v peněžence

### Oblasti pokrytí testy

- Unit testy: `src/pocx/test/pocx_*_tests.cpp`
- Integrační testy: `test/pocx/functional/feature_pocx_*.py`

## Konsensuální pravidla

### Pravidla vytvoření přiřazení

1. **Vlastnictví:** Transakce musí být podepsána vlastníkem plotu (P2WPKH vstup z adresy plotu, prostý SIGHASH_ALL)
2. **Stav:** Plot musí být ve stavu UNASSIGNED nebo REVOKED
3. **Formát:** Platný OP_RETURN s markerem POCX + 2× 20bajtové adresy
4. **Unikátnost:** Jedno aktivní přiřazení na plot najednou a nejvýše jedno přiřazení na plot v jednom bloku

### Pravidla revokace

1. **Vlastnictví:** Transakce musí být podepsána vlastníkem plotu (P2WPKH vstup z adresy plotu, prostý SIGHASH_ALL)
2. **Stav:** Plot musí být ve stavu ASSIGNED (nikoliv ASSIGNING, REVOKING nebo REVOKED)
3. **Formát:** Platný OP_RETURN s markerem XCOP + 20bajtová adresa
4. **Unikátnost:** Nejvýše jedna revokace na plot v jednom bloku a žádná pro plot přiřazený ve stejném bloku

### Pravidla aktivace

- **Aktivace přiřazení:** `assignment_height + nForgingAssignmentDelay`
- **Aktivace revokace:** `revocation_height + nForgingRevocationDelay`
- **Zpoždění:** Konfigurovatelné pro každou síť (mainnet/testnet: 30 bloků ≈ 1 hodina pro přiřazení, 720 bloků ≈ 1 den pro revokace; regtest: 4 a 8)

### Validace bloku

- Neplatné přiřazení/revokace → blok odmítnut (selhání konsenzu)
- Výstupy OP_RETURN automaticky vyloučeny z UTXO setu (standardní chování Bitcoinu)
- Zpracování přiřazení probíhá před aktualizacemi UTXO v ConnectBlock

## Závěr

Systém forging přiřazení PoCX v implementované podobě poskytuje:

- **Jednoduchost:** Standardní Bitcoin transakce, žádná speciální UTXO
- **Nákladová efektivita:** Žádný požadavek na dust, pouze transakční poplatky
- **Bezpečnost vůči reorgům:** Komplexní undo data obnovují správný stav
- **Atomické aktualizace:** Konzistence databáze prostřednictvím dávek LevelDB
- **Kompletní historie:** Úplný audit trail všech přiřazení v čase
- **Čistá architektura:** Minimální modifikace Bitcoin Core, izolovaný PoCX kód
- **Připravenost na produkci:** Plně implementováno, testováno a funkční

### Kvalita implementace

- **Organizace kódu:** Výborná - jasné oddělení mezi Bitcoin Core a PoCX
- **Zpracování chyb:** Komplexní validace konsenzu
- **Dokumentace:** Komentáře v kódu a struktura dobře zdokumentovány
- **Testování:** Testována základní funkcionalita, ověřena integrace

### Validovaná klíčová designová rozhodnutí

1. Přístup pouze s OP_RETURN (vs založeno na UTXO)
2. Oddělené databázové úložiště (vs Coin extraData)
3. Kompletní sledování historie (vs pouze aktuální)
4. Vlastnictví podpisem (vs utrácením UTXO)
5. Aktivační zpoždění (zabraňuje útokům pomocí reorgů)

Systém úspěšně dosahuje všech architektonických cílů s čistou, udržovatelnou implementací.

---

[← Předchozí: Konsenzus a těžba](3-consensus-and-mining.md) | [Obsah](index.md) | [Další: Časová synchronizace →](5-timing-security.md)
