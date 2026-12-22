[← Anterior: Consens și minerit](3-consensus-and-mining.md) | [📘 Cuprins](index.md) | [Următorul: Sincronizare temporală →](5-timing-security.md)

---

# Capitolul 4: Sistemul de atribuire a forjării PoCX

## Rezumat executiv

Acest document descrie sistemul de atribuire a forjării PoCX **implementat**, folosind o arhitectură bazată exclusiv pe OP_RETURN. Sistemul permite proprietarilor de plot-uri să delege drepturile de forjare către adrese separate prin tranzacții on-chain, cu siguranță completă la reorganizări și operațiuni atomice pe baza de date.

**Stare:** ✅ Complet implementat și operațional

## Filosofia de design de bază

**Principiu cheie:** Atribuirile sunt permisiuni, nu active

- Fără UTXO-uri speciale de urmărit sau cheltuit
- Starea atribuirii stocată separat de setul UTXO
- Proprietatea demonstrată prin semnătura tranzacției, nu prin cheltuirea UTXO
- Urmărirea completă a istoricului pentru pistă de audit completă
- Actualizări atomice ale bazei de date prin scrieri batch LevelDB

## Structura tranzacțiilor

### Formatul tranzacției de atribuire

```
Intrări:
  Cel puțin o intrare trebuie să cheltuiască o ieșire P2WPKH a adresei plot-ului,
  semnată cu SIGHASH_ALL simplu (demonstrează proprietatea + plătește taxe).
  Portofelul plasează această intrare prima; alte intrări pot acoperi taxele.

Ieșiri:
  [0]: OP_RETURN (marker POCX + adresă plot + adresă forjare)
       Format: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Dimensiune: 46 octeți total (1 octet OP_RETURN + 1 octet lungime + 44 octeți date)
       Valoare: 0 BTC (necheltuibilă, nu se adaugă în setul UTXO)

  [1]: Rest returnat utilizatorului (opțional, P2WPKH standard)
```

**Implementare:** `src/pocx/assignments/opcodes.cpp`

### Formatul tranzacției de revocare

```
Intrări:
  Cel puțin o intrare trebuie să cheltuiască o ieșire P2WPKH a adresei plot-ului,
  semnată cu SIGHASH_ALL simplu (demonstrează proprietatea + plătește taxe).
  Portofelul plasează această intrare prima; alte intrări pot acoperi taxele.

Ieșiri:
  [0]: OP_RETURN (marker XCOP + adresă plot)
       Format: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Dimensiune: 26 octeți total (1 octet OP_RETURN + 1 octet lungime + 24 octeți date)
       Valoare: 0 BTC (necheltuibilă, nu se adaugă în setul UTXO)

  [1]: Rest returnat utilizatorului (opțional, P2WPKH standard)
```

**Implementare:** `src/pocx/assignments/opcodes.cpp`

### Markeri

- **Marker atribuire:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Marker revocare:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementare:** `src/pocx/assignments/opcodes.cpp`

### Caracteristici cheie ale tranzacțiilor

- Tranzacții Bitcoin standard (fără modificări de protocol)
- Ieșirile OP_RETURN sunt demonstrabil necheltuibile (niciodată adăugate în setul UTXO)
- Proprietatea plot-ului demonstrată printr-o semnătură SIGHASH_ALL pe orice intrare care cheltuiește de la adresa plot-ului
- Cost scăzut (~200 octeți, de obicei <0,0001 BTC taxă)
- Portofelul selectează automat cel mai mare UTXO de la adresa plot-ului pentru a demonstra proprietatea

## Arhitectura bazei de date

### Structura de stocare

Toate datele de atribuire sunt stocate în aceeași bază de date LevelDB ca setul UTXO (`chainstate/`), dar cu prefixe de cheie separate:

```
chainstate/ LevelDB:
├─ Set UTXO (standard Bitcoin Core)
│  └─ prefix 'C': COutPoint → Coin
│
└─ Stare atribuiri (adăugiri PoCX)
   └─ prefix 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Istoric complet: toate atribuirile per plot în timp
```

**Implementare:** `src/txdb.cpp`

### Structura ForgingAssignment

```cpp
struct ForgingAssignment {
    // Identitate
    std::array<uint8_t, 20> plotAddress;      // Proprietar plot (hash P2WPKH de 20 octeți)
    std::array<uint8_t, 20> forgingAddress;   // Deținător drepturi forjare (hash P2WPKH de 20 octeți)

    // Ciclul de viață al atribuirii
    uint256 assignment_txid;                   // Tranzacția care a creat atribuirea
    int assignment_height;                     // Înălțimea blocului la creare
    int assignment_effective_height;           // Când devine activă (înălțime + întârziere)

    // Ciclul de viață al revocării
    bool revoked;                              // A fost aceasta revocată?
    uint256 revocation_txid;                   // Tranzacția care a revocat-o
    int revocation_height;                     // Înălțimea blocului la revocare
    int revocation_effective_height;           // Când revocarea devine efectivă (înălțime + întârziere)

    // Metode de interogare a stării
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementare:** `src/coins.h`

### Stările atribuirilor

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nu există atribuire
    ASSIGNING = 1,   // Atribuire creată, așteaptă întârzierea de activare
    ASSIGNED = 2,    // Atribuire activă, forjarea permisă
    REVOKING = 3,    // Revocată, dar încă activă în perioada de întârziere
    REVOKED = 4      // Complet revocată, nu mai este activă
};
```

**Implementare:** `src/coins.h`

### Chei bază de date

```cpp
// Cheie istoric: stochează înregistrarea completă a atribuirii
// Format cheie: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Adresa plot (20 octeți)
    int assignment_height;                // Înălțime pentru optimizarea sortării
    uint256 assignment_txid;              // ID tranzacție
};
```

**Implementare:** `src/txdb.cpp`

### Urmărirea istoricului

- Fiecare atribuire stocată permanent (niciodată ștearsă decât în caz de reorganizare)
- Mai multe atribuiri per plot urmărite în timp
- Permite pistă de audit completă și interogări istorice ale stării
- Atribuirile revocate rămân în baza de date cu `revoked=true`

## Procesarea blocurilor

### Integrarea ConnectBlock

OP_RETURN-urile de atribuire și revocare sunt procesate în timpul conectării blocului în `validation.cpp`:

```cpp
// Locație: După validarea scripturilor, înainte de UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parsează datele OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verifică proprietatea (tx trebuie semnat de proprietarul plot-ului)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Verifică starea plot-ului (trebuie să fie UNASSIGNED sau REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Cel mult o atribuire per plot per bloc
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Creează atribuire nouă
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Stochează date de anulare
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parsează datele OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verifică proprietatea
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Obține atribuirea curentă - trebuie să fie în starea ASSIGNED pentru revocare
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Cel mult o revocare per plot per bloc și niciuna pentru un
            // plot atribuit în același bloc
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Stochează starea veche pentru anulare
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Marchează ca revocat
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

// UpdateCoins continuă normal (sare automat peste ieșirile OP_RETURN)
```

**Implementare:** `src/validation.cpp:ConnectBlock()`

### Verificarea proprietății

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Verifică că cel puțin o intrare este semnată de proprietarul plot-ului cu SIGHASH_ALL simplu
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
            // Witness-ul P2WPKH este <signature> <pubkey>; ultimul octet al
            // semnăturii este tipul de hash. Validarea scripturilor verifică semnătura însăși.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Doar `SIGHASH_ALL` simplu autorizează markerul: `NONE` și `SINGLE` nu angajează ieșirea OP_RETURN, iar `ALL|ANYONECANPAY` este exclus ca regulă deliberat mai strictă.

**Implementare:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Întârzieri de activare

Atribuirile și revocările au întârzieri de activare configurabile pentru a preveni atacurile de reorganizare:

```cpp
// Parametri de consens (configurabili per rețea)
// Valori mainnet/testnet (timp de bloc de 2 minute); regtest folosește 4 și 8
consensus.nForgingAssignmentDelay = 30;    // Întârziere activare atribuire (~1 oră)
consensus.nForgingRevocationDelay = 720;   // Întârziere activare revocare (~1 zi)
```

**Tranziții de stare:**
- Atribuire: `UNASSIGNED → ASSIGNING (întârziere) → ASSIGNED`
- Revocare: `ASSIGNED → REVOKING (întârziere) → REVOKED`

**Implementare:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Validarea mempool

Tranzacțiile de atribuire și revocare sunt validate la acceptarea în mempool pentru a respinge tranzacțiile invalide înainte de propagarea în rețea.

### Verificări la nivel de tranzacție (CheckTransaction)

Efectuate în `src/consensus/tx_check.cpp` fără acces la starea lanțului:

1. **Maximum un OP_RETURN POCX:** Tranzacția nu poate conține multiple markere POCX/XCOP

**Implementare:** `src/consensus/tx_check.cpp`

### Verificări de acceptare mempool (PreChecks)

Efectuate în `src/validation.cpp` cu acces complet la starea lanțului și mempool:

#### Validarea atribuirii

1. **Proprietatea plot-ului:** Tranzacția trebuie semnată de proprietarul plot-ului (SIGHASH_ALL simplu)
2. **Starea plot-ului:** Plot-ul trebuie să fie UNASSIGNED (0) sau REVOKED (4)
3. **Conflicte mempool:** Nicio altă atribuire pentru acest plot în mempool (`assignment-conflict`), cu excepția cazului în care această tranzacție o înlocuiește prin RBF

#### Validarea revocării

1. **Proprietatea plot-ului:** Tranzacția trebuie semnată de proprietarul plot-ului (SIGHASH_ALL simplu)
2. **Atribuire activă:** Plot-ul trebuie să fie doar în starea ASSIGNED (2)
3. **Conflicte mempool:** Nicio altă revocare pentru acest plot în mempool (`revocation-conflict`), cu excepția cazului în care această tranzacție o înlocuiește prin RBF

Tranzacțiile de atribuire și revocare construite de portofel semnalizează RBF, astfel încât taxa uneia blocate poate fi majorată. Pachetele sunt verificate în același mod: două tranzacții din același pachet nu pot viza același plot (`package-assignment-conflict`).

**Implementare:** `src/validation.cpp:PreChecks()`

### Evacuarea din mempool

După ce un bloc este conectat sau o reorganizare se încheie, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` elimină tranzacțiile de atribuire și revocare pe care starea plot-ului nu le mai permite la înălțimea următoare (de exemplu, o a doua atribuire pentru un plot care tocmai a fost atribuit în bloc).

**Implementare:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Fluxul de validare

```
Difuzare tranzacție
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Maximum un OP_RETURN POCX
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Verifică proprietatea plot-ului
  ✓ Verifică starea atribuirii
  ✓ Verifică conflictele mempool
       ↓
   Valid → Acceptă în mempool
   Invalid → Respinge (nu propaga)
       ↓
Minerit bloc
       ↓
ConnectBlock() [validation.cpp]
  ✓ Re-validează toate verificările (apărare în profunzime)
  ✓ Aplică modificările de stare
  ✓ Înregistrează info de anulare
```

### Apărare în profunzime

Toate verificările de validare mempool sunt re-executate în timpul `ConnectBlock()` pentru a proteja împotriva:
- Atacurilor de ocolire mempool
- Blocurilor invalide de la mineri rău intenționați
- Cazurilor marginale în timpul scenariilor de reorganizare

Validarea blocului rămâne autoritativă pentru consens.

## Actualizări atomice ale bazei de date

### Arhitectură pe trei niveluri

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Cache în memorie)    │  ← Modificările atribuirilor urmărite în memorie
│   - Coins: cacheCoins                   │
│   - Atribuiri: pendingAssignments       │
│   - Urmărire dirty: dirtyPlots          │
│   - Ștergeri: deletedAssignments        │
│   - Urmărire memorie: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Strat bază de date)     │  ← O singură scriere atomică
│   - BatchWrite(): UTXO + Atribuiri      │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Stocare pe disc)             │  ← Garanții ACID
│   - Tranzacție atomică                  │
└─────────────────────────────────────────┘
```

### Procesul de Flush

Când `view.Flush()` este apelat în timpul conectării blocului:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Colectează rândurile de atribuire ale tuturor plot-urilor dirty
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Un singur apel predă vederii de bază coin-urile, scrierile de atribuiri și tombstone-urile
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite aruncă o excepție la eșec, deci ajungerea aici înseamnă că scrierea a fost comisă
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementare:** `src/coins.cpp:Flush()`

### Scrierea batch în baza de date

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Marchează starea de tranziție
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Scrie toate modificările coin (flush-urile mari sunt împărțite în mai multe batch-uri)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Adaugă modificările atribuirilor în batch-ul final
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Marchează starea consistentă
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (aruncă o excepție la eșec)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // set de chei de rând (plot, height, txid)
{
    // Scrie rândurile de istoric, sărind peste rândurile care urmează să fie șterse
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Șterge rândurile marcate cu tombstone; fiecare tombstone își numește rândul fizic
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementare:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Garanții de atomicitate

- Scrierile și ștergerile de atribuiri intră în batch-ul final de coin-uri și sunt comise atomic împreună cu markerul `DB_BEST_BLOCK`
- Coin-urile și atribuirile nu sunt niciodată scrise în operații separate
- Dacă un flush este întrerupt, recuperarea după cădere `DB_HEAD_BLOCKS` a Bitcoin Core reia blocurile afectate, reconstruind atât coin-urile, cât și atribuirile din datele blocurilor (`ApplyAssignmentEffectsForReplay` în `src/pocx/assignments/replay.cpp`)

## Gestionarea reorganizărilor

### Structura datelor de anulare

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Atribuire a fost adăugată (șterge la anulare)
        MODIFIED = 1,   // Atribuire a fost modificată (restaurează la anulare)
        REVOKED = 2     // Atribuire a fost revocată (anulează revocarea la anulare)
    };

    UndoType type;
    ForgingAssignment assignment;  // Starea completă înainte de modificare
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Date de anulare UTXO
    std::vector<ForgingUndo> vforgingundo;  // Date de anulare atribuiri
};
```

**Implementare:** `src/undo.h`

### Procesul DisconnectBlock

Când un bloc este deconectat în timpul unei reorganizări:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... deconectare UTXO standard ...

    // Citește datele de anulare de pe disc
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Anulează modificările atribuirilor (procesează în ordine inversă)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Atribuire a fost adăugată - elimină
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Atribuire a fost revocată - restaurează starea nerevocată
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Atribuire a fost modificată - restaurează starea anterioară
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementare:** `src/validation.cpp:DisconnectBlock()`

### Gestionarea cache-ului în timpul reorganizării

```cpp
class CCoinsViewCache {
private:
    // Cache-uri de atribuiri
    mutable PendingAssignmentsMap pendingAssignments;      // plot → rânduri de atribuire în așteptare
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Urmărește plot-urile modificate
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstone-uri: rânduri (plot, height, txid) de șters la flush
    mutable size_t cachedAssignmentsUsage{0};              // Urmărire memorie

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Anulează un tombstone pentru același rând fizic (tx minată din nou la aceeași înălțime)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Elimină rândul din pendingAssignments dacă este prezent
        // 2. Marchează cu tombstone, prin cheia sa fizică, fiecare rând deja scris cu acest txid
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Înregistrează un avertisment în log dacă atribuirea nu a fost găsită în niciunul dintre locuri
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Înlocuiește pe loc un rând în așteptare existent pentru acest txid (păstrează
        // un singur rând per plot și txid); adaugă la sfârșit doar dacă nu există niciunul
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementare:** `src/coins.cpp`

## Interfața RPC

### Comenzi nod (fără portofel necesar)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Returnează starea confirmată a atribuirii pentru o adresă de plot, la vârful curent sau la `height`-ul opțional:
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

- O atribuire revocată raportează suplimentar `revocation_txid`, `revocation_height` și `revocation_effective_height`
- Un plot fără atribuire returnează `has_assignment: false`, `state: "UNASSIGNED"` și un `forging_address` gol
- Când `height` este omis și mempool-ul conține o atribuire sau o revocare neconfirmată pentru plot, se adaugă un obiect `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` doar pentru atribuiri). Toate celelalte câmpuri rămân vederea confirmată.

**Implementare:** `src/pocx/rpc/assignments.cpp`

### Comenzi portofel (portofel necesar)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Creează o tranzacție de atribuire:
- Selectează automat cel mai mare UTXO de la adresa plot-ului pentru a demonstra proprietatea
- Construiește tranzacția cu OP_RETURN + ieșire rest (restul este omis dacă ar fi praf)
- Semnează cu cheia proprietarului plot-ului
- Difuzează în rețea

Returnează `txid`, `hex`, `plot_address` și `forging_address`. Parametrul opțional `fee_rate` este exprimat în BTCX/kvB.

**Implementare:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Creează o tranzacție de revocare:
- Selectează automat cel mai mare UTXO de la adresa plot-ului pentru a demonstra proprietatea
- Construiește tranzacția cu OP_RETURN + ieșire rest (restul este omis dacă ar fi praf)
- Semnează cu cheia proprietarului plot-ului
- Difuzează în rețea

Returnează `txid`, `hex` și `plot_address`.

**Implementare:** `src/pocx/rpc/assignments_wallet.cpp`

#### Tranzacții respinse

Dacă mempool-ul local nu acceptă tranzacția (de exemplu `plot-not-available-for-assignment`, `cannot-revoke-inactive` sau un conflict în mempool), ambele comenzi eșuează cu `RPC_TRANSACTION_REJECTED`, iar portofelul abandonează tranzacția, astfel încât intrările ei pot fi cheltuite din nou și tranzacția nu este retrimisă ulterior. Cu `-walletbroadcast=0` tranzacția este doar înregistrată în portofel și nu se face nicio verificare.

### Crearea tranzacției de portofel

Procesul de creare a tranzacției de portofel:

```cpp
1. Parsează și validează adresele (trebuie să fie P2WPKH bech32)
2. Construiește ieșirea OP_RETURN
3. Determină rata taxei; sunt folosite doar coin-uri confirmate
4. Începe cu cel mai mare UTXO de la adresa plot-ului (demonstrează proprietatea)
5. Adaugă alte intrări de la adresa plot-ului, apoi alte intrări din portofel, până când taxa este acoperită
6. Adaugă o ieșire de rest sau renunță la rest dacă acesta ar fi praf
7. Semnează o singură dată cu SIGHASH_ALL
8. RPC-ul comite și difuzează tranzacția
```

**Înțelegere cheie:** Portofelul trebuie să cheltuiască de la adresa plot-ului pentru a demonstra proprietatea, deci forțează automat selecția coin-urilor de la acea adresă.

**Implementare:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Structura fișierelor

### Fișiere de implementare de bază

```
src/
├── coins.h                        # Structura ForgingAssignment, metode CCoinsViewCache [710 linii]
├── coins.cpp                      # Gestionare cache, scrieri batch [603 linii]
│
├── txdb.h                         # Metode atribuiri CCoinsViewDB [90 linii]
├── txdb.cpp                       # Citire/scriere bază de date [349 linii]
│
├── undo.h                         # Structura ForgingUndo pentru reorganizări
│
├── validation.cpp                 # Integrare ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Format OP_RETURN, parsare, verificare
    │   ├── opcodes.cpp            # [259 linii] Definiții markere, operații OP_RETURN, verificare proprietate
    │   ├── assignment_state.h     # Helpere GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Funcții de interogare a stării atribuirii
    │   ├── replay.h               # Reorg/replay al efectelor atribuirilor
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (calea de reorg)
    │   ├── transactions.h         # API creare tranzacții portofel
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Comenzi RPC nod (fără portofel)
    │   ├── assignments.cpp        # RPC-uri get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Comenzi RPC portofel
    │   └── assignments_wallet.cpp # RPC-uri create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis base target, planul de compresie
```

> **Notă:** Constantele de întârziere a atribuirilor `nForgingAssignmentDelay` / `nForgingRevocationDelay` se află în `Consensus::Params` din Bitcoin Core (`src/consensus/params.h`) și sunt setate per rețea în `src/kernel/chainparams.cpp` — nu în `pocx/consensus/params.h`.

## Caracteristici de performanță

### Operațiuni bază de date

- **Obține atribuire curentă:** O(n) - scanează toate atribuirile pentru adresa plot-ului pentru a găsi cea mai recentă
- **Obține istoric atribuiri:** O(n) - iterează toate atribuirile pentru plot
- **Creează atribuire:** O(1) - o singură inserare
- **Revocă atribuire:** O(1) - o singură actualizare
- **Reorganizare (per atribuire):** O(1) - aplicare directă a datelor de anulare

Unde n = numărul de atribuiri pentru un plot (de obicei mic, < 10)

### Utilizare memorie

- **Per atribuire:** ~160 octeți (structura ForgingAssignment)
- **Overhead cache:** Overhead hash map pentru urmărirea dirty
- **Bloc tipic:** <10 atribuiri = <2 KB memorie

### Utilizare disc

- **Per atribuire:** ~200 octeți pe disc (cu overhead LevelDB)
- **10000 atribuiri:** ~2 MB spațiu pe disc
- **Neglijabil comparativ cu setul UTXO:** <0,001% din chainstate tipic

## Limitări curente și lucrări viitoare

### Curățarea istoricului atribuirilor

**Curent:** Toate atribuirile stocate pe termen nedefinit

**Impact:** ~200 octeți per atribuire pentru totdeauna

**Viitor:** Curățare opțională a atribuirilor complet revocate mai vechi de N blocuri

**Notă:** Improbabil să fie necesar - chiar și 1 milion de atribuiri = 200 MB

## Starea testării

### Teste implementate

✅ Parsare și validare OP_RETURN
✅ Verificare proprietate
✅ Creare atribuire ConnectBlock
✅ Revocare ConnectBlock
✅ Gestionare reorganizare DisconnectBlock
✅ Operațiuni citire/scriere bază de date
✅ Tranziții de stare (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ Comenzi RPC (get_assignment, create_assignment, revoke_assignment)
✅ Creare tranzacții portofel

### Arii de acoperire teste

- Teste unitare: `src/pocx/test/pocx_*_tests.cpp`
- Teste de integrare: `test/pocx/functional/feature_pocx_*.py`

## Reguli de consens

### Reguli creare atribuire

1. **Proprietate:** Tranzacția trebuie semnată de proprietarul plot-ului (intrare P2WPKH de la adresa plot-ului, SIGHASH_ALL simplu)
2. **Stare:** Plot-ul trebuie să fie în starea UNASSIGNED sau REVOKED
3. **Format:** OP_RETURN valid cu marker POCX + 2× adrese de 20 octeți
4. **Unicitate:** O singură atribuire activă per plot la un moment dat și cel mult o atribuire per plot per bloc

### Reguli revocare

1. **Proprietate:** Tranzacția trebuie semnată de proprietarul plot-ului (intrare P2WPKH de la adresa plot-ului, SIGHASH_ALL simplu)
2. **Stare:** Plot-ul trebuie să fie în starea ASSIGNED (nu ASSIGNING, REVOKING sau REVOKED)
3. **Format:** OP_RETURN valid cu marker XCOP + adresă de 20 octeți
4. **Unicitate:** Cel mult o revocare per plot per bloc și niciuna pentru un plot atribuit în același bloc

### Reguli activare

- **Activare atribuire:** `assignment_height + nForgingAssignmentDelay`
- **Activare revocare:** `revocation_height + nForgingRevocationDelay`
- **Întârzieri:** Configurabile per rețea (mainnet/testnet: 30 blocuri ≈ 1 oră pentru atribuiri, 720 blocuri ≈ 1 zi pentru revocări; regtest: 4 și 8)

### Validarea blocurilor

- Atribuire/revocare invalidă → bloc respins (eșec de consens)
- Ieșirile OP_RETURN excluse automat din setul UTXO (comportament standard Bitcoin)
- Procesarea atribuirilor are loc înainte de actualizările UTXO în ConnectBlock

## Concluzie

Sistemul de atribuire a forjării PoCX așa cum este implementat oferă:

✅ **Simplitate:** Tranzacții Bitcoin standard, fără UTXO-uri speciale
✅ **Cost-eficient:** Fără cerință de praf, doar taxe de tranzacție
✅ **Siguranță la reorganizări:** Date de anulare cuprinzătoare restaurează starea corectă
✅ **Actualizări atomice:** Consistență bază de date prin batch-uri LevelDB
✅ **Istoric complet:** Pistă de audit completă a tuturor atribuirilor în timp
✅ **Arhitectură curată:** Modificări minime Bitcoin Core, cod PoCX izolat
✅ **Gata de producție:** Complet implementat, testat și operațional

### Calitatea implementării

- **Organizare cod:** Excelentă - separare clară între Bitcoin Core și PoCX
- **Gestionare erori:** Validare cuprinzătoare a consensului
- **Documentație:** Comentarii cod și structură bine documentate
- **Testare:** Funcționalitate de bază testată, integrare verificată

### Decizii de design cheie validate

1. ✅ Abordare bazată exclusiv pe OP_RETURN (vs bazată pe UTXO)
2. ✅ Stocare separată în baza de date (vs extraData Coin)
3. ✅ Urmărire istoric complet (vs doar curent)
4. ✅ Proprietate prin semnătură (vs cheltuire UTXO)
5. ✅ Întârzieri de activare (previne atacurile de reorganizare)

Sistemul realizează cu succes toate obiectivele arhitecturale cu o implementare curată și mentenabilă.

---

[← Anterior: Consens și minerit](3-consensus-and-mining.md) | [📘 Cuprins](index.md) | [Următorul: Sincronizare temporală →](5-timing-security.md)
