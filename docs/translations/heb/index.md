# תיעוד טכני של Bitcoin-PoCX

- **גרסה**: 1.0
- **בסיס Bitcoin Core**: v31.3
- **סטטוס**: רשת ראשית פעילה (מאז 3 במאי 2026)
- **עדכון אחרון**: 2026-12-23

---

## אודות תיעוד זה

זהו התיעוד הטכני המלא של Bitcoin-PoCX, אינטגרציה של Bitcoin Core המוסיפה תמיכה בקונצנזוס Proof of Capacity neXt generation (PoCX). התיעוד מאורגן כמדריך ניתן לגלישה עם פרקים מקושרים המכסים את כל היבטי המערכת.

**קהלי יעד**:
- **מפעילי צמתים**: פרקים 1, 6, 8
- **כורים**: פרקים 2, 3, 7
- **מפעילי בריכות**: פרקים 4, 7
- **מפתחים**: כל הפרקים
- **חוקרים**: פרקים 3, 4, 5

## תרגומים

| | | | | | |
|---|---|---|---|---|---|
| [🇮🇹 איטלקית](../ita/index.md) | [🇮🇩 אינדונזית](../ind/index.md) | [🇺🇦 אוקראינית](../ukr/index.md) | [🇬🇧 אנגלית](../../index.md) | [🇪🇪 אסטונית](../est/index.md) | [🇧🇬 בולגרית](../bul/index.md) |
| [🇻🇳 וייטנאמית](../vie/index.md) | [🇭🇺 הונגרית](../hun/index.md) | [🇳🇱 הולנדית](../nld/index.md) | [🇮🇳 הינדי](../hin/index.md) | [🇬🇷 יוונית](../ell/index.md) | [🇯🇵 יפנית](../jpn/index.md) |
| [🇱🇻 לטבית](../lav/index.md) | [🇱🇹 ליטאית](../lit/index.md) | [🇳🇴 נורווגית](../nor/index.md) | [🇨🇳 סינית](../zho/index.md) | [🇰🇪 סווהילית](../swa/index.md) | [🇪🇸 ספרדית](../spa/index.md) |
| [🇷🇸 סרבית](../srp/index.md) | [🇸🇦 ערבית](../ara/index.md) | [🇵🇭 פיליפינית](../fil/index.md) | [🇫🇮 פינית](../fin/index.md) | [🇵🇱 פולנית](../pol/index.md) | [🇵🇹 פורטוגזית](../por/index.md) |
| [🇨🇿 צ'כית](../ces/index.md) | [🇫🇷 צרפתית](../fra/index.md) | [🇰🇷 קוריאנית](../kor/index.md) | [🇷🇴 רומנית](../ron/index.md) | [🇷🇺 רוסית](../rus/index.md) | [🇸🇪 שוודית](../swe/index.md) |
| [🇩🇪 גרמנית](../deu/index.md) | [🇩🇰 דנית](../dan/index.md) | [🇹🇷 טורקית](../tur/index.md) | | | |

---

## תוכן העניינים

### חלק א': יסודות

**[פרק 1: מבוא וסקירה כללית](1-introduction.md)**
סקירת הפרויקט, ארכיטקטורה, פילוסופיית עיצוב, תכונות מפתח, וכיצד PoCX שונה מ-Proof of Work.

**[פרק 2: פורמט קובצי Plot](2-plot-format.md)**
מפרט מלא של פורמט ה-plot של PoCX כולל אופטימיזציית SIMD, סילום proof-of-work, והתפתחות הפורמט מ-POC1/POC2.

**[פרק 3: קונצנזוס וכרייה](3-consensus-and-mining.md)**
מפרט טכני מלא של מנגנון הקונצנזוס של PoCX: מבנה בלוק, חתימות יצירה, התאמת base target, תהליך כרייה, צינור אימות, ואלגוריתם עיקום זמן.

---

### חלק ב': תכונות מתקדמות

**[פרק 4: מערכת הקצאות חישול](4-forging-assignments.md)**
ארכיטקטורת OP_RETURN בלבד להאצלת זכויות חישול: מבנה עסקאות, עיצוב מסד נתונים, מכונת מצבים, טיפול ב-reorg, וממשק RPC.

**[פרק 5: סנכרון זמן ואבטחה](5-timing-security.md)**
סבילות לסחיפת שעון, מנגנון החישול ההגנתי, אנטי-מניפולציית שעון, ושיקולי אבטחה הקשורים לתזמון.

**[פרק 6: פרמטרי רשת](6-network-parameters.md)**
תצורת chainparams, בלוק בראשית, פרמטרי קונצנזוס, כללי coinbase, סילום דינמי, ומודל כלכלי.

---

### חלק ג': שימוש ואינטגרציה

**[פרק 7: עיון בממשק RPC](7-rpc-reference.md)**
מדריך פקודות RPC מלא לכרייה, הקצאות, ושאילתות blockchain. חיוני לאינטגרציית כורים ובריכות.

**[פרק 8: מדריך ארנק וממשק גרפי](8-wallet-guide.md)**
מדריך משתמש לארנק Qt של Bitcoin-PoCX: דיאלוג הקצאת חישול, היסטוריית עסקאות, הגדרת כרייה, ופתרון בעיות.

---

### מסמכים נוספים

**[Whitepaper](whitepaper.md)**
נימוקי התכנון וניתוח אבטחה.

**[Rebuilding Regtest](../../rebuilding-regtest.md)**
הערת תכנון על אופן ייצור הבלוקים ב-regtest (באנגלית בלבד).

---

## ניווט מהיר

### למפעילי צמתים
→ התחילו עם [פרק 1: מבוא](1-introduction.md)
→ לאחר מכן סקרו את [פרק 6: פרמטרי רשת](6-network-parameters.md)
→ הגדירו כרייה עם [פרק 8: מדריך ארנק](8-wallet-guide.md)

### לכורים
→ הבינו את [פרק 2: פורמט Plot](2-plot-format.md)
→ למדו את התהליך ב[פרק 3: קונצנזוס וכרייה](3-consensus-and-mining.md)
→ בצעו אינטגרציה באמצעות [פרק 7: עיון ב-RPC](7-rpc-reference.md)

### למפעילי בריכות
→ סקרו את [פרק 4: הקצאות חישול](4-forging-assignments.md)
→ למדו את [פרק 7: עיון ב-RPC](7-rpc-reference.md)
→ יישמו באמצעות קריאות RPC להקצאות ו-submit_nonce

### למפתחים
→ קראו את כל הפרקים ברצף
→ הצליבו עם קובצי היישום המצוינים לאורך התיעוד
→ בחנו את מבנה ספריית `src/pocx/`
→ בנו גרסאות עם [Guix](https://github.com/PoC-Consortium/bitcoin/blob/pocx-31.x/contrib/guix/README.md)

---

## מוסכמות תיעוד

**הפניות לקבצים**: פרטי יישום מפנים לקובצי מקור כ-`path/to/file.cpp:FunctionName()`

**אינטגרציית קוד**: כל השינויים מסומנים עם `#ifdef ENABLE_POCX`

**הפניות צולבות**: פרקים מקשרים לסעיפים קשורים באמצעות קישורי markdown יחסיים

**רמה טכנית**: התיעוד מניח היכרות עם Bitcoin Core ופיתוח ב-C++

---

## בנייה

### בניית פיתוח

```bash
# שיבוט עם תת-מודולים
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# הגדרת תצורה
cmake -B build

# בנייה
cmake --build build -j$(nproc)
```

**וריאנטי בנייה**:
```bash
# עם ממשק Qt גרפי
cmake -B build -DBUILD_GUI=ON

# בניית Debug
cmake -B build -DCMAKE_BUILD_TYPE=Debug
```

**תלויות**: תלויות בנייה סטנדרטיות של Bitcoin Core. ראו [תיעוד בניית Bitcoin Core](https://github.com/bitcoin/bitcoin/tree/master/doc#building) לדרישות ספציפיות לפלטפורמה.

### גרסאות שחרור

לקבצים בינאריים ניתנים לשחזור, השתמשו במערכת הבנייה Guix; ראו [bitcoin/contrib/guix/README.md](https://github.com/PoC-Consortium/bitcoin/blob/pocx-31.x/contrib/guix/README.md)

---

## משאבים נוספים

**מאגר**: [https://github.com/PoC-Consortium/bitcoin-pocx](https://github.com/PoC-Consortium/bitcoin-pocx)

**מסגרת הליבה של PoCX**: [https://github.com/PoC-Consortium/pocx](https://github.com/PoC-Consortium/pocx)

**פרויקטים קשורים**:
- Plotter: מבוסס על [engraver](https://github.com/PoC-Consortium/engraver)
- Miner: מבוסס על [scavenger](https://github.com/PoC-Consortium/scavenger)

---

## כיצד לקרוא תיעוד זה

**קריאה רציפה**: הפרקים מתוכננים לקריאה לפי הסדר, בהתבסס על מושגים קודמים.

**קריאת עיון**: השתמשו בתוכן העניינים לקפיצה ישירה לנושאים ספציפיים. כל פרק עצמאי עם הפניות צולבות לחומר קשור.

**ניווט בדפדפן**: פתחו את `index.md` במציג markdown או בדפדפן. כל הקישורים הפנימיים יחסיים ועובדים ללא חיבור לאינטרנט.

---

## תרומה

תרומות לתיעוד מתקבלות בברכה. נא לשמור על:
- דיוק טכני על פני אריכות
- הסברים קצרים ולעניין
- קטעי קוד קצרים בלבד; סמנו פסאודו-קוד מפושט ככזה
- רק כפי שיושם (ללא תכונות ספקולטיביות)

---

## רישיון

Bitcoin-PoCX יורש את רישיון MIT של Bitcoin Core. ראו `bitcoin/COPYING` בשורש המאגר.

ייחוס מסגרת הליבה של PoCX מתועד ב[פרק 1: מבוא](1-introduction.md#ייחוס).

---

**התחילו לקרוא**: [פרק 1: מבוא וסקירה כללית →](1-introduction.md)
