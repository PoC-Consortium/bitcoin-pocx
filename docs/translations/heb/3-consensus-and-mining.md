[← הקודם: פורמט Plot](2-plot-format.md) | [📘 תוכן העניינים](index.md) | [הבא: הקצאות חישול →](4-forging-assignments.md)

---

# פרק 3: קונצנזוס ותהליך כרייה של Bitcoin-PoCX

מפרט טכני מלא של מנגנון קונצנזוס PoCX (Proof of Capacity neXt generation) ותהליך הכרייה המשולב ב-Bitcoin Core.

---

## תוכן העניינים

1. [סקירה](#סקירה)
2. [ארכיטקטורת קונצנזוס](#ארכיטקטורת-קונצנזוס)
3. [תהליך כרייה](#תהליך-כרייה)
4. [אימות בלוק](#אימות-בלוק)
5. [מערכת הקצאות](#מערכת-הקצאות)
6. [הפצת רשת](#הפצת-רשת)
7. [פרטים טכניים](#פרטים-טכניים)
8. [נספח: מפרטי אלגוריתמים](#נספח-מפרטי-אלגוריתמים)

---

## סקירה

Bitcoin-PoCX מיישם מנגנון קונצנזוס טהור של Proof of Capacity כתחליף מלא ל-Proof of Work של Bitcoin. זוהי שרשרת חדשה ללא דרישות תאימות לאחור.

**תכונות מפתח:**
- **יעיל אנרגטית:** הכרייה משתמשת בקובצי plot מיוצרים מראש במקום hashing חישובי
- **Deadlines עם עיקום זמן:** טרנספורמציית התפלגות (מעריכית→Weibull, צורה k=3) מפחיתה את שונות זמני הבלוקים תוך שמירה על ממוצע של 120 שניות
- **תמיכת הקצאות:** בעלי plots יכולים להאציל זכויות חישול לכתובות אחרות
- **אינטגרציית C++ טבעית:** אלגוריתמים קריפטוגרפיים מיושמים ב-C++ לאימות קונצנזוס

**זרימת כרייה:**
```
כורה חיצוני → get_mining_info → חישוב Nonce → submit_nonce →
תור המחשל → המתנת Deadline → חישול בלוק → הפצת רשת →
אימות בלוק → הרחבת שרשרת
```

---

## ארכיטקטורת קונצנזוס

### מבנה בלוק

בלוקי PoCX מרחיבים את מבנה הבלוק של Bitcoin עם שדות קונצנזוס נוספים:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed של plot (32 בתים)
    std::array<uint8_t, 20> account_id;       // כתובת plot (hash160 של 20 בתים)
    uint32_t compression;                     // רמת סילום; חייבת להיות בטווח [min, target] לגובה הבלוק (1-2 כיום, 7 לכל היותר)
    uint64_t nonce;                           // Nonce כרייה (64-bit)
    uint64_t quality;                         // איכות מוצהרת (פלט hash של PoC)
};

class CBlockHeader {
    // שדות Bitcoin סטנדרטיים
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // שדות קונצנזוס PoCX (מחליפים nBits ו-nNonce)
    int nHeight;                              // גובה בלוק (אימות ללא הקשר)
    uint256 generationSignature;              // חתימת יצירה (אנטרופיית כרייה)
    uint64_t nBaseTarget;                     // פרמטר קושי (קושי הפוך)
    PoCXProof pocxProof;                      // הוכחת כרייה

    // שדות חתימת בלוק
    std::array<uint8_t, 33> vchPubKey;        // מפתח ציבורי דחוס (33 בתים)
    std::array<uint8_t, 65> vchSignature;     // חתימה קומפקטית (65 בתים)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // עסקאות
};
```

**הערה:** החתימה (`vchSignature`) מוחרגת מחישוב hash הבלוק למניעת גמישות.

**יישום:** `src/primitives/block.h`

### חתימת יצירה

חתימת היצירה יוצרת אנטרופיית כרייה ומונעת התקפות חישוב מראש.

**חישוב:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**בלוק בראשית:** משתמש בחתימת יצירה ראשונית קבועה בקוד

**יישום:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (נקראת מתוך `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base Target (קושי)

Base target הוא ההפוך של קושי - ערכים גבוהים יותר משמעותם כרייה קלה יותר.

**אלגוריתם התאמה:**
- זמן בלוק יעד: 120 שניות (כל הרשתות)
- מרווח התאמה: כל בלוק
- משתמש בממוצע נע של base targets אחרונים
- מוגבל למניעת תנודות קושי קיצוניות

**יישום:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (מחושב ב-`src/node/blockstorage.cpp` בעת יצירת רשומת אינדקס הבלוק ונשמר במטמון כ-`CBlockIndex::nNextBaseTarget`); גודל החלון ב-`src/consensus/params.h`

### רמות סילום

PoCX תומך ב-proof-of-work מדורג בקובצי plot דרך רמות סילום (Xn).

בקוד, בשדות RPC ובשמות שגיאות רמת הסילום נקראת *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). שתי המילים מציינות אותו דבר.

**גבולות דינמיים:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // רמה מינימלית מתקבלת
    uint32_t nPoCXTargetCompression;  // רמה מומלצת
};
```

**לוח זמנים להגדלת סילום:**
- בחציות 1, 3, 7, 15 ו-31 (בערך בשנים 4, 12, 28, 60 ו-124) הרמה המינימלית ורמת היעד עולות כל אחת ב-1
- שומר על מרווח בטיחות בין עלויות יצירת plot לעלויות חיפוש
- רמת סילום מקסימלית: 7 (יעד = מינימום + 1, כאשר המינימום מוגבל ל-6)

**יישום:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## תהליך כרייה

### 1. אחזור מידע כרייה

**פקודת RPC:** `get_mining_info`

**תהליך:**
1. קרא ל-`GetNewBlockContext(chainman)` לאחזור מצב blockchain נוכחי
2. חשב גבולות דחיסה דינמיים לגובה הנוכחי
3. החזר פרמטרי כרייה

**תשובה:**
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

מוצגים רק השדות הספציפיים ל-PoCX. התשובה כוללת גם את שדות `getmininginfo` הסטנדרטיים: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, ובאופן אופציונלי `currentblockweight`, `currentblocktx`, `signet_challenge`.

**יישום:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**הערות:**
- `cs_main` מוחזק למשך כל הקריאה
- `target_quality` הוא תמיד הערך המקסימלי של uint64 (אינו בשימוש)
- `block_hash` הוא ה-hash של קצה השרשרת; יש להחזיר אותו ב-`submit_nonce` והוא מחוון ההתיישנות

### 2. כרייה חיצונית

**אחריות הכורה החיצוני:**
1. קרא קובצי plot מהדיסק
2. חשב scoop על בסיס חתימת יצירה וגובה
3. מצא nonce עם ה-deadline הטוב ביותר
4. הגש לצומת דרך `submit_nonce`

**פורמט קובץ Plot:**
- מבוסס על פורמט POC2 (Burstcoin)
- משופר עם תיקוני אבטחה ושיפורי מדרוגיות

**יישום כורה:** חיצוני (למשל, מבוסס על Scavenger)

### 3. הגשת Nonce ואימות

**פקודת RPC:** `submit_nonce`

**פרמטרים:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (אופציונלי)
```

- `raw_quality` הוא לידיעה בלבד: הצומת מחשב את האיכות מחדש ואינו משתמש בערך שהוגש
- `coinbase_outputs` הוא פיצול תשלומים אופציונלי של בריכה, מערך של `{address, amount_sat}`

**תוצאה:** `{ "raw_quality": ..., "poc_time": ... }` (האיכות המחושבת וזמן החישול עם עיקום זמן, בשניות)

**זרימת אימות (סדר מותאם):**

#### שלב 1: אימות פורמט מהיר
```cpp
// מזהה חשבון: 40 תווי hex = 20 בתים
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 תווי hex = 32 בתים
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### שלב 2: רכישת הקשר
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// מחזיר: height, generation_signature, base_target, block_hash
```

**נעילה:** `cs_main` נרכש לזמן קצר במהלך רכישת ההקשר ואימות הארנק

#### שלב 3: אימות הקשר
```cpp
// בדיקת גובה
if (height != context.height) reject;

// בדיקת hash הבלוק
if (block_hash != context.block_hash) reject;

// בדיקת חתימת יצירה
if (submitted_gen_sig != context.generation_signature) reject;

// בדיקת base target
if (base_target != context.base_target) reject;
```

#### שלב 4: אימות ארנק
```cpp
// קבע חותם אפקטיבי (בהתחשב בהקצאות)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// בדוק בכל ארנק טעון אם קיים המפתח הפרטי של החותם האפקטיבי
// haveAccountKey() מחזירה Available, Locked או Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**תמיכת הקצאות:** בעל plot עשוי להקצות זכויות חישול לכתובת אחרת. הארנק חייב להחזיק במפתח לחותם האפקטיבי, לא בהכרח לבעל ה-plot. די בארנק אחד שבו המפתח זמין; ארנק נעול מדווח בנפרד כדי שהמפעיל יוכל לבטל את נעילתו.

#### שלב 5: אימות דחיסה
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### שלב 6: אימות הוכחה
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 בתים
    block_height,
    nonce,
    seed,                // 32 בתים
    compression,
    &result             // פלט: איכות
);
```

**אלגוריתם:**
1. פענח חתימת יצירה מ-hex
2. חשב את האיכות ברמת הדחיסה שצוינה
3. חשב deadline גולמי = quality / base_target (ללא בדיקת סף)
4. החזר ערך איכות גולמי

**יישום:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### שלב 7: חישוב עיקום זמן
```cpp
// Deadline גולמי מותאם קושי (שניות)
uint64_t raw_deadline = quality / base_target;

// Deadline עם עיקום זמן (שניות), מוחזר לכורה כ-poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**נוסחת עיקום זמן:**
```
Y = scale * (X^(1/3))
כאשר:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**מטרה:** טרנספורמציה מהתפלגות מעריכית ל-Weibull (צורה k=3). פתרונות טובים מאוד מחושלים מאוחר יותר (לרשת יש זמן לסרוק את הדיסקים שלה) ופתרונות גרועים מחושלים מוקדם יותר. כך מתקצרים בלוקים ארוכים תוך שמירה על ממוצע של 120 שניות.

**יישום:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### שלב 8: הגשה למחשל
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // מחוון ההתיישנות היחיד
    coinbase_outputs  // פיצול תשלומים אופציונלי של בריכה (ריק = פלט יחיד)
);
```

**עיצוב מבוסס תור:**
- ההגשה נוספת לתור (נדחית אם התור מלא — `MAX_QUEUE_SIZE` = 1000, שגיאה `"Submission queue is full, please try again later"`)
- RPC חוזר מיד
- Thread עובד מעבד באופן אסינכרוני

**יישום:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. עיבוד תור המחשל

**ארכיטקטורה:**
- Thread עובד יחיד מתמיד
- תור הגשות FIFO
- מצב החישול מוגן על ידי `m_forging_mutex` (נכתב על ידי ה-thread העובד, נקרא על ידי ה-callback של החישול ההגנתי מתוך האימות)
- `cs_main` נלקח לזמן קצר בלבד, ולעולם אינו מוחזק בזמן המתנה

**לולאה ראשית של Thread עובד:**
```cpp
while (!shutdown) {
    // 1. בקשת חישול הגנתי (עדיפות עליונה)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. בדוק הגשות בתור
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. המתן ל-deadline או הגשה חדשה
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // מתעורר לפחות כל 30 שניות
    }
}
```

**חישול הגנתי:** כאשר מגיע בלוק מתחרה עבור אותו קצה שרשרת, האימות קורא ל-`TryDefensiveForge()` דרך callback רשום. אם לפתרון המקומי יש איכות טובה יותר (נמוכה יותר), ה-thread העובד מחשל מיד במקום להמתין ל-deadline שלו, והבלוק הנכנס נדחה עם `"pocx-defensive-forge"`. ראו [פרק 5: סנכרון זמן ואבטחה](5-timing-security.md#מנגנון-חישול-הגנתי).

**לוגיקת ProcessSubmission:**
```
1. קבל הקשר טרי: GetNewBlockContext(*chainman)

2. בדיקת התיישנות (ביטול שקט):
   - חוסר התאמה ב-block_hash → ביטול (מכסה גובה, gen_sig ו-reorgs)

3. חשב deadline עם עיקום זמן:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. השוואת איכות (נמוך יותר = טוב יותר):
   - אם quality >= current_best עבור אותו קצה שרשרת → ביטול

5. עדכן מצב חישול:
   - בטל חישול קיים (אם נמצא טוב יותר)
   - אחסן: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - חשב: forge_time = tip_block_time + deadline
   - אחסן את ה-hash של קצה השרשרת לזיהוי reorg
```

**יישום:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. המתנת Deadline וחישול בלוק

**WaitForDeadlineOrNewSubmission:**

**תנאי המתנה:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**כאשר Deadline מגיע - אימות הקשר טרי:**
```
1. קבל הקשר נוכחי: GetNewBlockContext(*chainman)

2. אימות hash של קצה השרשרת (מכסה גובה, gen_sig ו-reorgs):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. מקרה קצה base target:
   if (forging_base_target != current_base_target) {
       // חשב מחדש deadline עם base target חדש
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // המתן שוב
   }

4. הכל תקף → ForgeBlock()
```

**תהליך ForgeBlock:**

```
1. קבע חותם אפקטיבי (תמיכת הקצאות):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. צור סקריפט coinbase:
   coinbase_script = P2WPKH(effective_signer);  // משלם לחותם אפקטיבי

3. צור תבנית בלוק:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. פיצול תשלומי בריכה אופציונלי:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // היתרה לחותם האפקטיבי

5. הוסף הוכחת PoCX:
   block.pocxProof.account_id = plot_address;    // כתובת plot מקורית
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. חשב מחדש שורש merkle:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. חישול הגנתי בלבד: קדם את nTime ל-deadline המקורי (לפני החתימה)

8. חתום על בלוק (wallet->signPoCXBlock):
   // השתמש במפתח החותם האפקטיבי (עשוי להיות שונה מבעל plot)
   block.vchPubKey = effective_signer_pubkey;    // נקבע תחילה, hash הבלוק מכסה אותו
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. הגש לשרשרת:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. טיפול בתוצאה:
   if (accepted) {
       log_success();
       reset_forging_state();  // מוכן לבלוק הבא
   } else {
       log_failure();
       reset_forging_state();
   }
```

**יישום:**
- תזמור: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- שלבים 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- חתימה: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**החלטות עיצוב מפתח:**
- Coinbase משלם כברירת מחדל לחותם האפקטיבי (פלט יחיד, מכבד הקצאות); פיצול `coinbase_outputs` אופציונלי משלם לפלטים הרשומים ושולח את היתרה לחותם האפקטיבי. יעד ה-coinbase אינו נאכף בקונצנזוס
- ההוכחה מכילה כתובת plot מקורית (לאימות)
- חתימה ממפתח החותם האפקטיבי (הוכחת בעלות)
- יצירת תבנית כוללת עסקאות mempool אוטומטית

---

## אימות בלוק

### זרימת אימות בלוק נכנס

כאשר בלוק מתקבל מהרשת או מוגש מקומית, הוא עובר אימות במספר שלבים:

### שלב 1: אימות כותרת (CheckBlockHeader)

**אימות ללא הקשר:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**אימות PoCX (כאשר ENABLE_POCX מוגדר, fCheckPOW מופעל והגובה > 0):**

1. **אימות חתימה**: אמת את חתימת הבלוק באמצעות `VerifyPoCXBlockCompactSignature()` (שגיאה: `"bad-pocx-sig"`)
2. **בדיקת טווח דחיסה**: אמת ש-`compression` נמצא בגבולות שמחזירה `GetPoCXCompressionBounds()` (שגיאה: `"bad-pocx-compression"`)
3. **Proof of Capacity**: אימות מלא של הוכחת PoC באמצעות `ValidateProofOfCapacity()` (שגיאה: `"bad-pocx-proof"`)
4. **התאמת איכות**: האיכות שהוגשה חייבת להתאים לאיכות המחושבת (שגיאה: `"bad-pocx-quality-mismatch"`)

שלבים 3 ו-4 מדולגים כאשר `skip_pocx_proof` מוגדר, כלומר כאשר הוכחת הכותרת כבר אומתה (אימות באצווה במהלך סנכרון כותרות, `src/pocx/consensus/batch_validation.cpp`). ב-regtest מתקבלת במקומם הוכחה סינתטית דטרמיניסטית (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**יישום:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### שלב 2: אימות בלוק (CheckBlock)

**מאמת:**
- נכונות שורש merkle
- תקפות עסקאות
- דרישות coinbase
- מגבלות גודל בלוק
- כללי קונצנזוס Bitcoin סטנדרטיים

**יישום:** `src/validation.cpp:CheckBlock()`

### שלב 3: אימות כותרת הקשרי (ContextualCheckBlockHeader)

**אימות ספציפי ל-PoCX:**

```cpp
#ifdef ENABLE_POCX
    // שלב 1: אמת גובה בלוק
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // שלב 2: אמת חתימת יצירה
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // שלב 3: אמת base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // שלב 4: חותמת הזמן אינה רחוקה מדי בעתיד (MAX_FUTURE_BLOCK_TIME = 15 שניות)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // שלב 5: חותמת הזמן אינה חוזרת לאחור
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // שלב 6: אמת תזמון deadline (deadline עם עיקום זמן <= הזמן שעבר)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // שלב 7: חישול הגנתי (אינו כלל תקפות, העמית אינו נענש)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**שלבי אימות:**
1. **גובה:** חייב להיות הגובה הקודם + 1
2. **חתימת יצירה:** חייבת להתאים לערך המחושב מהבלוק הקודם
3. **Base Target:** חייב להתאים לערך שחושב מראש מהבלוק הקודם
4. **מגבלת עתיד:** חותמת הזמן מקדימה את השעון המקומי ב-15 שניות לכל היותר
5. **זמן מונוטוני:** חותמת הזמן אינה מוקדמת מזו של הבלוק הקודם
6. **תזמון deadline:** ה-deadline עם עיקום הזמן חייב להיות ≤ הזמן שעבר
7. **חישול הגנתי:** הבלוק נדחה אם המחשל המקומי מחזיק בפתרון טוב יותר עבור אותו קצה שרשרת (ראו [פרק 5](5-timing-security.md#מנגנון-חישול-הגנתי))

**יישום:** `src/validation.cpp:ContextualCheckBlockHeader()`

### שלב 4: חיבור בלוק (ConnectBlock)

**אימות הקשרי מלא:**

```cpp
#ifdef ENABLE_POCX
    // אימות חתימה מורחב עם תמיכת הקצאות
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**אימות חתימה מורחב:**
1. בצע אימות חתימה בסיסי
2. חלץ מזהה חשבון מ-pubkey משוחזר
3. קבל חותם אפקטיבי לכתובת plot: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. אמת שחשבון pubkey תואם לחותם אפקטיבי

**לוגיקת הקצאה:**
```cpp
// פונקציה טהורה: הקורא מאתר את ההקצאה באמצעות
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) ומעביר אותה כפרמטר
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // החזר חותם מוקצה
    }

    return plotAddress;  // אין הקצאה - בעל plot חותם
}
```

**יישום:**
- חיבור: `src/validation.cpp:ConnectBlock()`
- אימות מורחב: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- לוגיקת הקצאה: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### שלב 5: הפעלת שרשרת

**זרימת ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → אימות ואחסון לדיסק
    2. ActivateBestChain → עדכון קצה שרשרת אם זו השרשרת הטובה ביותר
    3. הודע לרשת על בלוק חדש
```

**יישום:** `src/validation.cpp:ProcessNewBlock()`

### סיכום אימות

**נתיב אימות מלא:**
```
קבלת בלוק
    ↓
CheckBlockHeader (חתימה, דחיסה, הוכחת PoC, התאמת איכות)
    ↓
CheckBlock (עסקאות, merkle)
    ↓
ContextualCheckBlockHeader (גובה, gen sig, base target, deadline)
    ↓
ConnectBlock (חתימה מורחבת עם הקצאות, מעברי מצב)
    ↓
ActivateBestChain (טיפול ב-reorg, הרחבת שרשרת)
    ↓
הפצת רשת
```

---

## מערכת הקצאות

### סקירה

הקצאות מאפשרות לבעלי plots להאציל זכויות חישול לכתובות אחרות תוך שמירה על בעלות plot.

**מקרי שימוש:**
- כריית בריכה (plots מוקצים לכתובת בריכה)
- אחסון קר (מפתח כרייה נפרד מבעלות plot)
- כרייה רב-צדדית (תשתית משותפת)

### ארכיטקטורת הקצאות

**עיצוב OP_RETURN בלבד:**
- הקצאות מאוחסנות בפלטי OP_RETURN (לא UTXO)
- אין דרישות הוצאה (אין dust, אין עמלות להחזקה)
- נעקב ב-CCoinsViewCache במצב מורחב
- מופעל לאחר תקופת עיכוב (ברירת מחדל: 30 בלוקים; 4 ב-regtest)

**מצבי הקצאה:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // אין הקצאה קיימת
    ASSIGNING = 1,   // הקצאה ממתינה להפעלה (תקופת עיכוב)
    ASSIGNED = 2,    // הקצאה פעילה, חישול מותר
    REVOKING = 3,    // ביטול ממתין (תקופת עיכוב, עדיין פעיל)
    REVOKED = 4      // ביטול הושלם, הקצאה כבר לא פעילה
};
```

### יצירת הקצאות

**פורמט עסקה:**
```cpp
Transaction {
    inputs: [...]  // לפחות קלט P2WPKH אחד מכתובת ה-plot (מוכיח בעלות)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // push יחיד של 44 בתים (ASSIGNMENT_MARKER)
    ]
}
```

**כללי אימות:**
1. קלט חייב להיות חתום על ידי בעל plot (מוכיח בעלות): קלט P2WPKH מכתובת ה-plot, חתום ב-SIGHASH_ALL רגיל
2. OP_RETURN מכיל נתוני הקצאה תקפים
3. Plot חייב להיות UNASSIGNED או REVOKED
4. אין הקצאות ממתינות כפולות ב-mempool, ולכל היותר הקצאה אחת לכל plot בבלוק
5. עמלת עסקה מינימלית שולמה

**הפעלה:**
- הקצאה הופכת ל-ASSIGNING בגובה אישור
- הופכת ל-ASSIGNED לאחר תקופת עיכוב (4 בלוקים regtest, 30 בלוקים mainnet)
- עיכוב מונע הקצאות מחדש מהירות במהלך מרוצי בלוקים

**יישום:** `src/pocx/assignments/opcodes.h`, אימות ב-ConnectBlock

### ביטול הקצאות

**פורמט עסקה:**
```cpp
Transaction {
    inputs: [...]  // לפחות קלט P2WPKH אחד מכתובת ה-plot (מוכיח בעלות)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // push יחיד של 24 בתים (REVOCATION_MARKER)
    ]
}
```

**כללי אימות:**
1. אותה הוכחת בעלות כמו בהקצאות
2. Plot חייב להיות ASSIGNED (שגיאה: `"cannot-revoke-inactive"`); לא ניתן לבטל הקצאה שעדיין נמצאת בעיכוב ההפעלה שלה
3. לכל היותר ביטול אחד לכל plot בבלוק, ולא באותו בלוק שבו יש הקצאה לאותו plot

**אפקט:**
- המצב עובר ל-REVOKING
- לאחר `nForgingRevocationDelay` בלוקים (720 ב-mainnet, 8 ב-regtest), המצב עובר ל-REVOKED
- בעל ה-plot יכול לחשל שוב לאחר שהביטול נכנס לתוקף
- ניתן ליצור הקצאה חדשה לאחר מכן

### אימות הקצאות במהלך כרייה

**קביעת חותם אפקטיבי:**
```cpp
// באימות submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// בחישול בלוק
coinbase_script = P2WPKH(effective_signer);  // התגמול הולך לכאן כברירת מחדל

// בחתימת בלוק
signature = effective_signer_key.SignCompact(hash);  // חייב לחתום עם חותם אפקטיבי
```

**אימות בלוק:**
```cpp
// ב-VerifyPoCXBlockCompactSignature (מורחב)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**תכונות מפתח:**
- הוכחה תמיד מכילה כתובת plot מקורית
- חתימה חייבת להיות מחותם אפקטיבי
- Coinbase משלם לחותם אפקטיבי כברירת מחדל (פיצול `coinbase_outputs` אופציונלי, היתרה לחותם האפקטיבי; לא נאכף בקונצנזוס)
- אימות משתמש במצב הקצאה בגובה בלוק

---

## הפצת רשת

### הכרזת בלוק

**פרוטוקול P2P Bitcoin סטנדרטי:**
1. בלוק שחושל מוגש דרך `ProcessNewBlock()`
2. בלוק מאומת ומתווסף לשרשרת
3. הודעת רשת: `m_options.signals->BlockConnected()`
4. שכבת P2P משדרת בלוק לעמיתים

**יישום:** net_processing Bitcoin Core סטנדרטי

### שידור בלוק

**Compact Blocks (BIP 152):**
- משמש להפצת בלוקים יעילה
- רק מזהי עסקאות נשלחים תחילה
- עמיתים מבקשים עסקאות חסרות

**שידור בלוק מלא:**
- גיבוי כאשר compact blocks נכשלים
- נתוני בלוק מלאים מועברים

### Reorgs של השרשרת

**טיפול ב-Reorg:**
```cpp
// ב-thread העובד של המחשל
if (current_tip_hash != stored_tip_hash) {
    // זוהה reorg של השרשרת
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**ברמת Blockchain:**
- טיפול reorg Bitcoin Core סטנדרטי
- שרשרת טובה ביותר נקבעת לפי chainwork
- בלוקים מנותקים חוזרים ל-mempool

---

## פרטים טכניים

### מניעת קיפאון

**דפוס קיפאון ABBA (נמנע):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**פתרון:**
1. **submit_nonce:** `cs_main` נלקח פעמיים לזמן קצר, ולעולם אינו מוחזק במהלך אימות ההוכחה
   - `GetNewBlockContext()` מטפל בנעילה פנימית
   - רכישה קצרה שנייה לצורך איתור ההקצאה
   - כל האימות לפני הגשה למחשל

2. **מחשל:** ארכיטקטורה מבוססת תור
   - Thread עובד יחיד (מבוצע לו join בעת כיבוי)
   - הקשר טרי בכל גישה
   - `cs_main` נלקח רק לבדיקות קצרות של קצה השרשרת, ולעולם לא בזמן החזקת `cs_wallet`

3. **בדיקות ארנק:** מבוצעות לפני פעולות יקרות
   - דחייה מוקדמת אם אין מפתח זמין
   - נפרד מגישה למצב blockchain

### אופטימיזציות ביצועים

**אימות Fail-Fast:**
```
1. בדיקות פורמט (מיידיות)
2. אימות הקשר (קל)
3. אימות ארנק (מקומי)
4. אימות הוכחה (SIMD יקר)
```

**אחזור הקשר יחיד:**
- קריאת `GetNewBlockContext()` אחת להגשה
- שמירת תוצאות לבדיקות מרובות
- רכישת cs_main קצרה נוספת אחת (איתור ההקצאה ב-RPC, זמן קצה השרשרת במחשל)

**יעילות תור:**
- מבנה הגשה קל
- אין base_target/deadline בתור (מחושב מחדש טרי)
- טביעת רגל זיכרון מינימלית

### טיפול בהתיישנות

**עיצוב מחשל "טיפש":**
- אין הרשמות לאירועי ממשק האימות (ה-hook היחיד הוא ה-callback של החישול ההגנתי, המופעל מתוך אימות הכותרות)
- אימות עצל כשנדרש
- ביטולים שקטים של הגשות מיושנות

**יתרונות:**
- ארכיטקטורה פשוטה
- ללא סנכרון מורכב
- עמיד למקרי קצה

**מקרי קצה מטופלים:**
- שינויי hash של קצה השרשרת (בלוק חדש, גובה חדש, חתימת יצירה חדשה) → ביטול
- שינויי base target → חשב מחדש deadline
- Reorgs → איפוס מצב החישול

### פרטים קריפטוגרפיים

**חתימת יצירה:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash חתימת בלוק:**
```cpp
// משתמש ב-HashWriter (double-SHA256) עם סריאליזציית Bitcoin (מחרוזות עם קידומת אורך)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**פורמט חתימה קומפקטית:**
- 65 בתים: [recovery_id][r][s]
- מאפשר שחזור מפתח ציבורי
- משמש ליעילות מקום

**מזהה חשבון:**
- HASH160 של 20 בתים של מפתח ציבורי דחוס
- אותו hash מפתח בן 20 בתים כמו ב-witness program של P2WPKH; PoCX מקבל רק כתובות P2WPKH (bech32)

### מגבלות ידועות

1. אין מטריקות ביצועים (קצבי הגשה, התפלגויות deadline)
2. אין קטגוריזציה מפורטת של שגיאות לכורים
3. שאילתות מוגבלות של מצב המחשל (deadline נוכחי, עומק תור)

---

## הפניות לקוד

**יישומי ליבה:**
- ממשק RPC: `src/pocx/rpc/mining.cpp`
- תור המחשל: `src/pocx/mining/scheduler.cpp`
- אימות הוכחה: `src/pocx/consensus/proof.cpp`
- אימות חתימה: `src/pocx/consensus/signature.cpp`
- עיקום זמן: `src/pocx/algorithms/time_bending.cpp`
- אימות בלוק: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- לוגיקת הקצאה: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- ניהול הקשר: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**מבני נתונים:**
- פורמט בלוק: `src/primitives/block.h`
- פרמטרי קונצנזוס: `src/consensus/params.h`
- מעקב הקצאות: `src/coins.h` (הרחבות CCoinsViewCache)

---

## נספח: מפרטי אלגוריתמים

### נוסחת עיקום זמן

**הגדרה מתמטית:**
```
raw_deadline = quality / base_target  (גולמי)

time_bended_deadline = scale * (raw_deadline)^(1/3)

כאשר:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**יישום:**
- אריתמטיקת נקודה קבועה (פורמט Q42)
- חישוב שורש שלישי למספרים שלמים בלבד
- מותאם לאריתמטיקת 256-bit

### חישוב איכות

**תהליך:**
1. גזור את אינדקס ה-scoop (0–4095) מחתימת היצירה ומהגובה
2. השג את ה-scoop הזה של ה-nonce ברמת הסילום המוצהרת: כורה קורא אותו מה-plot, מאמת מייצר אותו מחדש (XOR של 2^level nonces בסיסיים)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. התוצאה היא האיכות (נמוך יותר עדיף)

**סילום:**
- רמה X0: קו בסיס POC2 (תיאורטי)
- רמה X1: קו בסיס XOR-transpose
- רמה Xn: 2^(n-1) × עבודת X1 מוטמעת
- סילום גבוה יותר = יותר עבודת ייצור plot

### התאמת Base Target

**התאמה בכל בלוק:**
1. חשב ממוצע נע של base targets אחרונים
2. חשב פרק זמן בפועל מול פרק זמן יעד לחלון גלילה
3. התאם base target באופן פרופורציונלי
4. הגבל למניעת תנודות קיצוניות

**נוסחה:**
```
avg_base_target = moving_average(base targets אחרונים)

// תיקון היברידי: זמן שעון קיר מותאם לפי deadlines מעוקמים
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target של כל בלוק בחלון (ה-deadline הגולמי, הלא-מעוקם, שלו)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // לעולם לא קל יותר מבלוק הבראשית
new_base_target = max(new_base_target, 1)
```

הבלוק שאחרי בלוק הבראשית משתמש ב-base target של בלוק הבראשית ללא שינוי.

---

*תיעוד זה משקף את יישום קונצנזוס PoCX נכון לגרסה v31.3.1-pocx (דצמבר 2026).*

---

[← הקודם: פורמט Plot](2-plot-format.md) | [📘 תוכן העניינים](index.md) | [הבא: הקצאות חישול →](4-forging-assignments.md)
