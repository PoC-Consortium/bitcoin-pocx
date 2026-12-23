[← הקודם: עיון ב-RPC](7-rpc-reference.md) | [📘 תוכן העניינים](index.md)

---

# פרק 8: מדריך ארנק וממשק גרפי

מדריך מלא לארנק Qt של Bitcoin-PoCX וניהול הקצאות חישול.

---

## תוכן העניינים

1. [סקירה](#סקירה)
2. [יחידות מטבע](#יחידות-מטבע)
3. [דיאלוג הקצאות חישול](#דיאלוג-הקצאות-חישול)
4. [היסטוריית עסקאות](#היסטוריית-עסקאות)
5. [דרישות כתובות](#דרישות-כתובות)
6. [אינטגרציית כרייה](#אינטגרציית-כרייה)
7. [פתרון בעיות](#פתרון-בעיות)
8. [שיטות עבודה מומלצות לאבטחה](#שיטות-עבודה-מומלצות-לאבטחה)

---

## סקירה

### תכונות ארנק Bitcoin-PoCX

ארנק Qt של Bitcoin-PoCX (`bitcoin-qt`) מספק:
- פונקציונליות ארנק Bitcoin Core סטנדרטית (שליחה, קבלה, ניהול עסקאות)
- **מנהל הקצאות חישול**: ממשק גרפי ליצירה/ביטול הקצאות plot
- **תכונות כרייה**: קריאות RPC לכרייה והקצאות חישול זמינות תמיד כאשר הקוד מקומפל עם `ENABLE_POCX=ON`
- **היסטוריית עסקאות**: תצוגת עסקאות הקצאה וביטול

### הפעלת הארנק

**צומת בלבד** (ללא כרייה):
```bash
./build/bin/bitcoin-qt
```

**עם RPC** (לכורים חיצוניים):
```bash
./build/bin/bitcoin-qt -server
```

**חלופת שורת פקודה**:
```bash
./build/bin/bitcoind
```

### דרישות כרייה

**לפעולות כרייה**:
- ארנק עם כתובות P2WPKH ומפתחות פרטיים
- Plotter חיצוני (`pocx_plotter`) לייצור plot
- Miner חיצוני (`pocx_miner`) לכרייה

**לכריית בריכה**:
- יצירת הקצאת חישול לכתובת בריכה
- אין צורך בארנק במכונת הכרייה; הצומת של הבריכה מחזיק את מפתח החישול בארנק שלו

---

## יחידות מטבע

### תצוגת יחידות

Bitcoin-PoCX משתמש ביחידת מטבע **BTCX** (לא BTC):

| יחידה | סטושים | 1 BTCX מוצג כ- |
|------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**הגדרות ממשק**: Settings → Options… → Display → Unit to show amounts in (ב-macOS: Preferences)

---

## דיאלוג הקצאות חישול

### גישה לדיאלוג

- **לשונית בסרגל הכלים**: "Forging Assignment" בסרגל הכלים הראשי (נראה כאשר הקוד מקומפל עם `ENABLE_POCX=ON`). יש לטעון ארנק תחילה: בהפעלה הראשונה לחץ "Create a new wallet", ולאחר מכן צור כתובת plot תחת Receive עם סוג הכתובת "Bech32 (SegWit)".
- **גודל חלון**: 600×450 פיקסלים

### מצבי דיאלוג

#### מצב 1: יצירת הקצאה

**מטרה**: האצלת זכויות חישול לבריכה או כתובת אחרת תוך שמירה על בעלות plot.

**מקרי שימוש**:
- כריית בריכה (הקצאה לכתובת בריכה)
- אחסון קר (מפתח כרייה נפרד מבעלות plot)
- תשתית משותפת (האצלה לארנק חם)

**דרישות**:
- כתובת plot (P2WPKH bech32, חייב להחזיק מפתח פרטי)
- כתובת חישול (P2WPKH bech32, שונה מכתובת plot)
- ארנק פתוח (אם מוצפן). הדיאלוג אינו מבקש את הסיסמה: יש לפתוח תחילה ב-Window → Console באמצעות `walletpassphrase "your_passphrase" 300`
- לכתובת plot יש UTXOs מאושרים

**שלבים**:
1. בחר מצב "Create Assignment" (יצירת הקצאה)
2. בחר כתובת plot מהתפריט הנפתח או הזן ידנית
3. הזן כתובת חישול (בריכה או נציג)
4. לחץ "Send Assignment" (שליחת הקצאה; הכפתור נקרא "Send Transaction" עד שנבחר מצב; מופעל כאשר הקלטים תקפים)
5. עסקה משודרת מיד
6. הקצאה פעילה לאחר `nForgingAssignmentDelay` בלוקים:
   - Mainnet/Testnet: 30 בלוקים (~שעה)
   - Regtest: 4 בלוקים (~8 דקות במרווח של 120 שניות)

**עמלת עסקה**: קבועה על 10× `minRelayFee` ב-GUI; קריאות ה-RPC `create_assignment` / `revoke_assignment` מקבלות `fee_rate` אופציונלי

**מבנה עסקה**:
- קלט: UTXO מכתובת plot (מוכיח בעלות)
- פלט OP_RETURN (סקריפט 46 בתים, מטען נתונים 44 בתים): סמן `POCX` + plot_address + forging_address
- פלט עודף: חוזר לארנק

#### מצב 2: ביטול הקצאה

**מטרה**: ביטול הקצאת חישול והחזרת זכויות לבעל plot.

**דרישות**:
- כתובת plot (חייב להחזיק מפתח פרטי)
- ה-plot במצב ASSIGNED (לא ניתן לבטל plot במצב ASSIGNING עד שההקצאה מופעלת; אחרת: "Cannot revoke assignment: plot is in ... state")
- ארנק פתוח (אם מוצפן); פתח כמתואר במצב 1
- לכתובת plot יש UTXOs מאושרים

**שלבים**:
1. בחר מצב "Revoke Assignment" (ביטול הקצאה)
2. בחר כתובת plot
3. לחץ "Send Revocation" (שליחת ביטול)
4. עסקה משודרת מיד
5. ביטול אפקטיבי לאחר `nForgingRevocationDelay` בלוקים:
   - Mainnet/Testnet: 720 בלוקים (~24 שעות)
   - Regtest: 8 בלוקים (~16 דקות במרווח של 120 שניות)

**אפקט**:
- כתובת החישול יכולה עדיין לחשל במהלך תקופת העיכוב
- בעל plot מחזיר זכויות לאחר השלמת ביטול
- ניתן ליצור הקצאה חדשה לאחר מכן

**מבנה עסקה**:
- קלט: UTXO מכתובת plot (מוכיח בעלות)
- פלט OP_RETURN (סקריפט 26 בתים, מטען נתונים 24 בתים): סמן `XCOP` + plot_address
- פלט עודף: חוזר לארנק

#### מצב 3: בדיקת סטטוס הקצאה

**מטרה**: שאילתת מצב הקצאה נוכחי לכל כתובת plot.

**דרישות**: ארנק טעון (קריאה בלבד, אין צורך במפתחות פרטיים או בביטול נעילה). ללא ארנק השתמש ב-`bitcoin-cli get_assignment`.

**שלבים**:
1. בחר מצב "Check Assignment Status" (בדיקת סטטוס הקצאה)
2. הזן כתובת plot
3. לחץ "Check Status" (בדיקת סטטוס)
4. תיבת סטטוס מציגה מצב נוכחי עם פרטים

**מחווני מצב** (מקודדי צבע):

**אפור - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**כתום - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**ירוק - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**אדום-כתום - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**אדום - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## היסטוריית עסקאות

### תצוגת עסקת הקצאה

- **סוג**: "Assignment" (הקצאה)
- **אייקון**: אייקון כרייה (זהה לבלוקים שנכרו)
- **עמודת כתובת**: כתובת plot (כתובת שזכויות החישול שלה מוקצות)
- **עמודת סכום**: עמלת עסקה (שלילי, עסקה יוצאת)
- **עמודת סטטוס**: מספר אישורים (0-6+)

**פרטים** (כאשר לוחצים):
- מזהה עסקה
- כתובת plot של ההקצאה
- כתובת חישול של ההקצאה (מפורסת מ-OP_RETURN)
- גובה הפעלת ההקצאה ("Pending confirmation" עד לאישור)
- עמלת עסקה
- חותמת זמן

### תצוגת עסקת ביטול

- **סוג**: "Revocation" (ביטול)
- **אייקון**: אייקון כרייה
- **עמודת כתובת**: כתובת plot
- **עמודת סכום**: עמלת עסקה (שלילי)
- **עמודת סטטוס**: מספר אישורים

**פרטים** (כאשר לוחצים):
- מזהה עסקה
- כתובת plot של הביטול
- גובה ביטול אפקטיבי
- עמלת עסקה
- חותמת זמן

### סינון עסקאות

**מסננים זמינים**:
- "All" (ברירת מחדל, כולל הקצאות/ביטולים)
- טווח תאריכים
- סכום מינימלי
- חיפוש לפי כתובת
- חיפוש לפי מזהה עסקה
- חיפוש לפי תווית (אם כתובת מתויגת)

**הערה**: עסקאות הקצאה/ביטול מופיעות כרגע תחת מסנן "All". מסנן סוג ייעודי טרם יושם.

### מיון עסקאות

**סדר מיון** (לפי מפתח המיון של הממשק):
- נשלח (SendToAddress, SendToOther)
- התקבל (RecvWithAddress, RecvFromOther)
- הקצאה (PoCXAssignment)
- ביטול (PoCXRevocation)
- אחר / נוצר

---

## דרישות כתובות

### P2WPKH (SegWit v0) בלבד

**פעולות חישול דורשות**:
- כתובות מקודדות Bech32 (מתחילות ב-"pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- פורמט P2WPKH (Pay-to-Witness-Public-Key-Hash)
- hash מפתח של 20 בתים

**לא נתמך**:
- P2PKH (legacy, מתחיל ב-"b" ב-mainnet)
- P2SH (wrapped SegWit, מתחיל ב-"d" ב-mainnet)
- P2TR (Taproot, מתחיל ב-"pocx1p")

**רציונל**: חתימות בלוק PoCX דורשות פורמט witness v0 ספציפי לאימות הוכחה.

### סינון תפריט כתובות

**תפריט כתובת Plot**:
- מאוכלס אוטומטית עם כתובות קבלה של הארנק
- מסנן כתובות שאינן P2WPKH
- מציג פורמט: "Label (address)" (תווית ואחריה הכתובת בסוגריים) אם מתויג, אחרת רק כתובת
- פריט ראשון: "-- Enter custom address --" להזנה ידנית

**הזנה ידנית**:
- מאמת פורמט כאשר מוזן
- חייב להיות bech32 P2WPKH תקף
- כפתור מושבת אם פורמט לא תקף

### הודעות שגיאת אימות

**שגיאות דיאלוג**:
- "Plot address must be segwit v0 (bech32)"
- כתובת חישול לא תקפה משביתה בשקט את כפתור Send
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (הארנק נעול; קריאות ה-RPC מדווחות במקום זאת "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## אינטגרציית כרייה

### דרישות הגדרה

**תצורת צומת**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**דרישות ארנק**:
- כתובות P2WPKH לבעלות plot
- המפתח הפרטי של כתובת ה-plot (או של כתובת החישול כל עוד הקצאה פעילה)
- UTXOs מאושרים ליצירת עסקאות

**כלים חיצוניים**:
- `pocx_plotter`: ייצור קובצי plot
- `pocx_miner`: סריקת plots והגשת nonces

### זרימת עבודה

#### כרייה עצמאית

1. **ייצור קובצי Plot**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. האפשרות `-x <scaling_level>` קובעת את רמת הסילום של ה-plot (ברירת מחדל: 1).

2. **הפעל צומת** עם RPC מופעל:
   ```bash
   bitcoin-qt -server
   ```

3. **הגדר Miner** ב-`miner_config.yaml`:
   - תחת `chains:` הגדר את נקודת הקצה של ה-RPC של הצומת (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), אימות cookie (`rpc_auth` עם `type: cookie` ו-`cookie_path` המצביע על קובץ ה-`.cookie` בספריית הנתונים של הצומת) ו-`submission_mode: wallet`
   - רשום את ספריות קובצי ה-plot תחת `plot_dirs:`

4. **התחל כרייה**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **ניטור**:
   - Miner קורא ל-`get_mining_info` כל בלוק
   - סורק plots ל-deadline הטוב ביותר
   - קורא ל-`submit_nonce` כאשר נמצא פתרון
   - צומת מאמת ומחשל בלוק אוטומטית

#### כריית בריכה

1. **ייצור קובצי Plot** (זהה לכרייה עצמאית)

2. **יצירת הקצאת חישול**:
   - פתח דיאלוג הקצאות חישול
   - בחר כתובת plot
   - הזן את כתובת החישול של הבריכה
   - לחץ "Send Assignment"
   - המתן לעיכוב הפעלה (30 בלוקים mainnet/testnet)

3. **הגדר Miner**:
   - הפנה לנקודת קצה **בריכה** (לא צומת מקומי)
   - הבריכה מטפלת ב-`submit_nonce` לשרשרת

4. **פעולת בריכה**:
   - ארנק בריכה מחזיק מפתחות פרטיים של כתובת חישול
   - בריכה מאמתת הגשות מכורים
   - בריכה קוראת ל-`submit_nonce` ל-blockchain
   - בריכה מפיצה תגמולים לפי מדיניות בריכה

### תגמולי Coinbase

**ללא הקצאה**:
- Coinbase משלם ישירות לכתובת בעל plot
- בדוק יתרה בכתובת plot

**עם הקצאה**:
- Coinbase משלם לכתובת חישול
- בריכה מקבלת תגמולים
- כורה מקבל חלק מהבריכה

זוהי ברירת המחדל של הצומת. בריכה יכולה לשלם למשתתפים ישירות באמצעות הפרמטר `coinbase_outputs` של `submit_nonce`, ויעד ה-coinbase אינו נאכף בקונצנזוס.

**לוח תגמולים**:
- ראשוני: 10 BTCX לבלוק
- חצייה: כל 1050000 בלוקים (~4 שנים)
- לוח: 10 → 5 → 2.5 → 1.25 → ...

---

## פתרון בעיות

### בעיות נפוצות

#### "Cannot create transactions with watch-only wallet"

- **סיבה**: הארנק הטעון נוצר כשהמפתחות הפרטיים מושבתים
- **פתרון**: פתח או צור ארנק שבו מפתחות פרטיים מופעלים (File → Create Wallet…, השאר את "Disable Private Keys" לא מסומן), ייבא לשם את מפתח ה-plot באמצעות ה-RPC `importdescriptors` (למשל descriptor מסוג `wpkh(<WIF>)`), ובחר בארנק זה

#### "Cannot create assignment: plot is in ... state"

- **סיבה**: ה-plot אינו במצב UNASSIGNED או REVOKED
- **פתרון**:

1. בטל הקצאה קיימת
2. המתן לעיכוב ביטול (720 בלוקים mainnet/testnet, 8 בלוקים regtest)
3. צור הקצאה חדשה

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **סיבה**: כתובת אינה P2WPKH bech32
- **פתרון**:
  - השתמש בכתובות המתחילות ב-"pocx1q" (mainnet) או "tpocx1q" (testnet)
  - צור כתובת חדשה אם נדרש: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **סיבה**: עומס mempool רשת או עמלה נמוכה מדי לשידור
- **פתרון**:
  - השתמש ב-RPC `create_assignment` / `revoke_assignment` עם `fee_rate` גבוה יותר (העמלה בדיאלוג קבועה)
  - המתן לפינוי mempool

#### "ASSIGNING - Assignment pending activation"

- **סיבה**: עיכוב הפעלה עדיין לא חלף
- **פתרון**:
  - בדוק סטטוס: בלוקים נותרים עד הפעלה
  - המתן להשלמת תקופת עיכוב

#### "No coins available at the plot address"

- **סיבה**: לכתובת plot אין UTXOs מאושרים
- **פתרון**:

1. שלח כספים לכתובת plot
2. המתן לאישור אחד
3. נסה שוב יצירת הקצאה

### שלבי ניפוי שגיאות

1. **בדוק סטטוס ארנק**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **אמת בעלות כתובת**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # בדוק: "ismine": true, "solvable": true
   ```

3. **בדוק סטטוס הקצאה**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **הצג עסקאות אחרונות**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **בדוק סנכרון צומת**:
   ```bash
   bitcoin-cli getblockchaininfo
   # אמת: blocks == headers (מסונכרן לחלוטין)
   ```

---

## שיטות עבודה מומלצות לאבטחה

### אבטחת כתובת Plot

**ניהול מפתחות**:
- אחסן מפתחות פרטיים של כתובת plot בצורה מאובטחת
- עסקאות הקצאה מוכיחות בעלות דרך חתימה
- רק בעל plot יכול ליצור/לבטל הקצאות

**גיבוי**:
- גבה ארנק באופן קבוע (`backupwallet`)
- אחסן wallet.dat במיקום מאובטח

### האצלת כתובת חישול

**מודל אבטחה**:
- כתובת חישול מקבלת תגמולי בלוק
- כתובת החישול יכולה לחתום על בלוקים (כרייה)
- כתובת חישול **לא יכולה** לשנות או לבטל הקצאה
- בעל plot שומר על שליטה מלאה

**מקרי שימוש**:
- **האצלת ארנק חם**: מפתח plot באחסון קר, מפתח חישול בארנק חם לכרייה
- **כריית בריכה**: האצלה לבריכה, שמירה על בעלות plot
- **תשתית משותפת**: כורים מרובים, כתובת חישול אחת

### סנכרון זמן רשת

**חשיבות**:
- קונצנזוס PoCX דורש זמן מדויק
- סחיפת שעון >10s מפעילה אזהרה
- סחיפת שעון >15s מונעת כרייה

**פתרון**:
- שמרו על שעון מערכת מסונכרן עם NTP
- נטרו: `bitcoin-cli getnetworkinfo` לאזהרות היסט זמן
- השתמשו בשרתי NTP אמינים

### עיכובי הקצאה

**עיכוב הפעלה** (30 בלוקים mainnet/testnet):
- מונע הקצאה מחדש מהירה במהלך פיצולי שרשרת
- מאפשר לרשת להגיע לקונצנזוס
- לא ניתן לעקוף

**עיכוב ביטול** (720 בלוקים mainnet/testnet):
- מספק יציבות לבריכות כרייה
- מונע התקפות "griefing" של הקצאות
- כתובת חישול נשארת פעילה במהלך עיכוב

### הצפנת ארנק

**הפעל הצפנה**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**פתח לעסקאות**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**שיטות עבודה מומלצות**:
- השתמש בסיסמה חזקה (20+ תווים)
- אל תאחסן סיסמה בטקסט פתוח
- נעל את הארנק לאחר יצירת הקצאות, אלא אם צומת זה כורה באופן עצמאי: חתימת בלוקים דורשת ארנק פתוח. צומת שכורה באופן עצמאי חייב להישאר פתוח (`walletpassphrase "your_passphrase" <seconds>` עם פסק זמן המכסה את משך הכרייה); אחרת `submit_nonce` נכשל עם "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## הפניות לקוד

- **דיאלוג הקצאות חישול**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **תצוגת עסקאות**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **פרסור עסקאות**: `src/qt/transactionrecord.cpp`
- **אינטגרציית ארנק**: `src/pocx/assignments/transactions.cpp`
- **קריאות RPC הקצאה**: `src/pocx/rpc/assignments_wallet.cpp`
- **ראשי ממשק**: `src/qt/bitcoingui.cpp`

---

## הפניות צולבות

פרקים קשורים:
- [פרק 3: קונצנזוס וכרייה](3-consensus-and-mining.md) - תהליך כרייה
- [פרק 4: הקצאות חישול](4-forging-assignments.md) - ארכיטקטורת הקצאות
- [פרק 6: פרמטרי רשת](6-network-parameters.md) - ערכי עיכוב הקצאה
- [פרק 7: עיון ב-RPC](7-rpc-reference.md) - פרטי פקודות RPC

---

[← הקודם: עיון ב-RPC](7-rpc-reference.md) | [📘 תוכן העניינים](index.md)
