[← Forrige: Konsensus og mining](3-consensus-and-mining.md) | [Innholdsfortegnelse](index.md) | [Neste: Tidssynkronisering →](5-timing-security.md)

---

# Kapittel 4: PoCX forging assignment-system

## Sammendrag

Dette dokumentet beskriver det **implementerte** PoCX forging assignment-systemet ved bruk av en OP_RETURN-basert arkitektur. Systemet lar ploteiere delegere forging-rettigheter til separate adresser gjennom on-chain-transaksjoner, med full reorganiseringssikkerhet og atomiske databaseoperasjoner.

**Status:** ✅ Fullstendig implementert og operativt

## Kjernedesignfilosofi

**Nøkkelprinsipp:** Tildelinger er tillatelser, ikke eiendeler

- Ingen spesielle UTXO-er å spore eller bruke
- Tildelingstilstand lagres separat fra UTXO-settet
- Eierskap bevises av transaksjonssignatur, ikke UTXO-forbruk
- Full historikksporing for komplett revisjonssti
- Atomiske databaseoppdateringer gjennom LevelDB-batchskrivinger

## Transaksjonsstruktur

### Tildelingstransaksjonsformat

```
Inputs:
  Minst én input må bruke en P2WPKH-utdata fra plotadressen,
  signert med ren SIGHASH_ALL (beviser eierskap + betaler gebyrer).
  Lommeboken plasserer denne inputen først; ytterligere inputs kan dekke gebyrer.

Outputs:
  [0]: OP_RETURN (POCX-markør + plotadresse + forgeadresse)
       Format: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Størrelse: 46 bytes totalt (1 byte OP_RETURN + 1 byte lengde + 44 bytes data)
       Verdi: 0 BTC (ubrukbar, legges ikke til i UTXO-sett)

  [1]: Vekslepenger tilbake til bruker (valgfritt, standard P2WPKH)
```

**Implementasjon:** `src/pocx/assignments/opcodes.cpp`

### Opphevingstransaksjonsformat

```
Inputs:
  Minst én input må bruke en P2WPKH-utdata fra plotadressen,
  signert med ren SIGHASH_ALL (beviser eierskap + betaler gebyrer).
  Lommeboken plasserer denne inputen først; ytterligere inputs kan dekke gebyrer.

Outputs:
  [0]: OP_RETURN (XCOP-markør + plotadresse)
       Format: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Størrelse: 26 bytes totalt (1 byte OP_RETURN + 1 byte lengde + 24 bytes data)
       Verdi: 0 BTC (ubrukbar, legges ikke til i UTXO-sett)

  [1]: Vekslepenger tilbake til bruker (valgfritt, standard P2WPKH)
```

**Implementasjon:** `src/pocx/assignments/opcodes.cpp`

### Markører

- **Tildelingsmarkør:** `POCX` (0x50, 0x4F, 0x43, 0x58) = «Proof of Capacity neXt»
- **Opphevingsmarkør:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = «eXit Capacity OPeration»

**Implementasjon:** `src/pocx/assignments/opcodes.cpp`

### Viktige transaksjonsegenskaper

- Standard Bitcoin-transaksjoner (ingen protokollendringer)
- OP_RETURN-utdata er bevismessig ubrukbare (legges aldri til i UTXO-sett)
- Ploteierskap bevises ved en SIGHASH_ALL-signatur på en hvilken som helst input som bruker fra plotadressen
- Lav kostnad (~200 bytes, typisk <0.0001 BTC gebyr)
- Lommebok velger automatisk største UTXO fra plotadresse for å bevise eierskap

## Databasearkitektur

### Lagringsstruktur

Alle tildelingsdata lagres i samme LevelDB-database som UTXO-settet (`chainstate/`), men med separate nøkkelprefiks:

```
chainstate/ LevelDB:
├─ UTXO-sett (Bitcoin Core standard)
│  └─ 'C'-prefiks: COutPoint → Coin
│
└─ Tildelingstilstand (PoCX-tillegg)
   └─ 'A'-prefiks: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Full historikk: alle tildelinger per plot over tid
```

**Implementasjon:** `src/txdb.cpp`

### ForgingAssignment-struktur

```cpp
struct ForgingAssignment {
    // Identitet
    std::array<uint8_t, 20> plotAddress;      // Ploteier (20-byte P2WPKH-hash)
    std::array<uint8_t, 20> forgingAddress;   // Forging-rettighetsholder (20-byte P2WPKH-hash)

    // Tildelingslivssyklus
    uint256 assignment_txid;                   // Transaksjon som opprettet tildeling
    int assignment_height;                     // Blokkhøyde opprettet
    int assignment_effective_height;           // Når den blir aktiv (høyde + forsinkelse)

    // Opphevingslivssyklus
    bool revoked;                              // Er denne opphevet?
    uint256 revocation_txid;                   // Transaksjon som opphevet den
    int revocation_height;                     // Blokkhøyde opphevet
    int revocation_effective_height;           // Når oppheving er effektiv (høyde + forsinkelse)

    // Tilstandsforespørselsmetoder
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementasjon:** `src/coins.h`

### Tildelingstilstander

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Ingen tildeling eksisterer
    ASSIGNING = 1,   // Tildeling opprettet, venter på aktiveringsforsinkelse
    ASSIGNED = 2,    // Tildeling aktiv, forging tillatt
    REVOKING = 3,    // Opphevet, men fortsatt aktiv under forsinkelsesperiode
    REVOKED = 4      // Fullstendig opphevet, ikke lenger aktiv
};
```

**Implementasjon:** `src/coins.h`

### Databasenøkler

```cpp
// Historikknøkkel: lagrer full tildelingspost
// Nøkkelformat: (prefiks, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plotadresse (20 bytes)
    int assignment_height;                // Høyde for sorteringsoptimalisering
    uint256 assignment_txid;              // Transaksjons-ID
};
```

**Implementasjon:** `src/txdb.cpp`

### Historikksporing

- Hver tildeling lagres permanent (slettes aldri med mindre reorg)
- Flere tildelinger per plot spores over tid
- Muliggjør full revisjonssti og historiske tilstandsforespørsler
- Opphevede tildelinger forblir i databasen med `revoked=true`

## Blokkprosessering

### ConnectBlock-integrasjon

Tildelings- og opphevings-OP_RETURN-er prosesseres under blokkforbindelse i `validation.cpp`:

```cpp
// Plassering: Etter skriptvalidering, før UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parse OP_RETURN-data
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verifiser eierskap (tx må signeres av ploteier)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Sjekk plottilstand (må være UNASSIGNED eller REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Høyst én tildeling per plot per blokk
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Opprett ny tildeling
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Lagre undo-data
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parse OP_RETURN-data
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verifiser eierskap
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Hent gjeldende tildeling - må være i ASSIGNED-tilstand for å oppheve
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Høyst én oppheving per plot per blokk, og ingen for et
            // plot som er tildelt i samme blokk
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Lagre gammel tilstand for undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Merk som opphevet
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

// UpdateCoins fortsetter normalt (hopper automatisk over OP_RETURN-utdata)
```

**Implementasjon:** `src/validation.cpp:ConnectBlock()`

### Eierskapsverifisering

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Sjekk at minst én input er signert av ploteier med ren SIGHASH_ALL
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Sjekk om P2WPKH-vitneprogrammet samsvarer med plotadressen
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // P2WPKH-vitnet er <signature> <pubkey>; den siste signaturbyten
            // er hashtypen. Skriptvalideringen sjekker selve signaturen.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Kun ren `SIGHASH_ALL` autoriserer markøren: `NONE` og `SINGLE` forplikter seg ikke til OP_RETURN-utdataen, og `ALL|ANYONECANPAY` er utelukket som en bevisst strengere regel.

**Implementasjon:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Aktiveringsforsinkelser

Tildelinger og opphevinger har konfigurerbare aktiveringsforsinkelser for å forhindre reorg-angrep:

```cpp
// Konsensusparametere (konfigurerbare per nettverk)
// Mainnet/testnett-verdier (2-minutters blokktid); regtest bruker 4 og 8
consensus.nForgingAssignmentDelay = 30;    // Tildelingsaktiveringsforsinkelse (~1 time)
consensus.nForgingRevocationDelay = 720;   // Opphevingsaktiveringsforsinkelse (~1 dag)
```

**Tilstandsoverganger:**
- Tildeling: `UNASSIGNED → ASSIGNING (forsinkelse) → ASSIGNED`
- Oppheving: `ASSIGNED → REVOKING (forsinkelse) → REVOKED`

**Implementasjon:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempool-validering

Tildelings- og opphevingstransaksjoner valideres ved mempool-aksept for å avvise ugyldige transaksjoner før nettverkspropagering.

### Transaksjonnivåsjekker (CheckTransaction)

Utført i `src/consensus/tx_check.cpp` uten kjedetilstandstilgang:

1. **Maksimalt én POCX OP_RETURN:** Transaksjon kan ikke inneholde flere POCX/XCOP-markører

**Implementasjon:** `src/consensus/tx_check.cpp`

### Mempool-akseptsjekker (PreChecks)

Utført i `src/validation.cpp` med full kjedetilstands- og mempooltilgang:

#### Tildelingsvalidering

1. **Ploteierskap:** Transaksjon må signeres av ploteier (ren SIGHASH_ALL)
2. **Plottilstand:** Plot må være UNASSIGNED (0) eller REVOKED (4)
3. **Mempool-konflikter:** Ingen annen tildeling for dette plottet i mempool (`assignment-conflict`), med mindre denne transaksjonen erstatter den via RBF

#### Opphevingsvalidering

1. **Ploteierskap:** Transaksjon må signeres av ploteier (ren SIGHASH_ALL)
2. **Aktiv tildeling:** Plot må være i ASSIGNED (2)-tilstand kun
3. **Mempool-konflikter:** Ingen annen oppheving for dette plottet i mempool (`revocation-conflict`), med mindre denne transaksjonen erstatter den via RBF

Tildelings- og opphevingstransaksjoner bygget av lommeboken signaliserer RBF, slik at en transaksjon som står fast, kan få gebyret økt. Pakker sjekkes på samme måte: to transaksjoner i én pakke kan ikke gjelde samme plot (`package-assignment-conflict`).

**Implementasjon:** `src/validation.cpp:PreChecks()`

### Mempool-utkasting

Etter at en blokk er tilkoblet eller en reorg er fullført, kaster `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` ut tildelings- og opphevingstransaksjoner som plottilstanden ikke lenger tillater ved neste høyde (for eksempel en andre tildeling for et plot som nettopp ble tildelt i blokken).

**Implementasjon:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Valideringsflyt

```
Transaksjonskringkasting
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Maks én POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Verifiser ploteierskap
  ✓ Sjekk tildelingstilstand
  ✓ Sjekk mempool-konflikter
       ↓
   Gyldig → Aksepter til mempool
   Ugyldig → Avvis (ikke propager)
       ↓
Blokkmining
       ↓
ConnectBlock() [validation.cpp]
  ✓ Re-valider alle sjekker (forsvarsdybde)
  ✓ Bruk tilstandsendringer
  ✓ Registrer undo-info
```

### Forsvarsdybde

Alle mempool-valideringssjekker kjøres på nytt under `ConnectBlock()` for å beskytte mot:
- Mempool-omgåelsesangrep
- Ugyldige blokker fra ondsinnede minere
- Grensetilfeller under reorg-scenarioer

Blokkvalidering forblir autoritativt for konsensus.

## Atomiske databaseoppdateringer

### Tre-lags arkitektur

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (minnecache)          │  ← Tildelingsendringer spores i minne
│   - Coins: cacheCoins                   │
│   - Tildelinger: pendingAssignments     │
│   - Dirty-sporing: dirtyPlots           │
│   - Slettinger: deletedAssignments      │
│   - Minnesporing: cachedAssignmentsUsage│
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (databaselag)            │  ← Enkelt atomisk skriv
│   - BatchWrite(): UTXO-er + tildelinger │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (disklagring)                 │  ← ACID-garantier
│   - Atomisk transaksjon                 │
└─────────────────────────────────────────┘
```

### Flush-prosess

Når `view.Flush()` kalles under blokkforbindelse:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Samle tildelingsradene for alle dirty-plotter
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Ett kall overleverer coins, tildelingsskrivinger og slettemarkører (tombstones) til base-viewet
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite kaster unntak ved feil, så når vi kommer hit, er skrivingen committet
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementasjon:** `src/coins.cpp:Flush()`

### Database-batchskriv

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Merk overgangstilstand
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Skriv alle coin-endringer (store flusher deles opp i flere batcher)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Legg tildelingsendringer til i den siste batchen
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Merk konsistent tilstand
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (kaster unntak ved feil)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // sett av radnøkler (plot, height, txid)
{
    // Skriv historikkrader, hopp over rader som er i ferd med å slettes
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Slett rader med slettemarkør; hver slettemarkør angir sin fysiske rad
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementasjon:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Atomisitetsgarantier

- Tildelingsskrivinger og -slettinger går inn i den siste coins-batchen og committes atomisk sammen med `DB_BEST_BLOCK`-markøren
- Coins og tildelinger skrives aldri i separate operasjoner
- Hvis en flush avbrytes, spiller Bitcoin Cores `DB_HEAD_BLOCKS`-krasjgjenoppretting av de berørte blokkene på nytt og gjenoppbygger både coins og tildelinger fra blokkdata (`ApplyAssignmentEffectsForReplay` i `src/pocx/assignments/replay.cpp`)

## Reorganiseringshåndtering

### Undo-datastruktur

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Tildeling ble lagt til (slett ved undo)
        MODIFIED = 1,   // Tildeling ble modifisert (gjenopprett ved undo)
        REVOKED = 2     // Tildeling ble opphevet (fjern oppheving ved undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Full tilstand før endring
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO undo-data
    std::vector<ForgingUndo> vforgingundo;  // Tildelingsundo-data
};
```

**Implementasjon:** `src/undo.h`

### DisconnectBlock-prosess

Når en blokk frakobles under en reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standard UTXO-frakobling ...

    // Les undo-data fra disk
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Angre tildelingsendringer (prosesser i omvendt rekkefølge)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Tildeling ble lagt til - fjern den
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Tildeling ble opphevet - gjenopprett uopphevet tilstand
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Tildeling ble modifisert - gjenopprett tidligere tilstand
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementasjon:** `src/validation.cpp:DisconnectBlock()`

### Cachehåndtering under reorg

```cpp
class CCoinsViewCache {
private:
    // Tildelingscacher
    mutable PendingAssignmentsMap pendingAssignments;      // plot → ventende tildelingsrader
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Spor modifiserte plotter
    mutable DeletedAssignmentsSet deletedAssignments;      // Slettemarkører: rader (plot, height, txid) som slettes ved flush
    mutable size_t cachedAssignmentsUsage{0};              // Minnesporing

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Opphev en slettemarkør for samme fysiske rad (tx minet på nytt på samme høyde)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Fjern raden fra pendingAssignments hvis den finnes
        // 2. Sett slettemarkør på hver flushet rad med denne txid-en via dens fysiske nøkkel
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Logg en advarsel hvis tildelingen ikke ble funnet noen av stedene
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Erstatt en eksisterende ventende rad for denne txid-en på stedet (beholder én
        // rad per plot og txid); legg til kun hvis det ikke finnes noen
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementasjon:** `src/coins.cpp`

## RPC-grensesnitt

### Nodekommandoer (ingen lommebok påkrevd)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Returnerer den bekreftede tildelingsstatusen for en plotadresse, ved gjeldende tipp eller ved den valgfrie `height`:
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

- En opphevet tildeling rapporterer i tillegg `revocation_txid`, `revocation_height` og `revocation_effective_height`
- Et plot uten tildeling returnerer `has_assignment: false`, `state: "UNASSIGNED"` og en tom `forging_address`
- Når `height` er utelatt og mempool inneholder en ubekreftet tildeling eller oppheving for plottet, legges et `pending`-objekt til: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` kun for tildelinger). Alle andre felt forblir den bekreftede visningen.

**Implementasjon:** `src/pocx/rpc/assignments.cpp`

### Lommebokkommandoer (lommebok påkrevd)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Oppretter en tildelingstransaksjon:
- Velger automatisk største UTXO fra plotadresse for å bevise eierskap
- Bygger transaksjon med OP_RETURN + vekslepengeutdata (vekslepenger utelates hvis de ville vært støv)
- Signerer med ploteiers nøkkel
- Kringkaster til nettverk

Returnerer `txid`, `hex`, `plot_address` og `forging_address`. Den valgfrie `fee_rate` oppgis i BTCX/kvB.

**Implementasjon:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Oppretter en opphevingstransaksjon:
- Velger automatisk største UTXO fra plotadresse for å bevise eierskap
- Bygger transaksjon med OP_RETURN + vekslepengeutdata (vekslepenger utelates hvis de ville vært støv)
- Signerer med ploteiers nøkkel
- Kringkaster til nettverk

Returnerer `txid`, `hex` og `plot_address`.

**Implementasjon:** `src/pocx/rpc/assignments_wallet.cpp`

#### Avviste transaksjoner

Hvis den lokale mempoolen ikke aksepterer transaksjonen (for eksempel `plot-not-available-for-assignment`, `cannot-revoke-inactive` eller en mempool-konflikt), feiler begge kommandoene med `RPC_TRANSACTION_REJECTED`, og lommeboken forlater transaksjonen, slik at dens inputs kan brukes igjen og den ikke sendes inn på nytt senere. Med `-walletbroadcast=0` blir transaksjonen kun registrert i lommeboken, og ingen sjekk utføres.

### Lommeboktransaksjonsoppretting

Lommeboktransaksjonsopprettingsprosessen:

```cpp
1. Parse og valider adresser (må være P2WPKH bech32)
2. Bygg OP_RETURN-utdataen
3. Fastsett gebyrsatsen; kun bekreftede coins brukes
4. Start med største UTXO fra plotadresse (beviser eierskap)
5. Legg til flere plot-inputs, deretter andre lommebok-inputs, til gebyret er dekket
6. Legg til en vekslepengeutdata, eller dropp vekslepenger hvis de ville vært støv
7. Signer én gang med SIGHASH_ALL
8. RPC-en committer og kringkaster transaksjonen
```

**Viktig innsikt:** Lommeboken må bruke fra plotadressen for å bevise eierskap, så den tvinger automatisk myntvalg fra den adressen.

**Implementasjon:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Filstruktur

### Kjerneimplementasjonsfiler

```
src/
├── coins.h                        # ForgingAssignment-struct, CCoinsViewCache-metoder
├── coins.cpp                      # Cachehåndtering, batchskrivinger
│
├── txdb.h                         # CCoinsViewDB tildelingsmetoder
├── txdb.cpp                       # Databaselese/skriv
│
├── undo.h                         # ForgingUndo-struktur for reorgs
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock-integrasjon
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN-format, parsing, verifisering
    │   ├── opcodes.cpp            # Markørdefinisjoner, OP_RETURN-ops, eierskapssjekk
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState-hjelpere
    │   ├── assignment_state.cpp   # Forespørselsfunksjoner for tildelingstilstand
    │   ├── replay.h               # Reorg/replay av tildelingseffekter
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorg-sti)
    │   ├── transactions.h         # Lommeboktransaksjonsopprettings-API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Node RPC-kommandoer (ingen lommebok)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # Lommebok RPC-kommandoer
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC-er
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis base target, kompresjonsplan
```

> **Merk:** Tildelingsforsinkelseskonstantene `nForgingAssignmentDelay` / `nForgingRevocationDelay` ligger i Bitcoin Cores `Consensus::Params` (`src/consensus/params.h`) og settes per nettverk i `src/kernel/chainparams.cpp` — ikke i `pocx/consensus/params.h`.

## Ytelsesegenskaper

### Databaseoperasjoner

- **Hent gjeldende tildeling:** O(n) - skann alle tildelinger for plotadresse for å finne nyeste
- **Hent tildelingshistorikk:** O(n) - iterer alle tildelinger for plot
- **Opprett tildeling:** O(1) - enkelt innsett
- **Opphev tildeling:** O(1) - enkelt oppdatering
- **Reorg (per tildeling):** O(1) - direkte undo-dataanvendelse

Der n = antall tildelinger for et plot (typisk lite, < 10)

### Minnebruk

- **Per tildeling:** ~160 bytes (ForgingAssignment-struct)
- **Cache-overhead:** Hashtabell-overhead for dirty-sporing
- **Typisk blokk:** <10 tildelinger = <2 KB minne

### Diskbruk

- **Per tildeling:** ~200 bytes på disk (med LevelDB-overhead)
- **10000 tildelinger:** ~2 MB diskplass
- **Ubetydelig sammenlignet med UTXO-sett:** <0.001% av typisk chainstate

## Nåværende begrensninger og fremtidig arbeid

### Tildelingshistorikkrydding

**Nåværende:** Alle tildelinger lagres på ubestemt tid

**Konsekvens:** ~200 bytes per tildeling for alltid

**Fremtidig:** Valgfri rydding av fullstendig opphevede tildelinger eldre enn N blokker

**Merk:** Usannsynlig å være nødvendig - selv 1 million tildelinger = 200 MB

## Teststatus

### Implementerte tester

- ✅ OP_RETURN-parsing og validering
- ✅ Eierskapsverifisering
- ✅ ConnectBlock tildelingsoppretting
- ✅ ConnectBlock oppheving
- ✅ DisconnectBlock reorg-håndtering
- ✅ Databaselese/skriveoperasjoner
- ✅ Tilstandsoverganger (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
- ✅ RPC-kommandoer (get_assignment, create_assignment, revoke_assignment)
- ✅ Lommeboktransaksjonsoppretting

### Testdekningsområder

- Enhetstester: `src/pocx/test/pocx_*_tests.cpp`
- Integrasjonstester: `test/pocx/functional/feature_pocx_*.py`

## Konsensusregler

### Tildelingsopprettingsregler

1. **Eierskap:** Transaksjon må signeres av ploteier (P2WPKH-input fra plotadressen, ren SIGHASH_ALL)
2. **Tilstand:** Plot må være i UNASSIGNED eller REVOKED-tilstand
3. **Format:** Gyldig OP_RETURN med POCX-markør + 2x 20-byte adresser
4. **Unikhet:** Én aktiv tildeling per plot om gangen, og høyst én tildeling per plot per blokk

### Opphevingsregler

1. **Eierskap:** Transaksjon må signeres av ploteier (P2WPKH-input fra plotadressen, ren SIGHASH_ALL)
2. **Tilstand:** Plot må være i ASSIGNED-tilstand (ikke ASSIGNING, REVOKING eller REVOKED)
3. **Format:** Gyldig OP_RETURN med XCOP-markør + 20-byte adresse
4. **Unikhet:** Høyst én oppheving per plot per blokk, og ingen for et plot som er tildelt i samme blokk

### Aktiveringsregler

- **Tildelingsaktivering:** `assignment_height + nForgingAssignmentDelay`
- **Opphevingsaktivering:** `revocation_height + nForgingRevocationDelay`
- **Forsinkelser:** Konfigurerbare per nettverk (mainnet/testnett: 30 blokker ≈ 1 time for tildelinger, 720 blokker ≈ 1 dag for opphevinger; regtest: 4 og 8)

### Blokkvalidering

- Ugyldig tildeling/oppheving → blokk avvist (konsensusfeil)
- OP_RETURN-utdata ekskluderes automatisk fra UTXO-sett (standard Bitcoin-oppførsel)
- Tildelingsprosessering skjer før UTXO-oppdateringer i ConnectBlock

## Konklusjon

PoCX forging assignment-systemet som implementert gir:

- ✅ **Enkelhet:** Standard Bitcoin-transaksjoner, ingen spesielle UTXO-er
- ✅ **Kostnadseffektivt:** Ingen støvkrav, kun transaksjonsgebyrer
- ✅ **Reorg-sikkerhet:** Omfattende undo-data gjenoppretter korrekt tilstand
- ✅ **Atomiske oppdateringer:** Databasekonsistens gjennom LevelDB-batcher
- ✅ **Full historikk:** Komplett revisjonssti av alle tildelinger over tid
- ✅ **Ren arkitektur:** Minimale Bitcoin Core-modifikasjoner, isolert PoCX-kode
- ✅ **Produksjonsklar:** Fullstendig implementert, testet og operativ

### Implementasjonskvalitet

- **Kodeorganisering:** Utmerket - klar separasjon mellom Bitcoin Core og PoCX
- **Feilhåndtering:** Omfattende konsensusvalidering
- **Dokumentasjon:** Kodekommentarer og struktur godt dokumentert
- **Testing:** Kjernefunksjonalitet testet, integrasjon verifisert

### Validerte nøkkeldesignbeslutninger

1. ✅ OP_RETURN-kun tilnærming (vs UTXO-basert)
2. ✅ Separat databaselagring (vs Coin extraData)
3. ✅ Full historikksporing (vs kun-gjeldende)
4. ✅ Eierskap ved signatur (vs UTXO-forbruk)
5. ✅ Aktiveringsforsinkelser (forhindrer reorg-angrep)

Systemet oppnår med hell alle arkitektoniske mål med en ren, vedlikeholdbar implementasjon.

---

[← Forrige: Konsensus og mining](3-consensus-and-mining.md) | [Innholdsfortegnelse](index.md) | [Neste: Tidssynkronisering →](5-timing-security.md)
