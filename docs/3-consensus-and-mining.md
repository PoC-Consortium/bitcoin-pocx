[← Previous: Plot Format](2-plot-format.md) | [📘 Table of Contents](index.md) | [Next: Forging Assignments →](4-forging-assignments.md)

---

# Chapter 3: Bitcoin-PoCX Consensus and Mining Process

Complete technical specification of the PoCX (Proof of Capacity neXt generation) consensus mechanism and mining process integrated into Bitcoin Core.

---

## Table of Contents

1. [Overview](#overview)
2. [Consensus Architecture](#consensus-architecture)
3. [Mining Process](#mining-process)
4. [Block Validation](#block-validation)
5. [Assignment System](#assignment-system)
6. [Network Propagation](#network-propagation)
7. [Technical Details](#technical-details)
8. [Appendix: Algorithm Specifications](#appendix-algorithm-specifications)

---

## Overview

Bitcoin-PoCX implements a pure Proof of Capacity consensus mechanism as a complete replacement for Bitcoin's Proof of Work. This is a new chain without backward compatibility requirements.

**Key Properties:**
- **Energy Efficient:** Mining uses pre-generated plot files instead of computational hashing
- **Time-Bended Deadlines:** Distribution transformation (exponential→Weibull, shape k=3) reduces block-time variance while keeping the 120-second average
- **Assignment Support:** Plot owners can delegate forging rights to other addresses
- **Native C++ Integration:** Cryptographic algorithms implemented in C++ for consensus validation

**Mining Flow:**
```
External Miner → get_mining_info → Calculate Nonce → submit_nonce →
Forger Queue → Deadline Wait → Block Forging → Network Propagation →
Block Validation → Chain Extension
```

---

## Consensus Architecture

### Block Structure

PoCX blocks extend Bitcoin's block structure with additional consensus fields:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plot seed (32 bytes)
    std::array<uint8_t, 20> account_id;       // Plot address (20-byte hash160)
    uint32_t compression;                     // Scaling level; must be within [min, target] for the block height (1-2 today, 7 at most)
    uint64_t nonce;                           // Mining nonce (64-bit)
    uint64_t quality;                         // Claimed quality (PoC hash output)
};

class CBlockHeader {
    // Standard Bitcoin fields
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX consensus fields (replace nBits and nNonce)
    int nHeight;                              // Block height (context-free validation)
    uint256 generationSignature;              // Generation signature (mining entropy)
    uint64_t nBaseTarget;                     // Difficulty parameter (inverse difficulty)
    PoCXProof pocxProof;                      // Mining proof

    // Block signature fields
    std::array<uint8_t, 33> vchPubKey;        // Compressed public key (33 bytes)
    std::array<uint8_t, 65> vchSignature;     // Compact signature (65 bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transactions
};
```

**Note:** The signature (`vchSignature`) is excluded from block hash computation to prevent malleability.

**Implementation:** `src/primitives/block.h`

### Generation Signature

The generation signature creates mining entropy and prevents precomputation attacks.

**Calculation:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis Block:** Uses a hardcoded initial generation signature

**Implementation:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (called from `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base Target (Difficulty)

Base target is the inverse of difficulty - higher values mean easier mining.

**Adjustment Algorithm:**
- Targets block time: 120 seconds (all networks)
- Adjustment interval: Every block
- Uses moving average of recent base targets
- Clamped to prevent extreme difficulty swings

**Implementation:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (computed in `src/node/blockstorage.cpp` when a block index entry is created and cached as `CBlockIndex::nNextBaseTarget`); window size in `src/consensus/params.h`

### Scaling Levels

PoCX supports scalable proof-of-work in plot files through scaling levels (Xn).

In code, RPC fields and error names the scaling level is called *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). The two words mean the same thing.

**Dynamic Bounds:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimum accepted level
    uint32_t nPoCXTargetCompression;  // Recommended level
};
```

**Scaling Increase Schedule:**
- At halvings 1, 3, 7, 15 and 31 (about years 4, 12, 28, 60 and 124) the minimum and the target level each rise by 1
- Maintains safety margin between plot creation and lookup costs
- Maximum scaling level: 7 (target = min + 1, with min capping at 6)

**Implementation:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Mining Process

### 1. Mining Information Retrieval

**RPC Command:** `get_mining_info`

**Process:**
1. Call `GetNewBlockContext(chainman)` to fetch current blockchain state
2. Calculate dynamic compression bounds for current height
3. Return mining parameters

**Response:**
```json
{
  "generation_signature": "abc123...",
  "base_target": 18325193796,
  "height": 12345,
  "block_hash": "def456...",
  "target_quality": 18446744073709551615,
  "minimum_compression_level": 1,
  "target_compression_level": 2
}
```

Only the PoCX-specific fields are shown. The response also carries the standard `getmininginfo` fields: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, and optionally `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementation:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Notes:**
- `cs_main` is held for the duration of the call
- `target_quality` is always the uint64 maximum (unused)
- `block_hash` is the tip hash; it must be echoed in `submit_nonce` and is the staleness indicator

### 2. External Mining

**External miner responsibilities:**
1. Read plot files from disk
2. Calculate scoop based on generation signature and height
3. Find nonce with best deadline
4. Submit to node via `submit_nonce`

**Plot File Format:**
- Based on POC2 format (Burstcoin)
- Enhanced with security fixes and scalability improvements

**Miner Implementation:** External (e.g., based on Scavenger)

### 3. Nonce Submission and Validation

**RPC Command:** `submit_nonce`

**Parameters:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optional)
```

- `raw_quality` is advisory: the node recomputes the quality and does not use the submitted value
- `coinbase_outputs` is an optional pool payout split, an array of `{address, amount_sat}`

**Result:** `{ "raw_quality": ..., "poc_time": ... }` (computed quality and Time Bended forge time in seconds)

**Validation Flow (Optimized Order):**

#### Step 1: Fast Format Validation
```cpp
// Account ID: 40 hex chars = 20 bytes
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex chars = 32 bytes
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Step 2: Context Acquisition
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Returns: height, generation_signature, base_target, block_hash
```

**Locking:** `cs_main` acquired briefly during context acquisition and wallet verification

#### Step 3: Context Validation
```cpp
// Height check
if (height != context.height) reject;

// Block hash check
if (block_hash != context.block_hash) reject;

// Generation signature check
if (submitted_gen_sig != context.generation_signature) reject;

// Base target check
if (base_target != context.base_target) reject;
```

#### Step 4: Wallet Verification
```cpp
// Determine effective signer (considering assignments)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Check every loaded wallet for the effective signer's private key
// haveAccountKey() returns Available, Locked or Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Assignment Support:** Plot owner may assign forging rights to another address. Wallet must have key for the effective signer, not necessarily the plot owner. One wallet with an available key is sufficient; a locked wallet is reported separately so the operator can unlock it.

#### Step 5: Compression Validation
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Step 6: Proof Validation
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bytes
    block_height,
    nonce,
    seed,                // 32 bytes
    compression,
    &result             // Output: quality
);
```

**Algorithm:**
1. Decode generation signature from hex
2. Calculate quality at specified compression level
3. Compute raw deadline = quality / base_target (no threshold check)
4. Return raw quality value

**Implementation:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Step 7: Time Bending Calculation
```cpp
// Raw difficulty-adjusted deadline (seconds)
uint64_t raw_deadline = quality / base_target;

// Time-bended deadline (seconds), returned to the miner as poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time Bending Formula:**
```
Y = scale * (X^(1/3))
where:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Purpose:** Transforms exponential to Weibull (shape k=3) distribution. Very good solutions forge later (the network has time to scan its disks) and poor solutions forge sooner. This shortens long blocks while keeping the 120-second average.

**Implementation:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Step 8: Forger Submission
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // sole staleness indicator
    coinbase_outputs  // optional pool payout split (empty = single output)
);
```

**Queue-Based Design:**
- Submission added to queue (rejected if queue full — `MAX_QUEUE_SIZE` = 1000, error `"Submission queue is full, please try again later"`)
- RPC returns immediately
- Worker thread processes asynchronously

**Implementation:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Forger Queue Processing

**Architecture:**
- Single persistent worker thread
- FIFO submission queue
- Forging state guarded by `m_forging_mutex` (written by the worker thread, read by the defensive-forge callback from validation)
- `cs_main` taken only briefly, never held while waiting

**Worker Thread Main Loop:**
```cpp
while (!shutdown) {
    // 1. Defensive forge request (highest priority)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Check for queued submissions
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Wait for deadline or new submission
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // wakes at least every 30 seconds
    }
}
```

**Defensive Forging:** When a competing block for the same tip arrives, validation calls `TryDefensiveForge()` through a registered callback. If the local solution has better (lower) quality, the worker forges immediately instead of waiting for its deadline, and the incoming block is rejected with `"pocx-defensive-forge"`. See [Chapter 5: Timing and Security](5-timing-security.md#defensive-forging-mechanism).

**ProcessSubmission Logic:**
```
1. Get fresh context: GetNewBlockContext(*chainman)

2. Staleness check (silent discard):
   - block_hash mismatch → discard (covers height, gen_sig, and reorgs)

3. Calculate Time Bended deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Quality comparison (lower = better):
   - If quality >= current_best for the same tip → discard

5. Update forging state:
   - Cancel existing forging (if better found)
   - Store: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Calculate: forge_time = tip_block_time + deadline
   - Store tip hash for reorg detection
```

**Implementation:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Deadline Wait and Block Forging

**WaitForDeadlineOrNewSubmission:**

**Wait Conditions:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**When Deadline Reached - Fresh Context Validation:**
```
1. Get current context: GetNewBlockContext(*chainman)

2. Tip hash validation (covers height, gen_sig, and reorgs):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Base target edge case:
   if (forging_base_target != current_base_target) {
       // Recalculate deadline with new base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Wait again
   }

4. All valid → ForgeBlock()
```

**ForgeBlock Process:**

```
1. Determine effective signer (assignment support):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Create coinbase script:
   coinbase_script = P2WPKH(effective_signer);  // Pays effective signer

3. Create block template:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Optional pool payout split:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // remainder to effective signer

5. Add PoCX proof:
   block.pocxProof.account_id = plot_address;    // Original plot address
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Recalculate merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Defensive forging only: move nTime forward to the original deadline (before signing)

8. Sign block (wallet->signPoCXBlock):
   // Use effective signer's key (may be different from plot owner)
   block.vchPubKey = effective_signer_pubkey;    // set first, the block hash covers it
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Submit to chain:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Result handling:
   if (accepted) {
       log_success();
       reset_forging_state();  // Ready for next block
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementation:**
- Orchestration: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Steps 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Signing: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Key Design Decisions:**
- Coinbase pays the effective signer by default (one output, respects assignments); an optional `coinbase_outputs` split pays the listed outputs and sends the remainder to the effective signer. The coinbase destination is not consensus-enforced
- Proof contains original plot address (for validation)
- Signature from effective signer's key (ownership proof)
- Template creation includes mempool transactions automatically

---

## Block Validation

### Incoming Block Validation Flow

When a block is received from the network or submitted locally, it undergoes validation in multiple stages:

### Stage 1: Header Validation (CheckBlockHeader)

**Context-Free Validation:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX Validation (when ENABLE_POCX defined, fCheckPOW set and height > 0):**

1. **Signature Validation**: Verify block signature via `VerifyPoCXBlockCompactSignature()` (error: `"bad-pocx-sig"`)
2. **Compression Range Check**: Verify `compression` within bounds from `GetPoCXCompressionBounds()` (error: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Full PoC proof validation via `ValidateProofOfCapacity()` (error: `"bad-pocx-proof"`)
4. **Quality Match**: Submitted quality must match computed quality (error: `"bad-pocx-quality-mismatch"`)

Steps 3 and 4 are skipped when `skip_pocx_proof` is set, i.e. the header's proof was already validated (batch validation during header sync, `src/pocx/consensus/batch_validation.cpp`). On regtest a deterministic synthetic proof is accepted in their place (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementation:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Stage 2: Block Validation (CheckBlock)

**Validates:**
- Merkle root correctness
- Transaction validity
- Coinbase requirements
- Block size limits
- Standard Bitcoin consensus rules

**Implementation:** `src/validation.cpp:CheckBlock()`

### Stage 3: Contextual Header Validation (ContextualCheckBlockHeader)

**PoCX-Specific Validation:**

```cpp
#ifdef ENABLE_POCX
    // Step 1: Validate block height
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Step 2: Validate generation signature
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Step 3: Validate base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Step 4: Timestamp not too far in the future (MAX_FUTURE_BLOCK_TIME = 15 seconds)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Step 5: Timestamp does not go backwards
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Step 6: Verify deadline timing (time-bended deadline <= elapsed time)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Step 7: Defensive forging (not a validity rule, peer is not punished)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Validation Steps:**
1. **Height:** Must be previous height + 1
2. **Generation Signature:** Must match calculated value from previous block
3. **Base Target:** Must match pre-computed value from previous block
4. **Future Limit:** Timestamp at most 15 seconds ahead of the local clock
5. **Monotonic Time:** Timestamp not earlier than the previous block's
6. **Deadline Timing:** Time-bended deadline must be ≤ elapsed time
7. **Defensive Forging:** Block is declined if the local forger holds a better solution for the same tip (see [Chapter 5](5-timing-security.md#defensive-forging-mechanism))

**Implementation:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Stage 4: Block Connection (ConnectBlock)

**Full Contextual Validation:**

```cpp
#ifdef ENABLE_POCX
    // Extended signature validation with assignment support
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Extended Signature Validation:**
1. Perform basic signature validation
2. Extract account ID from recovered pubkey
3. Get effective signer for plot address: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verify pubkey account matches effective signer

**Assignment Logic:**
```cpp
// Pure function: the caller resolves the assignment via
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) and passes it in
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Return assigned signer
    }

    return plotAddress;  // No assignment - plot owner signs
}
```

**Implementation:**
- Connection: `src/validation.cpp:ConnectBlock()`
- Extended validation: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Assignment logic: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Stage 5: Chain Activation

**ProcessNewBlock Flow:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validate and store to disk
    2. ActivateBestChain → Update chain tip if this is best chain
    3. Notify network of new block
```

**Implementation:** `src/validation.cpp:ProcessNewBlock()`

### Validation Summary

**Complete Validation Path:**
```
Receive Block
    ↓
CheckBlockHeader (signature, compression, PoC proof, quality match)
    ↓
CheckBlock (transactions, merkle)
    ↓
ContextualCheckBlockHeader (height, gen sig, base target, deadline)
    ↓
ConnectBlock (extended signature with assignments, state transitions)
    ↓
ActivateBestChain (reorg handling, chain extension)
    ↓
Network Propagation
```

---

## Assignment System

### Overview

Assignments allow plot owners to delegate forging rights to other addresses while maintaining plot ownership.

**Use Cases:**
- Pool mining (plots assign to pool address)
- Cold storage (mining key separate from plot ownership)
- Multi-party mining (shared infrastructure)

### Assignment Architecture

**OP_RETURN-Only Design:**
- Assignments stored in OP_RETURN outputs (no UTXO)
- No spending requirements (no dust, no fees for holding)
- Tracked in CCoinsViewCache extended state
- Activated after delay period (default: 30 blocks; 4 on regtest)

**Assignment States:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // No assignment exists
    ASSIGNING = 1,   // Assignment pending activation (delay period)
    ASSIGNED = 2,    // Assignment active, forging allowed
    REVOKING = 3,    // Revocation pending (delay period, still active)
    REVOKED = 4      // Revocation complete, assignment no longer active
};
```

### Creating Assignments

**Transaction Format:**
```cpp
Transaction {
    inputs: [...]  // at least one P2WPKH input from the plot address (proves ownership)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // one 44-byte push (ASSIGNMENT_MARKER)
    ]
}
```

**Validation Rules:**
1. Input must be signed by plot owner (proves ownership): a P2WPKH input from the plot address signed with plain SIGHASH_ALL
2. OP_RETURN contains valid assignment data
3. Plot must be UNASSIGNED or REVOKED
4. No duplicate pending assignments in mempool, and at most one assignment per plot in a block
5. Minimum transaction fee paid

**Activation:**
- Assignment becomes ASSIGNING at confirmation height
- Becomes ASSIGNED after delay period (4 blocks regtest, 30 blocks mainnet)
- Delay prevents quick reassignments during block races

**Implementation:** `src/pocx/assignments/opcodes.h`, validation in ConnectBlock

### Revoking Assignments

**Transaction Format:**
```cpp
Transaction {
    inputs: [...]  // at least one P2WPKH input from the plot address (proves ownership)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // one 24-byte push (REVOCATION_MARKER)
    ]
}
```

**Validation Rules:**
1. Same ownership proof as for assignments
2. Plot must be ASSIGNED (error: `"cannot-revoke-inactive"`); an assignment still in its activation delay cannot be revoked
3. At most one revocation per plot in a block, and not in the same block as an assignment for that plot

**Effect:**
- State transitions to REVOKING
- After `nForgingRevocationDelay` blocks (720 mainnet, 8 regtest), transitions to REVOKED
- Plot owner can forge again after revocation becomes effective
- Can create new assignment afterward

### Assignment Validation During Mining

**Effective Signer Determination:**
```cpp
// In submit_nonce validation
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// In block forging
coinbase_script = P2WPKH(effective_signer);  // Reward goes here by default

// In block signature
signature = effective_signer_key.SignCompact(hash);  // Must sign with effective signer
```

**Block Validation:**
```cpp
// In VerifyPoCXBlockCompactSignature (extended)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Key Properties:**
- Proof always contains original plot address
- Signature must be from effective signer
- Coinbase pays effective signer by default (optional `coinbase_outputs` split, remainder to effective signer; not consensus-enforced)
- Validation uses assignment state at block height

---

## Network Propagation

### Block Announcement

**Standard Bitcoin P2P Protocol:**
1. Forged block submitted via `ProcessNewBlock()`
2. Block validated and added to chain
3. Network notification: `m_options.signals->BlockConnected()`
4. P2P layer broadcasts block to peers

**Implementation:** Standard Bitcoin Core net_processing

### Block Relay

**Compact Blocks (BIP 152):**
- Used for efficient block propagation
- Only transaction IDs sent initially
- Peers request missing transactions

**Full Block Relay:**
- Fallback when compact blocks fail
- Complete block data transmitted

### Chain Reorganizations

**Reorg Handling:**
```cpp
// In forger worker thread
if (current_tip_hash != stored_tip_hash) {
    // Chain reorganization detected
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blockchain-Level:**
- Standard Bitcoin Core reorg handling
- Best chain determined by chainwork
- Disconnected blocks returned to mempool

---

## Technical Details

### Deadlock Prevention

**ABBA Deadlock Pattern (Prevented):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Solution:**
1. **submit_nonce:** `cs_main` taken briefly twice, never held during proof validation
   - `GetNewBlockContext()` handles locking internally
   - Second short acquisition for the assignment lookup
   - All validation before forger submission

2. **Forger:** Queue-based architecture
   - Single worker thread (joined on shutdown)
   - Fresh context on every access
   - `cs_main` only taken for short tip lookups, never while holding `cs_wallet`

3. **Wallet checks:** Performed before expensive operations
   - Early rejection if no key available
   - Separate from blockchain state access

### Performance Optimizations

**Fast-Fail Validation:**
```
1. Format checks (immediate)
2. Context validation (lightweight)
3. Wallet verification (local)
4. Proof validation (expensive SIMD)
```

**Single Context Fetch:**
- One `GetNewBlockContext()` call per submission
- Cache results for multiple checks
- One further short cs_main acquisition (assignment lookup in the RPC, tip time in the forger)

**Queue Efficiency:**
- Lightweight submission structure
- No base_target/deadline in queue (recalculated fresh)
- Minimal memory footprint

### Staleness Handling

**"Stupid" Forger Design:**
- No validation-interface event subscriptions (the only hook is the defensive-forge callback invoked from header validation)
- Lazy validation when needed
- Silent discards of stale submissions

**Benefits:**
- Simple architecture
- No complex synchronization
- Robust against edge cases

**Edge Cases Handled:**
- Tip hash changes (new block, new height, new generation signature) → discard
- Base target changes → recalculate deadline
- Reorgs → reset forging state

### Cryptographic Details

**Generation Signature:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Block Signature Hash:**
```cpp
// Uses HashWriter (double-SHA256) with Bitcoin serialization (length-prefixed strings)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Compact Signature Format:**
- 65 bytes: [recovery_id][r][s]
- Allows public key recovery
- Used for space efficiency

**Account ID:**
- 20-byte HASH160 of compressed public key
- Same 20-byte key hash as a P2WPKH witness program; PoCX accepts only P2WPKH (bech32) addresses

### Known Limitations

1. No performance metrics (submission rates, deadline distributions)
2. No detailed error categorization for miners
3. Limited forger status querying (current deadline, queue depth)

---

## Code References

**Core Implementations:**
- RPC Interface: `src/pocx/rpc/mining.cpp`
- Forger Queue: `src/pocx/mining/scheduler.cpp`
- Proof Validation: `src/pocx/consensus/proof.cpp`
- Signature Validation: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Block Validation: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Assignment Logic: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Context Management: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Data Structures:**
- Block Format: `src/primitives/block.h`
- Consensus Parameters: `src/consensus/params.h`
- Assignment Tracking: `src/coins.h` (CCoinsViewCache extensions)

---

## Appendix: Algorithm Specifications

### Time Bending Formula

**Mathematical Definition:**
```
raw_deadline = quality / base_target  (raw)

time_bended_deadline = scale * (raw_deadline)^(1/3)

where:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementation:**
- Fixed-point arithmetic (Q42 format)
- Integer-only cube root calculation
- Optimized for 256-bit arithmetic

### Quality Calculation

**Process:**
1. Derive the scoop index (0–4095) from the generation signature and height
2. Obtain that scoop of the nonce at the claimed scaling level: a miner reads it from the plot, a validator regenerates it (XOR of 2^level base nonces)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. The result is the quality (lower is better)

**Scaling:**
- Level X0: POC2 baseline (theoretical)
- Level X1: XOR-transpose baseline
- Level Xn: 2^(n-1) × X1 work embedded
- Higher scaling = more plot generation work

### Base Target Adjustment

**Every block adjustment:**
1. Calculate moving average of recent base targets
2. Calculate actual timespan vs target timespan for rolling window
3. Adjust base target proportionally
4. Clamp to prevent extreme swings

**Formula:**
```
avg_base_target = moving_average(recent base targets)

// Hybrid correction: wall-clock time adjusted by bended deadlines
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target of each block in the window (its raw, unbended deadline)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // never easier than genesis
new_base_target = max(new_base_target, 1)
```

The block following genesis uses the genesis base target unchanged.

---

*This documentation reflects the PoCX consensus implementation as of v31.3.1-pocx (December 2026).*

---

[← Previous: Plot Format](2-plot-format.md) | [📘 Table of Contents](index.md) | [Next: Forging Assignments →](4-forging-assignments.md)
