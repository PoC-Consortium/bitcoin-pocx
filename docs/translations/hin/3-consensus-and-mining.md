[← पिछला: Plot प्रारूप](2-plot-format.md) | [📘 विषय-सूची](index.md) | [अगला: फोर्जिंग असाइनमेंट →](4-forging-assignments.md)

---

# अध्याय 3: Bitcoin-PoCX सहमति और माइनिंग प्रक्रिया

Bitcoin Core में एकीकृत PoCX (Proof of Capacity neXt generation) सहमति तंत्र और माइनिंग प्रक्रिया का संपूर्ण तकनीकी विनिर्देश।

---

## विषय-सूची

1. [अवलोकन](#अवलोकन)
2. [सहमति आर्किटेक्चर](#सहमति-आर्किटेक्चर)
3. [माइनिंग प्रक्रिया](#माइनिंग-प्रक्रिया)
4. [ब्लॉक सत्यापन](#ब्लॉक-सत्यापन)
5. [असाइनमेंट सिस्टम](#असाइनमेंट-सिस्टम)
6. [नेटवर्क प्रसार](#नेटवर्क-प्रसार)
7. [तकनीकी विवरण](#तकनीकी-विवरण)
8. [परिशिष्ट: एल्गोरिथम विनिर्देश](#परिशिष्ट-एल्गोरिथम-विनिर्देश)

---

## अवलोकन

Bitcoin-PoCX Bitcoin के Proof of Work के पूर्ण प्रतिस्थापन के रूप में एक शुद्ध Proof of Capacity सहमति तंत्र लागू करता है। यह पश्चगामी संगतता आवश्यकताओं के बिना एक नई चेन है।

**मुख्य गुण:**
- **ऊर्जा कुशल:** माइनिंग कम्प्यूटेशनल हैशिंग के बजाय पूर्व-उत्पन्न plot फ़ाइलों का उपयोग करती है
- **Time-Bended Deadlines:** वितरण परिवर्तन (घातांकीय→Weibull, आकार k=3) 120-सेकंड का औसत बनाए रखते हुए ब्लॉक समय का विचलन (variance) कम करता है
- **असाइनमेंट समर्थन:** Plot मालिक फोर्जिंग अधिकार अन्य पतों को प्रत्यायोजित कर सकते हैं
- **नेटिव C++ एकीकरण:** सहमति सत्यापन के लिए C++ में लागू क्रिप्टोग्राफिक एल्गोरिथम

**माइनिंग प्रवाह:**
```
बाहरी माइनर → get_mining_info → Nonce गणना → submit_nonce →
फोर्जर कतार → Deadline प्रतीक्षा → ब्लॉक फोर्जिंग → नेटवर्क प्रसार →
ब्लॉक सत्यापन → चेन विस्तार
```

---

## सहमति आर्किटेक्चर

### ब्लॉक संरचना

PoCX ब्लॉक अतिरिक्त सहमति फ़ील्ड के साथ Bitcoin की ब्लॉक संरचना का विस्तार करते हैं:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plot seed (32 बाइट्स)
    std::array<uint8_t, 20> account_id;       // Plot पता (20-बाइट hash160)
    uint32_t compression;                     // स्केलिंग स्तर; ब्लॉक ऊंचाई के लिए [min, target] के भीतर होना चाहिए (आज 1-2, अधिकतम 7)
    uint64_t nonce;                           // माइनिंग nonce (64-bit)
    uint64_t quality;                         // दावा की गई गुणवत्ता (PoC हैश आउटपुट)
};

class CBlockHeader {
    // मानक Bitcoin फ़ील्ड
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX सहमति फ़ील्ड (nBits और nNonce को प्रतिस्थापित करते हैं)
    int nHeight;                              // ब्लॉक ऊंचाई (संदर्भ-मुक्त सत्यापन)
    uint256 generationSignature;              // Generation signature (माइनिंग एन्ट्रॉपी)
    uint64_t nBaseTarget;                     // कठिनाई पैरामीटर (विलोम कठिनाई)
    PoCXProof pocxProof;                      // माइनिंग प्रमाण

    // ब्लॉक हस्ताक्षर फ़ील्ड
    std::array<uint8_t, 33> vchPubKey;        // संपीड़ित सार्वजनिक कुंजी (33 बाइट्स)
    std::array<uint8_t, 65> vchSignature;     // कॉम्पैक्ट हस्ताक्षर (65 बाइट्स)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // लेनदेन
};
```

**नोट:** malleability रोकने के लिए हस्ताक्षर (`vchSignature`) ब्लॉक हैश गणना से बाहर रखा गया है।

**कार्यान्वयन:** `src/primitives/block.h`

### Generation Signature

Generation signature माइनिंग एन्ट्रॉपी बनाता है और precomputation हमलों को रोकता है।

**गणना:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis ब्लॉक:** हार्डकोडेड प्रारंभिक generation signature का उपयोग करता है

**कार्यान्वयन:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (`src/pocx/mining/block_context.cpp:GetNewBlockContext()` से कॉल किया जाता है)

### Base Target (कठिनाई)

Base target कठिनाई का विलोम है - उच्च मान का अर्थ आसान माइनिंग।

**समायोजन एल्गोरिथम:**
- लक्ष्य ब्लॉक समय: 120 सेकंड (सभी नेटवर्क)
- समायोजन अंतराल: प्रत्येक ब्लॉक
- हाल के base targets के मूविंग एवरेज का उपयोग
- अत्यधिक कठिनाई स्विंग रोकने के लिए क्लैंप

**कार्यान्वयन:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (ब्लॉक इंडेक्स प्रविष्टि बनाते समय `src/node/blockstorage.cpp` में गणना की जाती है और `CBlockIndex::nNextBaseTarget` के रूप में कैश की जाती है); विंडो आकार `src/consensus/params.h` में

### स्केलिंग स्तर

PoCX स्केलिंग स्तरों (Xn) के माध्यम से plot फ़ाइलों में स्केलेबल proof-of-work का समर्थन करता है।

कोड, RPC फ़ील्ड और त्रुटि नामों में स्केलिंग स्तर को *compression* कहा जाता है (`compression`, `minimum_compression_level`, `nPoCXMinCompression`)। दोनों शब्दों का अर्थ एक ही है।

**डायनामिक सीमाएं:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // न्यूनतम स्वीकृत स्तर
    uint32_t nPoCXTargetCompression;  // अनुशंसित स्तर
};
```

**स्केलिंग वृद्धि अनुसूची:**
- Halvings 1, 3, 7, 15 और 31 पर (लगभग वर्ष 4, 12, 28, 60 और 124) न्यूनतम और लक्ष्य स्तर दोनों 1 से बढ़ते हैं
- Plot निर्माण और लुकअप लागत के बीच सुरक्षा मार्जिन बनाए रखता है
- अधिकतम स्केलिंग स्तर: 7 (target = min + 1, जहां min की ऊपरी सीमा 6 है)

**कार्यान्वयन:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## माइनिंग प्रक्रिया

### 1. माइनिंग जानकारी पुनर्प्राप्ति

**RPC कमांड:** `get_mining_info`

**प्रक्रिया:**
1. वर्तमान ब्लॉकचेन स्थिति प्राप्त करने के लिए `GetNewBlockContext(chainman)` कॉल करें
2. वर्तमान ऊंचाई के लिए डायनामिक compression सीमाओं की गणना करें
3. माइनिंग पैरामीटर लौटाएं

**प्रतिक्रिया:**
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

केवल PoCX-विशिष्ट फ़ील्ड दिखाए गए हैं। प्रतिक्रिया में मानक `getmininginfo` फ़ील्ड भी होते हैं: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, और वैकल्पिक रूप से `currentblockweight`, `currentblocktx`, `signet_challenge`।

**कार्यान्वयन:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**नोट्स:**
- कॉल की पूरी अवधि के दौरान `cs_main` रखा जाता है
- `target_quality` हमेशा uint64 का अधिकतम मान होता है (अप्रयुक्त)
- `block_hash` टिप हैश है; इसे `submit_nonce` में वापस भेजना आवश्यक है और यही staleness संकेतक है

### 2. बाहरी माइनिंग

**बाहरी माइनर जिम्मेदारियां:**
1. डिस्क से plot फ़ाइलें पढ़ें
2. Generation signature और ऊंचाई के आधार पर scoop गणना करें
3. सर्वोत्तम deadline वाला nonce खोजें
4. `submit_nonce` के माध्यम से नोड को सबमिट करें

**Plot फ़ाइल प्रारूप:**
- POC2 प्रारूप (Burstcoin) पर आधारित
- सुरक्षा सुधार और स्केलेबिलिटी संवर्द्धन के साथ

**माइनर कार्यान्वयन:** बाहरी (जैसे, Scavenger पर आधारित)

### 3. Nonce सबमिशन और सत्यापन

**RPC कमांड:** `submit_nonce`

**पैरामीटर:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (वैकल्पिक)
```

- `raw_quality` केवल सूचनात्मक है: नोड गुणवत्ता की पुनर्गणना करता है और सबमिट किए गए मान का उपयोग नहीं करता
- `coinbase_outputs` एक वैकल्पिक पूल भुगतान विभाजन है, `{address, amount_sat}` की एक array

**परिणाम:** `{ "raw_quality": ..., "poc_time": ... }` (गणना की गई गुणवत्ता और सेकंड में Time Bended फोर्ज समय)

**सत्यापन प्रवाह (अनुकूलित क्रम):**

#### चरण 1: तेज़ प्रारूप सत्यापन
```cpp
// Account ID: 40 हेक्स अक्षर = 20 बाइट्स
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 हेक्स अक्षर = 32 बाइट्स
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### चरण 2: संदर्भ अधिग्रहण
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// लौटाता है: height, generation_signature, base_target, block_hash
```

**लॉकिंग:** संदर्भ अधिग्रहण और वॉलेट सत्यापन के दौरान `cs_main` थोड़ी देर के लिए लिया जाता है

#### चरण 3: संदर्भ सत्यापन
```cpp
// ऊंचाई जांच
if (height != context.height) reject;

// ब्लॉक हैश जांच
if (block_hash != context.block_hash) reject;

// Generation signature जांच
if (submitted_gen_sig != context.generation_signature) reject;

// Base target जांच
if (base_target != context.base_target) reject;
```

#### चरण 4: वॉलेट सत्यापन
```cpp
// प्रभावी हस्ताक्षरकर्ता निर्धारित करें (असाइनमेंट पर विचार करते हुए)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// प्रभावी हस्ताक्षरकर्ता की निजी कुंजी के लिए प्रत्येक लोड किए गए वॉलेट की जांच करें
// haveAccountKey() Available, Locked या Absent लौटाता है
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**असाइनमेंट समर्थन:** Plot मालिक दूसरे पते को फोर्जिंग अधिकार असाइन कर सकता है। वॉलेट के पास प्रभावी हस्ताक्षरकर्ता के लिए कुंजी होनी चाहिए, जरूरी नहीं कि plot मालिक के लिए। उपलब्ध कुंजी वाला एक वॉलेट पर्याप्त है; लॉक किए गए वॉलेट की सूचना अलग से दी जाती है ताकि ऑपरेटर उसे अनलॉक कर सके।

#### चरण 5: Compression सत्यापन
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### चरण 6: प्रमाण सत्यापन
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 बाइट्स
    block_height,
    nonce,
    seed,                // 32 बाइट्स
    compression,
    &result             // आउटपुट: quality
);
```

**एल्गोरिथम:**
1. हेक्स से generation signature डिकोड करें
2. निर्दिष्ट compression स्तर पर गुणवत्ता गणना करें
3. रॉ deadline = quality / base_target गणना करें (कोई थ्रेशोल्ड जांच नहीं)
4. रॉ गुणवत्ता मान लौटाएं

**कार्यान्वयन:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### चरण 7: Time Bending गणना
```cpp
// रॉ कठिनाई-समायोजित deadline (सेकंड)
uint64_t raw_deadline = quality / base_target;

// Time-bended deadline (सेकंड), माइनर को poc_time के रूप में लौटाई जाती है
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time Bending सूत्र:**
```
Y = scale * (X^(1/3))
जहां:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**उद्देश्य:** घातांकीय को Weibull (आकार k=3) वितरण में बदलता है। बहुत अच्छे समाधान बाद में फोर्ज होते हैं (नेटवर्क के पास अपनी डिस्क स्कैन करने का समय होता है) और खराब समाधान जल्दी फोर्ज होते हैं। इससे 120-सेकंड का औसत बनाए रखते हुए लंबे ब्लॉक छोटे हो जाते हैं।

**कार्यान्वयन:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### चरण 8: फोर्जर सबमिशन
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // एकमात्र staleness संकेतक
    coinbase_outputs  // वैकल्पिक पूल भुगतान विभाजन (खाली = एकल आउटपुट)
);
```

**कतार-आधारित डिज़ाइन:**
- सबमिशन कतार में जोड़ा जाता है (कतार भरी होने पर अस्वीकृत — `MAX_QUEUE_SIZE` = 1000, त्रुटि `"Submission queue is full, please try again later"`)
- RPC तुरंत लौटता है
- वर्कर थ्रेड असिंक्रोनस रूप से प्रोसेस करता है

**कार्यान्वयन:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. फोर्जर कतार प्रोसेसिंग

**आर्किटेक्चर:**
- एकल स्थायी वर्कर थ्रेड
- FIFO सबमिशन कतार
- फोर्जिंग स्थिति `m_forging_mutex` द्वारा सुरक्षित (वर्कर थ्रेड द्वारा लिखी जाती है, सत्यापन से आने वाले डिफेंसिव-फोर्ज कॉलबैक द्वारा पढ़ी जाती है)
- `cs_main` केवल थोड़ी देर के लिए लिया जाता है, प्रतीक्षा के दौरान कभी नहीं रखा जाता

**वर्कर थ्रेड मुख्य लूप:**
```cpp
while (!shutdown) {
    // 1. डिफेंसिव फोर्ज अनुरोध (सर्वोच्च प्राथमिकता)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. कतारबद्ध सबमिशन की जांच करें
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Deadline या नए सबमिशन की प्रतीक्षा करें
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // कम से कम हर 30 सेकंड में जागता है
    }
}
```

**डिफेंसिव फोर्जिंग:** जब समान टिप के लिए कोई प्रतिस्पर्धी ब्लॉक आता है, तो सत्यापन एक पंजीकृत कॉलबैक के माध्यम से `TryDefensiveForge()` को कॉल करता है। यदि स्थानीय समाधान की गुणवत्ता बेहतर (कम) है, तो वर्कर अपनी deadline की प्रतीक्षा करने के बजाय तुरंत फोर्ज करता है, और आने वाला ब्लॉक `"pocx-defensive-forge"` के साथ अस्वीकार कर दिया जाता है। देखें [अध्याय 5: समय सिंक्रनाइज़ेशन और सुरक्षा](5-timing-security.md#डिफेंसिव-फोर्जिंग-तंत्र)।

**ProcessSubmission लॉजिक:**
```
1. ताज़ा संदर्भ प्राप्त करें: GetNewBlockContext(*chainman)

2. Staleness जांच (मौन त्याग):
   - block_hash बेमेल → त्याग (ऊंचाई, gen_sig और reorgs को कवर करता है)

3. Time Bended deadline गणना करें:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. गुणवत्ता तुलना (कम = बेहतर):
   - यदि समान टिप के लिए quality >= current_best → त्याग

5. फोर्जिंग स्थिति अपडेट करें:
   - मौजूदा फोर्जिंग रद्द करें (यदि बेहतर मिला)
   - संग्रहीत करें: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - गणना करें: forge_time = tip_block_time + deadline
   - Reorg पहचान के लिए टिप हैश संग्रहीत करें
```

**कार्यान्वयन:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Deadline प्रतीक्षा और ब्लॉक फोर्जिंग

**WaitForDeadlineOrNewSubmission:**

**प्रतीक्षा शर्तें:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**जब Deadline पूरी हो - ताज़ा संदर्भ सत्यापन:**
```
1. वर्तमान संदर्भ प्राप्त करें: GetNewBlockContext(*chainman)

2. टिप हैश सत्यापन (ऊंचाई, gen_sig और reorgs को कवर करता है):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Base target एज केस:
   if (forging_base_target != current_base_target) {
       // नए base target के साथ deadline पुनर्गणना करें
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // फिर से प्रतीक्षा करें
   }

4. सभी वैध → ForgeBlock()
```

**ForgeBlock प्रक्रिया:**

```
1. प्रभावी हस्ताक्षरकर्ता निर्धारित करें (असाइनमेंट समर्थन):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Coinbase स्क्रिप्ट बनाएं:
   coinbase_script = P2WPKH(effective_signer);  // प्रभावी हस्ताक्षरकर्ता को भुगतान

3. ब्लॉक टेम्पलेट बनाएं:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. वैकल्पिक पूल भुगतान विभाजन:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // शेष राशि प्रभावी हस्ताक्षरकर्ता को

5. PoCX प्रमाण जोड़ें:
   block.pocxProof.account_id = plot_address;    // मूल plot पता
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Merkle root पुनर्गणना करें:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. केवल डिफेंसिव फोर्जिंग: nTime को मूल deadline तक आगे बढ़ाएं (हस्ताक्षर से पहले)

8. ब्लॉक पर हस्ताक्षर करें (wallet->signPoCXBlock):
   // प्रभावी हस्ताक्षरकर्ता की कुंजी का उपयोग करें (plot मालिक से भिन्न हो सकती है)
   block.vchPubKey = effective_signer_pubkey;    // पहले सेट करें, ब्लॉक हैश इसे कवर करता है
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. चेन में सबमिट करें:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. परिणाम हैंडलिंग:
   if (accepted) {
       log_success();
       reset_forging_state();  // अगले ब्लॉक के लिए तैयार
   } else {
       log_failure();
       reset_forging_state();
   }
```

**कार्यान्वयन:**
- ऑर्केस्ट्रेशन: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- चरण 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- हस्ताक्षर: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**मुख्य डिज़ाइन निर्णय:**
- Coinbase डिफ़ॉल्ट रूप से प्रभावी हस्ताक्षरकर्ता को भुगतान करता है (एक आउटपुट, असाइनमेंट का सम्मान); वैकल्पिक `coinbase_outputs` विभाजन सूचीबद्ध आउटपुट को भुगतान करता है और शेष राशि प्रभावी हस्ताक्षरकर्ता को भेजता है। Coinbase गंतव्य सहमति द्वारा लागू नहीं किया जाता
- प्रमाण में मूल plot पता होता है (सत्यापन के लिए)
- प्रभावी हस्ताक्षरकर्ता की कुंजी से हस्ताक्षर (स्वामित्व प्रमाण)
- टेम्पलेट निर्माण स्वचालित रूप से mempool लेनदेन शामिल करता है

---

## ब्लॉक सत्यापन

### आने वाले ब्लॉक सत्यापन प्रवाह

जब कोई ब्लॉक नेटवर्क से प्राप्त होता है या स्थानीय रूप से सबमिट किया जाता है, तो यह कई चरणों में सत्यापन से गुजरता है:

### चरण 1: हेडर सत्यापन (CheckBlockHeader)

**संदर्भ-मुक्त सत्यापन:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX सत्यापन (जब ENABLE_POCX परिभाषित हो, fCheckPOW सेट हो और height > 0):**

1. **हस्ताक्षर सत्यापन**: `VerifyPoCXBlockCompactSignature()` के माध्यम से ब्लॉक हस्ताक्षर सत्यापित करें (त्रुटि: `"bad-pocx-sig"`)
2. **Compression रेंज जांच**: सत्यापित करें कि `compression` `GetPoCXCompressionBounds()` की सीमाओं के भीतर है (त्रुटि: `"bad-pocx-compression"`)
3. **Proof of Capacity**: `ValidateProofOfCapacity()` के माध्यम से पूर्ण PoC प्रमाण सत्यापन (त्रुटि: `"bad-pocx-proof"`)
4. **गुणवत्ता मिलान**: सबमिट की गई गुणवत्ता गणना की गई गुणवत्ता से मेल खानी चाहिए (त्रुटि: `"bad-pocx-quality-mismatch"`)

चरण 3 और 4 तब छोड़ दिए जाते हैं जब `skip_pocx_proof` सेट हो, अर्थात हेडर का प्रमाण पहले ही सत्यापित हो चुका हो (हेडर सिंक के दौरान बैच सत्यापन, `src/pocx/consensus/batch_validation.cpp`)। Regtest पर उनके स्थान पर एक नियतात्मक सिंथेटिक प्रमाण स्वीकार किया जाता है (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`)।

**कार्यान्वयन:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### चरण 2: ब्लॉक सत्यापन (CheckBlock)

**सत्यापित करता है:**
- Merkle root शुद्धता
- लेनदेन वैधता
- Coinbase आवश्यकताएं
- ब्लॉक आकार सीमाएं
- मानक Bitcoin सहमति नियम

**कार्यान्वयन:** `src/validation.cpp:CheckBlock()`

### चरण 3: संदर्भात्मक हेडर सत्यापन (ContextualCheckBlockHeader)

**PoCX-विशिष्ट सत्यापन:**

```cpp
#ifdef ENABLE_POCX
    // चरण 1: ब्लॉक ऊंचाई सत्यापित करें
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // चरण 2: Generation signature सत्यापित करें
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // चरण 3: Base target सत्यापित करें
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // चरण 4: टाइमस्टैम्प भविष्य में बहुत आगे नहीं (MAX_FUTURE_BLOCK_TIME = 15 सेकंड)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // चरण 5: टाइमस्टैम्प पीछे नहीं जाता
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // चरण 6: Deadline टाइमिंग सत्यापित करें (time-bended deadline <= बीता हुआ समय)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // चरण 7: डिफेंसिव फोर्जिंग (वैधता नियम नहीं, peer को दंडित नहीं किया जाता)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**सत्यापन चरण:**
1. **ऊंचाई:** पिछली ऊंचाई + 1 होनी चाहिए
2. **Generation Signature:** पिछले ब्लॉक से गणना किए गए मान से मेल खाना चाहिए
3. **Base Target:** पिछले ब्लॉक से पूर्व-गणना किए गए मान से मेल खाना चाहिए
4. **भविष्य सीमा:** टाइमस्टैम्प स्थानीय घड़ी से अधिकतम 15 सेकंड आगे
5. **मोनोटोनिक समय:** टाइमस्टैम्प पिछले ब्लॉक के टाइमस्टैम्प से पहले का नहीं
6. **Deadline टाइमिंग:** Time-bended deadline ≤ बीता हुआ समय होना चाहिए
7. **डिफेंसिव फोर्जिंग:** यदि स्थानीय फोर्जर के पास समान टिप के लिए बेहतर समाधान है तो ब्लॉक अस्वीकार कर दिया जाता है ([अध्याय 5](5-timing-security.md#डिफेंसिव-फोर्जिंग-तंत्र) देखें)

**कार्यान्वयन:** `src/validation.cpp:ContextualCheckBlockHeader()`

### चरण 4: ब्लॉक कनेक्शन (ConnectBlock)

**पूर्ण संदर्भात्मक सत्यापन:**

```cpp
#ifdef ENABLE_POCX
    // असाइनमेंट समर्थन के साथ विस्तारित हस्ताक्षर सत्यापन
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**विस्तारित हस्ताक्षर सत्यापन:**
1. बुनियादी हस्ताक्षर सत्यापन करें
2. पुनर्प्राप्त pubkey से account ID निकालें
3. Plot पते के लिए प्रभावी हस्ताक्षरकर्ता प्राप्त करें: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. सत्यापित करें कि pubkey account प्रभावी हस्ताक्षरकर्ता से मेल खाता है

**असाइनमेंट लॉजिक:**
```cpp
// शुद्ध फ़ंक्शन: कॉलर असाइनमेंट को
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) के माध्यम से हल करके पास करता है
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // असाइन किया गया हस्ताक्षरकर्ता लौटाएं
    }

    return plotAddress;  // कोई असाइनमेंट नहीं - plot मालिक हस्ताक्षर करता है
}
```

**कार्यान्वयन:**
- कनेक्शन: `src/validation.cpp:ConnectBlock()`
- विस्तारित सत्यापन: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- असाइनमेंट लॉजिक: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### चरण 5: चेन सक्रियण

**ProcessNewBlock प्रवाह:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → सत्यापित करें और डिस्क में संग्रहीत करें
    2. ActivateBestChain → यदि यह सर्वोत्तम चेन है तो चेन टिप अपडेट करें
    3. नए ब्लॉक की नेटवर्क को सूचना दें
```

**कार्यान्वयन:** `src/validation.cpp:ProcessNewBlock()`

### सत्यापन सारांश

**पूर्ण सत्यापन पथ:**
```
ब्लॉक प्राप्त करें
    ↓
CheckBlockHeader (हस्ताक्षर, compression, PoC प्रमाण, गुणवत्ता मिलान)
    ↓
CheckBlock (लेनदेन, merkle)
    ↓
ContextualCheckBlockHeader (height, gen sig, base target, deadline)
    ↓
ConnectBlock (असाइनमेंट के साथ विस्तारित हस्ताक्षर, स्थिति संक्रमण)
    ↓
ActivateBestChain (reorg हैंडलिंग, चेन विस्तार)
    ↓
नेटवर्क प्रसार
```

---

## असाइनमेंट सिस्टम

### अवलोकन

असाइनमेंट plot मालिकों को plot स्वामित्व बनाए रखते हुए फोर्जिंग अधिकार अन्य पतों को प्रत्यायोजित करने की अनुमति देते हैं।

**उपयोग के मामले:**
- पूल माइनिंग (plots पूल पते को असाइन करते हैं)
- कोल्ड स्टोरेज (माइनिंग कुंजी plot स्वामित्व से अलग)
- बहु-पक्षीय माइनिंग (साझा बुनियादी ढांचा)

### असाइनमेंट आर्किटेक्चर

**OP_RETURN-केवल डिज़ाइन:**
- असाइनमेंट OP_RETURN आउटपुट में संग्रहीत (कोई UTXO नहीं)
- कोई खर्च आवश्यकताएं नहीं (कोई dust नहीं, होल्डिंग के लिए कोई शुल्क नहीं)
- CCoinsViewCache विस्तारित स्थिति में ट्रैक
- विलंब अवधि के बाद सक्रिय (डिफ़ॉल्ट: 30 ब्लॉक; regtest पर 4)

**असाइनमेंट स्थितियां:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // कोई असाइनमेंट मौजूद नहीं
    ASSIGNING = 1,   // असाइनमेंट सक्रियण लंबित (विलंब अवधि)
    ASSIGNED = 2,    // असाइनमेंट सक्रिय, फोर्जिंग की अनुमति
    REVOKING = 3,    // निरस्तीकरण लंबित (विलंब अवधि, अभी भी सक्रिय)
    REVOKED = 4      // निरस्तीकरण पूर्ण, असाइनमेंट अब सक्रिय नहीं
};
```

### असाइनमेंट बनाना

**लेनदेन प्रारूप:**
```cpp
Transaction {
    inputs: [...]  // plot पते से कम से कम एक P2WPKH इनपुट (स्वामित्व सिद्ध करता है)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // एक 44-बाइट push (ASSIGNMENT_MARKER)
    ]
}
```

**सत्यापन नियम:**
1. इनपुट plot मालिक द्वारा हस्ताक्षरित होना चाहिए (स्वामित्व सिद्ध करता है): plot पते से एक P2WPKH इनपुट, सादे SIGHASH_ALL से हस्ताक्षरित
2. OP_RETURN में वैध असाइनमेंट डेटा होता है
3. Plot UNASSIGNED या REVOKED होना चाहिए
4. Mempool में कोई डुप्लिकेट लंबित असाइनमेंट नहीं, और एक ब्लॉक में प्रति plot अधिकतम एक असाइनमेंट
5. न्यूनतम लेनदेन शुल्क भुगतान किया गया

**सक्रियण:**
- असाइनमेंट पुष्टि ऊंचाई पर ASSIGNING बन जाता है
- विलंब अवधि के बाद ASSIGNED बन जाता है (4 ब्लॉक regtest, 30 ब्लॉक mainnet)
- विलंब ब्लॉक दौड़ के दौरान त्वरित पुनर्असाइनमेंट रोकता है

**कार्यान्वयन:** `src/pocx/assignments/opcodes.h`, ConnectBlock में सत्यापन

### असाइनमेंट निरस्त करना

**लेनदेन प्रारूप:**
```cpp
Transaction {
    inputs: [...]  // plot पते से कम से कम एक P2WPKH इनपुट (स्वामित्व सिद्ध करता है)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // एक 24-बाइट push (REVOCATION_MARKER)
    ]
}
```

**सत्यापन नियम:**
1. असाइनमेंट के समान स्वामित्व प्रमाण
2. Plot ASSIGNED होना चाहिए (त्रुटि: `"cannot-revoke-inactive"`); जो असाइनमेंट अभी सक्रियण विलंब में है उसे निरस्त नहीं किया जा सकता
3. एक ब्लॉक में प्रति plot अधिकतम एक निरस्तीकरण, और उसी ब्लॉक में नहीं जिसमें उस plot का असाइनमेंट हो

**प्रभाव:**
- स्थिति REVOKING में संक्रमित होती है
- `nForgingRevocationDelay` ब्लॉक (720 mainnet, 8 regtest) के बाद REVOKED में संक्रमित होती है
- निरस्तीकरण प्रभावी होने के बाद plot मालिक फिर से फोर्ज कर सकता है
- बाद में नया असाइनमेंट बना सकता है

### माइनिंग के दौरान असाइनमेंट सत्यापन

**प्रभावी हस्ताक्षरकर्ता निर्धारण:**
```cpp
// submit_nonce सत्यापन में
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// ब्लॉक फोर्जिंग में
coinbase_script = P2WPKH(effective_signer);  // पुरस्कार डिफ़ॉल्ट रूप से यहां जाता है

// ब्लॉक हस्ताक्षर में
signature = effective_signer_key.SignCompact(hash);  // प्रभावी हस्ताक्षरकर्ता से हस्ताक्षर होना चाहिए
```

**ब्लॉक सत्यापन:**
```cpp
// VerifyPoCXBlockCompactSignature (विस्तारित) में
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**मुख्य गुण:**
- प्रमाण में हमेशा मूल plot पता होता है
- हस्ताक्षर प्रभावी हस्ताक्षरकर्ता से होना चाहिए
- Coinbase डिफ़ॉल्ट रूप से प्रभावी हस्ताक्षरकर्ता को भुगतान करता है (वैकल्पिक `coinbase_outputs` विभाजन, शेष राशि प्रभावी हस्ताक्षरकर्ता को; सहमति द्वारा लागू नहीं)
- सत्यापन ब्लॉक ऊंचाई पर असाइनमेंट स्थिति का उपयोग करता है

---

## नेटवर्क प्रसार

### ब्लॉक घोषणा

**मानक Bitcoin P2P प्रोटोकॉल:**
1. `ProcessNewBlock()` के माध्यम से फोर्ज किया गया ब्लॉक सबमिट
2. ब्लॉक सत्यापित और चेन में जोड़ा गया
3. नेटवर्क सूचना: `m_options.signals->BlockConnected()`
4. P2P परत peers को ब्लॉक प्रसारित करती है

**कार्यान्वयन:** मानक Bitcoin Core net_processing

### ब्लॉक रिले

**Compact Blocks (BIP 152):**
- कुशल ब्लॉक प्रसार के लिए उपयोग
- शुरू में केवल transaction IDs भेजे गए
- Peers लुप्त लेनदेन का अनुरोध करते हैं

**पूर्ण ब्लॉक रिले:**
- जब compact blocks विफल हों तो फ़ॉलबैक
- पूर्ण ब्लॉक डेटा प्रेषित

### चेन पुनर्गठन

**Reorg हैंडलिंग:**
```cpp
// फोर्जर वर्कर थ्रेड में
if (current_tip_hash != stored_tip_hash) {
    // चेन पुनर्गठन का पता चला
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**ब्लॉकचेन-स्तर:**
- मानक Bitcoin Core reorg हैंडलिंग
- Chainwork द्वारा सर्वोत्तम चेन निर्धारित
- डिस्कनेक्ट किए गए ब्लॉक mempool में लौटाए गए

---

## तकनीकी विवरण

### डेडलॉक रोकथाम

**ABBA डेडलॉक पैटर्न (रोका गया):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**समाधान:**
1. **submit_nonce:** `cs_main` दो बार थोड़ी देर के लिए लिया जाता है, प्रमाण सत्यापन के दौरान कभी नहीं रखा जाता
   - `GetNewBlockContext()` आंतरिक रूप से लॉकिंग संभालता है
   - असाइनमेंट लुकअप के लिए दूसरा संक्षिप्त अधिग्रहण
   - फोर्जर सबमिशन से पहले सभी सत्यापन

2. **फोर्जर:** कतार-आधारित आर्किटेक्चर
   - एकल वर्कर थ्रेड (शटडाउन पर जॉइन किया जाता है)
   - प्रत्येक एक्सेस पर ताज़ा संदर्भ
   - `cs_main` केवल संक्षिप्त टिप लुकअप के लिए लिया जाता है, `cs_wallet` रखते हुए कभी नहीं

3. **वॉलेट जांच:** महंगे ऑपरेशन से पहले की जाती है
   - कोई कुंजी उपलब्ध नहीं होने पर जल्दी अस्वीकृति
   - ब्लॉकचेन स्थिति एक्सेस से अलग

### प्रदर्शन अनुकूलन

**फास्ट-फेल सत्यापन:**
```
1. प्रारूप जांच (तत्काल)
2. संदर्भ सत्यापन (हल्का)
3. वॉलेट सत्यापन (स्थानीय)
4. प्रमाण सत्यापन (महंगा SIMD)
```

**एकल संदर्भ फ़ेच:**
- प्रति सबमिशन एक `GetNewBlockContext()` कॉल
- कई जांचों के लिए परिणाम कैश करें
- एक और संक्षिप्त cs_main अधिग्रहण (RPC में असाइनमेंट लुकअप, फोर्जर में टिप समय)

**कतार दक्षता:**
- हल्की सबमिशन संरचना
- कतार में कोई base_target/deadline नहीं (ताज़ा पुनर्गणना)
- न्यूनतम मेमोरी फ़ुटप्रिंट

### Staleness हैंडलिंग

**"Stupid" फोर्जर डिज़ाइन:**
- कोई validation-interface ईवेंट सब्सक्रिप्शन नहीं (एकमात्र हुक हेडर सत्यापन से कॉल किया जाने वाला डिफेंसिव-फोर्ज कॉलबैक है)
- जब आवश्यक हो तब आलसी सत्यापन
- Stale सबमिशन का मौन त्याग

**लाभ:**
- सरल आर्किटेक्चर
- कोई जटिल सिंक्रनाइज़ेशन नहीं
- एज केस के प्रति मज़बूत

**संभाले गए एज केस:**
- टिप हैश परिवर्तन (नया ब्लॉक, नई ऊंचाई, नया generation signature) → त्याग
- Base target परिवर्तन → deadline पुनर्गणना
- Reorgs → फोर्जिंग स्थिति रीसेट

### क्रिप्टोग्राफिक विवरण

**Generation Signature:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**ब्लॉक हस्ताक्षर हैश:**
```cpp
// Bitcoin सीरियलाइज़ेशन (लंबाई-उपसर्ग वाली स्ट्रिंग्स) के साथ HashWriter (double-SHA256) का उपयोग करता है
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**कॉम्पैक्ट हस्ताक्षर प्रारूप:**
- 65 बाइट्स: [recovery_id][r][s]
- सार्वजनिक कुंजी पुनर्प्राप्ति की अनुमति देता है
- स्थान दक्षता के लिए उपयोग

**Account ID:**
- संपीड़ित सार्वजनिक कुंजी का 20-बाइट HASH160
- वही 20-बाइट कुंजी हैश जो P2WPKH witness program में होता है; PoCX केवल P2WPKH (bech32) पते स्वीकार करता है

### ज्ञात सीमाएं

1. कोई प्रदर्शन मेट्रिक्स नहीं (सबमिशन दर, deadline वितरण)
2. माइनरों के लिए कोई विस्तृत त्रुटि वर्गीकरण नहीं
3. फोर्जर स्थिति की सीमित क्वेरी (वर्तमान deadline, कतार गहराई)

---

## कोड संदर्भ

**कोर कार्यान्वयन:**
- RPC इंटरफ़ेस: `src/pocx/rpc/mining.cpp`
- फोर्जर कतार: `src/pocx/mining/scheduler.cpp`
- प्रमाण सत्यापन: `src/pocx/consensus/proof.cpp`
- हस्ताक्षर सत्यापन: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- ब्लॉक सत्यापन: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- असाइनमेंट लॉजिक: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- संदर्भ प्रबंधन: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**डेटा संरचनाएं:**
- ब्लॉक प्रारूप: `src/primitives/block.h`
- सहमति पैरामीटर: `src/consensus/params.h`
- असाइनमेंट ट्रैकिंग: `src/coins.h` (CCoinsViewCache एक्सटेंशन)

---

## परिशिष्ट: एल्गोरिथम विनिर्देश

### Time Bending सूत्र

**गणितीय परिभाषा:**
```
raw_deadline = quality / base_target  (रॉ)

time_bended_deadline = scale * (raw_deadline)^(1/3)

जहां:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**कार्यान्वयन:**
- फिक्स्ड-पॉइंट अंकगणित (Q42 प्रारूप)
- पूर्णांक-केवल घन मूल गणना
- 256-bit अंकगणित के लिए अनुकूलित

### गुणवत्ता गणना

**प्रक्रिया:**
1. Generation signature और ऊंचाई से scoop सूचकांक (0–4095) निकालें
2. दावा किए गए स्केलिंग स्तर पर nonce का वह scoop प्राप्त करें: माइनर उसे plot से पढ़ता है, सत्यापनकर्ता उसे फिर से उत्पन्न करता है (2^level बेस nonces का XOR)
3. हैश: `Shabal256Lite(scoop_data, generation_signature)`
4. परिणाम ही गुणवत्ता है (कम बेहतर है)

**स्केलिंग:**
- स्तर X0: POC2 बेसलाइन (सैद्धांतिक)
- स्तर X1: XOR-transpose बेसलाइन
- स्तर Xn: 2^(n-1) × X1 कार्य एम्बेडेड
- उच्च स्केलिंग = अधिक plot जनरेशन कार्य

### Base Target समायोजन

**प्रत्येक ब्लॉक समायोजन:**
1. हाल के base targets के मूविंग एवरेज की गणना करें
2. रोलिंग विंडो के लिए वास्तविक timespan बनाम लक्ष्य timespan गणना करें
3. Base target को आनुपातिक रूप से समायोजित करें
4. अत्यधिक स्विंग रोकने के लिए क्लैंप करें

**सूत्र:**
```
avg_base_target = moving_average(recent base targets)

// हाइब्रिड सुधार: bended deadlines द्वारा समायोजित वॉल-क्लॉक समय
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = विंडो के प्रत्येक ब्लॉक का quality / base_target (उसकी रॉ, बिना bend की गई deadline)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // genesis से आसान कभी नहीं
new_base_target = max(new_base_target, 1)
```

Genesis के बाद वाला ब्लॉक genesis base target को अपरिवर्तित उपयोग करता है।

---

*यह दस्तावेज़ीकरण v31.3.1-pocx (दिसंबर 2026) तक के PoCX सहमति कार्यान्वयन को दर्शाता है।*

---

[← पिछला: Plot प्रारूप](2-plot-format.md) | [📘 विषय-सूची](index.md) | [अगला: फोर्जिंग असाइनमेंट →](4-forging-assignments.md)
