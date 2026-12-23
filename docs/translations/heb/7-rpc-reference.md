[← הקודם: פרמטרי רשת](6-network-parameters.md) | [📘 תוכן העניינים](index.md) | [הבא: מדריך ארנק →](8-wallet-guide.md)

---

# פרק 7: עיון בממשק RPC

מדריך מלא לפקודות RPC של Bitcoin-PoCX, כולל קריאות RPC לכרייה, ניהול הקצאות, וקריאות RPC blockchain ששונו.

---

## תוכן העניינים

1. [תצורה](#תצורה)
2. [קריאות RPC כריית PoCX](#קריאות-rpc-כריית-pocx)
3. [קריאות RPC הקצאה](#קריאות-rpc-הקצאה)
4. [קריאות RPC Blockchain ששונו](#קריאות-rpc-blockchain-ששונו)
5. [קריאות RPC מושבתות ומוגבלות](#קריאות-rpc-מושבתות-ומוגבלות)
6. [דוגמאות אינטגרציה](#דוגמאות-אינטגרציה)
7. [טיפול בשגיאות](#טיפול-בשגיאות)

---

## תצורה

### קריאות RPC כרייה

`get_mining_info` זמין תמיד כאשר הקוד מקומפל עם `ENABLE_POCX=ON`; `submit_nonce` דורש בנוסף build עם תמיכת ארנק (`ENABLE_WALLET`). נדרש אימות RPC סטנדרטי. `submit_nonce` מוגבל רק על ידי תור ההגשות (1000 רשומות); כאשר התור מלא הקריאה נכשלת ועל הכורה לנסות שוב.

**יישום**: `src/pocx/rpc/mining.cpp`

---

## קריאות RPC כריית PoCX

### get_mining_info

**קטגוריה**: mining

**דורש ארנק**: לא

**מטרה**: מחזיר פרמטרי כרייה נוכחיים הנדרשים לכורים חיצוניים לסרוק קובצי plot ולחשב deadlines.

**פרמטרים**: אין

**ערכי החזרה**:
```jsonc
{
  "blocks": 12344,                           // מספרי, גובה בלוק נוכחי
  "currentblockweight": 4000,                // מספרי, אופציונלי (הבלוק האחרון שהורכב)
  "currentblocktx": 0,                       // מספרי, אופציונלי (הבלוק האחרון שהורכב)
  "pooledtx": 3,                             // מספרי, עסקאות mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // שם הרשת
  "signet_challenge": "5121...",             // hex, signet בלבד
  "generation_signature": "abc123...",       // hex, 64 תווים
  "base_target": 36650387592,                // מספרי
  "height": 12345,                           // מספרי, גובה בלוק הבא
  "block_hash": "def456...",                 // hex, קצה השרשרת הנוכחי
  "target_quality": 18446744073709551615,    // uint64_max (כל הפתרונות מתקבלים)
  "minimum_compression_level": 1,            // מספרי
  "target_compression_level": 2,             // מספרי
  "warnings": []                             // מערך מחרוזות (אזהרות רשת ו-blockchain)
}
```

**תיאורי שדות**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: שדות צומת כלליים, כמו ב-`getmininginfo` של Bitcoin Core
- `generation_signature`: אנטרופיית כרייה דטרמיניסטית לגובה בלוק זה
- `base_target`: קושי נוכחי (גבוה יותר = קל יותר)
- `height`: גובה בלוק שכורים צריכים למקד
- `block_hash`: ה-hash של קצה השרשרת הנוכחי (בלוק האב של הבלוק הנכרה). יש להחזיר אותו ללא שינוי ל-`submit_nonce`; אי-התאמה נדחית כמיושנת
- `target_quality`: סף איכות (כרגע uint64_max, ללא סינון)
- `minimum_compression_level`: רמת הסילום המינימלית המתקבלת
- `target_compression_level`: רמת הסילום המומלצת

**קודי שגיאה**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: הצומת מייבא בלוקים או מבצע reindex (לא נזרק במהלך סנכרון רשת רגיל)

**דוגמה**:
```bash
bitcoin-cli get_mining_info
```

**יישום**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**קטגוריה**: mining

**דורש ארנק**: כן (למפתחות פרטיים)

**מטרה**: הגש פתרון כריית PoCX. מאמת הוכחה, מכניס לתור לחישול עם עיקום זמן, ויוצר בלוק אוטומטית בזמן המתוזמן.

**פרמטרים**:
1. `block_hash` (מחרוזת hex, נדרש) - ה-hash של קצה השרשרת הנוכחי (`block_hash` מתוך `get_mining_info`)
2. `height` (מספרי, נדרש) - גובה הבלוק הנכרה (`height` מתוך `get_mining_info`)
3. `generation_signature` (מחרוזת hex, נדרש) - חתימת יצירה (64 תווים)
4. `base_target` (מספרי, נדרש) - base target לבלוק זה
5. `account_id` (מחרוזת hex, נדרש) - מזהה חשבון (בדיוק 40 תווי hex = 20 בתים; כתובת אינה מתקבלת)
6. `seed` (מחרוזת hex, נדרש) - seed של ה-plot (64 תווי hex = 32 בתים)
7. `nonce` (מספרי, נדרש) - nonce כרייה
8. `compression` (מספרי, נדרש) - רמת הסילום של ה-plot; חייבת להיות בטווח `minimum_compression_level`..`target_compression_level` מתוך `get_mining_info` (כרגע 1-2)
9. `raw_quality` (מספרי, נדרש) - האיכות שחישב הכורה (לידיעה בלבד; הצומת מחשב אותה מחדש)
10. `coinbase_outputs` (מערך, אופציונלי) - פיצול תשלומי בריכה `[{"address": "...", "amount_sat": n}, ...]`; היתרה (תגמול שלא הוקצה בתוספת כל העמלות) עוברת לחותם האפקטיבי. אם מושמט = פלט יחיד לחותם האפקטיבי

**ערכי החזרה** (הצלחה):
```jsonc
{
  "raw_quality": 120,       // איכות גולמית מאימות ההוכחה
  "poc_time": 45            // זמן חישול עם עיקום זמן בשניות
}
```

אין שדה `accepted`. בדחייה ה-RPC **אינו** מחזיר אובייקט JSON — הוא זורק `JSONRPCError` (ראה קודי שגיאה למטה).

**שלבי אימות**:
1. **אימות פורמט** (fail-fast):
   - מזהה חשבון: בדיוק 40 תווי hex
   - Seed: בדיוק 64 תווי hex
2. **אימות הקשר**:
   - hash הבלוק חייב להתאים לקצה השרשרת הנוכחי
   - גובה חייב להתאים לקצה השרשרת הנוכחי + 1
   - חתימת יצירה חייבת להתאים לנוכחית
   - Base target חייב להתאים לנוכחי
3. **אימות ארנק**:
   - קבע חותם אפקטיבי (בדוק הקצאות פעילות)
   - אמת שלארנק יש מפתח פרטי לחותם אפקטיבי
4. **אימות הוכחה** (יקר):
   - אמת הוכחת PoCX עם גבולות דחיסה
   - חשב איכות גולמית
5. **הגשה למתזמן**:
   - הכנס nonce לתור לחישול עם עיקום זמן
   - בלוק ייווצר אוטומטית ב-forge_time

**קודי שגיאה** (נזרקים כ-`JSONRPCError`):
- `RPC_INVALID_PARAMETER`: פורמט לא תקף (account_id, seed), חוסר התאמה בגובה (`"Invalid height: expected X, got Y"`), רמת סילום מחוץ ל-[מינימום, יעד], או רשומת `coinbase_outputs` פגומה
- `RPC_VERIFY_REJECTED`: חוסר התאמה ב-hash הבלוק, חוסר התאמה בחתימת יצירה, חוסר התאמה ב-base target, או אימות הוכחה נכשל
- `RPC_INVALID_ADDRESS_OR_KEY`: אין מפתח פרטי לחותם אפקטיבי, או כתובת לא תקפה ב-`coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` מחוץ לטווח ב-`coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: הארנק המחזיק את מפתח החותם האפקטיבי נעול (פתח עם `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: תור הגשה מלא
- `RPC_INTERNAL_ERROR`: נכשלה אתחול מתזמן PoCX

**קודי שגיאת אימות הוכחה** (`error_code` בהודעה `PoCX validation failed: ...` של שגיאת `RPC_VERIFY_REJECTED`; `-2`, `-107` ו-`-108` מופיעים רק באימות בלוקים, לעולם לא מ-`submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**דוגמה**:
```bash
bitcoin-cli submit_nonce \
  "blockhash..." \
  12345 \
  "gensig..." \
  18325193796 \
  "1234567890abcdef1234567890abcdef12345678" \
  "seed..." \
  999888777 \
  1 \
  123456789
```

**הערות**:
- הגשה היא אסינכרונית - RPC חוזר מיד, הבלוק מחושל מאוחר יותר
- עיקום זמן מעכב פתרונות טובים כדי לאפשר סריקת plots ברחבי הרשת
- מערכת הקצאות: אם plot מוקצה, הארנק חייב להחזיק את מפתח כתובת החישול
- גבולות דחיסה מותאמים דינמית על בסיס גובה בלוק

**יישום**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## קריאות RPC הקצאה

### get_assignment

**קטגוריה**: mining

**דורש ארנק**: לא

**מטרה**: שאילתת סטטוס הקצאת חישול לכתובת plot. קריאה בלבד, אין צורך בארנק.

**פרמטרים**:
1. `plot_address` (מחרוזת, נדרש) - כתובת plot (פורמט bech32 P2WPKH)
2. `height` (מספרי, אופציונלי) - גובה בלוק לשאילתה (ברירת מחדל: קצה השרשרת הנוכחי)

**ערכי החזרה** (ללא הקצאה):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**ערכי החזרה** (הקצאה פעילה):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": false
}
```

**ערכי החזרה** (בתהליך ביטול):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "REVOKING",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": true,
  "revocation_txid": "def456...",
  "revocation_height": 12300,
  "revocation_effective_height": 13020
}
```

**ערכי החזרה** (פעולה ממתינה ב-mempool, מתווסף לכל אחד מהנ"ל):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": "",
  "pending": {
    "type": "assignment",
    "txid": "abc123...",
    "forging_address": "pocx1qforger..."
  }
}
```

`pending` מופיע רק כאשר לא ניתן `height` וה-mempool מחזיק הקצאה או ביטול לא מאושרים עבור ה-plot. `type` הוא `"assignment"` או `"revocation"`; `forging_address` קיים רק עבור הקצאה. כל שאר השדות נשארים התצוגה המאושרת.

**מצבי הקצאה**:
- `UNASSIGNED`: אין הקצאה קיימת
- `ASSIGNING`: עסקת הקצאה אושרה, עיכוב הפעלה בתהליך
- `ASSIGNED`: הקצאה פעילה, זכויות החישול הואצלו
- `REVOKING`: עסקת ביטול אושרה, עדיין פעיל עד שעיכוב מסתיים
- `REVOKED`: ביטול הושלם, זכויות החישול חזרו לבעל plot

**קודי שגיאה**:
- `RPC_INVALID_ADDRESS_OR_KEY`: כתובת לא תקפה או לא P2WPKH (bech32)

**דוגמה**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**יישום**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**קטגוריה**: wallet

**דורש ארנק**: כן (חייב להיות טעון ופתוח)

**מטרה**: יצירת עסקת הקצאת חישול להאצלת זכויות חישול לכתובת אחרת (למשל, בריכת כרייה).

**פרמטרים**:
1. `plot_address` (מחרוזת, נדרש) - כתובת בעל plot (חייב להחזיק מפתח פרטי, P2WPKH bech32)
2. `forging_address` (מחרוזת, נדרש) - כתובת להקצאת זכויות החישול אליה (P2WPKH bech32)
3. `fee_rate` (מספרי, אופציונלי) - קצב עמלה ב-BTCX/kvB (ברירת מחדל: `0` ← אומדן עמלת המינימום הסטנדרטית של הארנק; ברירת המחדל של 10× minRelayFee חלה רק על דיאלוג Qt GUI, לא על RPC זה)

**ערכי החזרה**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**דרישות**:
- ארנק טעון ופתוח
- מפתח פרטי ל-plot_address בארנק
- שתי הכתובות חייבות להיות P2WPKH (פורמט bech32: pocx1q... mainnet, tpocx1q... testnet)
- לכתובת plot חייבים להיות UTXOs מאושרים (מוכיח בעלות)
- ה-plot חייב להיות במצב UNASSIGNED או REVOKED (plot במצב ASSIGNING, ASSIGNED או REVOKING נדחה; יש לבטל תחילה ולהמתין לעיכוב הביטול)

**מבנה עסקה**:
- קלט: UTXO מכתובת plot (מוכיח בעלות)
- פלט: סקריפט OP_RETURN (46 בתים) = אופקוד `OP_RETURN` + 1 בית אורך push + מטען נתונים של 44 בתים (סמן `POCX` 4 + plot_address 20 + forging_address 20)
- פלט: עודף חוזר לארנק

**הפעלה**:
- הקצאה הופכת ל-ASSIGNING באישור
- הופכת ל-ASSIGNED לאחר `nForgingAssignmentDelay` בלוקים
- עיכוב מונע הקצאה מחדש מהירה במהלך פיצולי שרשרת

**קודי שגיאה**:
- `RPC_WALLET_NOT_FOUND`: אין ארנק זמין
- `RPC_WALLET_UNLOCK_NEEDED`: ארנק מוצפן ונעול
- `RPC_WALLET_ERROR`: יצירת עסקה נכשלה (כתובת שאינה P2WPKH, אין coins בכתובת plot, יתרה לא מספיקה, אומדן עמלה, חתימה)
- `RPC_TRANSACTION_REJECTED`: ה-mempool המקומי דחה את העסקה (למשל `plot-not-available-for-assignment`, `assignment-conflict`); הארנק נוטש אותה, כך שה-coin של ה-plot ניתן שוב להוצאה

עם `-walletbroadcast=0` העסקה רק נרשמת בארנק, אינה מוגשת, ולא מתבצעת בדיקת mempool.

**דוגמה**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**יישום**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**קטגוריה**: wallet

**דורש ארנק**: כן (חייב להיות טעון ופתוח)

**מטרה**: ביטול הקצאת חישול קיימת, החזרת זכויות החישול לבעל plot.

**פרמטרים**:
1. `plot_address` (מחרוזת, נדרש) - כתובת plot (חייב להחזיק מפתח פרטי, P2WPKH bech32)
2. `fee_rate` (מספרי, אופציונלי) - קצב עמלה ב-BTCX/kvB (ברירת מחדל: `0` ← אומדן עמלת המינימום הסטנדרטית של הארנק; ברירת המחדל של 10× minRelayFee חלה רק על דיאלוג Qt GUI, לא על RPC זה)

**ערכי החזרה**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**דרישות**:
- ארנק טעון ופתוח
- מפתח פרטי ל-plot_address בארנק
- כתובת plot חייבת להיות P2WPKH (פורמט bech32)
- לכתובת plot חייבים להיות UTXOs מאושרים

**מבנה עסקה**:
- קלט: UTXO מכתובת plot (מוכיח בעלות)
- פלט: סקריפט OP_RETURN (26 בתים) = אופקוד `OP_RETURN` + 1 בית אורך push + מטען נתונים של 24 בתים (סמן `XCOP` 4 + plot_address 20)
- פלט: עודף חוזר לארנק

**אפקט**:
- מצב עובר ל-REVOKING ברגע שהביטול מאושר (עד אז `get_assignment` מדווח עליו כ-`pending`)
- כתובת החישול יכולה עדיין לחשל במהלך תקופת העיכוב
- הופך ל-REVOKED לאחר `nForgingRevocationDelay` בלוקים
- בעל plot יכול לחשל לאחר שהביטול נכנס לתוקף
- יכול ליצור הקצאה חדשה לאחר השלמת ביטול

**קודי שגיאה**:
- `RPC_WALLET_NOT_FOUND`: אין ארנק זמין
- `RPC_WALLET_UNLOCK_NEEDED`: ארנק מוצפן ונעול
- `RPC_WALLET_ERROR`: יצירת עסקה נכשלה (כתובת שאינה P2WPKH, אין coins בכתובת plot, יתרה לא מספיקה, אומדן עמלה, חתימה)
- `RPC_TRANSACTION_REJECTED`: ה-mempool המקומי דחה את העסקה (למשל `cannot-revoke-inactive`, `revocation-conflict`); הארנק נוטש אותה, כך שה-coin של ה-plot ניתן שוב להוצאה

עם `-walletbroadcast=0` העסקה רק נרשמת בארנק, אינה מוגשת, ולא מתבצעת בדיקת mempool.

**דוגמה**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**הערות**:
- ניתן לבטל רק plot במצב ASSIGNED; בכל מצב אחר הקריאה נכשלת עם `RPC_TRANSACTION_REJECTED` והעסקה ננטשת
- לא ניתן לבטל ביטול לאחר הגשה

**יישום**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## קריאות RPC Blockchain ששונו

### getdifficulty

**שינויי PoCX**:
- **חישוב**: `reference_base_target / current_base_target`
- **הפניה**: קיבולת רשת 1 TiB (base_target = 36650387592)
- **פרשנות**: קיבולת אחסון רשת משוערת ב-TiB
  - דוגמה: `1.0` = ~1 TiB
  - דוגמה: `1024.0` = ~1 PiB
- **הבדל מ-PoW**: מייצג קיבולת, לא כוח hash

**דוגמה**:
```bash
bitcoin-cli getdifficulty
# מחזיר: 2048.5 (רשת ~2 PiB)
```

**יישום**: `src/rpc/blockchain.cpp`

---

### getblockheader

**שדות PoCX שנוספו**:
- `time_since_last_block` (מספרי) - שניות מאז בלוק קודם (נוסף לצד mediantime)
- `poc_time` (מספרי) - זמן חישול עם עיקום זמן בשניות
- `base_target` (מספרי) - base target קושי PoCX
- `generation_signature` (מחרוזת hex) - חתימת יצירה
- `pocx_proof` (אובייקט):
  - `account_id` (מחרוזת) - חשבון ה-plot ככתובת bech32
  - `seed` (מחרוזת hex) - seed של plot (32 בתים)
  - `nonce` (מספרי) - nonce כרייה
  - `compression` (מספרי) - רמת סילום שנעשה בה שימוש
  - `quality` (מספרי) - ערך איכות מוצהר
- `pubkey` (מחרוזת hex) - מפתח ציבורי של חותם בלוק (33 בתים)
- `signer_address` (מחרוזת, אופציונלי) - כתובת חותם בלוק (קיים רק אם ה-pubkey תקף)
- `signature` (מחרוזת hex) - חתימת בלוק (65 בתים)

**שדות PoCX שהוסרו**:
- `nonce`, `bits`, `target` - הוסרו (ספציפיים ל-PoW; `mediantime` נשמר)

**דוגמה**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**יישום**: `src/rpc/blockchain.cpp`

---

### getblock

**שינויי PoCX**: זהים ל-getblockheader, בתוספת נתוני עסקה מלאים

**דוגמה**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose עם פרטי tx
```

**יישום**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**שדות PoCX שנוספו**:
- `base_target` (מספרי) - base target נוכחי
- `generation_signature` (מחרוזת hex) - חתימת יצירה נוכחית

**שדות PoCX ששונו**:
- `difficulty` - משתמש בחישוב PoCX (מבוסס קיבולת)

**שדות PoCX שהוסרו**:
- `bits`, `target` - הוסרו (ספציפיים ל-PoW; `mediantime` נשמר)

**דוגמה**:
```bash
bitcoin-cli getblockchaininfo
```

**יישום**: `src/rpc/blockchain.cpp`

---

### getchainstates

**שדות PoCX שנוספו** (לכל chainstate):
- `base_target` (מספרי) - base target קושי PoCX
- `generation_signature` (מחרוזת hex) - חתימת יצירה של PoCX

**שדות PoCX שהוסרו**:
- `bits`, `target` - הוסרו (ספציפיים ל-PoW)

**יישום**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**שדות PoCX שנוספו**:
- `pocx_type` (מחרוזת, אופציונלי) - `assignment` או `revocation` אם העסקה נושאת סמן OP_RETURN של PoCX; אחרת השדה חסר

**יישום**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**שדות PoCX שנוספו**:
- `generation_signature` (מחרוזת hex) - לכריית בריכה
- `base_target` (מספרי) - לכריית בריכה

**שדות PoCX שהוסרו**:
- `target` - הוסר (הוחלף ב-`base_target`)
- `noncerange` - הוסר (ספציפי ל-PoW)
- `bits` - הוסר (ספציפי ל-PoW)

**הערות**:
- עדיין כולל נתוני עסקה מלאים לבניית בלוק
- משמש שרתי בריכה לכרייה מתואמת

**דוגמה**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**יישום**: `src/rpc/mining.cpp`

---

### submitblock

**שינויי PoCX**:
- אם הבלוק המוגש אינו נושא חתימה, הצומת חותם עליו במקום באמצעות מפתח הארנק של החותם האפקטיבי (הארנק המחזיק במפתח זה חייב להיות טעון ופתוח)
- בלוק שכבר חתום מעובד כמות שהוא
- `RPC_INVALID_ADDRESS_OR_KEY` נזרק אם לא ניתן לחתום על הבלוק

**יישום**: `src/rpc/mining.cpp`

---

## קריאות RPC מושבתות ומוגבלות

קריאות ה-RPC הבאות, הספציפיות ל-PoW, מושבתות או מוגבלות במצב PoCX:

### getnetworkhashps
- **סיבה**: קצב hash לא רלוונטי ל-Proof of Capacity
- **חלופה**: השתמש ב-`getdifficulty` לאומדן קיבולת רשת

### getmininginfo
- **סיבה**: מחזיר מידע ספציפי ל-PoW
- **חלופה**: השתמש ב-`get_mining_info` (ספציפי ל-PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **סטטוס**: זמינות כפקודות מוסתרות (`generatetoaddress`, `generatetodescriptor`, `generateblock` פועלות ב-regtest לצורכי בדיקה; `generate` היא stub שתמיד מחזירה `RPC_METHOD_NOT_FOUND`, כמו ב-Bitcoin Core)
- **הערה**: ב-regtest פקודות אלה מחשלות בלוקים עם הוכחה סינתטית דטרמיניסטית החתומה על ידי חשבון ה-regtest המובנה; אין מעורבות של קובצי plot או של ארנק. כאשר מוגדר mocktime (`-mocktime` / `setmocktime`) השעון מקודם לזמן החישול; אחרת הקריאה נכשלת עם "block not yet forgeable" עד שה-deadline חלף. ראו [Rebuilding Regtest](../../rebuilding-regtest.md)
- **ייצור**: השתמש ב-plotter חיצוני + כורה + `submit_nonce`

**יישום**: `src/rpc/mining.cpp`

---

## דוגמאות אינטגרציה

### אינטגרציית כורה חיצוני

**לולאת כרייה בסיסית**:
```python
import requests
import time

RPC_URL = "http://user:pass@localhost:8332"

def rpc_call(method, params=[]):
    payload = {
        "jsonrpc": "2.0",
        "id": "miner",
        "method": method,
        "params": params
    }
    response = requests.post(RPC_URL, json=payload).json()
    if response.get("error"):
        raise RuntimeError(f"{response['error']['code']}: {response['error']['message']}")
    return response["result"]

# לולאת כרייה
while True:
    # 1. קבל פרמטרי כרייה
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. סרוק קובצי plot (יישום חיצוני)
    best_nonce = scan_plots(gen_sig, height)

    # 3. הגש את הפתרון הטוב ביותר (rpc_call זורק RuntimeError בדחייה)
    try:
        result = rpc_call("submit_nonce", [
            info["block_hash"],
            height,
            gen_sig,
            base_target,
            best_nonce["account_id"],
            best_nonce["seed"],
            best_nonce["nonce"],
            best_nonce["compression"],
            best_nonce["raw_quality"]
        ])
        print(f"Solution accepted! Quality: {result['raw_quality']}, "
              f"Forge time: {result['poc_time']}s")
    except RuntimeError as e:
        print(f"Rejected: {e}")

    # 4. המתן לבלוק הבא
    time.sleep(10)  # מרווח תשאול
```

---

### דפוס אינטגרציית בריכה

**זרימת עבודת שרת בריכה**:
1. כורים יוצרים הקצאות חישול לכתובת הבריכה
2. הבריכה מפעילה ארנק עם מפתחות כתובת החישול
3. הבריכה קוראת ל-`get_mining_info` ומפיצה לכורים
4. כורים מגישים פתרונות דרך הבריכה (לא ישירות לשרשרת)
5. הבריכה מאמתת וקוראת ל-`submit_nonce` עם מפתחות הבריכה
6. הבריכה מפיצה תגמולים לפי מדיניות בריכה

**ניהול הקצאות**:
```bash
# כורה יוצר הקצאה (מארנק הכורה)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# המתן להפעלה (30 בלוקים mainnet)

# בריכה בודקת סטטוס הקצאה
bitcoin-cli get_assignment "pocx1qminer_plot..."

# הבריכה יכולה כעת להגיש nonces עבור plot זה
# (ארנק בריכה חייב להחזיק מפתח פרטי של pocx1qpool...)
```

---

### שאילתות סייר בלוקים

**שאילתת נתוני בלוק PoCX**:
```bash
# קבל בלוק אחרון
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# קבל פרטי בלוק עם הוכחת PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# חלץ שדות ספציפיים ל-PoCX
echo $BLOCK | jq '{
  height: .height,
  time_since_last: .time_since_last_block,
  poc_time: .poc_time,
  base_target: .base_target,
  generation_signature: .generation_signature,
  pocx_proof: .pocx_proof,
  signer_address: .signer_address,
  plot_address: .pocx_proof.account_id
}'
```

**זיהוי עסקאות הקצאה**:
```bash
# סרוק עסקה ל-OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# בדוק סמן הקצאה (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## טיפול בשגיאות

### דפוסי שגיאה נפוצים

**חוסר התאמה בגובה** (נזרק `RPC_INVALID_PARAMETER`, קוד -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**פתרון**: אחזר מחדש מידע כרייה, השרשרת התקדמה

**חוסר התאמה בחתימת יצירה** (נזרק `RPC_VERIFY_REJECTED`, קוד -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**פתרון**: אחזר מחדש מידע כרייה, בלוק חדש הגיע

**אין מפתח פרטי**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**פתרון**: ייבא מפתח לכתובת ה-plot או לכתובת החישול

**הפעלת הקצאה ממתינה**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**פתרון**: המתן לסיום עיכוב הפעלה

---

## הפניות לקוד

- **קריאות RPC כרייה**: `src/pocx/rpc/mining.cpp`
- **קריאות RPC הקצאה**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **קריאות RPC Blockchain**: `src/rpc/blockchain.cpp`
- **אימות הוכחה**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **מצב הקצאה**: `src/pocx/assignments/assignment_state.cpp`
- **יצירת עסקה**: `src/pocx/assignments/transactions.cpp`

---

## הפניות צולבות

פרקים קשורים:
- [פרק 3: קונצנזוס וכרייה](3-consensus-and-mining.md) - פרטי תהליך כרייה
- [פרק 4: הקצאות חישול](4-forging-assignments.md) - ארכיטקטורת מערכת הקצאות
- [פרק 6: פרמטרי רשת](6-network-parameters.md) - ערכי עיכוב הקצאה
- [פרק 8: מדריך ארנק](8-wallet-guide.md) - ממשק גרפי לניהול הקצאות

---

[← הקודם: פרמטרי רשת](6-network-parameters.md) | [📘 תוכן העניינים](index.md) | [הבא: מדריך ארנק →](8-wallet-guide.md)
