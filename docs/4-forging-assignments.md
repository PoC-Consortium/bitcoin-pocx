[← Previous: Consensus and Mining](3-consensus-and-mining.md) | [📘 Table of Contents](index.md) | [Next: Time Synchronization →](5-timing-security.md)

---

# Chapter 4: PoCX Forging Assignment System

## Executive Summary

This document describes the **implemented** PoCX forging assignment system using an OP_RETURN-only architecture. The system enables plot owners to delegate forging rights to separate addresses through on-chain transactions, with full reorg safety and atomic database operations.

**Status:** ✅ Fully Implemented and Operational

## Core Design Philosophy

**Key Principle:** Assignments are permissions, not assets

- No special UTXOs to track or spend
- Assignment state stored separately from UTXO set
- Ownership proven by transaction signature, not UTXO spending
- Full history tracking for complete audit trail
- Atomic database updates through LevelDB batch writes

## Transaction Structure

### Assignment Transaction Format

```
Inputs:
  At least one input must spend a P2WPKH output of the plot address,
  signed with plain SIGHASH_ALL (proves ownership + pays fees).
  The wallet places this input first; further inputs may cover fees.

Outputs:
  [0]: OP_RETURN (POCX marker + plot address + forge address)
       Format: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Size: 46 bytes total (1 byte OP_RETURN + 1 byte length + 44 bytes data)
       Value: 0 BTC (unspendable, not added to UTXO set)

  [1]: Change back to user (optional, standard P2WPKH)
```

**Implementation:** `src/pocx/assignments/opcodes.cpp`

### Revocation Transaction Format

```
Inputs:
  At least one input must spend a P2WPKH output of the plot address,
  signed with plain SIGHASH_ALL (proves ownership + pays fees).
  The wallet places this input first; further inputs may cover fees.

Outputs:
  [0]: OP_RETURN (XCOP marker + plot address)
       Format: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Size: 26 bytes total (1 byte OP_RETURN + 1 byte length + 24 bytes data)
       Value: 0 BTC (unspendable, not added to UTXO set)

  [1]: Change back to user (optional, standard P2WPKH)
```

**Implementation:** `src/pocx/assignments/opcodes.cpp`

### Markers

- **Assignment Marker:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Revocation Marker:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementation:** `src/pocx/assignments/opcodes.cpp`

### Key Transaction Characteristics

- Standard Bitcoin transactions (no protocol changes)
- OP_RETURN outputs are provably unspendable (never added to UTXO set)
- Plot ownership proven by a SIGHASH_ALL signature on any input spending from the plot address
- Low cost (~200 bytes, typically <0.0001 BTC fee)
- Wallet automatically selects largest UTXO from plot address to prove ownership

## Database Architecture

### Storage Structure

All assignment data is stored in the same LevelDB database as the UTXO set (`chainstate/`), but with separate key prefixes:

```
chainstate/ LevelDB:
├─ UTXO Set (Bitcoin Core standard)
│  └─ 'C' prefix: COutPoint → Coin
│
└─ Assignment State (PoCX additions)
   └─ 'A' prefix: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Full history: all assignments per plot over time
```

**Implementation:** `src/txdb.cpp`

### ForgingAssignment Structure

```cpp
struct ForgingAssignment {
    // Identity
    std::array<uint8_t, 20> plotAddress;      // Plot owner (20-byte P2WPKH hash)
    std::array<uint8_t, 20> forgingAddress;   // Forging rights holder (20-byte P2WPKH hash)

    // Assignment lifecycle
    uint256 assignment_txid;                   // Transaction that created assignment
    int assignment_height;                     // Block height created
    int assignment_effective_height;           // When it becomes active (height + delay)

    // Revocation lifecycle
    bool revoked;                              // Has this been revoked?
    uint256 revocation_txid;                   // Transaction that revoked it
    int revocation_height;                     // Block height revoked
    int revocation_effective_height;           // When revocation effective (height + delay)

    // State query methods
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementation:** `src/coins.h`

### Assignment States

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // No assignment exists
    ASSIGNING = 1,   // Assignment created, waiting for activation delay
    ASSIGNED = 2,    // Assignment active, forging allowed
    REVOKING = 3,    // Revoked, but still active during delay period
    REVOKED = 4      // Fully revoked, no longer active
};
```

**Implementation:** `src/coins.h`

### Database Keys

```cpp
// History key: stores full assignment record
// Key format: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plot address (20 bytes)
    int assignment_height;                // Height for sorting optimization
    uint256 assignment_txid;              // Transaction ID
};
```

**Implementation:** `src/txdb.cpp`

### History Tracking

- Every assignment stored permanently (never deleted unless reorg)
- Multiple assignments per plot tracked over time
- Enables full audit trail and historic state queries
- Revoked assignments remain in database with `revoked=true`

## Block Processing

### ConnectBlock Integration

Assignment and revocation OP_RETURNs are processed during block connection in `validation.cpp`:

```cpp
// Location: After script validation, before UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parse OP_RETURN data
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Verify ownership (tx must be signed by plot owner)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Check plot state (must be UNASSIGNED or REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // At most one assignment per plot per block
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Create new assignment
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Store undo data
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parse OP_RETURN data
            auto plot_addr = ParseRevocationOpReturn(output);

            // Verify ownership
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Get current assignment - must be in ASSIGNED state to revoke
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // At most one revocation per plot per block, and none for a
            // plot assigned in the same block
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Store old state for undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Mark as revoked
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

// UpdateCoins proceeds normally (automatically skips OP_RETURN outputs)
```

**Implementation:** `src/validation.cpp:ConnectBlock()`

### Ownership Verification

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Check that at least one input is signed by plot owner with plain SIGHASH_ALL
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
            // P2WPKH witness is <signature> <pubkey>; the last signature
            // byte is the hash type. Script validation checks the signature itself.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Only plain `SIGHASH_ALL` authorizes the marker: `NONE` and `SINGLE` do not commit to the OP_RETURN output, and `ALL|ANYONECANPAY` is excluded as a deliberately stricter rule.

**Implementation:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Activation Delays

Assignments and revocations have configurable activation delays to prevent reorg attacks:

```cpp
// Consensus parameters (configurable per network)
// Mainnet/testnet values (2-minute block time); regtest uses 4 and 8
consensus.nForgingAssignmentDelay = 30;    // Assignment activation delay (~1 hour)
consensus.nForgingRevocationDelay = 720;   // Revocation activation delay (~1 day)
```

**State Transitions:**
- Assignment: `UNASSIGNED → ASSIGNING (delay) → ASSIGNED`
- Revocation: `ASSIGNED → REVOKING (delay) → REVOKED`

**Implementation:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempool Validation

Assignment and revocation transactions are validated at mempool acceptance to reject invalid transactions before network propagation.

### Transaction-Level Checks (CheckTransaction)

Performed in `src/consensus/tx_check.cpp` without chain state access:

1. **Maximum One POCX OP_RETURN:** Transaction cannot contain multiple POCX/XCOP markers

**Implementation:** `src/consensus/tx_check.cpp`

### Mempool Acceptance Checks (PreChecks)

Performed in `src/validation.cpp` with full chain state and mempool access:

#### Assignment Validation

1. **Plot Ownership:** Transaction must be signed by plot owner (plain SIGHASH_ALL)
2. **Plot State:** Plot must be UNASSIGNED (0) or REVOKED (4)
3. **Mempool Conflicts:** No other assignment for this plot in mempool (`assignment-conflict`), unless this transaction replaces it via RBF

#### Revocation Validation

1. **Plot Ownership:** Transaction must be signed by plot owner (plain SIGHASH_ALL)
2. **Active Assignment:** Plot must be in ASSIGNED (2) state only
3. **Mempool Conflicts:** No other revocation for this plot in mempool (`revocation-conflict`), unless this transaction replaces it via RBF

Wallet-built assignment and revocation transactions signal RBF, so a stuck one can be fee-bumped. Packages are checked the same way: two transactions in one package may not target the same plot (`package-assignment-conflict`).

**Implementation:** `src/validation.cpp:PreChecks()`

### Mempool Eviction

After a block is connected or a reorg completes, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` evicts assignment and revocation transactions whose plot state no longer permits them at the next height (for example, a second assignment for a plot that was just assigned in the block).

**Implementation:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Validation Flow

```
Transaction Broadcast
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Max one POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Verify plot ownership
  ✓ Check assignment state
  ✓ Check mempool conflicts
       ↓
   Valid → Accept to Mempool
   Invalid → Reject (don't propagate)
       ↓
Block Mining
       ↓
ConnectBlock() [validation.cpp]
  ✓ Re-validate all checks (defense in depth)
  ✓ Apply state changes
  ✓ Record undo info
```

### Defense in Depth

All mempool validation checks are re-executed during `ConnectBlock()` to protect against:
- Mempool bypass attacks
- Invalid blocks from malicious miners
- Edge cases during reorg scenarios

Block validation remains authoritative for consensus.

## Atomic Database Updates

### Three-Layer Architecture

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Memory Cache)        │  ← Assignment changes tracked in memory
│   - Coins: cacheCoins                   │
│   - Assignments: pendingAssignments     │
│   - Dirty tracking: dirtyPlots          │
│   - Deletions: deletedAssignments       │
│   - Memory tracking: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Database Layer)         │  ← Single atomic write
│   - BatchWrite(): UTXOs + Assignments   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Disk Storage)                │  ← ACID guarantees
│   - Atomic transaction                  │
└─────────────────────────────────────────┘
```

### Flush Process

When `view.Flush()` is called during block connection:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Collect the assignment rows of all dirty plots
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // One call hands coins, assignment writes and tombstones to the base view
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite throws on failure, so reaching here means the write committed
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementation:** `src/coins.cpp:Flush()`

### Database Batch Write

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Mark transition state
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Write all coin changes (large flushes are split into several batches)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Add assignment changes to the final batch
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Mark consistent state
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (throws on failure)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // set of (plot, height, txid) row keys
{
    // Write history rows, skipping rows that are about to be erased
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Erase tombstoned rows; each tombstone names its physical row
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementation:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Atomicity Guarantees

- Assignment writes and erasures go into the final coins batch and commit atomically with the `DB_BEST_BLOCK` marker
- Coins and assignments are never written in separate operations
- If a flush is interrupted, Bitcoin Core's `DB_HEAD_BLOCKS` crash recovery replays the affected blocks, rebuilding both coins and assignments from block data (`ApplyAssignmentEffectsForReplay` in `src/pocx/assignments/replay.cpp`)

## Reorg Handling

### Undo Data Structure

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Assignment was added (delete on undo)
        MODIFIED = 1,   // Assignment was modified (restore on undo)
        REVOKED = 2     // Assignment was revoked (un-revoke on undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Full state before change
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO undo data
    std::vector<ForgingUndo> vforgingundo;  // Assignment undo data
};
```

**Implementation:** `src/undo.h`

### DisconnectBlock Process

When a block is disconnected during a reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standard UTXO disconnection ...

    // Read undo data from disk
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Undo assignment changes (process in reverse order)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Assignment was added - remove it
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Assignment was revoked - restore unrevoked state
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Assignment was modified - restore previous state
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementation:** `src/validation.cpp:DisconnectBlock()`

### Cache Management During Reorg

```cpp
class CCoinsViewCache {
private:
    // Assignment caches
    mutable PendingAssignmentsMap pendingAssignments;      // plot → pending assignment rows
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Track modified plots
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstones: rows (plot, height, txid) to erase on flush
    mutable size_t cachedAssignmentsUsage{0};              // Memory tracking

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Cancel a tombstone for the same physical row (tx re-mined at the same height)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Drop the row from pendingAssignments if present
        // 2. Tombstone every flushed row with this txid by its physical key
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Log a warning if the assignment was found in neither place
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Replace an existing pending row for this txid in place (keeps one
        // row per plot and txid); append only if there is none
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementation:** `src/coins.cpp`

## RPC Interface

### Node Commands (No Wallet Required)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Returns the confirmed assignment status for a plot address, at the current tip or at the optional `height`:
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

- A revoked assignment additionally reports `revocation_txid`, `revocation_height` and `revocation_effective_height`
- A plot without an assignment returns `has_assignment: false`, `state: "UNASSIGNED"` and an empty `forging_address`
- When `height` is omitted and the mempool holds an unconfirmed assignment or revocation for the plot, a `pending` object is added: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` only for assignments). All other fields remain the confirmed view.

**Implementation:** `src/pocx/rpc/assignments.cpp`

### Wallet Commands (Wallet Required)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Creates an assignment transaction:
- Automatically selects largest UTXO from plot address to prove ownership
- Builds transaction with OP_RETURN + change output (change is omitted if it would be dust)
- Signs with plot owner's key
- Broadcasts to network

Returns `txid`, `hex`, `plot_address` and `forging_address`. The optional `fee_rate` is in BTCX/kvB.

**Implementation:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Creates a revocation transaction:
- Automatically selects largest UTXO from plot address to prove ownership
- Builds transaction with OP_RETURN + change output (change is omitted if it would be dust)
- Signs with plot owner's key
- Broadcasts to network

Returns `txid`, `hex` and `plot_address`.

**Implementation:** `src/pocx/rpc/assignments_wallet.cpp`

#### Rejected Transactions

If the local mempool does not accept the transaction (for example `plot-not-available-for-assignment`, `cannot-revoke-inactive` or a mempool conflict), both commands fail with `RPC_TRANSACTION_REJECTED` and the wallet abandons the transaction, so its inputs are spendable again and it is not re-submitted later. With `-walletbroadcast=0` the transaction is only recorded in the wallet and no check is made.

### Wallet Transaction Creation

The wallet transaction creation process:

```cpp
1. Parse and validate addresses (must be P2WPKH bech32)
2. Build the OP_RETURN output
3. Resolve the fee rate; only confirmed coins are used
4. Start with the largest UTXO from the plot address (proves ownership)
5. Add further plot inputs, then other wallet inputs, until the fee is covered
6. Add a change output, or go changeless if the change would be dust
7. Sign once with SIGHASH_ALL
8. The RPC commits and broadcasts the transaction
```

**Key insight:** The wallet must spend from the plot address to prove ownership, so it automatically forces coin selection from that address.

**Implementation:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## File Structure

### Core Implementation Files

```
src/
├── coins.h                        # ForgingAssignment struct, CCoinsViewCache methods
├── coins.cpp                      # Cache management, batch writes
│
├── txdb.h                         # CCoinsViewDB assignment methods
├── txdb.cpp                       # Database read/write
│
├── undo.h                         # ForgingUndo structure for reorgs
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock integration
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN format, parsing, verification
    │   ├── opcodes.cpp            #Marker definitions, OP_RETURN ops, ownership check
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState helpers
    │   ├── assignment_state.cpp   # Assignment state query functions
    │   ├── replay.h               # Reorg/replay of assignment effects
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorg path)
    │   ├── transactions.h         # Wallet transaction creation API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Node RPC commands (no wallet)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # Wallet RPC commands
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPCs
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis base target, compression schedule
```

> **Note:** The assignment delay constants `nForgingAssignmentDelay` / `nForgingRevocationDelay` live in Bitcoin Core's `Consensus::Params` (`src/consensus/params.h`) and are set per-network in `src/kernel/chainparams.cpp` — not in `pocx/consensus/params.h`.

## Performance Characteristics

### Database Operations

- **Get current assignment:** O(n) - scan all assignments for plot address to find most recent
- **Get assignment history:** O(n) - iterate all assignments for plot
- **Create assignment:** O(1) - single insert
- **Revoke assignment:** O(1) - single update
- **Reorg (per assignment):** O(1) - direct undo data application

Where n = number of assignments for a plot (typically small, < 10)

### Memory Usage

- **Per assignment:** ~160 bytes (ForgingAssignment struct)
- **Cache overhead:** Hash map overhead for dirty tracking
- **Typical block:** <10 assignments = <2 KB memory

### Disk Usage

- **Per assignment:** ~200 bytes on disk (with LevelDB overhead)
- **10000 assignments:** ~2 MB disk space
- **Negligible compared to UTXO set:** <0.001% of typical chainstate

## Current Limitations and Future Work

### Assignment History Pruning

**Current:** All assignments stored indefinitely

**Impact:** ~200 bytes per assignment forever

**Future:** Optional pruning of fully-revoked assignments older than N blocks

**Note:** Unlikely to be needed - even 1 million assignments = 200 MB

## Testing Status

### Implemented Tests

✅ OP_RETURN parsing and validation
✅ Ownership verification
✅ ConnectBlock assignment creation
✅ ConnectBlock revocation
✅ DisconnectBlock reorg handling
✅ Database read/write operations
✅ State transitions (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC commands (get_assignment, create_assignment, revoke_assignment)
✅ Wallet transaction creation

### Test Coverage Areas

- Unit tests: `src/pocx/test/pocx_*_tests.cpp`
- Integration tests: `test/pocx/functional/feature_pocx_*.py`

## Consensus Rules

### Assignment Creation Rules

1. **Ownership:** Transaction must be signed by plot owner (P2WPKH input from the plot address, plain SIGHASH_ALL)
2. **State:** Plot must be in UNASSIGNED or REVOKED state
3. **Format:** Valid OP_RETURN with POCX marker + 2x 20-byte addresses
4. **Uniqueness:** One active assignment per plot at a time, and at most one assignment per plot per block

### Revocation Rules

1. **Ownership:** Transaction must be signed by plot owner (P2WPKH input from the plot address, plain SIGHASH_ALL)
2. **State:** Plot must be in ASSIGNED state (not ASSIGNING, REVOKING or REVOKED)
3. **Format:** Valid OP_RETURN with XCOP marker + 20-byte address
4. **Uniqueness:** At most one revocation per plot per block, and none for a plot assigned in the same block

### Activation Rules

- **Assignment activation:** `assignment_height + nForgingAssignmentDelay`
- **Revocation activation:** `revocation_height + nForgingRevocationDelay`
- **Delays:** Configurable per network (mainnet/testnet: 30 blocks ≈ 1 hour for assignments, 720 blocks ≈ 1 day for revocations; regtest: 4 and 8)

### Block Validation

- Invalid assignment/revocation → block rejected (consensus failure)
- OP_RETURN outputs automatically excluded from UTXO set (standard Bitcoin behavior)
- Assignment processing occurs before UTXO updates in ConnectBlock

## Conclusion

The PoCX forging assignment system as implemented provides:

✅ **Simplicity:** Standard Bitcoin transactions, no special UTXOs
✅ **Cost-Effective:** No dust requirement, only transaction fees
✅ **Reorg Safety:** Comprehensive undo data restores correct state
✅ **Atomic Updates:** Database consistency through LevelDB batches
✅ **Full History:** Complete audit trail of all assignments over time
✅ **Clean Architecture:** Minimal Bitcoin Core modifications, isolated PoCX code
✅ **Production Ready:** Fully implemented, tested, and operational

### Implementation Quality

- **Code organization:** Excellent - clear separation between Bitcoin Core and PoCX
- **Error handling:** Comprehensive consensus validation
- **Documentation:** Code comments and structure well-documented
- **Testing:** Core functionality tested, integration verified

### Key Design Decisions Validated

1. ✅ OP_RETURN-only approach (vs UTXO-based)
2. ✅ Separate database storage (vs Coin extraData)
3. ✅ Full history tracking (vs current-only)
4. ✅ Ownership by signature (vs UTXO spending)
5. ✅ Activation delays (prevents reorg attacks)

The system successfully achieves all architectural goals with a clean, maintainable implementation.

---

[← Previous: Consensus and Mining](3-consensus-and-mining.md) | [📘 Table of Contents](index.md) | [Next: Time Synchronization →](5-timing-security.md)
