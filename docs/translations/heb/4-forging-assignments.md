[← הקודם: קונצנזוס וכרייה](3-consensus-and-mining.md) | [📘 תוכן העניינים](index.md) | [הבא: סנכרון זמן →](5-timing-security.md)

---

# פרק 4: מערכת הקצאות כרייה של PoCX

## תקציר מנהלים

מסמך זה מתאר את מערכת הקצאות הכרייה **המיושמת** של PoCX באמצעות ארכיטקטורת OP_RETURN בלבד. המערכת מאפשרת לבעלי plots להאציל זכויות כרייה לכתובות נפרדות באמצעות עסקאות on-chain, עם בטיחות reorg מלאה ופעולות מסד נתונים אטומיות.

**סטטוס:** ✅ מיושם ופעיל במלואו

## פילוסופיית עיצוב ליבה

**עקרון מפתח:** הקצאות הן הרשאות, לא נכסים

- אין UTXOs מיוחדים לעקוב או להוציא
- מצב הקצאה מאוחסן בנפרד ממערך UTXO
- בעלות מוכחת על ידי חתימת עסקה, לא הוצאת UTXO
- מעקב היסטוריה מלא לנתיב ביקורת שלם
- עדכוני מסד נתונים אטומיים דרך כתיבות אצווה LevelDB

## מבנה עסקה

### פורמט עסקת הקצאה

```
קלטים:
  לפחות קלט אחד חייב להוציא פלט P2WPKH של כתובת ה-plot,
  חתום ב-SIGHASH_ALL רגיל (מוכיח בעלות + משלם עמלות).
  הארנק ממקם קלט זה ראשון; קלטים נוספים יכולים לכסות עמלות.

פלטים:
  [0]: OP_RETURN (סמן POCX + כתובת plot + כתובת כרייה)
       פורמט: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       גודל: 46 בתים סה"כ (1 בית OP_RETURN + 1 בית אורך + 44 בתים נתונים)
       ערך: 0 BTC (בלתי ניתן להוצאה, לא נוסף למערך UTXO)

  [1]: עודף חזרה למשתמש (אופציונלי, P2WPKH סטנדרטי)
```

**יישום:** `src/pocx/assignments/opcodes.cpp`

### פורמט עסקת ביטול

```
קלטים:
  לפחות קלט אחד חייב להוציא פלט P2WPKH של כתובת ה-plot,
  חתום ב-SIGHASH_ALL רגיל (מוכיח בעלות + משלם עמלות).
  הארנק ממקם קלט זה ראשון; קלטים נוספים יכולים לכסות עמלות.

פלטים:
  [0]: OP_RETURN (סמן XCOP + כתובת plot)
       פורמט: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       גודל: 26 בתים סה"כ (1 בית OP_RETURN + 1 בית אורך + 24 בתים נתונים)
       ערך: 0 BTC (בלתי ניתן להוצאה, לא נוסף למערך UTXO)

  [1]: עודף חזרה למשתמש (אופציונלי, P2WPKH סטנדרטי)
```

**יישום:** `src/pocx/assignments/opcodes.cpp`

### סמנים

- **סמן הקצאה:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **סמן ביטול:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**יישום:** `src/pocx/assignments/opcodes.cpp`

### מאפייני עסקה מפתח

- עסקאות Bitcoin סטנדרטיות (ללא שינויי פרוטוקול)
- פלטי OP_RETURN בלתי ניתנים להוצאה מוכחית (אף פעם לא נוספים למערך UTXO)
- בעלות plot מוכחת על ידי חתימת SIGHASH_ALL על קלט כלשהו שמוציא מכתובת ה-plot
- עלות נמוכה (~200 בתים, בדרך כלל <0.0001 BTC עמלה)
- הארנק בוחר אוטומטית את ה-UTXO הגדול ביותר מכתובת plot להוכחת בעלות

## ארכיטקטורת מסד נתונים

### מבנה אחסון

כל נתוני ההקצאה מאוחסנים באותו מסד נתונים LevelDB כמערך UTXO (`chainstate/`), אך עם קידומות מפתח נפרדות:

```
chainstate/ LevelDB:
├─ מערך UTXO (Bitcoin Core סטנדרטי)
│  └─ קידומת 'C': COutPoint → Coin
│
└─ מצב הקצאות (תוספות PoCX)
   └─ קידומת 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ היסטוריה מלאה: כל ההקצאות לכל plot לאורך זמן
```

**יישום:** `src/txdb.cpp`

### מבנה ForgingAssignment

```cpp
struct ForgingAssignment {
    // זהות
    std::array<uint8_t, 20> plotAddress;      // בעל plot (hash P2WPKH של 20 בתים)
    std::array<uint8_t, 20> forgingAddress;   // מחזיק זכויות כרייה (hash P2WPKH של 20 בתים)

    // מחזור חיי הקצאה
    uint256 assignment_txid;                   // עסקה שיצרה הקצאה
    int assignment_height;                     // גובה בלוק שנוצר
    int assignment_effective_height;           // מתי נהייה פעיל (גובה + עיכוב)

    // מחזור חיי ביטול
    bool revoked;                              // האם בוטל?
    uint256 revocation_txid;                   // עסקה שביטלה
    int revocation_height;                     // גובה בלוק שבוטל
    int revocation_effective_height;           // מתי ביטול אפקטיבי (גובה + עיכוב)

    // מתודות שאילתת מצב
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**יישום:** `src/coins.h`

### מצבי הקצאה

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // אין הקצאה קיימת
    ASSIGNING = 1,   // הקצאה נוצרה, ממתין לעיכוב הפעלה
    ASSIGNED = 2,    // הקצאה פעילה, כרייה מותרת
    REVOKING = 3,    // בוטל, אך עדיין פעיל במהלך תקופת עיכוב
    REVOKED = 4      // בוטל לחלוטין, כבר לא פעיל
};
```

**יישום:** `src/coins.h`

### מפתחות מסד נתונים

```cpp
// מפתח היסטוריה: מאחסן רשומת הקצאה מלאה
// פורמט מפתח: (קידומת, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // כתובת plot (20 בתים)
    int assignment_height;                // גובה לאופטימיזציית מיון
    uint256 assignment_txid;              // מזהה עסקה
};
```

**יישום:** `src/txdb.cpp`

### מעקב היסטוריה

- כל הקצאה מאוחסנת לצמיתות (לעולם לא נמחקת אלא אם reorg)
- הקצאות מרובות לכל plot נעקבות לאורך זמן
- מאפשר נתיב ביקורת מלא ושאילתות מצב היסטוריות
- הקצאות מבוטלות נשארות במסד נתונים עם `revoked=true`

## עיבוד בלוק

### אינטגרציית ConnectBlock

הקצאות וביטולי OP_RETURN מעובדים במהלך חיבור בלוק ב-`validation.cpp`:

```cpp
// מיקום: אחרי אימות סקריפט, לפני UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // פרסור נתוני OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // אימות בעלות (tx חייב להיות חתום על ידי בעל plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // בדיקת מצב plot (חייב להיות UNASSIGNED או REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // לכל היותר הקצאה אחת לכל plot בכל בלוק
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // יצירת הקצאה חדשה
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // אחסון נתוני undo
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // פרסור נתוני OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // אימות בעלות
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // קבלת הקצאה נוכחית - חייבת להיות במצב ASSIGNED כדי לבטל
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // לכל היותר ביטול אחד לכל plot בכל בלוק, וללא ביטול עבור
            // plot שהוקצה באותו בלוק
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // אחסון מצב ישן ל-undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // סימון כמבוטל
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

// UpdateCoins ממשיך כרגיל (מדלג אוטומטית על פלטי OP_RETURN)
```

**יישום:** `src/validation.cpp:ConnectBlock()`

### אימות בעלות

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // בדוק שלפחות קלט אחד חתום על ידי בעל plot ב-SIGHASH_ALL רגיל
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
            // ה-witness של P2WPKH הוא <signature> <pubkey>; הבית האחרון של החתימה
            // הוא סוג ה-hash. אימות הסקריפט בודק את החתימה עצמה.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

רק `SIGHASH_ALL` רגיל מאשר את הסמן: `NONE` ו-`SINGLE` אינם מתחייבים לפלט ה-OP_RETURN, ו-`ALL|ANYONECANPAY` מוחרג ככלל מחמיר במכוון.

**יישום:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### עיכובי הפעלה

להקצאות וביטולים יש עיכובי הפעלה הניתנים להגדרה למניעת התקפות reorg:

```cpp
// פרמטרי קונצנזוס (ניתנים להגדרה לכל רשת)
// ערכי mainnet/testnet (זמן בלוק של 2 דקות); regtest משתמש ב-4 וב-8
consensus.nForgingAssignmentDelay = 30;    // עיכוב הפעלת הקצאה (~שעה)
consensus.nForgingRevocationDelay = 720;   // עיכוב הפעלת ביטול (~יום)
```

**מעברי מצב:**
- הקצאה: `UNASSIGNED → ASSIGNING (עיכוב) → ASSIGNED`
- ביטול: `ASSIGNED → REVOKING (עיכוב) → REVOKED`

**יישום:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## אימות Mempool

עסקאות הקצאה וביטול מאומתות בקבלת mempool לדחיית עסקאות לא תקפות לפני הפצת רשת.

### בדיקות ברמת עסקה (CheckTransaction)

מבוצעות ב-`src/consensus/tx_check.cpp` ללא גישה למצב שרשרת:

1. **מקסימום OP_RETURN POCX אחד:** עסקה לא יכולה להכיל סמני POCX/XCOP מרובים

**יישום:** `src/consensus/tx_check.cpp`

### בדיקות קבלת Mempool (PreChecks)

מבוצעות ב-`src/validation.cpp` עם גישה מלאה למצב שרשרת ו-mempool:

#### אימות הקצאה

1. **בעלות Plot:** עסקה חייבת להיות חתומה על ידי בעל plot (SIGHASH_ALL רגיל)
2. **מצב Plot:** Plot חייב להיות UNASSIGNED (0) או REVOKED (4)
3. **התנגשויות Mempool:** אין הקצאה אחרת ל-plot זה ב-mempool (`assignment-conflict`), אלא אם עסקה זו מחליפה אותה באמצעות RBF

#### אימות ביטול

1. **בעלות Plot:** עסקה חייבת להיות חתומה על ידי בעל plot (SIGHASH_ALL רגיל)
2. **הקצאה פעילה:** Plot חייב להיות במצב ASSIGNED (2) בלבד
3. **התנגשויות Mempool:** אין ביטול אחר ל-plot זה ב-mempool (`revocation-conflict`), אלא אם עסקה זו מחליפה אותו באמצעות RBF

עסקאות הקצאה וביטול שנבנות על ידי הארנק מאותתות RBF, כך שניתן להעלות את העמלה של עסקה תקועה. חבילות נבדקות באותו אופן: שתי עסקאות בחבילה אחת אינן רשאיות לכוון לאותו plot (`package-assignment-conflict`).

**יישום:** `src/validation.cpp:PreChecks()`

### פינוי מה-Mempool

לאחר חיבור בלוק או השלמת reorg, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` מפנה עסקאות הקצאה וביטול שמצב ה-plot שלהן כבר אינו מתיר אותן בגובה הבא (למשל, הקצאה שנייה ל-plot שזה עתה הוקצה בבלוק).

**יישום:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### זרימת אימות

```
שידור עסקה
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ מקסימום OP_RETURN POCX אחד
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ אימות בעלות plot
  ✓ בדיקת מצב הקצאה
  ✓ בדיקת התנגשויות mempool
       ↓
   תקף → קבלה ל-Mempool
   לא תקף → דחייה (לא להפיץ)
       ↓
כריית בלוק
       ↓
ConnectBlock() [validation.cpp]
  ✓ אימות מחדש של כל הבדיקות (הגנה בעומק)
  ✓ החלת שינויי מצב
  ✓ רישום מידע undo
```

### הגנה בעומק

כל בדיקות אימות mempool מבוצעות מחדש במהלך `ConnectBlock()` להגנה מפני:
- התקפות עקיפת mempool
- בלוקים לא תקפים מכורים זדוניים
- מקרי קצה במהלך תרחישי reorg

אימות בלוק נשאר סמכותי לקונצנזוס.

## עדכוני מסד נתונים אטומיים

### ארכיטקטורה תלת-שכבתית

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (מטמון זיכרון)        │  ← שינויי הקצאה נעקבים בזיכרון
│   - Coins: cacheCoins                   │
│   - Assignments: pendingAssignments     │
│   - מעקב dirty: dirtyPlots              │
│   - מחיקות: deletedAssignments          │
│   - מעקב זיכרון: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (שכבת מסד נתונים)        │  ← כתיבה אטומית יחידה
│   - BatchWrite(): UTXOs + Assignments   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (אחסון דיסק)                  │  ← ערבויות ACID
│   - עסקה אטומית                         │
└─────────────────────────────────────────┘
```

### תהליך Flush

כאשר `view.Flush()` נקרא במהלך חיבור בלוק:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // אסוף את שורות ההקצאה של כל ה-plots המסומנים dirty
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // קריאה אחת מעבירה coins, כתיבות הקצאה ו-tombstones ל-view הבסיסי
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite זורקת חריגה בכשל, כך שהגעה לכאן פירושה שהכתיבה בוצעה
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**יישום:** `src/coins.cpp:Flush()`

### כתיבת אצווה למסד נתונים

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. סמן מצב מעבר
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. כתוב את כל שינויי coins (flush גדול מפוצל למספר אצוות)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. הוסף את שינויי ההקצאה לאצווה הסופית
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. סמן מצב עקבי
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (זורק חריגה בכשל)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // קבוצה של מפתחות שורה (plot, height, txid)
{
    // כתוב שורות היסטוריה, תוך דילוג על שורות שעומדות להימחק
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // מחק שורות שסומנו ב-tombstone; כל tombstone מציין את השורה הפיזית שלו
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**יישום:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### ערבויות אטומיות

- כתיבות ומחיקות של הקצאות נכנסות לאצוות ה-coins הסופית ומבוצעות אטומית יחד עם סמן `DB_BEST_BLOCK`
- Coins והקצאות לעולם אינם נכתבים בפעולות נפרדות
- אם flush נקטע, שחזור הקריסה `DB_HEAD_BLOCKS` של Bitcoin Core משחזר (replay) את הבלוקים המושפעים ובונה מחדש הן את ה-coins והן את ההקצאות מנתוני הבלוקים (`ApplyAssignmentEffectsForReplay` ב-`src/pocx/assignments/replay.cpp`)

## טיפול ב-Reorg

### מבנה נתוני Undo

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // הקצאה נוספה (מחק ב-undo)
        MODIFIED = 1,   // הקצאה שונתה (שחזר ב-undo)
        REVOKED = 2     // הקצאה בוטלה (בטל ביטול ב-undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // מצב מלא לפני שינוי
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // נתוני undo UTXO
    std::vector<ForgingUndo> vforgingundo;  // נתוני undo הקצאה
};
```

**יישום:** `src/undo.h`

### תהליך DisconnectBlock

כאשר בלוק מנותק במהלך reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... ניתוק UTXO סטנדרטי ...

    // קרא נתוני undo מדיסק
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // בטל שינויי הקצאה (עבד בסדר הפוך)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // הקצאה נוספה - הסר אותה
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // הקצאה בוטלה - שחזר מצב לא-מבוטל
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // הקצאה שונתה - שחזר מצב קודם
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**יישום:** `src/validation.cpp:DisconnectBlock()`

### ניהול מטמון במהלך Reorg

```cpp
class CCoinsViewCache {
private:
    // מטמוני הקצאה
    mutable PendingAssignmentsMap pendingAssignments;      // plot → שורות הקצאה ממתינות
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // עקוב plots משונים
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstones: שורות (plot, height, txid) למחיקה ב-flush
    mutable size_t cachedAssignmentsUsage{0};              // מעקב זיכרון

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // בטל tombstone עבור אותה שורה פיזית (tx שנכרתה מחדש באותו גובה)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. הסר את השורה מ-pendingAssignments אם היא קיימת
        // 2. סמן ב-tombstone כל שורה שכבר נכתבה עם txid זה, לפי המפתח הפיזי שלה
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. רשום אזהרה ללוג אם ההקצאה לא נמצאה באף אחד מהמקומות
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // החלף במקום שורה ממתינה קיימת עבור txid זה (שומר על שורה
        // אחת לכל plot ו-txid); הוסף רק אם אין כזו
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**יישום:** `src/coins.cpp`

## ממשק RPC

### פקודות צומת (ללא ארנק נדרש)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

מחזיר את סטטוס ההקצאה המאושר לכתובת plot, בקצה השרשרת הנוכחי או ב-`height` האופציונלי:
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

- הקצאה מבוטלת מדווחת בנוסף את `revocation_txid`, `revocation_height` ו-`revocation_effective_height`
- plot ללא הקצאה מחזיר `has_assignment: false`, `state: "UNASSIGNED"` ו-`forging_address` ריק
- כאשר `height` מושמט וה-mempool מחזיק הקצאה או ביטול לא מאושרים עבור ה-plot, מתווסף אובייקט `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` רק עבור הקצאות). כל שאר השדות נשארים התצוגה המאושרת.

**יישום:** `src/pocx/rpc/assignments.cpp`

### פקודות ארנק (ארנק נדרש)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

יוצר עסקת הקצאה:
- בוחר אוטומטית UTXO הגדול ביותר מכתובת plot להוכחת בעלות
- בונה עסקה עם OP_RETURN + פלט עודף (העודף מושמט אם היה dust)
- חותם עם מפתח בעל plot
- משדר לרשת

מחזיר `txid`, `hex`, `plot_address` ו-`forging_address`. ה-`fee_rate` האופציונלי נקוב ב-BTCX/kvB.

**יישום:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

יוצר עסקת ביטול:
- בוחר אוטומטית UTXO הגדול ביותר מכתובת plot להוכחת בעלות
- בונה עסקה עם OP_RETURN + פלט עודף (העודף מושמט אם היה dust)
- חותם עם מפתח בעל plot
- משדר לרשת

מחזיר `txid`, `hex` ו-`plot_address`.

**יישום:** `src/pocx/rpc/assignments_wallet.cpp`

#### עסקאות שנדחו

אם ה-mempool המקומי אינו מקבל את העסקה (למשל `plot-not-available-for-assignment`, `cannot-revoke-inactive` או התנגשות mempool), שתי הפקודות נכשלות עם `RPC_TRANSACTION_REJECTED` והארנק נוטש את העסקה, כך שהקלטים שלה ניתנים שוב להוצאה והיא אינה מוגשת מחדש מאוחר יותר. עם `-walletbroadcast=0` העסקה רק נרשמת בארנק ולא מתבצעת כל בדיקה.

### יצירת עסקת ארנק

תהליך יצירת עסקת ארנק:

```cpp
1. פרסור ואימות כתובות (חייבות להיות P2WPKH bech32)
2. בנה את פלט ה-OP_RETURN
3. קבע את קצב העמלה; נעשה שימוש רק ב-coins מאושרים
4. התחל עם ה-UTXO הגדול ביותר מכתובת plot (מוכיח בעלות)
5. הוסף קלטי plot נוספים, ולאחר מכן קלטי ארנק אחרים, עד לכיסוי העמלה
6. הוסף פלט עודף, או וותר על עודף אם העודף היה dust
7. חתום פעם אחת ב-SIGHASH_ALL
8. ה-RPC מבצע commit לעסקה ומשדר אותה
```

**תובנה מפתח:** הארנק חייב להוציא מכתובת plot להוכחת בעלות, אז הוא מאלץ אוטומטית בחירת coins מאותה כתובת.

**יישום:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## מבנה קבצים

### קובצי יישום ליבה

```
src/
├── coins.h                        # מבנה ForgingAssignment, מתודות CCoinsViewCache [710 שורות]
├── coins.cpp                      # ניהול מטמון, כתיבות אצווה [603 שורות]
│
├── txdb.h                         # מתודות הקצאה CCoinsViewDB [90 שורות]
├── txdb.cpp                       # קריאה/כתיבה למסד נתונים [349 שורות]
│
├── undo.h                         # מבנה ForgingUndo ל-reorgs
│
├── validation.cpp                 # אינטגרציית ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # פורמט OP_RETURN, פרסור, אימות
    │   ├── opcodes.cpp            # [259 שורות] הגדרות סמנים, פעולות OP_RETURN, בדיקת בעלות
    │   ├── assignment_state.h     # עוזרי GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # פונקציות שאילתת מצב הקצאה
    │   ├── replay.h               # ארגון מחדש/שחזור של אפקטי הקצאה
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (נתיב reorg)
    │   ├── transactions.h         # API יצירת עסקת ארנק
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # פקודות RPC צומת (ללא ארנק)
    │   ├── assignments.cpp        # RPCs get_assignment, list_assignments
    │   ├── assignments_wallet.h   # פקודות RPC ארנק
    │   └── assignments_wallet.cpp # RPCs create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, base target בראשית, לוח זמני דחיסה
```

> **הערה:** קבועי העיכוב `nForgingAssignmentDelay` / `nForgingRevocationDelay` נמצאים ב-`Consensus::Params` של Bitcoin Core (`src/consensus/params.h`) ונקבעים לכל רשת ב-`src/kernel/chainparams.cpp` — לא ב-`pocx/consensus/params.h`.

## מאפייני ביצועים

### פעולות מסד נתונים

- **קבל הקצאה נוכחית:** O(n) - סריקת כל ההקצאות לכתובת plot למציאת האחרונה
- **קבל היסטוריית הקצאות:** O(n) - איטרציה על כל ההקצאות ל-plot
- **צור הקצאה:** O(1) - הוספה יחידה
- **בטל הקצאה:** O(1) - עדכון יחיד
- **Reorg (להקצאה):** O(1) - החלת נתוני undo ישירה

כאשר n = מספר הקצאות ל-plot (בדרך כלל קטן, < 10)

### שימוש בזיכרון

- **להקצאה:** ~160 בתים (מבנה ForgingAssignment)
- **תקורת מטמון:** תקורת hash map למעקב dirty
- **בלוק טיפוסי:** <10 הקצאות = <2 KB זיכרון

### שימוש בדיסק

- **להקצאה:** ~200 בתים בדיסק (עם תקורת LevelDB)
- **10000 הקצאות:** ~2 MB שטח דיסק
- **זניח בהשוואה למערך UTXO:** <0.001% מ-chainstate טיפוסי

## מגבלות נוכחיות ועבודה עתידית

### גיזום היסטוריית הקצאות

**נוכחי:** כל ההקצאות מאוחסנות לזמן בלתי מוגבל

**השפעה:** ~200 בתים להקצאה לנצח

**עתיד:** גיזום אופציונלי של הקצאות מבוטלות לחלוטין ישנות יותר מ-N בלוקים

**הערה:** לא סביר שיידרש - אפילו מיליון הקצאות = 200 MB

## סטטוס בדיקות

### בדיקות מיושמות

✅ פרסור ואימות OP_RETURN
✅ אימות בעלות
✅ יצירת הקצאה ConnectBlock
✅ ביטול ConnectBlock
✅ טיפול reorg DisconnectBlock
✅ פעולות קריאה/כתיבה למסד נתונים
✅ מעברי מצב (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ פקודות RPC (get_assignment, create_assignment, revoke_assignment)
✅ יצירת עסקת ארנק

### אזורי כיסוי בדיקות

- בדיקות יחידה: `src/pocx/test/pocx_*_tests.cpp`
- בדיקות אינטגרציה: `test/pocx/functional/feature_pocx_*.py`

## כללי קונצנזוס

### כללי יצירת הקצאה

1. **בעלות:** עסקה חייבת להיות חתומה על ידי בעל plot (קלט P2WPKH מכתובת ה-plot, SIGHASH_ALL רגיל)
2. **מצב:** Plot חייב להיות במצב UNASSIGNED או REVOKED
3. **פורמט:** OP_RETURN תקף עם סמן POCX + 2x כתובות של 20 בתים
4. **ייחודיות:** הקצאה פעילה אחת ל-plot בכל זמן, ולכל היותר הקצאה אחת לכל plot בכל בלוק

### כללי ביטול

1. **בעלות:** עסקה חייבת להיות חתומה על ידי בעל plot (קלט P2WPKH מכתובת ה-plot, SIGHASH_ALL רגיל)
2. **מצב:** Plot חייב להיות במצב ASSIGNED (לא ASSIGNING, REVOKING או REVOKED)
3. **פורמט:** OP_RETURN תקף עם סמן XCOP + כתובת של 20 בתים
4. **ייחודיות:** לכל היותר ביטול אחד לכל plot בכל בלוק, וללא ביטול עבור plot שהוקצה באותו בלוק

### כללי הפעלה

- **הפעלת הקצאה:** `assignment_height + nForgingAssignmentDelay`
- **הפעלת ביטול:** `revocation_height + nForgingRevocationDelay`
- **עיכובים:** ניתנים להגדרה לכל רשת (mainnet/testnet: 30 בלוקים ≈ שעה להקצאות, 720 בלוקים ≈ יום לביטולים; regtest: 4 ו-8)

### אימות בלוק

- הקצאה/ביטול לא תקפים → בלוק נדחה (כשל קונצנזוס)
- פלטי OP_RETURN מוחרגים אוטומטית ממערך UTXO (התנהגות Bitcoin סטנדרטית)
- עיבוד הקצאות מתרחש לפני עדכוני UTXO ב-ConnectBlock

## סיכום

מערכת הקצאות הכרייה של PoCX כפי שיושמה מספקת:

✅ **פשטות:** עסקאות Bitcoin סטנדרטיות, ללא UTXOs מיוחדים
✅ **חסכון:** אין דרישת dust, רק עמלות עסקה
✅ **בטיחות Reorg:** נתוני undo מקיפים משחזרים מצב נכון
✅ **עדכונים אטומיים:** עקביות מסד נתונים דרך אצוות LevelDB
✅ **היסטוריה מלאה:** נתיב ביקורת שלם של כל ההקצאות לאורך זמן
✅ **ארכיטקטורה נקייה:** שינויי Bitcoin Core מינימליים, קוד PoCX מבודד
✅ **מוכן לייצור:** מיושם במלואו, נבדק, ופעיל

### איכות יישום

- **ארגון קוד:** מצוין - הפרדה ברורה בין Bitcoin Core ל-PoCX
- **טיפול בשגיאות:** אימות קונצנזוס מקיף
- **תיעוד:** הערות קוד ומבנה מתועדים היטב
- **בדיקות:** פונקציונליות ליבה נבדקה, אינטגרציה אומתה

### החלטות עיצוב מפתח שאומתו

1. ✅ גישת OP_RETURN בלבד (מול מבוסס UTXO)
2. ✅ אחסון מסד נתונים נפרד (מול extraData של Coin)
3. ✅ מעקב היסטוריה מלא (מול נוכחי בלבד)
4. ✅ בעלות על ידי חתימה (מול הוצאת UTXO)
5. ✅ עיכובי הפעלה (מונע התקפות reorg)

המערכת משיגה בהצלחה את כל יעדי הארכיטקטורה עם יישום נקי וניתן לתחזוקה.

---

[← הקודם: קונצנזוס וכרייה](3-consensus-and-mining.md) | [📘 תוכן העניינים](index.md) | [הבא: סנכרון זמן →](5-timing-security.md)
