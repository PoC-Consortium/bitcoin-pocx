[← Nakaraan: Format ng Plot](2-plot-format.md) | [📘 Talaan ng mga Nilalaman](index.md) | [Susunod: Mga Forging Assignment →](4-forging-assignments.md)

---

# Kabanata 3: Proseso ng Bitcoin-PoCX Consensus at Mining

Kumpletong teknikal na ispesipikasyon ng mekanismo ng PoCX (Proof of Capacity neXt generation) consensus at proseso ng mining na naka-integrate sa Bitcoin Core.

---

## Talaan ng mga Nilalaman

1. [Pangkalahatang-tanaw](#pangkalahatang-tanaw)
2. [Arkitektura ng Consensus](#arkitektura-ng-consensus)
3. [Proseso ng Mining](#proseso-ng-mining)
4. [Validation ng Block](#validation-ng-block)
5. [Sistema ng Assignment](#sistema-ng-assignment)
6. [Pagpapakalat sa Network](#pagpapakalat-sa-network)
7. [Mga Teknikal na Detalye](#mga-teknikal-na-detalye)
8. [Appendix: Mga Algorithm Specification](#appendix-mga-algorithm-specification)

---

## Pangkalahatang-tanaw

Nagpapatupad ang Bitcoin-PoCX ng purong mekanismo ng Proof of Capacity consensus bilang kumpletong kapalit ng Proof of Work ng Bitcoin. Ito ay isang bagong chain na walang mga kinakailangan sa backward compatibility.

**Mga Pangunahing Katangian:**
- **Energy Efficient:** Ang mining ay gumagamit ng mga pre-generated plot file sa halip na computational hashing
- **Time-Bended na mga Deadline:** Pagbabago ng distribution (exponential→Weibull, shape k=3) na nagpapababa ng variance ng block time habang pinapanatili ang 120-segundong average
- **Suporta sa Assignment:** Ang mga may-ari ng plot ay maaaring magdelega ng mga karapatan sa forging sa ibang mga address
- **Native C++ Integration:** Ang mga cryptographic algorithm ay naka-implement sa C++ para sa consensus validation

**Daloy ng Mining:**
```
External Miner → get_mining_info → Kalkulahin ang Nonce → submit_nonce →
Forger Queue → Deadline Wait → Block Forging → Network Propagation →
Block Validation → Chain Extension
```

---

## Arkitektura ng Consensus

### Istruktura ng Block

Pinapalawak ng mga PoCX block ang istruktura ng block ng Bitcoin na may karagdagang mga field ng consensus:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plot seed (32 byte)
    std::array<uint8_t, 20> account_id;       // Plot address (20-byte hash160)
    uint32_t compression;                     // Scaling level; dapat nasa loob ng [min, target] para sa block height (1-2 sa ngayon, 7 ang pinakamataas)
    uint64_t nonce;                           // Mining nonce (64-bit)
    uint64_t quality;                         // Claimed quality (PoC hash output)
};

class CBlockHeader {
    // Mga standard Bitcoin field
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Mga field ng PoCX consensus (pumapalit sa nBits at nNonce)
    int nHeight;                              // Block height (context-free validation)
    uint256 generationSignature;              // Generation signature (mining entropy)
    uint64_t nBaseTarget;                     // Difficulty parameter (inverse difficulty)
    PoCXProof pocxProof;                      // Mining proof

    // Mga field ng block signature
    std::array<uint8_t, 33> vchPubKey;        // Compressed public key (33 byte)
    std::array<uint8_t, 65> vchSignature;     // Compact signature (65 byte)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Mga transaksyon
};
```

**Tandaan:** Ang signature (`vchSignature`) ay hindi kasama sa block hash computation upang maiwasan ang malleability.

**Implementasyon:** `src/primitives/block.h`

### Ang Generation Signature

Ang generation signature ay lumilikha ng mining entropy at pumipigil sa mga precomputation attack.

**Kalkulasyon:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis Block:** Gumagamit ng hardcoded initial generation signature

**Implementasyon:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (tinatawag mula sa `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Ang Base Target (Difficulty)

Ang base target ay ang kabaligtaran ng difficulty - mas mataas na halaga ay nangangahulugan ng mas madaling mining.

**Algorithm ng Pagsasaayos:**
- Target na block time: 120 segundo (lahat ng network)
- Pagitan ng pagsasaayos: Bawat block
- Gumagamit ng moving average ng mga kamakailang base target
- Naka-clamp upang maiwasan ang matitinding pagbabago ng difficulty

**Implementasyon:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (kinakalkula sa `src/node/blockstorage.cpp` kapag ginagawa ang isang block index entry at naka-cache bilang `CBlockIndex::nNextBaseTarget`); laki ng window sa `src/consensus/params.h`

### Mga Scaling Level

Sinusuportahan ng PoCX ang scalable proof-of-work sa mga plot file sa pamamagitan ng mga scaling level (Xn).

Sa code, mga RPC field at pangalan ng error, ang scaling level ay tinatawag na *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Iisa ang ibig sabihin ng dalawang salita.

**Mga Dynamic Bound:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimum na tinatanggap na level
    uint32_t nPoCXTargetCompression;  // Inirerekomendang level
};
```

**Iskedyul ng Pagtaas ng Scaling:**
- Sa mga halving 1, 3, 7, 15 at 31 (humigit-kumulang taon 4, 12, 28, 60 at 124), tumataas nang tig-1 ang minimum at ang target na level
- Pinapanatili ang safety margin sa pagitan ng plot creation at lookup cost
- Maximum na scaling level: 7 (target = min + 1, kung saan ang min ay hanggang 6 lamang)

**Implementasyon:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Proseso ng Mining

### 1. Pagkuha ng Mining Information

**RPC Command:** `get_mining_info`

**Proseso:**
1. Tawagan ang `GetNewBlockContext(chainman)` upang kunin ang kasalukuyang blockchain state
2. Kalkulahin ang mga dynamic compression bound para sa kasalukuyang height
3. Ibalik ang mga mining parameter

**Tugon:**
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

Ang mga field na partikular sa PoCX lamang ang ipinapakita. Dala rin ng tugon ang mga standard na field ng `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, at opsyonal na `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementasyon:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Mga Tala:**
- Ang `cs_main` ay hinahawakan sa buong tagal ng call
- Ang `target_quality` ay laging ang uint64 maximum (hindi ginagamit)
- Ang `block_hash` ay ang hash ng tip; dapat itong ibalik nang eksakto sa `submit_nonce` at ito ang staleness indicator

### 2. External na Mining

**Mga responsibilidad ng external miner:**
1. Magbasa ng mga plot file mula sa disk
2. Kalkulahin ang scoop batay sa generation signature at height
3. Maghanap ng nonce na may pinakamahusay na deadline
4. Isumite sa node sa pamamagitan ng `submit_nonce`

**Format ng Plot File:**
- Batay sa POC2 format (Burstcoin)
- Pinahusay ng mga security fix at scalability improvement

**Implementasyon ng Miner:** External (hal., batay sa Scavenger)

### 3. Pagsusumite at Validation ng Nonce

**RPC Command:** `submit_nonce`

**Mga Parameter:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optional)
```

- Ang `raw_quality` ay advisory lamang: kinakalkula ulit ng node ang quality at hindi ginagamit ang isinumiteng halaga
- Ang `coinbase_outputs` ay isang opsyonal na hati ng payout ng pool, isang array ng `{address, amount_sat}`

**Resulta:** `{ "raw_quality": ..., "poc_time": ... }` (kinalkulang quality at Time Bended forge time sa segundo)

**Daloy ng Validation (Na-optimize na Pagkakasunud-sunod):**

#### Hakbang 1: Mabilis na Format Validation
```cpp
// Account ID: 40 hex char = 20 byte
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex char = 32 byte
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Hakbang 2: Context Acquisition
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Nagbabalik ng: height, generation_signature, base_target, block_hash
```

**Locking:** Ang `cs_main` ay kinukuha nang sandali sa panahon ng context acquisition at wallet verification

#### Hakbang 3: Context Validation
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

#### Hakbang 4: Wallet Verification
```cpp
// Tukuyin ang effective signer (isinasaalang-alang ang mga assignment)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Suriin ang bawat naka-load na wallet para sa private key ng effective signer
// Nagbabalik ang haveAccountKey() ng Available, Locked o Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Suporta sa Assignment:** Maaaring mag-assign ang may-ari ng plot ng mga karapatan sa forging sa ibang address. Ang wallet ay dapat may key para sa effective signer, hindi kinakailangang ang may-ari ng plot. Sapat na ang isang wallet na may available na key; ang naka-lock na wallet ay hiwalay na iniuulat upang ma-unlock ito ng operator.

#### Hakbang 5: Compression Validation
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Hakbang 6: Proof Validation
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 byte
    block_height,
    nonce,
    seed,                // 32 byte
    compression,
    &result             // Output: quality
);
```

**Algorithm:**
1. I-decode ang generation signature mula sa hex
2. Kalkulahin ang quality sa tinukoy na scaling level
3. Kalkulahin ang raw deadline = quality / base_target (walang threshold check)
4. Ibalik ang raw quality value

**Implementasyon:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Hakbang 7: Kalkulasyon ng Time Bending
```cpp
// Raw difficulty-adjusted deadline (segundo)
uint64_t raw_deadline = quality / base_target;

// Time-bended deadline (segundo), ibinabalik sa miner bilang poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Formula ng Time Bending:**
```
Y = scale * (X^(1/3))
kung saan:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Layunin:** Binabago ang exponential sa Weibull (shape k=3) distribution. Ang mga napakagandang solusyon ay nag-fo-forge nang mas huli (may oras ang network na i-scan ang mga disk nito) at ang mga mahinang solusyon ay nag-fo-forge nang mas maaga. Pinaiikli nito ang mahahabang block habang pinapanatili ang 120-segundong average.

**Implementasyon:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Hakbang 8: Pagsusumite sa Forger
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // sole staleness indicator
    coinbase_outputs  // opsyonal na hati ng payout ng pool (walang laman = isang output)
);
```

**Queue-Based na Disenyo:**
- Ang pagsusumite ay idinadagdag sa queue (tinatanggihan kung puno ang queue — `MAX_QUEUE_SIZE` = 1000, error `"Submission queue is full, please try again later"`)
- Ang RPC ay bumabalik kaagad
- Ang worker thread ay nagpoproseso nang asynchronous

**Implementasyon:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Pagpoproseso ng Forger Queue

**Arkitektura:**
- Isang persistent worker thread
- FIFO na submission queue
- Ang forging state ay protektado ng `m_forging_mutex` (isinusulat ng worker thread, binabasa ng defensive-forge callback mula sa validation)
- Ang `cs_main` ay kinukuha lamang nang sandali, hindi kailanman hinahawakan habang naghihintay

**Main Loop ng Worker Thread:**
```cpp
while (!shutdown) {
    // 1. Defensive forge request (pinakamataas na priyoridad)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Suriin kung may queued submission
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Maghintay ng deadline o bagong submission
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // gumigising nang hindi bababa sa bawat 30 segundo
    }
}
```

**Defensive Forging:** Kapag dumating ang isang nakikipagkumpitensyang block para sa parehong tip, tinatawag ng validation ang `TryDefensiveForge()` sa pamamagitan ng isang nakarehistrong callback. Kung ang lokal na solusyon ay may mas mahusay (mas mababang) quality, agad na nag-fo-forge ang worker sa halip na hintayin ang deadline nito, at ang papasok na block ay tinatanggihan gamit ang `"pocx-defensive-forge"`. Tingnan ang [Kabanata 5: Sinkronisasyon ng Oras at Seguridad](5-timing-security.md#mekanismo-ng-defensive-forging).

**Lohika ng ProcessSubmission:**
```
1. Kumuha ng fresh context: GetNewBlockContext(*chainman)

2. Staleness check (tahimik na pag-discard):
   - block_hash mismatch → discard (sinasaklaw ang height, gen_sig, at mga reorg)

3. Kalkulahin ang Time Bended deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Paghahambing ng quality (mas mababa = mas mahusay):
   - Kung quality >= current_best para sa parehong tip → discard

5. I-update ang forging state:
   - Kanselahin ang kasalukuyang forging (kung may nakitang mas mabuti)
   - I-store: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Kalkulahin: forge_time = tip_block_time + deadline
   - I-store ang tip hash para sa reorg detection
```

**Implementasyon:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Paghihintay ng Deadline at Block Forging

**WaitForDeadlineOrNewSubmission:**

**Mga Kondisyon ng Paghihintay:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Kapag Naabot ang Deadline - Fresh Context Validation:**
```
1. Kumuha ng kasalukuyang context: GetNewBlockContext(*chainman)

2. Tip hash validation (sinasaklaw ang height, gen_sig, at mga reorg):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Base target edge case:
   if (forging_base_target != current_base_target) {
       // Kalkulahin ulit ang deadline gamit ang bagong base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Maghintay ulit
   }

4. Lahat valid → ForgeBlock()
```

**Proseso ng ForgeBlock:**

```
1. Tukuyin ang effective signer (suporta sa assignment):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Gumawa ng coinbase script:
   coinbase_script = P2WPKH(effective_signer);  // Nagbabayad sa effective signer

3. Gumawa ng block template:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Opsyonal na hati ng payout ng pool:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // ang natitira ay sa effective signer

5. Idagdag ang PoCX proof:
   block.pocxProof.account_id = plot_address;    // Orihinal na plot address
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Kalkulahin ulit ang merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Defensive forging lamang: iusad ang nTime sa orihinal na deadline (bago lumagda)

8. Lagdaan ang block (wallet->signPoCXBlock):
   // Gamitin ang key ng effective signer (maaaring iba sa may-ari ng plot)
   block.vchPubKey = effective_signer_pubkey;    // itinatakda muna, saklaw ito ng block hash
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Isumite sa chain:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Paghawak ng resulta:
   if (accepted) {
       log_success();
       reset_forging_state();  // Handa na para sa susunod na block
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementasyon:**
- Orchestration: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Mga Hakbang 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Paglagda: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Mga Pangunahing Desisyon sa Disenyo:**
- Bilang default, ang coinbase ay nagbabayad sa effective signer (isang output, iginagalang ang mga assignment); ang opsyonal na `coinbase_outputs` split ay nagbabayad sa mga nakalistang output at ipinapadala ang natitira sa effective signer. Ang destinasyon ng coinbase ay hindi ipinapatupad ng consensus
- Ang proof ay naglalaman ng orihinal na plot address (para sa validation)
- Ang signature ay mula sa key ng effective signer (patunay ng pagmamay-ari)
- Ang template creation ay awtomatikong kasama ang mga mempool transaction

---

## Validation ng Block

### Daloy ng Validation ng Incoming Block

Kapag ang isang block ay natanggap mula sa network o isinumite nang lokal, ito ay dumadaan sa validation sa maraming yugto:

### Yugto 1: Header Validation (CheckBlockHeader)

**Context-Free na Validation:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX Validation (kapag naka-define ang ENABLE_POCX, naka-set ang fCheckPOW at height > 0):**

1. **Signature Validation**: I-verify ang block signature sa pamamagitan ng `VerifyPoCXBlockCompactSignature()` (error: `"bad-pocx-sig"`)
2. **Compression Range Check**: I-verify na ang `compression` ay nasa loob ng mga bound mula sa `GetPoCXCompressionBounds()` (error: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Buong PoC proof validation sa pamamagitan ng `ValidateProofOfCapacity()` (error: `"bad-pocx-proof"`)
4. **Quality Match**: Ang isinumiteng quality ay dapat tumugma sa kinalkulang quality (error: `"bad-pocx-quality-mismatch"`)

Nilalaktawan ang mga hakbang 3 at 4 kapag naka-set ang `skip_pocx_proof`, ibig sabihin ay na-validate na ang proof ng header (batch validation habang header sync, `src/pocx/consensus/batch_validation.cpp`). Sa regtest, isang deterministic na synthetic proof ang tinatanggap kapalit ng mga ito (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementasyon:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Yugto 2: Block Validation (CheckBlock)

**Mga Vine-validate:**
- Kawastuhan ng merkle root
- Validity ng transaksyon
- Mga kinakailangan sa coinbase
- Mga limitasyon sa laki ng block
- Mga standard Bitcoin consensus rule

**Implementasyon:** `src/validation.cpp:CheckBlock()`

### Yugto 3: Contextual Header Validation (ContextualCheckBlockHeader)

**Validation na Partikular sa PoCX:**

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

    // Hakbang 4: Ang timestamp ay hindi masyadong malayo sa hinaharap (MAX_FUTURE_BLOCK_TIME = 15 segundo)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Hakbang 5: Ang timestamp ay hindi umaatras
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Hakbang 6: I-verify ang deadline timing (time-bended deadline <= lumipas na oras)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Hakbang 7: Defensive forging (hindi isang validity rule, hindi pinaparusahan ang peer)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Mga Hakbang sa Validation:**
1. **Height:** Dapat ay nakaraang height + 1
2. **Generation Signature:** Dapat tumugma sa kinalkulang halaga mula sa nakaraang block
3. **Base Target:** Dapat tumugma sa pre-computed na halaga mula sa nakaraang block
4. **Limitasyon sa Hinaharap:** Ang timestamp ay hindi hihigit sa 15 segundo na nauuna sa lokal na orasan
5. **Monotonic na Oras:** Ang timestamp ay hindi mas maaga kaysa sa timestamp ng nakaraang block
6. **Deadline Timing:** Ang time-bended deadline ay dapat ≤ lumipas na oras
7. **Defensive Forging:** Tinatanggihan ang block kung ang lokal na forger ay may mas mahusay na solusyon para sa parehong tip (tingnan ang [Kabanata 5](5-timing-security.md#mekanismo-ng-defensive-forging))

**Implementasyon:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Yugto 4: Block Connection (ConnectBlock)

**Buong Contextual Validation:**

```cpp
#ifdef ENABLE_POCX
    // Pinahabang signature validation na may suporta sa assignment
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Pinahabang Signature Validation:**
1. Gawin ang pangunahing signature validation
2. I-extract ang account ID mula sa recovered pubkey
3. Kunin ang effective signer para sa plot address: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. I-verify na ang pubkey account ay tumutugma sa effective signer

**Lohika ng Assignment:**
```cpp
// Purong function: nireresolba ng caller ang assignment sa pamamagitan ng
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) at ipinapasa ito
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Ibalik ang assigned signer
    }

    return plotAddress;  // Walang assignment - ang may-ari ng plot ang lumalagda
}
```

**Implementasyon:**
- Connection: `src/validation.cpp:ConnectBlock()`
- Pinahabang validation: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Lohika ng assignment: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Yugto 5: Chain Activation

**Daloy ng ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → I-validate at i-store sa disk
    2. ActivateBestChain → I-update ang chain tip kung ito ang pinakamahusay na chain
    3. Abisuhan ang network ng bagong block
```

**Implementasyon:** `src/validation.cpp:ProcessNewBlock()`

### Buod ng Validation

**Kumpletong Validation Path:**
```
Tanggapin ang Block
    ↓
CheckBlockHeader (signature, compression, PoC proof, quality match)
    ↓
CheckBlock (transaksyon, merkle)
    ↓
ContextualCheckBlockHeader (height, gen sig, base target, deadline)
    ↓
ConnectBlock (pinahabang signature na may mga assignment, state transition)
    ↓
ActivateBestChain (paghawak ng reorg, chain extension)
    ↓
Network Propagation
```

---

## Sistema ng Assignment

### Pangkalahatang-tanaw

Pinapayagan ng mga assignment ang mga may-ari ng plot na magdelega ng mga karapatan sa forging sa ibang mga address habang pinapanatili ang pagmamay-ari ng plot.

**Mga Kaso ng Paggamit:**
- Pool mining (ang mga plot ay nag-a-assign sa pool address)
- Cold storage (ang mining key ay hiwalay sa pagmamay-ari ng plot)
- Multi-party mining (pinagsasaluhang imprastraktura)

### Arkitektura ng Assignment

**OP_RETURN-Only na Disenyo:**
- Ang mga assignment ay naka-store sa mga OP_RETURN output (walang UTXO)
- Walang mga kinakailangan sa paggastos (walang dust, walang bayarin para sa paghawak)
- Sinusubaybayan sa pinahabang state ng CCoinsViewCache
- Nag-a-activate pagkatapos ng delay period (default: 30 block; 4 sa regtest)

**Mga Assignment State:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Walang assignment
    ASSIGNING = 1,   // Assignment na naghihintay ng activation (delay period)
    ASSIGNED = 2,    // Assignment active, pinapayagan ang forging
    REVOKING = 3,    // Revocation pending (delay period, aktibo pa rin)
    REVOKED = 4      // Revocation complete, hindi na aktibo ang assignment
};
```

### Paggawa ng mga Assignment

**Format ng Transaksyon:**
```cpp
Transaction {
    inputs: [...]  // kahit isang P2WPKH input mula sa plot address (pinapatunayan ang pagmamay-ari)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // isang 44-byte push (ASSIGNMENT_MARKER)
    ]
}
```

**Mga Panuntunan sa Validation:**
1. Ang input ay dapat nilagdaan ng may-ari ng plot (pinapatunayan ang pagmamay-ari): isang P2WPKH input mula sa plot address na nilagdaan gamit ang plain SIGHASH_ALL
2. Ang OP_RETURN ay naglalaman ng valid na assignment data
3. Ang plot ay dapat UNASSIGNED o REVOKED
4. Walang duplicate pending assignment sa mempool, at hindi hihigit sa isang assignment bawat plot sa isang block
5. Naibayad na ang minimum transaction fee

**Activation:**
- Ang assignment ay nagiging ASSIGNING sa confirmation height
- Nagiging ASSIGNED pagkatapos ng delay period (4 block regtest, 30 block mainnet)
- Pinipigilan ng delay ang mabilis na reassignment sa panahon ng block race

**Implementasyon:** `src/pocx/assignments/opcodes.h`, validation sa ConnectBlock

### Pag-revoke ng mga Assignment

**Format ng Transaksyon:**
```cpp
Transaction {
    inputs: [...]  // kahit isang P2WPKH input mula sa plot address (pinapatunayan ang pagmamay-ari)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // isang 24-byte push (REVOCATION_MARKER)
    ]
}
```

**Mga Panuntunan sa Validation:**
1. Parehong patunay ng pagmamay-ari gaya ng sa mga assignment
2. Ang plot ay dapat ASSIGNED (error: `"cannot-revoke-inactive"`); ang assignment na nasa activation delay pa nito ay hindi maaaring i-revoke
3. Hindi hihigit sa isang revocation bawat plot sa isang block, at hindi sa parehong block ng isang assignment para sa plot na iyon

**Epekto:**
- Ang state ay lumilipat sa REVOKING
- Pagkatapos ng `nForgingRevocationDelay` na mga block (720 mainnet, 8 regtest), lumilipat sa REVOKED
- Ang may-ari ng plot ay maaaring mag-forge muli kapag nagkabisa na ang revocation
- Maaaring gumawa ng bagong assignment pagkatapos

### Assignment Validation Habang Mining

**Pagtukoy ng Effective Signer:**
```cpp
// Sa submit_nonce validation
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Sa block forging
coinbase_script = P2WPKH(effective_signer);  // Papunta dito ang reward bilang default

// Sa block signature
signature = effective_signer_key.SignCompact(hash);  // Dapat lagdaan gamit ang effective signer
```

**Block Validation:**
```cpp
// Sa VerifyPoCXBlockCompactSignature (pinahaba)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Mga Pangunahing Katangian:**
- Ang proof ay laging naglalaman ng orihinal na plot address
- Ang signature ay dapat mula sa effective signer
- Ang coinbase ay nagbabayad sa effective signer bilang default (opsyonal na `coinbase_outputs` split, ang natitira ay sa effective signer; hindi ipinapatupad ng consensus)
- Ang validation ay gumagamit ng assignment state sa block height

---

## Pagpapakalat sa Network

### Pag-anunsyo ng Block

**Standard na Bitcoin P2P Protocol:**
1. Ang forged block ay isinumite sa pamamagitan ng `ProcessNewBlock()`
2. Ang block ay na-validate at idinagdag sa chain
3. Abiso sa network: `m_options.signals->BlockConnected()`
4. I-broadcast ng P2P layer ang block sa mga peer

**Implementasyon:** Standard Bitcoin Core net_processing

### Pag-relay ng Block

**Compact Blocks (BIP 152):**
- Ginagamit para sa mahusay na pagpapakalat ng block
- Ang mga transaction ID lamang ang ipinapadala sa simula
- Humihiling ang mga peer ng mga nawawalang transaksyon

**Buong Block Relay:**
- Fallback kapag nabigo ang compact block
- Buong block data ang ipinapadala

### Mga Chain Reorganization

**Paghawak ng Reorg:**
```cpp
// Sa forger worker thread
if (current_tip_hash != stored_tip_hash) {
    // Na-detect ang chain reorganization
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blockchain-Level:**
- Standard na paghawak ng reorg ng Bitcoin Core
- Tinutukoy ang pinakamahusay na chain sa pamamagitan ng chainwork
- Ang mga nadisconnect na block ay bumabalik sa mempool

---

## Mga Teknikal na Detalye

### Pag-iwas sa Deadlock

**ABBA Deadlock Pattern (Napigilan):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Solusyon:**
1. **submit_nonce:** Ang `cs_main` ay kinukuha nang sandali nang dalawang beses, hindi kailanman hinahawakan habang nagaganap ang proof validation
   - Ang `GetNewBlockContext()` ay hinahawakan ang locking sa loob
   - Pangalawang maikling acquisition para sa assignment lookup
   - Lahat ng validation bago ang forger submission

2. **Forger:** Queue-based na arkitektura
   - Isang worker thread (jino-join sa shutdown)
   - Fresh context sa bawat access
   - Ang `cs_main` ay kinukuha lamang para sa maiikling tip lookup, hindi kailanman habang hawak ang `cs_wallet`

3. **Mga wallet check:** Ginagawa bago ang mga mahal na operasyon
   - Maagang rejection kung walang available na key
   - Hiwalay sa blockchain state access

### Mga Performance Optimization

**Fast-Fail Validation:**
```
1. Mga format check (agad)
2. Context validation (magaan)
3. Wallet verification (lokal)
4. Proof validation (mahal na SIMD)
```

**Isang Context Fetch:**
- Isang `GetNewBlockContext()` call bawat submission
- I-cache ang mga resulta para sa maraming pagsusuri
- Isa pang maikling cs_main acquisition (assignment lookup sa RPC, tip time sa forger)

**Kahusayan ng Queue:**
- Magaang submission structure
- Walang base_target/deadline sa queue (kinakalkula ulit nang fresh)
- Minimal na memory footprint

### Paghawak ng Staleness

**Disenyong "Stupid" Forger:**
- Walang mga validation-interface event subscription (ang tanging hook ay ang defensive-forge callback na tinatawag mula sa header validation)
- Lazy validation kung kailan kailangan
- Tahimik na pag-discard ng mga stale submission

**Mga Benepisyo:**
- Simpleng arkitektura
- Walang kumplikadong synchronization
- Matibay laban sa mga edge case

**Mga Edge Case na Hinahawakan:**
- Mga pagbabago sa tip hash (bagong block, bagong height, bagong generation signature) → discard
- Mga pagbabago sa base target → kalkulahin ulit ang deadline
- Mga reorg → reset ang forging state

### Mga Cryptographic na Detalye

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

**Format ng Compact Signature:**
- 65 byte: [recovery_id][r][s]
- Pinapayagan ang public key recovery
- Ginagamit para sa space efficiency

**Account ID:**
- 20-byte HASH160 ng compressed public key
- Parehong 20-byte na key hash gaya ng isang P2WPKH witness program; tanging mga P2WPKH (bech32) address ang tinatanggap ng PoCX

### Mga Kilalang Limitasyon

1. Walang mga performance metric (submission rate, deadline distribution)
2. Walang detalyadong error categorization para sa mga miner
3. Limitadong forger status querying (kasalukuyang deadline, queue depth)

---

## Mga Sanggunian ng Code

**Mga Core Implementation:**
- RPC Interface: `src/pocx/rpc/mining.cpp`
- Forger Queue: `src/pocx/mining/scheduler.cpp`
- Proof Validation: `src/pocx/consensus/proof.cpp`
- Signature Validation: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Block Validation: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Lohika ng Assignment: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Context Management: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Mga Data Structure:**
- Format ng Block: `src/primitives/block.h`
- Mga Parameter ng Consensus: `src/consensus/params.h`
- Assignment Tracking: `src/coins.h` (mga extension ng CCoinsViewCache)

---

## Appendix: Mga Algorithm Specification

### Formula ng Time Bending

**Mathematical na Depinisyon:**
```
raw_deadline = quality / base_target  (raw)

time_bended_deadline = scale * (raw_deadline)^(1/3)

kung saan:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementasyon:**
- Fixed-point arithmetic (format na Q42)
- Integer-only na kalkulasyon ng cube root
- Na-optimize para sa 256-bit arithmetic

### Kalkulasyon ng Quality

**Proseso:**
1. Hanguin ang scoop index (0–4095) mula sa generation signature at height
2. Kunin ang scoop na iyon ng nonce sa idineklarang scaling level: binabasa ito ng miner mula sa plot, nire-regenerate ito ng validator (XOR ng 2^level na base nonce)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Ang resulta ay ang quality (mas mababa, mas mabuti)

**Scaling:**
- Level X0: POC2 baseline (teoretikal)
- Level X1: XOR-transpose baseline
- Level Xn: 2^(n-1) × X1 work na naka-embed
- Mas mataas na scaling = mas maraming plot generation work

### Pagsasaayos ng Base Target

**Bawat block na adjustment:**
1. Kalkulahin ang moving average ng mga kamakailang base target
2. Kalkulahin ang aktwal na timespan kumpara sa target timespan para sa rolling window
3. Ayusin ang base target nang proporsyonal
4. I-clamp upang maiwasan ang matitinding pagbabago

**Formula:**
```
avg_base_target = moving_average(mga kamakailang base target)

// Hybrid correction: wall-clock time na inaayos ng mga bended deadline
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target ng bawat block sa window (ang raw, hindi bended na deadline nito)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // hindi kailanman mas madali kaysa genesis
new_base_target = max(new_base_target, 1)
```

Ang block na kasunod ng genesis ay gumagamit ng genesis base target nang walang pagbabago.

---

*Sinasalamin ng dokumentasyong ito ang implementasyon ng PoCX consensus sa bersyong v31.3.1-pocx (Disyembre 2026).*

---

[← Nakaraan: Format ng Plot](2-plot-format.md) | [📘 Talaan ng mga Nilalaman](index.md) | [Susunod: Mga Forging Assignment →](4-forging-assignments.md)
