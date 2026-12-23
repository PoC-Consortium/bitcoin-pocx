[← Vorige: Consensus en mining](3-consensus-and-mining.md) | [📘 Inhoudsopgave](index.md) | [Volgende: Tijdsynchronisatie →](5-timing-security.md)

---

# Hoofdstuk 4: PoCX Forging-toewijzingssysteem

## Samenvatting

Dit document beschrijft het **geïmplementeerde** PoCX forging-toewijzingssysteem met een alleen-OP_RETURN-architectuur. Het systeem stelt ploteigenaren in staat om forgingrechten te delegeren aan afzonderlijke adressen via on-chain transacties, met volledige reorg-veiligheid en atomische database-operaties.

**Status:** ✅ Volledig geïmplementeerd en operationeel

## Kernontwerpfilosofie

**Kernprincipe:** Toewijzingen zijn machtigingen, geen activa

- Geen speciale UTXO's om bij te houden of te besteden
- Toewijzingsstatus apart opgeslagen van UTXO-set
- Eigenaarschap bewezen door transactiehandtekening, niet UTXO-besteding
- Volledige geschiedenisbijhouding voor complete audittrail
- Atomische database-updates via LevelDB-batchschrijfacties

## Transactiestructuur

### Toewijzingstransactieformaat

```
Invoer:
  Minstens één invoer moet een P2WPKH-uitvoer van het plotadres besteden,
  ondertekend met gewone SIGHASH_ALL (bewijst eigenaarschap + betaalt kosten).
  De wallet plaatst deze invoer als eerste; verdere invoer mag de kosten dekken.

Uitvoer:
  [0]: OP_RETURN (POCX-markering + plotadres + forge-adres)
       Formaat: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Grootte: 46 bytes totaal (1 byte OP_RETURN + 1 byte lengte + 44 bytes data)
       Waarde: 0 BTC (onbestedbaar, niet toegevoegd aan UTXO-set)

  [1]: Wisselgeld terug naar gebruiker (optioneel, standaard P2WPKH)
```

**Implementatie:** `src/pocx/assignments/opcodes.cpp`

### Intrekkingstransactieformaat

```
Invoer:
  Minstens één invoer moet een P2WPKH-uitvoer van het plotadres besteden,
  ondertekend met gewone SIGHASH_ALL (bewijst eigenaarschap + betaalt kosten).
  De wallet plaatst deze invoer als eerste; verdere invoer mag de kosten dekken.

Uitvoer:
  [0]: OP_RETURN (XCOP-markering + plotadres)
       Formaat: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Grootte: 26 bytes totaal (1 byte OP_RETURN + 1 byte lengte + 24 bytes data)
       Waarde: 0 BTC (onbestedbaar, niet toegevoegd aan UTXO-set)

  [1]: Wisselgeld terug naar gebruiker (optioneel, standaard P2WPKH)
```

**Implementatie:** `src/pocx/assignments/opcodes.cpp`

### Markeringen

- **Toewijzingsmarkering:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Intrekkingsmarkering:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementatie:** `src/pocx/assignments/opcodes.cpp`

### Belangrijke transactiekenmerken

- Standaard Bitcoin-transacties (geen protocolwijzigingen)
- OP_RETURN-uitvoer zijn aantoonbaar onbestedbaar (nooit toegevoegd aan UTXO-set)
- Ploteigenaarschap bewezen door een SIGHASH_ALL-handtekening op een willekeurige invoer die van het plotadres besteedt
- Lage kosten (~200 bytes, doorgaans <0.0001 BTC transactiekosten)
- Wallet selecteert automatisch grootste UTXO van plotadres om eigenaarschap te bewijzen

## Database-architectuur

### Opslagstructuur

Alle toewijzingsgegevens worden opgeslagen in dezelfde LevelDB-database als de UTXO-set (`chainstate/`), maar met afzonderlijke sleutelvoorvoegsels:

```
chainstate/ LevelDB:
├─ UTXO-set (Bitcoin Core standaard)
│  └─ 'C'-voorvoegsel: COutPoint → Coin
│
└─ Toewijzingsstatus (PoCX-toevoegingen)
   └─ 'A'-voorvoegsel: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Volledige geschiedenis: alle toewijzingen per plot door de tijd
```

**Implementatie:** `src/txdb.cpp`

### ForgingAssignment-structuur

```cpp
struct ForgingAssignment {
    // Identiteit
    std::array<uint8_t, 20> plotAddress;      // Ploteigenaar (20-byte P2WPKH-hash)
    std::array<uint8_t, 20> forgingAddress;   // Forgingrechtenhouder (20-byte P2WPKH-hash)

    // Toewijzingslevenscyclus
    uint256 assignment_txid;                   // Transactie die toewijzing creëerde
    int assignment_height;                     // Blokhoogte gecreëerd
    int assignment_effective_height;           // Wanneer het actief wordt (hoogte + vertraging)

    // Intrekkingslevenscyclus
    bool revoked;                              // Is dit ingetrokken?
    uint256 revocation_txid;                   // Transactie die het introk
    int revocation_height;                     // Blokhoogte ingetrokken
    int revocation_effective_height;           // Wanneer intrekking effectief (hoogte + vertraging)

    // Statusquerymethoden
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementatie:** `src/coins.h`

### Toewijzingsstatussen

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Geen toewijzing bestaat
    ASSIGNING = 1,   // Toewijzing gecreëerd, wachtend op activeringsvertraging
    ASSIGNED = 2,    // Toewijzing actief, forgen toegestaan
    REVOKING = 3,    // Ingetrokken, maar nog actief tijdens vertragingsperiode
    REVOKED = 4      // Volledig ingetrokken, niet langer actief
};
```

**Implementatie:** `src/coins.h`

### Databasesleutels

```cpp
// Geschiedenissleutel: slaat volledige toewijzingsrecord op
// Sleutelformaat: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plotadres (20 bytes)
    int assignment_height;                // Hoogte voor sorteeroptimalisatie
    uint256 assignment_txid;              // Transactie-ID
};
```

**Implementatie:** `src/txdb.cpp`

### Geschiedenisbijhouding

- Elke toewijzing permanent opgeslagen (nooit verwijderd tenzij reorg)
- Meerdere toewijzingen per plot bijgehouden door de tijd
- Maakt volledige audittrail en historische statusqueries mogelijk
- Ingetrokken toewijzingen blijven in database met `revoked=true`

## Blokverwerking

### ConnectBlock-integratie

Toewijzings- en intrekkings-OP_RETURN's worden verwerkt tijdens blokverbinding in `validation.cpp`:

```cpp
// Locatie: Na scriptvalidatie, vóór UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parse OP_RETURN-gegevens
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verifieer eigenaarschap (tx moet ondertekend zijn door ploteigenaar)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Controleer plotstatus (moet UNASSIGNED of REVOKED zijn)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Maximaal één toewijzing per plot per blok
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Creëer nieuwe toewijzing
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Sla undo-gegevens op
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parse OP_RETURN-gegevens
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verifieer eigenaarschap
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Haal huidige toewijzing op - moet in ASSIGNED-status zijn om in te trekken
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Maximaal één intrekking per plot per blok, en geen voor een
            // plot dat in hetzelfde blok is toegewezen
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Sla oude status op voor undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Markeer als ingetrokken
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

// UpdateCoins gaat normaal door (slaat automatisch OP_RETURN-uitvoer over)
```

**Implementatie:** `src/validation.cpp:ConnectBlock()`

### Eigenaarschapsverificatie

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Controleer dat minstens één invoer ondertekend is door ploteigenaar met gewone SIGHASH_ALL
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
            // P2WPKH-witness is <signature> <pubkey>; de laatste byte van de
            // handtekening is het hashtype. Scriptvalidatie controleert de handtekening zelf.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Alleen gewone `SIGHASH_ALL` autoriseert de markering: `NONE` en `SINGLE` leggen de OP_RETURN-uitvoer niet vast, en `ALL|ANYONECANPAY` is uitgesloten als bewust strengere regel.

**Implementatie:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Activeringsvertragingen

Toewijzingen en intrekkingen hebben configureerbare activeringsvertragingen om reorg-aanvallen te voorkomen:

```cpp
// Consensusparameters (configureerbaar per netwerk)
// Mainnet/testnet-waarden (2-minuten bloktijd); regtest gebruikt 4 en 8
consensus.nForgingAssignmentDelay = 30;    // Toewijzingsactiveringsvertraging (~1 uur)
consensus.nForgingRevocationDelay = 720;   // Intrekkingsactiveringsvertraging (~1 dag)
```

**Statusovergangen:**
- Toewijzing: `UNASSIGNED → ASSIGNING (vertraging) → ASSIGNED`
- Intrekking: `ASSIGNED → REVOKING (vertraging) → REVOKED`

**Implementatie:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempool-validatie

Toewijzings- en intrekkingstransacties worden gevalideerd bij mempool-acceptatie om ongeldige transacties af te wijzen vóór netwerkpropagatie.

### Transactieniveau-controles (CheckTransaction)

Uitgevoerd in `src/consensus/tx_check.cpp` zonder ketenstatus-toegang:

1. **Maximaal één POCX OP_RETURN:** Transactie mag niet meerdere POCX/XCOP-markeringen bevatten

**Implementatie:** `src/consensus/tx_check.cpp`

### Mempool-acceptatiecontroles (PreChecks)

Uitgevoerd in `src/validation.cpp` met volledige ketenstatus- en mempool-toegang:

#### Toewijzingsvalidatie

1. **Ploteigenaarschap:** Transactie moet ondertekend zijn door ploteigenaar (gewone SIGHASH_ALL)
2. **Plotstatus:** Plot moet UNASSIGNED (0) of REVOKED (4) zijn
3. **Mempool-conflicten:** Geen andere toewijzing voor dit plot in mempool (`assignment-conflict`), tenzij deze transactie die via RBF vervangt

#### Intrekkingsvalidatie

1. **Ploteigenaarschap:** Transactie moet ondertekend zijn door ploteigenaar (gewone SIGHASH_ALL)
2. **Actieve toewijzing:** Plot moet alleen in ASSIGNED (2) status zijn
3. **Mempool-conflicten:** Geen andere intrekking voor dit plot in mempool (`revocation-conflict`), tenzij deze transactie die via RBF vervangt

Door de wallet gebouwde toewijzings- en intrekkingstransacties signaleren RBF, zodat de kosten van een vastgelopen transactie achteraf kunnen worden verhoogd. Packages worden op dezelfde manier gecontroleerd: twee transacties in een package mogen niet op hetzelfde plot gericht zijn (`package-assignment-conflict`).

**Implementatie:** `src/validation.cpp:PreChecks()`

### Mempool-verwijdering

Nadat een blok is verbonden of een reorg is voltooid, verwijdert `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` toewijzings- en intrekkingstransacties uit de mempool waarvan de plotstatus ze op de volgende hoogte niet langer toestaat (bijvoorbeeld een tweede toewijzing voor een plot dat zojuist in het blok is toegewezen).

**Implementatie:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Validatieflow

```
Transactie-uitzending
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Max. één POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Verifieer ploteigenaarschap
  ✓ Controleer toewijzingsstatus
  ✓ Controleer mempool-conflicten
       ↓
   Geldig → Accepteer in mempool
   Ongeldig → Weiger (niet propageren)
       ↓
Blokmining
       ↓
ConnectBlock() [validation.cpp]
  ✓ Hervalideer alle controles (defense in depth)
  ✓ Pas statuswijzigingen toe
  ✓ Registreer undo-info
```

### Defense in depth

Alle mempool-validatiecontroles worden opnieuw uitgevoerd tijdens `ConnectBlock()` om te beschermen tegen:
- Mempool-bypass-aanvallen
- Ongeldige blokken van kwaadaardige miners
- Randgevallen tijdens reorg-scenario's

Blokvalidatie blijft gezaghebbend voor consensus.

## Atomische database-updates

### Drie-lagen architectuur

```
┌──────────────────────────────────────────┐
│   CCoinsViewCache (Geheugencache)        │  ← Toewijzingswijzigingen bijgehouden in geheugen
│   - Coins: cacheCoins                    │
│   - Toewijzingen: pendingAssignments     │
│   - Dirty-tracking: dirtyPlots           │
│   - Verwijderingen: deletedAssignments   │
│   - Geheugentracking: cachedAssignmentsUsage │
└──────────────────────────────────────────┘
                    ↓ Flush()
┌──────────────────────────────────────────┐
│   CCoinsViewDB (Databaselaag)            │  ← Enkele atomische schrijfactie
│   - BatchWrite(): UTXO's + toewijzingen  │
└──────────────────────────────────────────┘
                    ↓ WriteBatch()
┌──────────────────────────────────────────┐
│   LevelDB (Schijfopslag)                 │  ← ACID-garanties
│   - Atomische transactie                 │
└──────────────────────────────────────────┘
```

### Flush-proces

Wanneer `view.Flush()` wordt aangeroepen tijdens blokverbinding:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Verzamel de toewijzingsrijen van alle dirty plots
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Een enkele aanroep geeft coins, toewijzingsschrijfacties en tombstones door aan de basisview
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite gooit een exceptie bij een fout; als we hier aankomen, is de schrijfactie dus gecommit
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementatie:** `src/coins.cpp:Flush()`

### Database-batchschrijfactie

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Markeer overgangsstatus
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Schrijf alle coin-wijzigingen (grote flushes worden over meerdere batches verdeeld)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Voeg toewijzingswijzigingen toe aan de laatste batch
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Markeer consistente status
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (gooit een exceptie bij een fout)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // set van rijsleutels (plot, height, txid)
{
    // Schrijf geschiedenisrijen; sla rijen over die zo meteen worden gewist
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Wis rijen met een tombstone; elke tombstone benoemt zijn fysieke rij
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementatie:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Atomiciteitsgaranties

- Schrijf- en wisacties voor toewijzingen gaan in de laatste coins-batch en worden atomisch gecommit samen met de `DB_BEST_BLOCK`-markering
- Coins en toewijzingen worden nooit in afzonderlijke operaties geschreven
- Als een flush wordt onderbroken, speelt het `DB_HEAD_BLOCKS`-crashherstel van Bitcoin Core de betrokken blokken opnieuw af en bouwt daarbij zowel coins als toewijzingen opnieuw op uit blokgegevens (`ApplyAssignmentEffectsForReplay` in `src/pocx/assignments/replay.cpp`)

## Reorg-afhandeling

### Undo-datastructuur

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Toewijzing was toegevoegd (verwijder bij undo)
        MODIFIED = 1,   // Toewijzing was gewijzigd (herstel bij undo)
        REVOKED = 2     // Toewijzing was ingetrokken (ongedaan maken bij undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Volledige status voor wijziging
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO undo-gegevens
    std::vector<ForgingUndo> vforgingundo;  // Toewijzing undo-gegevens
};
```

**Implementatie:** `src/undo.h`

### DisconnectBlock-proces

Wanneer een blok wordt losgekoppeld tijdens een reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standaard UTXO-ontkoppeling ...

    // Lees undo-gegevens van schijf
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Maak toewijzingswijzigingen ongedaan (verwerk in omgekeerde volgorde)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Toewijzing was toegevoegd - verwijder het
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Toewijzing was ingetrokken - herstel niet-ingetrokken status
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Toewijzing was gewijzigd - herstel vorige status
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementatie:** `src/validation.cpp:DisconnectBlock()`

### Cachebeheer tijdens reorg

```cpp
class CCoinsViewCache {
private:
    // Toewijzingscaches
    mutable PendingAssignmentsMap pendingAssignments;      // plot → wachtende toewijzingsrijen
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Houd gewijzigde plots bij
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstones: rijen (plot, height, txid) die bij flush worden gewist
    mutable size_t cachedAssignmentsUsage{0};              // Geheugentracking

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Annuleer een tombstone voor dezelfde fysieke rij (tx opnieuw gemined op dezelfde hoogte)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Verwijder de rij uit pendingAssignments indien aanwezig
        // 2. Markeer elke geflushte rij met deze txid met een tombstone op haar fysieke sleutel
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Log een waarschuwing als de toewijzing op geen van beide plekken is gevonden
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Vervang een bestaande wachtende rij voor deze txid ter plekke (houdt een
        // rij per plot en txid); voeg alleen toe als er geen is
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementatie:** `src/coins.cpp`

## RPC-interface

### Node-opdrachten (geen wallet vereist)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Retourneert de bevestigde toewijzingsstatus voor een plotadres, op de huidige tip of op de optionele `height`:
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

- Een ingetrokken toewijzing rapporteert daarnaast `revocation_txid`, `revocation_height` en `revocation_effective_height`
- Een plot zonder toewijzing retourneert `has_assignment: false`, `state: "UNASSIGNED"` en een leeg `forging_address`
- Wanneer `height` is weggelaten en de mempool een onbevestigde toewijzing of intrekking voor het plot bevat, wordt een `pending`-object toegevoegd: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` alleen bij toewijzingen). Alle andere velden blijven de bevestigde weergave.

**Implementatie:** `src/pocx/rpc/assignments.cpp`

### Wallet-opdrachten (wallet vereist)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Creëert een toewijzingstransactie:
- Selecteert automatisch grootste UTXO van plotadres om eigenaarschap te bewijzen
- Bouwt transactie met OP_RETURN + wisselgeld-uitvoer (wisselgeld wordt weggelaten als het dust zou zijn)
- Ondertekent met sleutel van ploteigenaar
- Zendt uit naar netwerk

Retourneert `txid`, `hex`, `plot_address` en `forging_address`. De optionele `fee_rate` is in BTCX/kvB.

**Implementatie:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Creëert een intrekkingstransactie:
- Selecteert automatisch grootste UTXO van plotadres om eigenaarschap te bewijzen
- Bouwt transactie met OP_RETURN + wisselgeld-uitvoer (wisselgeld wordt weggelaten als het dust zou zijn)
- Ondertekent met sleutel van ploteigenaar
- Zendt uit naar netwerk

Retourneert `txid`, `hex` en `plot_address`.

**Implementatie:** `src/pocx/rpc/assignments_wallet.cpp`

#### Afgewezen transacties

Als de lokale mempool de transactie niet accepteert (bijvoorbeeld `plot-not-available-for-assignment`, `cannot-revoke-inactive` of een mempool-conflict), mislukken beide opdrachten met `RPC_TRANSACTION_REJECTED` en laat de wallet de transactie vallen (abandon), zodat de invoer ervan weer besteedbaar is en de transactie later niet opnieuw wordt ingediend. Met `-walletbroadcast=0` wordt de transactie alleen in de wallet vastgelegd en vindt er geen controle plaats.

### Wallet-transactiecreatie

Het wallet-transactiecreatieproces:

```cpp
1. Parse en valideer adressen (moet P2WPKH bech32 zijn)
2. Bouw de OP_RETURN-uitvoer
3. Bepaal het kostentarief; alleen bevestigde coins worden gebruikt
4. Begin met de grootste UTXO van het plotadres (bewijst eigenaarschap)
5. Voeg verdere plot-invoer toe, daarna andere wallet-invoer, tot de kosten gedekt zijn
6. Voeg een wisselgeld-uitvoer toe, of laat het wisselgeld weg als het dust zou zijn
7. Onderteken eenmaal met SIGHASH_ALL
8. De RPC commit de transactie en zendt deze uit
```

**Belangrijk inzicht:** De wallet moet uitgeven van het plotadres om eigenaarschap te bewijzen, dus het forceert automatisch muntselectie van dat adres.

**Implementatie:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Bestandsstructuur

### Kernimplementatiebestanden

```
src/
├── coins.h                        # ForgingAssignment-struct, CCoinsViewCache-methoden
├── coins.cpp                      # Cachebeheer, batchschrijfacties
│
├── txdb.h                         # CCoinsViewDB toewijzingsmethoden
├── txdb.cpp                       # Database lezen/schrijven
│
├── undo.h                         # ForgingUndo-structuur voor reorgs
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock-integratie
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN-formaat, parsing, verificatie
    │   ├── opcodes.h              # Markeringsdefinities, OP_RETURN-ops, eigenaarschapscontrole
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState-helpers
    │   ├── assignment_state.cpp   # Toewijzingsstatus-queryfuncties
    │   ├── replay.h               # Reorg/replay van toewijzingseffecten
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorg-pad)
    │   ├── transactions.h         # Wallet-transactiecreatie-API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Node RPC-opdrachten (geen wallet)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # Wallet RPC-opdrachten
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC's
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis base target, compressieschema
```

> **Opmerking:** De toewijzingsvertragingsconstanten `nForgingAssignmentDelay` / `nForgingRevocationDelay` bevinden zich in de `Consensus::Params` van Bitcoin Core (`src/consensus/params.h`) en worden per netwerk ingesteld in `src/kernel/chainparams.cpp` — niet in `pocx/consensus/params.h`.

## Prestatiekenmerken

### Database-operaties

- **Huidige toewijzing ophalen:** O(n) - scan alle toewijzingen voor plotadres om meest recente te vinden
- **Toewijzingsgeschiedenis ophalen:** O(n) - itereer alle toewijzingen voor plot
- **Toewijzing creëren:** O(1) - enkele invoeg
- **Toewijzing intrekken:** O(1) - enkele update
- **Reorg (per toewijzing):** O(1) - directe undo-gegevenstoepassing

Waarbij n = aantal toewijzingen voor een plot (doorgaans klein, < 10)

### Geheugengebruik

- **Per toewijzing:** ~160 bytes (ForgingAssignment-struct)
- **Cache-overhead:** Hashmap-overhead voor dirty-tracking
- **Typisch blok:** <10 toewijzingen = <2 KB geheugen

### Schijfgebruik

- **Per toewijzing:** ~200 bytes op schijf (met LevelDB-overhead)
- **10000 toewijzingen:** ~2 MB schijfruimte
- **Verwaarloosbaar vergeleken met UTXO-set:** <0.001% van typische chainstate

## Huidige beperkingen en toekomstig werk

### Toewijzingsgeschiedenis-pruning

**Huidig:** Alle toewijzingen onbeperkt opgeslagen

**Impact:** ~200 bytes per toewijzing voor altijd

**Toekomstig:** Optioneel prunen van volledig ingetrokken toewijzingen ouder dan N blokken

**Opmerking:** Waarschijnlijk niet nodig - zelfs 1 miljoen toewijzingen = 200 MB

## Teststatus

### Geimplementeerde tests

✅ OP_RETURN-parsing en validatie
✅ Eigenaarschapsverificatie
✅ ConnectBlock-toewijzingscreatie
✅ ConnectBlock-intrekking
✅ DisconnectBlock-reorg-afhandeling
✅ Database lees/schrijfoperaties
✅ Statusovergangen (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC-opdrachten (get_assignment, create_assignment, revoke_assignment)
✅ Wallet-transactiecreatie

### Testdekkingsgebieden

- Unit-tests: `src/pocx/test/pocx_*_tests.cpp`
- Integratietests: `test/pocx/functional/feature_pocx_*.py`

## Consensusregels

### Toewijzingscreatieregels

1. **Eigenaarschap:** Transactie moet ondertekend zijn door ploteigenaar (P2WPKH-invoer vanaf het plotadres, gewone SIGHASH_ALL)
2. **Status:** Plot moet in UNASSIGNED of REVOKED status zijn
3. **Formaat:** Geldige OP_RETURN met POCX-markering + 2x 20-byte adressen
4. **Uniciteit:** Eén actieve toewijzing per plot tegelijk, en maximaal één toewijzing per plot per blok

### Intrekkingsregels

1. **Eigenaarschap:** Transactie moet ondertekend zijn door ploteigenaar (P2WPKH-invoer vanaf het plotadres, gewone SIGHASH_ALL)
2. **Status:** Plot moet in ASSIGNED-status zijn (niet ASSIGNING, REVOKING of REVOKED)
3. **Formaat:** Geldige OP_RETURN met XCOP-markering + 20-byte adres
4. **Uniciteit:** Maximaal één intrekking per plot per blok, en geen voor een plot dat in hetzelfde blok is toegewezen

### Activeringsregels

- **Toewijzingsactivering:** `assignment_height + nForgingAssignmentDelay`
- **Intrekkingsactivering:** `revocation_height + nForgingRevocationDelay`
- **Vertragingen:** Configureerbaar per netwerk (mainnet/testnet: 30 blokken ≈ 1 uur voor toewijzingen, 720 blokken ≈ 1 dag voor intrekkingen; regtest: 4 en 8)

### Blokvalidatie

- Ongeldige toewijzing/intrekking → blok afgewezen (consensusfout)
- OP_RETURN-uitvoer automatisch uitgesloten van UTXO-set (standaard Bitcoin-gedrag)
- Toewijzingsverwerking vindt plaats vóór UTXO-updates in ConnectBlock

## Conclusie

Het PoCX forging-toewijzingssysteem zoals geïmplementeerd biedt:

✅ **Eenvoud:** Standaard Bitcoin-transacties, geen speciale UTXO's
✅ **Kosteneffectief:** Geen dust-vereiste, alleen transactiekosten
✅ **Reorg-veiligheid:** Uitgebreide undo-gegevens herstellen correcte status
✅ **Atomische updates:** Databaseconsistentie via LevelDB-batches
✅ **Volledige geschiedenis:** Complete audittrail van alle toewijzingen door de tijd
✅ **Schone architectuur:** Minimale Bitcoin Core-wijzigingen, geïsoleerde PoCX-code
✅ **Productiegereed:** Volledig geïmplementeerd, getest en operationeel

### Implementatiekwaliteit

- **Code-organisatie:** Uitstekend - duidelijke scheiding tussen Bitcoin Core en PoCX
- **Foutafhandeling:** Uitgebreide consensusvalidatie
- **Documentatie:** Code-opmerkingen en structuur goed gedocumenteerd
- **Testen:** Kernfunctionaliteit getest, integratie geverifieerd

### Gevalideerde ontwerpbeslissingen

1. ✅ Alleen-OP_RETURN-aanpak (vs. UTXO-gebaseerd)
2. ✅ Afzonderlijke database-opslag (vs. Coin extraData)
3. ✅ Volledige geschiedenisbijhouding (vs. alleen-huidige)
4. ✅ Eigenaarschap door handtekening (vs. UTXO-besteding)
5. ✅ Activeringsvertragingen (voorkomt reorg-aanvallen)

Het systeem bereikt succesvol alle architectuurdoelen met een schone, onderhoudbare implementatie.

---

[← Vorige: Consensus en mining](3-consensus-and-mining.md) | [📘 Inhoudsopgave](index.md) | [Volgende: Tijdsynchronisatie →](5-timing-security.md)
