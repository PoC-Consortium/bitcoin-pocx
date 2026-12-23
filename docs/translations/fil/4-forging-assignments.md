[← Nakaraan: Consensus at Mining](3-consensus-and-mining.md) | [📘 Talaan ng mga Nilalaman](index.md) | [Susunod: Sinkronisasyon ng Oras →](5-timing-security.md)

---

# Kabanata 4: Sistema ng PoCX Forging Assignment

## Buod ng Ehekutibo

Inilalarawan ng dokumentong ito ang **naipatupad** na sistema ng PoCX forging assignment gamit ang arkitektura na OP_RETURN-only. Pinapagana ng sistema ang mga may-ari ng plot na magdelega ng mga karapatan sa forging sa mga hiwalay na address sa pamamagitan ng mga on-chain na transaksyon, na may buong kaligtasan sa reorg at mga atomic na operasyon sa database.

**Katayuan:** ✅ Ganap na Naipatupad at Gumagana

## Pilosopiya ng Core Design

**Pangunahing Prinsipyo:** Ang mga assignment ay mga pahintulot, hindi mga asset

- Walang mga espesyal na UTXO na susubaybayan o gagastusin
- Ang assignment state ay naka-store nang hiwalay mula sa UTXO set
- Ang pagmamay-ari ay pinapatunayan ng transaction signature, hindi UTXO spending
- Buong pagsubaybay sa kasaysayan para sa kumpletong audit trail
- Mga atomic na update sa database sa pamamagitan ng LevelDB batch write

## Istruktura ng Transaksyon

### Format ng Assignment Transaction

```
Mga Input:
  Kahit isang input ay dapat gumastos ng P2WPKH output ng plot address,
  nilagdaan gamit ang plain SIGHASH_ALL (nagpapatunay ng pagmamay-ari + nagbabayad ng fee).
  Inilalagay ng wallet ang input na ito sa unahan; maaaring sagutin ng iba pang input ang fee.

Mga Output:
  [0]: OP_RETURN (POCX marker + plot address + forge address)
       Format: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Laki: 46 byte sa kabuuan (1 byte OP_RETURN + 1 byte length + 44 byte data)
       Halaga: 0 BTC (hindi magagastos, hindi idinaragdag sa UTXO set)

  [1]: Sukli pabalik sa gumagamit (opsyonal, standard P2WPKH)
```

**Implementasyon:** `src/pocx/assignments/opcodes.cpp`

### Format ng Revocation Transaction

```
Mga Input:
  Kahit isang input ay dapat gumastos ng P2WPKH output ng plot address,
  nilagdaan gamit ang plain SIGHASH_ALL (nagpapatunay ng pagmamay-ari + nagbabayad ng fee).
  Inilalagay ng wallet ang input na ito sa unahan; maaaring sagutin ng iba pang input ang fee.

Mga Output:
  [0]: OP_RETURN (XCOP marker + plot address)
       Format: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Laki: 26 byte sa kabuuan (1 byte OP_RETURN + 1 byte length + 24 byte data)
       Halaga: 0 BTC (hindi magagastos, hindi idinaragdag sa UTXO set)

  [1]: Sukli pabalik sa gumagamit (opsyonal, standard P2WPKH)
```

**Implementasyon:** `src/pocx/assignments/opcodes.cpp`

### Mga Marker

- **Marker ng Assignment:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Marker ng Revocation:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementasyon:** `src/pocx/assignments/opcodes.cpp`

### Mga Pangunahing Katangian ng Transaksyon

- Mga standard Bitcoin transaction (walang pagbabago sa protocol)
- Ang mga OP_RETURN output ay mapapatunayang hindi magagastos (hindi kailanman idinaragdag sa UTXO set)
- Ang pagmamay-ari ng plot ay pinapatunayan ng SIGHASH_ALL signature sa anumang input na gumagastos mula sa plot address
- Mababang gastos (~200 byte, karaniwang <0.0001 BTC fee)
- Awtomatikong pinipili ng wallet ang pinakamalaking UTXO mula sa plot address upang patunayan ang pagmamay-ari

## Arkitektura ng Database

### Istruktura ng Storage

Lahat ng assignment data ay naka-store sa parehong LevelDB database bilang UTXO set (`chainstate/`), ngunit may hiwalay na key prefix:

```
chainstate/ LevelDB:
├─ UTXO Set (Bitcoin Core standard)
│  └─ 'C' prefix: COutPoint → Coin
│
└─ Assignment State (mga karagdagan ng PoCX)
   └─ 'A' prefix: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Buong kasaysayan: lahat ng assignment bawat plot sa paglipas ng panahon
```

**Implementasyon:** `src/txdb.cpp`

### Istruktura ng ForgingAssignment

```cpp
struct ForgingAssignment {
    // Pagkakakilanlan
    std::array<uint8_t, 20> plotAddress;      // May-ari ng plot (20-byte P2WPKH hash)
    std::array<uint8_t, 20> forgingAddress;   // May hawak ng mga karapatan sa forging (20-byte P2WPKH hash)

    // Lifecycle ng assignment
    uint256 assignment_txid;                   // Transaksyon na lumikha ng assignment
    int assignment_height;                     // Block height noong ginawa
    int assignment_effective_height;           // Kung kailan ito magiging aktibo (height + delay)

    // Lifecycle ng revocation
    bool revoked;                              // Na-revoke ba ito?
    uint256 revocation_txid;                   // Transaksyon na nag-revoke nito
    int revocation_height;                     // Block height noong na-revoke
    int revocation_effective_height;           // Kung kailan magiging epektibo ang revocation (height + delay)

    // Mga method para sa state query
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementasyon:** `src/coins.h`

### Mga Assignment State

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Walang assignment
    ASSIGNING = 1,   // Assignment na ginawa, naghihintay ng activation delay
    ASSIGNED = 2,    // Assignment aktibo, pinapayagan ang forging
    REVOKING = 3,    // Na-revoke, ngunit aktibo pa rin sa delay period
    REVOKED = 4      // Ganap na na-revoke, hindi na aktibo
};
```

**Implementasyon:** `src/coins.h`

### Mga Database Key

```cpp
// History key: nag-iimbak ng buong assignment record
// Format ng key: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plot address (20 byte)
    int assignment_height;                // Height para sa sorting optimization
    uint256 assignment_txid;              // Transaction ID
};
```

**Implementasyon:** `src/txdb.cpp`

### Pagsubaybay sa Kasaysayan

- Ang bawat assignment ay permanenteng naka-store (hindi kailanman binubura maliban kung reorg)
- Maraming assignment bawat plot na sinusubaybayan sa paglipas ng panahon
- Pinapagana ang buong audit trail at mga historic state query
- Ang mga revoked assignment ay nananatili sa database na may `revoked=true`

## Pagpoproseso ng Block

### Integrasyon sa ConnectBlock

Ang mga assignment at revocation OP_RETURN ay pinoproseso sa panahon ng block connection sa `validation.cpp`:

```cpp
// Lokasyon: Pagkatapos ng script validation, bago ang UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // I-parse ang OP_RETURN data
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // I-verify ang pagmamay-ari (ang tx ay dapat nilagdaan ng may-ari ng plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Suriin ang plot state (dapat UNASSIGNED o REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Hindi hihigit sa isang assignment bawat plot bawat block
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Gumawa ng bagong assignment
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // I-store ang undo data
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // I-parse ang OP_RETURN data
            auto plot_addr = ParseRevocationOpReturn(output);

            // I-verify ang pagmamay-ari
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Kunin ang kasalukuyang assignment - dapat nasa ASSIGNED state para ma-revoke
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Hindi hihigit sa isang revocation bawat plot bawat block, at wala para sa
            // plot na na-assign sa parehong block
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // I-store ang lumang state para sa undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Markahan bilang revoked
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

// Nagpapatuloy ang UpdateCoins nang normal (awtomatikong nilalaktawan ang mga OP_RETURN output)
```

**Implementasyon:** `src/validation.cpp:ConnectBlock()`

### Pag-verify ng Pagmamay-ari

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Suriin na kahit isang input ay nilagdaan ng may-ari ng plot gamit ang plain SIGHASH_ALL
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
            // Ang P2WPKH witness ay <signature> <pubkey>; ang huling byte ng signature
            // ay ang hash type. Ang script validation ang sumusuri sa signature mismo.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Tanging ang plain `SIGHASH_ALL` ang nagbibigay-awtorisasyon sa marker: ang `NONE` at `SINGLE` ay hindi nagko-commit sa OP_RETURN output, at ang `ALL|ANYONECANPAY` ay hindi kasama bilang isang sadyang mas mahigpit na patakaran.

**Implementasyon:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Mga Activation Delay

Ang mga assignment at revocation ay may nako-configure na activation delay upang maiwasan ang mga reorg attack:

```cpp
// Mga consensus parameter (nako-configure bawat network)
// Mga halaga sa mainnet/testnet (2-minutong block time); gumagamit ang regtest ng 4 at 8
consensus.nForgingAssignmentDelay = 30;    // Delay ng activation ng assignment (~1 oras)
consensus.nForgingRevocationDelay = 720;   // Delay ng activation ng revocation (~1 araw)
```

**Mga State Transition:**
- Assignment: `UNASSIGNED → ASSIGNING (delay) → ASSIGNED`
- Revocation: `ASSIGNED → REVOKING (delay) → REVOKED`

**Implementasyon:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Validation sa Mempool

Ang mga transaction ng assignment at revocation ay vine-validate sa mempool acceptance upang i-reject ang mga invalid na transaksyon bago ang network propagation.

### Transaction-Level na Pagsusuri (CheckTransaction)

Ginagawa sa `src/consensus/tx_check.cpp` nang walang chain state access:

1. **Maximum na Isang POCX OP_RETURN:** Ang transaksyon ay hindi maaaring maglaman ng maraming POCX/XCOP marker

**Implementasyon:** `src/consensus/tx_check.cpp`

### Mga Pagsusuri sa Mempool Acceptance (PreChecks)

Ginagawa sa `src/validation.cpp` na may buong chain state at mempool access:

#### Validation ng Assignment

1. **Pagmamay-ari ng Plot:** Ang transaksyon ay dapat nilagdaan ng may-ari ng plot (plain SIGHASH_ALL)
2. **State ng Plot:** Ang plot ay dapat UNASSIGNED (0) o REVOKED (4)
3. **Mga Conflict sa Mempool:** Walang ibang assignment para sa plot na ito sa mempool (`assignment-conflict`), maliban kung pinapalitan ito ng transaksyong ito sa pamamagitan ng RBF

#### Validation ng Revocation

1. **Pagmamay-ari ng Plot:** Ang transaksyon ay dapat nilagdaan ng may-ari ng plot (plain SIGHASH_ALL)
2. **Aktibong Assignment:** Ang plot ay dapat nasa ASSIGNED (2) state lamang
3. **Mga Conflict sa Mempool:** Walang ibang revocation para sa plot na ito sa mempool (`revocation-conflict`), maliban kung pinapalitan ito ng transaksyong ito sa pamamagitan ng RBF

Ang mga assignment at revocation transaction na binuo ng wallet ay nagsi-signal ng RBF, kaya ang isang naipit na transaksyon ay maaaring i-fee-bump. Ang mga package ay sinusuri sa parehong paraan: ang dalawang transaksyon sa isang package ay hindi maaaring tumukoy sa parehong plot (`package-assignment-conflict`).

**Implementasyon:** `src/validation.cpp:PreChecks()`

### Pag-evict sa Mempool

Pagkatapos maikonekta ang isang block o makumpleto ang isang reorg, ine-evict ng `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` ang mga assignment at revocation transaction na hindi na pinapayagan ng state ng kanilang plot sa susunod na height (halimbawa, isang pangalawang assignment para sa plot na kaka-assign lang sa block).

**Implementasyon:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Daloy ng Validation

```
Transaction Broadcast
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Max isang POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ I-verify ang pagmamay-ari ng plot
  ✓ Suriin ang assignment state
  ✓ Suriin ang mga mempool conflict
       ↓
   Valid → Tanggapin sa Mempool
   Invalid → I-reject (huwag i-propagate)
       ↓
Block Mining
       ↓
ConnectBlock() [validation.cpp]
  ✓ I-validate ulit ang lahat ng pagsusuri (defense in depth)
  ✓ Ilapat ang mga state change
  ✓ I-record ang undo info
```

### Defense in Depth (Patong-patong na Depensa)

Lahat ng mempool validation check ay muling isinasagawa sa panahon ng `ConnectBlock()` upang protektahan laban sa:
- Mga mempool bypass attack
- Mga invalid block mula sa mga malisyosong miner
- Mga edge case sa panahon ng reorg scenario

Ang block validation ang nananatiling authoritative para sa consensus.

## Mga Atomic na Database Update

### Three-Layer na Arkitektura

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Memory Cache)        │  ← Mga pagbabago sa assignment na sinusubaybayan sa memory
│   - Coins: cacheCoins                   │
│   - Assignments: pendingAssignments     │
│   - Dirty tracking: dirtyPlots          │
│   - Deletions: deletedAssignments       │
│   - Memory tracking: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Database Layer)         │  ← Isang atomic write
│   - BatchWrite(): UTXOs + Assignments   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Disk Storage)                │  ← Mga ACID guarantee
│   - Atomic transaction                  │
└─────────────────────────────────────────┘
```

### Proseso ng Flush

Kapag tinawag ang `view.Flush()` sa panahon ng block connection:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Kolektahin ang mga assignment row ng lahat ng dirty plot
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Isang call ang nagpapasa ng mga coin, assignment write at tombstone sa base view
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // Nagta-throw ang BatchWrite kapag nabigo, kaya ang pag-abot dito ay nangangahulugang na-commit ang write
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementasyon:** `src/coins.cpp:Flush()`

### Batch Write sa Database

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Markahan ang transition state
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Isulat ang lahat ng pagbabago sa coin (ang malalaking flush ay hinahati sa ilang batch)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Idagdag ang mga pagbabago sa assignment sa huling batch
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Markahan ang consistent state
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (nagta-throw kapag nabigo)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // set ng mga (plot, height, txid) row key
{
    // Isulat ang mga history row, nilalaktawan ang mga row na buburahin na
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Burahin ang mga naka-tombstone na row; tinutukoy ng bawat tombstone ang pisikal na row nito
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementasyon:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Mga Garantiya ng Atomicity

- Ang mga pagsulat at pagbura ng assignment ay napupunta sa huling coins batch at nako-commit nang atomic kasama ng `DB_BEST_BLOCK` marker
- Ang mga coin at assignment ay hindi kailanman isinusulat sa magkahiwalay na operasyon
- Kung maantala ang isang flush, nire-replay ng `DB_HEAD_BLOCKS` crash recovery ng Bitcoin Core ang mga apektadong block, at muling binubuo ang parehong mga coin at assignment mula sa block data (`ApplyAssignmentEffectsForReplay` sa `src/pocx/assignments/replay.cpp`)

## Paghawak ng Reorg

### Istruktura ng Undo Data

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Ang assignment ay idinagdag (i-delete sa undo)
        MODIFIED = 1,   // Ang assignment ay binago (i-restore sa undo)
        REVOKED = 2     // Ang assignment ay na-revoke (i-un-revoke sa undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Buong state bago ang pagbabago
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO undo data
    std::vector<ForgingUndo> vforgingundo;  // Assignment undo data
};
```

**Implementasyon:** `src/undo.h`

### Proseso ng DisconnectBlock

Kapag ang isang block ay nadisconnect sa panahon ng isang reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standard UTXO disconnection ...

    // Basahin ang undo data mula sa disk
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // I-undo ang mga pagbabago sa assignment (iproseso sa reverse order)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Ang assignment ay idinagdag - alisin ito
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Ang assignment ay na-revoke - ibalik ang hindi revoked na state
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Ang assignment ay binago - ibalik ang nakaraang state
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementasyon:** `src/validation.cpp:DisconnectBlock()`

### Pamamahala ng Cache sa Panahon ng Reorg

```cpp
class CCoinsViewCache {
private:
    // Mga assignment cache
    mutable PendingAssignmentsMap pendingAssignments;      // plot → mga pending assignment row
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Subaybayan ang mga binagong plot
    mutable DeletedAssignmentsSet deletedAssignments;      // Mga tombstone: mga row (plot, height, txid) na buburahin sa flush
    mutable size_t cachedAssignmentsUsage{0};              // Pagsubaybay sa memory

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Kanselahin ang tombstone para sa parehong pisikal na row (tx na na-mine ulit sa parehong height)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Alisin ang row mula sa pendingAssignments kung naroon
        // 2. I-tombstone ang bawat na-flush na row na may ganitong txid ayon sa pisikal na key nito
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Mag-log ng babala kung ang assignment ay hindi natagpuan sa alinmang lugar
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Palitan sa mismong lugar ang umiiral na pending row para sa txid na ito (nagpapanatili
        // ng isang row bawat plot at txid); mag-append lamang kung wala
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementasyon:** `src/coins.cpp`

## RPC Interface

### Mga Node Command (Hindi Kailangan ang Wallet)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Nagbabalik ng kumpirmadong assignment status para sa isang plot address, sa kasalukuyang tip o sa opsyonal na `height`:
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

- Ang isang na-revoke na assignment ay nag-uulat din ng `revocation_txid`, `revocation_height` at `revocation_effective_height`
- Ang plot na walang assignment ay nagbabalik ng `has_assignment: false`, `state: "UNASSIGNED"` at walang lamang `forging_address`
- Kapag hindi ibinigay ang `height` at ang mempool ay may hindi pa kumpirmadong assignment o revocation para sa plot, idinadagdag ang isang `pending` object: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` para lamang sa mga assignment). Ang lahat ng iba pang field ay nananatiling kumpirmadong view.

**Implementasyon:** `src/pocx/rpc/assignments.cpp`

### Mga Wallet Command (Kailangan ang Wallet)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Gumagawa ng assignment transaction:
- Awtomatikong pinipili ang pinakamalaking UTXO mula sa plot address upang patunayan ang pagmamay-ari
- Bumubuo ng transaksyon na may OP_RETURN + change output (hindi isinasama ang change kung ito ay magiging dust)
- Nilalagdaan gamit ang key ng may-ari ng plot
- Ibino-broadcast sa network

Nagbabalik ng `txid`, `hex`, `plot_address` at `forging_address`. Ang opsyonal na `fee_rate` ay nasa BTCX/kvB.

**Implementasyon:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Gumagawa ng revocation transaction:
- Awtomatikong pinipili ang pinakamalaking UTXO mula sa plot address upang patunayan ang pagmamay-ari
- Bumubuo ng transaksyon na may OP_RETURN + change output (hindi isinasama ang change kung ito ay magiging dust)
- Nilalagdaan gamit ang key ng may-ari ng plot
- Ibino-broadcast sa network

Nagbabalik ng `txid`, `hex` at `plot_address`.

**Implementasyon:** `src/pocx/rpc/assignments_wallet.cpp`

#### Mga Tinanggihang Transaksyon

Kung hindi tinanggap ng lokal na mempool ang transaksyon (halimbawa `plot-not-available-for-assignment`, `cannot-revoke-inactive` o isang mempool conflict), ang parehong command ay nabibigo na may `RPC_TRANSACTION_REJECTED` at ina-abandon ng wallet ang transaksyon, kaya magagastos muli ang mga input nito at hindi na ito muling isusumite sa ibang pagkakataon. Kapag `-walletbroadcast=0`, ang transaksyon ay itinatala lamang sa wallet at walang pagsusuring ginagawa.

### Paggawa ng Wallet Transaction

Ang proseso ng paggawa ng wallet transaction:

```cpp
1. I-parse at i-validate ang mga address (dapat P2WPKH bech32)
2. Buuin ang OP_RETURN output
3. Tukuyin ang fee rate; mga kumpirmadong coin lamang ang ginagamit
4. Magsimula sa pinakamalaking UTXO mula sa plot address (nagpapatunay ng pagmamay-ari)
5. Magdagdag ng iba pang plot input, pagkatapos ay iba pang wallet input, hanggang masagot ang fee
6. Magdagdag ng change output, o walang change kung ito ay magiging dust
7. Lagdaan nang isang beses gamit ang SIGHASH_ALL
8. Kino-commit at ibino-broadcast ng RPC ang transaksyon
```

**Pangunahing insight:** Ang wallet ay dapat gumastos mula sa plot address upang patunayan ang pagmamay-ari, kaya awtomatiko nitong pinipilit ang coin selection mula sa address na iyon.

**Implementasyon:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Istruktura ng File

### Mga Core Implementation File

```
src/
├── coins.h                        # ForgingAssignment struct, mga CCoinsViewCache method
├── coins.cpp                      # Pamamahala ng cache, batch write
│
├── txdb.h                         # Mga CCoinsViewDB assignment method
├── txdb.cpp                       # Database read/write
│
├── undo.h                         # ForgingUndo structure para sa mga reorg
│
├── validation.cpp                 # Integrasyon ng ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN format, parsing, verification
    │   ├── opcodes.cpp            #Mga marker definition, OP_RETURN op, ownership check
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState helper
    │   ├── assignment_state.cpp   # Mga function ng assignment state query
    │   ├── replay.h               # Reorg/replay ng mga epekto ng assignment
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorg path)
    │   ├── transactions.h         # API ng paggawa ng wallet transaction
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Mga Node RPC command (walang wallet)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # Mga Wallet RPC command
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis base target, compression schedule
```

> **Tala:** Ang mga delay constant na `nForgingAssignmentDelay` / `nForgingRevocationDelay` ay nasa `Consensus::Params` ng Bitcoin Core (`src/consensus/params.h`) at itinatakda kada-network sa `src/kernel/chainparams.cpp` — hindi sa `pocx/consensus/params.h`.

## Mga Katangian ng Performance

### Mga Database Operation

- **Kunin ang kasalukuyang assignment:** O(n) - i-scan ang lahat ng assignment para sa plot address upang mahanap ang pinakabago
- **Kunin ang assignment history:** O(n) - i-iterate ang lahat ng assignment para sa plot
- **Gumawa ng assignment:** O(1) - isang insert
- **Mag-revoke ng assignment:** O(1) - isang update
- **Reorg (bawat assignment):** O(1) - direktang application ng undo data

Kung saan n = bilang ng mga assignment para sa isang plot (karaniwang maliit, < 10)

### Paggamit ng Memory

- **Bawat assignment:** ~160 byte (ForgingAssignment struct)
- **Cache overhead:** Hash map overhead para sa dirty tracking
- **Karaniwang block:** <10 assignment = <2 KB memory

### Paggamit ng Disk

- **Bawat assignment:** ~200 byte sa disk (kasama ang LevelDB overhead)
- **10000 assignment:** ~2 MB disk space
- **Maliit kumpara sa UTXO set:** <0.001% ng karaniwang chainstate

## Mga Kasalukuyang Limitasyon at Gawain sa Hinaharap

### Pruning ng Assignment History

**Kasalukuyan:** Lahat ng assignment ay naka-store nang walang hanggan

**Epekto:** ~200 byte bawat assignment magpakailanman

**Hinaharap:** Opsyonal na pruning ng mga ganap na na-revoke na assignment na mas luma sa N block

**Tandaan:** Hindi malamang na kailanganin - kahit 1 milyong assignment = 200 MB

## Katayuan ng Testing

### Mga Naipatupad na Test

✅ OP_RETURN parsing at validation
✅ Pag-verify ng pagmamay-ari
✅ Paggawa ng assignment sa ConnectBlock
✅ Revocation sa ConnectBlock
✅ Paghawak ng reorg sa DisconnectBlock
✅ Mga database read/write operation
✅ Mga state transition (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ Mga RPC command (get_assignment, create_assignment, revoke_assignment)
✅ Paggawa ng wallet transaction

### Mga Lugar na Saklaw ng Test

- Mga unit test: `src/pocx/test/pocx_*_tests.cpp`
- Mga integration test: `test/pocx/functional/feature_pocx_*.py`

## Mga Patakaran ng Consensus

### Mga Patakaran sa Paggawa ng Assignment

1. **Pagmamay-ari:** Ang transaksyon ay dapat nilagdaan ng may-ari ng plot (P2WPKH input mula sa plot address, plain SIGHASH_ALL)
2. **State:** Ang plot ay dapat nasa UNASSIGNED o REVOKED state
3. **Format:** Valid na OP_RETURN na may POCX marker + 2x 20-byte address
4. **Natatangi:** Isang aktibong assignment bawat plot sa isang pagkakataon, at hindi hihigit sa isang assignment bawat plot bawat block

### Mga Patakaran sa Revocation

1. **Pagmamay-ari:** Ang transaksyon ay dapat nilagdaan ng may-ari ng plot (P2WPKH input mula sa plot address, plain SIGHASH_ALL)
2. **State:** Ang plot ay dapat nasa ASSIGNED state (hindi ASSIGNING, REVOKING o REVOKED)
3. **Format:** Valid na OP_RETURN na may XCOP marker + 20-byte address
4. **Natatangi:** Hindi hihigit sa isang revocation bawat plot bawat block, at wala para sa plot na na-assign sa parehong block

### Mga Patakaran sa Activation

- **Activation ng assignment:** `assignment_height + nForgingAssignmentDelay`
- **Activation ng revocation:** `revocation_height + nForgingRevocationDelay`
- **Mga delay:** Nako-configure bawat network (mainnet/testnet: 30 block ≈ 1 oras para sa mga assignment, 720 block ≈ 1 araw para sa mga revocation; regtest: 4 at 8)

### Validation ng Block

- Invalid na assignment/revocation → tinatanggihan ang block (consensus failure)
- Ang mga OP_RETURN output ay awtomatikong hindi kasama sa UTXO set (standard Bitcoin behavior)
- Ang pagpoproseso ng assignment ay nangyayari bago ang mga UTXO update sa ConnectBlock

## Konklusyon

Ang sistema ng PoCX forging assignment tulad ng naipatupad ay nagbibigay ng:

✅ **Simplisidad:** Mga standard Bitcoin transaction, walang espesyal na UTXO
✅ **Cost-Effective:** Walang kinakailangang dust, transaction fee lamang
✅ **Kaligtasan sa Reorg:** Komprehensibong undo data na nagbabalik sa tamang state
✅ **Mga Atomic Update:** Consistency ng database sa pamamagitan ng LevelDB batch
✅ **Buong Kasaysayan:** Kumpletong audit trail ng lahat ng assignment sa paglipas ng panahon
✅ **Malinis na Arkitektura:** Minimal na modipikasyon sa Bitcoin Core, nakahiwalay na PoCX code
✅ **Production Ready:** Ganap na naipatupad, na-test, at gumagana

### Kalidad ng Implementasyon

- **Organisasyon ng code:** Mahusay - malinaw na paghihiwalay sa pagitan ng Bitcoin Core at PoCX
- **Paghawak ng error:** Komprehensibong consensus validation
- **Dokumentasyon:** Ang mga comment sa code at istruktura ay maayos na dokumentado
- **Testing:** Na-test ang pangunahing functionality, na-verify ang integrasyon

### Mga Na-validate na Pangunahing Desisyon sa Disenyo

1. ✅ OP_RETURN-only approach (kumpara sa UTXO-based)
2. ✅ Hiwalay na database storage (kumpara sa Coin extraData)
3. ✅ Buong pagsubaybay sa kasaysayan (kumpara sa current-only)
4. ✅ Pagmamay-ari sa pamamagitan ng signature (kumpara sa UTXO spending)
5. ✅ Mga activation delay (pumipigil sa mga reorg attack)

Matagumpay na nakamit ng sistema ang lahat ng mga layunin sa arkitektura na may malinis at mapanatiling implementasyon.

---

[← Nakaraan: Consensus at Mining](3-consensus-and-mining.md) | [📘 Talaan ng mga Nilalaman](index.md) | [Susunod: Sinkronisasyon ng Oras →](5-timing-security.md)
