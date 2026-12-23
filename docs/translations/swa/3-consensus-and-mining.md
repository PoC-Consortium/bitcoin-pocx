[← Iliyotangulia: Muundo wa Plot](2-plot-format.md) | [Yaliyomo](index.md) | [Inayofuata: Ugawaji wa Ufuaji →](4-forging-assignments.md)

---

# Sura ya 3: Makubaliano na Mchakato wa Uchimbaji wa Bitcoin-PoCX

Maelezo kamili ya kiufundi ya utaratibu wa makubaliano ya PoCX (Proof of Capacity neXt generation) na mchakato wa uchimbaji uliounganishwa katika Bitcoin Core.

---

## Yaliyomo

1. [Muhtasari](#muhtasari)
2. [Muundo wa Makubaliano](#muundo-wa-makubaliano)
3. [Mchakato wa Uchimbaji](#mchakato-wa-uchimbaji)
4. [Uthibitishaji wa Bloku](#uthibitishaji-wa-bloku)
5. [Mfumo wa Ugawaji](#mfumo-wa-ugawaji)
6. [Usambazaji wa Mtandao](#usambazaji-wa-mtandao)
7. [Maelezo ya Kiufundi](#maelezo-ya-kiufundi)
8. [Kiambatisho: Maelezo ya Algorithm](#kiambatisho-maelezo-ya-algorithm)

---

## Muhtasari

Bitcoin-PoCX inatekeleza utaratibu safi wa makubaliano ya Proof of Capacity kama mbadala kamili wa Proof of Work ya Bitcoin. Huu ni mnyororo mpya bila mahitaji ya utangamano wa nyuma.

**Sifa Muhimu:**
- **Ufanisi wa Nishati:** Uchimbaji unatumia faili za plot zilizozalishwa mapema badala ya hashing ya kompyuta
- **Deadline Zilizopindwa Muda:** Ubadilishaji wa usambazaji (exponential→Weibull, kipimo cha umbo k=3) unapunguza tofauti ya muda wa bloku huku ukidumisha wastani wa sekunde 120
- **Msaada wa Ugawaji:** Wamiliki wa plot wanaweza kukabidhi haki za ufuaji kwa anwani nyingine
- **Muungano wa Asili wa C++:** Algorithm za kriptografia zimetekelezwa katika C++ kwa uthibitishaji wa makubaliano

**Mtiririko wa Uchimbaji:**
```
Mchimbaji wa Nje → get_mining_info → Hesabu Nonce → submit_nonce →
Foleni ya Ufuaji → Kusubiri Deadline → Kufua Bloku → Usambazaji wa Mtandao →
Uthibitishaji wa Bloku → Kuendeleza Mnyororo
```

---

## Muundo wa Makubaliano

### Muundo wa Bloku

Bloku za PoCX zinaendeleza muundo wa bloku wa Bitcoin na sehemu za ziada za makubaliano:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Mbegu ya plot (byte 32)
    std::array<uint8_t, 20> account_id;       // Anwani ya plot (hash160 ya byte 20)
    uint32_t compression;                     // Kiwango cha upanuzi; lazima kiwe ndani ya [min, target] kwa urefu wa bloku (1-2 leo, 7 upeo)
    uint64_t nonce;                           // Nonce ya uchimbaji (64-bit)
    uint64_t quality;                         // Ubora uliodaiwa (matokeo ya hash ya PoC)
};

class CBlockHeader {
    // Sehemu za kawaida za Bitcoin
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Sehemu za makubaliano ya PoCX (zinabadilisha nBits na nNonce)
    int nHeight;                              // Urefu wa bloku (uthibitishaji bila muktadha)
    uint256 generationSignature;              // Sahihi ya uzalishaji (entropi ya uchimbaji)
    uint64_t nBaseTarget;                     // Kigezo cha ugumu (ugumu wa kinyume)
    PoCXProof pocxProof;                      // Uthibitisho wa uchimbaji

    // Sehemu za sahihi ya bloku
    std::array<uint8_t, 33> vchPubKey;        // Ufunguo wa umma uliokandamizwa (byte 33)
    std::array<uint8_t, 65> vchSignature;     // Sahihi iliyoshikana (byte 65)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Miamala
};
```

**Kumbuka:** Sahihi (`vchSignature`) imetengwa na hesabu ya hash ya bloku kuzuia malleability.

**Utekelezaji:** `src/primitives/block.h`

### Sahihi ya Uzalishaji

Sahihi ya uzalishaji inaunda entropi ya uchimbaji na kuzuia mashambulizi ya prehesabu.

**Hesabu:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Bloku ya Mwanzo:** Inatumia sahihi ya awali ya uzalishaji iliyosimbwa ngumu

**Utekelezaji:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (inaitwa kutoka `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Lengo la Msingi (Ugumu)

Lengo la msingi ni kinyume cha ugumu - thamani za juu zaidi zinamaanisha uchimbaji rahisi zaidi.

**Algorithm ya Marekebisho:**
- Lengo la muda wa bloku: sekunde 120 (mitandao yote)
- Muda wa marekebisho: Kila bloku
- Inatumia wastani unaosogea wa lengo la msingi la hivi karibuni
- Imezuiwa kuzuia mabadiliko makubwa ya ugumu

**Utekelezaji:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (huhesabiwa katika `src/node/blockstorage.cpp` wakati ingizo la faharasa ya bloku linapoundwa na kuhifadhiwa kama `CBlockIndex::nNextBaseTarget`); ukubwa wa dirisha katika `src/consensus/params.h`

### Viwango vya Upanuzi

PoCX inasaidia proof-of-work inayopanuka katika faili za plot kupitia viwango vya upanuzi (Xn).

Katika msimbo, sehemu za RPC na majina ya makosa, kiwango cha upanuzi kinaitwa *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Maneno hayo mawili yanamaanisha kitu kilekile.

**Mipaka Inayobadilika:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Kiwango cha chini kinachokubaliwa
    uint32_t nPoCXTargetCompression;  // Kiwango kinachopendekezwa
};
```

**Ratiba ya Kuongeza Upanuzi:**
- Katika halving 1, 3, 7, 15 na 31 (takriban miaka 4, 12, 28, 60 na 124) kiwango cha chini na kiwango cha lengo kila kimoja kinapanda kwa 1
- Inadumisha ukingo wa usalama kati ya gharama za kuunda plot na kutafuta
- Kiwango cha juu cha upanuzi: 7 (lengo = cha chini + 1, huku cha chini kikikomea 6)

**Utekelezaji:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Mchakato wa Uchimbaji

### 1. Kupata Habari za Uchimbaji

**Amri ya RPC:** `get_mining_info`

**Mchakato:**
1. Ita `GetNewBlockContext(chainman)` kupata hali ya sasa ya blockchain
2. Hesabu mipaka ya ukandamizaji inayobadilika kwa urefu wa sasa
3. Rudisha vigezo vya uchimbaji

**Jibu:**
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

Ni sehemu mahususi za PoCX pekee zinazoonyeshwa. Jibu pia lina sehemu za kawaida za `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, na kwa hiari `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Utekelezaji:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Madokezo:**
- `cs_main` inashikiliwa kwa muda wote wa wito
- `target_quality` daima ni thamani ya juu kabisa ya uint64 (haitumiki)
- `block_hash` ni hash ya ncha; lazima irudishwe katika `submit_nonce` na ndiyo kiashiria cha uchakavu

### 2. Uchimbaji wa Nje

**Majukumu ya mchimbaji wa nje:**
1. Soma faili za plot kutoka diski
2. Hesabu scoop kulingana na sahihi ya uzalishaji na urefu
3. Pata nonce yenye deadline bora zaidi
4. Wasilisha kwa nodi kupitia `submit_nonce`

**Muundo wa Faili ya Plot:**
- Imejengwa juu ya muundo wa POC2 (Burstcoin)
- Imeongezwa na marekebisho ya usalama na uboreshaji wa upanuzi

**Utekelezaji wa Mchimbaji:** Wa nje (k.m., uliojengwa juu ya Scavenger)

### 3. Uwasilishaji na Uthibitishaji wa Nonce

**Amri ya RPC:** `submit_nonce`

**Vigezo:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (hiari)
```

- `raw_quality` ni ya ushauri tu: nodi inahesabu ubora upya na haitumii thamani iliyowasilishwa
- `coinbase_outputs` ni mgawanyo wa hiari wa malipo ya dimbwi, safu ya `{address, amount_sat}`

**Matokeo:** `{ "raw_quality": ..., "poc_time": ... }` (ubora uliohesabiwa na muda wa ufuaji uliopindwa kwa sekunde)

**Mtiririko wa Uthibitishaji (Mpangilio Ulioboreshwa):**

#### Hatua ya 1: Uthibitishaji wa Haraka wa Muundo
```cpp
// Account ID: herufi 40 za hex = byte 20
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Mbegu: herufi 64 za hex = byte 32
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Hatua ya 2: Kupata Muktadha
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Inarudisha: height, generation_signature, base_target, block_hash
```

**Kufunga:** `cs_main` inachukuliwa kwa muda mfupi wakati wa kupata muktadha na uthibitishaji wa pochi

#### Hatua ya 3: Uthibitishaji wa Muktadha
```cpp
// Ukaguzi wa urefu
if (height != context.height) reject;

// Ukaguzi wa hash ya bloku
if (block_hash != context.block_hash) reject;

// Ukaguzi wa sahihi ya uzalishaji
if (submitted_gen_sig != context.generation_signature) reject;

// Ukaguzi wa lengo la msingi
if (base_target != context.base_target) reject;
```

#### Hatua ya 4: Uthibitishaji wa Pochi
```cpp
// Tambua msaini anayefanya kazi (ukizingatia ugawaji)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Angalia kila pochi iliyopakiwa kwa ufunguo wa kibinafsi wa msaini anayefanya kazi
// haveAccountKey() inarudisha Available, Locked au Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Msaada wa Ugawaji:** Mmiliki wa plot anaweza kukabidhi haki za ufuaji kwa anwani nyingine. Pochi lazima iwe na ufunguo wa msaini anayefanya kazi, sio lazima mmiliki wa plot. Pochi moja yenye ufunguo unaopatikana inatosha; pochi iliyofungwa inaripotiwa kando ili mwendeshaji aweze kuifungua.

#### Hatua ya 5: Uthibitishaji wa Ukandamizaji
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Hatua ya 6: Uthibitishaji wa Uthibitisho
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // byte 20
    block_height,
    nonce,
    seed,                // byte 32
    compression,
    &result             // Matokeo: quality
);
```

**Algorithm:**
1. Decode sahihi ya uzalishaji kutoka hex
2. Hesabu ubora katika kiwango cha ukandamizaji kilichotajwa
3. Hesabu deadline ghafi = quality / base_target (hakuna ukaguzi wa kizingiti)
4. Rudisha thamani ya ubora ghafi

**Utekelezaji:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Hatua ya 7: Hesabu ya Kupinda Muda
```cpp
// Deadline ghafi iliyorekebishwa na ugumu (sekunde)
uint64_t raw_deadline = quality / base_target;

// Deadline iliyopindwa muda (sekunde), inayorudishwa kwa mchimbaji kama poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Fomula ya Kupinda Muda:**
```
Y = scale * (X^(1/3))
ambapo:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Madhumuni:** Inabadilisha usambazaji wa exponential kuwa Weibull (kipimo cha umbo k=3). Suluhisho nzuri sana zinafua baadaye (mtandao una muda wa kuchanganua diski zake) na suluhisho duni zinafua mapema zaidi. Hii inafupisha bloku ndefu huku ikidumisha wastani wa sekunde 120.

**Utekelezaji:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Hatua ya 8: Uwasilishaji kwa Ufuaji
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // kiashiria pekee cha uchakavu
    coinbase_outputs  // mgawanyo wa hiari wa malipo ya dimbwi (tupu = tokeo moja)
);
```

**Usanifu wa Foleni:**
- Uwasilishaji unaongezwa kwenye foleni (unakataliwa ikiwa foleni imejaa — `MAX_QUEUE_SIZE` = 1000, kosa `"Submission queue is full, please try again later"`)
- RPC inarudi mara moja
- Thread ya mfanyakazi inachakata kwa asynchronous

**Utekelezaji:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Uchakataji wa Foleni ya Ufuaji

**Muundo:**
- Thread moja ya mfanyakazi inayoendelea
- Foleni ya uwasilishaji ya FIFO
- Hali ya ufuaji inalindwa na `m_forging_mutex` (inaandikwa na thread ya mfanyakazi, inasomwa na callback ya ufuaji wa kujilinda kutoka kwenye uthibitishaji)
- `cs_main` inachukuliwa kwa muda mfupi tu, haishikiliwi kamwe wakati wa kusubiri

**Mzunguko Mkuu wa Thread ya Mfanyakazi:**
```cpp
while (!shutdown) {
    // 1. Ombi la ufuaji wa kujilinda (kipaumbele cha juu zaidi)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Angalia kwa uwasilishaji uliofanya foleni
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Subiri deadline au uwasilishaji mpya
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // inaamka angalau kila sekunde 30
    }
}
```

**Ufuaji wa Kujilinda:** Bloku inayoshindana kwa ncha ileile inapofika, uthibitishaji unaita `TryDefensiveForge()` kupitia callback iliyosajiliwa. Ikiwa suluhisho la ndani lina ubora bora (wa chini), mfanyakazi anafua mara moja badala ya kusubiri deadline yake, na bloku inayoingia inakataliwa kwa `"pocx-defensive-forge"`. Tazama [Sura ya 5: Usawazishaji wa Muda na Usalama](5-timing-security.md#utaratibu-wa-ufuaji-wa-kujilinda).

**Mantiki ya ProcessSubmission:**
```
1. Pata muktadha mpya: GetNewBlockContext(*chainman)

2. Ukaguzi wa uchakavu (kutupa kimya):
   - block_hash hailingani → tupa (inajumuisha urefu, gen_sig, na reorg)

3. Hesabu deadline iliyopindwa muda:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Ulinganisho wa ubora (chini = bora):
   - Ikiwa quality >= current_best kwa ncha ileile → tupa

5. Sasisha hali ya ufuaji:
   - Ghairi ufuaji uliopo (ikiwa bora imepatikana)
   - Hifadhi: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Hesabu: forge_time = tip_block_time + deadline
   - Hifadhi hash ya ncha kwa kugundua reorg
```

**Utekelezaji:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Kusubiri Deadline na Kufua Bloku

**WaitForDeadlineOrNewSubmission:**

**Masharti ya Kusubiri:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Deadline Inapofikiwa - Uthibitishaji wa Muktadha Mpya:**
```
1. Pata muktadha wa sasa: GetNewBlockContext(*chainman)

2. Uthibitishaji wa hash ya ncha (unajumuisha urefu, gen_sig, na reorg):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Kesi ya ukingo wa lengo la msingi:
   if (forging_base_target != current_base_target) {
       // Hesabu tena deadline na lengo la msingi jipya
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Subiri tena
   }

4. Yote ni halali → ForgeBlock()
```

**Mchakato wa ForgeBlock:**

```
1. Tambua msaini anayefanya kazi (msaada wa ugawaji):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Unda script ya coinbase:
   coinbase_script = P2WPKH(effective_signer);  // Inalipa msaini anayefanya kazi

3. Unda template ya bloku:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Mgawanyo wa hiari wa malipo ya dimbwi:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // salio kwa msaini anayefanya kazi

5. Ongeza uthibitisho wa PoCX:
   block.pocxProof.account_id = plot_address;    // Anwani ya awali ya plot
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Hesabu tena mzizi wa merkle:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Ufuaji wa kujilinda pekee: sogeza nTime mbele hadi deadline ya awali (kabla ya kusaini)

8. Saini bloku (wallet->signPoCXBlock):
   // Tumia ufunguo wa msaini anayefanya kazi (inaweza kuwa tofauti na mmiliki wa plot)
   block.vchPubKey = effective_signer_pubkey;    // inawekwa kwanza, hash ya bloku inaijumuisha
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Wasilisha kwa mnyororo:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Kushughulikia matokeo:
   if (accepted) {
       log_success();
       reset_forging_state();  // Tayari kwa bloku inayofuata
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Utekelezaji:**
- Uratibu: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Hatua 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Kusaini: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Maamuzi Muhimu ya Usanifu:**
- Coinbase inalipa msaini anayefanya kazi kwa chaguo-msingi (tokeo moja, inaheshimu ugawaji); mgawanyo wa hiari wa `coinbase_outputs` unalipa matokeo yaliyoorodheshwa na kutuma salio kwa msaini anayefanya kazi. Mahali coinbase inapolipwa hapatekelezwi na makubaliano
- Uthibitisho una anwani ya awali ya plot (kwa uthibitishaji)
- Sahihi kutoka kwa ufunguo wa msaini anayefanya kazi (uthibitisho wa umiliki)
- Uundaji wa template unajumuisha miamala ya mempool moja kwa moja

---

## Uthibitishaji wa Bloku

### Mtiririko wa Uthibitishaji wa Bloku Inayoingia

Bloku inapopokewa kutoka mtandao au kuwasilishwa ndani, inakabiliwa na uthibitishaji katika hatua nyingi:

### Hatua ya 1: Uthibitishaji wa Kichwa (CheckBlockHeader)

**Uthibitishaji Bila Muktadha:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Uthibitishaji wa PoCX (wakati ENABLE_POCX imefafanuliwa, fCheckPOW imewekwa na urefu > 0):**

1. **Uthibitishaji wa Sahihi**: Thibitisha sahihi ya bloku kupitia `VerifyPoCXBlockCompactSignature()` (kosa: `"bad-pocx-sig"`)
2. **Ukaguzi wa Anuwai ya Ukandamizaji**: Thibitisha `compression` iko ndani ya mipaka kutoka `GetPoCXCompressionBounds()` (kosa: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Uthibitishaji kamili wa uthibitisho wa PoC kupitia `ValidateProofOfCapacity()` (kosa: `"bad-pocx-proof"`)
4. **Ulinganifu wa Ubora**: Ubora uliowasilishwa lazima ulingane na ubora uliohesabiwa (kosa: `"bad-pocx-quality-mismatch"`)

Hatua 3 na 4 zinarukwa wakati `skip_pocx_proof` imewekwa, yaani uthibitisho wa kichwa ulikwisha thibitishwa (uthibitishaji wa kundi wakati wa usawazishaji wa vichwa, `src/pocx/consensus/batch_validation.cpp`). Kwenye regtest uthibitisho bandia unaoamuliwa kabla (deterministic) unakubaliwa badala yake (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Utekelezaji:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Hatua ya 2: Uthibitishaji wa Bloku (CheckBlock)

**Inathibitisha:**
- Usahihi wa mzizi wa merkle
- Uhalali wa miamala
- Mahitaji ya coinbase
- Vikomo vya ukubwa wa bloku
- Sheria za kawaida za makubaliano ya Bitcoin

**Utekelezaji:** `src/validation.cpp:CheckBlock()`

### Hatua ya 3: Uthibitishaji wa Kichwa kwa Muktadha (ContextualCheckBlockHeader)

**Uthibitishaji Mahususi wa PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Hatua ya 1: Thibitisha urefu wa bloku
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Hatua ya 2: Thibitisha sahihi ya uzalishaji
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Hatua ya 3: Thibitisha lengo la msingi
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Hatua ya 4: Timestamp haiko mbele mno katika wakati ujao (MAX_FUTURE_BLOCK_TIME = sekunde 15)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Hatua ya 5: Timestamp hairudi nyuma
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Hatua ya 6: Thibitisha muda wa deadline (deadline iliyopindwa muda <= muda uliopita)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Hatua ya 7: Ufuaji wa kujilinda (si sheria ya uhalali, mwenzi haadhibiwi)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Hatua za Uthibitishaji:**
1. **Urefu:** Lazima uwe urefu uliotangulia + 1
2. **Sahihi ya Uzalishaji:** Lazima ilingane na thamani iliyohesabiwa kutoka bloku iliyotangulia
3. **Lengo la Msingi:** Lazima lilingane na thamani iliyohesabiwa mapema kutoka bloku iliyotangulia
4. **Kikomo cha Wakati Ujao:** Timestamp isizidi sekunde 15 mbele ya saa ya ndani
5. **Muda Usiorudi Nyuma:** Timestamp isiwe mapema kuliko ya bloku iliyotangulia
6. **Muda wa Deadline:** Deadline iliyopindwa muda lazima iwe ≤ muda uliopita
7. **Ufuaji wa Kujilinda:** Bloku inakataliwa ikiwa mfuaji wa ndani ana suluhisho bora kwa ncha ileile (tazama [Sura ya 5](5-timing-security.md#utaratibu-wa-ufuaji-wa-kujilinda))

**Utekelezaji:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Hatua ya 4: Muunganisho wa Bloku (ConnectBlock)

**Uthibitishaji Kamili kwa Muktadha:**

```cpp
#ifdef ENABLE_POCX
    // Uthibitishaji wa sahihi ulioongezwa na msaada wa ugawaji
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Uthibitishaji wa Sahihi Ulioongezwa:**
1. Fanya uthibitishaji wa msingi wa sahihi
2. Toa kitambulisho cha akaunti kutoka pubkey iliyorejeshwa
3. Pata msaini anayefanya kazi kwa anwani ya plot: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Thibitisha akaunti ya pubkey inalingana na msaini anayefanya kazi

**Mantiki ya Ugawaji:**
```cpp
// Kazi safi (pure function): mwitaji anatatua ugawaji kupitia
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) na kuupitisha
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Rudisha msaini aliyegawiwa
    }

    return plotAddress;  // Hakuna ugawaji - mmiliki wa plot anasaini
}
```

**Utekelezaji:**
- Muunganisho: `src/validation.cpp:ConnectBlock()`
- Uthibitishaji ulioongezwa: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Mantiki ya ugawaji: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Hatua ya 5: Uanzishaji wa Mnyororo

**Mtiririko wa ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Thibitisha na hifadhi kwenye diski
    2. ActivateBestChain → Sasisha ncha ya mnyororo ikiwa huu ni mnyororo bora
    3. Arifu mtandao kuhusu bloku mpya
```

**Utekelezaji:** `src/validation.cpp:ProcessNewBlock()`

### Muhtasari wa Uthibitishaji

**Njia Kamili ya Uthibitishaji:**
```
Pokea Bloku
    ↓
CheckBlockHeader (sahihi, ukandamizaji, uthibitisho wa PoC, ulinganifu wa ubora)
    ↓
CheckBlock (miamala, merkle)
    ↓
ContextualCheckBlockHeader (urefu, gen sig, lengo la msingi, deadline)
    ↓
ConnectBlock (sahihi iliyoongezwa na ugawaji, mabadiliko ya hali)
    ↓
ActivateBestChain (kushughulikia reorg, kuendeleza mnyororo)
    ↓
Usambazaji wa Mtandao
```

---

## Mfumo wa Ugawaji

### Muhtasari

Ugawaji unaruhusu wamiliki wa plot kukabidhi haki za ufuaji kwa anwani nyingine huku wakidumisha umiliki wa plot.

**Matumizi:**
- Uchimbaji wa dimbwi (plot zinagawa kwa anwani ya dimbwi)
- Hifadhi baridi (ufunguo wa uchimbaji tofauti na umiliki wa plot)
- Uchimbaji wa vyama vingi (miundombinu iliyoshirikiwa)

### Muundo wa Ugawaji

**Usanifu wa OP_RETURN Pekee:**
- Ugawaji umehifadhiwa katika matokeo ya OP_RETURN (hakuna UTXO)
- Hakuna mahitaji ya matumizi (hakuna vumbi, hakuna ada za kushikilia)
- Inafuatiliwa katika hali iliyoongezwa ya CCoinsViewCache
- Inawezeshwa baada ya kipindi cha ucheleweshaji (chaguo-msingi: bloku 30; 4 kwenye regtest)

**Hali za Ugawaji:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Hakuna ugawaji uliopo
    ASSIGNING = 1,   // Ugawaji unasubiri uanzishaji (kipindi cha ucheleweshaji)
    ASSIGNED = 2,    // Ugawaji unafanya kazi, ufuaji unaruhusiwa
    REVOKING = 3,    // Kubatilisha kunasubiri (kipindi cha ucheleweshaji, bado inafanya kazi)
    REVOKED = 4      // Kubatilisha kumekamilika, ugawaji haufanyi kazi tena
};
```

### Kuunda Ugawaji

**Muundo wa Muamala:**
```cpp
Transaction {
    inputs: [...]  // angalau ingizo moja la P2WPKH kutoka anwani ya plot (linathibitisha umiliki)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // push moja ya byte 44 (ASSIGNMENT_MARKER)
    ]
}
```

**Sheria za Uthibitishaji:**
1. Ingizo lazima lisainiwe na mmiliki wa plot (linathibitisha umiliki): ingizo la P2WPKH kutoka anwani ya plot lililosainiwa kwa SIGHASH_ALL ya kawaida
2. OP_RETURN ina data halali ya ugawaji
3. Plot lazima iwe UNASSIGNED au REVOKED
4. Hakuna ugawaji unaosubiri unaorudiwa katika mempool, na ugawaji usiozidi mmoja kwa kila plot katika bloku
5. Ada ya chini ya muamala imelipwa

**Uanzishaji:**
- Ugawaji unakuwa ASSIGNING katika urefu wa uthibitisho
- Unakuwa ASSIGNED baada ya kipindi cha ucheleweshaji (bloku 4 regtest, bloku 30 mainnet)
- Ucheleweshaji unazuia ugawaji upya wa haraka wakati wa mashindano ya bloku

**Utekelezaji:** `src/pocx/assignments/opcodes.h`, uthibitishaji katika ConnectBlock

### Kubatilisha Ugawaji

**Muundo wa Muamala:**
```cpp
Transaction {
    inputs: [...]  // angalau ingizo moja la P2WPKH kutoka anwani ya plot (linathibitisha umiliki)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // push moja ya byte 24 (REVOCATION_MARKER)
    ]
}
```

**Sheria za Uthibitishaji:**
1. Uthibitisho wa umiliki uleule kama wa ugawaji
2. Plot lazima iwe ASSIGNED (kosa: `"cannot-revoke-inactive"`); ugawaji ambao bado uko katika ucheleweshaji wa uanzishaji hauwezi kubatilishwa
3. Kubatilisha kusikozidi kumoja kwa kila plot katika bloku, na si katika bloku ileile yenye ugawaji wa plot hiyo

**Athari:**
- Hali inabadilika kuwa REVOKING
- Baada ya bloku `nForgingRevocationDelay` (720 mainnet, 8 regtest), inabadilika kuwa REVOKED
- Mmiliki wa plot anaweza kufua tena baada ya kubatilisha kuanza kutumika
- Anaweza kuunda ugawaji mpya baadaye

### Uthibitishaji wa Ugawaji Wakati wa Uchimbaji

**Uamuzi wa Msaini Anayefanya Kazi:**
```cpp
// Katika uthibitishaji wa submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Katika ufuaji wa bloku
coinbase_script = P2WPKH(effective_signer);  // Zawadi inakwenda hapa kwa chaguo-msingi

// Katika sahihi ya bloku
signature = effective_signer_key.SignCompact(hash);  // Lazima asaini na msaini anayefanya kazi
```

**Uthibitishaji wa Bloku:**
```cpp
// Katika VerifyPoCXBlockCompactSignature (iliyoongezwa)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Sifa Muhimu:**
- Uthibitisho daima una anwani ya awali ya plot
- Sahihi lazima iwe kutoka kwa msaini anayefanya kazi
- Coinbase inalipa msaini anayefanya kazi kwa chaguo-msingi (mgawanyo wa hiari wa `coinbase_outputs`, salio kwa msaini anayefanya kazi; hautekelezwi na makubaliano)
- Uthibitishaji unatumia hali ya ugawaji katika urefu wa bloku

---

## Usambazaji wa Mtandao

### Tangazo la Bloku

**Itifaki ya Kawaida ya P2P ya Bitcoin:**
1. Bloku iliyofuliwa inawasilishwa kupitia `ProcessNewBlock()`
2. Bloku inathibitishwa na kuongezwa kwenye mnyororo
3. Arifa ya mtandao: `m_options.signals->BlockConnected()`
4. Tabaka la P2P linatangaza bloku kwa wenzake

**Utekelezaji:** Net_processing ya kawaida ya Bitcoin Core

### Upitishaji wa Bloku

**Bloku Zilizokandamizwa (BIP 152):**
- Inatumika kwa usambazaji bora wa bloku
- Vitambulisho vya miamala pekee vinatumwa awali
- Wenzake wanaomba miamala inayokosekana

**Upitishaji wa Bloku Kamili:**
- Mbadala wakati bloku zilizokandamizwa zinashindwa
- Data kamili ya bloku inapitishwa

### Upangaji upya wa Mnyororo

**Kushughulikia Reorg:**
```cpp
// Katika thread ya mfanyakazi wa ufuaji
if (current_tip_hash != stored_tip_hash) {
    // Upangaji upya wa mnyororo umegunduliwa
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Ngazi ya Blockchain:**
- Kushughulikia reorg kwa kawaida kwa Bitcoin Core
- Mnyororo bora unaamuliwa na chainwork
- Bloku zilizokataliwa zinarudishwa kwenye mempool

---

## Maelezo ya Kiufundi

### Kuzuia Deadlock

**Muundo wa Deadlock ya ABBA (Umezuiwa):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Suluhisho:**
1. **submit_nonce:** `cs_main` inachukuliwa kwa muda mfupi mara mbili, haishikiliwi kamwe wakati wa uthibitishaji wa uthibitisho
   - `GetNewBlockContext()` inashughulikia kufunga ndani
   - Upataji wa pili mfupi kwa ajili ya kutafuta ugawaji
   - Uthibitishaji wote kabla ya uwasilishaji wa ufuaji

2. **Ufuaji:** Muundo wa msingi wa foleni
   - Thread moja ya mfanyakazi (inaunganishwa kwa join wakati wa kuzima)
   - Muktadha mpya kwa kila ufikiaji
   - `cs_main` inachukuliwa tu kwa utafutaji mfupi wa ncha, kamwe si wakati `cs_wallet` imeshikiliwa

3. **Ukaguzi wa pochi:** Unafanywa kabla ya operesheni ghali
   - Kukataa mapema ikiwa hakuna ufunguo unaopatikana
   - Tofauti na ufikiaji wa hali ya blockchain

### Uboreshaji wa Utendaji

**Uthibitishaji wa Kushindwa Haraka:**
```
1. Ukaguzi wa muundo (mara moja)
2. Uthibitishaji wa muktadha (nyepesi)
3. Uthibitishaji wa pochi (wa ndani)
4. Uthibitishaji wa uthibitisho (SIMD ghali)
```

**Kupata Muktadha Mara Moja:**
- Ito moja ya `GetNewBlockContext()` kwa uwasilishaji
- Hifadhi matokeo kwa ukaguzi mwingi
- Upataji mmoja zaidi mfupi wa cs_main (utafutaji wa ugawaji katika RPC, muda wa ncha katika mfuaji)

**Ufanisi wa Foleni:**
- Muundo wa uwasilishaji nyepesi
- Hakuna base_target/deadline katika foleni (inahesabiwa tena upya)
- Matumizi madogo ya kumbukumbu

### Kushughulikia Uchakavu

**Usanifu wa Ufuaji "Mjinga":**
- Hakuna usajili wa matukio ya validation-interface (ndoano pekee ni callback ya ufuaji wa kujilinda inayoitwa kutoka uthibitishaji wa kichwa)
- Uthibitishaji wa uvivu wakati inahitajika
- Kutupa kimya kwa uwasilishaji chakavu

**Faida:**
- Muundo rahisi
- Hakuna usawazishaji mgumu
- Imara dhidi ya hali za ukingo

**Hali za Ukingo Zinazoshughulikiwa:**
- Mabadiliko ya hash ya ncha (bloku mpya, urefu mpya, sahihi mpya ya uzalishaji) → tupa
- Mabadiliko ya lengo la msingi → hesabu tena deadline
- Reorg → weka upya hali ya ufuaji

### Maelezo ya Kriptografia

**Sahihi ya Uzalishaji:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash ya Sahihi ya Bloku:**
```cpp
// Inatumia HashWriter (double-SHA256) na usanidishaji wa Bitcoin (mifuatano ya herufi yenye kiambishi cha urefu)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Muundo wa Sahihi Iliyoshikana:**
- Byte 65: [recovery_id][r][s]
- Inaruhusu kurejesha ufunguo wa umma
- Inatumika kwa ufanisi wa nafasi

**Kitambulisho cha Akaunti:**
- HASH160 ya byte 20 ya ufunguo wa umma uliokandamizwa
- Ni hash ileile ya ufunguo ya byte 20 kama programu ya shahidi ya P2WPKH; PoCX inakubali anwani za P2WPKH (bech32) pekee

### Vikwazo Vinavyojulikana

1. Hakuna vipimo vya utendaji (viwango vya uwasilishaji, usambazaji wa deadline)
2. Hakuna uainishaji wa kina wa makosa kwa wachimbaji
3. Uulizaji mdogo wa hali ya ufuaji (deadline ya sasa, kina cha foleni)

---

## Marejeleo ya Msimbo

**Utekelezaji wa Msingi:**
- Kiolesura cha RPC: `src/pocx/rpc/mining.cpp`
- Foleni ya Ufuaji: `src/pocx/mining/scheduler.cpp`
- Uthibitishaji wa Uthibitisho: `src/pocx/consensus/proof.cpp`
- Uthibitishaji wa Sahihi: `src/pocx/consensus/signature.cpp`
- Kupinda Muda: `src/pocx/algorithms/time_bending.cpp`
- Uthibitishaji wa Bloku: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Mantiki ya Ugawaji: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Usimamizi wa Muktadha: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Miundo ya Data:**
- Muundo wa Bloku: `src/primitives/block.h`
- Vigezo vya Makubaliano: `src/consensus/params.h`
- Ufuatiliaji wa Ugawaji: `src/coins.h` (viendelezi vya CCoinsViewCache)

---

## Kiambatisho: Maelezo ya Algorithm

### Fomula ya Kupinda Muda

**Ufafanuzi wa Kihisabati:**
```
raw_deadline = quality / base_target  (ghafi)

time_bended_deadline = scale * (raw_deadline)^(1/3)

ambapo:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Utekelezaji:**
- Hesabu za nukta maalum (muundo wa Q42)
- Hesabu ya mzizi wa tatu wa integer pekee
- Imeimarishwa kwa hesabu za 256-bit

### Hesabu ya Ubora

**Mchakato:**
1. Pata fahirisi ya scoop (0–4095) kutoka sahihi ya uzalishaji na urefu
2. Pata scoop hiyo ya nonce katika kiwango cha upanuzi kilichodaiwa: mchimbaji anaisoma kutoka kwenye plot, mthibitishaji anaizalisha upya (XOR ya nonce za msingi 2^level)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Matokeo ndiyo ubora (chini ni bora)

**Upanuzi:**
- Kiwango X0: Msingi wa POC2 (wa kinadharia)
- Kiwango X1: Msingi wa XOR-transpose
- Kiwango Xn: Kazi 2^(n-1) × ya X1 iliyojumuishwa
- Upanuzi wa juu zaidi = kazi zaidi ya uzalishaji wa plot

### Marekebisho ya Lengo la Msingi

**Marekebisho ya kila bloku:**
1. Hesabu wastani unaosogea wa lengo la msingi la hivi karibuni
2. Hesabu muda halisi dhidi ya muda unaolengwa kwa dirisha linalosongelea
3. Rekebisha lengo la msingi kwa uwiano
4. Zuia kuzuia mabadiliko makubwa

**Fomula:**
```
avg_base_target = moving_average(lengo la msingi la hivi karibuni)

// Marekebisho mseto: muda wa saa halisi unaorekebishwa kwa deadline zilizopindwa
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target ya kila bloku katika dirisha (deadline yake ghafi, isiyopindwa)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // kamwe si rahisi kuliko genesis
new_base_target = max(new_base_target, 1)
```

Bloku inayofuata genesis inatumia lengo la msingi la genesis bila mabadiliko.

---

*Nyaraka hizi zinaonyesha utekelezaji wa makubaliano ya PoCX kufikia v31.3.1-pocx (Desemba 2026).*

---

[← Iliyotangulia: Muundo wa Plot](2-plot-format.md) | [Yaliyomo](index.md) | [Inayofuata: Ugawaji wa Ufuaji →](4-forging-assignments.md)
