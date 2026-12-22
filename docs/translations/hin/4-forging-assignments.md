[← पिछला: सहमति और माइनिंग](3-consensus-and-mining.md) | [📘 विषय-सूची](index.md) | [अगला: समय सिंक्रनाइज़ेशन →](5-timing-security.md)

---

# अध्याय 4: PoCX फोर्जिंग असाइनमेंट सिस्टम

## कार्यकारी सारांश

यह दस्तावेज़ OP_RETURN-केवल आर्किटेक्चर का उपयोग करने वाले **कार्यान्वित** PoCX फोर्जिंग असाइनमेंट सिस्टम का वर्णन करता है। सिस्टम plot मालिकों को पूर्ण reorg सुरक्षा और परमाणु डेटाबेस संचालन के साथ ऑन-चेन लेनदेन के माध्यम से फोर्जिंग अधिकार अलग पतों को प्रत्यायोजित करने में सक्षम बनाता है।

**स्थिति:** ✅ पूर्णतः कार्यान्वित और संचालनरत

## मूल डिज़ाइन दर्शन

**मुख्य सिद्धांत:** असाइनमेंट अनुमतियां हैं, संपत्ति नहीं

- ट्रैक या खर्च करने के लिए कोई विशेष UTXOs नहीं
- UTXO सेट से अलग संग्रहीत असाइनमेंट स्थिति
- UTXO खर्च नहीं, लेनदेन हस्ताक्षर द्वारा सिद्ध स्वामित्व
- पूर्ण ऑडिट ट्रेल के लिए पूर्ण इतिहास ट्रैकिंग
- LevelDB बैच लेखन के माध्यम से परमाणु डेटाबेस अपडेट

## लेनदेन संरचना

### असाइनमेंट लेनदेन प्रारूप

```
Inputs:
  कम से कम एक input को plot पते का P2WPKH आउटपुट खर्च करना चाहिए,
  सादे SIGHASH_ALL से हस्ताक्षरित (स्वामित्व सिद्ध + शुल्क भुगतान करता है)।
  वॉलेट इस input को पहले रखता है; आगे के inputs शुल्क कवर कर सकते हैं।

Outputs:
  [0]: OP_RETURN (POCX मार्कर + plot पता + forge पता)
       प्रारूप: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       आकार: 46 बाइट्स कुल (1 बाइट OP_RETURN + 1 बाइट लंबाई + 44 बाइट्स डेटा)
       मूल्य: 0 BTC (अखर्चनीय, UTXO सेट में नहीं जोड़ा जाता)

  [1]: उपयोगकर्ता को Change वापस (वैकल्पिक, मानक P2WPKH)
```

**कार्यान्वयन:** `src/pocx/assignments/opcodes.cpp`

### निरस्तीकरण लेनदेन प्रारूप

```
Inputs:
  कम से कम एक input को plot पते का P2WPKH आउटपुट खर्च करना चाहिए,
  सादे SIGHASH_ALL से हस्ताक्षरित (स्वामित्व सिद्ध + शुल्क भुगतान करता है)।
  वॉलेट इस input को पहले रखता है; आगे के inputs शुल्क कवर कर सकते हैं।

Outputs:
  [0]: OP_RETURN (XCOP मार्कर + plot पता)
       प्रारूप: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       आकार: 26 बाइट्स कुल (1 बाइट OP_RETURN + 1 बाइट लंबाई + 24 बाइट्स डेटा)
       मूल्य: 0 BTC (अखर्चनीय, UTXO सेट में नहीं जोड़ा जाता)

  [1]: उपयोगकर्ता को Change वापस (वैकल्पिक, मानक P2WPKH)
```

**कार्यान्वयन:** `src/pocx/assignments/opcodes.cpp`

### मार्कर

- **असाइनमेंट मार्कर:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **निरस्तीकरण मार्कर:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**कार्यान्वयन:** `src/pocx/assignments/opcodes.cpp`

### मुख्य लेनदेन विशेषताएं

- मानक Bitcoin लेनदेन (कोई प्रोटोकॉल परिवर्तन नहीं)
- OP_RETURN आउटपुट प्रमाणित रूप से अखर्चनीय हैं (UTXO सेट में कभी नहीं जोड़े जाते)
- Plot स्वामित्व plot पते से खर्च करने वाले किसी भी input पर SIGHASH_ALL हस्ताक्षर द्वारा सिद्ध
- कम लागत (~200 बाइट्स, आमतौर पर <0.0001 BTC शुल्क)
- वॉलेट स्वचालित रूप से स्वामित्व सिद्ध करने के लिए plot पते से सबसे बड़ा UTXO चुनता है

## डेटाबेस आर्किटेक्चर

### स्टोरेज संरचना

सभी असाइनमेंट डेटा UTXO सेट (`chainstate/`) के समान LevelDB डेटाबेस में संग्रहीत है, लेकिन अलग कुंजी उपसर्गों के साथ:

```
chainstate/ LevelDB:
├─ UTXO सेट (Bitcoin Core मानक)
│  └─ 'C' उपसर्ग: COutPoint → Coin
│
└─ असाइनमेंट स्थिति (PoCX जोड़)
   └─ 'A' उपसर्ग: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ पूर्ण इतिहास: समय के साथ प्रति plot सभी असाइनमेंट
```

**कार्यान्वयन:** `src/txdb.cpp`

### ForgingAssignment संरचना

```cpp
struct ForgingAssignment {
    // पहचान
    std::array<uint8_t, 20> plotAddress;      // Plot मालिक (20-बाइट P2WPKH हैश)
    std::array<uint8_t, 20> forgingAddress;   // फोर्जिंग अधिकार धारक (20-बाइट P2WPKH हैश)

    // असाइनमेंट जीवनचक्र
    uint256 assignment_txid;                   // असाइनमेंट बनाने वाला लेनदेन
    int assignment_height;                     // निर्माण ब्लॉक ऊंचाई
    int assignment_effective_height;           // जब यह सक्रिय होता है (height + delay)

    // निरस्तीकरण जीवनचक्र
    bool revoked;                              // क्या इसे निरस्त किया गया है?
    uint256 revocation_txid;                   // निरस्त करने वाला लेनदेन
    int revocation_height;                     // निरस्तीकरण ब्लॉक ऊंचाई
    int revocation_effective_height;           // जब निरस्तीकरण प्रभावी (height + delay)

    // स्थिति क्वेरी विधियां
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**कार्यान्वयन:** `src/coins.h`

### असाइनमेंट स्थितियां

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // कोई असाइनमेंट मौजूद नहीं
    ASSIGNING = 1,   // असाइनमेंट बनाया गया, सक्रियण विलंब की प्रतीक्षा
    ASSIGNED = 2,    // असाइनमेंट सक्रिय, फोर्जिंग की अनुमति
    REVOKING = 3,    // निरस्त, लेकिन विलंब अवधि में अभी भी सक्रिय
    REVOKED = 4      // पूर्णतः निरस्त, अब सक्रिय नहीं
};
```

**कार्यान्वयन:** `src/coins.h`

### डेटाबेस कुंजियां

```cpp
// इतिहास कुंजी: पूर्ण असाइनमेंट रिकॉर्ड संग्रहीत करता है
// कुंजी प्रारूप: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plot पता (20 बाइट्स)
    int assignment_height;                // सॉर्टिंग अनुकूलन के लिए ऊंचाई
    uint256 assignment_txid;              // Transaction ID
};
```

**कार्यान्वयन:** `src/txdb.cpp`

### इतिहास ट्रैकिंग

- प्रत्येक असाइनमेंट स्थायी रूप से संग्रहीत (reorg के अलावा कभी नहीं हटाया जाता)
- समय के साथ प्रति plot कई असाइनमेंट ट्रैक
- पूर्ण ऑडिट ट्रेल और ऐतिहासिक स्थिति क्वेरी सक्षम करता है
- निरस्त असाइनमेंट `revoked=true` के साथ डेटाबेस में रहते हैं

## ब्लॉक प्रोसेसिंग

### ConnectBlock एकीकरण

असाइनमेंट और निरस्तीकरण OP_RETURNs `validation.cpp` में ब्लॉक कनेक्शन के दौरान प्रोसेस होते हैं:

```cpp
// स्थान: स्क्रिप्ट सत्यापन के बाद, UpdateCoins से पहले
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // OP_RETURN डेटा पार्स करें
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // स्वामित्व सत्यापित करें (tx plot मालिक द्वारा हस्ताक्षरित होना चाहिए)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Plot स्थिति जांचें (UNASSIGNED या REVOKED होना चाहिए)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // प्रति ब्लॉक प्रति plot अधिकतम एक असाइनमेंट
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // नया असाइनमेंट बनाएं
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Undo डेटा संग्रहीत करें
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // OP_RETURN डेटा पार्स करें
            auto plot_addr = ParseRevocationOpReturn(output);

            // स्वामित्व सत्यापित करें
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // वर्तमान असाइनमेंट प्राप्त करें - निरस्त करने के लिए ASSIGNED स्थिति में होना चाहिए
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // प्रति ब्लॉक प्रति plot अधिकतम एक निरस्तीकरण, और उसी ब्लॉक में
            // असाइन किए गए plot के लिए कोई नहीं
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Undo के लिए पुरानी स्थिति संग्रहीत करें
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // निरस्त के रूप में चिह्नित करें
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

// UpdateCoins सामान्य रूप से आगे बढ़ता है (OP_RETURN आउटपुट स्वचालित रूप से छोड़े जाते हैं)
```

**कार्यान्वयन:** `src/validation.cpp:ConnectBlock()`

### स्वामित्व सत्यापन

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // जांचें कि कम से कम एक input plot मालिक द्वारा सादे SIGHASH_ALL से हस्ताक्षरित है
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
            // P2WPKH witness <signature> <pubkey> होता है; हस्ताक्षर का अंतिम
            // बाइट hash type है। स्क्रिप्ट सत्यापन स्वयं हस्ताक्षर की जांच करता है।
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

केवल सादा `SIGHASH_ALL` ही मार्कर को अधिकृत करता है: `NONE` और `SINGLE` OP_RETURN आउटपुट के प्रति commit नहीं करते, और `ALL|ANYONECANPAY` को जानबूझकर अधिक सख्त नियम के रूप में बाहर रखा गया है।

**कार्यान्वयन:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### सक्रियण विलंब

असाइनमेंट और निरस्तीकरण में reorg हमलों को रोकने के लिए कॉन्फ़िगर करने योग्य सक्रियण विलंब हैं:

```cpp
// सहमति पैरामीटर (प्रति नेटवर्क कॉन्फ़िगर करने योग्य)
// Mainnet/testnet मान (2-मिनट ब्लॉक समय); regtest 4 और 8 का उपयोग करता है
consensus.nForgingAssignmentDelay = 30;    // असाइनमेंट सक्रियण विलंब (~1 घंटा)
consensus.nForgingRevocationDelay = 720;   // निरस्तीकरण सक्रियण विलंब (~1 दिन)
```

**स्थिति संक्रमण:**
- असाइनमेंट: `UNASSIGNED → ASSIGNING (विलंब) → ASSIGNED`
- निरस्तीकरण: `ASSIGNED → REVOKING (विलंब) → REVOKED`

**कार्यान्वयन:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempool सत्यापन

नेटवर्क प्रसार से पहले अमान्य लेनदेन अस्वीकार करने के लिए असाइनमेंट और निरस्तीकरण लेनदेन mempool स्वीकृति पर सत्यापित होते हैं।

### लेनदेन-स्तर जांच (CheckTransaction)

चेन स्थिति एक्सेस के बिना `src/consensus/tx_check.cpp` में की जाती है:

1. **अधिकतम एक POCX OP_RETURN:** लेनदेन में कई POCX/XCOP मार्कर नहीं हो सकते

**कार्यान्वयन:** `src/consensus/tx_check.cpp`

### Mempool स्वीकृति जांच (PreChecks)

पूर्ण चेन स्थिति और mempool एक्सेस के साथ `src/validation.cpp` में की जाती है:

#### असाइनमेंट सत्यापन

1. **Plot स्वामित्व:** लेनदेन plot मालिक द्वारा हस्ताक्षरित होना चाहिए (सादा SIGHASH_ALL)
2. **Plot स्थिति:** Plot UNASSIGNED (0) या REVOKED (4) होना चाहिए
3. **Mempool विरोध:** Mempool में इस plot के लिए कोई अन्य असाइनमेंट नहीं (`assignment-conflict`), जब तक कि यह लेनदेन RBF के माध्यम से उसे प्रतिस्थापित न करे

#### निरस्तीकरण सत्यापन

1. **Plot स्वामित्व:** लेनदेन plot मालिक द्वारा हस्ताक्षरित होना चाहिए (सादा SIGHASH_ALL)
2. **सक्रिय असाइनमेंट:** Plot केवल ASSIGNED (2) स्थिति में होना चाहिए
3. **Mempool विरोध:** Mempool में इस plot के लिए कोई अन्य निरस्तीकरण नहीं (`revocation-conflict`), जब तक कि यह लेनदेन RBF के माध्यम से उसे प्रतिस्थापित न करे

वॉलेट द्वारा बनाए गए असाइनमेंट और निरस्तीकरण लेनदेन RBF का संकेत देते हैं, इसलिए अटके हुए लेनदेन का शुल्क बढ़ाया (fee-bump) जा सकता है। पैकेजों की जांच भी इसी तरह होती है: एक पैकेज के दो लेनदेन समान plot को लक्षित नहीं कर सकते (`package-assignment-conflict`)।

**कार्यान्वयन:** `src/validation.cpp:PreChecks()`

### Mempool निष्कासन

किसी ब्लॉक के कनेक्ट होने या reorg पूरा होने के बाद, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` उन असाइनमेंट और निरस्तीकरण लेनदेन को निष्कासित करता है जिनकी plot स्थिति अगली ऊंचाई पर अब उनकी अनुमति नहीं देती (उदाहरण के लिए, उस plot के लिए दूसरा असाइनमेंट जो अभी-अभी ब्लॉक में असाइन किया गया है)।

**कार्यान्वयन:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### सत्यापन प्रवाह

```
लेनदेन प्रसारण
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ अधिकतम एक POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Plot स्वामित्व सत्यापित करें
  ✓ असाइनमेंट स्थिति जांचें
  ✓ Mempool विरोध जांचें
       ↓
   वैध → Mempool में स्वीकार करें
   अमान्य → अस्वीकार करें (प्रसारित न करें)
       ↓
ब्लॉक माइनिंग
       ↓
ConnectBlock() [validation.cpp]
  ✓ सभी जांच पुनः-सत्यापित करें (गहन रक्षा)
  ✓ स्थिति परिवर्तन लागू करें
  ✓ Undo जानकारी रिकॉर्ड करें
```

### गहन रक्षा

सभी mempool सत्यापन जांच इनके विरुद्ध सुरक्षा के लिए `ConnectBlock()` के दौरान पुनः-निष्पादित होती हैं:
- Mempool बाईपास हमले
- दुर्भावनापूर्ण माइनर्स से अमान्य ब्लॉक
- Reorg परिदृश्यों के दौरान एज केस

ब्लॉक सत्यापन सहमति के लिए अधिकारिक रहता है।

## परमाणु डेटाबेस अपडेट

### तीन-परत आर्किटेक्चर

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (मेमोरी कैश)          │  ← असाइनमेंट परिवर्तन मेमोरी में ट्रैक
│   - Coins: cacheCoins                   │
│   - Assignments: pendingAssignments     │
│   - Dirty ट्रैकिंग: dirtyPlots          │
│   - Deletions: deletedAssignments       │
│   - मेमोरी ट्रैकिंग: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (डेटाबेस परत)            │  ← एकल परमाणु लेखन
│   - BatchWrite(): UTXOs + Assignments   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (डिस्क स्टोरेज)               │  ← ACID गारंटी
│   - परमाणु लेनदेन                       │
└─────────────────────────────────────────┘
```

### Flush प्रक्रिया

जब ब्लॉक कनेक्शन के दौरान `view.Flush()` कॉल किया जाता है:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // सभी dirty plots की असाइनमेंट पंक्तियां एकत्र करें
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // एक ही कॉल coins, असाइनमेंट लेखन और tombstones बेस view को सौंपता है
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite विफलता पर exception फेंकता है, इसलिए यहां पहुंचने का अर्थ है कि लेखन commit हो गया
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**कार्यान्वयन:** `src/coins.cpp:Flush()`

### डेटाबेस बैच लेखन

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. संक्रमण स्थिति चिह्नित करें
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. सभी coin परिवर्तन लिखें (बड़े flush कई बैच में विभाजित होते हैं)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. असाइनमेंट परिवर्तन अंतिम बैच में जोड़ें
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. सुसंगत स्थिति चिह्नित करें
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (विफलता पर exception फेंकता है)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // (plot, height, txid) पंक्ति कुंजियों का सेट
{
    // इतिहास पंक्तियां लिखें, जो पंक्तियां मिटाई जाने वाली हैं उन्हें छोड़ते हुए
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Tombstone की गई पंक्तियां मिटाएं; प्रत्येक tombstone अपनी भौतिक पंक्ति को नामित करता है
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**कार्यान्वयन:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### परमाणुता गारंटी

- असाइनमेंट लेखन और विलोपन अंतिम coins बैच में जाते हैं और `DB_BEST_BLOCK` मार्कर के साथ परमाणु रूप से commit होते हैं
- Coins और असाइनमेंट कभी अलग ऑपरेशन में नहीं लिखे जाते
- यदि कोई flush बाधित होता है, तो Bitcoin Core की `DB_HEAD_BLOCKS` क्रैश रिकवरी प्रभावित ब्लॉकों को रिप्ले करती है और ब्लॉक डेटा से coins तथा असाइनमेंट दोनों का पुनर्निर्माण करती है (`src/pocx/assignments/replay.cpp` में `ApplyAssignmentEffectsForReplay`)

## Reorg हैंडलिंग

### Undo डेटा संरचना

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // असाइनमेंट जोड़ा गया था (undo पर हटाएं)
        MODIFIED = 1,   // असाइनमेंट संशोधित किया गया था (undo पर पुनर्स्थापित करें)
        REVOKED = 2     // असाइनमेंट निरस्त किया गया था (undo पर अन-निरस्त करें)
    };

    UndoType type;
    ForgingAssignment assignment;  // परिवर्तन से पहले पूर्ण स्थिति
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO undo डेटा
    std::vector<ForgingUndo> vforgingundo;  // असाइनमेंट undo डेटा
};
```

**कार्यान्वयन:** `src/undo.h`

### DisconnectBlock प्रक्रिया

जब एक reorg के दौरान ब्लॉक डिस्कनेक्ट होता है:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... मानक UTXO डिस्कनेक्शन ...

    // डिस्क से undo डेटा पढ़ें
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // असाइनमेंट परिवर्तन undo करें (उल्टे क्रम में प्रोसेस करें)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // असाइनमेंट जोड़ा गया था - इसे हटाएं
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // असाइनमेंट निरस्त किया गया था - अ-निरस्त स्थिति पुनर्स्थापित करें
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // असाइनमेंट संशोधित किया गया था - पिछली स्थिति पुनर्स्थापित करें
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**कार्यान्वयन:** `src/validation.cpp:DisconnectBlock()`

### Reorg के दौरान कैश प्रबंधन

```cpp
class CCoinsViewCache {
private:
    // असाइनमेंट कैश
    mutable PendingAssignmentsMap pendingAssignments;      // plot → लंबित असाइनमेंट पंक्तियां
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // संशोधित plots ट्रैक करें
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstones: flush पर मिटाई जाने वाली पंक्तियां (plot, height, txid)
    mutable size_t cachedAssignmentsUsage{0};              // मेमोरी ट्रैकिंग

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // समान भौतिक पंक्ति का tombstone रद्द करें (tx उसी ऊंचाई पर पुनः माइन हुआ)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. यदि पंक्ति pendingAssignments में मौजूद है तो उसे हटाएं
        // 2. इस txid वाली प्रत्येक flush की गई पंक्ति को उसकी भौतिक कुंजी से tombstone करें
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. यदि असाइनमेंट दोनों में से किसी भी स्थान पर नहीं मिला तो चेतावनी लॉग करें
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // इस txid की मौजूदा लंबित पंक्ति को उसी स्थान पर बदलें (प्रति plot और txid
        // एक पंक्ति रखता है); केवल तभी जोड़ें जब कोई न हो
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**कार्यान्वयन:** `src/coins.cpp`

## RPC इंटरफ़ेस

### नोड कमांड (कोई वॉलेट आवश्यक नहीं)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Plot पते के लिए पुष्टि की गई असाइनमेंट स्थिति लौटाता है, वर्तमान टिप पर या वैकल्पिक `height` पर:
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

- निरस्त असाइनमेंट अतिरिक्त रूप से `revocation_txid`, `revocation_height` और `revocation_effective_height` की सूचना देता है
- बिना असाइनमेंट वाला plot `has_assignment: false`, `state: "UNASSIGNED"` और खाली `forging_address` लौटाता है
- जब `height` नहीं दिया जाता और mempool में उस plot के लिए कोई अपुष्ट असाइनमेंट या निरस्तीकरण होता है, तो एक `pending` ऑब्जेक्ट जोड़ा जाता है: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` केवल असाइनमेंट के लिए)। अन्य सभी फ़ील्ड पुष्टि किया गया दृश्य ही रहते हैं।

**कार्यान्वयन:** `src/pocx/rpc/assignments.cpp`

### वॉलेट कमांड (वॉलेट आवश्यक)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

एक असाइनमेंट लेनदेन बनाता है:
- स्वामित्व सिद्ध करने के लिए plot पते से सबसे बड़ा UTXO स्वचालित रूप से चुनता है
- OP_RETURN + change आउटपुट के साथ लेनदेन बनाता है (यदि change dust होता तो उसे छोड़ दिया जाता है)
- Plot मालिक की कुंजी से हस्ताक्षर करता है
- नेटवर्क पर प्रसारित करता है

`txid`, `hex`, `plot_address` और `forging_address` लौटाता है। वैकल्पिक `fee_rate` BTCX/kvB में है।

**कार्यान्वयन:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

एक निरस्तीकरण लेनदेन बनाता है:
- स्वामित्व सिद्ध करने के लिए plot पते से सबसे बड़ा UTXO स्वचालित रूप से चुनता है
- OP_RETURN + change आउटपुट के साथ लेनदेन बनाता है (यदि change dust होता तो उसे छोड़ दिया जाता है)
- Plot मालिक की कुंजी से हस्ताक्षर करता है
- नेटवर्क पर प्रसारित करता है

`txid`, `hex` और `plot_address` लौटाता है।

**कार्यान्वयन:** `src/pocx/rpc/assignments_wallet.cpp`

#### अस्वीकृत लेनदेन

यदि स्थानीय mempool लेनदेन को स्वीकार नहीं करता (उदाहरण के लिए `plot-not-available-for-assignment`, `cannot-revoke-inactive` या कोई mempool विरोध), तो दोनों कमांड `RPC_TRANSACTION_REJECTED` के साथ विफल होते हैं और वॉलेट लेनदेन को छोड़ देता है (abandon), जिससे उसके inputs फिर से खर्च किए जा सकते हैं और उसे बाद में दोबारा सबमिट नहीं किया जाता। `-walletbroadcast=0` के साथ लेनदेन केवल वॉलेट में दर्ज किया जाता है और कोई जांच नहीं की जाती।

### वॉलेट लेनदेन निर्माण

वॉलेट लेनदेन निर्माण प्रक्रिया:

```cpp
1. पते पार्स और सत्यापित करें (P2WPKH bech32 होना चाहिए)
2. OP_RETURN आउटपुट बनाएं
3. शुल्क दर निर्धारित करें; केवल पुष्टि किए गए coins उपयोग होते हैं
4. Plot पते के सबसे बड़े UTXO से शुरू करें (स्वामित्व सिद्ध करता है)
5. शुल्क कवर होने तक आगे के plot inputs, फिर अन्य वॉलेट inputs जोड़ें
6. Change आउटपुट जोड़ें, या यदि change dust होता तो बिना change के आगे बढ़ें
7. SIGHASH_ALL के साथ एक बार हस्ताक्षर करें
8. RPC लेनदेन को commit और प्रसारित करता है
```

**मुख्य अंतर्दृष्टि:** वॉलेट को स्वामित्व सिद्ध करने के लिए plot पते से खर्च करना होगा, इसलिए यह स्वचालित रूप से उस पते से coin चयन को मजबूर करता है।

**कार्यान्वयन:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## फ़ाइल संरचना

### कोर कार्यान्वयन फ़ाइलें

```
src/
├── coins.h                        # ForgingAssignment struct, CCoinsViewCache विधियां [710 पंक्तियां]
├── coins.cpp                      # कैश प्रबंधन, बैच लेखन [603 पंक्तियां]
│
├── txdb.h                         # CCoinsViewDB असाइनमेंट विधियां [90 पंक्तियां]
├── txdb.cpp                       # डेटाबेस पढ़ना/लिखना [349 पंक्तियां]
│
├── undo.h                         # Reorgs के लिए ForgingUndo संरचना
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock एकीकरण
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN प्रारूप, पार्सिंग, सत्यापन
    │   ├── opcodes.cpp            # [259 पंक्तियां] मार्कर परिभाषाएं, OP_RETURN ops, स्वामित्व जांच
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState सहायक
    │   ├── assignment_state.cpp   # असाइनमेंट स्थिति क्वेरी फ़ंक्शन
    │   ├── replay.h               # असाइनमेंट प्रभावों का reorg/replay
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorg पथ)
    │   ├── transactions.h         # वॉलेट लेनदेन निर्माण API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # नोड RPC कमांड (कोई वॉलेट नहीं)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # वॉलेट RPC कमांड
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPCs
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis base target, compression schedule
```

> **नोट:** विलंब स्थिरांक `nForgingAssignmentDelay` / `nForgingRevocationDelay` Bitcoin Core के `Consensus::Params` (`src/consensus/params.h`) में रहते हैं और `src/kernel/chainparams.cpp` में प्रति-नेटवर्क सेट किए जाते हैं — `pocx/consensus/params.h` में नहीं।

## प्रदर्शन विशेषताएं

### डेटाबेस संचालन

- **वर्तमान असाइनमेंट प्राप्त करें:** O(n) - सबसे हाल का खोजने के लिए plot पते के सभी असाइनमेंट स्कैन करें
- **असाइनमेंट इतिहास प्राप्त करें:** O(n) - plot के सभी असाइनमेंट पर iterate करें
- **असाइनमेंट बनाएं:** O(1) - एकल insert
- **असाइनमेंट निरस्त करें:** O(1) - एकल update
- **Reorg (प्रति असाइनमेंट):** O(1) - सीधा undo डेटा अनुप्रयोग

जहां n = plot के लिए असाइनमेंट की संख्या (आमतौर पर छोटी, < 10)

### मेमोरी उपयोग

- **प्रति असाइनमेंट:** ~160 बाइट्स (ForgingAssignment struct)
- **कैश ओवरहेड:** Dirty ट्रैकिंग के लिए हैश मैप ओवरहेड
- **विशिष्ट ब्लॉक:** <10 असाइनमेंट = <2 KB मेमोरी

### डिस्क उपयोग

- **प्रति असाइनमेंट:** डिस्क पर ~200 बाइट्स (LevelDB ओवरहेड के साथ)
- **10000 असाइनमेंट:** ~2 MB डिस्क स्थान
- **UTXO सेट की तुलना में नगण्य:** विशिष्ट chainstate का <0.001%

## वर्तमान सीमाएं और भविष्य का कार्य

### असाइनमेंट इतिहास प्रूनिंग

**वर्तमान:** सभी असाइनमेंट अनिश्चित काल तक संग्रहीत

**प्रभाव:** प्रति असाइनमेंट ~200 बाइट्स हमेशा के लिए

**भविष्य:** N ब्लॉक से पुराने पूर्णतः-निरस्त असाइनमेंट का वैकल्पिक प्रूनिंग

**नोट:** आवश्यक होने की संभावना नहीं - 1 मिलियन असाइनमेंट भी = 200 MB

## परीक्षण स्थिति

### लागू परीक्षण

✅ OP_RETURN पार्सिंग और सत्यापन
✅ स्वामित्व सत्यापन
✅ ConnectBlock असाइनमेंट निर्माण
✅ ConnectBlock निरस्तीकरण
✅ DisconnectBlock reorg हैंडलिंग
✅ डेटाबेस पढ़ना/लिखना संचालन
✅ स्थिति संक्रमण (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC कमांड (get_assignment, create_assignment, revoke_assignment)
✅ वॉलेट लेनदेन निर्माण

### परीक्षण कवरेज क्षेत्र

- यूनिट परीक्षण: `src/pocx/test/pocx_*_tests.cpp`
- एकीकरण परीक्षण: `test/pocx/functional/feature_pocx_*.py`

## सहमति नियम

### असाइनमेंट निर्माण नियम

1. **स्वामित्व:** लेनदेन plot मालिक द्वारा हस्ताक्षरित होना चाहिए (plot पते से P2WPKH input, सादा SIGHASH_ALL)
2. **स्थिति:** Plot UNASSIGNED या REVOKED स्थिति में होना चाहिए
3. **प्रारूप:** POCX मार्कर + 2x 20-बाइट पतों के साथ वैध OP_RETURN
4. **विशिष्टता:** एक समय में प्रति plot एक सक्रिय असाइनमेंट, और प्रति ब्लॉक प्रति plot अधिकतम एक असाइनमेंट

### निरस्तीकरण नियम

1. **स्वामित्व:** लेनदेन plot मालिक द्वारा हस्ताक्षरित होना चाहिए (plot पते से P2WPKH input, सादा SIGHASH_ALL)
2. **स्थिति:** Plot ASSIGNED स्थिति में होना चाहिए (ASSIGNING, REVOKING या REVOKED नहीं)
3. **प्रारूप:** XCOP मार्कर + 20-बाइट पते के साथ वैध OP_RETURN
4. **विशिष्टता:** प्रति ब्लॉक प्रति plot अधिकतम एक निरस्तीकरण, और उसी ब्लॉक में असाइन किए गए plot के लिए कोई नहीं

### सक्रियण नियम

- **असाइनमेंट सक्रियण:** `assignment_height + nForgingAssignmentDelay`
- **निरस्तीकरण सक्रियण:** `revocation_height + nForgingRevocationDelay`
- **विलंब:** प्रति नेटवर्क कॉन्फ़िगर करने योग्य (mainnet/testnet: असाइनमेंट के लिए 30 ब्लॉक ≈ 1 घंटा, निरस्तीकरण के लिए 720 ब्लॉक ≈ 1 दिन; regtest: 4 और 8)

### ब्लॉक सत्यापन

- अमान्य असाइनमेंट/निरस्तीकरण → ब्लॉक अस्वीकृत (सहमति विफलता)
- OP_RETURN आउटपुट स्वचालित रूप से UTXO सेट से बाहर (मानक Bitcoin व्यवहार)
- असाइनमेंट प्रोसेसिंग ConnectBlock में UTXO अपडेट से पहले होती है

## निष्कर्ष

कार्यान्वित PoCX फोर्जिंग असाइनमेंट सिस्टम प्रदान करता है:

✅ **सरलता:** मानक Bitcoin लेनदेन, कोई विशेष UTXOs नहीं
✅ **लागत-प्रभावी:** कोई dust आवश्यकता नहीं, केवल लेनदेन शुल्क
✅ **Reorg सुरक्षा:** व्यापक undo डेटा सही स्थिति पुनर्स्थापित करता है
✅ **परमाणु अपडेट:** LevelDB बैच के माध्यम से डेटाबेस सुसंगतता
✅ **पूर्ण इतिहास:** समय के साथ सभी असाइनमेंट का पूर्ण ऑडिट ट्रेल
✅ **स्वच्छ आर्किटेक्चर:** न्यूनतम Bitcoin Core संशोधन, पृथक PoCX कोड
✅ **उत्पादन तैयार:** पूर्णतः कार्यान्वित, परीक्षित, और संचालनरत

### कार्यान्वयन गुणवत्ता

- **कोड संगठन:** उत्कृष्ट - Bitcoin Core और PoCX के बीच स्पष्ट पृथक्करण
- **त्रुटि हैंडलिंग:** व्यापक सहमति सत्यापन
- **दस्तावेज़ीकरण:** कोड टिप्पणियां और संरचना अच्छी तरह से दस्तावेज़ित
- **परीक्षण:** कोर कार्यक्षमता परीक्षित, एकीकरण सत्यापित

### प्रमाणित मुख्य डिज़ाइन निर्णय

1. ✅ OP_RETURN-केवल दृष्टिकोण (बनाम UTXO-आधारित)
2. ✅ अलग डेटाबेस स्टोरेज (बनाम Coin extraData)
3. ✅ पूर्ण इतिहास ट्रैकिंग (बनाम केवल-वर्तमान)
4. ✅ हस्ताक्षर द्वारा स्वामित्व (बनाम UTXO खर्च)
5. ✅ सक्रियण विलंब (reorg हमलों को रोकता है)

सिस्टम एक स्वच्छ, रखरखाव योग्य कार्यान्वयन के साथ सभी आर्किटेक्चरल लक्ष्यों को सफलतापूर्वक प्राप्त करता है।

---

[← पिछला: सहमति और माइनिंग](3-consensus-and-mining.md) | [📘 विषय-सूची](index.md) | [अगला: समय सिंक्रनाइज़ेशन →](5-timing-security.md)
