[← Precedente: Consenso e mining](3-consensus-and-mining.md) | [Indice](index.md) | [Successivo: Sincronizzazione temporale →](5-timing-security.md)

---

# Capitolo 4: Sistema di assegnazione del forging PoCX

## Riepilogo esecutivo

Questo documento descrive il sistema di assegnazione del forging PoCX **implementato** utilizzando un'architettura basata esclusivamente su OP_RETURN. Il sistema consente ai proprietari dei plot di delegare i diritti di forging a indirizzi separati attraverso transazioni on-chain, con piena sicurezza nelle riorganizzazioni e operazioni atomiche sul database.

**Stato:** Completamente implementato e operativo

## Filosofia di progettazione fondamentale

**Principio chiave:** Le assegnazioni sono permessi, non asset

- Nessun UTXO speciale da tracciare o spendere
- Lo stato delle assegnazioni è memorizzato separatamente dal set UTXO
- La proprietà è dimostrata dalla firma della transazione, non dalla spesa di UTXO
- Tracciamento completo dello storico per un audit trail completo
- Aggiornamenti atomici del database attraverso scritture batch LevelDB

## Struttura delle transazioni

### Formato della transazione di assegnazione

```
Input:
  Almeno un input deve spendere un output P2WPKH dell'indirizzo del plot,
  firmato con SIGHASH_ALL semplice (dimostra proprietà + paga fee).
  Il wallet posiziona questo input per primo; ulteriori input possono coprire le fee.

Output:
  [0]: OP_RETURN (marcatore POCX + indirizzo plot + indirizzo forging)
       Formato: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Dimensione: 46 byte totali (1 byte OP_RETURN + 1 byte lunghezza + 44 byte dati)
       Valore: 0 BTC (non spendibile, non aggiunto al set UTXO)

  [1]: Resto all'utente (opzionale, P2WPKH standard)
```

**Implementazione:** `src/pocx/assignments/opcodes.cpp`

### Formato della transazione di revoca

```
Input:
  Almeno un input deve spendere un output P2WPKH dell'indirizzo del plot,
  firmato con SIGHASH_ALL semplice (dimostra proprietà + paga fee).
  Il wallet posiziona questo input per primo; ulteriori input possono coprire le fee.

Output:
  [0]: OP_RETURN (marcatore XCOP + indirizzo plot)
       Formato: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Dimensione: 26 byte totali (1 byte OP_RETURN + 1 byte lunghezza + 24 byte dati)
       Valore: 0 BTC (non spendibile, non aggiunto al set UTXO)

  [1]: Resto all'utente (opzionale, P2WPKH standard)
```

**Implementazione:** `src/pocx/assignments/opcodes.cpp`

### Marcatori

- **Marcatore di assegnazione:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Marcatore di revoca:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementazione:** `src/pocx/assignments/opcodes.cpp`

### Caratteristiche chiave delle transazioni

- Transazioni Bitcoin standard (nessuna modifica al protocollo)
- Gli output OP_RETURN sono dimostrabilmente non spendibili (mai aggiunti al set UTXO)
- La proprietà del plot è dimostrata da una firma SIGHASH_ALL su un qualsiasi input che spende dall'indirizzo del plot
- Basso costo (~200 byte, tipicamente <0,0001 BTC di fee)
- Il wallet seleziona automaticamente l'UTXO più grande dall'indirizzo del plot per dimostrare la proprietà

## Architettura del database

### Struttura di memorizzazione

Tutti i dati delle assegnazioni sono memorizzati nello stesso database LevelDB del set UTXO (`chainstate/`), ma con prefissi di chiave separati:

```
chainstate/ LevelDB:
├─ Set UTXO (Bitcoin Core standard)
│  └─ prefisso 'C': COutPoint → Coin
│
└─ Stato delle assegnazioni (aggiunte PoCX)
   └─ prefisso 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Storico completo: tutte le assegnazioni per plot nel tempo
```

**Implementazione:** `src/txdb.cpp`

### Struttura ForgingAssignment

```cpp
struct ForgingAssignment {
    // Identità
    std::array<uint8_t, 20> plotAddress;      // Proprietario del plot (hash P2WPKH da 20 byte)
    std::array<uint8_t, 20> forgingAddress;   // Titolare dei diritti di forging (hash P2WPKH da 20 byte)

    // Ciclo di vita dell'assegnazione
    uint256 assignment_txid;                   // Transazione che ha creato l'assegnazione
    int assignment_height;                     // Altezza del blocco di creazione
    int assignment_effective_height;           // Quando diventa attiva (altezza + ritardo)

    // Ciclo di vita della revoca
    bool revoked;                              // È stata revocata?
    uint256 revocation_txid;                   // Transazione che l'ha revocata
    int revocation_height;                     // Altezza del blocco di revoca
    int revocation_effective_height;           // Quando la revoca è effettiva (altezza + ritardo)

    // Metodi di interrogazione dello stato
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementazione:** `src/coins.h`

### Stati delle assegnazioni

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nessuna assegnazione esiste
    ASSIGNING = 1,   // Assegnazione creata, in attesa del ritardo di attivazione
    ASSIGNED = 2,    // Assegnazione attiva, forging permesso
    REVOKING = 3,    // Revocata, ma ancora attiva durante il periodo di ritardo
    REVOKED = 4      // Completamente revocata, non più attiva
};
```

**Implementazione:** `src/coins.h`

### Chiavi del database

```cpp
// Chiave storico: memorizza il record completo dell'assegnazione
// Formato chiave: (prefisso, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Indirizzo del plot (20 byte)
    int assignment_height;                // Altezza per ottimizzazione dell'ordinamento
    uint256 assignment_txid;              // ID della transazione
};
```

**Implementazione:** `src/txdb.cpp`

### Tracciamento dello storico

- Ogni assegnazione viene memorizzata permanentemente (mai cancellata a meno di riorganizzazione)
- Multiple assegnazioni per plot tracciate nel tempo
- Consente audit trail completo e interrogazioni dello stato storico
- Le assegnazioni revocate rimangono nel database con `revoked=true`

## Elaborazione dei blocchi

### Integrazione in ConnectBlock

Gli OP_RETURN di assegnazione e revoca sono elaborati durante la connessione del blocco in `validation.cpp`:

```cpp
// Posizione: Dopo la validazione degli script, prima di UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Analizzare i dati OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verificare la proprietà (tx deve essere firmata dal proprietario del plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Controllare lo stato del plot (deve essere UNASSIGNED o REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Al massimo un'assegnazione per plot per blocco
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Creare nuova assegnazione
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Memorizzare dati di undo
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Analizzare i dati OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verificare la proprietà
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Ottenere l'assegnazione corrente - deve essere in stato ASSIGNED per revocare
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Al massimo una revoca per plot per blocco, e nessuna per un
            // plot assegnato nello stesso blocco
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Memorizzare vecchio stato per undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Contrassegnare come revocata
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

// UpdateCoins procede normalmente (salta automaticamente gli output OP_RETURN)
```

**Implementazione:** `src/validation.cpp:ConnectBlock()`

### Verifica della proprietà

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Verificare che almeno un input sia firmato dal proprietario del plot con SIGHASH_ALL semplice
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
            // Il witness P2WPKH è <signature> <pubkey>; l'ultimo byte della firma
            // è il tipo di hash. La validazione degli script verifica la firma stessa.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Solo `SIGHASH_ALL` semplice autorizza il marcatore: `NONE` e `SINGLE` non vincolano l'output OP_RETURN, e `ALL|ANYONECANPAY` è escluso come regola volutamente più restrittiva.

**Implementazione:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Ritardi di attivazione

Le assegnazioni e le revoche hanno ritardi di attivazione configurabili per prevenire attacchi di riorganizzazione:

```cpp
// Parametri di consenso (configurabili per rete)
// Valori mainnet/testnet (tempo di blocco di 2 minuti); regtest usa 4 e 8
consensus.nForgingAssignmentDelay = 30;    // Ritardo di attivazione dell'assegnazione (~1 ora)
consensus.nForgingRevocationDelay = 720;   // Ritardo di attivazione della revoca (~1 giorno)
```

**Transizioni di stato:**
- Assegnazione: `UNASSIGNED → ASSIGNING (ritardo) → ASSIGNED`
- Revoca: `ASSIGNED → REVOKING (ritardo) → REVOKED`

**Implementazione:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Validazione della mempool

Le transazioni di assegnazione e revoca sono validate all'accettazione nella mempool per rifiutare transazioni non valide prima della propagazione nella rete.

### Controlli a livello di transazione (CheckTransaction)

Eseguiti in `src/consensus/tx_check.cpp` senza accesso allo stato della catena:

1. **Massimo un OP_RETURN POCX:** La transazione non può contenere multipli marcatori POCX/XCOP

**Implementazione:** `src/consensus/tx_check.cpp`

### Controlli di accettazione nella mempool (PreChecks)

Eseguiti in `src/validation.cpp` con accesso completo allo stato della catena e della mempool:

#### Validazione delle assegnazioni

1. **Proprietà del plot:** La transazione deve essere firmata dal proprietario del plot (SIGHASH_ALL semplice)
2. **Stato del plot:** Il plot deve essere UNASSIGNED (0) o REVOKED (4)
3. **Conflitti nella mempool:** Nessun'altra assegnazione per questo plot nella mempool (`assignment-conflict`), a meno che questa transazione non la sostituisca tramite RBF

#### Validazione delle revoche

1. **Proprietà del plot:** La transazione deve essere firmata dal proprietario del plot (SIGHASH_ALL semplice)
2. **Assegnazione attiva:** Il plot deve essere nello stato ASSIGNED (2) solamente
3. **Conflitti nella mempool:** Nessun'altra revoca per questo plot nella mempool (`revocation-conflict`), a meno che questa transazione non la sostituisca tramite RBF

Le transazioni di assegnazione e revoca create dal wallet segnalano RBF, quindi una transazione bloccata può essere sbloccata aumentandone la fee. I package sono controllati allo stesso modo: due transazioni nello stesso package non possono riguardare lo stesso plot (`package-assignment-conflict`).

**Implementazione:** `src/validation.cpp:PreChecks()`

### Espulsione dalla mempool

Dopo la connessione di un blocco o il completamento di una riorganizzazione, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` espelle le transazioni di assegnazione e revoca che lo stato del plot non consente più all'altezza successiva (ad esempio, una seconda assegnazione per un plot appena assegnato nel blocco).

**Implementazione:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Flusso di validazione

```
Broadcast della transazione
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Massimo un OP_RETURN POCX
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Verifica proprietà del plot
  ✓ Controlla stato dell'assegnazione
  ✓ Controlla conflitti nella mempool
       ↓
   Valida → Accetta nella mempool
   Non valida → Rifiuta (non propagare)
       ↓
Mining del blocco
       ↓
ConnectBlock() [validation.cpp]
  ✓ Ri-valida tutti i controlli (difesa in profondità)
  ✓ Applica modifiche di stato
  ✓ Registra info di undo
```

### Difesa in profondità

Tutti i controlli di validazione della mempool sono ri-eseguiti durante `ConnectBlock()` per proteggere da:
- Attacchi di bypass della mempool
- Blocchi non validi da miner malevoli
- Casi limite durante scenari di riorganizzazione

La validazione dei blocchi rimane autorevole per il consenso.

## Aggiornamenti atomici del database

### Architettura a tre livelli

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Cache in memoria)    │  ← Modifiche delle assegnazioni tracciate in memoria
│   - Coins: cacheCoins                   │
│   - Assegnazioni: pendingAssignments    │
│   - Tracciamento dirty: dirtyPlots      │
│   - Cancellazioni: deletedAssignments   │
│   - Tracciamento memoria: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Livello database)       │  ← Singola scrittura atomica
│   - BatchWrite(): UTXO + Assegnazioni   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Storage su disco)            │  ← Garanzie ACID
│   - Transazione atomica                 │
└─────────────────────────────────────────┘
```

### Processo di flush

Quando viene chiamato `view.Flush()` durante la connessione del blocco:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Raccogliere le righe di assegnazione di tutti i plot dirty
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Una sola chiamata consegna coin, scritture delle assegnazioni e tombstone alla vista base
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite lancia un'eccezione in caso di errore, quindi arrivare qui significa che la scrittura è stata confermata
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementazione:** `src/coins.cpp:Flush()`

### Scrittura batch nel database

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Marcare stato di transizione
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Scrivere tutte le modifiche coin (i flush di grandi dimensioni sono suddivisi in più batch)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Aggiungere le modifiche delle assegnazioni al batch finale
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Marcare stato consistente
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (lancia un'eccezione in caso di errore)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // insieme di chiavi di riga (plot, height, txid)
{
    // Scrivere le righe dello storico, saltando quelle che stanno per essere cancellate
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Cancellare le righe con tombstone; ogni tombstone identifica la propria riga fisica
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementazione:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Garanzie di atomicità

- Le scritture e le cancellazioni delle assegnazioni confluiscono nel batch finale dei coin e vengono confermate atomicamente insieme al marcatore `DB_BEST_BLOCK`
- Coin e assegnazioni non vengono mai scritti in operazioni separate
- Se un flush viene interrotto, il recupero da crash `DB_HEAD_BLOCKS` di Bitcoin Core riproduce i blocchi interessati, ricostruendo sia i coin sia le assegnazioni dai dati dei blocchi (`ApplyAssignmentEffectsForReplay` in `src/pocx/assignments/replay.cpp`)

## Gestione delle riorganizzazioni

### Struttura dei dati di undo

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Assegnazione aggiunta (cancellare in undo)
        MODIFIED = 1,   // Assegnazione modificata (ripristinare in undo)
        REVOKED = 2     // Assegnazione revocata (annullare revoca in undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Stato completo prima della modifica
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Dati undo UTXO
    std::vector<ForgingUndo> vforgingundo;  // Dati undo assegnazioni
};
```

**Implementazione:** `src/undo.h`

### Processo DisconnectBlock

Quando un blocco viene disconnesso durante una riorganizzazione:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... disconnessione UTXO standard ...

    // Leggere dati undo dal disco
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Annullare modifiche assegnazioni (elaborare in ordine inverso)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Assegnazione aggiunta - rimuoverla
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Assegnazione revocata - ripristinare stato non revocato
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Assegnazione modificata - ripristinare stato precedente
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementazione:** `src/validation.cpp:DisconnectBlock()`

### Gestione della cache durante le riorganizzazioni

```cpp
class CCoinsViewCache {
private:
    // Cache delle assegnazioni
    mutable PendingAssignmentsMap pendingAssignments;      // plot → righe di assegnazione pendenti
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Traccia plot modificati
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstone: righe (plot, height, txid) da cancellare al flush
    mutable size_t cachedAssignmentsUsage{0};              // Tracciamento memoria

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Annullare un tombstone per la stessa riga fisica (tx nuovamente inclusa alla stessa altezza)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Rimuovere la riga da pendingAssignments, se presente
        // 2. Applicare un tombstone, tramite la chiave fisica, a ogni riga già scritta con questo txid
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Registrare un avviso nel log se l'assegnazione non è stata trovata in nessuno dei due posti
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Sostituire sul posto una riga pendente esistente per questo txid (mantiene una
        // sola riga per plot e txid); aggiungere in coda solo se non ne esiste alcuna
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementazione:** `src/coins.cpp`

## Interfaccia RPC

### Comandi del nodo (nessun wallet richiesto)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Restituisce lo stato confermato dell'assegnazione per un indirizzo di plot, al tip corrente o all'altezza opzionale `height`:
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

- Un'assegnazione revocata riporta inoltre `revocation_txid`, `revocation_height` e `revocation_effective_height`
- Un plot senza assegnazione restituisce `has_assignment: false`, `state: "UNASSIGNED"` e un `forging_address` vuoto
- Quando `height` è omesso e la mempool contiene un'assegnazione o una revoca non confermata per il plot, viene aggiunto un oggetto `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` solo per le assegnazioni). Tutti gli altri campi restano la vista confermata.

**Implementazione:** `src/pocx/rpc/assignments.cpp`

### Comandi del wallet (wallet richiesto)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Crea una transazione di assegnazione:
- Seleziona automaticamente l'UTXO più grande dall'indirizzo del plot per dimostrare la proprietà
- Costruisce la transazione con OP_RETURN + output di resto (il resto viene omesso se sarebbe dust)
- Firma con la chiave del proprietario del plot
- Trasmette alla rete

Restituisce `txid`, `hex`, `plot_address` e `forging_address`. Il parametro opzionale `fee_rate` è espresso in BTCX/kvB.

**Implementazione:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Crea una transazione di revoca:
- Seleziona automaticamente l'UTXO più grande dall'indirizzo del plot per dimostrare la proprietà
- Costruisce la transazione con OP_RETURN + output di resto (il resto viene omesso se sarebbe dust)
- Firma con la chiave del proprietario del plot
- Trasmette alla rete

Restituisce `txid`, `hex` e `plot_address`.

**Implementazione:** `src/pocx/rpc/assignments_wallet.cpp`

#### Transazioni rifiutate

Se la mempool locale non accetta la transazione (ad esempio `plot-not-available-for-assignment`, `cannot-revoke-inactive` o un conflitto nella mempool), entrambi i comandi falliscono con `RPC_TRANSACTION_REJECTED` e il wallet abbandona la transazione, così che i suoi input tornino spendibili e la transazione non venga reinviata in seguito. Con `-walletbroadcast=0` la transazione viene soltanto registrata nel wallet e non viene eseguito alcun controllo.

### Creazione di transazioni dal wallet

Il processo di creazione delle transazioni dal wallet:

```cpp
1. Analizzare e validare gli indirizzi (devono essere P2WPKH bech32)
2. Costruire l'output OP_RETURN
3. Determinare il fee rate; vengono usati solo coin confermati
4. Iniziare con l'UTXO più grande dall'indirizzo del plot (dimostra proprietà)
5. Aggiungere ulteriori input del plot, poi altri input del wallet, fino a coprire la fee
6. Aggiungere un output di resto, oppure nessun resto se questo sarebbe dust
7. Firmare una sola volta con SIGHASH_ALL
8. L'RPC conferma (commit) e trasmette la transazione
```

**Intuizione chiave:** Il wallet deve spendere dall'indirizzo del plot per dimostrare la proprietà, quindi forza automaticamente la selezione di coin da quell'indirizzo.

**Implementazione:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Struttura dei file

### File di implementazione core

```
src/
├── coins.h                        # Struttura ForgingAssignment, metodi CCoinsViewCache [710 righe]
├── coins.cpp                      # Gestione cache, scritture batch [603 righe]
│
├── txdb.h                         # Metodi assegnazioni CCoinsViewDB [90 righe]
├── txdb.cpp                       # Lettura/scrittura database [349 righe]
│
├── undo.h                         # Struttura ForgingUndo per riorganizzazioni
│
├── validation.cpp                 # Integrazione ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Formato OP_RETURN, parsing, verifica
    │   ├── opcodes.cpp            # [259 righe] Definizioni marcatori, operazioni OP_RETURN, controllo proprietà
    │   ├── assignment_state.h     # Helper GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Funzioni interrogazione stato assegnazioni
    │   ├── replay.h               # Reorg/replay degli effetti delle assegnazioni
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (percorso reorg)
    │   ├── transactions.h         # API creazione transazioni wallet
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Comandi RPC nodo (senza wallet)
    │   ├── assignments.cpp        # RPC get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Comandi RPC wallet
    │   └── assignments_wallet.cpp # RPC create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, base target genesis, schedule di compressione
```

> **Nota:** Le costanti di ritardo delle assegnazioni `nForgingAssignmentDelay` / `nForgingRevocationDelay` risiedono in `Consensus::Params` di Bitcoin Core (`src/consensus/params.h`) e sono impostate per rete in `src/kernel/chainparams.cpp` — non in `pocx/consensus/params.h`.

## Caratteristiche delle prestazioni

### Operazioni database

- **Ottenere assegnazione corrente:** O(n) - scansione di tutte le assegnazioni per l'indirizzo del plot per trovare la più recente
- **Ottenere storico assegnazioni:** O(n) - iterare tutte le assegnazioni per il plot
- **Creare assegnazione:** O(1) - singolo inserimento
- **Revocare assegnazione:** O(1) - singolo aggiornamento
- **Riorganizzazione (per assegnazione):** O(1) - applicazione diretta dei dati di undo

Dove n = numero di assegnazioni per un plot (tipicamente piccolo, < 10)

### Utilizzo memoria

- **Per assegnazione:** ~160 byte (struct ForgingAssignment)
- **Overhead cache:** Overhead hash map per tracciamento dirty
- **Blocco tipico:** <10 assegnazioni = <2 KB memoria

### Utilizzo disco

- **Per assegnazione:** ~200 byte su disco (con overhead LevelDB)
- **10000 assegnazioni:** ~2 MB spazio disco
- **Trascurabile rispetto al set UTXO:** <0,001% del tipico chainstate

## Limitazioni attuali e lavoro futuro

### Pruning dello storico assegnazioni

**Attuale:** Tutte le assegnazioni memorizzate indefinitamente

**Impatto:** ~200 byte per assegnazione per sempre

**Futuro:** Pruning opzionale delle assegnazioni completamente revocate più vecchie di N blocchi

**Nota:** Improbabile che sia necessario - anche 1 milione di assegnazioni = 200 MB

## Stato dei test

### Test implementati

- Parsing e validazione OP_RETURN
- Verifica della proprietà
- Creazione assegnazioni in ConnectBlock
- Revoca in ConnectBlock
- Gestione riorganizzazioni in DisconnectBlock
- Operazioni lettura/scrittura database
- Transizioni di stato (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
- Comandi RPC (get_assignment, create_assignment, revoke_assignment)
- Creazione transazioni wallet

### Aree di copertura dei test

- Test unitari: `src/pocx/test/pocx_*_tests.cpp`
- Test di integrazione: `test/pocx/functional/feature_pocx_*.py`

## Regole di consenso

### Regole di creazione assegnazioni

1. **Proprietà:** La transazione deve essere firmata dal proprietario del plot (input P2WPKH dall'indirizzo del plot, SIGHASH_ALL semplice)
2. **Stato:** Il plot deve essere nello stato UNASSIGNED o REVOKED
3. **Formato:** OP_RETURN valido con marcatore POCX + 2 indirizzi da 20 byte
4. **Unicità:** Una sola assegnazione attiva per plot alla volta, e al massimo un'assegnazione per plot per blocco

### Regole di revoca

1. **Proprietà:** La transazione deve essere firmata dal proprietario del plot (input P2WPKH dall'indirizzo del plot, SIGHASH_ALL semplice)
2. **Stato:** Il plot deve essere nello stato ASSIGNED (non ASSIGNING, REVOKING o REVOKED)
3. **Formato:** OP_RETURN valido con marcatore XCOP + indirizzo da 20 byte
4. **Unicità:** Al massimo una revoca per plot per blocco, e nessuna per un plot assegnato nello stesso blocco

### Regole di attivazione

- **Attivazione assegnazione:** `assignment_height + nForgingAssignmentDelay`
- **Attivazione revoca:** `revocation_height + nForgingRevocationDelay`
- **Ritardi:** Configurabili per rete (mainnet/testnet: 30 blocchi ≈ 1 ora per le assegnazioni, 720 blocchi ≈ 1 giorno per le revoche; regtest: 4 e 8)

### Validazione dei blocchi

- Assegnazione/revoca non valida → blocco rifiutato (fallimento del consenso)
- Gli output OP_RETURN sono automaticamente esclusi dal set UTXO (comportamento standard di Bitcoin)
- L'elaborazione delle assegnazioni avviene prima degli aggiornamenti UTXO in ConnectBlock

## Conclusione

Il sistema di assegnazione del forging PoCX come implementato fornisce:

- **Semplicità:** Transazioni Bitcoin standard, nessun UTXO speciale
- **Economicità:** Nessun requisito dust, solo fee di transazione
- **Sicurezza nelle riorganizzazioni:** Dati di undo completi ripristinano lo stato corretto
- **Aggiornamenti atomici:** Consistenza del database attraverso batch LevelDB
- **Storico completo:** Audit trail completo di tutte le assegnazioni nel tempo
- **Architettura pulita:** Modifiche minime a Bitcoin Core, codice PoCX isolato
- **Pronto per la produzione:** Completamente implementato, testato e operativo

### Qualità dell'implementazione

- **Organizzazione del codice:** Eccellente - separazione netta tra Bitcoin Core e PoCX
- **Gestione errori:** Validazione completa del consenso
- **Documentazione:** Commenti nel codice e struttura ben documentati
- **Test:** Funzionalità core testata, integrazione verificata

### Decisioni di design chiave validate

1. Approccio solo OP_RETURN (vs basato su UTXO)
2. Storage separato nel database (vs Coin extraData)
3. Tracciamento dello storico completo (vs solo corrente)
4. Proprietà per firma (vs spesa UTXO)
5. Ritardi di attivazione (prevengono attacchi di riorganizzazione)

Il sistema raggiunge con successo tutti gli obiettivi architetturali con un'implementazione pulita e manutenibile.

---

[← Precedente: Consenso e mining](3-consensus-and-mining.md) | [Indice](index.md) | [Successivo: Sincronizzazione temporale →](5-timing-security.md)
