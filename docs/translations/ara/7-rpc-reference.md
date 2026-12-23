[→ السابق: معلمات الشبكة](6-network-parameters.md) | [📘 جدول المحتويات](index.md) | [التالي: دليل المحفظة →](8-wallet-guide.md)

---

# الفصل السابع: مرجع واجهة RPC

مرجع كامل لأوامر RPC في Bitcoin-PoCX، بما في ذلك RPCs التعدين، وإدارة التعيينات، و RPCs سلسلة الكتل المُعدّلة.

---

## جدول المحتويات

1. [التكوين](#التكوين)
2. [RPCs تعدين PoCX](#rpcs-تعدين-pocx)
3. [RPCs التعيين](#rpcs-التعيين)
4. [RPCs سلسلة الكتل المُعدّلة](#rpcs-سلسلة-الكتل-المُعدّلة)
5. [RPCs المُعطّلة والمُقيّدة](#rpcs-المُعطّلة-والمُقيّدة)
6. [أمثلة التكامل](#أمثلة-التكامل)
7. [معالجة الأخطاء](#معالجة-الأخطاء)

---

## التكوين

### RPCs التعدين

`get_mining_info` متاح دائماً عند التجميع مع `ENABLE_POCX=ON`؛ أما `submit_nonce` فيتطلب إضافةً بناءً مُفعّلة فيه المحفظة (`ENABLE_WALLET`). مصادقة RPC القياسية مطلوبة. لا يحدّ `submit_nonce` سوى طابور الإرسال (1000 مدخلة)؛ عند امتلاء الطابور يفشل الاستدعاء وعلى المُعدّن إعادة المحاولة.

**التنفيذ**: `src/pocx/rpc/mining.cpp`

---

## RPCs تعدين PoCX

### get_mining_info

**الفئة**: mining

**يتطلب محفظة**: لا

**الغرض**: يُرجع معلمات التعدين الحالية اللازمة للمُعدّنين الخارجيين لمسح ملفات الرسم وحساب المواعيد النهائية.

**المعلمات**: لا شيء

**القيم المُرجعة**:
```jsonc
{
  "blocks": 12344,                           // رقمي، ارتفاع الكتلة الحالي
  "currentblockweight": 4000,                // رقمي، اختياري (آخر كتلة مُجمّعة)
  "currentblocktx": 0,                       // رقمي، اختياري (آخر كتلة مُجمّعة)
  "pooledtx": 3,                             // رقمي، معاملات mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // اسم الشبكة
  "signet_challenge": "5121...",             // hex، signet فقط
  "generation_signature": "abc123...",       // hex، 64 حرف
  "base_target": 36650387592,                // رقمي
  "height": 12345,                           // رقمي، ارتفاع الكتلة التالية
  "block_hash": "def456...",                 // hex، رأس السلسلة الحالي
  "target_quality": 18446744073709551615,    // uint64_max (جميع الحلول مقبولة)
  "minimum_compression_level": 1,            // رقمي
  "target_compression_level": 2,             // رقمي
  "warnings": []                             // مصفوفة سلاسل (تحذيرات الشبكة وسلسلة الكتل)
}
```

**أوصاف الحقول**:
- `blocks`، `currentblockweight`، `currentblocktx`، `pooledtx`، `blockmintxfee`، `chain`، `signet_challenge`، `warnings`: حقول العقدة العامة، كما في `getmininginfo` الخاص بـ Bitcoin Core
- `generation_signature`: إنتروبيا التعدين الحتمية لارتفاع الكتلة هذا
- `base_target`: الصعوبة الحالية (أعلى = أسهل)
- `height`: ارتفاع الكتلة الذي يجب أن يستهدفه المُعدّنون
- `block_hash`: تجزئة رأس السلسلة الحالي (الكتلة الأم للكتلة الجاري تعدينها). يجب إعادتها دون تغيير إلى `submit_nonce`؛ عدم التطابق يُرفض باعتباره قديماً
- `target_quality`: عتبة الجودة (حالياً uint64_max، لا تصفية)
- `minimum_compression_level`: الحد الأدنى المقبول لمستوى التحجيم
- `target_compression_level`: مستوى التحجيم الموصى به

**رموز الخطأ**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: العقدة تستورد الكتل أو تعيد فهرستها (لا يُطرح أثناء مزامنة الشبكة العادية)

**مثال**:
```bash
bitcoin-cli get_mining_info
```

**التنفيذ**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**الفئة**: mining

**يتطلب محفظة**: نعم (للمفاتيح الخاصة)

**الغرض**: إرسال حل تعدين PoCX. يتحقق من الإثبات، يضعه في طابور للصياغة المثنية، ويُنشئ الكتلة تلقائياً في الوقت المجدول.

**المعلمات**:
1. `block_hash` (سلسلة hex، مطلوب) - تجزئة رأس السلسلة الحالي (`block_hash` من `get_mining_info`)
2. `height` (رقمي، مطلوب) - ارتفاع الكتلة الجاري تعدينها (`height` من `get_mining_info`)
3. `generation_signature` (سلسلة hex، مطلوب) - توقيع التوليد (64 حرف)
4. `base_target` (رقمي، مطلوب) - الهدف الأساسي لهذه الكتلة
5. `account_id` (سلسلة hex، مطلوب) - معرف الحساب (بالضبط 40 حرف hex = 20 بايت؛ العنوان غير مقبول)
6. `seed` (سلسلة hex، مطلوب) - بذرة الرسم (64 حرف hex = 32 بايت)
7. `nonce` (رقمي، مطلوب) - nonce التعدين
8. `compression` (رقمي، مطلوب) - مستوى تحجيم الرسم؛ يجب أن يقع ضمن `minimum_compression_level`..`target_compression_level` من `get_mining_info` (حالياً 1-2)
9. `raw_quality` (رقمي، مطلوب) - الجودة التي حسبها المُعدّن (استرشادية؛ العقدة تعيد حسابها)
10. `coinbase_outputs` (مصفوفة، اختياري) - تقسيم مدفوعات المجمع `[{"address": "...", "amount_sat": n}, ...]`؛ الباقي (المكافأة غير المخصصة مع جميع الرسوم) يذهب للمُوقّع الفعال. عند حذفه = مخرج واحد للمُوقّع الفعال

**القيم المُرجعة** (النجاح):
```jsonc
{
  "raw_quality": 120,       // الجودة الخام من التحقق من الإثبات
  "poc_time": 45            // وقت الصياغة المثني بالثواني
}
```

لا يوجد حقل `accepted`. عند الرفض **لا** يُرجع RPC كائن JSON — بل يطرح `JSONRPCError` (انظر رموز الخطأ أدناه).

**خطوات التحقق**:
1. **التحقق من الصيغة** (فشل سريع):
   - معرف الحساب: بالضبط 40 حرف hex
   - البذرة: بالضبط 64 حرف hex
2. **التحقق من السياق**:
   - تجزئة الكتلة يجب أن تطابق رأس السلسلة الحالي
   - الارتفاع يجب أن يطابق رأس السلسلة الحالي + 1
   - توقيع التوليد يجب أن يطابق الحالي
   - الهدف الأساسي يجب أن يطابق الحالي
3. **التحقق من المحفظة**:
   - تحديد المُوقّع الفعال (التحقق من التعيينات النشطة)
   - التحقق من أن المحفظة تملك المفتاح الخاص للمُوقّع الفعال
4. **التحقق من الإثبات** (مكلف):
   - التحقق من إثبات PoCX مع حدود الضغط
   - حساب الجودة الخام
5. **إرسال للمُجدول**:
   - وضع nonce في الطابور للصياغة المثنية
   - الكتلة ستُنشأ تلقائياً عند forge_time

**رموز الخطأ** (تُطرح كـ `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: صيغة غير صالحة (account_id، seed)، أو عدم تطابق الارتفاع (`"Invalid height: expected X, got Y"`)، أو مستوى ضغط خارج [الأدنى، المستهدف]، أو مدخلة `coinbase_outputs` مشوّهة
- `RPC_VERIFY_REJECTED`: عدم تطابق تجزئة الكتلة، أو عدم تطابق توقيع التوليد، أو عدم تطابق الهدف الأساسي، أو فشل التحقق من الإثبات
- `RPC_INVALID_ADDRESS_OR_KEY`: لا مفتاح خاص للمُوقّع الفعال، أو عنوان غير صالح في `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` خارج النطاق في `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: المحفظة التي تحمل مفتاح المُوقّع الفعال مقفلة (افتحها بـ `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: طابور الإرسال ممتلئ
- `RPC_INTERNAL_ERROR`: فشل تهيئة مُجدول PoCX

**رموز خطأ التحقق من الإثبات** (`error_code` في الرسالة `PoCX validation failed: ...` لخطأ `RPC_VERIFY_REJECTED`؛ الرموز `-2` و`-107` و`-108` تظهر في التحقق من الكتلة فقط، ولا تصدر أبداً عن `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**مثال**:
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

**ملاحظات**:
- الإرسال غير متزامن - RPC يعود فوراً، الكتلة تُصاغ لاحقاً
- ثني الوقت يؤخر الحلول الجيدة للسماح بمسح الرسم على مستوى الشبكة
- نظام التعيين: إذا كان الرسم مُعيّناً، يجب أن تملك المحفظة مفتاح عنوان الصياغة
- حدود الضغط تُعدّل ديناميكياً بناءً على ارتفاع الكتلة

**التنفيذ**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPCs التعيين

### get_assignment

**الفئة**: mining

**يتطلب محفظة**: لا

**الغرض**: استعلام حالة تعيين الصياغة لعنوان رسم. للقراءة فقط، لا تتطلب محفظة.

**المعلمات**:
1. `plot_address` (سلسلة، مطلوب) - عنوان الرسم (صيغة P2WPKH bech32)
2. `height` (رقمي، اختياري) - ارتفاع الكتلة للاستعلام (افتراضي: رأس السلسلة الحالي)

**القيم المُرجعة** (لا تعيين):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**القيم المُرجعة** (تعيين نشط):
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

**القيم المُرجعة** (قيد الإلغاء):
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

**القيم المُرجعة** (عملية معلقة في mempool، تُضاف إلى أي مما سبق):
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

يظهر `pending` فقط عند عدم إعطاء `height` ووجود تعيين أو إلغاء غير مؤكد للرسم في mempool. `type` هو `"assignment"` أو `"revocation"`؛ و`forging_address` موجود للتعيين فقط. تبقى جميع الحقول الأخرى معبّرة عن الحالة المؤكدة.

**حالات التعيين**:
- `UNASSIGNED`: لا تعيين موجود
- `ASSIGNING`: معاملة التعيين مؤكدة، تأخير التفعيل قيد التقدم
- `ASSIGNED`: التعيين نشط، حقوق الصياغة مُفوّضة
- `REVOKING`: معاملة الإلغاء مؤكدة، لا يزال نشطاً حتى انقضاء التأخير
- `REVOKED`: الإلغاء مكتمل، حقوق الصياغة عادت لمالك الرسم

**رموز الخطأ**:
- `RPC_INVALID_ADDRESS_OR_KEY`: عنوان غير صالح أو ليس P2WPKH (bech32)

**مثال**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**التنفيذ**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**الفئة**: wallet

**يتطلب محفظة**: نعم (يجب أن تكون مُحمّلة ومفتوحة)

**الغرض**: إنشاء معاملة تعيين صياغة لتفويض حقوق الصياغة لعنوان آخر (مثلاً، مجمع تعدين).

**المعلمات**:
1. `plot_address` (سلسلة، مطلوب) - عنوان مالك الرسم (يجب ملك المفتاح الخاص، P2WPKH bech32)
2. `forging_address` (سلسلة، مطلوب) - العنوان لتعيين حقوق الصياغة له (P2WPKH bech32)
3. `fee_rate` (رقمي، اختياري) - معدل الرسوم بـ BTCX/kvB (افتراضي: `0` → تقدير الحد الأدنى القياسي لرسوم المحفظة؛ الافتراضي 10× minRelayFee يُطبّق فقط على نافذة Qt GUI، وليس على هذا الـ RPC)

**القيم المُرجعة**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**المتطلبات**:
- المحفظة مُحمّلة ومفتوحة
- المفتاح الخاص لـ plot_address في المحفظة
- كلا العنوانين يجب أن يكونا P2WPKH (صيغة bech32: pocx1q... mainnet، tpocx1q... testnet)
- عنوان الرسم يجب أن يملك UTXOs مؤكدة (يثبت الملكية)
- الرسم يجب أن يكون UNASSIGNED أو REVOKED (يُرفض الرسم في حالة ASSIGNING أو ASSIGNED أو REVOKING؛ ألغِ التعيين أولاً وانتظر انقضاء تأخير الإلغاء)

**هيكل المعاملة**:
- المدخل: UTXO من عنوان الرسم (يثبت الملكية)
- المخرج: سكريبت OP_RETURN (46 بايت) = كود `OP_RETURN` + بايت طول الدفع (1 بايت) + حمولة بيانات 44 بايت (علامة `POCX` 4 + plot_address 20 + forging_address 20)
- المخرج: التغيير يُعاد للمحفظة

**التفعيل**:
- التعيين يصبح ASSIGNING عند التأكيد
- يصبح ASSIGNED بعد `nForgingAssignmentDelay` كتلة
- التأخير يمنع إعادة التعيين السريعة أثناء تفرعات السلسلة

**رموز الخطأ**:
- `RPC_WALLET_NOT_FOUND`: لا محفظة متاحة
- `RPC_WALLET_UNLOCK_NEEDED`: المحفظة مشفرة ومقفلة
- `RPC_WALLET_ERROR`: فشل إنشاء المعاملة (عنوان غير P2WPKH، لا عملات في عنوان الرسم، رصيد غير كافٍ، تقدير الرسوم، التوقيع)
- `RPC_TRANSACTION_REJECTED`: mempool المحلي رفض المعاملة (مثلاً `plot-not-available-for-assignment`، `assignment-conflict`)؛ تتخلى المحفظة عنها، فتعود عملة الرسم قابلة للإنفاق

مع `-walletbroadcast=0` تُسجَّل المعاملة في المحفظة فقط دون إرسالها، ولا يُجرى أي فحص mempool.

**مثال**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**التنفيذ**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**الفئة**: wallet

**يتطلب محفظة**: نعم (يجب أن تكون مُحمّلة ومفتوحة)

**الغرض**: إلغاء تعيين صياغة موجود، إعادة حقوق الصياغة لمالك الرسم.

**المعلمات**:
1. `plot_address` (سلسلة، مطلوب) - عنوان الرسم (يجب ملك المفتاح الخاص، P2WPKH bech32)
2. `fee_rate` (رقمي، اختياري) - معدل الرسوم بـ BTCX/kvB (افتراضي: `0` → تقدير الحد الأدنى القياسي لرسوم المحفظة؛ الافتراضي 10× minRelayFee يُطبّق فقط على نافذة Qt GUI، وليس على هذا الـ RPC)

**القيم المُرجعة**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**المتطلبات**:
- المحفظة مُحمّلة ومفتوحة
- المفتاح الخاص لـ plot_address في المحفظة
- عنوان الرسم يجب أن يكون P2WPKH (صيغة bech32)
- عنوان الرسم يجب أن يملك UTXOs مؤكدة

**هيكل المعاملة**:
- المدخل: UTXO من عنوان الرسم (يثبت الملكية)
- المخرج: سكريبت OP_RETURN (26 بايت) = كود `OP_RETURN` + بايت طول الدفع (1 بايت) + حمولة بيانات 24 بايت (علامة `XCOP` 4 + plot_address 20)
- المخرج: التغيير يُعاد للمحفظة

**التأثير**:
- الحالة تنتقل إلى REVOKING بمجرد تأكيد الإلغاء (وحتى ذلك الحين يُبلّغ عنه `get_assignment` كـ `pending`)
- عنوان الصياغة لا يزال يمكنه الصياغة خلال فترة التأخير
- يصبح REVOKED بعد `nForgingRevocationDelay` كتلة
- مالك الرسم يمكنه الصياغة بعد أن يصبح الإلغاء فعالاً
- يمكن إنشاء تعيين جديد بعد اكتمال الإلغاء

**رموز الخطأ**:
- `RPC_WALLET_NOT_FOUND`: لا محفظة متاحة
- `RPC_WALLET_UNLOCK_NEEDED`: المحفظة مشفرة ومقفلة
- `RPC_WALLET_ERROR`: فشل إنشاء المعاملة (عنوان غير P2WPKH، لا عملات في عنوان الرسم، رصيد غير كافٍ، تقدير الرسوم، التوقيع)
- `RPC_TRANSACTION_REJECTED`: mempool المحلي رفض المعاملة (مثلاً `cannot-revoke-inactive`، `revocation-conflict`)؛ تتخلى المحفظة عنها، فتعود عملة الرسم قابلة للإنفاق

مع `-walletbroadcast=0` تُسجَّل المعاملة في المحفظة فقط دون إرسالها، ولا يُجرى أي فحص mempool.

**مثال**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**ملاحظات**:
- لا يمكن إلغاء سوى رسم في حالة ASSIGNED؛ في أي حالة أخرى يفشل الاستدعاء بـ `RPC_TRANSACTION_REJECTED` ويُتخلى عن المعاملة
- لا يمكن التراجع عن الإلغاء بمجرد إرساله

**التنفيذ**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## RPCs سلسلة الكتل المُعدّلة

### getdifficulty

**تعديلات PoCX**:
- **الحساب**: `reference_base_target / current_base_target`
- **المرجع**: سعة شبكة 1 TiB (base_target = 36650387592)
- **التفسير**: سعة التخزين المُقدّرة للشبكة بـ TiB
  - مثال: `1.0` = ~1 TiB
  - مثال: `1024.0` = ~1 PiB
- **الفرق عن PoW**: يمثل السعة، ليس قوة التجزئة

**مثال**:
```bash
bitcoin-cli getdifficulty
# يُرجع: 2048.5 (الشبكة ~2 PiB)
```

**التنفيذ**: `src/rpc/blockchain.cpp`

---

### getblockheader

**الحقول المُضافة لـ PoCX**:
- `time_since_last_block` (رقمي) - الثواني منذ الكتلة السابقة (يُضاف إلى جانب mediantime)
- `poc_time` (رقمي) - وقت الصياغة المثني بالثواني
- `base_target` (رقمي) - الهدف الأساسي لصعوبة PoCX
- `generation_signature` (سلسلة hex) - توقيع التوليد
- `pocx_proof` (كائن):
  - `account_id` (سلسلة) - حساب الرسم كعنوان bech32
  - `seed` (سلسلة hex) - بذرة الرسم (32 بايت)
  - `nonce` (رقمي) - nonce التعدين
  - `compression` (رقمي) - مستوى التحجيم المستخدم
  - `quality` (رقمي) - قيمة الجودة المُدّعاة
- `pubkey` (سلسلة hex) - المفتاح العام لموقّع الكتلة (33 بايت)
- `signer_address` (سلسلة، اختياري) - عنوان موقّع الكتلة (موجود فقط إذا كان pubkey صالحاً)
- `signature` (سلسلة hex) - توقيع الكتلة (65 بايت)

**الحقول المُزالة لـ PoCX**:
- `nonce`، `bits`، `target` - مُزالة (خاصة بـ PoW؛ `mediantime` مُحتفظ به)

**مثال**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**التنفيذ**: `src/rpc/blockchain.cpp`

---

### getblock

**تعديلات PoCX**: نفس getblockheader، بالإضافة لبيانات المعاملات الكاملة

**مثال**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # تفصيلي مع تفاصيل المعاملات
```

**التنفيذ**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**الحقول المُضافة لـ PoCX**:
- `base_target` (رقمي) - الهدف الأساسي الحالي
- `generation_signature` (سلسلة hex) - توقيع التوليد الحالي

**الحقول المُعدّلة لـ PoCX**:
- `difficulty` - يستخدم حساب PoCX (قائم على السعة)

**الحقول المُزالة لـ PoCX**:
- `bits`، `target` - مُزالة (خاصة بـ PoW؛ `mediantime` مُحتفظ به)

**مثال**:
```bash
bitcoin-cli getblockchaininfo
```

**التنفيذ**: `src/rpc/blockchain.cpp`

---

### getchainstates

**الحقول المُضافة لـ PoCX** (لكل chainstate):
- `base_target` (رقمي) - الهدف الأساسي لصعوبة PoCX
- `generation_signature` (سلسلة hex) - توقيع توليد PoCX

**الحقول المُزالة لـ PoCX**:
- `bits`، `target` - مُزالة (خاصة بـ PoW)

**التنفيذ**: `src/rpc/blockchain.cpp`

---

### gettransaction، listtransactions، listsinceblock

**الحقول المُضافة لـ PoCX**:
- `pocx_type` (سلسلة، اختياري) - `assignment` أو `revocation` إذا كانت المعاملة تحمل علامة OP_RETURN لـ PoCX؛ غائب في غير ذلك

**التنفيذ**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**الحقول المُضافة لـ PoCX**:
- `generation_signature` (سلسلة hex) - لتعدين المجمعات
- `base_target` (رقمي) - لتعدين المجمعات

**الحقول المُزالة لـ PoCX**:
- `target` - مُزال (استُبدل بـ `base_target`)
- `noncerange` - مُزال (خاص بـ PoW)
- `bits` - مُزال (خاص بـ PoW)

**ملاحظات**:
- لا يزال يتضمن بيانات المعاملات الكاملة لبناء الكتلة
- يُستخدم من خوادم المجمعات للتعدين المنسق

**مثال**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**التنفيذ**: `src/rpc/mining.cpp`

---

### submitblock

**تعديلات PoCX**:
- إذا كانت الكتلة المُرسلة لا تحمل توقيعاً، توقّعها العقدة في مكانها بمفتاح المحفظة الخاص بالمُوقّع الفعال (يجب أن تكون المحفظة التي تحمل ذلك المفتاح مُحمّلة ومفتوحة)
- الكتلة الموقّعة مسبقاً تُعالج كما هي
- يُطرح `RPC_INVALID_ADDRESS_OR_KEY` إذا تعذّر توقيع الكتلة

**التنفيذ**: `src/rpc/mining.cpp`

---

## RPCs المُعطّلة والمُقيّدة

RPCs التالية الخاصة بـ PoW مُعطّلة أو مُقيّدة في وضع PoCX:

### getnetworkhashps
- **السبب**: معدل التجزئة غير قابل للتطبيق على إثبات السعة
- **البديل**: استخدم `getdifficulty` لتقدير سعة الشبكة

### getmininginfo
- **السبب**: يُرجع معلومات خاصة بـ PoW
- **البديل**: استخدم `get_mining_info` (خاص بـ PoCX)

### generate، generatetoaddress، generatetodescriptor، generateblock
- **الحالة**: متاحة كأوامر مخفية (`generatetoaddress` و`generatetodescriptor` و`generateblock` تعمل في regtest للاختبار؛ أما `generate` فمجرد stub يُرجع دائماً `RPC_METHOD_NOT_FOUND`، كما في Bitcoin Core)
- **ملاحظة**: على regtest تصوغ هذه الأوامر الكتل بإثبات اصطناعي حتمي موقّع بحساب regtest المدمج؛ دون ملفات رسم ودون محفظة. عند ضبط mocktime (`-mocktime` / `setmocktime`) تُقدَّم الساعة إلى وقت الصياغة؛ وإلا يفشل الاستدعاء بـ "block not yet forgeable" حتى ينقضي الموعد النهائي. راجع [إعادة بناء Regtest](../../rebuilding-regtest.md)
- **الإنتاج**: استخدم راسم خارجي + مُعدّن + `submit_nonce`

**التنفيذ**: `src/rpc/mining.cpp`

---

## أمثلة التكامل

### تكامل المُعدّن الخارجي

**حلقة التعدين الأساسية**:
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

# حلقة التعدين
while True:
    # 1. الحصول على معلمات التعدين
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. مسح ملفات الرسم (تنفيذ خارجي)
    best_nonce = scan_plots(gen_sig, height)

    # 3. إرسال أفضل حل (rpc_call تطرح RuntimeError عند الرفض)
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

    # 4. انتظار الكتلة التالية
    time.sleep(10)  # فترة الاستطلاع
```

---

### نمط تكامل المجمع

**سير عمل خادم المجمع**:
1. المُعدّنون يُنشئون تعيينات صياغة لعنوان المجمع
2. المجمع يُشغّل محفظة بمفاتيح عنوان الصياغة
3. المجمع يستدعي `get_mining_info` ويوزع للمُعدّنين
4. المُعدّنون يُرسلون الحلول عبر المجمع (ليس مباشرة للسلسلة)
5. المجمع يتحقق ويستدعي `submit_nonce` بمفاتيح المجمع
6. المجمع يوزع المكافآت وفق سياسة المجمع

**إدارة التعيينات**:
```bash
# المُعدّن يُنشئ تعيين (من محفظة المُعدّن)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# انتظار التفعيل (30 كتلة mainnet)

# المجمع يفحص حالة التعيين
bitcoin-cli get_assignment "pocx1qminer_plot..."

# المجمع يمكنه الآن إرسال nonces لهذا الرسم
# (محفظة المجمع يجب أن تملك المفتاح الخاص لـ pocx1qpool...)
```

---

### استعلامات مستكشف الكتل

**استعلام بيانات كتلة PoCX**:
```bash
# الحصول على آخر كتلة
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# الحصول على تفاصيل الكتلة مع إثبات PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# استخراج الحقول الخاصة بـ PoCX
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

**كشف معاملات التعيين**:
```bash
# مسح المعاملة لـ OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# التحقق من علامة التعيين (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## معالجة الأخطاء

### أنماط الأخطاء الشائعة

**عدم تطابق الارتفاع** (يُطرح `RPC_INVALID_PARAMETER`، الرمز -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**الحل**: أعد جلب معلومات التعدين، السلسلة تقدمت

**عدم تطابق توقيع التوليد** (يُطرح `RPC_VERIFY_REJECTED`، الرمز -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**الحل**: أعد جلب معلومات التعدين، كتلة جديدة وصلت

**لا مفتاح خاص**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**الحل**: استورد المفتاح لعنوان الرسم أو عنوان الصياغة

**تفعيل التعيين معلق**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**الحل**: انتظر انقضاء تأخير التفعيل

---

## مراجع الكود

- **RPCs التعدين**: `src/pocx/rpc/mining.cpp`
- **RPCs التعيين**: `src/pocx/rpc/assignments.cpp`، `src/pocx/rpc/assignments_wallet.cpp`
- **RPCs سلسلة الكتل**: `src/rpc/blockchain.cpp`
- **التحقق من الإثبات**: `src/pocx/consensus/proof.cpp`، `src/pocx/consensus/signature.cpp`
- **حالة التعيين**: `src/pocx/assignments/assignment_state.cpp`
- **إنشاء المعاملة**: `src/pocx/assignments/transactions.cpp`

---

## المراجع التبادلية

الفصول ذات الصلة:
- [الفصل الثالث: الإجماع والتعدين](3-consensus-and-mining.md) - تفاصيل عملية التعدين
- [الفصل الرابع: تعيينات الصياغة](4-forging-assignments.md) - بنية نظام التعيين
- [الفصل السادس: معلمات الشبكة](6-network-parameters.md) - قيم تأخير التعيين
- [الفصل الثامن: دليل المحفظة](8-wallet-guide.md) - واجهة المستخدم لإدارة التعيينات

---

[→ السابق: معلمات الشبكة](6-network-parameters.md) | [📘 جدول المحتويات](index.md) | [التالي: دليل المحفظة →](8-wallet-guide.md)
