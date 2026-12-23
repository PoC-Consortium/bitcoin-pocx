[← Föregående: Konsensus och mining](3-consensus-and-mining.md) | [📘 Innehållsförteckning](index.md) | [Nästa: Tidssynkronisering →](5-timing-security.md)

---

# Kapitel 4: PoCX Forging Assignment-systemet

## Sammanfattning

Detta dokument beskriver det **implementerade** PoCX forging assignment-systemet med en OP_RETURN-baserad arkitektur. Systemet möjliggör för plotägare att delegera forgingrättigheter till separata adresser genom on-chain-transaktioner, med fullständig reorg-säkerhet och atomära databasoperationer.

**Status:** ✅ Fullt implementerat och operativt

## Kärndesignfilosofi

**Nyckelprincip:** Tilldelningar är rättigheter, inte tillgångar

- Inga speciella UTXO:er att spåra eller spendera
- Tilldelningsstatus lagras separat från UTXO-setet
- Ägarskap bevisas genom transaktionssignatur, inte UTXO-spenderande
- Fullständig historikspårning för komplett revisionslogg
- Atomära databasuppdateringar genom LevelDB-batchskrivningar

## Transaktionsstruktur

### Format för tilldelningstransaktion

```
Inputs:
  Minst en input måste spendera en P2WPKH-utdata från plotadressen,
  signerad med ren SIGHASH_ALL (bevisar ägarskap + betalar avgifter).
  Plånboken placerar denna input först; ytterligare inputs kan täcka avgifter.

Outputs:
  [0]: OP_RETURN (POCX-markör + plotadress + forgningsadress)
       Format: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Storlek: 46 bytes totalt (1 byte OP_RETURN + 1 byte längd + 44 bytes data)
       Värde: 0 BTC (ospenderbar, läggs inte till UTXO-set)

  [1]: Växel tillbaka till användare (valfritt, standard P2WPKH)
```

**Implementation:** `src/pocx/assignments/opcodes.cpp`

### Format för återkallelsetransaktion

```
Inputs:
  Minst en input måste spendera en P2WPKH-utdata från plotadressen,
  signerad med ren SIGHASH_ALL (bevisar ägarskap + betalar avgifter).
  Plånboken placerar denna input först; ytterligare inputs kan täcka avgifter.

Outputs:
  [0]: OP_RETURN (XCOP-markör + plotadress)
       Format: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Storlek: 26 bytes totalt (1 byte OP_RETURN + 1 byte längd + 24 bytes data)
       Värde: 0 BTC (ospenderbar, läggs inte till UTXO-set)

  [1]: Växel tillbaka till användare (valfritt, standard P2WPKH)
```

**Implementation:** `src/pocx/assignments/opcodes.cpp`

### Markörer

- **Tilldelningsmarkör:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Återkallelsemarkör:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementation:** `src/pocx/assignments/opcodes.cpp`

### Viktiga transaktionsegenskaper

- Standard Bitcoin-transaktioner (inga protokolländringar)
- OP_RETURN-utdata är bevisligen ospenderbara (läggs aldrig till UTXO-set)
- Plotägarskap bevisas genom en SIGHASH_ALL-signatur på vilken input som helst som spenderar från plotadressen
- Låg kostnad (~200 bytes, typiskt <0.0001 BTC avgift)
- Plånbok väljer automatiskt största UTXO från plotadress för att bevisa ägarskap

## Databasarkitektur

### Lagringsstruktur

All tilldelningsdata lagras i samma LevelDB-databas som UTXO-setet (`chainstate/`), men med separata nyckelprefix:

```
chainstate/ LevelDB:
├─ UTXO-set (Bitcoin Core standard)
│  └─ 'C' prefix: COutPoint → Coin
│
└─ Tilldelningsstatus (PoCX-tillägg)
   └─ 'A' prefix: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Fullständig historik: alla tilldelningar per plot över tid
```

**Implementation:** `src/txdb.cpp`

### ForgingAssignment-struktur

```cpp
struct ForgingAssignment {
    // Identitet
    std::array<uint8_t, 20> plotAddress;      // Plotägare (20-byte P2WPKH-hash)
    std::array<uint8_t, 20> forgingAddress;   // Forgningrättighetsinnehavare (20-byte P2WPKH-hash)

    // Tilldelningslivscykel
    uint256 assignment_txid;                   // Transaktion som skapade tilldelningen
    int assignment_height;                     // Blockhöjd skapad
    int assignment_effective_height;           // När den blir aktiv (höjd + fördröjning)

    // Återkallelselivscykel
    bool revoked;                              // Har denna återkallats?
    uint256 revocation_txid;                   // Transaktion som återkallade den
    int revocation_height;                     // Blockhöjd återkallad
    int revocation_effective_height;           // När återkallelse är effektiv (höjd + fördröjning)

    // Tillståndsförfråganmetoder
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementation:** `src/coins.h`

### Tilldelningsstatus

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Ingen tilldelning existerar
    ASSIGNING = 1,   // Tilldelning skapad, väntar på aktiveringsfördröjning
    ASSIGNED = 2,    // Tilldelning aktiv, forgning tillåten
    REVOKING = 3,    // Återkallad, men fortfarande aktiv under fördröjningsperiod
    REVOKED = 4      // Helt återkallad, inte längre aktiv
};
```

**Implementation:** `src/coins.h`

### Databasnycklar

```cpp
// Historiknyckel: lagrar fullständig tilldelningspost
// Nyckelformat: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plotadress (20 bytes)
    int assignment_height;                // Höjd för sorteringsoptimering
    uint256 assignment_txid;              // Transaktions-ID
};
```

**Implementation:** `src/txdb.cpp`

### Historikspårning

- Varje tilldelning lagras permanent (raderas aldrig om inte reorg)
- Flera tilldelningar per plot spåras över tid
- Möjliggör fullständig revisionslogg och historiska tillståndsförfrågningar
- Återkallade tilldelningar finns kvar i databasen med `revoked=true`

## Blockbearbetning

### ConnectBlock-integration

Tilldelnings- och återkallelse-OP_RETURN:s bearbetas under blockanslutning i `validation.cpp`:

```cpp
// Plats: Efter skriptvalidering, före UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Tolka OP_RETURN-data
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verifiera ägarskap (tx måste vara signerad av plotägare)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Kontrollera plotstatus (måste vara UNASSIGNED eller REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Högst en tilldelning per plot och block
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Skapa ny tilldelning
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Lagra undo-data
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Tolka OP_RETURN-data
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verifiera ägarskap
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Hämta aktuell tilldelning - måste vara i ASSIGNED-tillstånd för att återkalla
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Högst en återkallelse per plot och block, och ingen för en
            // plot som tilldelats i samma block
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Lagra gammalt tillstånd för undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Markera som återkallad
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

// UpdateCoins fortsätter normalt (hoppar automatiskt över OP_RETURN-utdata)
```

**Implementation:** `src/validation.cpp:ConnectBlock()`

### Ägarskapsverifiering

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Kontrollera att minst en input är signerad av plotägare med ren SIGHASH_ALL
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Kontrollera om P2WPKH-witnessprogrammet matchar plotadressen
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // P2WPKH-witness är <signature> <pubkey>; signaturens sista
            // byte är hashtypen. Skriptvalideringen kontrollerar själva signaturen.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Endast ren `SIGHASH_ALL` auktoriserar markören: `NONE` och `SINGLE` binder inte till OP_RETURN-utdatan, och `ALL|ANYONECANPAY` utesluts som en medvetet striktare regel.

**Implementation:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Aktiveringsfördröjningar

Tilldelningar och återkallelser har konfigurerbara aktiveringsfördröjningar för att förhindra reorg-attacker:

```cpp
// Konsensusparametrar (konfigurerbara per nätverk)
// Värden för mainnet/testnet (2-minuters blocktid); regtest använder 4 och 8
consensus.nForgingAssignmentDelay = 30;    // Tilldelningsaktiveringsfördröjning (~1 timme)
consensus.nForgingRevocationDelay = 720;   // Återkallelseaktiveringsfördröjning (~1 dygn)
```

**Tillståndsövergångar:**
- Tilldelning: `UNASSIGNED → ASSIGNING (fördröjning) → ASSIGNED`
- Återkallelse: `ASSIGNED → REVOKING (fördröjning) → REVOKED`

**Implementation:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempoolvalidering

Tilldelnings- och återkallelsetransaktioner valideras vid mempoolacceptans för att avvisa ogiltiga transaktioner före nätverkspropagering.

### Kontroller på transaktionsnivå (CheckTransaction)

Utförs i `src/consensus/tx_check.cpp` utan kedjestatsåtkomst:

1. **Maximum en POCX OP_RETURN:** Transaktion kan inte innehålla flera POCX/XCOP-markörer

**Implementation:** `src/consensus/tx_check.cpp`

### Mempoolacceptanskontroller (PreChecks)

Utförs i `src/validation.cpp` med fullständig kedjestats- och mempoolåtkomst:

#### Tilldelningsvalidering

1. **Plotägarskap:** Transaktion måste vara signerad av plotägare (ren SIGHASH_ALL)
2. **Plotstatus:** Plot måste vara UNASSIGNED (0) eller REVOKED (4)
3. **Mempoolkonflikter:** Ingen annan tilldelning för denna plot i mempool (`assignment-conflict`), såvida inte denna transaktion ersätter den via RBF

#### Återkallelsevalidering

1. **Plotägarskap:** Transaktion måste vara signerad av plotägare (ren SIGHASH_ALL)
2. **Aktiv tilldelning:** Plot måste vara i ASSIGNED (2) status endast
3. **Mempoolkonflikter:** Ingen annan återkallelse för denna plot i mempool (`revocation-conflict`), såvida inte denna transaktion ersätter den via RBF

Tilldelnings- och återkallelsetransaktioner som plånboken bygger signalerar RBF, så en transaktion som fastnat kan få höjd avgift. Paket kontrolleras på samma sätt: två transaktioner i samma paket får inte avse samma plot (`package-assignment-conflict`).

**Implementation:** `src/validation.cpp:PreChecks()`

### Mempoolutrensning

Efter att ett block har anslutits eller en reorg har slutförts rensar `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` ut tilldelnings- och återkallelsetransaktioner vars plotstatus inte längre tillåter dem på nästa höjd (till exempel en andra tilldelning för en plot som just tilldelades i blocket).

**Implementation:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Valideringsflöde

```
Transaktionssändning
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Max en POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Verifiera plotägarskap
  ✓ Kontrollera tilldelningsstatus
  ✓ Kontrollera mempoolkonflikter
       ↓
   Giltig → Acceptera till mempool
   Ogiltig → Avvisa (propagera inte)
       ↓
Blockmining
       ↓
ConnectBlock() [validation.cpp]
  ✓ Omvalidera alla kontroller (djupförsvar)
  ✓ Tillämpa tillståndsändringar
  ✓ Registrera undo-info
```

### Djupförsvar

Alla mempoolvalideringskontroller utförs igen under `ConnectBlock()` för att skydda mot:
- Mempoolförbigångsattacker
- Ogiltiga block från illvilliga miners
- Kantfall under reorg-scenarier

Blockvalidering förblir auktoritativ för konsensus.

## Atomära databasuppdateringar

### Treskiktsarkitektur

```
┌─────────────────────────────────────────────┐
│   CCoinsViewCache (Minnescache)             │  ← Tilldelningsändringar spåras i minnet
│   - Coins: cacheCoins                       │
│   - Assignments: pendingAssignments         │
│   - Dirty-spårning: dirtyPlots              │
│   - Borttagningar: deletedAssignments       │
│   - Minnesspårning: cachedAssignmentsUsage  │
└─────────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────────┐
│   CCoinsViewDB (Databaslager)               │  ← Enskild atomär skrivning
│   - BatchWrite(): UTXOs + Assignments       │
└─────────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────────┐
│   LevelDB (Disklagring)                     │  ← ACID-garantier
│   - Atomär transaktion                      │
└─────────────────────────────────────────────┘
```

### Flush-process

När `view.Flush()` anropas under blockanslutning:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Samla tilldelningsraderna för alla dirty plottar
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Ett enda anrop lämnar coins, tilldelningsskrivningar och gravstenar till basvyn
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite kastar ett undantag vid fel, så når vi hit har skrivningen genomförts
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementation:** `src/coins.cpp:Flush()`

### Databasbatchskrivning

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Markera övergångstillstånd
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Skriv alla coin-ändringar (stora flushar delas upp i flera batchar)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Lägg till tilldelningsändringar i den sista batchen
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Markera konsistent tillstånd
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (kastar ett undantag vid fel)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // mängd av radnycklar (plot, height, txid)
{
    // Skriv historikrader och hoppa över rader som strax ska raderas
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Radera gravstensmarkerade rader; varje gravsten pekar ut sin fysiska rad
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementation:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Atomäritetsgarantier

- Skrivningar och raderingar av tilldelningar läggs i den sista coins-batchen och genomförs atomärt tillsammans med `DB_BEST_BLOCK`-markören
- Coins och tilldelningar skrivs aldrig i separata operationer
- Om en flush avbryts spelar Bitcoin Cores kraschåterställning via `DB_HEAD_BLOCKS` om de berörda blocken och återskapar både coins och tilldelningar från blockdata (`ApplyAssignmentEffectsForReplay` i `src/pocx/assignments/replay.cpp`)

## Reorg-hantering

### Undo-datastruktur

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Tilldelning lades till (ta bort vid undo)
        MODIFIED = 1,   // Tilldelning modifierades (återställ vid undo)
        REVOKED = 2     // Tilldelning återkallades (ångra återkallelse vid undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Fullständigt tillstånd före ändring
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO undo-data
    std::vector<ForgingUndo> vforgingundo;  // Tilldelnings-undo-data
};
```

**Implementation:** `src/undo.h`

### DisconnectBlock-process

När ett block kopplas bort under en reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standard UTXO-frånkoppling ...

    // Läs undo-data från disk
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Ångra tilldelningsändringar (bearbeta i omvänd ordning)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Tilldelning lades till - ta bort den
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Tilldelning återkallades - återställ icke-återkallat tillstånd
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Tilldelning modifierades - återställ tidigare tillstånd
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementation:** `src/validation.cpp:DisconnectBlock()`

### Cachehantering under reorg

```cpp
class CCoinsViewCache {
private:
    // Tilldelningscacher
    mutable PendingAssignmentsMap pendingAssignments;      // plot → väntande tilldelningsrader
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Spåra modifierade plottar
    mutable DeletedAssignmentsSet deletedAssignments;      // Gravstenar: rader (plot, height, txid) som raderas vid flush
    mutable size_t cachedAssignmentsUsage{0};              // Minnesspårning

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Upphäv en gravsten för samma fysiska rad (tx minad på nytt på samma höjd)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Ta bort raden från pendingAssignments om den finns där
        // 2. Gravstensmarkera varje flushad rad med detta txid via dess fysiska nyckel
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Logga en varning om tilldelningen inte hittades på något av ställena
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Ersätt en befintlig väntande rad för detta txid på plats (behåller en
        // rad per plot och txid); lägg bara till en ny om ingen finns
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementation:** `src/coins.cpp`

## RPC-gränssnitt

### Nodkommandon (ingen plånbok krävs)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Returnerar den bekräftade tilldelningsstatusen för en plotadress, vid aktuell tipp eller vid den valfria höjden `height`:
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

- En återkallad tilldelning rapporterar dessutom `revocation_txid`, `revocation_height` och `revocation_effective_height`
- En plot utan tilldelning returnerar `has_assignment: false`, `state: "UNASSIGNED"` och en tom `forging_address`
- När `height` utelämnas och mempoolen innehåller en obekräftad tilldelning eller återkallelse för ploten läggs ett `pending`-objekt till: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` endast för tilldelningar). Alla övriga fält förblir den bekräftade vyn.

**Implementation:** `src/pocx/rpc/assignments.cpp`

### Plånbokskommandon (plånbok krävs)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Skapar en tilldelningstransaktion:
- Väljer automatiskt största UTXO från plotadress för att bevisa ägarskap
- Bygger transaktion med OP_RETURN + växelutdata (växeln utelämnas om den skulle vara dust)
- Signerar med plotägarens nyckel
- Sänder till nätverket

Returnerar `txid`, `hex`, `plot_address` och `forging_address`. Den valfria `fee_rate` anges i BTCX/kvB.

**Implementation:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Skapar en återkallelsetransaktion:
- Väljer automatiskt största UTXO från plotadress för att bevisa ägarskap
- Bygger transaktion med OP_RETURN + växelutdata (växeln utelämnas om den skulle vara dust)
- Signerar med plotägarens nyckel
- Sänder till nätverket

Returnerar `txid`, `hex` och `plot_address`.

**Implementation:** `src/pocx/rpc/assignments_wallet.cpp`

#### Avvisade transaktioner

Om den lokala mempoolen inte accepterar transaktionen (till exempel `plot-not-available-for-assignment`, `cannot-revoke-inactive` eller en mempoolkonflikt) misslyckas båda kommandona med `RPC_TRANSACTION_REJECTED` och plånboken överger transaktionen, så att dess inputs blir spenderbara igen och den inte skickas in på nytt senare. Med `-walletbroadcast=0` registreras transaktionen bara i plånboken och ingen kontroll görs.

### Plånbokstransaktionsskapande

Plånbokstransaktionsskapandeprocessen:

```cpp
1. Tolka och validera adresser (måste vara P2WPKH bech32)
2. Bygg OP_RETURN-utdatan
3. Bestäm avgiftssatsen; endast bekräftade coins används
4. Börja med största UTXO från plotadress (bevisar ägarskap)
5. Lägg till ytterligare plot-inputs, därefter andra plånboks-inputs, tills avgiften är täckt
6. Lägg till en växelutdata, eller avstå från växel om den skulle vara dust
7. Signera en gång med SIGHASH_ALL
8. RPC:n genomför (commit) och sänder transaktionen
```

**Viktig insikt:** Plånboken måste spendera från plotadressen för att bevisa ägarskap, så den tvingar automatiskt coin-selektion från den adressen.

**Implementation:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Filstruktur

### Kärnimplementationsfiler

```
src/
├── coins.h                        # ForgingAssignment-struktur, CCoinsViewCache-metoder
├── coins.cpp                      # Cachehantering, batchskrivningar
│
├── txdb.h                         # CCoinsViewDB-tilldelningsmetoder
├── txdb.cpp                       # Databasläsning/skrivning
│
├── undo.h                         # ForgingUndo-struktur för reorgar
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock-integration
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN-format, tolkning, verifiering
    │   ├── opcodes.cpp            # Markördefinitioner, OP_RETURN-ops, ägarskapscheck
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState-hjälpfunktioner
    │   ├── assignment_state.cpp   # Tillståndsförfråganfunktioner
    │   ├── replay.h               # Reorg/återspelning av tilldelningseffekter
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorg-väg)
    │   ├── transactions.h         # Plånbokstransaktionsskapande-API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Nod-RPC-kommandon (ingen plånbok)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # Plånboks-RPC-kommandon
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPCs
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis-basmål, kompressionsschema
```

> **Obs:** Tilldelningsfördröjningskonstanterna `nForgingAssignmentDelay` / `nForgingRevocationDelay` finns i Bitcoin Cores `Consensus::Params` (`src/consensus/params.h`) och sätts per nätverk i `src/kernel/chainparams.cpp` — inte i `pocx/consensus/params.h`.

## Prestandaegenskaper

### Databasoperationer

- **Hämta aktuell tilldelning:** O(n) - skanna alla tilldelningar för plotadress för att hitta senaste
- **Hämta tilldelningshistorik:** O(n) - iterera alla tilldelningar för plot
- **Skapa tilldelning:** O(1) - enskild infogning
- **Återkalla tilldelning:** O(1) - enskild uppdatering
- **Reorg (per tilldelning):** O(1) - direkt undo-datatillämpning

Där n = antal tilldelningar för en plot (typiskt litet, < 10)

### Minnesanvändning

- **Per tilldelning:** ~160 bytes (ForgingAssignment-struktur)
- **Cache-overhead:** Hash map overhead för dirty-spårning
- **Typiskt block:** <10 tilldelningar = <2 KB minne

### Diskanvändning

- **Per tilldelning:** ~200 bytes på disk (med LevelDB-overhead)
- **10000 tilldelningar:** ~2 MB diskutrymme
- **Försumbart jämfört med UTXO-set:** <0.001% av typisk chainstate

## Nuvarande begränsningar och framtida arbete

### Tilldelningshistorikpruning

**Nuvarande:** Alla tilldelningar lagras på obestämd tid

**Påverkan:** ~200 bytes per tilldelning för alltid

**Framtida:** Valfri pruning av helt återkallade tilldelningar äldre än N block

**Notera:** Osannolikt att behövas - även 1 miljon tilldelningar = 200 MB

## Teststatus

### Implementerade tester

✅ OP_RETURN-tolkning och validering
✅ Ägarskapsverifiering
✅ ConnectBlock-tilldelningsskapande
✅ ConnectBlock-återkallelse
✅ DisconnectBlock reorg-hantering
✅ Databasläs-/skrivoperationer
✅ Tillståndsövergångar (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC-kommandon (get_assignment, create_assignment, revoke_assignment)
✅ Plånbokstransaktionsskapande

### Testtäckningsområden

- Enhetstester: `src/pocx/test/pocx_*_tests.cpp`
- Integrationstester: `test/pocx/functional/feature_pocx_*.py`

## Konsensusregler

### Regler för tilldelningsskapande

1. **Ägarskap:** Transaktion måste vara signerad av plotägare (P2WPKH-input från plotadressen, ren SIGHASH_ALL)
2. **Status:** Plot måste vara i UNASSIGNED eller REVOKED-status
3. **Format:** Giltig OP_RETURN med POCX-markör + 2x 20-byte-adresser
4. **Unicitet:** En aktiv tilldelning per plot åt gången, och högst en tilldelning per plot och block

### Återkallelseregler

1. **Ägarskap:** Transaktion måste vara signerad av plotägare (P2WPKH-input från plotadressen, ren SIGHASH_ALL)
2. **Status:** Plot måste vara i ASSIGNED-status (inte ASSIGNING, REVOKING eller REVOKED)
3. **Format:** Giltig OP_RETURN med XCOP-markör + 20-byte-adress
4. **Unicitet:** Högst en återkallelse per plot och block, och ingen för en plot som tilldelats i samma block

### Aktiveringsregler

- **Tilldelningsaktivering:** `assignment_height + nForgingAssignmentDelay`
- **Återkallelseaktivering:** `revocation_height + nForgingRevocationDelay`
- **Fördröjningar:** Konfigurerbara per nätverk (mainnet/testnet: 30 block ≈ 1 timme för tilldelningar, 720 block ≈ 1 dygn för återkallelser; regtest: 4 och 8)

### Blockvalidering

- Ogiltig tilldelning/återkallelse → block avvisas (konsensusfel)
- OP_RETURN-utdata exkluderas automatiskt från UTXO-set (standard Bitcoin-beteende)
- Tilldelningsbearbetning sker före UTXO-uppdateringar i ConnectBlock

## Slutsats

PoCX forging assignment-systemet som implementerat tillhandahåller:

✅ **Enkelhet:** Standard Bitcoin-transaktioner, inga speciella UTXO:er
✅ **Kostnadseffektivt:** Inget dust-krav, endast transaktionsavgifter
✅ **Reorg-säkerhet:** Omfattande undo-data återställer korrekt tillstånd
✅ **Atomära uppdateringar:** Databaskonsistens genom LevelDB-batchar
✅ **Fullständig historik:** Komplett revisionslogg över alla tilldelningar över tid
✅ **Ren arkitektur:** Minimala Bitcoin Core-modifikationer, isolerad PoCX-kod
✅ **Produktionsredo:** Fullt implementerat, testat och operativt

### Implementationskvalitet

- **Kodorganisation:** Utmärkt - tydlig separation mellan Bitcoin Core och PoCX
- **Felhantering:** Omfattande konsensusvalidering
- **Dokumentation:** Kodkommentarer och struktur väldokumenterade
- **Testning:** Kärnfunktionalitet testad, integration verifierad

### Validerade nyckeldesignbeslut

1. ✅ OP_RETURN-baserad approach (vs UTXO-baserad)
2. ✅ Separat databaslagring (vs Coin extraData)
3. ✅ Fullständig historikspårning (vs endast-nuvarande)
4. ✅ Ägarskap genom signatur (vs UTXO-spenderande)
5. ✅ Aktiveringsfördröjningar (förhindrar reorg-attacker)

Systemet uppnår framgångsrikt alla arkitektoniska mål med en ren, underhållbar implementation.

---

[← Föregående: Konsensus och mining](3-consensus-and-mining.md) | [📘 Innehållsförteckning](index.md) | [Nästa: Tidssynkronisering →](5-timing-security.md)
