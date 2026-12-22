[<- Forrige: Konsensus og mining](3-consensus-and-mining.md) | [Indholdsfortegnelse](index.md) | [Naeste: Tidssynkronisering ->](5-timing-security.md)

---

# Kapitel 4: PoCX Forging Assignment-system

## Resumé

Dette dokument beskriver det **implementerede** PoCX forging assignment-system ved hjaelp af en OP_RETURN-baseret arkitektur. Systemet gør det muligt for plotejere at delegere forging-rettigheder til separate adresser gennem on-chain-transaktioner med fuld reorg-sikkerhed og atomare databaseoperationer.

**Status:** Fuldt implementeret og operationelt

## Kernedesignfilosofi

**Nogleprincip:** Assignments er tilladelser, ikke aktiver

- Ingen specielle UTXO'er at spore eller forbruge
- Assignment-tilstand gemt separat fra UTXO-saet
- Ejerskab bevist ved transaktionssignatur, ikke UTXO-forbrug
- Fuld historiesporing til komplet revisionssti
- Atomare databaseopdateringer gennem LevelDB-batchskrivninger

## Transaktionsstruktur

### Assignment-transaktionsformat

```
Inputs:
  Mindst et input skal forbruge et P2WPKH-output fra plotadressen,
  underskrevet med ren SIGHASH_ALL (beviser ejerskab + betaler gebyrer).
  Walleten placerer dette input forst; yderligere inputs kan daekke gebyrer.

Outputs:
  [0]: OP_RETURN (POCX-markør + plotadresse + forgeadresse)
       Format: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Storrelse: 46 bytes total (1 byte OP_RETURN + 1 byte laengde + 44 bytes data)
       Vaerdi: 0 BTC (ikke-forbrugelig, tilfojes ikke til UTXO-saet)

  [1]: Byttepenge tilbage til bruger (valgfrit, standard P2WPKH)
```

**Implementering:** `src/pocx/assignments/opcodes.cpp`

### Tilbagekaldelsestransaktionsformat

```
Inputs:
  Mindst et input skal forbruge et P2WPKH-output fra plotadressen,
  underskrevet med ren SIGHASH_ALL (beviser ejerskab + betaler gebyrer).
  Walleten placerer dette input forst; yderligere inputs kan daekke gebyrer.

Outputs:
  [0]: OP_RETURN (XCOP-markør + plotadresse)
       Format: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Storrelse: 26 bytes total (1 byte OP_RETURN + 1 byte laengde + 24 bytes data)
       Vaerdi: 0 BTC (ikke-forbrugelig, tilfojes ikke til UTXO-saet)

  [1]: Byttepenge tilbage til bruger (valgfrit, standard P2WPKH)
```

**Implementering:** `src/pocx/assignments/opcodes.cpp`

### Markører

- **Assignment-markør:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Tilbagekaldelsesmarkør:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementering:** `src/pocx/assignments/opcodes.cpp`

### Vigtige transaktionskarakteristika

- Standard Bitcoin-transaktioner (ingen protokolaendringer)
- OP_RETURN-outputs er bevisligt ikke-forbrugelige (tilfojes aldrig til UTXO-saet)
- Plotejerskab bevist ved en SIGHASH_ALL-signatur pa et vilkarligt input, der forbruger fra plotadressen
- Lav omkostning (~200 bytes, typisk <0,0001 BTC gebyr)
- Wallet vaelger automatisk storste UTXO fra plotadresse for at bevise ejerskab

## Databasearkitektur

### Lagerstruktur

Alle assignment-data gemmes i den samme LevelDB-database som UTXO-saettet (`chainstate/`), men med separate nogleprafixer:

```
chainstate/ LevelDB:
-- UTXO-saet (Bitcoin Core standard)
|  -- 'C'-praefiks: COutPoint -> Coin
|
-- Assignment-tilstand (PoCX-tilojelser)
   -- 'A'-praefiks: (plot_address, assignment_height, assignment_txid) -> ForgingAssignment
       -- Fuld historik: alle assignments pr. plot over tid
```

**Implementering:** `src/txdb.cpp`

### ForgingAssignment-struktur

```cpp
struct ForgingAssignment {
    // Identitet
    std::array<uint8_t, 20> plotAddress;      // Plotejer (20-byte P2WPKH-hash)
    std::array<uint8_t, 20> forgingAddress;   // Forging-rettighedsindehaver (20-byte P2WPKH-hash)

    // Assignment-livscyklus
    uint256 assignment_txid;                   // Transaktion der oprettede assignment
    int assignment_height;                     // Blokhojde oprettet
    int assignment_effective_height;           // Nar den bliver aktiv (hojde + forsinkelse)

    // Tilbagekaldelseslivscyklus
    bool revoked;                              // Er denne blevet tilbagekaldt?
    uint256 revocation_txid;                   // Transaktion der tilbagekaldte den
    int revocation_height;                     // Blokhojde tilbagekaldt
    int revocation_effective_height;           // Nar tilbagekaldelse traeder i kraft (hojde + forsinkelse)

    // Tilstandsforesporgselsmetoder
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementering:** `src/coins.h`

### Assignment-tilstande

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Ingen assignment eksisterer
    ASSIGNING = 1,   // Assignment oprettet, venter pa aktiveringsforsinkelse
    ASSIGNED = 2,    // Assignment aktiv, forging tilladt
    REVOKING = 3,    // Tilbagekaldt, men stadig aktiv i forsinkelsesperiode
    REVOKED = 4      // Fuldt tilbagekaldt, ikke laengere aktiv
};
```

**Implementering:** `src/coins.h`

### Databasenogler

```cpp
// Historiknogle: gemmer fuld assignment-post
// Nogleformat: (praefiks, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plotadresse (20 bytes)
    int assignment_height;                // Hojde til sorteringsoptimering
    uint256 assignment_txid;              // Transaktions-ID
};
```

**Implementering:** `src/txdb.cpp`

### Historiksporing

- Hver assignment gemmes permanent (slettes aldrig medmindre reorg)
- Flere assignments pr. plot spores over tid
- Muliggor fuld revisionssti og historiske tilstandsforesporgsler
- Tilbagekaldte assignments forbliver i database med `revoked=true`

## Blokbehandling

### ConnectBlock-integration

Assignment- og tilbagekaldelses-OP_RETURNs behandles under blokforbindelse i `validation.cpp`:

```cpp
// Placering: Efter scriptvalidering, for UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parse OP_RETURN-data
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Bekraeft ejerskab (tx skal vaere underskrevet af plotejer)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Kontroller plottilstand (skal vaere UNASSIGNED eller REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Hojst en assignment pr. plot pr. blok
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Opret ny assignment
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Gem undo-data
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parse OP_RETURN-data
            auto plot_addr = ParseRevocationOpReturn(output);

            // Bekraeft ejerskab
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Hent nuvaerende assignment - skal vaere i tilstanden ASSIGNED for at kunne tilbagekaldes
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Hojst en tilbagekaldelse pr. plot pr. blok, og ingen for et
            // plot, der er tildelt i samme blok
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Gem gammel tilstand til undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Marker som tilbagekaldt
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

// UpdateCoins fortsaetter normalt (springer automatisk OP_RETURN-outputs over)
```

**Implementering:** `src/validation.cpp:ConnectBlock()`

### Ejerskabsverifikation

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Kontroller at mindst et input er underskrevet af plotejer med ren SIGHASH_ALL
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
            // P2WPKH-witness er <signature> <pubkey>; den sidste signaturbyte
            // er hash-typen. Scriptvalideringen kontrollerer selve signaturen.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Kun ren `SIGHASH_ALL` autoriserer markøren: `NONE` og `SINGLE` forpligter sig ikke til OP_RETURN-outputtet, og `ALL|ANYONECANPAY` er udelukket som en bevidst strengere regel.

**Implementering:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Aktiveringsforsinkelser

Assignments og tilbagekaldelser har konfigurerbare aktiveringsforsinkelser for at forebygge reorg-angreb:

```cpp
// Konsensusparametre (konfigurerbare pr. netvaerk)
// Mainnet/testnet-vaerdier (2-minutters bloktid); regtest bruger 4 og 8
consensus.nForgingAssignmentDelay = 30;    // Assignment-aktiveringsforsinkelse (~1 time)
consensus.nForgingRevocationDelay = 720;   // Tilbagekaldelseaktiveringsforsinkelse (~1 dag)
```

**Tilstandsovergange:**
- Assignment: `UNASSIGNED -> ASSIGNING (forsinkelse) -> ASSIGNED`
- Tilbagekaldelse: `ASSIGNED -> REVOKING (forsinkelse) -> REVOKED`

**Implementering:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempool-validering

Assignment- og tilbagekaldelsestransaktioner valideres ved mempool-accept for at afvise ugyldige transaktioner for netvaerkspropagering.

### Transaktionsniveau-kontroller (CheckTransaction)

Udfrt i `src/consensus/tx_check.cpp` uden kaede-tilstandsadgang:

1. **Maksimalt en POCX OP_RETURN:** Transaktion kan ikke indeholde flere POCX/XCOP-markrerer

**Implementering:** `src/consensus/tx_check.cpp`

### Mempool-acceptkontroller (PreChecks)

Udfrt i `src/validation.cpp` med fuld kaede-tilstand og mempool-adgang:

#### Assignment-validering

1. **Plotejerskab:** Transaktion skal vaere underskrevet af plotejer (ren SIGHASH_ALL)
2. **Plottilstand:** Plot skal vaere UNASSIGNED (0) eller REVOKED (4)
3. **Mempool-konflikter:** Ingen anden assignment for dette plot i mempool (`assignment-conflict`), medmindre denne transaktion erstatter den via RBF

#### Tilbagekaldelsesvalidering

1. **Plotejerskab:** Transaktion skal vaere underskrevet af plotejer (ren SIGHASH_ALL)
2. **Aktiv assignment:** Plot skal vaere i ASSIGNED (2) tilstand kun
3. **Mempool-konflikter:** Ingen anden tilbagekaldelse for dette plot i mempool (`revocation-conflict`), medmindre denne transaktion erstatter den via RBF

Assignment- og tilbagekaldelsestransaktioner bygget af walleten signalerer RBF, sa en fastlast transaktion kan fa haevet sit gebyr. Pakker kontrolleres pa samme made: to transaktioner i samme pakke ma ikke rette sig mod samme plot (`package-assignment-conflict`).

**Implementering:** `src/validation.cpp:PreChecks()`

### Fjernelse fra mempool

Efter at en blok er forbundet, eller en reorg er afsluttet, fjerner `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` de assignment- og tilbagekaldelsestransaktioner, som plottilstanden ikke laengere tillader ved naeste hojde (for eksempel en anden assignment for et plot, der netop er blevet tildelt i blokken).

**Implementering:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Valideringsflow

```
Transaktionsudsendelse
       |
CheckTransaction() [tx_check.cpp]
  Maks en POCX OP_RETURN
       |
MemPoolAccept::PreChecks() [validation.cpp]
  Bekraeft plotejerskab
  Kontroller assignment-tilstand
  Kontroller mempool-konflikter
       |
   Gyldig -> Accept til mempool
   Ugyldig -> Afvis (udsendes ikke)
       |
Blokmining
       |
ConnectBlock() [validation.cpp]
  Gen-valider alle kontroller (forsvar i dybden)
  Anvend tilstandsaendringer
  Registrer undo-info
```

### Forsvar i dybden

Alle mempool-valideringskontroller genudføres under `ConnectBlock()` for at beskytte mod:
- Mempool-omgaelsesangreb
- Ugyldige blokke fra ondsindede minere
- Kanttilfaelde under reorg-scenarier

Blokvalidering forbliver autoritativ for konsensus.

## Atomare databaseopdateringer

### Tre-lagsarkitektur

```
--------------------------------------------
|   CCoinsViewCache (Hukommelsescache)      |  <- Assignment-aendringer sporet i hukommelse
|   - Coins: cacheCoins                     |
|   - Assignments: pendingAssignments       |
|   - Dirty tracking: dirtyPlots            |
|   - Sletninger: deletedAssignments        |
|   - Hukommelsessporing: cachedAssignmentsUsage |
--------------------------------------------
                    | Flush()
--------------------------------------------
|   CCoinsViewDB (Databaselag)              |  <- Enkelt atomar skrivning
|   - BatchWrite(): UTXOs + Assignments     |
--------------------------------------------
                    | WriteBatch()
--------------------------------------------
|   LevelDB (Disklagring)                   |  <- ACID-garantier
|   - Atomar transaktion                    |
--------------------------------------------
```

### Flush-proces

Nar `view.Flush()` kaldes under blokforbindelse:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Indsaml assignment-raekkerne for alle dirty plots
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Et enkelt kald overdrager coins, assignment-skrivninger og tombstones til base-viewet
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite kaster en exception ved fejl, sa nar vi nar hertil, er skrivningen committet
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementering:** `src/coins.cpp:Flush()`

### Database-batchskrivning

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Marker overgangstilstand
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Skriv alle coin-aendringer (store flushes opdeles i flere batches)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Tilfoj assignment-aendringer til den sidste batch
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Marker konsistent tilstand
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (kaster en exception ved fejl)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // saet af raekkenogler (plot, height, txid)
{
    // Skriv historikraekker; raekker, der er ved at blive slettet, springes over
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Slet tombstonede raekker; hver tombstone angiver sin fysiske raekke
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementering:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Atomaritetsgarantier

- Assignment-skrivninger og -sletninger gar ind i den sidste coins-batch og committes atomart sammen med `DB_BEST_BLOCK`-markøren
- Coins og assignments skrives aldrig i separate operationer
- Hvis en flush afbrydes, genafspiller Bitcoin Cores `DB_HEAD_BLOCKS`-nedbrudsgenopretning de berorte blokke og genopbygger bade coins og assignments fra blokdata (`ApplyAssignmentEffectsForReplay` i `src/pocx/assignments/replay.cpp`)

## Reorg-handtering

### Undo-datastruktur

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Assignment blev tilfojet (slet ved undo)
        MODIFIED = 1,   // Assignment blev modificeret (gendan ved undo)
        REVOKED = 2     // Assignment blev tilbagekaldt (fjern tilbagekaldelse ved undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Fuld tilstand for aendring
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO-undo-data
    std::vector<ForgingUndo> vforgingundo;  // Assignment-undo-data
};
```

**Implementering:** `src/undo.h`

### DisconnectBlock-proces

Nar en blok afkobles under en reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standard UTXO-afkobling ...

    // Laes undo-data fra disk
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Fortryd assignment-aendringer (behandl i omvendt raekkefolge)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Assignment blev tilfojet - fjern den
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Assignment blev tilbagekaldt - gendan ikke-tilbagekaldt tilstand
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Assignment blev modificeret - gendan tidligere tilstand
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementering:** `src/validation.cpp:DisconnectBlock()`

### Cache-styring under reorg

```cpp
class CCoinsViewCache {
private:
    // Assignment-caches
    mutable PendingAssignmentsMap pendingAssignments;      // plot -> afventende assignment-raekker
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Spor modificerede plots
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstones: raekker (plot, height, txid), der slettes ved flush
    mutable size_t cachedAssignmentsUsage{0};              // Hukommelsessporing

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Annuller en tombstone for samme fysiske raekke (tx minet igen i samme hojde)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Fjern raekken fra pendingAssignments, hvis den findes
        // 2. Saet en tombstone pa hver flushet raekke med denne txid via dens fysiske nogle
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Log en advarsel, hvis assignmentet ikke blev fundet nogen af stederne
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Erstat en eksisterende afventende raekke for denne txid pa stedet (bevarer en
        // raekke pr. plot og txid); tilfoj kun, hvis der ikke findes nogen
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementering:** `src/coins.cpp`

## RPC-graenseflade

### Node-kommandoer (ingen wallet kraevet)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Returnerer den bekraeftede assignment-status for en plotadresse, ved det aktuelle tip eller ved den valgfri `height`:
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

- En tilbagekaldt assignment rapporterer desuden `revocation_txid`, `revocation_height` og `revocation_effective_height`
- Et plot uden assignment returnerer `has_assignment: false`, `state: "UNASSIGNED"` og en tom `forging_address`
- Nar `height` udelades, og mempoolen indeholder en ubekraeftet assignment eller tilbagekaldelse for plottet, tilfojes et `pending`-objekt: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` kun for assignments). Alle ovrige felter forbliver den bekraeftede visning.

**Implementering:** `src/pocx/rpc/assignments.cpp`

### Wallet-kommandoer (wallet kraevet)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Opretter en assignment-transaktion:
- Vaelger automatisk storste UTXO fra plotadresse for at bevise ejerskab
- Bygger transaktion med OP_RETURN + byttepenge-output (byttepenge udelades, hvis de ville vaere dust)
- Underskriver med plotejerens nogle
- Udsender til netvaerk

Returnerer `txid`, `hex`, `plot_address` og `forging_address`. Den valgfri `fee_rate` angives i BTCX/kvB.

**Implementering:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Opretter en tilbagekaldelsestransaktion:
- Vaelger automatisk storste UTXO fra plotadresse for at bevise ejerskab
- Bygger transaktion med OP_RETURN + byttepenge-output (byttepenge udelades, hvis de ville vaere dust)
- Underskriver med plotejerens nogle
- Udsender til netvaerk

Returnerer `txid`, `hex` og `plot_address`.

**Implementering:** `src/pocx/rpc/assignments_wallet.cpp`

#### Afviste transaktioner

Hvis den lokale mempool ikke accepterer transaktionen (for eksempel `plot-not-available-for-assignment`, `cannot-revoke-inactive` eller en mempool-konflikt), fejler begge kommandoer med `RPC_TRANSACTION_REJECTED`, og walleten opgiver transaktionen, sa dens inputs igen kan forbruges, og den ikke indsendes igen senere. Med `-walletbroadcast=0` registreres transaktionen kun i walleten, og der foretages ingen kontrol.

### Wallet-transaktionsoprettelse

Wallet-transaktionsoprettelsesprocessen:

```cpp
1. Parse og valider adresser (skal vaere P2WPKH bech32)
2. Byg OP_RETURN-outputtet
3. Bestem gebyrsatsen; kun bekraeftede coins bruges
4. Start med storste UTXO fra plotadressen (beviser ejerskab)
5. Tilfoj yderligere plot-inputs, derefter andre wallet-inputs, indtil gebyret er daekket
6. Tilfoj et byttepenge-output, eller undlad det, hvis byttepengene ville vaere dust
7. Underskriv en gang med SIGHASH_ALL
8. RPC'en committer og udsender transaktionen
```

**Vigtig indsigt:** Walleten skal forbruge fra plotadressen for at bevise ejerskab, sa den tvinger automatisk coin-valg fra den adresse.

**Implementering:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Filstruktur

### Kerneimplementeringsfiler

```
src/
-- coins.h                        # ForgingAssignment-struct, CCoinsViewCache-metoder
-- coins.cpp                      # Cache-styring, batch-skrivninger
|
-- txdb.h                         # CCoinsViewDB assignment-metoder
-- txdb.cpp                       # Database laes/skriv
|
-- undo.h                         # ForgingUndo-struktur til reorgs
|
-- validation.cpp                 # ConnectBlock/DisconnectBlock-integration
|
-- pocx/
    -- assignments/
    |   -- opcodes.h              # OP_RETURN-format, parsing, verifikation
    |   -- opcodes.cpp            # Markør-definitioner, OP_RETURN-ops, ejerskabskontrol
    |   -- assignment_state.h     # GetEffectiveSigner, GetAssignmentState-hjelpere
    |   -- assignment_state.cpp   # Assignment-tilstandsforesporgselfunktioner
    |   -- replay.h               # Reorg/replay af assignment-effekter
    |   -- replay.cpp             # ApplyAssignmentEffectsForReplay (reorg-sti)
    |   -- transactions.h         # Wallet-transaktionsoprettelses-API
    |   -- transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    |
    -- rpc/
    |   -- assignments.h          # Node RPC-kommandoer (ingen wallet)
    |   -- assignments.cpp        # get_assignment RPC
    |   -- assignments_wallet.h   # Wallet RPC-kommandoer
    |   -- assignments_wallet.cpp # create_assignment, revoke_assignment RPC'er
    |
    -- consensus/
        -- params.h               # PoCXCompressionBounds, genesis base target, kompressionsplan
```

> **Bemaerk:** Forsinkelseskonstanterne for assignment `nForgingAssignmentDelay` / `nForgingRevocationDelay` ligger i Bitcoin Cores `Consensus::Params` (`src/consensus/params.h`) og saettes per netvaerk i `src/kernel/chainparams.cpp` — ikke i `pocx/consensus/params.h`.

## Ydelseskarakteristika

### Databaseoperationer

- **Hent nuvaerende assignment:** O(n) - scan alle assignments for plotadresse for at finde nyeste
- **Hent assignment-historik:** O(n) - iterer alle assignments for plot
- **Opret assignment:** O(1) - enkelt insert
- **Tilbagekald assignment:** O(1) - enkelt opdatering
- **Reorg (pr. assignment):** O(1) - direkte undo-dataanvendelse

Hvor n = antal assignments for et plot (typisk lille, < 10)

### Hukommelsesforbrug

- **Pr. assignment:** ~160 bytes (ForgingAssignment-struct)
- **Cache-overhead:** Hashmap-overhead til dirty-sporing
- **Typisk blok:** <10 assignments = <2 KB hukommelse

### Diskforbrug

- **Pr. assignment:** ~200 bytes pa disk (med LevelDB-overhead)
- **10000 assignments:** ~2 MB diskplads
- **Ubetydeligt sammenlignet med UTXO-saet:** <0,001% af typisk chainstate

## Nuvaerende begraensninger og fremtidigt arbejde

### Assignment-historikbeskaring

**Nuvaerende:** Alle assignments gemmes pa ubestemt tid

**Konsekvens:** ~200 bytes pr. assignment for evigt

**Fremtid:** Valgfri beskaring af fuldt tilbagekaldte assignments aeldre end N blokke

**Bemaaerkning:** Usandsynligt at vaere nodvendigt - selv 1 million assignments = 200 MB

## Teststatus

### Implementerede tests

- OP_RETURN-parsing og validering
- Ejerskabsverifikation
- ConnectBlock assignment-oprettelse
- ConnectBlock tilbagekaldelse
- DisconnectBlock reorg-handtering
- Database laes/skriv-operationer
- Tilstandsovergange (UNASSIGNED -> ASSIGNING -> ASSIGNED -> REVOKING -> REVOKED)
- RPC-kommandoer (get_assignment, create_assignment, revoke_assignment)
- Wallet-transaktionsoprettelse

### Testdaekningsomrader

- Unit tests: `src/pocx/test/pocx_*_tests.cpp`
- Integrationstests: `test/pocx/functional/feature_pocx_*.py`

## Konsensusregler

### Assignment-oprettelsesregler

1. **Ejerskab:** Transaktion skal vaere underskrevet af plotejer (P2WPKH-input fra plotadressen, ren SIGHASH_ALL)
2. **Tilstand:** Plot skal vaere i UNASSIGNED eller REVOKED tilstand
3. **Format:** Gyldig OP_RETURN med POCX-markør + 2x 20-byte adresser
4. **Unikhed:** En aktiv assignment pr. plot ad gangen og hojst en assignment pr. plot pr. blok

### Tilbagekaldelsesregler

1. **Ejerskab:** Transaktion skal vaere underskrevet af plotejer (P2WPKH-input fra plotadressen, ren SIGHASH_ALL)
2. **Tilstand:** Plot skal vaere i ASSIGNED tilstand (ikke ASSIGNING, REVOKING eller REVOKED)
3. **Format:** Gyldig OP_RETURN med XCOP-markør + 20-byte adresse
4. **Unikhed:** Hojst en tilbagekaldelse pr. plot pr. blok, og ingen for et plot, der er tildelt i samme blok

### Aktiveringsregler

- **Assignment-aktivering:** `assignment_height + nForgingAssignmentDelay`
- **Tilbagekaldelsesaktivering:** `revocation_height + nForgingRevocationDelay`
- **Forsinkelser:** Konfigurerbare pr. netvaerk (mainnet/testnet: 30 blokke ≈ 1 time for assignments, 720 blokke ≈ 1 dag for tilbagekaldelser; regtest: 4 og 8)

### Blokvalidering

- Ugyldig assignment/tilbagekaldelse -> blok afvist (konsensusfejl)
- OP_RETURN-outputs ekskluderes automatisk fra UTXO-saet (standard Bitcoin-adfaerd)
- Assignment-behandling sker for UTXO-opdateringer i ConnectBlock

## Konklusion

PoCX forging assignment-systemet som implementeret giver:

- **Enkelhed:** Standard Bitcoin-transaktioner, ingen specielle UTXO'er
- **Omkostningseffektivitet:** Intet dust-krav, kun transaktionsgebyrer
- **Reorg-sikkerhed:** Omfattende undo-data gendanner korrekt tilstand
- **Atomare opdateringer:** Databasekonsistens gennem LevelDB-batches
- **Fuld historik:** Komplet revisionssti af alle assignments over tid
- **Ren arkitektur:** Minimale Bitcoin Core-modifikationer, isoleret PoCX-kode
- **Produktionsklar:** Fuldt implementeret, testet og operationel

### Implementeringskvalitet

- **Kodeorganisering:** Fremragende - klar adskillelse mellem Bitcoin Core og PoCX
- **Fejlhandtering:** Omfattende konsensusvalidering
- **Dokumentation:** Kodekommentarer og struktur veldokumenteret
- **Test:** Kernefunktionalitet testet, integration verificeret

### Vigtige designbeslutninger valideret

1. OP_RETURN-baseret tilgang (vs UTXO-baseret)
2. Separat databaselagring (vs Coin extraData)
3. Fuld historiesporing (vs kun nuvaerende)
4. Ejerskab ved signatur (vs UTXO-forbrug)
5. Aktiveringsforsinkelser (forebygger reorg-angreb)

Systemet opnar med succes alle arkitekturmal med en ren, vedligeholdelig implementering.

---

[<- Forrige: Konsensus og mining](3-consensus-and-mining.md) | [Indholdsfortegnelse](index.md) | [Naeste: Tidssynkronisering ->](5-timing-security.md)
